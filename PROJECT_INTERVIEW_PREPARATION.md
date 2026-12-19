# Minishell: Technical Interview Preparation

## Project overview

This project is a small interactive shell written in C. It reads commands, runs selected built-ins directly, launches external programs, supports pipelines, and keeps a linked list of some stopped child processes.

The project source consists of `main.c`, `functions.c`, `builtin.c`, and `minishell.h`. A prebuilt `a.out` is also present, but the source files are the relevant implementation. There is no build file or test suite in the directory.

## Architecture

```text
main.c
  ├── scans input and calls get_cmd/check_cmd_type
  ├── dispatches built-ins or external commands
  └── calls fg/bg/jobs operations

functions.c
  ├── input and prompt handling
  ├── parsing and command classification
  ├── built-in and external execution
  ├── signal handling
  └── pipeline and linked-list job handling

builtin.c       Built-in command name array
minishell.h     Shared types, constants, globals, and prototypes
```

`main.c` owns the interactive loop. The helpers are declared in `minishell.h` and implemented in `functions.c`. The separate `builtin.c` file defines the list used to classify commands.

## Important files and functions

### `minishell.h`

Includes C/POSIX headers for input, strings, processes, signals, and waiting. It defines command-type constants (`NO_COMMAND`, `BUILTIN`, and `EXTERNAL`), prompt color macros, and the linked-list node `J_list`. Each node holds a process ID, a 100-character command string, and a pointer to the next node.

The header declares global state including `fg_pid`, `str`, `pid2`, `shell_pid`, `last_status`, `shell_path`, and `head`. It also declares input, parsing, execution, signal, and job functions. `<sys/wait.h>` appears twice. Some declarations, such as `sigchild_handler`, have no active installation in `main.c`.

### `main.c`

`main` clears the terminal, sets the prompt to `Minishell$:~`, records the shell PID, attempts to put the shell in its own process group, and gives the terminal to it with `tcsetpgrp`. It installs `signal_handler` for `SIGINT` and `SIGTSTP` using `sigaction`.

The infinite loop calls `scan_input`, skips only input whose first character is a space, extracts the first word using `get_cmd`, and classifies it. `fg` and `bg` call their dedicated functions. Other classified built-ins call `execute_internal_cmd`; external commands call `execute_external_cmd`. After dispatch, exact input `jobs` calls `print_jobs`.

There is a local `struct job *head = NULL;` in `main`, which shadows the global `J_list *head` used in `functions.c`. The local variable is unused; job functions use the global list.

### `functions.c`: input and prompt

`scan_input` prints the prompt in green and reads a line with `fgets` into the 100-byte global input buffer. It strips the trailing newline. If the line begins with `PS1=`, it rejects a space or tab immediately after `=`, otherwise it copies the text after `PS1=` into the prompt and appends `$:~`. The copy operations do not check destination capacity.

An empty line is converted to an empty string. `fgets` limits the amount read, but if the entered line exceeds the buffer, the remaining characters are left in standard input and may be read as a later command.

### `functions.c`: parsing and classification

`get_cmd` skips leading spaces and copies characters up to the next space or string terminator into its output buffer. It does not handle tabs as token separators, quotes, escapes, or shell expansions.

`check_cmd_type` returns `NO_COMMAND` for an empty command, `BUILTIN` if the first token matches an entry in `builtins`, and `EXTERNAL` otherwise. The built-in name list is defined in `builtin.c`.

### `functions.c`: built-in execution

`execute_internal_cmd` implements:

- `exit`: terminates the shell using `exit(0)`.
- `pwd`: calls `getcwd` into a local buffer and prints the current directory.
- `cd`: if the entire input is longer than two characters, calls `chdir(str + 3)`.
- `echo $$`: prints `getpid()`.
- `echo $?`: prints the global `last_status` integer.
- `echo $SHELL`: prints the global `shell_path` buffer.
- Other `echo` input: prints the substring beginning at `str + 5`.

