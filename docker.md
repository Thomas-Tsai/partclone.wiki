run by docker

example:

clone ext3 from vdb1 to vdb2

```
docker run -it --privileged=true --device=/dev/vdb1 --device=/dev/vdb2  tlinux/partclone partclone.ext3 -d -b -s /dev/vdb1 -o /dev/vdb2
```

https://hub.docker.com/repository/docker/tlinux/partclone/general

