## Launchpad MR 생성 프로세스

debdiff가 준비된 후, `~ubuntu-openstack-dev` git 저장소에 MR을 생성하여 스폰서 리뷰를 받는다.

### 산출물·changelog distribution·OpenStack 시리즈·git target branch 매핑

| 산출물 | changelog distribution | OpenStack | git target branch |
|--------|------------------------|-----------|-------------------|
| Ubuntu Archive Jammy 22.04 | `jammy` | Yoga | `stable/yoga` |
| UCA Jammy-Zed | `jammy-zed` | Zed | `stable/zed` |
| UCA Jammy-Antelope | `jammy-antelope` | Antelope (2023.1) | `stable/2023.1` |
| UCA Jammy-Bobcat | `jammy-bobcat` | Bobcat (2023.2) | `stable/2023.2` |
| Ubuntu Archive Noble 24.04 | `noble` | Caracal (2024.1) | `stable/2024.1` |
| UCA Jammy-Caracal | `jammy-caracal` | Caracal (2024.1) | `stable/2024.1` |
| UCA Noble-Dalmatian | `noble-dalmatian` | Dalmatian (2024.2) | `stable/2024.2` |
| UCA Noble-Epoxy | `noble-epoxy` | Epoxy (2025.1) | `stable/2025.1` |
| UCA Noble-Flamingo | `noble-flamingo` | Flamingo (2025.2) | `stable/2025.2` |
| UCA Noble-Gazpacho | `noble-gazpacho` | Gazpacho (2026.1) | `stable/2026.1` |
| Ubuntu Archive Resolute 26.04 | `resolute` | Gazpacho (2026.1) | `stable/2026.1` |
| UCA Resolute-Hibiscus | `resolute-hibiscus` | Hibiscus (2026.2) | `master` (`stable/2026.2` branch는 아직 없음) |
| Ubuntu Archive Stonking 26.10 | `stonking` | Hibiscus (2026.2) | `master` (`stable/2026.2` branch는 아직 없음) |

세 값은 서로 다른 축이다.

- git target branch는 OpenStack release를 나타낸다.
- changelog distribution은 archive base와 OpenStack release의 조합을 나타낸다.
- `jammy-updates/caracal`, `jammy-staging/caracal` 같은 archive pocket/path는 세 번째 축이며 git branch나 changelog distribution이 아니다.
- `stable/2024.1`은 UA Noble의 `noble`과 UCA Jammy-Caracal의 `jammy-caracal`이 함께 사용한다. `stable/2026.1`도 UA Resolute의 `resolute`와 UCA Noble-Gazpacho의 `noble-gazpacho`가 함께 쓴다. git branch만 보고 changelog distribution을 추론하지 않는다.

> **주의: 이 표는 2026-12-01 기준이고(nova 저장소 branch 목록과 `cmadison`으로 확인) 시간이 지나면 계속 확장된다.** EOL이 된 interim UA(Oracular, Plucky, Questing)는 표에 넣지 않았다. 새 OpenStack 릴리스(예: 2026.1 Gazpacho 이후의 H/I/… 시리즈)가 나올 때마다 `stable/YYYY.N` 브랜치가 추가되고 UCA에 새 distribution이 열린다. 작업 시점에 반드시 `git ls-remote https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<pkg>`로 현재 브랜치 목록을 확인할 것.

### 단계

#### 1. Git 저장소 클론 및 브랜치 체크아웃
```bash
git clone https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<package>
cd <package>
git checkout stable/<openstack-series>
```

#### 2. 패치 적용
```bash
# 패치 파일을 debian/patches/에 복사
cp <patch-file> debian/patches/
# series에 추가
echo "<patch-filename>.patch" >> debian/patches/series
```

#### 3. Changelog 작성

**OpenStack 패키지의 팀 저장소 MR에서는 UA·UCA 모두 최상단 changelog distribution을 `UNRELEASED`로 유지한다.** MR 설명에는 실제 대상 Ubuntu release 또는 UCA distribution을 기록한다. 기존 released stanza는 보존하고, 실제 archive upload를 준비할 때만 아래 distribution으로 finalize한다.

