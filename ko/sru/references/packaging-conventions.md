## DEP-3 Header Convention (참고: LP#2130459)

**공식 스펙**: https://dep-team.pages.debian.net/deps/dep3/

패치 파일 형식: **git format-patch 헤더를 유지**하고, commit message 뒤에 DEP-3 필드를 추가한다.
OpenStack 패치는 commit message 자체가 충분한 설명이므로 **Description을 다시 작성하지 않는다**.
`Origin`과 `Bug-Ubuntu`만 추가하면 된다.

### DEP-3 필드 빠른 참조 (공식 스펙 발췌)

| 필드 | 용도 | 비고 |
|------|------|------|
| `Description` 또는 `Subject` | 필수 (둘 중 하나) | git format-patch의 `Subject:` 가 이 역할 |
| `Origin` | 패치 출처 URL | Ubuntu SRU에서 필수. prefix: `upstream`, `backport`, `vendor`, `other` |
| `Bug` | upstream 버그 트래커 URL | Ubuntu/UCA는 보통 LP를 쓰므로 `Bug-Ubuntu` 사용 |
| `Bug-<Vendor>` | 벤더별 트래커 (`Bug-Ubuntu`, `Bug-Debian` 등) | 여러 번 사용 가능 |
| `Forwarded` | `no` / `not-needed` / URL | `Bug` 필드 있으면 암묵적 `yes`. **vendor-specific 패치는 필수** |
| `Author` 또는 `From` | 작성자 (여러 명 가능) | git format-patch의 `From:` 가 이 역할 |
| `Reviewed-by` / `Acked-by` | 리뷰/승인자 | 여러 번 사용 가능 |
| `Last-Update` | 메타데이터 갱신일 (`YYYY-MM-DD`) | 선택 |
| `Applied-Upstream` | 패치가 포함된 upstream 버전 또는 commit URL | 이미 upstream 머지된 경우 사용 (단, 이 스킬에서는 사용 안 함) |

### 파싱 규칙
- 메타데이터는 RFC-2822 스타일 헤더 블록(들). 첫 번째 비어있지 않은 라인에서 시작
- 빈 줄로 헤더 블록 종료
- `---` (3개 대시) 가 나오면 파싱 종료 → git format-patch 의 diff 시작 마커와 일치
- 모든 메타데이터는 UTF-8
- **다중 줄 필드(예: `Description`) 본문 안에는 공백 줄 금지.** 공백 줄이 들어가면 파싱기가 해당 필드 종료로 해석. 문단 구분이 필요하면 `공백 + .` 한 글자만 있는 줄 사용 (Debian control file 관례):
  ```
  Description: Short summary
   First paragraph continues
   across multiple lines.
   .
   Second paragraph starts here.
  ```

### Origin prefix 선택 가이드
- **`upstream,`**: upstream에서 그대로 cherry-pick (수정 없음) — Ubuntu SRU의 일반적인 케이스
- **`backport,`**: upstream 패치를 수정해서 적용 (예: 컨텍스트 충돌 해결)
- **`vendor,`**: Ubuntu 자체에서 만든 패치 (upstream에 없음) — 이 경우 `Forwarded: no` 또는 `not-needed` 도 함께
- **`other,`**: 그 외

### Ubuntu SRU 적용 규칙 (이 스킬의 컨벤션)
- `Description` 은 추가하지 않는다 (git format-patch 의 commit message 가 대신함)
- **Bug 필드는 `Bug-Ubuntu:` 또는 `Bug:` 중 하나 사용** — 실제 업로드 확인 결과 두 형식 모두 사용됨 (DEP-3 스펙상 둘 다 유효). nova `lp2065084`는 `Bug-Ubuntu:`, nova `lp2095364`는 `Bug:` 사용. 일관성 위해 이 스킬은 `Bug-Ubuntu:`를 기본으로 하되, 기존 패치가 `Bug:`를 쓰고 있으면 유지.
- **Bug URL은 단축형 `https://bugs.launchpad.net/bugs/<num>` 사용** — 실제 업로드 전수 조사 결과 대부분 단축형을 사용. `+bug/<num>` 형식보다 `bugs/<num>`이 현재 관행.
- `Applied-Upstream`, `Last-Update` 는 사용하지 않음 — git format-patch 헤더로 충분. `Forwarded`는 `upstream`·`backport` 패치에는 쓰지 않고 `vendor` 패치에만 쓴다 (위 "Origin prefix 선택")
- `Origin` 의 commit URL은 **해당 브랜치의 머지 커밋**을 사용. 없으면 상위 브랜치(master) 커밋 사용
- git format-patch 헤더(`From <hash>`, `From:`, `Date:`, `Subject:`, body, `Change-Id`, `Signed-off-by`, `(cherry picked from ...)`)를 **제거하지 말 것**
- `quilt import` 후 `quilt refresh` 하면 diff 부분만 갱신되고 헤더는 유지됨

