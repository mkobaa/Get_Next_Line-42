# Core Concepts — get_next_line

## Static Variables and State Persistence

In C, a `static` local variable retains its value between function calls:

```c
char *get_next_line(int fd)
{
    static char *rest;  // Initialized to NULL on first call
                        // Retains value on subsequent calls
    ...
}
```

### Lifetime vs. Scope

| Property | Regular Local | Static Local |
|----------|--------------|-------------|
| **Scope** | Within function | Within function |
| **Lifetime** | Created/destroyed per call | Entire program duration |
| **Initial value** | Undefined (garbage) | Zero-initialized (NULL for pointers) |
| **Storage** | Stack | Data segment |

This is how `get_next_line` remembers leftover data between calls — the `rest` pointer survives after the function returns.

---

## File Descriptors

A file descriptor (fd) is a non-negative integer that the OS kernel uses to identify an open file, pipe, socket, or device.

```
┌──────────────────────────────────────┐
│         Process fd table             │
├──────┬───────────────────────────────┤
│  0   │ stdin  (keyboard)            │
│  1   │ stdout (terminal)            │
│  2   │ stderr (terminal)            │
│  3   │ open("file.txt", O_RDONLY)   │ ← your file
│  4   │ open("other.txt", O_RDONLY)  │
│ ...  │                              │
│ OPEN │                              │
│ _MAX │ Maximum fd value             │
└──────┴───────────────────────────────┘
```

- `OPEN_MAX` (from `<limits.h>`) defines the maximum number of files a process can have open simultaneously (typically 1024 or 256).
- The bonus version uses `static char *rest[OPEN_MAX]` — one pointer per possible fd — to track state for each file independently.

---

## The `read()` System Call

```c
ssize_t read(int fd, void *buf, size_t count);
```

| Return Value | Meaning |
|-------------|---------|
| `> 0` | Number of bytes actually read (may be less than `count`) |
| `0` | End of file (EOF) reached |
| `-1` | Error (check `errno`) |

### Partial Reads

`read()` may return fewer bytes than requested. `get_next_line` handles this by reading in a loop until a `\n` is found or `read()` returns ≤ 0.

---

## Buffer Strategy

`BUFFER_SIZE` controls how many bytes are read per `read()` call. It's set at compile time:

```bash
cc -D BUFFER_SIZE=42 ...
```

### Trade-offs

| `BUFFER_SIZE` | System Calls | Memory | Leftover Data |
|---------------|-------------|--------|---------------|
| 1 | Many (one per byte) | Minimal | None |
| 42 | Moderate | Moderate | Sometimes |
| 1000000 | Few (possibly one) | Large | Often |

A large `BUFFER_SIZE` reads ahead, which is why `find_rest` exists — to save the data that was read past the `\n` for the next call.

---

## Memory Management Pattern

Every allocation in `get_next_line` follows a strict ownership model:

```
find_full_buffer()  →  allocates buffer
        │
        ├→ find_line(buffer)   →  allocates line (returned to caller)
        │
        └→ find_rest(buffer)   →  allocates rest, FREES buffer
                                  rest stored in static variable
```

### The `ft_strjoin` Ownership Variants

| Function | Frees | Purpose |
|----------|-------|---------|
| `ft_strjoin(s1, s2)` | `s1` only | Append new data to growing buffer (buffer = join(buffer, chunk)) |
| `ft_strjoin2(s1, s2)` | Both `s1` and `s2` | Merge rest + line when both are temporary |

This prevents leaks in the accumulation loop:
```c
// Without freeing s1, this leaks on every iteration:
buffer = ft_strjoin(buffer, tmp);  // old buffer freed inside strjoin
```

---

## Line Extraction Logic

```
Buffer: "Hello\nWorld\nFoo"
         │         │
         ▼         ▼
find_line:  "Hello\n"     ← everything up to and including \n
find_rest:  "World\nFoo"  ← everything after \n
```

The `\n` is included in the returned line (not stripped), matching the behavior of `getline()` and making it possible for callers to distinguish between a final line with or without a trailing newline.

---

## Bonus: Multi-File Descriptor Support

The mandatory version uses a single `static char *rest` — it can only track one fd at a time.

The bonus replaces this with:
```c
static char *rest[OPEN_MAX];  // One rest pointer per fd
```

Now `rest[3]` holds leftover data for fd 3, `rest[4]` for fd 4, etc. This enables reading from multiple files in interleaved fashion:

```c
line1 = get_next_line(fd1);  // reads file1, stores rest[fd1]
line2 = get_next_line(fd2);  // reads file2, stores rest[fd2]
line3 = get_next_line(fd1);  // continues file1 from rest[fd1]
```
