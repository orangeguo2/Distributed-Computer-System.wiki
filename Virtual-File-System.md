Implement a simple version of this type of file system as a virtual file system that is supported by a file system driver, but is implemented as a user-space application. These virtual file systems use regular files on the host operating system as block-oriented devices.

Fsx600 file system uses Fuse (File system in User space) to implement a file system that can be mounted and used just like a regular file system. The design of this file system has a superblock for the volume, inode and block bitmaps to track free inodes and blocks, inodes that represent files and directories, and a pool of blocks that can be allocated and used.


#### Test
The 'mkfs-x6' program is used to generate an empty disk image of a specified size (e.g. ./mkfs-x -size 50M big.img).<br/>
The 'mktest' program creates a 1MB disk image that contains several files and directories (e.g. ./mktest test.img).<br/>
read-image.c is used to read and check file system images<br/>