### 패치 파일 네이밍 (`debian/patches/`)
- 프리픽스: 반드시 `lp<bug>-` 로 시작 (실측 일관)
- 단일 패치: `lp<bug>-<short-desc>.patch`
- **복수 패치**: 두 가지 패턴이 관찰됨 — 작성자마다 다름
  - 번호 붙이기: `lp<bug>-0-<desc>.patch`, `lp<bug>-1-<desc>.patch` (예: nova `lp2065084-0-Avoid-setting-serial-...`, `lp2065084-1-Fix-device_type-lun-...`)
  - 번호 없음: `lp<bug>-<desc1>.patch`, `lp<bug>-<desc2>.patch` (예: nova `lp2095364-Add-...`, `lp2095364-Use-...`)
- 이 스킬은 **패치가 2개 이상이면 `-N-` 번호를 붙이는 방식**을 기본으로 한다 (series 파일에서 적용 순서를 명확히 하기 위함)

```
From <commit-hash> Mon Sep 17 00:00:00 2001
From: Author Name <email>
Date: ...
Subject: [PATCH] <subject>

<commit message body>

Closes-Bug: #NNNNNNN
Change-Id: I...
Signed-off-by: ...
(cherry picked from commit ...)

Origin: upstream, https://opendev.org/openstack/<project>/commit/<commit-hash>
Bug-Ubuntu: https://bugs.launchpad.net/bugs/<bug-number>

---
<diff content>
```

## Changelog Convention (참고: LP#2130459)

```
package (version) release; urgency=medium

  * <high-level bug description> (LP: #NNNNNNN).
    - d/p/<patch-filename>: <patch-specific short description>

 -- Name <email>  Date
```

**예시** (noble neutron `2:24.1.0-0ubuntu1.1`의 실제 항목, trailer만 바꿈):
```
neutron (2:24.1.0-0ubuntu1.1) noble; urgency=medium

  * Allow multiple values for DHCP keys in ovn_dhcp4_global_options
    and ovn_dhcp6_global_options (LP: #2126923).
    - d/p/lp2126923-OVN-Allow-multiple-values-in-DHCPv4-v6-options.patch

 -- Your Name <you@example.com>  ...
```

## Version Naming Rules (SRU)

**공식 문서**: https://documentation.ubuntu.com/project/how-ubuntu-is-made/concepts/version-strings/#version-adding-a-change-in-ubuntu-as-a-stable-release-update

### 핵심 원칙
- 버전 구조: `[upstream]-[debian_revision]ubuntu[X].[Y]`
- **`ubuntuX.Y` 의 `Y` 만 증가**시킨다. `X` 는 **절대 증가시키지 않는다** (`X` 증가는 개발 릴리스 전용)
- 기존 `ubuntu` 접미사가 없으면 첫 SRU는 `.1` 로 시작 (예: `-2` → `-2ubuntu0.1`, `-2ubuntu3` → `-2ubuntu3.1`)

### UA (Ubuntu Archive) — 단일 릴리스
```
기존: X.Y.Z-2              → SRU: X.Y.Z-2ubuntu0.1
기존: X.Y.Z-2ubuntu0.1     → SRU: X.Y.Z-2ubuntu0.2
기존: X.Y.Z-2ubuntu2       → SRU: X.Y.Z-2ubuntu2.1
기존: X.Y.Z-2ubuntu2.1     → SRU: X.Y.Z-2ubuntu2.2
기존: X.Y.Z-2build1        → SRU: X.Y.Z-2ubuntu0.1
```

