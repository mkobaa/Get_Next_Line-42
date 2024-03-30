# Resources — get_next_line

## Official Documentation

- **[`man 2 read`](https://man7.org/linux/man-pages/man2/read.2.html)** — The `read` system call. Covers return values, partial reads, EOF detection, and error handling. The foundation of `get_next_line`.

- **[`man 2 open`](https://man7.org/linux/man-pages/man2/open.2.html)** — How file descriptors are created. Explains `O_RDONLY`, `O_WRONLY`, and other flags.

- **[`man 3 getline`](https://man7.org/linux/man-pages/man3/getline.3.html)** — The standard library's line-reading function. `get_next_line` replicates its behavior while managing all memory manually.

- **[`man 2 getrlimit`](https://man7.org/linux/man-pages/man2/getrlimit.2.html)** — System resource limits, including `RLIMIT_NOFILE` (max open file descriptors). Explains why `OPEN_MAX` exists.

## Articles

- **[Static variables in C (cppreference)](https://en.cppreference.com/w/c/language/storage_duration)** — Authoritative reference on storage duration, scope, and initialization rules for static variables.

- **[File Descriptors Explained](https://www.bottomupcs.com/ch01s03.html)** — Clear visual explanation of how the kernel manages file descriptors per process. From the "Bottom Up Computer Science" resource.

## Books

- **[The Linux Programming Interface (M. Kerrisk)](https://man7.org/tlpi/)** — Chapters 4-5 cover file I/O in exhaustive detail: `open`, `read`, `write`, `close`, file offset tracking, and atomicity. The definitive reference for Unix I/O.

- **[Advanced Programming in the UNIX Environment (Stevens & Rago)](https://www.apue.org/)** — Chapter 3 covers file I/O with emphasis on buffering strategies. Directly relevant to understanding why `BUFFER_SIZE` matters.

## Tools

- **[Valgrind](https://valgrind.org/)** — Essential for verifying `get_next_line` doesn't leak memory. Run:
  ```bash
  valgrind --leak-check=full --show-leak-kinds=all ./gnl_test
  ```

- **[AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)** — Compile-time memory error detection. Catches buffer overflows and use-after-free:
  ```bash
  cc -fsanitize=address -g get_next_line.c get_next_line_utils.c main.c -o gnl
  ```

- **[gnlTester](https://github.com/Tripouille/gnlTester)** — Automated test suite for get_next_line. Tests various buffer sizes, edge cases (empty files, binary data, single-character files), and the bonus multi-fd version.

- **[strace](https://man7.org/linux/man-pages/man1/strace.1.html)** — Trace system calls to see exactly how many `read()` calls `get_next_line` makes:
  ```bash
  strace -e trace=read ./gnl_test
  ```
