# TCP Chat Server: Technical Design Document
This project is a high performance, Linux-native TCP messaging server implemented in C++20. It’s a non-blocking, single-threaded event loop implemented with edge-triggered `epoll`. The engine is designed for deterministic execution, low latency, and efficient usage of system resources under heavy network load.

**Key Performance Profiles**
- **Concurrency Ceiling:** Validated to sustain up to 10,000 concurrent, idle connections slots within a single process.
- **Fan-Out Throughput:** A single world broadcast (7-byte header + 255 byte payload) to 10,000 authenticated clients is completed within ~89 ms.

## System Architecture & Concurrency Model

### Limitations of Proportional Threading
Traditional network architectures rely on a Process-per-Client or Thread-per-Client model. While intuitive, these designs fail at scale ($N \geq 10,000$) due to strict operating system constraints:
- **Resource Exhaustion:** Each thread demands a dedicated kernel stack, state tracking structures, and page table overhead.
- **Context-Switch Saturation:** High thread counts induce severe CPU core contention. The overhead of saving/restoring CPU registers and flushing Translation Look-aside Buffers (TLBs) quickly eclipses the execution time of actual application logic.

### Single-Threaded Event Loop
To bypass the context-switching bottleneck, this server implements a single-threaded event loop (I/O multiplexing). All I/O operations are explicitly non-blocking. By multiplexing file descriptors, the kernel provides instantaneous I/O readiness notifications:
- **Read Readiness:** Indicates that data has arrived in the kernel’s socket receive buffer (`RX`). The app can issue a `read()` or `recv()` system call immediately without risking user-space being blocked.
- **Write Readiness:** Indicates that space has cleared in the kernel’s send buffer (`TX`). The app can flush out-bound messages without blocking user-space execution.

In a single-threaded architecture, blocking is fatal. If a single thread handles a connection that slows down or waits for data, the entire server grinds to a halt. Non-blocking I/O completely eliminates this bottleneck. We minimize time waiting for data/space, and maximize time reading request messages or writing response messages (maximizes throughput). Instead of waiting on a few slow connections, the engine skips them to serve hundreds or thousands of other connections that are already primed and ready for I/O. The server is always doing active work, ensuring that the single thread is constantly routing data rather than sitting idle waiting on a slow network.

### Edge-Triggered (`EPOLLET`) Mechanics
The server uses Linux’s `epoll` API that we explicitly configured for Edge-Triggered (ET) mode. Unlike Level-Triggered I/O, which repeatedly alerts the app as long as the buffer contains data, Edge-Triggered `epoll` emits a notification only when an I/O state transition occurs (e.g., new data arrives on an empty socket).

This significantly reduces kernel-to-user space signaling overhead and context switch strain when calling `epoll_wait()`. However, ET mode mandates that the server completely drains the socket buffer in a loop until `read()` or `write()` returns `errno == EAGAIN` or `EWOULDBLOCK`. Failing to exhaust the buffer results in the socket hanging permanently.

## Connection Lifecycle & Event Loop Execution
<img width="996" height="321" alt="connection_lifecycle" src="https://github.com/user-attachments/assets/796cf2bb-a1bb-4eb1-bbae-33dc5408cb56" />

The core of the server revolves around an event loop driving three core operations:
- `handle_read_connection()`
- `try_one_request()`
- `handle_write_connection()`

### Phase 1: Ingress (`handle_read_connection`)
When a client connects, an entry is populated within a fixed-size connection table array. The descriptor is marked with state flags `IS_ACTIVE` and `WANT_READ`. Upon a read-readiness event, raw bytes are read from the socket and appended directly into the connection slot's incoming buffer.

### Phase 2: Processing and Pipelining (`try_one_request`)
Once the incoming buffer holds enough bytes for one full request message, execution passes to `try_one_request()`.
- **Request Pipelining:** If a single network read accumulates multiple complete request messages within the buffer, the engine parses and processes all valid messages within that single event loop iteration. This drastically increases throughput.
- **State Execution:** Decoded commands navigate a low-overhead jump table (switch-case). The resulting response message bytes are immediately copied into the connection's outgoing buffer.

