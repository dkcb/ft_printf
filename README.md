# ft_printf

My solution to the 42 / Codam **ft_printf** project: a re-implementation of the C standard library's `printf()` function.

The goal is to recreate `printf`'s variadic interface and format parsing from scratch, using `<stdarg.h>`, and write the output with `write()`.

## Supported conversions

`%c` (char) · `%s` (string) · `%p` (pointer) · `%d` / `%i` (signed int) · `%u` (unsigned int) · `%x` / `%X` (hex) · `%%` (literal percent)

## Usage

Build the static library and link it into your program:

```bash
make            # produces libftprintf.a
```

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello %s, you are %d years old\n", "world", 42);
    return (0);
}
```

`ft_printf` returns the number of characters printed, matching the real `printf`.

## Layout

| Path | Purpose |
|---|---|
| `src/` | Format parsing and per-conversion handlers |
| `include/` | Public header (`ft_printf.h`) |
| `Makefile` | Builds `libftprintf.a` |
