# Pblcached

Pblcached is a proposed persistent, shared cache for QEMU.

![qemu_arch](https://github.com/pblcache/pblcache/wiki/images/qemu.png)

The idea is for QEMU instances to communicate with pblcached over a very low
latency ipc. This will allow QEMU instances to cache storage blocks not only for
local volumes, but also for volumes storaged on external networked storage
systems like Ceph and GlusterFS.