To prevent a malicious or hyper-active client from starving other connections due to request pipelining, a strict quota could be enforced. Processing for an individual descriptor cuts off after evaluating a hard limit (e.g., 5 sequential messages), deferring remaining data to the next loop cycle.

### Phase 3: Egress (`handle_write_connection`)
As soon as data hits an outgoing buffer, the connection flags transition: `WANT_READ` is disabled, and `WANT_WRITE` is enabled via `epoll_ctl()` and application-level flags. This is technically done at the end of `handle_read_connection()`. The server will attempt an immediate non-blocking write within the same event loop iteration as the socket is likely writable. If a message is only partially transmitted due to a saturated kernel TX buffer, the server attempts to write the remaining buffers upon the next `epoll` write-readiness notifications (subsequent event loop iterations).

## Broadcast Design & Mechanics
### World Broadcasts
A world broadcast is when a client sends a message to all other authenticated clients that are currently connected to the server. A world broadcast requires copying the message the sender wants to send to the outgoing buffers of all connected authenticated clients. When a client transmits a message of type `CHAT`, `handle_broadcast_message()` executes:

1. **Parsing & Validation:** Parse and validate the world broadcast message from the request message’s payload.
2. **Table Traversal:** The server iterates over the contiguous connection table array.
3. **Buffer Copying:** Only authenticated (and therefore active) targets (excluding the sender) are identified:
> 1. The serialized message is appended to each target’s outbound buffer.
> 2. Target state flags are mutated to enable `WANT_WRITE` and disable `WANT_READ`.
4. **Sender ACK:** The server reflects the broadcast back to the sender, which acts as a server response. If the client sees their own message, it lets them know that it’s been a success and it’s currently being copied to all other recipients.

Note that forcing idle connections (which sit natively in read-only mode) directly into a write state, ensures that the next event loop cycle will immediately begin draining their outbound queues, and send the message to them. This significantly reduces transmission lag and prevents a message from hanging in a connection’s outgoing buffer until the recipient themselves makes a request.

### P2P Routing
P2P messaging performs a linear search across the connection table to find an authenticated user that has a desired/matching username. Once a target is located, a message is sent to the connection’s outbound queue and its state switches to `WRITING`. Otherwise, if the target username doesn’t correspond to an authenticated connection, an error message is returned to the source connection.

## Network Protcol Design

### Message Header Layout 
<img width="554" height="97" alt="message_header_layout" src="https://github.com/user-attachments/assets/14e62e08-a5d4-475d-b8dc-e203fc7f1d8e" />

Each message begins with a fixed-size 7-byte header:
- **Version (1 Byte):** Reserved for application protocol schema migration and backward compatibility.
- **Type (1 Byte):** The type of request (and response) being sent from client to server. For example, the client might send a message of type `LOGIN` to indicate that they’re doing a login/authentication request. The server will send a response message with type `LOGIN` to indicate that it’s referring to the client’s login request message. 
- **Response Code (1 Byte):** Status metadata signaling success (`RESPONSE_OK`) or failure.
- **Payload Length (4 Bytes):** The payload length, which will need to be converted from network-byte order to host byte order, represents the size of the message payload/body in bytes. Using 4 bytes, the highest number we can represent is $2^{32}-1$, which gives us a lot of flexibility when representing the size of the payload. 

### Message Payload Layout (TLV)
<img width="528" height="133" alt="TLV_payload_example" src="https://github.com/user-attachments/assets/4d717557-03a4-4c0e-be0a-e622f78cc40a" />

In our application, the payload is organized as a stream of TLVs (Tag-Length-Value), where:
- **Tag (1 Byte):** The type of field being processed. For example, say we’re processing a user registration request. Here we expect the user to send pre-existing tags such as `TAG_USERNAME` and `TAG_PASSWORD`, to indicate that the field we’re currently reading is the username or plain-text password.
- **Length (1 Byte):** This describes the length of the payload/value of the specific TLV. Since this is one byte (0-255), the maximum size a value in a TLV can be is 255 bytes, which is more than enough for the requests in our application. For example, `TAG_USERNAME` and length of 10 would indicate that the user sent a username of length 10 characters to our server.
- **Value (Variable-Length):** The actual payload/value of the TLV itself. So if the tag was `TAG_USERNAME` and length was 10, then we’d read 10 bytes and interpret those as characters as those bytes the username that they’re trying to register with.

