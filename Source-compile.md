## Get Source Code

### From Git
git@github.com:Thomas-Tsai/partclone.git

### From SourceForge
http://sourceforge.net/projects/partclone/files/

## Add DRBL Repository (ALL File System Support) (need root permission)
    deb http://free.nchc.org.tw/drbl-core drbl stable testing unstable dev
    deb-src http://free.nchc.org.tw/drbl-core drbl stable testing unstable dev

and add repository key

    wget http://drbl.nchc.org.tw/GPG-KEY-DRBL; apt-key add GPG-KEY-DRBL
    apt-get update
    apt-get build-dep partclone
    ./configure --enable-all --enable-ncursesw
    make
    make install

### Centos Compile

check [here](Centos)
