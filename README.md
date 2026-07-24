# Terminal Session Recorder (`record.exp`)

A lightweight, robust terminal session recording tool for macOS and Unix environments. This tool addresses the known limitation in macOS's built-in `/usr/bin/script` utility, which fails to handle window resize (`SIGWINCH`) signals properly, often corrupting terminal output formatting during window resizes.

Combining an Expect script ([record.exp](file:///Users/edjacks/files/personal/2026/20260724__record.exp/record.exp)) with a shell integration snippet ([bashrc_snippet](file:///Users/edjacks/files/personal/2026/20260724__record.exp/bashrc_snippet)), this project provides seamless session logging with real-time terminal window resizing, automatic file permissions, and post-session log compression.

---

## Features

- **Dynamic Window Resizing (`SIGWINCH` Handling)**: Traps window resize signals and updates row/column dimensions on the slave pseudo-terminal (PTY) in real time.
- **Automatic Log Compression**: Automatically compresses log files with `gzip` as soon as the terminal session ends.
- **Secure Permissions**: Restricts log file permissions (`0600` - read/write owner only) immediately upon creation to protect sensitive session output.
- **Automatic Shell Hook**: Includes a shell startup snippet to automatically record interactive terminal sessions while avoiding recursive nested recording loops.
- **Terminal Agnostic**: Works with macOS Terminal.app, iTerm2, Ghostty, Alacritty, Kitty, WezTerm, and any standard terminal emulator.

---

## Example

Below is a demonstration of `record.exp` recording a terminal session:

![record.exp Demo](record.gif)

---

## Files in this Repository

- [record.exp](file:///Users/edjacks/files/personal/2026/20260724__record.exp/record.exp): Expect script that manages shell spawning, `SIGWINCH` trapping, session logging, and log compression.
- [bashrc_snippet](file:///Users/edjacks/files/personal/2026/20260724__record.exp/bashrc_snippet): Shell initialization code snippet that checks TTY recording state and launches `record.exp` automatically.
- [record.gif](file:///Users/edjacks/files/personal/2026/20260724__record.exp/record.gif): Animated GIF demonstration of `record.exp` recording a terminal session.

---

## Prerequisites

- **macOS** or Unix-like environment
- **Expect** (`/usr/bin/expect` is pre-installed on macOS, or install via `brew install expect`)
- **gzip** (standard on Unix/macOS)

---

## Installation

### 1. Install `record.exp`

Copy `record.exp` to a directory in your executable search path (e.g., `~/bin`):

```bash
mkdir -p ~/bin
cp record.exp ~/bin/
chmod +x ~/bin/record.exp
```

### 2. Configure Shell Startup

Add the contents of [bashrc_snippet](file:///Users/edjacks/files/personal/2026/20260724__record.exp/bashrc_snippet) to your shell configuration file.

#### For Bash (`~/.bashrc` or `~/.bash_profile`):

```bash
# Record interactive terminal sessions using record.exp
if [[ $- == *i* ]] && hash tty 2>/dev/null; then
    if [ "$UNDER_EXPECT" = "1" ]; then
        export RECORDED_TTY=$(tty)
        unset UNDER_EXPECT
    fi

    CURRENT_TTY=$(tty)
    if [ -n "$CURRENT_TTY" ] && [ "$RECORDED_TTY" != "$CURRENT_TTY" ]; then
        if [ -x ~/bin/record.exp ]; then
            exec ~/bin/record.exp "$BASH"
        fi
    fi
fi
```

#### For Zsh (`~/.zshrc`):

```zsh
# Record interactive terminal sessions using record.exp
if [[ $- == *i* ]] && hash tty 2>/dev/null; then
    if [ "$UNDER_EXPECT" = "1" ]; then
        export RECORDED_TTY=$(tty)
        unset UNDER_EXPECT
    fi

    CURRENT_TTY=$(tty)
    if [ -n "$CURRENT_TTY" ] && [ "$RECORDED_TTY" != "$CURRENT_TTY" ]; then
        if [ -x ~/bin/record.exp ]; then
            exec ~/bin/record.exp "$SHELL"
        fi
    fi
fi
```

---

## Usage

### Automatic Recording

Once configured in your shell startup file, every new interactive terminal session automatically starts recording. You will see a notification line when a new terminal session opens:

```text
Recording started to /Users/<username>/Documents/logs/YYYYMMDD-HHMMSS__<PID>__bash.log
```

When you close the terminal or type `exit`, the session logging releases the file and compresses it into a `.gz` archive.

### Manual Recording

You can also trigger recording manually for any target shell executable:

```bash
# Record default shell ($SHELL)
~/bin/record.exp

# Record a specific shell
~/bin/record.exp /bin/zsh
```

---

## Log Storage & Reading Logs

Logs are stored in `~/Documents/logs/` using the following naming convention:

```text
~/Documents/logs/YYYYMMDD-HHMMSS__<PID>__<SHELL_NAME>.log.gz
```

### Viewing Log Files

Because the logs are automatically gzipped upon session exit, you can inspect them without decompressing using standard tools:

```bash
# View compressed log output in stdout (macOS)
gzcat ~/Documents/logs/20260724-170000__12345__bash.log.gz

# Page through log with zless
zless ~/Documents/logs/20260724-170000__12345__bash.log.gz

# Decompress log file in-place if needed
gunzip ~/Documents/logs/20260724-170000__12345__bash.log.gz
```

---

## How It Works

1. **Expect Wrapper**: `record.exp` sets environment variables `IN_EXPECT=1` and `UNDER_EXPECT=1` and spawns a login shell inside an Expect PTY container (`interact`).
2. **TTY Tracking**: The shell snippet checks if `RECORDED_TTY` matches `CURRENT_TTY`. This prevents infinite loops when spawning child shells inside an already-recorded terminal.
3. **Resize Trap**: An Expect signal handler listens for `SIGWINCH` events:
   ```tcl
   trap {
       set rows [stty rows]
       set cols [stty columns]
       stty rows $rows columns $cols < $spawn_out(slave,name)
   } SIGWINCH
   ```
   When the terminal emulator window is resized, `stty` updates the row and column dimensions of the slave PTY, preventing broken line wraps or misaligned text UI displays.
4. **Teardown & Compression**: When the interactive shell exits, Expect releases the log file handle and executes `gzip`, keeping disk usage efficient.

