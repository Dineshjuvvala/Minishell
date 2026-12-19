# Minishell

A small interactive shell written in C. It runs selected built-in commands, launches external programs, supports basic pipelines, and includes limited job control for stopped processes.

## Objective

Practice Linux process creation, command execution, pipes, signals, and basic job management in C.

## Features

- Built-ins: `exit`, `pwd`, `cd`, and selected `echo` variables
- External programs launched with `fork` and `execvp`
- Pipelines using `|`
- Prompt customization using `PS1=...`
- Basic `jobs`, `fg`, and `bg` handling
- Colored command prompt

## Technologies

- C
- POSIX/Linux process and signal APIs
- GCC-compatible compiler

## Requirements

- Linux or compatible POSIX environment
- GCC or another C compiler
- Optional `extcmd.txt` in the working directory; the source attempts to read it at startup, but does not use its contents for dispatch

## Architecture

`main.c` runs the input loop and routes commands. `minishell.h` contains shared declarations and the job structure. `functions.c` handles input, parsing, built-ins, external execution, signals, and job operations. `builtin.c` lists command names classified as built-ins.

## Working Principle

The shell reads a line, extracts its first word, and checks the built-in list. Built-ins run in the shell process. Other commands are tokenized and launched with `fork` and `execvp`. Pipeline commands connect child processes through pipes. Stopped jobs are recorded in a linked list for basic `jobs`, `fg`, and `bg` operations.

## Folder Structure

```text
projects/Minishell/
├── main.c       # Shell setup and command loop
├── minishell.h  # Shared declarations and job structure
├── functions.c  # Input, command execution, pipelines, signals, and jobs
└── builtin.c    # Built-in command name list
```

## Compile and Run

From the repository root:

```sh
gcc -Wall -Wextra projects/Minishell/main.c \
  projects/Minishell/functions.c projects/Minishell/builtin.c \
  -o minishell
./minishell
```

## Sample Output

```text
Minishell$:~pwd
/home/user/project
Minishell$:~echo $$
12345
```

The prompt spacing, path, and process ID depend on the environment.

## Author

J. Dinesh
