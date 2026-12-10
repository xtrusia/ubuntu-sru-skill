# Verification environment

The available deployment method differs by release. **Check charm support first.**

## Choosing the environment

| Release type | Deployment method | Notes |
|-------------|----------|------|
| Jammy (22.04) | Juju charm bundle (`yoga/stable`, `--base ubuntu@22.04`) | Without `--base` it deploys on Focal, so always specify it |
| Noble (24.04) | Juju charm bundle (`latest/edge`, `--base ubuntu@24.04`) | `openstack-origin=distro` is required, mysql-router is `latest/edge` |
| Releases without charm support (interim and so on) | **Package-based all-in-one VM** | No charm support, manual installation needed |
| UCA release | The base Ubuntu plus charm or packages | UCA source configuration needed |

## Notes for Juju charm deployment

1. **Always specify `--base`**: the `yoga/stable` charms deploy on `ubuntu@20.04` by default → for Jammy SRU verification always use `--base ubuntu@22.04`
2. **Noble charm channels**: most stable channels do not support 24.04 → check `latest/edge`, or `squid/stable` (Ceph), and so on
3. **`openstack-origin=distro`**: with `latest/edge` charms on Noble, leaving this unset leads to the wrong release being detected (bobcat, for example)
4. **`mysql-router`**: 8.0/stable does not support the 24.04 subordinate → use `latest/edge`
5. **`manila:remote-manila-plugin`**: use it instead of `manila-plugin` (scope:container) when manila-ganesha is on a separate machine
6. **`ceph-mon expected-osd-count`**: set `expected-osd-count=1` in a single-OSD environment
7. **Ceph pool size**: with a single OSD, `mon_allow_pool_size_one=true` plus `size 1, min_size 1` on each pool
8. **`default-share-backend`**: must be set manually on the manila charm (lowercase: `cephfsnfs1`)
9. **`juju info` is incomplete**: architecture information can be inaccurate → check the Charmhub API or the web directly
10. **MAAS proxy**: `archive.ubuntu.com` -proposed may be unreachable → download the .deb files directly from LP

## Package-based all-in-one deployment (releases without charm support; an example for manila with CephFS NFS)

Components:
1. Base: MariaDB, RabbitMQ, Memcached
2. Keystone
3. Ceph single node (mon + mgr + osd(loop) + mds + CephFS)
4. NFS-Ganesha (RADOS config backend)
5. Manila (API + scheduler + share, CephFS NFS backend)

Key notes:
- The Ceph bootstrap-osd keyring has to be created (`ceph auth get-or-create client.bootstrap-osd`)
- Set `mon_allow_pool_size_one=true` plus pool size 1
- On Questing (25.10) there was a sudo-rs compatibility problem → `update-alternatives --set sudo /usr/bin/sudo.ws`
- On Questing (25.10) some api-paste.ini files were missing → create them manually (keystone, manila, and so on)

## Installing -proposed packages

In a MAAS environment the proxy may block -proposed. Alternatives:

```bash
# Option 1: apt (when the proxy allows it)
echo "deb http://archive.ubuntu.com/ubuntu <release>-proposed main universe" > /etc/apt/sources.list.d/proposed.list
apt-get update
apt-get install -y -t <release>-proposed <binary-pkg> [<binary-pkg> ...]

# UCA: enable the UCA proposed pocket, not the base Ubuntu -proposed
add-apt-repository -y cloud-archive:<openstack-release>-proposed
apt-get update
apt-get install -y <binary-pkg> [<binary-pkg> ...]
apt policy <binary-pkg>   # the source must be <ubuntu-release>-proposed/<openstack-release>

# Option 2: download the .deb directly from LP (when the proxy blocks it)
wget "https://launchpad.net/ubuntu/+archive/primary/+files/<pkg>_<version>_all.deb"
# Drop the epoch (1:) from the version: 1:18.0.1-0ubuntu2.3 → 18.0.1-0ubuntu2.3
dpkg -i *.deb
```
