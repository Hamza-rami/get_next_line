# Buffered Line Reader

A buffered C line reader for Unix file descriptors.

## Architecture and features

The mandatory variant retains a buffer between calls for one descriptor. Separate bonus sources handle multiple file descriptors. Returned lines include their newline when present; a null pointer signals end-of-file or error.

## Build and use

Use a C compiler. Supply a `demo.c` that opens a file, reads with `get_next_line(fd)`, frees each returned line and closes the descriptor.

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 demo.c get_next_line.c get_next_line_utils.c -o demo
```
