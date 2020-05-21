**JRAMFS** is a filesystem in RAM that jotaOS uses when booting from the CD in order to provide a shell without the need to install the operating system onto the hard disk.

It's exactly the same as [JOTAFS](https://github.com/jotaOS/jotaOS/wiki/JOTAFS) in most aspects; and here I detail the differences.

* In JRAMFS there are no blocks, but block-sized (512 bytes) areas in dynamic memory.
* There is no superblock either, but a [`map`](https://github.com/jotaOS/STL/wiki/map) with inode numbers (`uint32_t`) as keys, and an object `INODE` as value. This `INODE` is the exactly same struct as in JOTAFS.
* There is no "free inode" concept, only `INODE` objects.
* The only reserved inodes are `INULL` (0) and `ROOT` (1, instead of 2 like in JOTAFS).
* In files, the DBPs and IBPs of its `INODE` are literal pointers (`uint8_t*`) saved as a block ID (`uint32_t`).
* In directories, only the first DBP is used, and contains a pointer to a `map` (aka Red-Black tree), whose keys are strings (file names) and values are inode numbers (`uint32_t`).