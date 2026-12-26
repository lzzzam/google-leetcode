# Embedded C Interview Prep: Bit Manipulation & Endianness

A quick reference guide covering core bit-manipulation idioms, reading/writing/masking patterns, endianness fundamentals, and unaligned bitstream, serialization, and bitmap allocator problems in C.

---

## 1. Core Bit Manipulation Idioms

Always use unsigned fixed-width integers (`uint8_t`, `uint32_t`) from `<stdint.h>` to prevent signed-shift Undefined Behavior (UB).

| Operation | C Idiom | Key Rule / Caveat |
| :--- | :--- | :--- |
| **Set bit `n`** | `reg \|= (1U << n);` | Always use `1U` to avoid shifting into a signed bit |
| **Clear bit `n`** | `reg &= ~(1U << n);` | `~` promotes narrow types to `int`; cast back if needed |
| **Toggle bit `n`** | `reg ^= (1U << n);` | Flips bit `n` without touching neighbors |
| **Check bit `n`** | `bool set = (reg & (1U << n)) != 0;` | Normalize to `bool` instead of returning a raw mask |
| **Write bit `n` (`0` or `1`)** | `reg = (reg & ~(1U << n)) \| ((uint32_t)(val & 1U) << n);` | Branchless single-bit assignment |
| **Clear lowest set bit** | `x &= (x - 1U);` | Core of Brian Kernighan's bit-counting loop |
| **Isolate lowest set bit** | `x & (~x + 1U)` | Avoids unary minus on unsigned types |
| **Check power of 2** | `x && !(x & (x - 1U))` | Explicitly excludes `x == 0` |

### Reading, Writing & Masking Multi-Bit Fields

When working with hardware registers or packed headers, use explicit width masks and bit positions (`POS`) instead of magic numbers:

```c
#include <stdint.h>

// Create a right-aligned mask of `width` ones safely (handles width == 32)
#define BIT_MASK(width) (((width) >= 32U) ? 0xFFFFFFFFU : ((1U << (width)) - 1U))

// Create a shifted field mask at bit position `pos`
#define FIELD_MASK(pos, width) (BIT_MASK(width) << (pos))

// 1. Read a multi-bit field starting at `pos` of `width` bits
static inline uint32_t read_field(uint32_t reg, uint8_t pos, uint8_t width) {
    return (reg >> pos) & BIT_MASK(width);
}

// 2. Write `val` into a multi-bit field without corrupting neighboring bits
static inline uint32_t write_field(uint32_t reg, uint8_t pos, uint8_t width, uint32_t val) {
    uint32_t mask = FIELD_MASK(pos, width);
    return (reg & ~mask) | ((val & BIT_MASK(width)) << pos);
}
```

### Critical C Pitfalls
* **Shift-width UB:** Shifting by `< 0` or `>= bit_width` (e.g., `1U << 32` on 32-bit `uint32_t`) is Undefined Behavior. Guard `width == 32` explicitly.
* **Integer promotion:** `uint8_t` and `uint16_t` promote to signed `int` in expressions. Cast or mask after left-shifts: `(uint8_t)(val << 4)`.
* **Strict aliasing & alignment:** Never cast `uint8_t *buf` to `uint32_t *` (`*(uint32_t *)buf`). Reconstruct multi-byte values via byte-wise shifts or `memcpy`.
* **Avoid C struct bitfields for wire/HW formats:** Bit layout (MSB vs. LSB first) and padding are implementation-defined.

---

## 2. Endianness Fundamentals

Endianness applies to **serialized byte buffers in memory**, never to abstract C integer variables (`uint32_t`) in registers.

* **Byte Endianness (across bytes):**
  * **Big-Endian (Network Byte Order):** `buf[0]` holds the Most Significant Byte (MSB).
  * **Little-Endian (x86 / ARM default):** `buf[0]` holds the Least Significant Byte (LSB).
* **Bit Endianness (within a byte):**
  * **MSB-first (Big-Endian bitstream):** `bit_offset = 0` starts at bit `7` (`0x80`) and moves right toward bit `0` (`0x01`).
  * **LSB-first (Little-Endian bitstream):** `bit_offset = 0` starts at bit `0` (`0x01`) and moves left toward bit `7` (`0x80`).

### Visual Trace: Transmitting `0x2B5` (`10_1011_0101`, 10 bits) at `bit_offset = 3`

* **Big-Endian Stream (MSB-first, `b9..b0`):**
  * `buf[0]` (`0001_0101` = `0x15`): holds `b9..b5` (`10101`) in bits `4..0`.
  * `buf[1]` (`1010_1000` = `0xA8`): holds `b4..b0` (`10101`) in bits `7..3`.
  * Reconstruction: take `0x15` from `buf[0]`, shift left by 5, OR with `(0xA8 >> 3)` → **`0x2B5`**.