**TLV vs Fixed Framing**
The standard is prefixing the length value before each value itself. This lets the fields be a variable size, as opposed to using fixed size fields (e.g., username and password are always 32 bytes). The minor drawback is that the client and server need to agree on the specific ordering of the fields, e.g., username is always first and password is always second. The main advantages of Tag-Length-Value (TLV) format are:
- **Order Independence:** A TLV stream lets a client send parameters in arbitrary orders. The parser decodes the fields sequentially until all required parameters are found.
- **Schema Evolution:** New fields can be added to payloads in future iterations without breaking older parsers. This is because ‘unknown/unsupported’ tags are safely skipped over during parsing.

### Reflection & Protocol Optimization
In reviewing the early protocol layout, an architectural redundancy was identified with broadcasting and sender identity handling. In the current approach, when the sender creates a world broadcast or p2p broadcast, the client explicitly populates a `sender_username` field inside the payload. The server must then execute defensive branching to ensure the provided username matches the username of the authenticated session associated with the client’s file descriptor. This is to prevent spoofing, a situation where the client sends a message using someone else’s username.

To eliminate redundant validation logic and shrink network packet size, the protocol should have two decoupled structures for each type of broadcast.
- **`world_broadcast_t`:** Sent exclusively from client to server. It contains only the message content. The server implicitly derives the sender identity directly from the its secure internal connection table.
- **`world_broadcast_notification_t`**: Sent exclusively from server to recipient clients. Contains both the message payload and the server injected sender username. This guarantees data integrity, minimizes bandwidth on reads, and reduces branching in the server’s hot path.

# Performance Engineering
The deep dive and benchmark evaluations discussed below are here to justify low level system design decisions. If your goal is to compile, deploy, and interact with the server, please proceed to the installation section. However if you’re analyzing the software’s cache friendliness and mechanical sympathy, then the below discussions are valuable.

## Cache Locality: Direct vs. Indirect Traversal
To evaluate the efficiency of connection table traversals/scans during dense fan-out events (such as world broadcasts), we isolated and benchmarked two fundamental memory layouts: an indirect/pointer-based collection (`std::vector<conn_t*>`) and a flat/direct contiguous layout (`std::vector<conn_t>`).

### Pointer Chasing Anti-Pattern
The CPU can prefetch a 64-byte cache line of 8 pointers. Whilst our pointers are contiguous, the performance degradation happens when we dereference them (e.g., to access a field). Since our connection objects are dynamically allocated on the heap at different times, it’s highly likely that they’re scattered randomly across virtual memory. Therefore dereferencing a pointer triggers a cache miss, forcing the CPU to stall while pulling a new cache line from DRAM that contains our target struct. A subsequent dereference of a different connection pointer doesn’t make use of the cache line our prefetcher just pulled in because unfortunately that cache line only contains data for the previous struct (and only part of that data). Therefore we’re going to have another cache miss and DRAM pull.

### Contiguous Array Solution
By embedding the connection structures directly within a flat array (`std::vector<conn_t>`), we’re achieving cache friendly memory layout. When the CPU requests `table[0]`, the hardware doesn't just pull that one element; it grabs the entire 64-byte chunk of memory following it, (including `table[1]`, `table[2]`, etc.) and dumps it into the ultra-fast L1 Data Cache. So now on subsequent reads of the connection table, we can read from that fast cache instead of memory, because now our connection struct data is actually in cache.
- **Empirical Validation:** Microbenchmarks executed via Google Benchmark demonstrate that even when processing lightweight structures, the direct contiguous memory layout completes its linear traversal 3.5-5 times faster than the pointer chasing variant.

