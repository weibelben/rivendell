# Rivendell

Rivendell is the last holy house, storing the greatest surviving collection of Elven and Dúnedain records in the Third Age. It also backs up all the photos I take on my phone.

**Maintenance of this was moved to https://github.com/weibelben/nebuchadnezzar/tree/main/immich**

### Immich Setup 

Created a separate volume on my home ubuntu server

```shell
sudo vgs
sudo lvcreate -L 100G -n immich ubuntu-vg
sudo mkfs.ext4 -L immich /dev/ubuntu-vg/immich
sudo mkdir -p /srv/immich
sudo blkid /dev/ubuntu-vg/immich
```

Update /etc/fstab

```shell
UUID=<uuid-from-blkid>  /srv/immich  ext4  defaults,noatime  0  2
```

Mount and create folders

```shell
sudo systemctl daemon-reload
sudo mount -a
sudo mkdir -p /srv/immich/library /srv/immich/postgres
df -h /srv/immich
```

Configure immich docker setup by following this
[Documentation](https://docs.immich.app/overview/quick-start/)