* **Little-Endian Stream (LSB-first, `b0..b9`):**
  * `buf[0]` (`1010_1000` = `0xA8`): holds `b4..b0` (`10101`) in bits `7..3`.
  * `buf[1]` (`0001_0101` = `0x15`): holds `b9..b5` (`10101`) in bits `4..0`.
  * Reconstruction: take `(0xA8 >> 3)` at bit `0`, OR with `((0x15 & 0x1F) << 5)` → **`0x2B5`**.

---

## 3. Problem 1: Unaligned Bit-Stream Extractor (O(bytes) Chunked)

**Prompt:** Read `num_bits` (1 ≤ num\_bits ≤ 32) starting at `bit_offset` from `const uint8_t *buf` and return a right-aligned `uint32_t` without over-reading past the final touched byte.

### Solution A: Big-Endian Bit-Stream (MSB-First)

```c
#include <stdint.h>

uint32_t extract_bits_be(const uint8_t *buf, uint32_t bit_offset, uint8_t num_bits) {
    uint32_t result = 0;

    while (num_bits > 0U) {
        uint32_t byte_idx = bit_offset / 8U;
        uint8_t  bit_pos  = bit_offset % 8U;          // 0 (MSB) to 7 (LSB)
        uint8_t  avail    = 8U - bit_pos;             // Bits remaining in current byte
        uint8_t  take     = (num_bits < avail) ? num_bits : avail;

        uint8_t shift_right = avail - take;           // Drop trailing lower bits
        uint8_t mask        = (uint8_t)((1U << take) - 1U);
        uint8_t chunk       = (buf[byte_idx] >> shift_right) & mask;

        result      = (result << take) | chunk;       // Push earlier MSBs left
        bit_offset += take;
        num_bits   -= take;
    }

    return result;
}
```

### Solution B: Little-Endian Bit-Stream (LSB-First)

```c
#include <stdint.h>

uint32_t extract_bits_le(const uint8_t *buf, uint32_t bit_offset, uint8_t num_bits) {
    uint32_t result    = 0;
    uint8_t  bits_read = 0;

    while (num_bits > 0U) {
        uint32_t byte_idx = bit_offset / 8U;
        uint8_t  bit_pos  = bit_offset % 8U;          // 0 (LSB) to 7 (MSB)
        uint8_t  avail    = 8U - bit_pos;             // Bits remaining toward MSB
        uint8_t  take     = (num_bits < avail) ? num_bits : avail;

        uint8_t mask  = (uint8_t)((1U << take) - 1U);
        uint8_t chunk = (buf[byte_idx] >> bit_pos) & mask; // Drop lower skipped bits

        result     |= ((uint32_t)chunk << bits_read); // Stack higher bits above prior chunks
        bits_read  += take;
        bit_offset += take;
        num_bits   -= take;
    }

    return result;
}
```

### Key Checklist for Both Solutions
1. Keep `bit_offset` as `uint32_t` (never truncate to `uint8_t`).
2. Advance `bit_offset` by `take` (actual bits consumed), never by a hardcoded `8`.
3. Shift `result` by `take` (Big-Endian) or `chunk` by `bits_read` (Little-Endian), never by `bit_pos`.
4. `take` is bounded to `[1, 8]`, so `(1U << take) - 1U` is guaranteed free of 32-bit shift UB.

---

## 4. Problem 1 Follow-Up: Unaligned Bit-Stream Writer (`insert_bits_be`)

**Prompt:** Pack the lowest `num_bits` (1 ≤ num\_bits ≤ 32) of `uint32_t value` into a **Big-Endian (MSB-first)** byte buffer `uint8_t *buf` starting at `bit_offset`, preserving all neighboring bits and touching only spanned bytes.

### Solution A: Bit-by-Bit Writer (O(1) time, max 32 iterations)

```c
#include <stddef.h>
#include <stdint.h>

void insert_bits_be_bitwise(uint8_t *buf, uint32_t bit_offset, uint8_t num_bits, uint32_t value) {
    if (buf == NULL || num_bits == 0U || num_bits > 32U) {
        return;
    }

    for (uint8_t i = 0; i < num_bits; i++) {
        uint32_t idx = bit_offset / 8U;
        uint8_t  pos = 7U - (bit_offset % 8U);

        uint8_t bit = (uint8_t)((value >> (num_bits - 1U - i)) & 1U);

        // Clear target bit first, then set new bit
        buf[idx] = (uint8_t)((buf[idx] & ~(1U << pos)) | (bit << pos));
        bit_offset++;
    }
}
```

### Solution B: Chunked O(bytes) Writer (Max 5 iterations)

