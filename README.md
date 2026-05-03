<div align="center">

<img src="https://www.kali.org/images/kali-dragon-icon.svg" alt="Kali Linux Logo" width="120"/>

# Kali Linux Basic Commands

![Kali Linux](https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-blue?style=for-the-badge)

> A clean, beginner-friendly reference for essential Kali Linux terminal commands — covering navigation, file management, text editors, and system controls.

</div>

---

## Table of Contents

- [File System Navigation](#file-system-navigation)
- [File & Directory Management](#file--directory-management)
- [File Viewing & Editing](#file-viewing--editing)
- [Vim Editor](#vim-editor)
- [Useful Shortcuts](#useful-shortcuts)
- [Exit Commands Reference](#exit-commands-reference)
- [Compiling C Programs (GCC)](#compiling-c-programs-gcc)

---

## File System Navigation

| Command | Description |
|--------|-------------|
| `pwd` | Show current working directory |
| `ls` | List files and directories |
| `ls -la` | Show all files (including hidden) with details |
| `cd folder_name` | Change to specified directory |
| `cd ..` | Go to parent directory |
| `cd ~` | Go to home directory |
| `cd -` | Go to previous directory |

---

## File & Directory Management

| Command | Description |
|--------|-------------|
| `mkdir folder_name` | Create a new directory |
| `mv oldname newname` | Move or rename a file |
| `rm file.txt` | Delete a file |
| `rm -r folder_name` | Delete a folder and all its contents |
| `rmdir folder_name` | Remove an empty directory |
| `cp file1 file2` | Copy content of `file1` into `file2` |
| `touch filename` | Create a new empty file |
| `du -sh folder_name` | Show size of a folder |
| `find . -name "file.txt"` | Find a file and display its path |

---

## File Viewing & Editing

| Command | Description |
|--------|-------------|
| `cat file.txt` | Display full file content in terminal |
| `nano file.txt` | Open file in Nano (simple terminal text editor) |

### Exiting Nano
```
CTRL + X → Y → Enter
```

---

## Vim Editor

> **Vim (Vi IMproved)** is a powerful terminal-based text editor widely used for programming , configuration editing and quick file manipulation.

### Vim Modes

| Mode | Purpose |
|------|---------|
| **Normal Mode** | Default mode — navigation and commands |
| **Insert Mode** | Typing and editing text |
| **Command Mode** | Saving, quitting, searching |

### Opening a File

```bash
vim filename.txt
```

### Switching Modes

| Key | Action |
|-----|--------|
| `i` | Enter Insert mode |
| `A` | Insert at end of line |
| `o` | Insert new line below |
| `Esc` | Return to Normal mode |

### Movement (Normal Mode)

| Key | Action |
|-----|--------|
| `h` | Move left |
| `l` | Move right |
| `j` | Move down |
| `k` | Move up |
| `0` | Go to beginning of line |
| `$` | Go to end of line |
| `gg` | Go to top of file |
| `G` | Go to bottom of file |

### Editing Commands

| Key | Action |
|-----|--------|
| `x` | Delete character |
| `dd` | Delete current line |
| `yy` | Copy (yank) current line |
| `p` | Paste |
| `u` | Undo |
| `Ctrl + r` | Redo |

### Exit Commands

| Command | Action |
|---------|--------|
| `:wq` | Save and exit |
| `:q!` | Exit without saving |
| `:w` | Save only |
| `:q` | Exit (only if no unsaved changes) |

### Minimal Workflow Example

```bash
vim test.txt       # Open file
# Press i          → Enter insert mode, start typing
# Press Esc        → Return to normal mode
# Type :wq         → Save and exit
```

---

## Useful Shortcuts

| Command / Key | Description |
|---------------|-------------|
| `clear` | Clear the terminal screen |
| `history` | Show command history |
| `TAB` | Auto-complete command or path |
| `!!` | Repeat the last executed command |
| `reboot` | Restart the system |
| `shutdown now` | Immediately shut down the system |

---

## Exit Commands Reference

| Context | Command | Action |
|---------|---------|--------|
| **Nano** | `CTRL + X → Y → Enter` | Save and exit |
| **Less / More** | `q` | Quit and return to terminal |
| **General** | `exit` | Close terminal/session |
| **General** | `CTRL + D` | Exit shell |
| **General** | `CTRL + C` | Stop a running process |

---

## Compiling C Programs (GCC)

```bash
gcc code.c -o output_name   # Compile the C file
./output_name               # Run the compiled program
```

---

## Notes

- Commands are tested on **Kali Linux** but most work on any Debian/Ubuntu-based system.
- Always double-check before using `rm -r` — it permanently deletes files.
- Vim has a steep learning curve, but becomes very efficient with practice.

---

<div align="center">

*The terminal is not scary — it's where the real power lives.*
*One command at a time. Keep going.*

*Made with ❤️ for Linux beginners*

</div>