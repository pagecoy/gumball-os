# Gumball File System 3
Revolutionized file system for Gumball

**Notice:** This is a design draft for the next file system upgrade for Gumball. Currently working on it.

## Problem With GFS2: Why it wasted space

At first development, GFS2 worked as it should. `touch`/`mkdir` made files and folders, data was written in the RAM, deleting a file removes the pointer to it. But the biggest problem was fragmentation. 

GFS2 only wrote forward, it never looked back at previous data. In a scenario where you edit a file's content, the new content would be written where the next free byte is. But the old content would still be where it was, left unused and not being pointed by anything. That was the problem, fragmented data that was left as deadweight until it fills the virtual disk. 

The solution to the fragmentation was looking for these unused data and removing them, or overwriting them with actually used data. It's called compaction. For example: there are files called `file1`, `file2`, and `file3`. You deleted `file2`. The pointer to that file points to nothing now, but the data of `file2` is still there, deadweight. There is now a gap between `file1` and `file3`. What compaction does is it looks at where `file1`'s last used byte is and where `file3`'s first used byte is. If `file1`'s last byte used is at 712 and `file3` starts at 932, there's a 220 byte gap. That's where `file2`'s data lives. Since nothing is using these 220 bytes, compaction moves `file3`'s bytes to the left so that they start right after `file1` which is 713. 

Compaction worked well. I implemented a `defrag` command so you can run compaction on demand and a check on some commands (`mkdir`, `touch`, `echo >`) that checks if there's still space in the virtual disk before you write anything new.

The problem was solved, but there was still one more thing: this couldn't scale. Compaction only worked automatically when space almost got full. In a working scenario, you wouldn't run defrag on every edit/delete that you do on files. That meant that the deadweight still exist, we just had something to clean it up now. It was just a patch basically.

## How Big File Systems Avoid It

I grabbed some design decisions from FAT and ext so I can apply them in Gumball. In GFS2, it only knows how many entries (files) we can make (15). It had no control on arranging the data region, it only worked with it in a straight line which led to fragmentation when manipulating data. 

In FAT and ext, they have a fixed set of blocks in the data region. It's fully controlled. ext specifically had a bitmap (or free map), like switches, they flip them to 1 if it's used and 0 if not. Now that actually sounds familiar, I had the same flip-switch thing in the mailboxes analogy, it flips them to 1 if used and 0 if unused. But that was about mailboxes, the flags there says whether a mailbox slot is taken and a bitmap says whether a block is taken. 

Now how does this bitmap thing work with Gumball? Two things: better allocation and space reclamation. In GFS2, it has a pointer called `data_write_ptr` that points where to write data, just one pointer pointing to free space. It never looks back where deleted data was. With bitmaps, the system can find free space by just looking for 0s in the bitmap. How does a bit become a 0 though? It becomes a 0 when you were deleting something. Operations that manipulate data already flips these switches when you do them: if you `rm` a file, it flips that file's used blocks to 0. That's how. This is better than a pointer only looking at one place. And it also benefits the second thing: space reclamation. Understood that? :>

## Design Goals

If you came this far in reading, thank you, I'm actually writing this file myself. Here's some points of what decisions I made in redesigning the file system:
- **No deadweight:** GFS3 will reclaim space that was unused, unlike GFS2
- **Fixed Blocks of Data:** having more control over the data region, a disk driver can be added later because of this upgrade. This topic is after Disk Layout below.
- **Names move to data region:** we can have longer names for files and folders now! ^-^

## Disk Layout

The process on formatting a disk and how a working one would look:

1. **Header**
2. **Bitmap/Free map**
3. **Mailboxes**
4. **Data Blocks**

## Block Size

GFS3 cuts the data region into fixed 512-byte blocks. A file or folder owns as many whole blocks as it needs, and blocks are never shared between files. 512B matches a real disk sector, so a disk driver can read and write blocks directly later on.

A 1MB disk (how big my virtual test disk is) has 2048 blocks, so the bitmap is 256 bytes (1 bit per block).

The tradeoff: a 1-byte file still takes a whole block, so up to 511 bytes go unused. That waste is capped at one partial block per file, unlike GFS2 where dead bytes piled up without limit.

When a file grows past its last block, it takes any free block, not necessarily the next one. The mailbox keeps a row of slots each holding a block number. If `file1` has data in block 5 and more in block 9, its slots hold `[5, 9]`. Slots that point straight to data blocks are called direct slots.

ext also has indirect slots for big files: a slot points to a block that holds nothing but more block numbers, and those point at the data. A double indirect slot adds one more level. GFS3 starts with direct slots only. With 12 slots of 512B each, the max file size is 6KB. Indirect can be added later. It helps when scaling because direct slots aren't enough for big disks.

For future me (or you right now) getting confused by the naming hierarchy:

Bit < Byte < Block:
- **Bit:** one switch, 0 or 1.
- **Byte:** 8 bits. One letter like `a` is one byte.
- **Block:** 512 bytes, which is 4,096 bits

The bitmap uses 1 bit to track 1 whole block. 2048 blocks need 2048 bits, which is 256 bytes (divide by 8). 

## Free Map