```c
#include <stddef.h>
#include <stdint.h>

void insert_bits_be_chunked(uint8_t *buf, uint32_t bit_offset, uint8_t num_bits, uint32_t value) {
    if (buf == NULL || num_bits == 0U || num_bits > 32U) {
        return;
    }

    uint32_t end = bit_offset + num_bits;

    for (uint32_t offset = bit_offset; offset < end; ) {
        uint32_t idx   = offset / 8U;
        uint8_t  avail = 8U - (offset % 8U);
        uint32_t rem   = end - offset;
        uint8_t  take  = (avail < rem) ? avail : (uint8_t)rem;

        uint8_t shift_left = avail - take;
        uint8_t mask       = (uint8_t)((1U << take) - 1U);

        // Extract top `take` bits of the remaining `rem` bits in `value`
        uint8_t chunk = (uint8_t)((value >> (rem - take)) & mask);

        // Clear target slice in buf[idx], then OR in shifted chunk
        buf[idx] = (uint8_t)((buf[idx] & ~(mask << shift_left)) | (chunk << shift_left));

        offset += take;
    }
}
```

### Key Pitfalls & Observations
* **Clear-Before-OR (`buf[idx] &= ~...`):** Never OR new bits directly into `buf[idx]` (`buf[idx] |= ...`) without clearing the target bit range first—existing `1`s in `buf` will corrupt `0` bits in `value`.
* **MSB-First Chunk Extraction:** In Big-Endian order, extract from the **top** of the remaining bits (`(value >> (rem - take)) & mask`) rather than taking LSB chunks (`value & mask; value >>= take`), which reverses chunk order into Little-Endian.
* **Keep Offsets & Indices `uint32_t`:** Never truncate `bit_offset`, `end`, `offset`, or `idx` to `uint8_t` (causes overflow and infinite loops when `bit_offset + num_bits > 255`).
* **Buffer Bounds Guard:** When a buffer byte capacity `buf_len` is known, check `(bit_offset + num_bits) > (buf_len * 8U)` (using overflow-safe subtraction if `bit_offset` can be near `UINT32_MAX`).

---

## 5. Problem 2: Endian-Safe Protocol Struct Serializer & Deserializer

