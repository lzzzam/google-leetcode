# Google Embedded SWE Interview Prep (C Track)

**Target Date:** January 7  
**Language:** C (`stdint.h`, `stdbool.h`, `stddef.h`)  
**Profile:** Senior Embedded Engineer (8 YoE)  

---

## Foundation: Time & Space Complexity (Big-O for Embedded C)
*Interviewers always ask for this during the Design and Test steps. In embedded C, always break Space Complexity into **Stack**, **Heap**, and **Static/Caller Buffer** usage.*

- [ ] **How to Estimate Time Complexity (Speed)**
  - **$O(1)$ Constant:** Direct array index, bitmasking, ring buffer push/pop (runtime does not grow with input size $N$).
  - **$O(\log N)$ Logarithmic:** Input is cut in half each step (Binary Search, Heap push/pop).
  - **$O(N)$ Linear:** Single loop over an array, string, or linked list; BFS/DFS visiting each grid cell once ($N = \text{rows} \times \text{cols}$).
  - **$O(N \log N)$ Linearithmic:** Efficient sorting (`qsort`, merge sort).
  - **$O(N^2)$ Quadratic:** Nested loops comparing every pair of items (often too slow—look for a sorting, sliding window, or hash-map optimization).
- [ ] **How to Estimate Space Complexity (Memory)**
  - **Auxiliary Space:** Extra RAM your function allocates beyond the input buffer.
  - **Call Stack vs. Heap:** Recursive functions use $O(\text{depth})$ **stack** frames (dangerous on small MCU stacks). An iterative BFS queue uses $O(W \times H)$ **heap/static** RAM in the worst case.
  - **In-Place ($O(1)$ space):** Modifying the input array/bits directly instead of allocating a separate `visited` array.
- [ ] **AI Practice Prompts:**
  - *"Explain the Time and Stack/Heap Space complexity of recursive DFS vs. iterative BFS on a $W \times H$ grid."*
  - *"Give me 5 short C code snippets with loops, bit shifts, and binary search, and quiz me on their Big-O time and space complexity."*

---

## Priority 1: Highest Probability (Core C + Embedded)
*Master these first—they combine standard Google algorithms with low-level C constraints.*

### 1. Bit Manipulation & Byte-Packed Data
- [ ] Set, clear, toggle, and read single bits (`1U << n` — always use unsigned types)
- [ ] Extract and insert multi-bit fields across byte boundaries
- [ ] Handle bit ordering (MSB-first vs. LSB-first) and endianness conversion
- [ ] Count set bits (`n &= (n - 1)`), find highest/lowest set bit, and check powers of two
- [ ] Implement bit-level grid indexing (`byte_idx = pos / 8`, `bit_offset = pos % 8`)
- **LeetCode Practice:**
  - [ ] **190. Reverse Bits** *(Easy)* — Bit shifting, masking, and MSB-to-LSB mapping
  - [ ] **191. Number of 1 Bits** *(Easy)* — Brian Kernighan’s bit-clearing trick (`n &= (n - 1)`)
  - [ ] **338. Counting Bits** *(Easy)* — Bit manipulation + $O(N)$ DP
  - [ ] **393. UTF-8 Validation** *(Medium — Top Embedded Pick)* — Parsing variable-length byte packets via leading bitmasks
  - [ ] **89. Gray Code** *(Medium)* — Hardware rotary-encoder bit pattern (`i ^ (i >> 1)`)
  - [ ] **136. Single Number** / **137. Single Number II** *(Easy / Medium)* — XOR and 32-bit bit-position counting
- **AI Practice Prompts:**
  - *"Give me a C coding interview problem: implement Flood Fill on a 1-bit-per-pixel packed binary image where width is not a multiple of 8 (right-edge padding) and MSB is on the left."*
  - *"Give me a C problem to write `write_bits(uint8_t *buf, size_t bit_offset, uint8_t num_bits, uint32_t value)` that packs arbitrary bit-width fields across byte boundaries."*

### 2. 2D Grids & Graph Traversals (BFS / DFS)
- [ ] Pass flat 2D arrays cleanly (`uint8_t *grid, size_t rows, size_t cols`)
- [ ] Implement **iterative BFS** with a queue (flood fill, shortest path, island count)
- [ ] Implement **iterative DFS** with an explicit stack (avoid recursion to prevent stack overflow)
- [ ] Track visited states in-place when possible to save RAM
- **LeetCode Practice:**
  - [ ] **733. Flood Fill** *(Easy — Exact match to video)* — Solve iteratively with a queue, then try with a 1-bit packed grid
  - [ ] **200. Number of Islands** *(Medium — Top Google Pick)* — Iterative BFS/DFS with in-place state marking
  - [ ] **1091. Shortest Path in Binary Matrix** *(Medium)* — Unweighted grid BFS with a custom C queue struct
  - [ ] **994. Rotting Oranges** *(Medium)* — Multi-source BFS (signal propagation)
  - [ ] **130. Surrounded Regions** *(Medium)* — Boundary-triggered traversal with in-place marking
