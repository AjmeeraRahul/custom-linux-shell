# Custom Linux Command Shell

A lightweight Unix shell implemented in C from scratch, built to understand how shells like `bash` work under the hood — process creation, execution, signal handling, and I/O redirection.

## Overview

This project implements a command-line shell that mimics core functionality of standard Unix shells. It supports command execution, directory navigation, parallel and sequential command chaining, output redirection, and proper signal handling — all built directly on top of Linux system calls (`fork`, `execvp`, `waitpid`) without relying on any shell libraries.

## Features

- **Command Execution** — Runs any standard Linux command using `fork()` and `execvp()`
- **Directory Navigation** — Built-in `cd` support (handles both explicit paths and `cd` with no arguments → `$HOME`)
- **Parallel Execution (`&&`)** — Run multiple commands concurrently; the shell waits for all of them to finish before returning to the prompt
- **Sequential Execution (`##`)** — Run multiple commands one after another, in order
- **Output Redirection (`>`)** — Redirect a single command's output to a file
- **Signal Handling** — Shell itself ignores `SIGINT` (Ctrl+C) and `SIGTSTP` (Ctrl+Z), while spawned child processes restore default signal behavior — so you can interrupt a running program without killing the shell
- **Dynamic Prompt** — Displays the current working directory in the prompt, just like a real shell
- **Graceful Exit** — Built-in `exit` command with proper memory cleanup

## Tech Stack

- **Language:** C
- **System Calls:** `fork()`, `execvp()`, `waitpid()`, `signal()`, `dup2()`, `open()`, `chdir()`
- **Concepts:** Process management, file descriptors, inter-process synchronization, signal handling

## Getting Started

### Prerequisites

This project uses POSIX system calls and **only runs on Linux/Unix environments** (including WSL on Windows). It will not compile on native Windows.

- GCC compiler
- A Linux, macOS, or WSL (Windows Subsystem for Linux) environment

### Build

```bash
gcc myshell.c -o myshell
```

### Run

```bash
./myshell
```

## Usage Examples

Once running, the shell displays your current directory as the prompt:

```
/home/user$
```

**Run a single command:**
```
/home/user$ ls -l
```

**Change directory:**
```
/home/user$ cd Documents
```

**Run commands in parallel:**
```
/home/user$ sleep 2 && echo "Hello" && ls
```
All three commands are launched simultaneously; the shell waits for all to complete.

**Run commands sequentially:**
```
/home/user$ echo "Step 1" ## echo "Step 2" ## echo "Step 3"
```
Each command runs only after the previous one finishes.

**Redirect output to a file:**
```
/home/user$ ls -l > output.txt
```

**Exit the shell:**
```
/home/user$ exit
```

## Project Structure

```
.
├── myshell.c     # Main shell implementation
└── README.md
```

## Design Notes

- Input parsing is delimiter-driven: the shell first checks for `>` (redirection), then `&&` (parallel), then `##` (sequential), and defaults to single-command mode otherwise.
- `cd` is implemented as a shell built-in (not forked as a subprocess) since a child process changing directory would have no effect on the parent shell's working directory.
- Child processes reset `SIGINT`/`SIGTSTP` to default behavior after `fork()`, so a program like a text editor or `sleep` can be interrupted normally, even though the shell itself ignores those signals to stay alive.
- Memory for parsed commands and word arrays is dynamically allocated and freed after each execution cycle to avoid leaks during long shell sessions.

## Possible Improvements

- Support for input redirection (`<`) and pipes (`|`)
- Command history and up-arrow recall
- Background execution with `&`
- Environment variable expansion (`$VAR`)
- Tab-completion support

## Author

**Ajmeera Rahul**
B.Tech, Computer Science and Engineering, VNIT Nagpur