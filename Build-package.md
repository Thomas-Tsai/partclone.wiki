Build Package
=============

get source tarball from SourceForge or NCHC

1. SourceForge: http://sourceforge.net/projects/partclone/files/
2. NCHC: http://partclone.nchc.org.tw/download/
    
    wget http://partclone.nchc.org.tw/download/testing/src/partclone-0.2.69.tar.gz

Add DRBL Repository (ALL File System Support) (need root permission)
-----------------------------------------------------------------------

    deb http://free.nchc.org.tw/drbl-core drbl stable testing unstable dev
    deb-src http://free.nchc.org.tw/drbl-core drbl stable testing unstable dev

add repository key
------------------

    wget http://drbl.nchc.org.tw/GPG-KEY-DRBL; apt-key add GPG-KEY-DRBL


fit dependence
----------------
    
    apt-get update
    apt-get build-dep partclone



build source code
-----------------

    tar zxvf partclone-0.2.69.tar.gz
    cd partclone-0.2.69
    ./configure --enable-all --enable-ncursesw --enable-static
    make
    make install

build deb files
---------------
    
    tar zxvf partclone-0.2.69.tar.gz
    cd partclone-0.2.69/
    cp -r README.Package/debian.sid debian
    dch -i
    debuild