- **AI Practice Prompts:**
  - *"Give me a C problem to find the shortest path in a 2D binary obstacle grid using iterative BFS and a static queue (no `malloc`)."*
  - *"Give me a C problem to count connected components (islands) in a 2D sensor grid without using recursion."*

### 3. Circular Buffers (Ring Buffers) & Static Queues
- [ ] Build a fixed-size FIFO queue with `head`, `tail`, and `count` (or power-of-2 bitmasking)
- [ ] Handle wrap-around, full, and empty states, plus overwrite-oldest mode
- **LeetCode Practice:**
  - [ ] **622. Design Circular Queue** *(Medium — Must-Do)* — Core embedded ring buffer implementation
  - [ ] **641. Design Circular Deque** *(Medium)* — Double-ended head/tail wrap-around index math
  - [ ] **346. Moving Average from Data Stream** *(Easy)* — Sensor-filtering ring buffer with $O(1)$ running sum
- **AI Practice Prompt:**
  - *"Give me a C problem to implement a circular byte buffer supporting `push`, `pop`, `peek`, and `free_space` using a caller-provided static array."*

### 4. Pointers, Raw Memory & Protocol Parsing
- [ ] Modify linked lists in-place using double pointers (`Node **head`)
- [ ] Write `memcpy`, `memmove` (handling overlapping buffers), and `memset` from scratch
- [ ] Parse byte streams and TLV (Type-Length-Value) packets with strict bounds checking
- **LeetCode Practice:**
  - [ ] **206. Reverse Linked List** *(Easy)* — Clean iterative pointer manipulation
  - [ ] **19. Remove Nth Node From End of List** *(Medium)* — Double pointers (`struct ListNode**`) and offset pointers
  - [ ] **8. String to Integer (atoi)** *(Medium)* — Whitespace/sign parsing + 32-bit integer overflow checks
  - [ ] **443. String Compression** *(Medium)* — In-place read/write pointer encoding with $O(1)$ extra space
- **AI Practice Prompts:**
  - *"Give me a C problem to implement `my_memmove` from scratch and handle overlapping source and destination pointers safely."*
  - *"Give me a C problem to parse a stream of TLV (Type-Length-Value) packets from a `uint8_t` buffer while defending against malformed/truncated lengths."*

### 5. Sliding Window & Two Pointers (Zero-Allocation Stream Processing)
- [ ] Process sensor streams or arrays in $O(N)$ time and $O(1)$ extra space
- [ ] Compute moving averages, debounce noisy signals, or find subarrays meeting a threshold
- **LeetCode Practice:**
  - [ ] **26. Remove Duplicates from Sorted Array** *(Easy)* — In-place read/write pointer filtering
  - [ ] **209. Minimum Size Subarray Sum** *(Medium)* — Continuous stream sliding window in $O(N)$ time / $O(1)$ space
  - [ ] **485. Max Consecutive Ones** / **1004. Max Consecutive Ones III** *(Easy / Medium)* — Signal uptime and fault tolerance windows
- **AI Practice Prompt:**
  - *"Give me a C problem to compute a sliding-window moving average over a stream of `int16_t` sensor samples in $O(1)$ time per sample without floating-point math."*

---

## Priority 2: Senior Embedded Systems & Core Algorithms
*Expected at 8 YoE—proactively discuss these trade-offs during Clarify and Test phases.*

### 6. Deterministic Memory Management
- [ ] Implement a fixed-size block memory pool (intrusive free list, $O(1)$ alloc/free, zero fragmentation)
- [ ] Analyze stack vs. heap vs. `.bss`/`.data` placement and worst-case memory footprint
- [ ] Account for struct padding, alignment faults, and integer overflow (`size_t`, `uint32_t`)
- **AI Practice Prompts:**
  - *"Give me a C problem to implement a fixed-size block memory allocator (`pool_init`, `pool_alloc`, `pool_free`) backed by a static `uint8_t` buffer."*
  - *"Give me a C problem to implement an aligned `aligned_malloc` and `aligned_free` wrapper on top of standard `malloc`."*

### 7. Concurrency, ISRs & Synchronization
- [ ] Implement a lock-free Single-Producer / Single-Consumer (SPSC) ring buffer
- [ ] Explain `volatile` (prevents compiler caching) vs. atomics/memory barriers (prevents race conditions)
- [ ] Compare mutexes, semaphores, spinlocks, and critical sections (deadlocks & priority inversion)
- **LeetCode Practice:**
  - [ ] **1114. Print in Order** *(Easy)* — Mutexes, condition variables, or semaphores in C (`pthread.h` / `semaphore.h`)
  - [ ] **1188. Design Bounded Blocking Queue** *(Medium)* — Thread-safe producer-consumer circular buffer