changelog 작성·갱신 전에 [SKILL.md](../SKILL.md)의 "Pocket 및 버전 선행 점검"을 수행한다. release·updates·security·proposed의 최신 source와 대기 중인 upload를 확인하고, 팀 Git base와의 차이를 검토해 이미 반영된 패치·changelog를 보존한다.

- **새 엔트리를 추가하는 경우** (기존에 UNRELEASED가 없을 때):
  ```
  package (version) UNRELEASED; urgency=medium

    * <high-level description> (LP: #NNNNNNN).
      - d/p/<patch-filename>: <short description>

   -- Name <email>  Date
  ```
- **기존 UNRELEASED에 추가하는 경우** (다른 사람의 변경사항이 이미 있을 때):
  `[ Author ]` 태그로 각 기여자의 변경사항을 구분한다.
  ```
  package (version) UNRELEASED; urgency=medium

    [ Original Author ]
    * d/gbp.conf: Create stable/XXXX branch.

    [ Your Name ]
    * <high-level description> (LP: #NNNNNNN).
      - d/p/<patch-filename>: <short description>

   -- Your Name <you@example.com>  Date
  ```
- **UNRELEASED 엔트리가 2개 이상인 경우** — OpenStack `stable/YYYY.N` 브랜치에서 흔하다. 브랜치 생성·cloud-archive sync가 각각 별도 커밋으로 changelog를 finalize 없이 건드려 UNRELEASED가 쌓인다 (예: gnocchi `stable/2024.1` = 한 메인테이너의 `-0ubuntu3 UNRELEASED` sync + 다른 메인테이너의 `-0ubuntu3.1 UNRELEASED` create+sync = 2개 stack). **모든 UNRELEASED + 내 변경을 최상단 UNRELEASED 엔트리 하나로 합친다.**
  - **버전은 published archive base 기준으로 정한다** (`rmadison`/`cmadison` 확인). 쌓인 UNRELEASED의 버전 번호를 따르지 않는다 — 그건 아카이브에 업로드된 적 없는 stale placeholder다. (예: noble published `-0ubuntu2`, UNRELEASED가 `-0ubuntu3`/`-0ubuntu3.1`이어도 SRU는 `-0ubuntu2.1`.)
  - 각 UNRELEASED의 bullet은 `[ Author ]` 블록으로 보존하되 **동일 bullet은 1개로 dedupe**한다.
  - 합친 뒤 최상단이 `UNRELEASED`이며 `grep -c ' UNRELEASED;' debian/changelog` 결과가 `1`인지 확인한다. changelog는 **버전 내림차순**(top이 최고 버전)을 유지하고, archive에 게시되지 않은 stale placeholder가 새 후보보다 높은 버전으로 남지 않게 한다.
- **아카이브 업로드 시 Distribution 설정**:
  - UA: Ubuntu 릴리스명 그대로 (예: `noble`, `jammy`, `resolute`)
  - UCA: `<ubuntu-release>-<openstack-release>` (예: `jammy-zed`, `jammy-antelope`, `jammy-bobcat`, `jammy-caracal`, `noble-dalmatian`, `noble-epoxy`)
  - git target branch, changelog distribution, archive pocket/path를 위 매핑의 서로 다른 축으로 확인한다.
- MR 준비·리뷰 중에는 `UNRELEASED`를 유지한다. archive upload 준비 시 실제 대상 distribution을 설정하고 publishing 상태·버전을 다시 확인한다.

#### 4. 커밋

이 스킬은 개인 SRU branch의 변경을 두 커밋으로 분리하는 것을 기본으로 한다. 대상 저장소가 명시한 더 강한 규칙이 있으면 그 규칙을 따른다.

1. patch 파일과 `debian/patches/series`만 bug-fix 커밋에 넣는다.
2. `debian/changelog`만 changelog 커밋에 넣는다. 새 OpenStack MR의 changelog 커밋 제목은 `Update changelog`로 쓴다.

