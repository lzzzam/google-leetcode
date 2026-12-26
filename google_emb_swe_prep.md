# Google Embedded SWE Interview Master Plan (C Track)

**Interview Date:** January 7 (14 Days)  
**Language:** C (`stdint.h`, `stdbool.h`, `stddef.h`, `limits.h`)  
**Profile:** Senior Embedded Software Engineer (8 YoE)  

## Evaluation Criteria

- **Problem solving:** Clarify requirements, define assumptions, identify edge cases, and choose an appropriate C solution efficiently.
- **Code quality:** Produce clean, complete, bug-free C code with clear control flow and small, testable helpers.
- **Edge-case handling:** Validate null pointers, bounds, lengths, alignment, integer overflow, unsigned conversion, and off-by-one conditions.
- **Communication:** Explain the design before coding and narrate trade-offs involving embedded constraints.
- **Complexity:** State time and space complexity explicitly for call stack, heap, static storage, and caller-provided buffers.
- **Testing:** Dry-run normal, boundary, and failure cases; verify wrap-around, empty/full states, and hardware error conditions.

## High-Yield C Coding Topics

- **Bit Manipulation & Endianness:** Setting/clearing/toggling bit ranges, counting set bits (`__builtin_popcount` vs. Kernighan's algorithm), power-of-two checks, swapping endianness, and packing/unpacking struct fields or protocol frames (like ISO 7816, I2C, or USB work).
- **Circular (Ring) Buffers & Producer-Consumer Queues:** Implementing fixed-size ring buffers using head/tail indices or pointers, handling full/empty distinction cleanly without modulo bottlenecks, and avoiding integer overflow.
- **Custom Memory Allocators & Pointer Arithmetic:** Writing a simple slab/pool allocator, aligned `malloc`/`free` wrapper using pointer arithmetic and storing the original pointer offset, or implementing overlap-safe `memmove`.
- **State Machines & Stream Parsing:** Parsing continuous byte streams (for example, UART frames with start/end delimiters, escape characters, and CRC/checksums) using clean table-driven or `switch`-based state machines.
- **Classic Array, String & Linked List Patterns:** Sliding window, two pointers, binary search on sorted/rotated arrays, reversing linked lists, and cycle detection—all implemented safely in C without off-by-one bugs or buffer overruns.

---

# Part 1: High-Probability Core Topics

## 0. Time & Space Complexity (Big-O for Embedded C)
*Always state Time and Space complexity during **Design** and **Test**. In embedded C, always break Space Complexity into **Call Stack**, **Heap**, and **Static/Caller Buffer** RAM.*

- [ ] **Time Complexity (Speed)**
  - **$O(1)$:** Direct array index, bitmasking, ring buffer push/pop.
  - **$O(\log N)$:** Binary search (input halved each step).
  - **$O(N)$:** Single pass over an array/string/list; BFS/DFS visiting each grid cell or node once.
  - **$O(N \log N)$:** Sorting (`qsort`, merge sort).
  - **$O(N^2)$:** Nested loops comparing every pair (optimize using sliding window or lookup arrays).
- [ ] **Space Complexity (Memory)**
  - **Call Stack vs. Heap:** Recursive DFS uses $O(\text{depth})$ **stack** frames (risks stack overflow on small MCU stacks). Iterative BFS uses $O(W \times H)$ **heap/static** RAM in the worst case.
  - **In-Place ($O(1)$ auxiliary space):** Modifying input bits/arrays directly instead of allocating a separate `visited` array.
- [ ] **AI Prompt:** *"Give me 5 short C code snippets with loops, bit shifts, and binary search, and quiz me on their Big-O time and stack/heap space complexity."*

---

## 1. Bit Manipulation & Byte-Packed Data *(Top #1 Priority)*
- [ ] Set, clear, toggle, and read single bits (`1U << n` — always shift unsigned types to avoid UB)
- [ ] Extract and insert multi-bit fields across byte boundaries
- [ ] Handle bit ordering (MSB-first vs. LSB-first) and endianness conversion
- [ ] Count set bits (`n &= (n - 1)`) and check powers of two
- [ ] Implement bit-level grid indexing (`byte_idx = pos / 8`, `bit_offset = pos % 8`)

## 2. 2D Grids, Binary Trees & Graph Traversals (BFS / DFS)
- [ ] Pass flat 2D arrays cleanly (`uint8_t *grid, size_t rows, size_t cols` via `grid[r * cols + c]`)
- [ ] Implement **iterative BFS** with a queue (flood fill, shortest path, tree level-order traversal)
- [ ] Implement **iterative DFS** with an explicit stack (avoid deep recursion to prevent stack overflow)
- [ ] Represent graphs in C (Adjacency Matrix `uint8_t adj[V][V]` vs. Adjacency List) and run Topological Sort (Kahn's BFS)

## 3. Circular Buffers (Ring Buffers) & Static Queues
- [ ] Build a fixed-size FIFO queue with `head`, `tail`, and `count` (or power-of-2 bitmasking)
- [ ] Handle wrap-around, full, empty, and overwrite-oldest states without off-by-one bugs

## 4. Pointers, Raw Memory, Strings & Byte-Stream Parsing
- [ ] Modify linked lists in-place using double pointers (`Node **head`)
- [ ] Write `memcpy`, `memmove` (handling overlapping buffers safely), and `memset` from scratch
- [ ] Manipulate C strings in-place (null-terminator safety, avoiding non-reentrant `strtok`)
- [ ] Parse raw byte streams and TLV (Type-Length-Value) packets with strict bounds and integer overflow checks

## 5. Sliding Window, Binary Search & Embedded Concurrency (8 YoE Depth)
- [ ] **Sliding Window / Two Pointers:** Process sensor streams in $O(N)$ time and $O(1)$ extra space
- [ ] **Binary Search:** Overflow-safe midpoint (`left + (right - left) / 2`), first/last occurrence bounds, and integer math without FPU
- [ ] **Deterministic Memory & Concurrency:**
  - Implement a fixed-size block memory pool (intrusive free list, $O(1)$ alloc/free, zero fragmentation)
  - Implement a lock-free Single-Producer / Single-Consumer (SPSC) ring buffer (ISR writer + main loop reader)
  - Explain `volatile` (prevents compiler caching) vs. atomics/memory barriers (prevents race conditions)

---

# Part 2: Most Common Real-World Embedded Interview Problems
*Practice these applied C problems—they directly reflect Google's embedded interview style.*

### 1. Flood Fill on a 1-Bit Packed Binary Image *(Confirmed from Google Prep Video)*
- **Problem:** Given a 1-bit-per-pixel image in a `uint8_t` array (8 pixels/byte, MSB on the left, arbitrary width with unused padding bits on the right edge), implement `flood_fill(x, y, new_color)` using iterative BFS.
- **AI Prompt:** *"Act as a Google interviewer and give me the packed binary image flood fill problem in C. Wait for my clarifying questions and code before showing the solution."*

### 2. Peripheral Block-Read Wrapper (`read_bytes` over 512-byte `hw_read`) *(Reported Google Question)*
- **Problem:** Given `size_t hw_read(uint8_t *buf)` that always reads up to 512 bytes, write a stateful wrapper `size_t read_bytes(reader_t *state, uint8_t *out, size_t count)` that returns arbitrary `count` bytes across calls without losing leftover bytes or using `malloc`.
- **AI Prompt:** *"Give me a C coding interview problem to implement a `read_bytes` wrapper over a 512-byte hardware block `read` API using a state struct and zero `malloc`."*

### 3. Arbitrary Bit-Stream Packer & Unpacker (`write_bits` / `read_bits`)
- **Problem:** Pack and unpack variable-bit-width fields (1 to 32 bits) into a contiguous `uint8_t` buffer across byte boundaries.
- **AI Prompt:** *"Give me a C problem to implement `write_bits` and `read_bits` that pack/unpack arbitrary bit widths across byte boundaries in a `uint8_t` buffer."*

### 4. Aligned Memory Allocator (`aligned_malloc` / `aligned_free`) & Fixed Block Pool
- **Problem:** Implement `aligned_malloc(size, alignment)` / `aligned_free(ptr)` for DMA/cache-line alignment using `uintptr_t` bitmasking, OR a fixed-size static block pool (`pool_init`, `pool_alloc`, `pool_free`).
- **AI Prompt:** *"Give me a C problem to implement `aligned_malloc` and `aligned_free` for power-of-2 alignments on top of `malloc`, and quiz me on pointer math."*

### 5. Overlap-Safe `memmove` & Lock-Free SPSC Ring Buffer
- **Problem:** Implement `void* my_memmove(void *dest, const void *src, size_t n)` handling overlapping memory, and design a lock-free SPSC ring buffer shared between a UART ISR and main loop.
- **AI Prompt:** *"Give me a C problem to implement `my_memmove` from scratch and explain all pointer overlap edge cases."*

### 6. Stateful UART Packet Parser (FSM)
- **Problem:** Parse a byte-by-byte stream (`[SYNC][TYPE][LEN][PAYLOAD...][CRC]`) using an `enum` + `switch` state machine while safely rejecting corrupted `LEN` values.
- **AI Prompt:** *"Give me a C problem to write a byte-by-byte UART packet parser state machine that handles corrupted headers and buffer limits safely."*

---

# Part 3: Focused LeetCode Practice Bank (16 High-Yield Problems)
*Do only these 16 problems in C. Avoid recursion (use an explicit stack or queue) and narrate stack vs. heap usage.*

### Bit Manipulation & Byte Packing
- [ ] **190. Reverse Bits** *(Easy)* — Bit shifting, masking, and MSB-to-LSB mapping
- [ ] **191. Number of 1 Bits** *(Easy)* — Brian Kernighan’s trick (`n &= (n - 1)`)
- [ ] **393. UTF-8 Validation** *(Medium — Top Embedded Pick)* — Variable-length byte packet bitmasking

### 2D Grids, Trees & Graphs (Iterative BFS / DFS)
- [ ] **733. Flood Fill** *(Easy — Exact match to video)* — Iterative BFS with a queue
- [ ] **200. Number of Islands** *(Medium — Top Google Pick)* — Iterative BFS/DFS with in-place marking
- [ ] **1091. Shortest Path in Binary Matrix** *(Medium)* — Unweighted grid BFS with a custom C queue
- [ ] **102. Binary Tree Level Order Traversal** *(Medium)* — Iterative BFS queue on trees
- [ ] **98. Validate Binary Search Tree** *(Medium)* — Iterative DFS using an explicit pointer stack
- [ ] **207. Course Schedule** *(Medium — Top Graph Pick)* — Graph adjacency list + Kahn's topological sort

### Circular Buffers & Queues
- [ ] **622. Design Circular Queue** *(Medium — Must-Do)* — Core embedded ring buffer implementation
- [ ] **346. Moving Average from Data Stream** *(Easy)* — Sensor-filtering ring buffer ($O(1)$ running sum)

### Pointers, Strings, Sliding Window & Binary Search
- [ ] **206. Reverse Linked List** *(Easy)* — Iterative pointer manipulation
- [ ] **19. Remove Nth Node From End of List** *(Medium)* — Double pointers (`struct ListNode**`)
- [ ] **8. String to Integer (atoi)** *(Medium)* — Stream parsing + 32-bit integer overflow defense
- [ ] **209. Minimum Size Subarray Sum** *(Medium)* — Zero-allocation sliding window ($O(N)$ time / $O(1)$ space)
- [ ] **34. Find First and Last Position of Element in Sorted Array** *(Medium)* — Overflow-safe binary search bounds

---

# Part 4: Interview Execution Rules (45-Minute Flow)

1. **Clarify (~5 mins):** Ask about max input bounds, signedness, byte/bit alignment, and whether heap allocation is allowed. Confirm with a small example.
2. **Design (~5–8 mins):** Propose a clean working solution, state **Time** and **Space complexity (Call Stack vs. Heap/Static RAM)**, and get interviewer buy-in before coding.
3. **Write (~20–25 mins):** Write complete C code (no pseudocode). Isolate bit/index math into small helper functions (`get_bit`, `set_bit`). Speak out loud as you type.
4. **Test (~5–7 mins):** Dry-run line by line with normal and edge cases (null pointers, 0-length, integer overflow, byte boundaries, full buffers).

> **Daily Drill Rule:** Practice in a **plain text document** (no autocomplete or compiler) aiming for **2 problems in 45 minutes**.