- **AI Practice Prompt:**
  - *"Give me a C problem to design a lock-free SPSC ring buffer shared between a UART ISR (writer) and main loop (reader), and explain where memory barriers or `volatile` are needed."*

### 8. Binary Search, Sorting & Fixed-Point Math
- [ ] Standard binary search + lower/upper bound variations (first/last occurrence)
- [ ] Binary search on monotonic conditions (e.g., minimum buffer size or threshold)
- [ ] Use `qsort()` with overflow-safe custom comparators; write overflow-safe integer math
- **LeetCode Practice:**
  - [ ] **704. Binary Search** *(Easy)* — Overflow-safe midpoint (`left + (right - left) / 2`)
  - [ ] **34. Find First and Last Position of Element in Sorted Array** *(Medium)* — Lower/upper bound binary search
  - [ ] **69. Sqrt(x)** *(Easy — Top Embedded Pick)* — Integer square root without floating-point hardware
  - [ ] **875. Koko Eating Bananas** *(Medium)* — Binary search on the answer space (finding minimum thresholds)
  - [ ] **56. Merge Intervals** *(Medium)* — `qsort()` with custom comparator + memory range merging
- **AI Practice Prompt:**
  - *"Give me a C problem to implement an integer square root `uint32_t isqrt(uint32_t x)` using binary search without floating-point operations."*

### 9. Finite State Machines (FSMs) & Hardware Debouncing
- [ ] Design clean event-driven state machines using `enum` + `switch` or function pointer tables
- [ ] Implement multi-channel GPIO button debouncing using bitwise vertical counters
- **LeetCode Practice:**
  - [ ] **65. Valid Number** *(Hard)* — Pure Finite State Machine (FSM) design
- **AI Practice Prompt:**
  - *"Give me a C problem to implement a UART frame parser state machine (SYNC -> LENGTH -> PAYLOAD -> CRC) that handles corrupted bytes and resets cleanly."*

---

## Priority 3: Advanced Topics (If Time Permits)
*Cover after Priorities 1 and 2 are solid to handle harder follow-up questions.*

- [ ] **Array-Based Min/Max Heaps:** Flat static array implementation for software timer schedulers or Dijkstra's
  - *LeetCode:* **703. Kth Largest Element in a Stream** *(Easy)*, **621. Task Scheduler** *(Medium)*
  - *AI Prompt:* *"Give me a C problem to implement a software timer scheduler using a static array-based min-heap."*
- [ ] **Space-Optimized Dynamic Programming:** Static 1D rolling arrays to reduce $O(N^2)$ RAM to $O(N)$
  - *LeetCode:* **70. Climbing Stairs** *(Easy)*, **322. Coin Change** *(Medium)*
  - *AI Prompt:* *"Give me a C problem to solve Coin Change (minimum coins) using a static 1D array without dynamic allocation."*
- [ ] **Static Hash Tables:** Fixed-size open-addressing hash map with linear probing
  - *LeetCode:* **1. Two Sum** *(Easy)*, **217. Contains Duplicate** *(Easy)* — Implement using a static open-addressing table in C
  - *AI Prompt:* *"Give me a C problem to implement a fixed-size hash table with linear probing to detect duplicate 32-bit CAN bus IDs."*
- [ ] **Trees & Tries:** Iterative BST validation/traversal and static-pool Tries for prefix routing
  - *LeetCode:* **98. Validate Binary Search Tree** *(Medium — solve iteratively)*, **208. Implement Trie** *(Medium — use static node pool)*
  - *AI Prompt:* *"Give me a C problem to validate a Binary Search Tree iteratively without recursion."*

---

## Interview Execution Checklist (45-Minute Flow)

1. **Clarify (~5 mins):** Ask about max input bounds, signedness, byte/bit alignment, and whether heap allocation is allowed. Confirm with a small example.
2. **Design (~5–8 mins):** Start with a clean working approach, state **Time** and **Space complexity (Stack vs. Heap)**, and get interviewer buy-in before coding.
3. **Write (~20–25 mins):** Write complete C code (no pseudocode). Isolate bit/index math into small helper functions (`get_bit`, `set_bit`). Narrate your logic out loud.
4. **Test (~5–7 mins):** Dry-run line by line with normal and edge cases (null pointers, 0-length, integer overflow, byte boundaries, full buffers).

> **Practice Rule:** Always code in a plain text editor without autocomplete or compiler hints, aiming for **2 medium problems in 45 minutes**.