```bash
git add -- debian/patches/series debian/patches/<patch-file>
git commit -s -m "Fix <bug summary>" -m "<patch and LP bug details>"

git add -- debian/changelog
git commit -s -m "Update changelog" -m "<version>"
```

두 커밋은 series별로 승인된 subject와 body를 그대로 재사용하고 version·distribution처럼 달라져야 하는 값만 바꾼다. changelog 커밋의 제목이 길어지면 version을 body로 옮겨 제목을 50자 이하로 유지한다.

대상 저장소의 과거 커밋에 `Signed-off-by`가 없어도 이 스킬은 두 커밋 모두 `git commit -s`로 만든다. 저장소 규칙이 sign-off를 금지하면 그 규칙을 따른다. 비대화식 환경에서는 EDITOR를 여는 `debcommit`을 사용하지 않는다.

#### 5. 개인 브랜치로 Push
`~ubuntu-openstack-dev` 저장소에는 직접 push 권한이 없으므로 개인 namespace로 push한다.

**브랜치 네이밍은 공식 컨벤션이 아니다** — 개인 namespace의 임시 브랜치이므로 본인이 식별 가능한 이름이면 된다. 실제 활성 MR에서 관찰된 패턴:
- `stable/<series>-lp<bug>` (예: `stable/2025.2-lp2147372`)
- `lp<bug>-<release>` (예: `lp2119646-questing`, `lp2119646-noble`)
- `bug/<bug>-<series>`, `fix-<desc>-<uca>` — 기타 자유 형식

이 스킬은 `stable/<openstack-series>/lp<bug-number>` (슬래시)를 사용한다.

**산출물 둘이 git target branch 하나를 함께 쓰는 경우** (예: `stable/2024.1`의 UA Noble과 UCA Jammy-Caracal): 위 이름은 둘에서 같아지므로, 두 산출물을 같은 개인 branch에 차례로 push하면 뒤의 push가 앞의 MR 내용을 바꾼다. push 전에 둘 중 하나로 정한다.
- **MR 하나로 다룬다 (기본)**: target branch가 같으면 두 산출물의 MR 내용(패치와 `UNRELEASED` changelog)이 같다. branch에 `.launchpad.yaml`이 있으면 push 한 번에 lpci가 UA와 UCA 빌드를 모두 돌린다(아래 "저장소 구조" 절). MR 설명에 이 MR이 다루는 산출물을 모두 적는다.
- **MR을 따로 낸다** (사용자나 리뷰어가 산출물별 MR을 요청한 경우): 개인 branch 이름 끝에 changelog distribution을 붙인다. 예: `stable/2024.1/lp<bug-number>-noble`, `stable/2024.1/lp<bug-number>-jammy-caracal`

```bash
git push git+ssh://<lp-user>@git.launchpad.net/~<lp-user>/ubuntu/+source/<package> \
  HEAD:refs/heads/stable/<openstack-series>/lp<bug-number>
```

#### 6. Launchpad 웹에서 MR 생성 (수동 — 개발자가 직접 수행)
> **이 스킬은 이 단계를 사용자가 Launchpad 웹 UI에서 직접 하는 것을 기본으로 한다.** Launchpad API(`createMergeProposal`)로도 만들 수 있지만, MR 생성은 SKILL.md "외부 쓰기 경계"의 승인 대상이다.

1. `https://code.launchpad.net/~<lp-user>/ubuntu/+source/<package>/+ref/stable/<series>/lp<bug>` 접속
2. **"Propose for merging"** 클릭
3. Target repository: `~ubuntu-openstack-dev/ubuntu/+source/<package>`
4. Target branch: `stable/<openstack-series>`
5. Description에 LP bug 번호와 변경 내용 기술
6. **"Propose Merge"** 제출