<img width="454" height="270" alt="benchmark-ex-1" src="https://github.com/user-attachments/assets/1f736f8f-8269-4389-a75c-ad88401d35f5" />

## Memory Allocation: Upfront Heap (Arena) Allocator
Standard production systems operating in hard real-time environments (such as HFT matching engines or low-latency graphics pipelines) cannot tolerate the non-deterministic performance penalties introduced by dynamic runtime heap allocations (malloc/free or new/delete).

### Hidden Cost of Runtime Allocations
Implementations of the C standard library (such as `glibc`) expose functions like `malloc()` and `free()`. The runtime allocator acts as a middleman between our app and the OS kernel, with two main responsibilities:
1. **User-Space Free-List Processing:** When our program calls `malloc()`, the library searches an internal data structure called the Free List (a collection of tracked, unallocated memory blocks it already owns) to find a block large enough to satisfy our request.
2. **Kernel Space Escalation:** If the Free List is empty or lacks a large enough block, the allocator issues a system call (such as `brk` or `mmap`) to request a brand new chunk of virtual memory pages from the Linux kernel. This allows our process to store more data in these virtual pages, so we get more memory. While the system call doesn’t trigger a full thread context switch, it still causes an expensive privilege-mode transition from user to kernel-space, which introduces unpredictable latency jitter into the hot path.

### Upfront Memory Allocation
To achieve deterministic latency safety, this server completely bans dynamic allocations within the execution loop. The server allocates `N` connections worth of heap memory up front during the application boot phase. Here’s why that’s helpful:
- **Amortized System Calls:** The system call tax is paid exactly once at startup rather than intermittently as more users connect and as the connection table grows in size.
- **Fragmentation Mitigation:** Because STL constructs (like `std::string` or `std::vector`) allocate implicitly during runtime, their interleaved execution can fragment the heap, isolating chunks and breaking continuity. But since we allocate out a single pre-reserved heap block, those initial `N` connection states will be physically contiguous in RAM. Even as the dynamic connection table grows, it'll continue to stay physical contiguous in DRAM. This results in optimal hardware prefetching efficiency when iterating over the connection table. 

Below is an image comparing allocating many individual connection objects vs allocating all of those connections with one call. As you can see, doing one contiguous allocation is many times faster, which hopefully gives you an idea of why it's more efficient.

<img width="559" height="134" alt="arena-allocator-ex" src="https://github.com/user-attachments/assets/8db8a703-4ae6-4428-b035-ee4bbaee4bd4" />

## Memory Layout Optimizations
<img width="384" height="266" alt="image" src="https://github.com/user-attachments/assets/f2fe00a3-b080-422a-8120-2bd45ff0fe32" />

Above is the old memory layout of how we represented connections in our application. It’s an early prototype and had a lot of issues that prevented it from being cache friendly.
- **Severe Memory Bloat:** The network metadata struct `sockaddr_storage` occupies 128 bytes (66% of the total layout), yet remains unused when doing broadcasts.
- **Low Information Density:** Evaluating the connection state involves pulling in 3 cache lines worth of data into L1, and we did it to read the `conn_t::user` pointer. If the connection was unauthenticated (`nullptr`), we’d discard the connection. This leaves 96% of the bytes untouched after fetching them, which is an inefficient use of memory bandwidth.
- **Implicit Compiler Padding:** The fields were organized naively as small scalar fields were placed before structs like `std::vector`, which hold pointers. This caused the compiler to inject padding bytes to satisfy memory alignment requirements.

To maximize information density in hot loops, we had to strip and refactor the structs. First we have to remove the `sockaddr_storage` field. This can be calculated on-demand via `getpeername()` or stored in a cold lookup table. The `user_t::password` field was stripped as well, as it was only accessed during the authentication phase. Then the three 1-byte boolean flags were compressed into a single 8-bit bitmask managed by a C++ scoped enum class (`ConnFlags`). Finally the fields were reordered to minimize compiler injected padding bytes. 

## Array of Structures (AoS) vs Struct of Arrays (SoA)
Following the aforementioned improvements in the memory layout, we implemented and profiled two competing data layouts. A compact Array of Structures (AoS) or a Structure of Arrays (SoA).

