## install from debian official repository 
    sudo apt-get install partclone

Current partclone can be found at sid and wheezy, thanks for the debian package maintainer.
This Debian package not include all support file system because some library not yet accept our make file patch. If you need more file system clone/restore like clonezilla, try next steps...

## or Add DRBL Repository (ALL File System Support) (need root permission)
    deb http://free.nchc.org.tw/drbl-core drbl stable testing unstable dev

and add repository key

    wget http://drbl.nchc.org.tw/GPG-KEY-DRBL; apt-key add GPG-KEY-DRBL
    apt-get update

## install
    sudo apt-get install partclone