### 주의사항
- **하나의 LP 저장소에 여러 브랜치를 push**하므로, 브랜치 이름에 시리즈를 반드시 포함 (예: `stable/2024.1/lp<bug-number>`). 같은 target branch의 산출물을 MR로 따로 낼 때는 distribution도 포함 (5단계 참조)
- **UCA 자동 sync 원칙**: LTS와 짝인 UCA만 그 LTS의 UA SRU에서 자동 sync된다(`~cloud0`). 나머지 LTS 사이 UCA(Dalmatian, Epoxy, Flamingo 등)는 `~cloudN`으로 staging에 직접 올리고 별도 MR이 필요하다. 짝은 LTS가 싣는 OpenStack 릴리스를 직전 LTS 위에 올린 UCA다.
  - `jammy-staging/caracal` 같은 staging path는 archive 경로이며 git target branch나 changelog distribution이 아니다.
  - 자동 sync는 UCA branch에 UA changelog stanza를 재사용하거나, 별도로 요청된 UCA 산출물·MR을 생략할 근거가 아니다.

  | UA LTS | OpenStack | 짝 UCA (changelog distribution) |
  |---|---|---|
  | Jammy 22.04 | Yoga | `focal-yoga` |
  | Noble 24.04 | Caracal (2024.1) | `jammy-caracal` |
  | Resolute 26.04 | Gazpacho (2026.1) | `noble-gazpacho` |

- **공개한 개인 branch의 history를 다시 쓸 때**: push와 history rewrite에 대한 사용자 승인을 받은 뒤 remote SHA를 확인하고 `git push --force-with-lease=refs/heads/<branch>:<expected-old-sha> ...`를 사용한다. push 뒤 remote SHA가 의도한 local HEAD와 같은지 다시 확인한다. 개인 branch라는 이유로 `--force`를 사용하지 않는다.
- 커밋이 의도한 브랜치에서 만들어졌는지 반드시 확인 (다른 디렉토리에서 push하면 잘못된 커밋이 올라감)

### 비대화식 환경에서 커밋 서명 (GPG)

`commit.gpgsign=true`가 전역 설정된 환경에서 `git commit`을 비대화식 bash에서 실행하면 `gpg: cannot open /dev/tty`로 실패한다. pinentry가 TTY를 요구하기 때문.

해결 절차:
1. `~/.gnupg/gpg-agent.conf`에 `allow-loopback-pinentry` 확인 (Ubuntu 기본 설치는 이미 활성화된 경우 다수)
2. `~/.gnupg/gpg.conf`에 `pinentry-mode loopback` 추가 (기본값 아님 → 직접 추가):
   ```bash
   echo 'pinentry-mode loopback' >> ~/.gnupg/gpg.conf
   chmod 600 ~/.gnupg/gpg.conf
   gpg-connect-agent reloadagent /bye
   ```
3. **별도 터미널에서 한 번 서명 실행해 agent cache에 passphrase 적재**:
   ```bash
   echo test | gpg --clearsign > /dev/null
   # passphrase 입력 (gpg-agent 기본 cache는 600초이고 쓸 때마다 연장, 최대 2시간. 더 길게는 gpg-agent.conf의 default-cache-ttl·max-cache-ttl)
   ```
4. 이후 자동화 스크립트의 `git commit`이 cached passphrase로 통과

주의:
- `~/.gnupg/gpg.conf`는 전역 GPG 설정 → 작업 종료 후 원복: `rm ~/.gnupg/gpg.conf` (원래 없던 파일이면)
- 서명이 막힌다고 `commit.gpgsign=false`로 끄지 않는다. 위 절차로 agent를 준비한 뒤 다시 커밋한다.

## `~ubuntu-openstack-dev` 저장소 구조: gbp + Launchpad CI

`~ubuntu-openstack-dev` 저장소는 단순한 packaging git이 아니라 **git-buildpackage (gbp) 3-branch 모델** + **Launchpad 자체 CI (`lpci`)** 가 결합된 구조다. `.launchpad.yaml`이 있는 branch는 MR push만 해도 UA/UCA 빌드와 autopkgtest가 자동 실행된다.

### debian/gbp.conf (3-branch 모델)

