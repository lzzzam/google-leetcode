# Big O Complexity in C: Quick Reference Guide for Google Embedded Interviews

**Big O notation** measures how your C code's execution time and memory usage scale as input size ($N$) grows, focusing on the worst-case scenario while dropping constants and lower-order terms. In embedded software interviews, estimating complexity in C requires close attention to manual heap allocations (`malloc`/`calloc`), call stack depth, and string/array traversal.

---
### Resources
- [Big O Notation - C Programming](https://www.youtube.com/watch?v=XMUe3zFhM5c&list=PLZPZq0r_RZON1eaqfafTnEexRzuHbfZX8&index=8)

## 1. How to Estimate Time & Space Complexity in C

1. **Identify Input Variables:** Define what $N$ represents (array length, string length, tree node count). Use separate variables ($N, M$) for independent inputs.
2. **Count Dominant Operations (Time):** Inspect loops, recursive calls, and standard library functions.
   - Single loop over $N$ elements $\rightarrow O(N)$
   - Nested loops over $N$ $\rightarrow O(N^2)$
   - Halving the search space each iteration $\rightarrow O(\log N)$
   - **C Trap:** Calling `strlen()` inside a loop condition re-scans the string on every step, turning $O(N)$ into $O(N^2)$.
3. **Track Auxiliary Memory (Space):** Exclude input buffer size unless copied. Count:
   - Dynamic heap allocations (`malloc`, `calloc`, `realloc`)
   - Variable-length arrays (VLAs)
   - Recursion call stack depth
4. **Simplify:** Drop constant multipliers ($O(2N) \rightarrow O(N)$) and keep only the fastest-growing term ($O(N^2 + N) \rightarrow O(N^2)$).
5. **Embedded Trade-Offs:** Prioritize $O(1)$ space in-place algorithms and iterative loops to prevent heap fragmentation and stack overflows.

---

## 2. Common Complexity Tiers

| Complexity | Growth Rate | Typical C Pattern |
| :--- | :--- | :--- |
| $O(1)$ | Constant | Bitwise operations, fixed-size array indexing, pointer swap |
| $O(\log N)$ | Logarithmic | Binary search, dividing an integer by 2 until 0 |
| $O(N)$ | Linear | Single `for` loop, two-pointer array scan, linked list traversal |
| $O(N \log N)$ | Linearithmic | `qsort()` from `<stdlib.h>`, merge sort |
| $O(N^2)$ | Quadratic | Nested `for` loops checking all pairs, bubble/insertion sort |

---

## 3. Core C Examples

### 1. Count Set Bits (Bit Manipulation)
```c
int hammingWeight(uint32_t n) {
    int count = 0;
    while (n != 0) {
        n &= (n - 1); // Clears lowest set bit
        count++;
    }
    return count;
}
```
- **Time:** $O(1)$ — Bounded to at most 32 iterations for a `uint32_t`.
- **Space:** $O(1)$ — Single local counter on the stack.

### 2. Reverse an Array In-Place (Two Pointers)
```c
void reverseArray(int* nums, int numsSize) {
    int left = 0, right = numsSize - 1;
    while (left < right) {
        int temp = nums[left];
        nums[left++] = nums[right];
        nums[right--] = temp;
    }
}
```
- **Time:** $O(N)$ — Performs $N/2$ swaps.
- **Space:** $O(1)$ — Modified in place with three stack variables.

### 3. Binary Search on a Sorted Buffer
```c
int binarySearch(const int* arr, int size, int target) {
    int low = 0, high = size - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2; // Prevents integer overflow
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}
```
- **Time:** $O(\log N)$ — Halves the search interval each step.
- **Space:** $O(1)$ — Iterative loop avoids recursion stack growth.

### 4. Find Duplicate via Sorting (`qsort`)
```c
int cmp(const void* a, const void* b) {
    int x = *(const int*)a;
    int y = *(const int*)b;
    return (x > y) - (x < y); // Overflow-safe comparison
}

bool containsDuplicate(int* nums, int numsSize) {
    qsort(nums, numsSize, sizeof(int), cmp);
    for (int i = 1; i < numsSize; i++) {
        if (nums[i] == nums[i - 1]) return true;
    }
    return false;
}
```
- **Time:** $O(N \log N)$ — `qsort` dominates the subsequent $O(N)$ scan.
- **Space:** $O(\log N)$ to $O(N)$ — Depends on C standard library internal stack/buffer usage.

### 5. Recursive Binary Tree Maximum Depth
```c
struct TreeNode {
    int val;
    struct TreeNode *left;
    struct TreeNode *right;
};

int maxDepth(struct TreeNode* root) {
    if (root == NULL) return 0;
    int leftDepth = maxDepth(root->left);
    int rightDepth = maxDepth(root->right);
    return (leftDepth > rightDepth ? leftDepth : rightDepth) + 1;
}
```
- **Time:** $O(N)$ — Visits every node once.
- **Space:** $O(H)$ — Call stack scales with tree height $H$ ($O(\log N)$ balanced, $O(N)$ skewed).

### 6. Reverse Words in a String In-Place
```c
void reverseRange(char* s, int left, int right) {
    while (left < right) {
        char temp = s[left];
        s[left++] = s[right];
        s[right--] = temp;
    }
}

void reverseWords(char* s) {
    int n = strlen(s); // Computed once: O(N)
    reverseRange(s, 0, n - 1);

    int start = 0;
    for (int end = 0; end <= n; end++) {
        if (s[end] == ' ' || s[end] == '\0') {
            reverseRange(s, start, end - 1);
            start = end + 1;
        }
    }
}
```
- **Time:** $O(N)$ — Full reversal plus per-word reversals visit each character twice.
- **Space:** $O(1)$ — In-place swaps without extra buffers.

### 7. Longest Substring Without Repeating Characters (Sliding Window)
```c
int lengthOfLongestSubstring(const char* s) {
    int lastSeen[256];
    for (int i = 0; i < 256; i++) lastSeen[i] = -1;

    int maxLen = 0, left = 0;
    for (int right = 0; s[right] != '\0'; right++) {
        unsigned char c = (unsigned char)s[right];
        if (lastSeen[c] >= left) {
            left = lastSeen[c] + 1;
        }
        lastSeen[c] = right;
        int currentLen = right - left + 1;
        if (currentLen > maxLen) maxLen = currentLen;
    }
    return maxLen;
}
```
- **Time:** $O(N)$ — Both `left` and `right` pointers advance monotonically.
- **Space:** $O(1)$ — Fixed 256-integer lookup table (1 KB on stack).

### 8. Detect a Cycle in a Linked List (Floyd's Cycle Detection)
```c
struct ListNode {
    int val;
    struct ListNode *next;
};

bool hasCycle(struct ListNode *head) {
    struct ListNode *slow = head, *fast = head;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return true;
    }
    return false;
}
```
- **Time:** $O(N)$ — `fast` reaches the end or catches `slow` in linear steps.
- **Space:** $O(1)$ — Uses only two pointers.

### 9. Rotate an $N \times N$ Matrix 90 Degrees In-Place
```c
void rotateMatrix(int** matrix, int n) {
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int temp = matrix[i][j];
            matrix[i][j] = matrix[j][i];
            matrix[j][i] = temp;
        }
    }
    for (int i = 0; i < n; i++) {
        for (int left = 0, right = n - 1; left < right; left++, right--) {
            int temp = matrix[i][left];
            matrix[i][left] = matrix[i][right];
            matrix[i][right] = temp;
        }
    }
}
```
- **Time:** $O(N^2)$ — Transpose and row-reversal steps touch each cell once.
- **Space:** $O(1)$ — Avoids allocating a secondary matrix buffer.

### 10. Merge Two Sorted Arrays (`malloc`)
```c
int* mergeSorted(const int* a, int sizeA, const int* b, int sizeB) {
    int* result = (int*)malloc((sizeA + sizeB) * sizeof(int));
    if (!result) return NULL;

    int i = 0, j = 0, k = 0;
    while (i < sizeA && j < sizeB) {
        result[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
    }
    while (i < sizeA) result[k++] = a[i++];
    while (j < sizeB) result[k++] = b[j++];

    return result;
}
```
- **Time:** $O(N + M)$ — Every element from both inputs is copied once.
- **Space:** $O(N + M)$ — Allocates a new heap buffer proportional to combined input sizes.

---

## 4. Practice Snippets & Traps

### Trap 1: `strlen()` Inside a Loop Condition
```c
void toUpperCase(char* s) {
    for (int i = 0; i < strlen(s); i++) {
        if (s[i] >= 'a' && s[i] <= 'z') {
            s[i] = s[i] - 'a' + 'A';
        }
    }
}
```
- **Answer:** **Time $O(N^2)$, Space $O(1)$** — `strlen(s)` scans the entire string on every iteration. Cache `int n = strlen(s);` before the loop to make it $O(N)$.

### Trap 2: Recursive Fast Exponentiation
```c
double power(double x, int n) {
    if (n == 0) return 1.0;
    double half = power(x, n / 2);
    return (n % 2 == 0) ? half * half : x * half * half;
}
```
- **Answer:** **Time $O(\log N)$, Space $O(\log N)$** — Halving `n` takes $\log_2 N$ calls, and each recursive call pushes a frame onto the call stack.

### Trap 3: Two-Pointer Pair Counting
```c
int countPairs(const int* arr, int n, int target) {
    int left = 0, right = n - 1, count = 0;
    while (left < right) {
        int sum = arr[left] + arr[right];
        if (sum == target) {
            count++; left++; right--;
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }
    return count;
}
```
- **Answer:** **Time $O(N)$, Space $O(1)$** — Both pointers move inward without backtracking and meet in at most $N$ steps.
