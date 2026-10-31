# Gumball OS

A terminal-only operating system kernel, written from scratch for x86 in C and assembly. No desktop, no browser, no apps. Just a shell and a file system.

<img src="./images/gumballos-screenshot-for-readme.png" alt="Screenshot of a few commands on GumballOS terminal" width="500">

## Status

- **Version:** v1.3.0 (see [CHANGELOG.md](./CHANGELOG.md))
- **Stage:** early development. Boots in QEMU, has a working shell and file system.
- **Storage:** RAM disk only. GRUB loads `disk.img` into memory, so nothing persists across a reboot. The disk is formatted fresh every boot.
- **File system:** GFS2 is what it currently uses. GFS3 is being designed (see [`docs/GFS/GFS3.md`](./docs/GFS/GFS3.md)).

## Quick Start

Install: `qemu-system-x86`, `grub-file`, `grub-pc-bin`, `xorriso`, `mtools`, `gcc`, `build-essential`.

```bash
git clone https://github.com/pagecoy/gumball-os.git
cd gumball-os
chmod +x build.sh # or make it runnable on your OS
./build.sh
qemu-system-i386 -cdrom gumball.iso
```

Have fun!

## Commands

Use the up and down arrow keys to browse command history.

| command | usage | description |
| --- | --- | --- |
| `help` | `help` | Show the available commands |
| `clear` | `clear` | Clear the screen |
| `version` | `version` | Show Gumball version |
| `echo` | `echo [TEXT]` | Print text arguments to screen |
| `echo` | `echo [TEXT] > [FILE]` | Write text to a file (accepts nested paths, e.g. `home/notes.txt`) |
| `touch` | `touch [FILE]` | Create a new empty file (accepts nested paths) |
| `mkdir` | `mkdir [DIR]` | Create a directory (accepts nested paths) |
| `cd` | `cd [DIR\|..\|/]` | Change directory |
| `pwd` | `pwd` | Print the current directory path |
| `ls` | `ls [DIR]` | List files. Pass a path to list another directory without moving into it |
| `rm` | `rm [-rf] [FILE]` | Remove a file or directory. `-r` deletes non-empty directories, `-f` ignores missing targets |
| `mv` | `mv [OLD] [NEW]` | Rename a file, or move it into another directory |
| `cat` | `cat [FILE]` | Display file contents to screen (accepts nested paths) |
| `defrag` | `defrag` | Reclaim wasted data space in the file system |
| `debug` | `debug` | Dump raw file system state, for development use |

**Current limits (GFS2):** 16 files and folders total (root is one of them), names up to 31 characters, and `echo > file` content up to 255 bytes.

## How It Works

```
GRUB  ->  loads the kernel + disk.img (as a Multiboot module)
      ->  kernel boots, formats the RAM disk (GFS2)
      ->  shell loop: read a line, parse it, run the command
```

- **Boot:** GRUB loads the kernel and `disk.img` into RAM, then hands the kernel the address of the disk.
- **Shell:** `/kernel/shell/shell.c` reads input, keeps command history, and runs commands.
- **File system:** `/kernel/fs/fs.c` implements GFS2, with stable file references and real directories. To see how the disk is set up, look at `void fs_init(...)` in that file.

Learn more about the file system in [`GFS.md`](./GFS.md). Full details for each version are in [`docs/GFS/`](./docs/GFS/).

GFS2 only writes forward, so edits and deletes leave dead space behind. `defrag` (and automatic compaction when the disk fills up) reclaims it. GFS3 is being designed to avoid the problem.

## Things I Wanna Add

- GFS3: a block-based file system with a free map
- A nano-like text editor
- Real memory management
- A `df`-style disk usage command
- A disk driver, so files can persist across reboots
- Custom VGA fonts
- Better metadata management
- Journaling/crash recovery
- My own terminal programs, like [`mark`](https://github.com/pagecoy/mark.git)

## Why This Exists

This project started because I wanted to learn how kernels and operating systems work and create my own operating system that's stripped down to the basics (because it's easier to learn that way lol). No desktop, no apps, no distractions. I'll eventually add my own programs to it, like [`mark`](https://github.com/pagecoy/mark.git), that make it more interesting.

## Contributing

Ideas, bug reports, and PRs are welcome. This is a solo project, so replies can be slow. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License
MIT. See [LICENSE](./LICENSE)