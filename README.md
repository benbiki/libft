# Libft

A custom C library developed as part of the 1337 Common Core curriculum.

The goal of this project is to recreate a collection of standard C library functions, while building a solid understanding of memory management, pointers, strings, and data structures.

## Contents

This repository contains three main modules:

### 1. Libft

A collection of custom C functions organized into the following categories:

- **Character:** Character checking and conversion functions.
- **Conversion:** Number conversion functions.
- **Memory:** Memory manipulation and allocation functions.
- **String:** String manipulation and processing functions.
- **Output:** Functions for writing characters, strings, and numbers to file descriptors.
- **Linked List:** Linked list creation, manipulation, and management utilities.

### 2. ft_printf

A custom implementation of `printf`, using variadic arguments and format specifiers.

The implementation is organized into separate source modules for character output, numbers, hexadecimal values, and format handling.

### 3. Get Next Line

A line-reading implementation in C that reads from a file descriptor.

The repository includes both Mandatory and Bonus source files. The unified Makefile currently builds the Bonus implementation.

## Project Structure

```text
libft/
├── character/
├── conversion/
├── memory/
├── string/
├── output/
├── linked_list/
│
├── ft_printf/
│   ├── include/
│   │   └── ft_printf.h
│   └── src/
│       ├── character/
│       ├── format/
│       ├── hexadecimal/
│       └── number/
│
├── get_next_line/
│   ├── get_next_line.c
│   ├── get_next_line.h
│   ├── get_next_line_utils.c
│   ├── get_next_line_bonus.c
│   ├── get_next_line_bonus.h
│   └── get_next_line_utils_bonus.c
│
├── libft.h
├── Makefile
└── README.md
```

## Compilation

To compile the library:

```bash
make
```

This generates:

```text
libft.a
```

Available Makefile rules:

| Command | Description |
|---|---|
| `make` | Builds the library |
| `make clean` | Removes object files |
| `make fclean` | Removes object files and the library |
| `make re` | Rebuilds everything |

## Usage

Include the required header in your C project.

```c
#include "libft.h"
```

For the additional modules, use their respective headers:

```c
#include "ft_printf.h"
#include "get_next_line_bonus.h"
```

Compile your program with the library:

```bash
cc -Wall -Wextra -Werror \
-I. -Ift_printf/include -Iget_next_line \
main.c libft.a -o program
```

## Technologies

- C
- Makefile
- Linux
- Git
- Static Libraries
- Dynamic Memory Management
- Data Structures

## Learning Objectives

- Understand pointers and memory management.
- Implement standard C library functions.
- Work with strings and file descriptors.
- Understand variadic functions.
- Build and manage static libraries.
- Implement and manipulate linked lists.

## Author

**benbiki**

1337 Coding School — Common Core