### UA — 동일 버전이 여러 릴리스에 존재하는 경우 (`YY.MM` 삽입)

> **`YY.MM`을 넣는 경우는 둘이다.** (1) 같은 base 버전이 여러 릴리스에 있을 때(아래 설명). (2) stable 릴리스에 새 upstream 버전을 올릴 때(MRE·point release): 공식 문서의 형식은 `<upstream>-0ubuntu0.YY.MM.1`이다. OpenStack에서 (1)은 드물다. UCA가 OpenStack 릴리스별로 upstream 버전을 분리해서(caracal 29.x, epoxy 31.x, flamingo 32.x…) Ubuntu series마다 upstream 버전이 다르기 때문이다. (2)는 OpenStack point release SRU에서도 쓰인다(2026-12-01 rmadison: neutron noble `2:24.2.2-0ubuntu0.24.04.1`, horizon noble `4:24.0.1-0ubuntu0.24.04.2`). 그 패키지의 이전 point release 업로드가 쓴 형식을 changelog에서 확인하고 맞춘다.
>
> (1)의 실제 사례는 ceph처럼 동일한 `upstream-debian` revision이 여러 Ubuntu series에 동시에 발행되는 패키지다. (예: `ceph 19.2.3`이 2025-12-10에 noble/plucky/questing 3개 series에 동시 발행되면서 `0ubuntu0.24.04.1`, `0ubuntu0.25.04.1`, `0ubuntu1.25.10.1`이 필요했음) systemd와 openssh는 릴리스마다 버전이 달라 `YY.MM`을 쓰지 않고(noble `255.4-1ubuntu8.19`, `1:9.6p1-3ubuntu13.20`), cloud-init은 `~YY.MM.N` 형식(`26.2-0ubuntu1~24.04.2`)을 쓴다.

두 릴리스가 **같은 base 버전**을 공유하면 그대로 `.1` 만 붙일 수 없다(두 업로드가 같은 버전이 되어 upgradability 깨짐). 이때는 `ubuntuX` 와 증가분 사이에 **`YY.MM` 릴리스 식별자**를 삽입한다.

```
기존 (Noble 24.04, Plucky 25.04 둘 다): X.Y.Z-2
  → Noble SRU:  X.Y.Z-2ubuntu0.24.04.1
  → Plucky SRU: X.Y.Z-2ubuntu0.25.04.1

기존 (두 릴리스 모두): X.Y.Z-2ubuntu1
  → Noble SRU:  X.Y.Z-2ubuntu1.24.04.1
  → Plucky SRU: X.Y.Z-2ubuntu1.25.04.1

동일 릴리스의 다음 SRU:
  X.Y.Z-2ubuntu0.24.04.1 → X.Y.Z-2ubuntu0.24.04.2
```

**`YY.MM` 매핑**: Jammy=`22.04`, Noble=`24.04`, Oracular=`24.10`, Plucky=`25.04`, Questing=`25.10`, Resolute=`26.04`, Stonking=`26.10`

**판단 기준**: `rmadison <pkg>` 결과를 확인하고, **두 릴리스 이상이 동일한 base 버전**을 공유하면 `YY.MM` 을 삽입한다. 릴리스마다 base 버전이 이미 다르면 단순 `ubuntuX.Y` 로 충분. 새 upstream 버전을 올리는 SRU는 위 (2)에 따라 `-0ubuntu0.YY.MM.1`로 시작하고, 현재 버전에 이미 `YY.MM`이 있으면 아래 "지속성"에 따라 마지막 숫자만 올린다.

**형식 결정은 security/SRU 트랙과 무관하다.** 정식 SRU와 security 업데이트가 **동일한 `ubuntu0.YY.MM.N` 시퀀스를 공유**하므로, `YY.MM` 삽입 여부는 위 두 경우(같은 base 버전의 충돌, 새 upstream 버전)로만 정한다. 포켓(`-security` vs `-updates`)이나 CVE 여부는 형식에 영향을 주지 않는다.

