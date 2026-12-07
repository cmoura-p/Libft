# Libft

*42 Porto — Common Core | Rank 00*

## Description

Libft is the first project of the 42 Common Core curriculum. Its purpose is to build a custom C library by reimplementing standard library functions and developing additional general-purpose utilities.

This library provides a foundation for subsequent projects throughout the 42 curriculum.

## Learning Objectives

- C programming fundamentals.
- Pointers and pointer arithmetic.
- Dynamic memory allocation.
- String and memory manipulation.
- Singly linked lists.
- Function pointers.
- Static library creation and Makefile automation.

## Technologies

- C
- Makefile
- Linux / UNIX
- Git

## Implemented Functions

| Category | Functions |
|---|---|
| Character manipulation | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower` |
| Memory manipulation | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc` |
| String manipulation | `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup` |
| Conversion | `ft_atoi`, `ft_itoa` |
| Additional utilities | `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_strmapi`, `ft_striteri` |
| File descriptor output | `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd` |

### Bonus — Linked Lists

The bonus part implements nine functions for creating, traversing, modifying and freeing singly linked lists.

- `ft_lstnew`
- `ft_lstadd_front`
- `ft_lstadd_back`
- `ft_lstsize`
- `ft_lstlast`
- `ft_lstdelone`
- `ft_lstclear`
- `ft_lstiter`
- `ft_lstmap`

## Compilation

Clone the repository:

```bash
git clone https://github.com/cmoura-p/Libft.git
cd Libft
```

Compile the static library:

```bash
make
```

Include the bonus functions:

```bash
make bonus
```

The resulting library is `libft.a`.

### Makefile Commands

| Command | Description |
|---|---|
| `make` | Compile the mandatory functions |
| `make bonus` | Add linked list functions |
| `make clean` | Remove mandatory object files |
| `make fclean` | Remove mandatory object files and the library |
| `make re` | Recompile the mandatory library |

The project is compiled with `-Wall -Wextra -Werror`.

## Usage

Include the library header in your C program:

```c
#include "libft.h"

int main(void)
{
    ft_putendl_fd("Hello, Libft!", 1);
    return (0);
}
```

Compile and link your program:

```bash
cc main.c libft.a -o example
./example
```

## Author

[cmoura-p](https://github.com/cmoura-p) — 42 Porto

Developed as part of the 42 Common Core curriculum.