### Approach 1: Compact Array of Structs (AoS)
<img width="290" height="237" alt="aos-example" src="https://github.com/user-attachments/assets/529a6af5-325f-465c-be7c-20a3001322aa" />

Consider the above flattened layout. It eliminates pointer chasing and each cache line has about 1.4 `conn_t` objects (higher information density). The main issue is that large containers like `std::string` and `std::vector` still occupy about 80 bytes of metadata, and hide their actual payloads behind heap pointers.

### Approach 2: Struct of Arrays (SoA)
<img width="403" height="221" alt="AoS-example" src="https://github.com/user-attachments/assets/8382803b-6f16-4f86-be7e-036f662da351" />

For maximum hot loop performance, split the states entirely so that each state has its array of values. When accessing `user_ids[i]` and `flags[i]`, we're loading two different cache lines into L1/L2:
- **Cache Line A:** Consists of `flags[i]` to `flags[i+63]`.
- **Cache Line B:** Consists of `user_ids[i]` to `user_ids[i+15]`.

But why SoA over AoS? It comes down to how efficiently we use the CPU cache using operations like broadcasting. During a broadcast the system must check the state of every connection, but only a subset will actually receive data.

In an AoS design, data fields are grouped by connection. When iterating through connections to check their status, the CPU is forced to load unrelated data into the cache alongside the status flags. If a single connection structure (`conn_t`) is 89 bytes, loading it will span two 64-byte cache lines (128 bytes total). If the CPU reads a 1-byte status flag and finds the connection is unauthenticated, it skips and discards the `conn_t` struct. Meaning the 127 bytes of fetched data are immediately discarded and basically unused. In the worse case, thousands of connections are unauthenticated, so the CPU repeatedly wastes bandwidth fetching usernames and buffer metadata, only to throw it away. Worse, loading in these large, skipped structures evict other useful data from L1/L2 caches.

With SoA, identical fields are grouped together into contiguous arrays. Instead of loading an entire connection, the CPU first loads the array containing status flags. A single 64-byte cache line holds the status of 64 separate connections. If the CPU reads a flag and skips a connection, no bandwidth is wasted. The 63 remaining flags are still useful and sit in L1 ready to help us evaluate the next 63 connections before requiring another trip to DRAM. Even if all 64 connections are unauthenticated, the cache line was still 100% utilized for its intended purpose. By transitioning to SoA, we get 3 main advantages:
- **Fewer Cache Misses:** The CPU evaluates more connections per cache miss since the information density is increased massively.
- **Drastically Reduced Memory Bandwidth:** By omitting unrelated fields (e.g., username and buffers) during the initial status check, the system stops pulling unnecessary data through the memory bus.
- **Zero Cache Pollution:** SoA prevents skipped connections from evicting useful data from L1/L2, as every byte fetched contributes directly to useful work.

## Empirical Profiling: AoS vs SoA
The following metrics were obtained by Google Benchmark, that the simulated world and p2p broadcasts hot loops at $N=10000$ and $N=100,000$ authenticated connections. The authenticated (AUTH) denotes that all connections are authenticated in a given broadcast benchmark whilst MIXED indicates an unpredictable distribution of authenticated and unauthenticated slots.

<img width="549" height="259" alt="table-1" src="https://github.com/user-attachments/assets/6e13db2a-1965-4fbf-99b3-b685725e94ee" />

<img width="559" height="288" alt="table-2" src="https://github.com/user-attachments/assets/229aae85-0697-43f2-a838-b3b0f2458642" />

The benchmarks confirm that SoA achieves lower L1 d-cache miss rates across all categories, further reinforcing the discussions and explanations we had previously in this document. Interestingly, during world broadcasts, the MIXED state benchmarks display lower branch misprediction rates than the AUTH benchmarks. Logically, the AUTH benchmarks should allow near perfect branch prediction whilst a random distribution (MIXED) should cause more mispredictions. 