검증된 사례 (2026-07-24 실측, 둘 다 `noble-security` 업로드):
- **plain (충돌 없음, 릴리스마다 버전 다름)**: `freetype 2.13.2+dfsg-1ubuntu0.1` (noble) / `2.14.2+dfsg-1ubuntu0.1` (resolute), `tar 1.35+dfsg-3ubuntu0.4`, `curl 8.5.0-2ubuntu10.11`. dfsg+Debian-revision 패키지의 다수 케이스.
- **YY.MM (충돌 있음)**: `webkit2gtk 2.52.3-0ubuntu0.24.04.1` (noble) + `2.52.3-0ubuntu0.26.04.2` (resolute) — **동일 `2.52.3-0`이 두 릴리스에 존재** → 삽입. `bind9`, `postgresql`, `redis`도 same-version 다중 릴리스 동기화라 YY.MM.

**지속성**: 한 릴리스에 `ubuntu0.YY.MM.N`이 한번 생기면 그 릴리스의 이후 업데이트는 **`YY.MM` 유지 + `N`만 증가**한다 (`.1 → .2`). 떼거나 plain으로 되돌리지 않는다. 반대로 `buildN`(no-change rebuild 마커)만 있는 릴리스의 첫 업데이트는 base가 충돌하지 않으면 plain `ubuntu0.1`로 시작한다 (`2build2 → 2ubuntu0.1`).

### Native 패키지 (Debian revision 없음)
`-` 구분자 없이 동일 규칙 적용.
```
기존: 2.0            → SRU: 2.0ubuntu0.1
기존: 2.0ubuntu0.1   → SRU: 2.0ubuntu0.2
```

### ESM (Expanded Security Maintenance) — EOL LTS 백포트

**적용 시점**: 일반 지원이 종료된 LTS (Trusty 14.04, Xenial 16.04, Bionic 18.04 등) 에 OpenStack 패키지를 백포트할 때. Ubuntu Pro 가입자에게만 제공됨.

