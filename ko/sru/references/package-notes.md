## 패키지별 특이사항

### 공통 원칙: UCA에 없는 패키지는 base LTS archive를 상속

UCA는 "base Ubuntu보다 새로운 OpenStack 컴포넌트를 제공"하는 목적이므로, 해당 패키지의 upstream 버전이 base LTS archive와 같거나 호환되면 UCA에 **별도 backport하지 않는다**. 이 경우 UCA 사용자는 base LTS의 패키지를 그대로 사용.

**감지 방법**: `cmadison <pkg>`에 해당 UCA pocket 항목이 없으면 상속. 또는 컨테이너에서 `add-apt-repository cloud-archive:<openstack-release> && apt-cache madison <pkg>` 출력이 base archive만 나옴.

**실제 사례**:
- `ceph` — Dalmatian/Epoxy/Flamingo UCA에 없음. Noble UA 19.2.3 상속
- `gnocchi` — Dalmatian/Epoxy/Flamingo/Gazpacho UCA에 없음. Noble UA 4.6.0 상속

**SRU 의미**: Noble UA SRU 하나가 해당 UCA 릴리스들도 자동 커버. 별도 debdiff 불필요. LP bug에 `"Dalmatian/Epoxy/Flamingo inherit from noble archive"` 명시.

### Ceph (검증: 2026-04-17, 버전 표는 2026-12-01 다시 조회, rmadison/cmadison + pull-lp-source 6개 release 교차 확인)

**핵심 분류**: Ceph는 **MRE (Microrelease Exception)** 대상. 개별 패치 cherry-pick 대신 upstream point release 전체를 그대로 올리는 것이 허용된다.
- 근거: https://ubuntu.com/project/docs/SRU/reference/special/ (새 upstream microrelease), 패키지별 예외는 https://ubuntu.com/project/docs/SRU/reference/package-specific/
- 실측 사례: `ceph (17.2.9-0ubuntu0.22.04.1) jammy` changelog 상단에 "New upstream point release (LP: #2100625)" 기록 — 17.2.7 → 17.2.9 전체 bump, 개별 패치 cherry-pick 아님
- 실측 사례: `ceph (19.2.3-0ubuntu0.24.04.1) noble` "New upstream stable release (LP: #2119024)"

MRE를 쓸 때의 워크플로우 분기:
- upstream point release 다운로드 → `dch -v <newver>-0ubuntu0.<YY>.<MM>.1` → `debian/rules` / `debian/control` 갱신 → sbuild
- 일반 SRU의 `quilt import` / DEP-3 / `debian/patches/` 작업은 건너뜀 (단, Ubuntu-only 패치가 유지되는지 검토 필요)

**OpenStack ↔ Ceph 버전 매핑** (2026-12-01 cmadison 기준):

| UCA OpenStack | Ceph upstream | Codename | Ubuntu base |
|---|---|---|---|
| mitaka | 10.2.11 | Jewel | trusty |
| queens | 12.2.13 | Luminous | xenial |
| stein | 13.2.9 | Mimic | bionic |
| train | 14.2.22 | Nautilus | bionic |
| ussuri | 15.2.17 | Octopus | bionic |
| wallaby / xena | 16.2.15 / 16.2.14 | Pacific | focal |
| yoga | 17.2.9 | Quincy | focal |
| bobcat | 18.2.4 | Reef | jammy |
| caracal | 19.2.3 | Squid | jammy |
| dalmatian / epoxy / flamingo | (UCA 별도 backport 없음 — noble base ceph 19.2.3 사용) | Squid | noble |
| gazpacho | 20.2.0 | Tentacle | noble |
| hibiscus | (UCA 별도 backport 없음 — resolute base ceph 20.2.0 사용) | Tentacle | resolute |

**rmadison 기준 UA 릴리스별 Ceph** (2026-12-01):

