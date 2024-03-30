# get_next_line

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![42](https://img.shields.io/badge/42-000000?style=flat&logo=42&logoColor=white)
![Norminette](https://img.shields.io/badge/Norminette-passing-brightgreen)

**A function that reads a file descriptor line by line, preserving state across calls.**

---

## Overview

`get_next_line` reads from any file descriptor and returns the next complete line (including the trailing `\n`) on each successive call. It handles arbitrary buffer sizes defined at compile time, manages leftover data between calls via a static variable, and correctly handles edge cases like EOF, read errors, and binary data.

The **bonus version** extends this to support multiple file descriptors simultaneously — reading from different files in interleaved fashion without losing state, using a static array indexed by file descriptor.

## How It Works

```
Call 1: get_next_line(fd) ──► read() fills buffer
                              │
                              ▼
                        ┌─────────────────┐
                        │ "Hello\nWorld\n" │ ← raw buffer
                        └─────────────────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
              Line: "Hello\n"     Rest: "World\n"
              (returned)          (saved in static var)

Call 2: get_next_line(fd) ──► static rest exists
                              │
                              ▼
                    ┌─────────┴─────────┐
                    ▼                   ▼
              Line: "World\n"     Rest: ""
              (returned)          (freed)

Call 3: get_next_line(fd) ──► rest is NULL, read() again...
```

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Static variable** (`static char *rest`) | Persists leftover data between calls without requiring caller-managed state |
| **`BUFFER_SIZE` macro** | Defined at compile time via `-D BUFFER_SIZE=N`, tunable for different I/O patterns |
| **Two `strjoin` variants** | `ft_strjoin` frees `s1`, `ft_strjoin2` frees both — avoids memory leaks during buffer concatenation |
| **`OPEN_MAX` array** (bonus) | One static rest-pointer per fd, enabling multi-fd interleaving |

### Core Functions

| Function | File | Purpose |
|----------|------|---------|
| `get_next_line` | `get_next_line.c` | Entry point — manages static state, orchestrates read/parse |
| `get_next_line2` | `get_next_line.c` | Handles subsequent calls when static rest already exists |
| `find_full_buffer` | `get_next_line.c` | Reads from fd until `\n` found or EOF, accumulates into buffer |
| `find_line` | `get_next_line.c` | Extracts the next line (up to and including `\n`) from buffer |
| `find_rest` | `get_next_line_utils.c` | Extracts everything **after** the first `\n`, frees original |
| `ft_strjoin` | `get_next_line_utils.c` | Concatenates strings, frees `s1` |
| `ft_strjoin2` | `get_next_line_utils.c` | Concatenates strings, frees both inputs |
| `ft_strchr` | `get_next_line_utils.c` | Returns `1` if character `c` is found in string |
| `ft_strlen` | `get_next_line_utils.c` | String length (NULL-safe) |

## File Structure

```
get_next_line/
├── get_next_line.c             # Main logic — single fd version
├── get_next_line.h             # Header — prototypes, BUFFER_SIZE default
├── get_next_line_utils.c       # Utility functions (strjoin, strchr, etc.)
├── get_next_line_bonus.c       # Multi-fd version (static array)
├── get_next_line_bonus.h       # Bonus header
└── get_next_line_utils_bonus.c # Bonus utilities (identical to mandatory)
```

## Key Concepts

| Concept | Application |
|---------|-------------|
| Static variables | Persist state across function calls without global scope |
| File descriptors | Low-level I/O via `read(fd, buf, size)` |
| `OPEN_MAX` constant | System limit on simultaneous open file descriptors |
| Buffer management | Accumulate reads until delimiter, split remainder |
| Compile-time macros | `BUFFER_SIZE` set via `-D` flag |
| Memory lifecycle | Every allocation has a clear free path |

## Compilation & Usage

```bash
# Compile with custom buffer size
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl

# Compile bonus (multi-fd support)
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl_bonus
```

### Example Usage

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd;
    char    *line;

    fd = open("example.txt", O_RDONLY);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

**Output** (for a file containing `Hello\nWorld\n`):
```
Hello
World
```

## What I Learned

Building `get_next_line` was an exercise in state management without objects — using a static variable to persist data across calls while ensuring every code path either frees or preserves allocated memory correctly. The project exposed the tension between buffer size and read efficiency: a small `BUFFER_SIZE` means more system calls, while a large one reads ahead further but requires more complex remainder tracking. The bonus version deepened my understanding of how file descriptor tables work at the OS level.

## Further Reading

- [`man 2 read`](https://man7.org/linux/man-pages/man2/read.2.html) — The `read` system call and its return value semantics
- [`man 2 open`](https://man7.org/linux/man-pages/man2/open.2.html) — File descriptor creation and flags
- [Static variables in C](https://en.cppreference.com/w/c/language/storage_duration) — Storage duration and linkage rules
- [OPEN_MAX and file descriptor limits](https://man7.org/linux/man-pages/man2/getrlimit.2.html) — System limits on open fds
