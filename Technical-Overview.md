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