# libasm

A small library of C standard functions rewritten in **x86-64 assembly** (NASM, Intel syntax), built as part of the 42 curriculum.
The goal: work directly with registers, the System V calling convention, syscalls and the stack, and link the result with C code.

## Functions

| Function | Description |
|---|---|
| `ft_strlen` | String length |
| `ft_strcpy` | Copy a string |
| `ft_strcmp` | Compare two strings |
| `ft_write` | `write` syscall, sets `errno` on error |
| `ft_read` | `read` syscall, sets `errno` on error |
| `ft_strdup` | Duplicate a string with `malloc` |

### Bonus: linked lists
| Function | Description |
|---|---|
| `ft_atoi_base` | Convert a string in any base to an int |
| `ft_list_push_front` | Add a new node at the start of a list |
| `ft_list_size` | Count the nodes of a list |
| `ft_list_sort` | Sort a list with a comparison function |
| `ft_list_remove_if` | Remove the nodes matching a reference, with a custom free function |

## Build
Requirements: Linux x86-64, `nasm`, `make`.

```bash
make        # libasm.a with the mandatory functions
make bonus  # adds the list functions