## E2E Telemetry and Latency Instrumentation
To validate the runtime performance of the server beyond isolated in-memory microbenchmarks, a custom load tester was developed. This load tester is just a non-blocking single-threaded event loop, just our server, but this time it forces test clients to connect, register, login, and ultimately send broadcasts. It works in phases, e.g., the `REGISTER_ALL` phase forces all N connections to send user registration requests and wait for server responses. Each phase measures the overall latency it takes to run the entire phase, and the average latency for a connection to complete its task.

Let E2E latency ($l$) be defined as the elapsed duration from the moment the sending client finishes sending the message into the TCP socket to the moment the last client receives the message from the server. Mathematically, $l=t1-t0$, where:
- $t_{0}$: The timestamp recorded immediately after the sending client finishes its write.
- $t_{1}$: The timestamp recorded after the last recipient of the broadcast has received the full message from the server.

<img width="494" height="46" alt="telemetry-map" src="https://github.com/user-attachments/assets/7ec08a25-0797-4b9e-a8d7-e8bcfb78eb93" />

To prevent clock skew from introducing statistical anomalies, all artificially created clients run on local hosts. We’ll use high resolution hardware timers. The tracking system maintains a global unordered map that maps the username of the sender to the most recent message they sent. Here’s how we cleverly calculate broadcast latency:
1. **Transmission:**  When an automated client sends a message, a tracking record is created. Record $t_{0}$. For P2P private messages, `expected_count` is set to 2 as the message will be sent to the sender (as an ACK) and to the recipient. For a world broadcast, `expected_count` is set to the total number of authenticated clients $A$.
2. **Reading:** As soon as any simulated client worker gets the message, record $t_{1}$ before any parsing or extra checks. Then increment the `current_count`. As more clients receive the message, the `current_count` gets larger until the condition `current_count == expected_count` is true. Once this condition is satisfied, latency is calculated as $l=t1-t0$.

**Note: Message Collisions**
If a simulated client sends Broadcast B whilst the system is still waiting on the final receivers for Broadcast A, mapping strictly by `sender_username` means that Broadcast B will wipe out the tracking state of Broadcast A. This just means we'll never calculate the latency for Broadcast A. Ideally, to avoid wasting our time, we’ll have a simulated client wait until the previous broadcast is finished before sending the next one. You can do this by preventing your client from broadcasting when the `current_count < expected_count`.

### Issues: Non-linear Scaling
Performance measurements indicate that broadcast latency increases non-linearly as the number of connected clients grows. A 262-byte broadcast to 10,000 clients completed in approximately 89 ms, while the same broadcast to 25,000 clients required approximately 313 ms. Future work includes a deeper look at cache behavior, network I/O overhead, and memory access patterns to better understand the scaling characteristics of the system.

## Microbenchmarks vs Real-World Networks
Our Google Benchmarks strictly measure user-space memory manipulation times, and therefore don’t consider the time taken to transmit data across a network. Our microbenchmark measured around ~11.8 ms to do a world broadcast copy operation for $N=100,000$ connections. When measuring latency via our E2E load tester, a 262-byte packet broadcasted to N=100000 active loop-back sockets completed within ~89 ms. This time represents the time spent traversing through the Linux kernel’s network stack. On a true physical network interface card (NIC), across distributed machines, with transmission delays and other factors, the world broadcast latency could easily reach an estimated 200-300ms.

# Contributions
All contributions are welcome. To maintain repository hygiene, a deterministic commit history, and code quality, please adhere to the following protocol:
* **Issue Alignment:** Before writing code, locate an open issue or open a new one to discuss your intended implementation. Unsolicited Pull Requests targeting undocumented modifications may be deferred.
* **Workflow:** Fork the repository (direct branch creation within the main repository is restricted to core maintainers).
> * Implement your modifications within a well-named feature branch on your fork.
> * Submit a Pull Request (PR) targeting the `main` branch of the upstream repository.
* **Validation Gates:** Even if local compilation succeeds, all Pull Requests must successfully pass our automated CI/CD pipeline verification suites (covering compilation verification, static analysis, unit/integration testing, and containerization staging).
* **Merge Protocol (Strict Squash Policy):** To preserve a clean, linear project history, all approved Pull Requests must be Squashed and Merged. This condenses intermediate, iterative commits into a single, cohesive, atomic commit on the `main` branch.
* **Archival:** Closed and merged Pull Requests will remain archived within the repository for future technical reference, debugging regression runs, and architectural lineage tracking.