The `shell_path` global is not initialized in active code; the `getcwd` setup that might have populated it is commented out in `main.c`. Therefore, `echo $SHELL` does not reliably print the environment variable. Several names in `builtins` have no implementation branch and silently do nothing.

`cd` uses a fixed offset rather than parsing arguments. It does not report `chdir` errors, support `cd` with no argument, or handle quoted paths.

### `functions.c`: external commands and pipelines

`execute_external_cmd` copies the input into a local 50-byte array, tokenizes it on spaces with `strtok`, and treats a standalone `|` token as a pipeline separator. It stores up to six commands (`MAX_CMDS`) with up to six token slots (`MAX_ARGS`) per command. Each command is terminated with `NULL` for `execvp`.

It creates the required pipes, then forks once per command. Each child connects the previous pipe to standard input and the next pipe to standard output using `dup2`, closes all pipe descriptors, and calls `execvp`. The parent closes the descriptors and waits for each PID with `WUNTRACED`.

The parent updates `last_status` from a normal exit code or signal number encoding. If a wait reports a stopped child, it adds that PID and the original input to the job list. The code sets the process group for `fg_pid` and restores terminal ownership to the shell during the wait loop, but terminal foreground handoff to the child is commented out. Process-group handling is incomplete for multi-process pipelines.

### `functions.c`: signals and jobs

`signal_handler` handles `SIGINT` and `SIGTSTP`. For `SIGINT`, when `fg_pid > 0`, it prints a newline and clears the input buffer; otherwise it calls `kill(fg_pid, SIGINT)`. Since this branch is reached when `fg_pid` is zero or negative, it does not target a valid foreground child. For `SIGTSTP`, if there is no foreground PID it prints a newline and clears the input; otherwise it sends `SIGTSTP` to the PID and clears `fg_pid`.

`add_jobs` allocates a node and appends it to the end of the global linked list. It stores the PID and command string. Allocation failure is handled by returning without adding a node. The command copy is unchecked against the 100-byte destination.

`print_jobs` walks the list and prints each saved command and PID as stopped.

`bg_cmd` takes the head job, prints a message, sends `SIGCONT`, and calls `delete_job`. This removes the job from tracking immediately; the code does not wait for it or maintain it as a running job.

`fg_cmd` checks for an empty list, takes the head PID, sends no `SIGCONT` in the active implementation, waits for that PID with `WUNTRACED`, and calls `tcsetpgrp` with the child PID rather than restoring the shell PID. It does not remove a completed job from the list. The commented-out versions in the source are inactive and do not change runtime behavior.

`delete_job` contains a loop that does not advance `cur` when the PID does not match, so a nonmatching head node causes an infinite loop. When a match is found, it relinks the list but does not free the removed node. This function is called by `bg_cmd` and the inactive `sigchild_handler`.

`sigchild_handler` loops with `waitpid(-1, ..., WNOHANG)` and calls `delete_job`, but it is not installed by `main`. The signal code uses functions that are generally unsafe in asynchronous signal handlers, including printing and list manipulation.

### `builtin.c`

Defines the null-terminated `builtins` array. It includes common shell names such as `echo`, `cd`, `pwd`, `exit`, and many others. The array is only a classifier list; the presence of a name does not mean the project implements that command.

## Execution flow

1. Startup clears the terminal, initializes shell process-group state, and installs `SIGINT`/`SIGTSTP` handlers.
2. The shell prints a colored prompt and reads one line.
3. `scan_input` handles prompt customization or returns a command line.
4. `get_cmd` extracts the command word and `check_cmd_type` classifies it.
5. Built-ins are called directly in the shell process. `fg` and `bg` use their dedicated job functions.
6. External input is tokenized, optionally split into pipeline stages, and executed in forked children.
7. The parent waits for children, updates `last_status`, records stopped children, and restores terminal process-group ownership in the current implementation.
8. `jobs` prints records from the global linked list.

## Data structures and concepts

