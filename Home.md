Welcome to Partclone
======================

**Partclone** is a project similar to the well-known backup utility "Partition Image" a.k.a partimage. Partclone provides utilities to back up and restore used-blocks of a partition and it is designed for higher compatibility of the file system by using existing library,  e.g. e2fslibs is used to read and write the ext2 partition.

Supported File System
---------------------

**Partclone** now supports minix, ext2, ext3, ext4, hfs+, reiserfs, reiser4, vmfs3, vmfs5, jfs, ufs, xfs ,fat, ntfs and btrfs.We made some utilies:

* partclone.ext2, clone.ext3, clone.extfs
* partclone.ext4 (need e2fsprogs-1.41.3 or higher version)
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
* partclone.btrfs (based on btrfs-tools 0.19)

Features
--------

**Partclone** provides utilities to back up and restore used-blocks of a partition and it is designed for higher compatibility of the file system by using existing library, e.g. e2fslibs is used to read and write the ext2 partition.

The goal of Partclone is to support most major file systems in the world. We spend much time to do this and continual develop for new file systame. Partclone is an **image engine**, not only to **save** the file system to an image or to **restore** an image to a partition, but also to clone devices. It also supports **pipe**, **stdin** and **stdout** which is helpful for advanced administrator to script special features via partclone utilities. For **rescue** situation, the rescue mode of Partclone would try to skip bad blocks and backup all good blocks for the partitions. The **ddrescue** program is another better solution to save bad disk while with partclone's help by listing all used blocks as **domain file**, it could make ddrescue smarter and faster when dumping a partition. All Partclone commands are in text mode and **ncurses** interface. If you prefer to save more resource, **quiet mode** could be used. All backup blocks will be vertified by **crc32** to make sure the data are correct. You could check the [usage docs] to get more information.

Usage
-----

* [[partclone]].extfs, reiserfs, fat, ntfs ...
* [[partclone.dd]]
* [[partclone.chkimg]]
* [[partclone.info]]
* [[partclone.restore]]
* [[partclone.ntfsreloc]]
* [[partclone.VMFS_volume_member]]
* [[Tips|more Tips]]

Installation
------------

* [[debian-ubuntu | Debian/Ubuntu]]
* [[fedora | Fedora/Red Hat]]
* [[source compile | Source code]]

Team Information
----------------

 Project Admins: Thomas_Tsai

 Co-developer: Jazz Yao-Tsung Wang, Steven Shiau, Ceasar Sun, Yavor Nikolov
 
 Operating System: Linux
 
 License: GNU General Public License (GPL)
 
 Related Project: Diskless Remote Boot Linux (a.k.a DRBL) and Clonezilla

