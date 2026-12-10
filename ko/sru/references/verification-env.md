# 검증 환경 구성

릴리스별로 사용 가능한 배포 방식이 다르다. **charm 지원 여부를 반드시 먼저 확인**할 것.

## 환경 선택 기준

| 릴리스 유형 | 배포 방식 | 비고 |
|-------------|----------|------|
| Jammy (22.04) | Juju charm bundle (`yoga/stable`, `--base ubuntu@22.04`) | `--base` 미지정 시 Focal로 배포되므로 반드시 명시 |
| Noble (24.04) | Juju charm bundle (`latest/edge`, `--base ubuntu@24.04`) | `openstack-origin=distro` 필수, mysql-router는 `latest/edge` |
| charm이 없는 릴리스 (interim 등) | **패키지 기반 all-in-one VM** | charm 미지원, 수동 설치 필요 |
| UCA 릴리스 | 해당 base Ubuntu + charm 또는 패키지 | UCA source 설정 필요 |

## Juju charm 배포 시 주의사항

1. **`--base` 필수 지정**: `yoga/stable` charm은 기본 `ubuntu@20.04`에 배포됨 → Jammy SRU 검증 시 반드시 `--base ubuntu@22.04`
2. **Noble charm 채널**: 대부분의 stable 채널이 24.04 미지원 → `latest/edge` 또는 `squid/stable`(Ceph) 등 확인 필요
3. **`openstack-origin=distro`**: Noble에서 `latest/edge` charm 사용 시 설정 안 하면 잘못된 릴리스 감지 (bobcat 등)
4. **`mysql-router`**: 8.0/stable은 24.04 subordinate 미지원 → `latest/edge` 사용
5. **`manila:remote-manila-plugin`**: manila-ganesha가 별도 머신일 때 `manila-plugin` (scope:container) 대신 사용
6. **`ceph-mon expected-osd-count`**: 단일 OSD 환경에서 `expected-osd-count=1` 설정 필수
7. **Ceph pool size**: 단일 OSD 시 `mon_allow_pool_size_one=true` + 각 pool `size 1, min_size 1`
8. **`default-share-backend`**: manila charm에서 수동 설정 필요 (소문자: `cephfsnfs1`)
9. **`juju info` 불완전**: 아키텍처 정보가 부정확할 수 있음 → Charmhub API 또는 웹에서 직접 확인
10. **MAAS 프록시**: `archive.ubuntu.com` -proposed 접근이 안 될 수 있음 → LP에서 직접 .deb 다운로드

## 패키지 기반 all-in-one 배포 (charm 미지원 릴리스, manila CephFS NFS 구성 예)

구성 요소:
1. Base: MariaDB, RabbitMQ, Memcached
2. Keystone
3. Ceph single-node (mon + mgr + osd(loop) + mds + CephFS)
4. NFS-Ganesha (RADOS config backend)
5. Manila (API + scheduler + share, CephFS NFS backend)

핵심 주의사항:
- Ceph bootstrap-osd keyring 생성 필요 (`ceph auth get-or-create client.bootstrap-osd`)
- `mon_allow_pool_size_one=true` + pool size 1 설정
- Questing(25.10)에서는 sudo-rs 호환 문제가 있었다 → `update-alternatives --set sudo /usr/bin/sudo.ws`
- Questing(25.10)에서는 일부 api-paste.ini가 없었다 → 수동 생성 필요 (keystone, manila 등)

## -proposed 패키지 설치 방법

MAAS 환경에서 프록시가 -proposed를 차단할 수 있음. 대안:

```bash
# 방법 1: apt (프록시 접근 가능 시)
echo "deb http://archive.ubuntu.com/ubuntu <release>-proposed main universe" > /etc/apt/sources.list.d/proposed.list
apt-get update
apt-get install -y -t <release>-proposed <binary-pkg> [<binary-pkg> ...]

# UCA: base Ubuntu의 -proposed가 아니라 UCA proposed pocket을 켠다
add-apt-repository -y cloud-archive:<openstack-release>-proposed
apt-get update
apt-get install -y <binary-pkg> [<binary-pkg> ...]
apt policy <binary-pkg>   # 출처가 <ubuntu-release>-proposed/<openstack-release>인지 확인

# 방법 2: LP에서 직접 .deb 다운로드 (프록시 차단 시)
wget "https://launchpad.net/ubuntu/+archive/primary/+files/<pkg>_<version>_all.deb"
# 버전에서 epoch(1:) 제거: 1:18.0.1-0ubuntu2.3 → 18.0.1-0ubuntu2.3
dpkg -i *.deb
```