- **Dynamic process creation:** `fork` creates child processes, and `execvp` replaces each child with a requested program found through `PATH`.
- **Pipes:** `pipe` creates file descriptors, and `dup2` redirects standard input and output to connect pipeline stages.
- **Waiting and status:** `waitpid` synchronizes with child processes; `WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED`, and `WTERMSIG` inspect returned status.
- **Signals:** `SIGINT` and `SIGTSTP` are handled for interactive interruption and stopping; `SIGCONT` is used by `bg_cmd`.
- **Linked list:** `J_list` stores stopped process records. Appending in `add_jobs` is O(n), and printing is O(n).
- **Templates are not used:** This is a C project using fixed-size arrays and POSIX APIs.

## Complexity

Parsing is linear in the input length. Pipeline setup and waiting grow with the number of pipeline stages, bounded in this code by fixed arrays. Appending a job is O(n) because it traverses to the list tail. Printing is O(n). The current `delete_job` can loop forever when the head PID does not match the requested PID.

## Build and run

From the repository root:

```sh
gcc -Wall -Wextra projects/Minishell/main.c \
  projects/Minishell/functions.c projects/Minishell/builtin.c \
  -o minishell
./minishell
```

The shell uses `system("clear")` during startup, so a terminal environment with `clear` is expected. No `extcmd.txt` is required in this implementation.

## Debugging approach

- For command failures, print the parsed command tokens and check `execvp` errors; the current error print is commented out in the active child path.
- For a stuck pipeline, confirm all children close unused pipe ends and that each stage receives the intended descriptor.
- For stopped-process problems, log `fg_pid`, process groups, wait status flags, and the global job-list contents around every signal and wait.
- For parsing bugs, test leading spaces, tabs, empty input, long lines, arguments with spaces, and pipe delimiters. The parser expects `|` as a separate space-delimited token.
- Use a debugger or temporary logging outside signal handlers. Logging inside handlers can introduce additional failures.
- Run compiler diagnostics with `-Wall -Wextra` and check every system-call return value while debugging.

## Limitations and correctness issues

- Input and parsed commands use fixed-size buffers. The 100-byte input is copied into a 50-byte local buffer without a length check.
- The command and argument arrays have fixed limits. There is no robust handling for too many pipeline stages or arguments.
- Parsing is space-only and does not support quoting, escaping, variable expansion, redirection, wildcard expansion, or background `&` syntax.
- Many entries in `builtins` are classified as built-ins but have no implementation.
- `shell_path` is not initialized, making `echo $SHELL` unreliable; the code should use `getenv("SHELL")` or explicitly set the buffer.
- `cd` uses a fixed substring offset and ignores errors.
- Foreground process-group and terminal control are incomplete. `tcsetpgrp` to the child is commented out, and the active `fg_cmd` terminal handoff is wrong.
- `bg_cmd` resumes and immediately removes a job from the list, so running jobs are not tracked.
- `fg_cmd` does not resume a stopped process and does not remove a completed job.
- `delete_job` can hang for a nonmatching head node and does not free the removed node.
- `sigchild_handler` is not installed; if enabled, its list handling and other signal-handler operations would need async-signal-safety review.
- The interrupt handler's `SIGINT` logic targets the foreground PID in the wrong branch.
- System-call failures are not handled consistently. No dedicated test suite or build configuration is included.

## Interview questions and answers

### 1. What does this project implement?

A basic interactive shell with selected built-ins, external command execution, pipelines, colored prompt customization, and partial stopped-job management.

### 2. Why use `fork` followed by `execvp`?

The shell must continue running after starting an external command. `fork` creates a child, and `execvp` replaces only that child with the requested program. The parent remains the shell and can wait for the child.

### 3. Why must `cd` run as a built-in?

The current working directory belongs to a process. Running `cd` in a child would only change the child’s directory; the parent shell would remain in the original directory. Therefore `cd` is executed in the shell process.

### 4. How is a pipeline created?