The free map is the bitmap from [How Big File Systems Avoid It](#how-big-file-systems-avoid-it). It sits right after the header, with one bit per block of the whole disk: 0 is free, 1 is taken. The header, free map, and mailbox blocks are marked 1 at format time so they're never handed out. Its size is the block count ÷ 8 bytes. On the 1MB disk that is 256 bytes, which fits in one block.

- **Allocate:** scan for the first 0, flip it to 1, use that block.
- **Free:** flip the file's bits back to 0. The data isn't erased, the block is just reusable.
- **Replaces** GFS2's `data_write_ptr`, which could only say "everything past here is free" and doesn't look back at old data. 

## Mailboxes

GFS2 mailboxes had `name`, `offset`, `size`, `type`, `used`, and `parent`. GFS3 changes:

- **`name` is gone.** Names live in the parent folder's entries (see [Folders](#folders)). A mailbox no longer knows its own name.
- **`offset` is gone.** 12 direct slots replace it. Each slot holds a block number, so `[5, 9]` means "read block 5, then block 9". See [Block Size](#block-size).
- **`size` means bytes, for files and folders.** GFS2 used child count for folders. Bytes for both means one routine reads either, and the blocks used is `size ÷ 512`, rounded up.
- **Tombstones stay.** `rm` marks a mailbox `used = 0` instead of removing it, so every other mailbox keeps its number. Folders refer to children by mailbox number.

Each mailbox is 32 bytes: `size` (4 bytes), `type`, `used`, `parent` (3 total bytes, 1 byte each), 12 slots at 2 bytes (24 bytes), and 1 byte padding. One mailbox is 32 bytes, 16 mailboxes fill one block. 

**Slot notes:**
- In the calculation above, 12 slots are 24 bytes. Each slot is 2 bytes. That can cover 65,536 blocks (32MB). If you scale past that disk size, they'd need to be 4 bytes.
- A slot value of 0 means "no block here". Block 0 is the header, so no file's data is ever there.

### How many mailboxes

Not hardcoded. Calculated when the disk is formatted. The 16KB below is not a mailbox size (one mailbox is 32 bytes). It's a planning ratio: we assume an average file takes about 16KB, so a disk gets 1 mailbox per 16KB (ext's usual ratio):

```
total_blocks   = disk_size ÷ 512
mailbox_count  = disk_size ÷ 16384 (16KB), rounded up to a multiple of 16, clamped to 16-128
mailbox_blocks = mailbox_count × 32 ÷ 512
bitmap_blocks  = total_blocks ÷ 8 ÷ 512, rounded up
data_start     = 1 + bitmap_blocks + mailbox_blocks
```

The 128 cap exists because `parent` is a signed byte. Widening it raises the cap.

Example, 1MB disk: 2048 blocks, 64 mailboxes (4 blocks), 1 bitmap block, data starts at block 6.

## Folders

A folder is a mailbox whose blocks hold a list of entries, like a phone book. Each entry is a name plus a mailbox number: `notes.txt -> 7`. The mailbox holds the size and block slots. The name only exists in the folder entry, stored once. Just like how ext does it.

Why not keep the name in the file's own blocks:
- `ls` would read one scattered block per file instead of one folder block.
- If the file name was in a block where it also writes data, it'll be difficult to differentiate whether each byte is its name or the file's content.
- Looking up a name would mean opening every child.

Entry format, fixed at 64 bytes (8 per block):
- 1 byte: mailbox number. 0 means the entry is empty (0 is root, which no folder lists).
- 63 bytes: name, null-terminated, so up to 62 characters.

How operations touch a folder:
- **create:** fill the first empty entry, or append a new one (taking a new block if full).
- **rename:** edit that one entry. The file is untouched.
- **delete:** clear the entry and free the mailbox and its blocks.
- **lookup:** scan entries, compare names.

Root has no parent, so no folder lists it. Its name `/` is a special case in code. Variable-length entries (like ext) could replace the fixed 64 bytes later.

## Header

The header sits at block 0. It's the disk's table of contents: it tells the
code where every region starts, so nothing is hardcoded and any disk size works.

| field | meaning |
| --- | --- |
| `magic` | "GFS3", so the code can recognize the format |
| `block_size` | 512 bytes |
| `total_blocks` | blocks on the disk (2048 for 1MB) |
| `bitmap_start` | block where the free map begins |
| `mailbox_start` | block where the mailboxes begin |
| `mailbox_count` | how many mailboxes exist |
| `data_start` | block where data blocks begin |
| `free_blocks` | running count of free blocks, so a `df`-style command is instant |
| `num_files` | how many mailboxes are in use |

Example layout for a 1MB disk with 64 mailboxes (4 blocks):

- Block 0: header
- Block 1: free map
- Blocks 2-5: mailboxes
- Blocks 6-2047: data (2,042 blocks)

## Limits (and what to change to lift them)

| limit | value | why | to lift it |
| --- | --- | --- | --- |
| Mailboxes | 128 | `parent` is a signed byte (-1 = no parent, so 0-127) | make `parent` unsigned (about 255) or 2 bytes |
| File size | 6KB | 12 direct slots × 512B | add indirect slots |
| Folder entries | 96 | a folder is a file, so 6KB ÷ 64B | indirect slots |
| Disk size | 32MB | slots are 2 bytes (65,536 blocks × 512B) | 4-byte slots |
| Name length | 62 chars | 64-byte entry: 1 byte mailbox number + 63 name bytes | variable-length entries |
| Small files | 1 block min | fixed 512B blocks | smaller blocks |