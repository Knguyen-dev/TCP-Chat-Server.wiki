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
Our Google Benchmarks strictly measure user-space memory manipulation times, and therefore don’t consider the time taken to transmit data across a network. Our microbenchmark measured around ~11.8 ms to do a world broadcast copy operation for N=100,000 connections. When measuring latency via our E2E load tester, a 262-byte packet broadcasted to N=10,000 active loop-back sockets completed within ~89 ms. This time represents the time spent traversing through the Linux kernel’s network stack. On a true physical network interface card, across distributed machines with transmission delays and other factors, the world broadcast latency could easily reach an estimated 200-300ms.