The input is split at standalone `|` tokens. The program creates a pipe between each adjacent pair, forks one child per command, and uses `dup2` to connect each stage’s standard output and input.

### 5. Why does each child close all pipe descriptors after `dup2`?

Once the needed descriptor has been duplicated onto standard input or output, keeping the original descriptors open can prevent EOF from reaching pipeline readers and waste file descriptors. Each child closes the originals, and the parent closes its copies after forking.

### 6. What is the difference between a process and a process group in job control?

A process is one running program instance. A process group lets a shell treat a pipeline or job as one unit for terminal ownership and signals. This implementation tracks PIDs but has incomplete process-group control, especially for pipelines.

### 7. How does the shell store stopped jobs?

`add_jobs` allocates a `J_list` node containing one PID and the command text, then appends it to the global linked list. `print_jobs` traverses that list and displays its entries.

### 8. What should happen in a correct `fg` operation?

The shell should select the job, continue it with `SIGCONT` if stopped, place its process group in the foreground with `tcsetpgrp`, wait for the group, reclaim the terminal for the shell, and keep the job record if it stops again. The active `fg_cmd` does not implement these steps reliably.

### 9. What does the current `bg` implementation do?

It sends `SIGCONT` to the head job and then calls `delete_job`. That removes the job from tracking immediately, and the deletion routine itself can hang when the target is not at the list head.

### 10. How is command type determined?

`get_cmd` extracts the first token. `check_cmd_type` compares it with the null-terminated `builtins` array. Empty input is `NO_COMMAND`, a listed name is `BUILTIN`, and anything else is treated as external.

### 11. Does the built-in list guarantee a command works?

No. It only determines classification. The active `execute_internal_cmd` has code for `exit`, `pwd`, `cd`, and `echo`; many other listed names have no implementation and do nothing.

### 12. How does `last_status` work here?

The parent updates it from the wait result: a normal exit code is stored directly, and a signal termination is stored as 128 plus the signal number. `echo $?` prints this global integer. It may be stale for built-ins, and status handling is not comprehensive for all wait outcomes.

### 13. What does `WUNTRACED` provide?

It makes `waitpid` report stopped children as well as terminated children. The external-command path uses it so that a stopped command can be added to the job list.

### 14. Identify a bug in `delete_job`.

If `cur->piid` does not match the requested PID, the loop never advances `cur` to `cur->link`, causing an infinite loop. When it does find a match, it relinks the list but does not free the removed node.

### 15. Why is the signal handling unsafe or incomplete?

The handler performs printing, string operations, and linked-list management. Many such operations are not async-signal-safe. It also signals only `fg_pid`, not an entire process group, and the `SIGINT` branch logic is inverted relative to the intended foreground behavior.

### 16. What parser limitations affect pipelines?

`strtok` splits on spaces, so the pipe character must be a separate token such as `cmd1 | cmd2`. Quoting and escaped spaces are not understood. Fixed command and argument array bounds are not checked.

### 17. What is the role of `execvp` compared with `execv`?

`execvp` searches directories listed in `PATH` when the command name does not contain a path. It also takes a null-terminated argument vector, which this shell constructs from tokens.

### 18. What would you improve first for safety?

Bound input and token storage, replace unchecked copies with length-aware operations, validate argument counts, check system-call errors, and remove the infinite-loop bug in `delete_job`. Then separate signal notification from job-list mutation.

### 19. How would you improve interactive job control?

Represent a job as a process group, put all pipeline children in that group, transfer the terminal with `tcsetpgrp`, wait on the process group, and restore terminal ownership to the shell. Update job states from `waitpid` results and retain stopped jobs correctly.

### 20. What tests would you use to evaluate the current behavior?

Check implemented built-ins (`pwd`, `cd`, `echo $$`, `echo $?`, and `exit`), a simple external program, a two-stage pipeline, prompt changes, and stopping/resuming a foreground process. Also test empty lines, too-long commands, too many arguments, invalid executables, and multiple jobs to expose the documented edge cases.

## Author

J. Dinesh
