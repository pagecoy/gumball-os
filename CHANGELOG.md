# Changelog

Changes happening to Gumball will be available here.
**Format: MM-DD-YY**  

## Version 1.3.0 - 10-31-26

### File Rearrangement
GFS version information now lives in [docs/GFS](/docs/GFS/). The old root `GFS.md` moved to `docs/GFS/GFS2.md` since it was about GFS2. **Added** `docs/GFS/GFS3.md`, the GFS3 design document (planned for v2.0.0). `GFS.md` in root is now a short overview that links to each version.

### Added
* `defrag` command. Compacts the data region and reports how many bytes it reclaimed.
* Space checks in `touch`, `mkdir`, `echo [TEXT] > [FILE]`, and `mv` (between folders). They compact if the disk is full, and print `fs: no data space left` instead of writing past the end of the disk.

### Changed
* `rm` now removes an entry from its folder's child list in place instead of writing a new copy at the end. No new dead space per delete. But `mv` between folders still writes a new list for the destination folder, so it still leaves one dead copy: an update for `mv` will be implemented alongside GFS3. Information about GFS3 is [docs/GFS/GFS3.md](/docs/GFS/GFS3.md)
* GFS2 data region now reclaims dead space (old file contents, old child lists) through compaction. But compaction only runs when space is full and when you run `defrag`.

### Fixed
* Writes could run past the end of the RAM disk and corrupt memory when the disk filled up.
* `mv home home/sub` (moving a folder into itself) detached the folder from the tree and made it unreachable. It now errors with `cannot move '...' into itself`.

### Files Changed
* `/kernel/fs/fs.c`: new `fs_compact`, `fs_ensure_space`, `fs_defrag`, `fs_is_inside`; updated `fs_remove_child`, `fs_touch_file`, `fs_mkdir`, `fs_write_file`, `fs_rename_file`.
* `/kernel/fs/fs.h`: added `fs_defrag`.
* `/kernel/shell/shell.c`: new `defrag` command and help line, version string bumped to v1.3.0.
* `/docs/GFS/`: new `GFS2.md` (moved from root), new `GFS3.md`. `/GFS.md` rewritten as an overview.

## Version 1.2.1 - 08-24-26
### Fixed
* `echo [TEXT] > [FILE]` no longer overflows `content_buffer` when the written content exceeds 255 bytes; it now truncates safely and warns instead of writing past the stack buffer.
* `rm` now refuses to delete the current directory, or any ancestor of it, instead of silently corrupting `current_dir` and leaving the prompt showing `//`.
* `mkdir docs/` (and any path with a trailing slash) now creates `docs`, not a directory literally named `docs/`.
### Files Changed
* `/kernel/shell/shell.c`: `shell_execute`.
* `/kernel/fs/fs.c`: new `fs_is_unsafe_target`, `fs_resolve_path`

## Version 1.2.0 - 08-04-26
### Added
* `mv` can now move files between directories, not just rename in place.
* `rm` now accepts `-r` (delete non-empty directories) and `-f` (don't error on a missing target) flags.
* `ls` can list a directory without `cd`-ing into it first (e.g. `ls home`).
* `touch`, `mkdir`, `echo [TEXT] > [FILE]`, `cat`, and `mv` can all now operate on nested paths (e.g. `touch home/notes.txt`) without needing to be inside that directory.

### Files Changed
* `/kernel/fs/fs.c`: `fs_resolve_path`, `fs_remove_entry`, updated `fs_touch_file`, `fs_mkdir`, `fs_write_file`, `fs_cat_file`, `fs_rename_file`, `fs_list_files`, `fs_remove_path` (was `fs_remove_file`), `fs_init`
* `/kernel/fs/fs.h`: updated `fs_remove_file` signature to `fs_remove_path`, added new parameter to `ls`.
* `/kernel/shell/shell.c`: new commands added.


## Version 1.1.0 - 08-03-26
### Added
* `mv` command to rename files, doesn't move files yet.
### Files Changed
* `/kernel/fs/fs.c`: `void fs_rename_file(...) {`
* `/kernel/fs/fs.h`: `void fs_rename_file(...);`
* `/kernel/shell/shell.c`: `term_write("...")`...`else if (str_equal(cmd, "mv")) {`

## Initial Commit version 1.0.0 - 08-03-26
No changes. Minimal features (view initial commit of README)