# Acknowledgements and The Future
This section is to acknowledge the various resources and people that made this project possible. And also it’s a reflection on my own thoughts and goals. This is the end of the technical talk and actual documentation needed for you to get started on this project.

## Technical & Academic Credits

### Literature and Core Theory
- **Computer Systems: A Programmer’s Perspective (CS:APP) by Bryant and O’Hallaron** – The primary catalyst for my interest in computer architecture and low level software.
- **Computer Networking: A Top Down Approach (8th Ed.) By Kurose and Ross** – Really helped me make my understanding of HTTP, TCP, and UDP more concrete.
- **LearnCPP.com by Alex Pomeranz** – An invaluable resource and reference that helped me relearn C++ within 2-3 months. Honestly, amazing otherwise I would have had to read another giant book.
- **Build Your Own Redis by James Smith** – The first resource I read before anything, and at the time I was vastly unprepared. Over time, I began seeing more of the ideas presented in this book in places like CS:APP, async-await, operating systems, etc. The architectural inspiration behind the single-threaded, non-blocking event loop was from this book. Whilst the general skeleton of the loop and concepts were gained from this book, the entire application layer, protocol, etc. were all made by me.

### Optimization Principles
- **Scott Meyers (Cpu Caches and Why You Should Care)** – Helped me review CPU caches, cache lines, false sharing, AoS vs SoA, and started my descent down into optimizations.
- **Mike Acton (Data-Oriented Design)** – Very good for learning data-oriented design and low level practices. 
- **Chandler Carruth (CppCon 2015)** – Introduced me to how to microbenchmark and use Google Benchmark. Also his talk on algorithmic efficiency was good too.

### Institutional Mentorship
- **Dr. Martin Swany, Indiana University Bloomington** – Taught me distributed systems and allowed me to make this as a course project. He was also good at teaching distributed systems, TCP/IP model, etc.
- **Jeremy Musser, Indiana University Bloomington** – My instructor for Computer Architecture and Operating Systems. I got really good at both of those within these past 9-10 months, and also he inspired me to dive into CS:APP.

## Retrospective and Future Horizons
Throughout 2025 and into 2026, my focus shifted away from the high level abstractions of traditional web development. I became more interested in the constraints of High-Performance Computing (HPC), Quantitative Finance infrastructure, distributed systems, and low latency systems programming. I was even interested in embedded systems and hardware at some point, though that was a little before Fall 2025.

Driven by competitive peers, mentors, and an interest with mission-critical, zero failure software engineered at institutions like NASA, SpaceX, National Labs, and hardware firms, this project was made to test my limits. Computer Science is awesome, but humbling. There are so many impressive people out there: IMO gold medalists, prodigies who’ve been at it since middle or high school, people working at prestigious companies, and students from top schools. It’s incredibly easy to feel mediocre. 

That’s one of the reasons I created this project, and why I changed, as I want to prove to myself and to others that I can stand with the best of the best. That I can create something impressive in my field. The TCP messaging server represents a beginning, not an end. Moving forward, my goals involve:
- **Advanced Systems:** Future projects will be more complex, focusing on topics like concurrency, computer architecture, OS, and distributed systems. Of course, you’ll still see me doing web development, but any personal projects will need to have a good level of complexity or learning something new.
- **Open Source and Public Involvement:** Soon I will start trying to do open source contributions, and join civic tech organizations or fellowships to apply by skills to real world organizations. I may also join hackathons as well. I want to meet new people, experience new things, and contribute my skills to a greater good.

Well that’s the plan at least. I refine my skills so that I can contribute to more complex and important projects. Building software that can solve meaningful problems, and hopefully even a century from now, I can tell myself that I made a difference.

