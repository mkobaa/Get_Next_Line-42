# Cheatsheet — get_next_line

## API

```c
char *get_next_line(int fd);
```

| Return | Meaning |
|--------|---------|
| `char *` | Next line including `\n` (caller must `free()`) |
| `NULL` | EOF reached or error |

## Compilation

```bash
# Mandatory
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c

# Bonus (multi-fd)
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c
```

## Internal Functions

| Function | Input | Output | Side Effect |
|----------|-------|--------|-------------|
| `find_full_buffer(fd)` | File descriptor | Accumulated buffer until `\n` or EOF | Reads from fd |
| `find_line(buffer)` | Full buffer string | Line up to `\n` (malloc'd) | None |
| `find_rest(buffer)` | Full buffer string | Text after `\n` (malloc'd) | Frees `buffer` |
| `ft_strjoin(s1, s2)` | Two strings | Concatenated (malloc'd) | Frees `s1` |
| `ft_strjoin2(s1, s2)` | Two strings | Concatenated (malloc'd) | Frees both |
| `ft_strchr(s, c)` | String + char | `1` if found, `0` if not | None |
| `ft_strlen(s)` | String (NULL-safe) | Length | None |

## `read()` Quick Reference

```c
ssize_t read(int fd, void *buf, size_t count);
```

| Return | Meaning |
|--------|---------|
| `n > 0` | `n` bytes read |
| `0` | EOF |
| `-1` | Error |

## Common Pitfalls

| Pitfall | Consequence | Prevention |
|---------|-------------|------------|
| Not freeing returned line | Memory leak | `free(line)` after use |
| `BUFFER_SIZE = 0` | Infinite loop (read returns 0) | Validate at compile time |
| Negative `BUFFER_SIZE` | `malloc` failure or huge allocation | Use `(size_t)BUFFER_SIZE` |
| Reading from closed fd | `read()` returns `-1` | Check fd validity first |
| Mixing fds (mandatory version) | State corruption | Use bonus version |

## State Diagram

```
               ┌──────────┐
     start ──► │ rest=NULL │
               └────┬─────┘
                    │ call get_next_line(fd)
                    ▼
              ┌───────────┐
              │  read fd  │ ◄── find_full_buffer()
              └─────┬─────┘
                    │
            ┌───────┴───────┐
            │               │
       has '\n'         no '\n' (EOF)
            │               │
            ▼               ▼
     ┌────────────┐   ┌──────────┐
     │ save rest  │   │ rest=NULL│
     │ return line│   │ ret line │
     └────────────┘   └──────────┘
            │
            ▼
    next call uses saved rest
```
