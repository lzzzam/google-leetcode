# Embedded C Interview Cheat Sheet: BFS, DFS, Graphs & 2D Grids

### Resources
- [5.1 Graph Traversals - BFS & DFS (Abdul Bari)](https://www.youtube.com/watch?v=pcKY4hjDrxk)

---

## 1. Embedded C Golden Rules
* **No Dynamic Allocation:** Pre-allocate fixed-size arrays (`MAX_NODES`, `MAX_ROWS * MAX_COLS`) instead of calling `malloc`/`free`.
* **Avoid Deep Recursion:** Embedded call stacks are small (often a few KB). Prefer **iterative DFS** with an explicit array stack over recursion.
* **Keep Functions Re-entrant:** Avoid `static` or global buffers inside functions (not thread-safe/ISR-safe). Bundle state into local `struct`s on the stack.
* **Sign-Safe Indexing:** Use signed `int` for grid coordinates and direction offsets (`dr`, `dc`) to prevent unsigned integer underflow (`0 - 1 = 0xFFFFFFFF`).
* **Mark `visited` on Push (CRITICAL):** Always set `visited[next] = true` (or mutate `grid` in-place) **before** pushing into a queue/stack—never when popping. Otherwise, diamond paths push duplicate nodes and overflow fixed-size buffers.

---

## 2. BFS vs. DFS Quick Comparison

| Feature | Breadth-First Search (BFS) | Depth-First Search (DFS) |
| :--- | :--- | :--- |
| **Data Structure** | **Queue (FIFO)** — `head` and `tail` indices (or circular ring buffer) | **Stack (LIFO)** — `top` index array (or call stack via recursion) |
| **Core Mechanism** | Fully **explores** a vertex (visits all its adjacent neighbors) before popping the next vertex from the queue | **Suspends** the current vertex onto a stack the moment a new neighbor is visited, diving deep before backtracking |
| **Tree Equivalent** | **Level-Order Traversal** | **Pre-Order Traversal** |
| **Spanning Tree Edges** | Tree edges + **Cross edges** (edges connecting to already-visited vertices on the same/adjacent level) | Tree edges + **Back edges** (edges pointing to an ancestor already on the stack—indicates a cycle) |
| **Best Use Cases** | **Shortest path** (unweighted), minimum hops, multi-source spread | Reachability, cycle detection, topological sort, connected components |
| **Time Complexity** | $O(V + E)$ for graphs; $O(R \times C)$ for 2D grids | $O(V + E)$ for graphs; $O(R \times C)$ for 2D grids |
| **Space Complexity** | $O(W)$ max frontier width (up to $O(V)$ or $O(R + C)$ on grids) | $O(H)$ max path depth (up to $O(V)$) |

---

## 3. Core Theoretical Concepts
* **Visiting vs. Exploring:**
  * **Visiting** a vertex means arriving at/discovering that node.
  * **Exploring** a vertex means inspecting all of its adjacent neighbors.
  * *BFS* finishes exploring the current vertex completely before moving on. *DFS* pauses exploring the current vertex and immediately starts exploring the newly visited neighbor.
* **Traversal Order Freedom:** You can start BFS or DFS from any vertex and inspect neighbors in any order—both yield valid traversals, though the resulting spanning tree differs.
* **Implicit Graph Modeling (2D Grids):** A 2D grid is a sparse unweighted graph where each cell `(r, c)` is a vertex and 4-way movement defines up to 4 edges ($E \le 4V$).
* **Queue Invariant (Why BFS Finds Shortest Path):** The FIFO queue holds at most two adjacent distance layers (`k` at `head`, `k+1` at `tail`). Every cell at distance `k` is processed before any cell at `k+1`, so the first time a cell is reached is guaranteed to be via the shortest path.
* **Multi-Source BFS:** Seed the queue with **all** starting sources (`dist = 0`) before the `while` loop starts so waves expand simultaneously in lockstep.
* **`visited` Array vs. In-Place Mutation:**
  * Use **in-place mutation** (e.g., `grid[r][c] = 2` or `'0'`) when `grid` is mutable to save $O(R \times C)$ RAM.
  * Use a **`visited` array** (or bitmask) when `grid` is `const` or must remain unmodified.
  * Skip `visited` completely on **Trees** (no cycles).

---

## 4. Reference Implementations & Key Observations in C

### Example A: Graph Reachability (BFS with Adjacency Matrix)
*Checks if `start` can reach `target` in an undirected graph.*

**Key Observations:**
* **Mark `visited` on enqueue, not dequeue:** In diamond-shaped graphs, marking `visited` when popping lets multiple parents push the same node, overflowing a fixed-size queue of length `MAX_NODES`.
* **Handle `start == target` up front:** Checking `if (start == target) return true;` handles isolated single-node queries cleanly without entering the BFS loop.
* **Avoid shadowing loop variables:** Do not redeclare `int n` inside the neighbor loop when `n` is already the function's node-count parameter.

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#define MAX_NODES 32

typedef struct {
    uint8_t data[MAX_NODES];
    uint8_t head;
    uint8_t tail;
} Queue;

static bool write_queue(Queue *q, uint8_t val) {
    if (q->tail >= MAX_NODES) return false;
    q->data[q->tail++] = val;
    return true;
}

static bool read_queue(Queue *q, uint8_t *val) {
    if (q->head == q->tail) return false;
    *val = q->data[q->head++];
    return true;
}

bool can_reach(int n, const int links[][2], size_t num_links, int start, int target) {
    if (start < 0 || start >= n || target < 0 || target >= n) return false;
    if (start == target) return true;

    bool adj[MAX_NODES][MAX_NODES] = {false};
    bool visited[MAX_NODES] = {false};
    Queue q = {.head = 0, .tail = 0};

    for (size_t i = 0; i < num_links; i++) {
        int u = links[i][0], v = links[i][1];
        adj[u][v] = true;
        adj[v][u] = true;
    }

    visited[start] = true;
    write_queue(&q, (uint8_t)start);

    uint8_t curr;
    while (read_queue(&q, &curr)) {
        for (int next = 0; next < n; next++) {
            if (adj[curr][next] && !visited[next]) {
                if (next == target) return true;
                visited[next] = true; // Mark visited BEFORE pushing
                write_queue(&q, (uint8_t)next);
            }
        }
    }
    return false;
}
```

---

### Example B: 2D Grid Shortest Path (Single-Source BFS on `const` Grid)
*Finds minimum steps from `(0Topological Sort (Kahn's BFS), 0)` to `(rows - 1, cols - 1)` around `1` obstacles (`0` = open).*

**Key Observations:**
* **Use signed `int` for coordinates and offsets:** Subtracting `1` from `0` using unsigned types (`uint8_t`/`uint32_t`) wraps around to `255` or `0xFFFFFFFF`.
* **Never mutate parent step counts (`curr.steps++`):** Use `curr.steps + 1` when building neighbor nodes so all 4 directions receive the exact same distance layer.
* **Validate against runtime `rows` and `cols`:** Compare `next.i < rows` and `next.j < cols` rather than `MAX_ROWS`/`MAX_COLS` so the search stays within sub-grid boundaries.
* **Circular ring-buffer optimization:** A BFS wavefront on an $R \times C$ grid never exceeds its perimeter ($R + C$), so a circular buffer of size `MAX_ROWS + MAX_COLS` (`32` nodes instead of `256`) cuts queue RAM by ~87%.

```c
#include <stdbool.h>
#include <stdint.h>

#define MAX_ROWS 16
#define MAX_COLS 16

typedef struct {
    int i;
    int j;
    uint16_t steps;
} Node;

typedef struct {
    Node nodes[MAX_ROWS * MAX_COLS];
    uint32_t head;
    uint32_t tail;
} GridQueue;

static bool write_grid_q(GridQueue *q, Node val) {
    if (q->tail >= MAX_ROWS * MAX_COLS) return false;
    q->nodes[q->tail++] = val;
    return true;
}

static bool read_grid_q(GridQueue *q, Node *val) {
    if (q->head == q->tail) return false;
    *val = q->nodes[q->head++];
    return true;
}

int shortest_path(const uint8_t grid[MAX_ROWS][MAX_COLS], int rows, int cols) {
    if (rows <= 0 || rows > MAX_ROWS || cols <= 0 || cols > MAX_COLS) return -1;
    if (grid[0][0] == 1 || grid[rows - 1][cols - 1] == 1) return -1;
    if (rows == 1 && cols == 1) return 0;

    GridQueue q = {{0}, 0, 0};
    bool visited[MAX_ROWS][MAX_COLS] = {false};
    const int dr[4] = {-1, 1, 0, 0};
    const int dc[4] = {0, 0, -1, 1};

    write_grid_q(&q, (Node){0, 0, 0});
    visited[0][0] = true;

    Node curr;
    while (read_grid_q(&q, &curr)) {
        for (uint8_t k = 0; k < 4; k++) {
            Node next = {curr.i + dr[k], curr.j + dc[k], curr.steps + 1};

            if (next.i >= 0 && next.i < rows &&
                next.j >= 0 && next.j < cols &&
                !visited[next.i][next.j] &&
                grid[next.i][next.j] == 0) {
                if (next.i == rows - 1 && next.j == cols - 1) {
                    return next.steps;
                }
                visited[next.i][next.j] = true;
                write_grid_q(&q, next);
            }
        }
    }
    return -1;
}
```

---

### Example C: Number of Islands — LeetCode #200 (Connected Components Flood Fill)
*Counts how many isolated groups of connected `1`s (land) exist in a grid of `1`s and `0`s (water).*

**Key Observations:**
* **Keep all array writes strictly inside bounds checks:** Never write `visited[next_i][next_j] = true` outside the `if (next_i >= 0 && ...)` block, or border cells will write to `visited[-1][j]` and corrupt stack memory.
* **Water cells (`grid == 0`) do not need `visited` tracking:** The outer loop checks `if (!visited[i][j] && grid[i][j] == 1)`, so water cells are always skipped in $O(1)$ time.
* **C 2D array parameters require column stride:** Always specify at least the column dimension (`uint8_t grid[MAX_ROWS][MAX_COLS]`), never `uint8_t grid[][]`.

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#define MAX_ROWS 16
#define MAX_COLS 16

typedef struct {
    int i;
    int j;
} Cell;

typedef struct {
    Cell nodes[MAX_ROWS * MAX_COLS];
    uint32_t head;
    uint32_t tail;
} IslandQueue;

static bool write_island_q(IslandQueue *q, Cell val) {
    if (q == NULL || q->tail >= MAX_ROWS * MAX_COLS) return false;
    q->nodes[q->tail++] = val;
    return true;
}

static bool read_island_q(IslandQueue *q, Cell *val) {
    if (q == NULL || val == NULL || q->head == q->tail) return false;
    *val = q->nodes[q->head++];
    return true;
}

int find_islands(const uint8_t grid[MAX_ROWS][MAX_COLS], int rows, int cols) {
    if (grid == NULL || rows <= 0 || rows > MAX_ROWS || cols <= 0 || cols > MAX_COLS) {
        return -1;
    }

    bool visited[MAX_ROWS][MAX_COLS] = {false};
    uint32_t islands = 0;
    const int dr[4] = {-1, 1, 0, 0};
    const int dc[4] = {0, 0, -1, 1};

    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            if (!visited[i][j] && grid[i][j] == 1) {
                IslandQueue queue = {{0}, 0, 0};
                visited[i][j] = true;
                if (!write_island_q(&queue, (Cell){i, j})) return -1;

                Cell curr;
                while (read_island_q(&queue, &curr)) {
                    for (uint8_t k = 0; k < 4; k++) {
                        int next_i = curr.i + dr[k];
                        int next_j = curr.j + dc[k];

                        if (next_i >= 0 && next_i < rows &&
                            next_j >= 0 && next_j < cols &&
                            !visited[next_i][next_j] &&
                            grid[next_i][next_j] == 1) {
                            visited[next_i][next_j] = true;
                            write_island_q(&queue, (Cell){next_i, next_j});
                        }
                    }
                }
                islands++;
            }
        }
    }

    return (int)islands;
}
```

---

### Example D: Rotting Oranges — LeetCode #994 (Multi-Source BFS)
*Finds minimum minutes for all fresh oranges (`1`) to rot from initial rotten oranges (`2`), avoiding empty cells (`0`).*

**Key Observations:**
* **Seed all sources (`2`s) at `min = 0` in one queue:** Pushing every initial rotten orange before starting the `while` loop spreads rot in lockstep in **$O(R \times C)$** time—avoiding slow $O((R \times C)^2)$ grid rescans and single-minute chain-reaction bugs.
* **Always expand around `curr.i` and `curr.j`:** When popping `curr` from the queue, compute neighbors from `curr`, never from outer loop variables.
* **In-place mutation replaces `visited`:** Setting `grid[next_i][next_j] = 2` turns fresh oranges rotten immediately, preventing duplicate pushes with zero extra memory.
* **Track `fresh_count`:** Decrement `fresh_count` on each infection; return `0` immediately if `fresh_count == 0` initially, and return `-1` at the end if `fresh_count > 0`.

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#define MAX_ROWS 16
#define MAX_COLS 16

typedef struct {
    int i;
    int j;
    uint16_t min;
} RotNode;

typedef struct {
    RotNode nodes[MAX_ROWS * MAX_COLS];
    uint32_t head;
    uint32_t tail;
} RotQueue;

static bool write_rot_q(RotQueue *q, RotNode val) {
    if (q == NULL || q->tail >= MAX_ROWS * MAX_COLS) return false;
    q->nodes[q->tail++] = val;
    return true;
}

static bool read_rot_q(RotQueue *q, RotNode *val) {
    if (q == NULL || val == NULL || q->head == q->tail) return false;
    *val = q->nodes[q->head++];
    return true;
}

int orangeRotting(uint8_t grid[MAX_ROWS][MAX_COLS], int rows, int cols) {
    if (grid == NULL || rows <= 0 || rows > MAX_ROWS || cols <= 0 || cols > MAX_COLS) {
        return -1;
    }

    RotQueue q = {{0}, 0, 0};
    uint32_t fresh_count = 0;

    // 1. Seed queue with ALL initial sources (2s) at minute 0
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            if (grid[i][j] == 2) {
                if (!write_rot_q(&q, (RotNode){i, j, 0})) return -1;
            } else if (grid[i][j] == 1) {
                fresh_count++;
            }
        }
    }

    if (fresh_count == 0) return 0;

    const int dr[4] = {-1, 1, 0, 0};
    const int dc[4] = {0, 0, -1, 1};
    uint16_t max_min = 0;

    // 2. Expand simultaneous wavefronts
    RotNode curr;
    while (read_rot_q(&q, &curr)) {
        for (uint8_t k = 0; k < 4; k++) {
            int next_i = curr.i + dr[k];
            int next_j = curr.j + dc[k];

            if (next_i >= 0 && next_i < rows &&
                next_j >= 0 && next_j < cols &&
                grid[next_i][next_j] == 1) {
                grid[next_i][next_j] = 2; // Mutate in-place acts as visited
                fresh_count--;
                max_min = curr.min + 1;
                if (!write_rot_q(&q, (RotNode){next_i, next_j, max_min})) return -1;
            }
        }
    }

    return (fresh_count == 0) ? (int)max_min : -1;
}
```

---

## 5. Interview Delivery Checklist (Clarify -> Design -> Implement -> Test)
1. **Clarify:** Ask about max bounds (`N`, `rows`, `cols`), input mutability (`const` vs. in-place marking), directed vs. undirected, 4-way vs. 8-way movement, and invalid/unreachable return values (`-1`).
2. **Design:** State why BFS vs. DFS fits, define your `struct`s, state **Time & Space Big-O** (including exact byte count on the stack), and get interviewer buy-in before coding.
3. **Implement:** Write guard clauses first (`<= 0`, `> MAX`, blocked start/end), keep queue/stack helpers modular, and mark `visited` on push.
4. **Test:** Dry-run a `2 x 2` case line by line, verify edge cases (`1 x 1`, blocked start/end, disconnected graph), and mention ring-buffer RAM optimizations.