| Ubuntu | 현재 버전 | Codename | 비고 |
|---|---|---|---|
| focal (20.04) | 15.2.17-0ubuntu0.20.04.6 | Octopus | ESM (Ubuntu Pro) |
| jammy (22.04) | 17.2.9-0ubuntu0.22.04.4 | Quincy | LTS standard |
| noble (24.04) | 19.2.3-0ubuntu0.24.04.3 | Squid | LTS standard. base upload는 `19.2.0~git20240301.4c76c50-0ubuntu6` (release 당시 stable 미배포 → snapshot) |
| resolute (26.04) | 20.2.0-0ubuntu2.1 | Tentacle | LTS standard |
| stonking (26.10) | 20.2.4+ds1-0ubuntu1 | Tentacle | interim |
| tenacious (27.04) | 20.2.4+ds1-0ubuntu3 | Tentacle | devel (SRU 대상 아님) |

Oracular/Plucky/Questing 은 현재 EOL (rmadison 결과에 없음 = archive에서 제거됨).

**UCA 정책 — Noble LTS 이후 backport 생략**:
- cmadison ceph 결과에 dalmatian/epoxy/flamingo UCA 항목이 **없음**. 이는 의도적: UCA는 "base Ubuntu보다 새로운 OpenStack을 제공"하는 목적인데, ceph 19.2.3은 noble/jammy UCA caracal까지 이미 제공되므로 dalmatian/epoxy/flamingo UCA에는 별도 backport 하지 않는다 (gazpacho는 Tentacle 20.2.0을 따로 backport한다)
- 즉 Dalmatian/Epoxy/Flamingo 운영체는 **noble 의 `ceph` 패키지를 그대로 사용**. SRU 시 noble UA만 건드리면 이들 UCA 도 자동 상속

**cmadison의 `jammy-…/gazpacho` ERROR 줄** (2026-12-01 확인):
- `cmadison <pkg>`를 실행하면 `ERROR:root:Could not download source for jammy-proposed/gazpacho` / `jammy-updates/gazpacho`가 먼저 출력된다. ceph뿐 아니라 gnocchi, nova에서도 똑같이 나온다
- cmadison이 존재하지 않는 jammy 기반 Gazpacho 조합을 조회해서 생기는 줄이고 패키지 상태와는 관계없다. Gazpacho UCA는 noble 기반이며 같은 출력의 `gazpacho | noble-updates` 줄로 확인한다 (ceph는 `20.2.0-0ubuntu2~cloud0`)

**Regression 실제 사례 — "Where problems could occur" 작성 참고**:
- `ceph (19.2.3-0ubuntu0.24.04.2) noble` changelog: "Remove entries added in 19.2.3 SRU to fix regression in rendering ceph-mgr-dashboard due to missing JavaScript files (LP: #2134985)" — 직전 SRU 에서 추가한 entries 가 dashboard JS 파일 누락을 유발 → 즉시 regression fix SRU 가 뒤따랐음. MRE 사용 시 build artifacts/assets 누락에 주의해야 하는 사례

**Security vs SRU 혼재**:
- 같은 Ubuntu 릴리스 시리즈에 `<release>` target SRU 와 `<release>-security` target 이 changelog 에 번갈아 나타남
- 일반 SRU: LP bug 기반, `<release>` target
- Security Team 업로드: CVE 기반, `<release>-security` target
- 두 업로드는 동일 upstream version 에서도 별도 iteration 번호를 공유 (예: `17.2.9-0ubuntu0.22.04.1` jammy + `17.2.9-0ubuntu0.22.04.2` jammy-security). 패치 생성 시 최신 version 번호 기준으로 `dch -i` 할 것

### Gnocchi (검증: 2026-04-20, 버전 표는 2026-12-01 다시 조회, rmadison/cmadison + 7 release 교차 확인)

**핵심 분류**: **Universe-only, upstream은 OpenStack 밖의 독립 프로젝트**. Ubuntu archive 전 시리즈(Jammy/Noble/Resolute/Stonking)에서 `universe`. upstream은 OpenStack governance와 opendev Gerrit 밖의 `gnocchixyz/gnocchi`(GitHub)이고 release가 계속 나온다(아래 표의 4.7 계열). 그래서 OpenStack `stable/*` 브랜치에는 cherry-pick source가 없다.

