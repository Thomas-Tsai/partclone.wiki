Welcome to Partclone
======================

![partclone - running](https://raw.githubusercontent.com/wiki/Thomas-Tsai/partclone/partclone.png)

**Partclone** is a project similar to the well-known backup utility "Partition Image" a.k.a partimage. Partclone provides utilities to back up and restore used-blocks of a partition and it is designed for higher compatibility of the file system by using existing library,  e.g. e2fslibs is used to read and write the ext2 partition.

Supported File System
---------------------

**Partclone** now supports minix, ext2, ext3, ext4, hfs+, reiserfs, reiser4, vmfs3, vmfs5, jfs, ufs, xfs, f2fs, nilfs, fat, ntfs and btrfs.We made some utilies:

* partclone.ext2, ext3, ext4, extfs
* partclone.reiserfs
* partclone.reiser4
* partclone.xfs
* partclone.fat
* partclone.hfsp
* partclone.ntfs
* partclone.ufs
* partclone.vmfs
* partclone.jfs
* partclone.minix
* partclone.btrfs
* partclone.f2fs
* partclone.nilfs

Features
--------

**Partclone** provides utilities to back up and restore used-blocks of a partition and it is designed for higher compatibility of the file system by using existing library, e.g. e2fslibs is used to read and write the ext2 partition.

The goal of Partclone is to support most major file systems in the world. We spend much time to do this and continual develop for new file systame. Partclone is an **image engine**, not only to **save** the file system to an image or to **restore** an image to a partition, but also to clone devices. It also supports **pipe**, **stdin** and **stdout** which is helpful for advanced administrator to script special features via partclone utilities. For **rescue** situation, the rescue mode of Partclone would try to skip bad blocks and backup all good blocks for the partitions. The **ddrescue** program is another better solution to save bad disk while with partclone's help by listing all used blocks as **domain file**, it could make ddrescue smarter and faster when dumping a partition. All Partclone commands are in text mode and **ncurses** interface. If you prefer to save more resource, **quiet mode** could be used. All backup blocks will be vertified by **crc32** to make sure the data are correct. You could check the [usage docs](wiki/usage) to get more information.


### File System and library


| FS        | Library                          | Utility
| --------- | -------------------------------- | ------------------------------------------------------
| Btrfs     | btrfs-tools                      | partclone.btrfs
| Minix     | X                                | partclone.minix
| Ext2      | e2fsprogs                        | partclone.ext2 or partclone.extfs
| Ext3      | e2fsprogs                        | partclone.ext3 or partclone.extfs
| Ext4      | e2fsprogs                        | partclone.ext4 or partclone.extfs
| Reiserfs  | libreiserfs                      | partclone.reiserfs
| Reiser4   | reiser4progs                     | partclone.reiser4
| XFS       | xfslibs                          | partclone.xfs
| JFS       | jfsutils                         | partclone.jfs
| NTFS      | ntfsprogs                        | partclone.ntfs
| FAT 12    | X                                | partclone.fat12 or partclone.vfat
| FAT 16    | X                                | partclone.fat16 or partclone.vfat
| FAT 32    | X                                | partclone.fat32 or partclone.vfat
| exFAT     | fuse-exfat                       | partclone.exfat
| HFS plus  | X(ref:HFS Plus Volume Format)    | partclone.hfsplus , partclone.hfsp or partclone.hfs+
| UFS2      | ufsutilies                       | partclone.ufs
| VMFS      | vmfs-tools                       | partclone.vmfs
| NILFS     | nilfs-tools                      | partclone.nilfs
| F2FS      | f2fs-tools                       | partclone.f2fs


### Other Features

| features    | description                                           | partclone.blabla
| ----------- | ----------------------------------------------------- | --------------------------------
| dd          | raw copy any file                                     |  partclone.dd
| like dd     | raw copy and save as partclone image                  |  partclone.imager
| imgchk      | check image file                                      |  partclone.chkimg
| imginfo     | list image head information                           |  partclone.info
| restore     | restore any image made from partclone                 |  partclone.restore
| ntfs reloc  | deals with braindeadness with moving NTFS filesystems |  partclone.ntfsreloc
| vmfs type   | get vmfs type                                         |  partclone.VMFS\_volume\_member


Usage
-----

* [partclone](wiki/partclone).extfs, reiserfs, fat, ntfs ...
* [partclone.dd](wiki/partclone.dd)
* [partclone.chkimg](wiki/partclone.chkimg)
* [partclone.info](wiki/partclone.info)
* [artclone.restore](wiki/partclone.restore)
* [partclone.ntfsreloc](wiki/partclone.ntfsreloc)
* [partclone.VMFS_volume_member](wiki/partclone.VMFS_volume_member)
* [more Tips](wiki/Tips)

Installation
------------

* [Debian/Ubuntu](wiki/Debian-ubuntu)
* [Fedora/Red Hat/Centos](wiki/Centos)
* [Source code](wiki/Source-compile)
* [Build Debian Package](wiki/Build-Package)

Team Information
----------------

Project Admins: Thomas_Tsai

Co-developer: Jazz Yao-Tsung Wang, Steven Shiau, Ceasar Sun, Yavor Nikolov

Operating System: Linux

License: GNU General Public License (GPL)

Related Project: Diskless Remote Boot Linux (a.k.a [DRBL](http://drbl.org)) and [Clonezilla](http://clonezilla.org)
