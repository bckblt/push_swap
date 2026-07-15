# push_swap

A sorting algorithm project in C that sorts a stack of integers using two stacks (`a` and `b`) and a limited set of operations, aiming to do so in as few moves as possible.

## About

`push_swap` is a 42 School project centered on algorithmic thinking and complexity. Given a list of integers as arguments, the program must sort them into ascending order in stack `a`, using only a small set of allowed operations, and print the resulting sequence of operations to stdout. The challenge lies in finding a sorting strategy that minimizes the number of operations, especially as the input size grows (100, 500 numbers, etc.).

The implementation here uses a **radix sort**-based approach (`radix.c`) alongside a custom strategy (`bckblts_sort_alg.c`) to keep the move count efficient for larger stacks.

## Allowed operations

| Operation | Description |
|---|---|
| `sa` / `sb` / `ss` | Swap the first two elements of stack a / b / both |
| `pa` / `pb` | Push the top of one stack to the top of the other |
| `ra` / `rb` / `rr` | Rotate stack a / b / both up (first element becomes last) |
| `rra` / `rrb` / `rrr` | Reverse rotate stack a / b / both (last element becomes first) |

## Project structure

| File | Description |
|---|---|
| `push_swap.c` | Entry point — parses input and triggers the sorting process |
| `push_swap.h` | Struct/type definitions and function prototypes |
| `bckblts_sort_alg.c` | Custom sorting algorithm implementation |
| `radix.c` | Radix sort-based sorting strategy |
| `actions.c` | Implementations of the stack operations (sa, pb, rra, etc.) |
| `list_cfg.c` | Stack/list configuration and setup |
| `stcmove.c` | Stack movement helper logic |
| `ft_check.c` | Input validation (duplicates, non-integer arguments, overflow, etc.) |
| `ft_makeone.c` | Helper for building/normalizing the stack |
| `utils.c` / `utils_vers2.c` | General utility functions |
| `checker_linux` | Precompiled checker binary to verify that a sequence of operations correctly sorts the stack |
| `Makefile` | Build rules for the project |

## Compilation

```bash
make        # builds the push_swap executable
make clean  # removes object files
make fclean # removes object files and the executable
make re     # rebuilds everything from scratch
```

## Usage

```bash
./push_swap 2 1 3 6 5 8
```

This prints the list of operations needed to sort the stack.

To verify correctness with the checker:

```bash
ARG="2 1 3 6 5 8"
./push_swap $ARG | ./checker_linux $ARG
```

`checker_linux` should print `OK` if the operations correctly sort the stack, or `KO` otherwise.

## Resources

While building and debugging this project, the following resources were especially helpful:

- **[Bash Reference Manual / GNU User Manuals](https://www.gnu.org/software/bash/manual/)** — used for understanding shell argument parsing and piping output between `push_swap` and the checker.
- **[Stack Overflow](https://stackoverflow.com/)** — used to research sorting algorithm complexity, radix sort implementation details, and edge cases around integer overflow and duplicate detection.

## Author

[bckblt](https://github.com/bckblt) — 42 School