**영향**:
- main이 아닌 **universe 패키지**라 업로드 권한은 MOTU 쪽이다. SRU 절차는 main과 같다
- 패치마다 `gnocchixyz/gnocchi`에 같은 수정이 있는지 먼저 찾는다. 있으면 DEP-3 `Origin: upstream, <commit URL>`(고쳐서 가져오면 `backport`)로 쓴다. upstream에 없는 수정만 `Origin: vendor`로 쓰고, upstream에 보낸 뒤 `Forwarded: <URL>`을 적는다. 보내지 않았으면 `Forwarded: no`와 이유를 적는다

**rmadison 기준 UA 릴리스별 gnocchi** (2026-12-01):

| Ubuntu | 버전 | 비고 |
|---|---|---|
| jammy (22.04) | 4.4.1+git2022033113.2339b9e9-0ubuntu1.1 | universe, Yoga |
| noble (24.04) | 4.6.0-0ubuntu2.1 | universe, Caracal 기반 |
| resolute (26.04) | 4.7.0+git2026012910.795f8f24-0ubuntu1.1 | universe, Gazpacho 기반 |
| stonking (26.10) | 4.7.1-0ubuntu1 | universe, interim |

**UCA backport 현황**:
- Focal 기반 (victoria/wallaby/xena/yoga) — 존재. yoga UCA: `4.4.1+git2022033113.2339b9e9-0ubuntu1~cloud0` (Focal ESM 영역)
- Jammy 기반 (zed/antelope/bobcat/caracal) — 존재, **main** component. caracal은 `4.6.0-0ubuntu2.1~cloud0`
- Resolute 기반 hibiscus — 존재 (`4.7.1-0ubuntu1~cloud0`)
- **Noble 기반 (dalmatian/epoxy/flamingo/gazpacho)에 gnocchi 없음** — Noble UA 4.6.0 상속 (위 "공통 원칙" 섹션 참조)

**SRU 타겟 요약**:
- Jammy/Noble/Resolute/Stonking UA: universe SRU (MOTU)
- Focal UCA Yoga + Jammy UCA Zed/Antelope/Bobcat/Caracal + Resolute UCA Hibiscus: UCA SRU (main)
- Dalmatian/Epoxy/Flamingo/Gazpacho: 별도 SRU 없음 — Noble UA 상속

## Useful Commands
```bash
# 버전 확인
rmadison <source-pkg>          # UA 전체 series
cmadison <source-pkg>          # UCA 전체 pocket (위에서 아래 최신→과거 정렬, 스크롤 전체 확인 필수)

# 소스 가져오기 (UA)
pull-lp-source <source-pkg> <release>

# 소스 가져오기 (UCA) — URL 포맷
dget <url-to-dsc>
# 예: http://ubuntu-cloud.archive.canonical.com/ubuntu/pool/main/<init>/<pkg>/<pkg>_<version>~cloud0.dsc
#    http://ubuntu-cloud.archive.canonical.com/ubuntu/pool/main/g/gnocchi/gnocchi_4.6.0-0ubuntu2~cloud0.dsc

# 패치 작업
quilt push -a          # 기존 패치 모두 적용
quilt import <patch>   # 새 패치 추가
quilt push             # 새 패치 적용
quilt refresh          # 패치 갱신
quilt header -e        # DEP-3 헤더 편집

# 빌드 (build-dep 설치 환경)
debuild -S -d          # 소스 패키지 빌드

# 빌드 (build-dep 미설치, debdiff 전용)
dpkg-buildpackage -S -uc -us -nc -d
#                           ^^^ no-clean: rules clean 건너뛰기

# sbuild/pbuilder (sponsor upload 전 clean 환경 재빌드)
sbuild -d <release>

# debdiff
debdiff old.dsc new.dsc > lpXXXXXXX_RELEASE.debdiff

# Git working tree reset (자동 스크립트용, Git 2.23+). 커밋하지 않은 변경과 untracked 파일이 모두 사라지므로 버려도 되는 clone에서만 쓴다
git restore --staged --worktree .   # staged+unstaged 모두 HEAD로 리셋
git clean -fdx                       # untracked 파일 삭제

# 비대화식 commit (debcommit 대체)
# 메시지와 sign-off는 references/mr-process.md의 "커밋" 절을 따른다.
git commit -s -m "<subject>

 - d/p/lp<num>-<short>.patch: <summary>"
```
