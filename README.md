# get_next_line

`char *get_next_line(int fd)` returns one line per call and keeps a separate buffered leftover for each descriptor number from 0 to `OPEN_MAX - 1`.

![Three files read in turn with BUFFER_SIZE=5; each line shows the fd and the returned string](assets/demo.gif)

## Example

Two files read in turn: `a.txt` contains `one\ntwo\nthree\n` and `b.txt` contains `alpha\nbeta\n`. The two opens return descriptors 3 and 4.

```c
int		fd[2] = {open("a.txt", O_RDONLY), open("b.txt", O_RDONLY)};
char	*line;

for (int round = 0; round < 3; round++)
	for (int i = 0; i < 2; i++)
	{
		line = get_next_line(fd[i]);
		printf("fd %d: %s", fd[i], line ? line : "(NULL)\n");
		free(line);
	}
```

```
fd 3: one
fd 4: alpha
fd 3: two
fd 4: beta
fd 3: three
fd 4: (NULL)
```

## How it works

- Each descriptor has its own leftover string in `static char *buffer[OPEN_MAX]` (1024 from `get_next_line.h`; build with `-D OPEN_MAX=n` to change it), so reading one fd never disturbs another. `get_next_line.c` is the same code as the bonus file, so both versions handle several fds.
- If the leftover already holds a `\n`, no read happens. Otherwise it reads `BUFFER_SIZE` bytes at a time (256 by default) into a temporary buffer and joins them onto the leftover with a fresh `malloc`, until a `\n` shows up or `read` returns 0. Each join copies the accumulated string. For a line of L bytes spanning many full reads, joining costs about L²/`BUFFER_SIZE` byte copies; extracting the line and keeping the leftover add further copies.
- The line is copied up to and including the `\n` into a new string, which the caller frees. Whatever follows the newline is copied into a new leftover for the next call.
- At EOF the last line comes back without a `\n` if the file has none. The fd's leftover is then freed and set to `NULL`, so the next call returns `NULL` and the slot starts empty if the fd number is reused. Closing an fd before EOF leaves its leftover in the slot, and the next file opened on that number returns those bytes first.
- A negative fd, an fd of `OPEN_MAX` or more, `BUFFER_SIZE <= 0` or a failed `read` (on a directory, for example) all return `NULL`; a failed `read` also frees that fd's leftover.

Measured on an arm64 Mac with a test program built against the bonus files: with `BUFFER_SIZE` set to 1, 5, 42 and 10000000, a 100000-line file (`seq 1 100000`) came back as 100000 lines each time, and macOS `leaks --atExit` reported 0 leaks for the example above.

## Build

There is no Makefile; compile the files with your own `main.c`:

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line_bonus.c get_next_line_utils_bonus.c
```