**공식 출처**:
- 버전 접미사 규칙: [ubuntu-cve-tracker README](https://git.launchpad.net/ubuntu-cve-tracker/tree/README) — `released-esm` 상태 정의
- 포켓 구조 / APT pinning: [Ubuntu security docs - ESM](https://documentation.ubuntu.com/security/security-updates/esm/), [Pro Client docs - about_esm](https://documentation.ubuntu.com/pro-client/en/v32/explanations/about_esm/)

**ubuntu-cve-tracker README 원문 (released-esm 상태)**:
> "The package (for the given release) was vulnerable, but an update has been uploaded and published in the ESM PPA. The 'version' of such package will have a suffix, such as `+esmN` or `~esmN`, indicating that this version is available only via ESM."

#### 버전 접미사 규칙
- 기본 형식: `<base-archive-version>+esmN` (또는 `~esmN`)
- `+esm` (대부분의 경우): dpkg 비교에서 base 보다 **큰** 버전이 됨 → 자연스러운 업그레이드 경로
- `~esm` (특수 케이스): dpkg 비교에서 base 보다 **작은** 버전이 됨 → 새 upstream 버전 도입 시 차후 archive 빌드보다 낮게 유지하기 위해 사용
- N 은 1부터 시작, ESM 업데이트마다 증가 (실제 사례: `5.5.9+dfsg-1ubuntu4.29+esm16` 까지 관찰됨)

```
기존 (archive 마지막 버전): 2.0-2ubuntu0.1
  → 첫 ESM 업데이트:        2.0-2ubuntu0.1+esm1
  → 다음 ESM 업데이트:      2.0-2ubuntu0.1+esm2
  → ...
```

#### 포켓 구조
| 컴포넌트 | 포켓 이름 | 대상 |
|----------|----------|------|
| Main | `<release>-infra-updates`, `<release>-infra-security` | Ubuntu 핵심 패키지 |
| Universe | `<release>-apps-updates`, `<release>-apps-security` | community 패키지 |

- 어느 포켓인지는 그 릴리스에서 패키지의 component로 정한다. `rmadison <source-pkg>` 출력에서 suite 뒤에 `/universe`가 붙으면 universe(**`apps`** 포켓), 아무것도 없으면 main(**`infra`** 포켓)이다. 2026-12-01 기준 bionic~resolute에서 nova는 main, manila는 universe이고, jammy~resolute에서 keystone·cinder·neutron·glance·heat·horizon은 main, gnocchi는 universe다
- 예시 distribution: `bionic-infra-security`(main), `bionic-apps-security`(universe)
- Trusty/Xenial 같은 구버전은 단일 `<release>-security` 만 쓰기도 함 (포켓 통합 이전 시기). `rmadison`은 ESM pocket을 보여 주지 않으므로, Pro가 켜진 호스트의 `apt policy <pkg>`나 UCT로 실제 어느 포켓에 있는지 먼저 확인할 것

#### APT pinning 동작
Ubuntu Pro Client 가 아래 파일로 esm 포켓을 우선시한다 (priority 510, 일반 archive 는 500):
```
/etc/apt/preferences.d/ubuntu-pro-esm-infra
/etc/apt/preferences.d/ubuntu-pro-esm-apps
```
→ 따라서 **`+esm` 이든 `~esm` 이든 esm 포켓 활성화 시스템에서는 자동으로 esm 버전이 선택**된다. dpkg 단순 비교에 의존하지 말고 검증 시 `apt policy <pkg>` 로 priority 510 이 esm 포켓에 적용되었는지 확인할 것.

#### 검증 (`apt policy` 예시)
```bash
apt policy <pkg>
# 다음과 같이 esm 포켓이 510 priority 로 표시되어야 함
#   510 https://esm.ubuntu.com/apps/ubuntu xenial-apps-security/main amd64 Packages
```

#### CVE 종료 조건
- `released-esm` 상태의 CVE 는 **동일 버전이 일반 `-security` 포켓에도 publish 되어야 retire** 됨 (cve-tracker README)
- 즉, ESM-only 수정은 일반 archive 로 자동 승격되지 않음. 일반 LTS 지원 종료 후의 별도 트랙

### UCA (Ubuntu Cloud Archive)
UCA 버전은 **UA 버전 + `~cloud0`**. SRU 버전은 base UA의 EOL 여부에 따라 다름:

**Case 1: Base UA가 아직 지원 중** — UA 버전 부분을 올리고 `~cloud0` 유지
```
기존: X.Y.Z-0ubuntu2.2~cloud0   → SRU: X.Y.Z-0ubuntu2.3~cloud0
기존: X.Y.Z-0ubuntu1~cloud0     → SRU: X.Y.Z-0ubuntu1.1~cloud0
```
- 검증: `nova` UCA Caracal/Epoxy (Plucky EOL 전) 히스토리에서 확인

**Case 2: Base UA가 EOL** — UA를 더 올릴 수 없으므로 `~cloud` 번호를 올림
```
기존: X.Y.Z-0ubuntu1~cloud0     → SRU: X.Y.Z-0ubuntu1~cloud1
기존: X.Y.Z-0ubuntu1.1~cloud0   → SRU: X.Y.Z-0ubuntu1.1~cloud1
```
- 검증: `keystone` UCA Epoxy에서 확인 (Plucky EOL 후 0ubuntu1.1~cloud0 → 0ubuntu1.1~cloud1)

**판단 기준**: UCA 패키지의 upstream 버전에 해당하는 UA 릴리스(예: Epoxy→Plucky, Dalmatian→Oracular)가 EOL인지 확인
- Oracular(24.10) EOL: 2025-07 → Dalmatian UCA는 `~cloud` 번호 올림
- Plucky(25.04) EOL: 2026-01 → Epoxy UCA는 `~cloud` 번호 올림
- Questing(25.10) EOL: 2026-07 → Flamingo UCA는 `~cloud` 번호 올림 (2026-12-01 cmadison: nova flamingo `~cloud1`)
- Resolute(26.04 LTS), Noble(24.04 LTS), Jammy(22.04 LTS)는 장기 지원 → `~cloud0` 유지

UCA host base와 대응 UA 릴리스를 혼동하지 않는다. 아래 Z/A/B/C는 모두 Jammy UCA이지만 버전 판단에 사용하는 대응 UA는 OpenStack release의 원래 Ubuntu release인 Kinetic/Lunar/Mantic/Noble이다. EOL은 [Ubuntu releases](https://documentation.ubuntu.com/project/release-team/list-of-releases/)에서 확인한다.

`gnocchi`의 UCA 전용 SRU 사례:

| OpenStack | 대응 UA | UCA distribution | 현재 UCA source | UCA SRU version | 근거 |
|-----------|---------|------------------|-----------------|-----------------|------|
| Zed | Kinetic (EOL) | `jammy-zed` | `4.4.2+git2022100517.b1742b0b-0ubuntu1~cloud0` | `4.4.2+git2022100517.b1742b0b-0ubuntu1~cloud1` | EOL UA이므로 cloud suffix 증가 |
| Antelope | Lunar (EOL) | `jammy-antelope` | `4.5.0-0ubuntu1~cloud0` | `4.5.0-0ubuntu1~cloud1` | EOL UA이므로 cloud suffix 증가 |
| Bobcat | Mantic (EOL) | `jammy-bobcat` | `4.6.0-0ubuntu2~cloud0` | `4.6.0-0ubuntu2~cloud1` | EOL UA이므로 cloud suffix 증가 |
| Caracal | Noble (지원) | `jammy-caracal` | `4.6.0-0ubuntu2~cloud0` | `4.6.0-0ubuntu2.1~cloud0` | Noble SRU `4.6.0-0ubuntu2.1`을 반영하고 `~cloud0` 유지 |

이 gnocchi Bobcat 사례에는 [일반 Ubuntu multi-release 구분 suffix](https://documentation.ubuntu.com/project/how-ubuntu-is-made/concepts/version-strings/)인 `~23.10.1`을 추가하지 않는다. 현재 UCA version이 이미 `~cloud0` 계열을 만들었으므로 UCA revision인 `~cloud1`로 올린다. Bobcat과 Caracal의 현재 version이 모두 `4.6.0-0ubuntu2~cloud0`이므로 Caracal SRU `4.6.0-0ubuntu2.1~cloud0`을 먼저 release한 뒤 Bobcat SRU `4.6.0-0ubuntu2~cloud1`을 release한다. 그러면 `Bobcat current < Bobcat SRU < Caracal SRU` 순서를 유지한다.

현재 UCA source version과 distribution은 `cmadison <source>` 결과를 기준으로 하고, 대응 UA의 current/candidate version은 `rmadison <source>` 결과로 확인한다. EOL인 UA의 과거 version을 임의로 올리지 않는다. 현재 UCA version에 `~cloud` 접미사가 없으면(2026-12-01 cmadison: neutron epoxy `2:26.0.5-0ubuntu0.24.04.1`) `~cloudN`을 새로 붙이지 않는다. `~`는 dpkg 정렬에서 낮아서 현재 버전보다 작아진다. 이때는 마지막 숫자를 올리고 "최종 검증 절차"의 `dpkg --compare-versions`로 확인한다.

### UCA Distribution
UCA changelog의 distribution은 `<ubuntu-release>-<openstack-release>` 형식:
```
jammy-zed, jammy-antelope, jammy-bobcat, jammy-caracal,
focal-yoga, noble-dalmatian, noble-epoxy, noble-flamingo,
noble-gazpacho, resolute-hibiscus
```
`dch`에서 자동으로 설정되지 않으므로 수동 지정 또는 스크립트에서 처리 필요.

## 최종 검증 절차 (debdiff 생성 후 필수)

debdiff를 모두 생성한 뒤, `rmadison`과 `cmadison` 결과를 기반으로 버전 순서를 검증한다.

### 검증 항목
1. **SRU 버전 > archive 버전**: 새 버전이 기존 archive 버전보다 높아야 함
2. **SRU 버전 < devel/next 버전**: 새 버전이 개발 릴리스 버전보다 낮아야 함
3. **UCA SRU < UA SRU**: `~cloud0`이 tilde이므로 UA 버전보다 자동으로 낮음 (확인 필요)

### 검증 명령
```bash
# 버전 비교 (dpkg --compare-versions)
dpkg --compare-versions "<SRU_VERSION>" gt "<ARCHIVE_VERSION>" && echo "✓ SRU > archive"
dpkg --compare-versions "<SRU_VERSION>" lt "<DEVEL_VERSION>" && echo "✓ SRU < devel"

# UCA tilde 검증
dpkg --compare-versions "<UCA_SRU_VERSION>" lt "<UA_SRU_VERSION>" && echo "✓ UCA < UA"
```

### 현재 archive 버전 확인
```bash
rmadison <source-pkg>          # UA 버전 확인
cmadison <source-pkg>          # UCA 버전 확인
```