실제 nova `stable/2025.1` 내용:
```ini
[DEFAULT]
debian-branch = stable/2025.1
upstream-tag = %(version)s
pristine-tar = True
upstream-branch = upstream-epoxy

[buildpackage]
export-dir = ../build-area
prebuild = [ ! -f .launchpad.yaml ] || rm .launchpad.yaml
```

- **`stable/<series>` (debian branch)**: `debian/` 디렉토리가 있는 packaging branch — 여기에 패치/changelog를 올림
- **`upstream-<codename>` (예: `upstream-epoxy`)**: upstream tarball을 풀어둔 branch
- **`pristine-tar` branch**: `pristine-tar`가 bit-exact tarball 재생성용 delta를 저장
- **`prebuild` hook**: source package에 `.launchpad.yaml`이 포함되면 안 되므로 `gbp buildpackage` 직전에 제거

즉 MR은 `stable/<series>` 브랜치만 건드리고, 나머지 두 branch는 sponsor/automation이 관리한다. upstream point release는 예외다. 새 tarball을 가져오면 세 브랜치가 모두 바뀌므로 브랜치마다 MR을 낸다([point-release.md](point-release.md) 5절).

### .launchpad.yaml (lpci recipe — 건드리지 말 것)

`.launchpad.yaml`은 **cloud-archive-tools가 중앙 관리하는 CI recipe**다 (파일 상단 주석에 "do not modify" 명시). 개별 패키지/브랜치에서 직접 수정하면 안 된다.

4단계 파이프라인이 돌아간다. 빌드하는 series는 branch마다 다르다(2026-12-01 확인: `stable/2024.1`은 noble과 jammy, `stable/2025.2`는 questing과 noble, `stable/2025.1`과 `stable/2026.1`은 devel과 noble, `master`는 devel과 resolute). `.launchpad.yaml`이 없는 branch도 있고(예: nova `stable/2024.1`), 그런 branch는 CI가 돌지 않아 로컬 빌드가 유일한 근거다.
1. **`ubuntu-build`** — 그 branch의 Ubuntu series(위 목록의 앞쪽) amd64에서 `-proposed` 활성화 → `apt build-dep` → `.deb`/`.changes` 생성
2. **`ubuntu-autopkgtest`** — `debian/tests/`가 있으면 UA 빌드 대상으로 autopkgtest
3. **`cloud-archive-build`** — UCA base series(위 목록의 뒤쪽) amd64 위에서 `ca-patches`의 해당 OpenStack 시리즈 패치 적용 → UCA staging PPA로 빌드
4. **`cloud-archive-autopkgtest`** — UCA 빌드 대상 autopkgtest

### MR 흐름에서의 의미 (중요)

- `.launchpad.yaml`이 있는 branch에서는 개인 branch에 **push하는 순간** Launchpad가 `.launchpad.yaml`을 트리거해 위 4단계를 자동 실행 → **로컬에서 sbuild를 돌리지 않아도** UA/UCA 빌드와 테스트 결과가 나온다
- **MR에는 `debian/changelog` 엔트리가 반드시 포함**돼야 한다. 기여자가 후보 버전·변경 설명·LP bug reference를 준비하고, distribution은 위 "Changelog 작성" 규칙을 따른다.
- **실제 archive 업로드(`dput`)는 여전히 수동** — 업로드 권한자가 CI 결과를 확인하고 signed source upload를 unapproved queue로 보낸다. MR 머지가 곧 archive 업로드는 아님
- 기여자가 `.launchpad.yaml`을 수정하거나 로컬 빌드 결과를 MR에 첨부할 필요 없음. gbp 3-branch도 본인이 만들 필요 없음 — `stable/<series>` 패치 그래프만 수정 (upstream point release는 위의 예외)

### 참고 경로
```bash
# gbp.conf 확인
https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<pkg>/tree/debian/gbp.conf?h=stable/<series>

# launchpad.yaml 확인 (수정 금지)
https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<pkg>/tree/.launchpad.yaml?h=stable/<series>

# CI 빌드 결과 확인
https://code.launchpad.net/~<lp-user>/ubuntu/+source/<pkg>/+ref/<branch>
```