**Prompt:** Unpack and pack a 7-byte Big-Endian SPI sensor frame (`uint16_t sensor_id` at `[0..1]`, two's complement `int32_t temperature_raw` at `[2..5]`, `uint8_t status_flags` at `[6]`) portably across Little-Endian and Big-Endian hosts.

### Solution: `deserialize_frame` & `serialize_frame`

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#define SENSOR_FRAME_SIZE 7U

typedef struct {
    uint16_t sensor_id;
    int32_t  temperature_raw;
    uint8_t  status_flags;
} sensor_frame_t;

bool deserialize_frame(const uint8_t *buf, size_t len, sensor_frame_t *out) {
    if (buf == NULL || out == NULL || len < SENSOR_FRAME_SIZE) {
        return false;
    }

    out->sensor_id = ((uint16_t)buf[0] << 8) |
                      (uint16_t)buf[1];

    // Assemble in uint32_t first to avoid signed left-shift UB
    uint32_t temp_u32 = ((uint32_t)buf[2] << 24) |
                        ((uint32_t)buf[3] << 16) |
                        ((uint32_t)buf[4] << 8)  |
                         (uint32_t)buf[5];

    out->temperature_raw = (int32_t)temp_u32;
    out->status_flags    = buf[6];

    return true;
}

bool serialize_frame(const sensor_frame_t *in, uint8_t *out, size_t max_len) {
    if (in == NULL || out == NULL || max_len < SENSOR_FRAME_SIZE) {
        return false;
    }

    // Cast signed int32_t to uint32_t before right-shifting
    uint32_t temp_u32 = (uint32_t)in->temperature_raw;

    out[0] = (uint8_t)(in->sensor_id >> 8);
    out[1] = (uint8_t)(in->sensor_id);
    out[2] = (uint8_t)(temp_u32 >> 24);
    out[3] = (uint8_t)(temp_u32 >> 16);
    out[4] = (uint8_t)(temp_u32 >> 8);
    out[5] = (uint8_t)(temp_u32);
    out[6] = in->status_flags;

    return true;
}
```

### Key Pitfalls & Observations
* **Never cast `uint8_t *buf` to `sensor_frame_t *`:**
  1. **Struct Padding Mismatch:** On 32-bit targets, `sensor_frame_t` adds 2 bytes of padding after `sensor_id` (making `sizeof(sensor_frame_t) == 12`, not `7`), so `->temperature_raw` reads the wrong byte offsets `[4..7]` instead of `[2..5]`.
  2. **Alignment HardFaults:** Unaligned 32-bit loads on strict-alignment cores (e.g., ARM Cortex-M0/M0+) trigger hardware faults.
  3. **Strict Aliasing UB:** Accessing a `uint8_t` array through an unrelated struct pointer violates C aliasing rules.
  4. **Host Endianness:** Direct memory copies swap byte order on Little-Endian CPUs, whereas mathematical shifts (`<< 24`, `>> 24`) are 100% host-agnostic.
* **Signed Shift Safety:** Always assemble bytes in `uint32_t` before casting to `int32_t` (deserializing), and cast `int32_t` to `uint32_t` before right-shifting (serializing) to avoid implementation-defined arithmetic shifts on negative values.
* **Operator Precedence:** `->` binds tighter than `(type *)`; always mark read-only input pointers `const` and validate buffer lengths (`len < 7`).

---

## 6. Problem 3: Contiguous Free-Block Allocator (Bitmap)

**Prompt:** Given a 32-bit bitmap `uint32_t *free_mask` (`1` = free, `0` = allocated), find the lowest starting index of `k` contiguous free buffers (1 ≤ k ≤ 32), mark them as allocated (`0`), and return the starting index (or `-1` if unavailable/invalid).

### Solution A: Sequential Bit-Scan (O(1) for 32-bit / O(N) for N-bit)

```c
#include <stddef.h>
#include <stdint.h>

int8_t alloc_contiguous(uint32_t *pFreeMask, uint8_t k) {
    if (pFreeMask == NULL || k == 0U || k > 32U) {
        return -1;
    }

    uint8_t counter    = 0;
    uint8_t lowest_idx = 0;

    for (uint8_t i = 0; i < 32U; i++) {
        if ((*pFreeMask >> i) & 1U) {
            counter++;
            if (counter == 1U) {
                lowest_idx = i;
            }

            if (counter == k) {
                // Guard k == 32 to prevent (1U << 32) Undefined Behavior
                uint32_t mask = (k == 32U) ? 0xFFFFFFFFU : ((1U << k) - 1U);
                *pFreeMask &= ~(mask << lowest_idx);
                return (int8_t)lowest_idx;
            }
        } else {
            counter    = 0;
            lowest_idx = 0;
        }
    }

    return -1;
}
```

### Solution B: Sliding Window Bitmask

```c
int8_t alloc_contiguous_window(uint32_t *pFreeMask, uint8_t k) {
    if (pFreeMask == NULL || k == 0U || k > 32U) {
        return -1;
    }

    uint32_t window = (k == 32U) ? 0xFFFFFFFFU : ((1U << k) - 1U);

    for (uint8_t i = 0; i <= (32U - k); i++) {
        uint32_t target = window << i;
        if ((*pFreeMask & target) == target) {
            *pFreeMask &= ~target;
            return (int8_t)i;
        }
    }

    return -1;
}
```

### Complexity & Key Pitfalls
* **Time & Space Complexity:**
  * **Fixed 32-bit word:** **O(1) time** (at most 32 iterations) and **O(1) space**.
  * **Generalized N-bit pool:** **O(N) time** and **O(1) auxiliary space**.
  * **Follow-up optimization:** Contiguous runs of `k` ones can be collapsed in **$O(\log k)$ bitwise shifts/ANDs** and located in $O(1)$ hardware instructions via `__builtin_ctz()`.
* **The `k == 32` Shift Trap:** `(1U << 32) - 1U` is Undefined Behavior on 32-bit `uint32_t`. Always handle `k == 32U` with an explicit ternary (`0xFFFFFFFFU`).
* **Pointer Dereference & Braces:** Always dereference `*pFreeMask &= ~(...)` when clearing bits, and always wrap multi-line `if`/`else` bodies in `{ ... }` to prevent control-flow bugs.
* **Essential Unit Tests:** `pFreeMask == NULL`, `k == 0`, `k > 32`, `*pFreeMask == 0`, `*pFreeMask == 0xFFFFFFFF` (`k = 4` and `k = 32`), and fragmented runs (e.g., `0xFFFFF050` with `k = 2` → returns `12`, clears bits `12..13` to `0xFFFFC050`).

---

## 7. Practice Log (Add Future Problems Below)

* [x] **Problem 1:** Unaligned Bit-Stream Extractor (`extract_bits_be` / `extract_bits_le`)
* [x] **Problem 1 Follow-up:** Unaligned Bit-Stream Writer (`insert_bits_be`)
* [x] **Problem 2:** Endian-Safe Protocol Struct Serializer (`deserialize_frame` / `serialize_frame`)
* [x] **Problem 3:** Contiguous Free-Block Allocator (`alloc_contiguous`)
* [ ] **Problem 5:** IEEE-754 Single-Precision Float Inspector (`classify_float_le`)
* [ ] **Problem 6:** Bit-by-Bit CRC-8 Calculator (`crc8_compute`)
