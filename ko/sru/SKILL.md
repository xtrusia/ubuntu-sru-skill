---
name: sru
metadata:
  last-verified: "2026-12-01"
description: "Track and manage Ubuntu SRU (Stable Release Update) progress for Ubuntu Archive and UCA packages, plus Ubuntu Security Team CVE update preparation. Use when the user says '/sru', 'SRU status', 'SRU progress', asks which stage an SRU is in or what comes next, asks about Ubuntu/UCA package backporting, or prepares a universe/multiverse CVE security update. Also use for Korean phrasing such as 'SRU 상태', 'SRU 진행 상황', 'SRU 다음 단계', '백포트'. Covered package classes and the security track are described in the body."
---

# Ubuntu SRU Tracker

Ubuntu Archive (UA) 및 Ubuntu Cloud Archive (UCA) 패키지에 upstream 패치를 백포트하는 SRU 프로세스를 추적합니다. OpenStack 컴포넌트(nova, manila, keystone 등)가 주 대상이며, 동일 워크플로우를 따르는 LTS core 패키지(ceph, cloud-init 등)도 커버합니다.

이 파일은 순서대로 따라가는 체크리스트다. 자세한 규칙, 예시, 다른 트랙의 절차는 `references/`에 있고, 체크리스트 항목이 언제 어느 파일을 읽을지 알려 준다.

| 파일 | 내용 |
|---|---|
| [references/templates.md](references/templates.md) | SRU 버그 description, verification 댓글, verification 태그 |
| [references/packaging-conventions.md](references/packaging-conventions.md) | DEP-3, changelog, 버전 규칙, 최종 버전 검증 |
| [references/mr-process.md](references/mr-process.md) | OpenStack 브랜치 매핑, MR 절차, UCA 자동 sync |
| [references/package-notes.md](references/package-notes.md) | MRE 대상, 패키지별 특이사항, 자주 쓰는 명령 |
| [references/point-release.md](references/point-release.md) | upstream point release 전체를 올리는 절차 |
| [references/kernel.md](references/kernel.md) | 커널 패치 메일 |
| [references/security-update.md](references/security-update.md) | CVE 보안 업데이트 (정식 SRU와 다른 트랙) |
| [references/verification-env.md](references/verification-env.md) | 검증 환경 구성, `-proposed` 패키지 설치 |
| [references/test-ppa.md](references/test-ppa.md) | 업로드 전 테스트 PPA 워크플로우 |

## 설정값

이 스킬은 아래 값을 사용자 환경에서 받아 쓴다. 값이 필요한 단계(changelog·커밋 작성, 서명, 개인 namespace push, 테스트 PPA)에 들어갈 때 그 값이 없으면 사용자에게 묻는다. 상태 조회와 단계 안내처럼 읽기만 하는 요청은 이 값 없이 바로 진행한다.

| 값 | 용도 |
|---|---|
| `DEBFULLNAME`, `DEBEMAIL` | changelog trailer, git author·committer, `git format-patch`의 `From:` |
| `<lp-user>` | Launchpad 계정. 개인 git namespace, 테스트 PPA(`ppa:<lp-user>/lp<bug>`) |
| `<KEYID>` | 소스 패키지와 커밋에 서명할 GPG 키 |

### 작성자 정보 확인

- Ubuntu packaging changelog entry, git commit author·committer, `git format-patch` 헤더는 모두 `$DEBFULLNAME <$DEBEMAIL>`로 같아야 한다. 전역 git 설정이 다르면 저장소 단위로 맞춘다.
- SRU branch를 push하기 전에 세 가지를 확인한다.
  - `git show --no-patch --format='%an <%ae> / %cn <%ce>' HEAD` 출력의 양쪽이 `$DEBFULLNAME <$DEBEMAIL>`이다.
  - `debian/changelog` trailer가 `$DEBFULLNAME <$DEBEMAIL>`이다.
  - 생성한 `git format-patch` 파일의 `From:`이 같은 값이다.

## 외부 쓰기 경계

이 스킬이 기본으로 하는 일은 조회, 로컬 작업, 초안 작성이다. 아래 동작은 외부 상태를 바꾸므로 사용자가 그 대상과 내용을 확인하고 승인한 뒤에만 실행한다.

- Launchpad 쓰기: 버그 생성, description 수정, 댓글, 첨부(debdiff), 태그·status·assignee 변경, 구독(`ubuntu-sponsors` 등), MR 생성과 MR 댓글
- 업로드: `dput`(archive, UCA staging, 테스트 PPA 모두)과 PPA 생성
- `git push`(개인 namespace 포함)와 태그 push
- 메일 전송(`git send-email`, `submittodebian` 등)과 Debian BTS·upstream 보고

적용 규칙:

- 체크리스트의 "첨부", "코멘트 작성", "태그 추가", "push", "MR 생성", "업로드" 항목은 초안과 실행할 명령을 준비해 보여 주는 데까지가 기본이다.
  - 작업을 시작할 때 받은 "준비해 줘", "진행해 줘"는 게시 승인이 아니다.
  - 초안과 대상을 보여 준 뒤에 받은 "올려", "진행해"가 그 동작의 승인이다.
- 승인은 동작 하나에 대한 것이다. 한 릴리스나 한 댓글에 대한 승인을 다른 릴리스나 다음 댓글로 넓히지 않는다.
- 조회(`rmadison`, `cmadison`, Launchpad·큐·리포트 읽기), 소스 내려받기, 로컬 빌드와 테스트, 로컬 커밋은 승인 없이 진행한다.
- Launchpad에 쓰기 직전에 대상 버그를 다시 조회해 제목이 그 패키지와 주제에 맞는지 확인한다. 번호 한 자리가 틀리면 다른 사람의 공개 버그에 댓글이나 첨부가 올라간다.
- changelog, 패치 헤더, 댓글에 쓰는 번호(LP 버그, CVE, 커밋 해시)는 기억으로 쓰지 않는다. 쓴 뒤에 원본과 `grep`으로 대조한다.
- 버그 description을 고칠 때는 쓰기 직전에 현재 본문을 다시 읽는다.
  - 초안을 만들 때 읽은 본문과 다르면 그 사이에 누가 고친 것이다. 덮어쓰지 않고 그 변경을 합친 초안을 다시 보여 준다.
  - 쓴 뒤에는 다시 읽어 의도한 내용인지 확인한다. 누가 언제 바꿨는지는 버그의 `+activity` 페이지에서 본다.

## SRU 흐름과 단계 안내

사용자가 진행 상황을 묻거나 다음에 할 일을 물으면 아래 흐름에서 지금 어느 단계인지 먼저 정한다. 그다음 그 근거, 다음 단계, 다음 단계를 누가 움직이는지(사용자, 스폰서, SRU team, 자동 처리)를 함께 알려 준다.

```
Prepare ──> [업로드 권한이 없을 때만: Sponsor request ──> Sponsoring queue ──> Sponsor review/upload] ──> Unapproved queue
        ──> SRU review (accept/reject) ──> -proposed (builds publish)
        ──> Release gate (모두 필요: Verify · autopkgtest · Aging) ──> -updates (phased rollout)
```

| 단계 | 하는 일 | 누가 움직이나 | 이 단계라는 근거 | 이 스킬에서 볼 곳 |
|---|---|---|---|---|
| Prepare | SRU 버그 설명(Impact/Test Plan/Where problems could occur), 패치·debdiff 또는 MR, 테스트 PPA 빌드와 재현 | 작성자(driver) | SRU 템플릿이 없거나 debdiff·MR이 없음 | "SRU Process Checklist" 0~2 |
| Sponsor request | debdiff는 버그에 `ubuntu-sponsors` 구독, git-ubuntu MP는 reviewer를 `ubuntu-sponsors`로 지정. OpenStack 팀 저장소는 팀 reviewer 규칙 | 작성자 | 준비가 끝났고 작성자에게 업로드 권한이 없음 | 체크리스트 1 "Upload 또는 sponsor 요청" |
| Sponsoring queue | 스폰서를 기다린다 | 스폰서 | 버그나 MP가 [sponsoring overview](https://sponsoring-reports.ubuntu.com/)에 보임 | — |
| Sponsor review / upload | 스폰서가 재현·패치·버전·빌드를 검토하고 업로드하거나 수정을 요청 | 스폰서 | 스폰서 댓글, MP 리뷰 상태 | — |
| Unapproved queue | 업로드가 SRU 리뷰를 기다린다 | SRU team | Launchpad `https://launchpad.net/ubuntu/<series>/+queue?queue_state=1`에 버전이 보임 | — |
| SRU review | accept면 `-proposed`로 가고 버그에 `verification-needed-<series>` 태그가 붙는다. reject면 이유를 고쳐 다시 올린다(reject된 버전 번호는 재사용 가능) | SRU team | queue에서 사라짐, 버그 태그·댓글 | 체크리스트 1 끝 |
| -proposed | 아키텍처별 빌드가 끝나고 바이너리가 게시된다 | 자동 처리 | `rmadison -s <series>-proposed <pkg>`, [pending-sru](https://static-reports.ubuntu.com/pending-sru/pending-sru.html) | 체크리스트 3 |
| Release gate | 세 조건이 **모두** 충족돼야 한다. Verify: 모든 관련 버그에 `-proposed` 바이너리로 Test Plan을 실행한 댓글과 `verification-done-<series>` 태그. autopkgtest: 미해결 회귀 없음([update_excuses](https://ubuntu-archive-team.ubuntu.com/proposed-migration/)에서 확인). Aging: `-proposed`에서 최소 7일 | 작성자(검증), SRU team(판정) | pending-sru 표의 태그·일수, excuses | 체크리스트 3·4 |
| -updates | SRU team이 release하고 phased update로 점진 배포한다 | SRU team, 자동 처리 | `rmadison`에 `<series>-updates`, [phased-updates](https://phased-updates.ubuntu.com/) | 체크리스트 4 |

- 업로드 권한이 있으면 대괄호 구간(Sponsor request ~ Sponsor review)을 건너뛰고 Prepare에서 바로 Unapproved queue로 간다.
- UCA는 UA와 같은 순서를 밟지만 저장소가 다르다.
  - 업로드는 `<openstack series>-staging` PPA로 가고 cloud archive 관리자가 staging → proposed → updates로 옮긴다.
  - 검증 태그 어순도 다르다(references/templates.md "Verification 태그 규칙").
- 안내할 때는 "지금 단계 / 근거(링크나 명령 출력) / 다음 단계와 담당 / 막힌 점"을 짧게 말한다. 큐 크기, 남은 일수처럼 시점마다 바뀌는 수치는 그때 조회한 값만 쓰고 출처와 조회 시각을 붙인다.
- Release gate에서 하나라도 빠지면 그 항목이 막힌 이유다. 예: 검증은 끝났지만 7일이 안 됐으면 "Aging 대기, YYYY-MM-DD 이후 release 가능"으로 말한다.
- 다른 사람의 SRU를 안내할 때는 누가 이미 그 단계를 잡았는지(스폰서 배정, 검증 담당)를 추정하지 말고 버그 활동과 큐에서 확인한다.

## SRU Process Checklist

### 0. 사전 준비
- [ ] SRU 기본 원칙을 확인한다.
  - 실제 사용자의 문제를 해결한다.
  - 수정 범위를 최소화한다.
  - 판단·테스트 근거를 공개 문서로 남긴다.
- [ ] 버그 본문과 댓글을 끝까지 읽는다. `https://bugs.launchpad.net/bugs/<번호>/+text`는 본문, task, 태그, 댓글을 텍스트 한 장으로 준다.
- [ ] 관련 Launchpad 버그를 모두 공개 상태로 둔다.
  - private bug는 changelog에서 참조하지 않는다.
  - source package 이름이 바뀌었으면 `Also affects distribution/package`로 올바른 source task를 추가한다.
- [ ] SRU driver와 sponsor가 관련 버그를 구독한다. driver는 준비·검증·회귀 후속 조치를 끝까지 소유하고, sponsor는 업로드 권한이 없는 contributor의 작업을 감독한다.
- [ ] 업로드 전에 공식 [package-specific notes](https://ubuntu.com/project/docs/SRU/reference/package-specific/)와 [special SRU types](https://ubuntu.com/project/docs/SRU/reference/special/)를 확인한다.
  - package note가 interest team을 지정하면 테스트 계획과 결과를 전달한다. 회귀 보고는 반드시 해결한다.
  - ESM upload면 `~ubuntu-esm`을 구독시킨다.
  - staged upload면 `block-proposed-<series>`와 사유를 기록하고, accept 직후 검증한다.
  - NEW source/binary면 Archive Admin과 SRU reviewer 양쪽 승인을 받는다.
- [ ] Launchpad SRU 버그를 만든다. 공식 섹션명은 **Impact / Test Plan / Where problems could occur**다.
  - description을 작성할 때 [references/templates.md](references/templates.md)의 "SRU Bug Description 템플릿"을 읽고 `[Impact]/[Test Plan]/[Where problems could occur]/[Other Info]` 골격을 복사해 채운다.
  - 새 SRU 버그에는 "Regression Potential" 대신 현재 표준인 "Where problems could occur"를 쓴다.
  - 기존 LP 버그를 해석할 때는 legacy "Regression Potential"도 같은 목적의 섹션으로 인정한다.
  - 참고: https://documentation.ubuntu.com/project/SRU/reference/bug-template/

### 대상 릴리스 식별

영향받는 지원 릴리스와 그 이후의 지원 릴리스를 모두 포함한다. 지원 목록은 시간이 지나면 바뀌므로 작업할 때마다 다시 확인한다. 상세 기준: https://ubuntu.com/project/docs/SRU/reference/requirements/

- [ ] 지원 중인 릴리스를 확인한다.
  - Ubuntu: `ubuntu-distro-info --supported`(devel 포함)와 `ubuntu-distro-info --devel`(`distro-info` 패키지). EOL 날짜는 https://ubuntu.com/about/release-cycle 에서 본다.
  - UCA: 위 명령에 나오지 않는다. https://ubuntu.com/about/release-cycle?product=openstack 에서 지원 현황을 본다.
  - **새 OpenStack/Ubuntu 릴리스는 시간이 지나면 추가된다.** 브랜치 매핑 표(references/mr-process.md)와 UCA distribution 표(references/packaging-conventions.md)도 계속 늘어나므로 작업 시점에 현재 지원 릴리스 목록을 다시 확인한다.
- [ ] 패키지가 발행된 릴리스를 `rmadison <pkg>`(UA)와 `cmadison <pkg>`(UCA)로 확인한다.
  - **cmadison 출력은 맨 위의 최신 UCA부터 맨 아래의 오래된 UCA 순이다. 중간을 잘라서 보지 않는다.** Focal 기반 UCA(Victoria/Wallaby/Xena/Yoga)도 여전히 지원 중일 수 있으므로 끝까지 본다.
- [ ] 릴리스 종류에 따라 넣고 뺀다.
  - **interim 릴리스(non-LTS)도 EOL 전이면 포함한다.** interim은 9개월 지원이며, 어느 릴리스가 지원 중인지는 작업 시점에 확인한다.
  - 개발 릴리스(unreleased)는 SRU 대상이 아니다. 일반 upload로 처리한다.
  - devel task는 원칙적으로 `Fix Released`여야 한다. devel archive가 아직 열리지 않았으면 upload를 준비 완료 상태로 두고 적용 계획과 준비 상태를 버그에 기록한다. Final Freeze 자체는 이 요구의 일반 면제 사유가 아니다.
- [ ] 릴리스를 빼는 예외를 확인한다.
  - 두 개의 후속 interim 릴리스가 동시에 지원 중이면 가장 최신 릴리스만 수정해도 된다.
  - 리소스 제약으로 릴리스를 빼려면 사유를 공개 문서화하고 해당 task를 `Won't Fix`로 바꾼 뒤 SRU team member의 승인을 받는다.

### OpenStack UA/UCA 대상 선택

OpenStack 패키지가 UA와 UCA 양쪽에 발행되어 있으면 UA와 UCA 패키지는 별도 산출물이다. 대응 Ubuntu base release의 지원 상태는 UCA 패키지의 생략 여부가 아니라 준비 순서와 upload 경로를 결정한다.

- [ ] 대응 UA base release가 지원 중이면 UA 패키지를 먼저 만들고, matching UCA distribution이 있으면 UCA 패키지도 별도로 만든다.
- [ ] 대응 UA base release가 EOL이면 matching UCA distribution을 base로 UCA 패키지를 직접 만든다. 원본 interim UA의 EOL을 UCA 누락 사유로 사용하지 않는다.
- [ ] 선정된 최신 UCA series만 보지 않는다. 해당 source package가 발행된 Jammy UCA의 Zed·Antelope·Bobcat·Caracal(Z/A/B/C)도 대상 후보에 올린다.
  - 이 중 공개 지원표에서 EOL인 series를 실제로 만들지는 사용자(또는 스폰서)에게 확인해서 정한다.
  - 패치가 이미 포함됐거나 package가 발행되지 않은 series는 근거를 기록하고 제외한다.
- [ ] devel series에 그 패치가 아직 없으면, UA·UCA SRU upload에 앞서 devel에 먼저 패치가 들어가야 한다.
  - Ubuntu OpenStack core dev에게 알려 devel에 먼저 넣게 한다.
  - devel series 이름은 `ubuntu-distro-info --devel`로 확인한다(예: Tenacious 27.04).
  - devel 반영 여부는 `rmadison <source-pkg>`의 devel 줄 버전과 그 버전의 changelog로 확인한다.

### Pocket 및 버전 선행 점검 (UA·UCA 공통)

패치 파일이나 changelog를 만들기 전에 대상 source package의 publishing 상태와 버전 순서를 확인한다. `-proposed`만 조회하거나 release pocket만 기준으로 삼지 않는다.

- [ ] 대상 distribution에서 archive가 제공하는 `release`, `-updates`, `-security`, `-proposed`를 모두 확인한다. ESM과 UCA는 해당 archive의 대응 pocket 및 distribution도 포함한다.
  - UA: `rmadison <source-pkg>` 전체 결과와 필요한 경우 `rmadison <source-pkg> -s <suite>`로 각 suite를 확인한다.
  - UCA: `cmadison <source-pkg>` 전체 결과를 확인한다. UCA의 pending 또는 publishing 상태가 출력만으로 분명하지 않으면 Launchpad publishing history를 확인한다.
  - `cmadison` 출력은 최신 UCA distribution부터 오래된 distribution까지 끝까지 읽는다. 지원 중인 distribution을 중간에서 생략하지 않는다.
- [ ] 각 pocket의 최신 published version을 기록한다.
  - `-proposed`에 pending 또는 rejected upload가 있으면 그 버전과 changelog를 확인한다.
  - 새 버전은 이미 published된 버전과 proposed에 남은 후보보다 높게 정한다.
- [ ] 패치 base는 대상 release의 최신 승인 source를 사용한다. `-proposed`에 더 새로운 upload가 있으면 해당 upload의 패치와 changelog를 검토한 뒤 새 변경에 포함할지 분리할지 결정한다.
- [ ] 최상단 `UNRELEASED` stanza의 버전을 정한다.
  - 어느 pocket에도 아직 게시되지 않았다면 그 버전을 후보로 사용한다.
  - 같은 버전이 다른 pocket에 이미 게시됐다면 기존 released stanza와 새 변경을 합치지 않고 다음 버전의 별도 stanza를 추가한다.
  - OpenStack MR의 distribution은 [references/mr-process.md](references/mr-process.md)의 "Changelog 작성" 규칙을 따른다.
- [ ] 여러 contributor의 변경을 하나의 stanza로 병합할 때만 `[ Name ]` contributor header를 사용한다. 단일 contributor의 stanza에는 이 header를 넣지 않고 항목을 바로 쓴다.
- [ ] 기존 released stanza를 보존하고 새 contributor 변경을 별도 top stanza로 추가할 때는 각 stanza의 contributor grouping을 독립적으로 판단한다. trailer의 작성자 이름만으로 `[ Name ]` header를 추가하지 않는다.

### 1. UA (Ubuntu Archive) 패치 — 릴리스별 반복
- [ ] `pull-lp-source <source-pkg> <release>`
- [ ] 패치가 이미 포함되어 있는지 확인한다.
- [ ] 해당 패키지가 **MRE (Microrelease Exception)** 대상인지 확인한다.
  - MRE 대상 목록, UCA 상속 같은 패키지별 특이사항, Useful Commands 모음이 필요하면 [references/package-notes.md](references/package-notes.md)를 읽는다.
  - MRE 대상이면 개별 cherry-pick 대신 upstream point release 전체를 `uscan`/`dch`로 올리는 방식을 검토한다.
  - 그렇게 올릴 때는 [references/point-release.md](references/point-release.md)를 읽는다(tracker 버그, 빠지는 것 점검, 버전, 브랜치 구조, Test Plan, 업로드 순서).
- [ ] upstream 패치를 내려받는다(`git format-patch` 또는 Gerrit).
- [ ] `quilt import <patch>`로 패치를 추가한다.
- [ ] DEP-3 헤더(Origin, Bug-Ubuntu 등)를 추가하거나 확인한다. 쓸 때 [references/packaging-conventions.md](references/packaging-conventions.md)의 "DEP-3 Header Convention"을 읽는다.
- [ ] `quilt pop -a && quilt push -a`로 시리즈 전체가 fuzz 없이 적용되는지 확인한다.
  - 새 패치와 기존 패치를 모두 본다.
  - `dpkg-source`는 fuzz가 필요한 패치에서 오류로 멈춘다(`man dpkg-source`). fuzz가 나온 패치는 `quilt refresh`하고 changelog에 refresh한 사실을 적는다.
- [ ] `dch -i`로 changelog를 업데이트한다.
  - changelog와 버전 문자열을 쓸 때 [references/packaging-conventions.md](references/packaging-conventions.md)의 "Changelog Convention"과 "Version Naming Rules (SRU)"를 읽는다.
  - 일반 SRU는 `ubuntuX.Y`의 Y만 올린다(예: `-0ubuntu2` → `-0ubuntu2.1`).
  - `YY.MM`은 같은 base 버전이 여러 릴리스에 있거나 새 upstream 버전을 올릴 때 넣는다(예: `-0ubuntu0.24.04.1`). 현재 버전에 이미 `YY.MM`이 있으면 마지막 숫자만 올린다.
  - `UNRELEASED` stanza 병합과 버전 선택은 위의 "Pocket 및 버전 선행 점검" 결과를 따른다.
  - 올바른 target release, 사용자가 이해할 수 있는 변경 설명, 공개 LP bug reference를 넣고 관련 없는 변경을 섞지 않는다.
- [ ] 소스 패키지를 빌드한다. 환경에 따라 방식이 다르다.
  - build-dep가 설치된 환경: `debuild -S -d`
  - build-dep가 없는 환경(예: `openstack-pkg-tools`, `dh-apache2`가 없어 `rules clean` 실패): `dpkg-buildpackage -S -uc -us -nc -d`. `-nc`는 clean을 건너뛰고 `-d`는 build-dep를 무시한다.
- [ ] `sbuild` 또는 `pbuilder`로 테스트 빌드한다. sponsor 업로드 전에는 **clean 환경 재빌드가 필수**다.
  - `dh_auto_test`를 포함하고 `nocheck`는 쓰지 않는다.
  - FAIL이면 서명과 업로드를 멈춘다.
  - 실패하면 원본 archive 버전도 같은 환경에서 빌드해 기존 FTBFS인지 패치 회귀인지 구분한다.
- [ ] 새 `.dsc`와 기존 `.dsc`에 각각 `lintian -I --pedantic <dsc>`를 돌려 비교한다.
  - 새로 생긴 error와 warning만 고친다.
  - 기존 버전에도 있던 것은 SRU에서 고치지 않고 보고만 한다(최소 변경 원칙).
  - 빌드 뒤에는 바이너리도 같은 방식으로 비교한다.
- [ ] debdiff를 만든다: `debdiff old.dsc new.dsc > lpXXXXXXX_RELEASE.debdiff`
  - 이 스킬은 `lpNNN_RELEASE.debdiff` 파일명을 쓴다. **debdiff 파일명은 공식 컨벤션이 없어서** 작성자마다 `RELEASE-lpNNN.debdiff`, `lpNNN-RELEASE.debdiff`, `RELEASE.debdiff` 등으로 다르다.
  - debdiff를 모두 만든 뒤 [references/packaging-conventions.md](references/packaging-conventions.md)의 "최종 검증 절차"에 따라 버전 순서를 검증한다.
- [ ] debdiff와 source `.changes`를 검토한다.
  - 의도한 패치만 포함돼야 한다.
  - `Launchpad-Bugs-Fixed`에 모든 공개 LP bug가 들어가야 한다.
  - `-proposed` upload 위에 쌓는 source build는 `-v<archive-version>`으로 이전 changelog 항목도 `.changes`에 포함한다.
- [ ] SRU 리뷰어가 큐에서 확인하는 항목으로 스스로 점검한다. 아래는 위 단계에서 다루지 않은 것이다.
  - 함께 release되어야만 동작하는 다른 SRU에 의존하지 않는다. 의존하면 버그에 그 관계와 release 순서를 적는다.
  - `debian/control`에 새 binary package가 생기지 않는다. 생기면 0번의 NEW 절차(Archive Admin과 SRU reviewer 승인)를 따른다.
  - 번역 대상 문자열을 바꾸지 않는다. 바꿔야 하면 버그에 그 사실과 이유를 적는다.
  - 커널이 얽힌 수정이면 Test Plan에 GA 커널과 HWE 커널을 둘 다 넣는다.
  - 같은 패키지의 앞선 업데이트가 [phased-updates](https://phased-updates.ubuntu.com/)에서 오류로 멈춰 있으면, 이번 업로드가 그 오류를 다루는지 버그에 적는다.
- [ ] LP 버그에 debdiff를 첨부한다.
- [ ] 제출 방식을 정한다.
  - `~ubuntu-openstack-dev` 팀 저장소가 있는 패키지는 Launchpad MR을 만든다. MR을 만들 때 [references/mr-process.md](references/mr-process.md)를 읽는다(브랜치 매핑, MR 단계, gbp/lpci 저장소 구조).
  - 그 밖의 패키지는 debdiff 첨부나 git-ubuntu MP 중 하나로 낸다.
- [ ] 테스트 PPA에서 빌드하고 검증 결과를 LP 버그 코멘트로 공유한다. 절차는 [references/test-ppa.md](references/test-ppa.md)를 읽는다.
- [ ] Upload하거나 sponsor를 요청한다(이후 단계는 위 "SRU 흐름과 단계 안내").
  - debdiff 방식은 한 관련 버그에 `ubuntu-sponsors`를 구독시킨다.
  - generic git-ubuntu MP는 reviewer를 `ubuntu-sponsors`로 지정하고 LP bug를 연결한다.
  - `~ubuntu-openstack-dev` 등 팀 저장소는 [references/mr-process.md](references/mr-process.md)의 팀 reviewer 규칙을 따른다.
  - 직접 upload했으면 LP task를 `In Progress`로 바꾼다.
  - unapproved queue에서 결함을 발견하면 SRU team에 reject를 요청한다. reject된 upload의 version은 재사용할 수 있다.
  - 공식 절차: https://ubuntu.com/project/docs/contributors/uploading/request-an-upload/ 및 https://ubuntu.com/project/docs/SRU/howto/standard/

### 2. UCA (Ubuntu Cloud Archive) 패치 — 릴리스별 반복
- [ ] 위의 "OpenStack UA/UCA 대상 선택"에서 확정한 UCA target마다 이 절을 반복한다. 대응 UA base가 지원 중이면 UA 패키지를 먼저 준비한 뒤 UCA 패키지를 만든다.
- [ ] git target branch, changelog distribution, archive pocket/path를 서로 다른 값으로 확인한다. [references/mr-process.md](references/mr-process.md)의 매핑을 읽는다. 예: Caracal의 git target은 `stable/2024.1`이고 Jammy UCA changelog distribution은 `jammy-caracal`이다.
- [ ] `cmadison`으로 현재 UCA source version과 distribution을 확인하고 [references/packaging-conventions.md](references/packaging-conventions.md)의 UCA version 규칙을 적용한다. UA changelog stanza를 distribution까지 그대로 복사하지 않는다.
- [ ] UCA 버전은 대응 UA의 상태로 정한다.
  - 대응 UA SRU가 지원 release에 publish됐으면 UA component를 올리고 `~cloud0`을 유지한다(예: Noble/Caracal `4.6.0-0ubuntu2.1~cloud0`).
  - 대응 UA가 EOL이면 기존 UA component를 유지하고 cloud suffix를 올린다(예: Zed·Antelope·Bobcat `~cloud0` → `~cloud1`).
- [ ] 현재 UCA 버전의 소스를 `dget <.dsc URL>`로 가져온다. URL 형식은 [references/package-notes.md](references/package-notes.md)의 "Useful Commands"를 본다.
- [ ] 이하 UA와 같은 과정을 수행한다.
- [ ] 아카이브 업로드에는 UCA 전용 changelog distribution을 쓴다(예: `jammy-zed`, `jammy-antelope`, `jammy-bobcat`, `jammy-caracal`, `noble-dalmatian`).
- [ ] UCA도 Launchpad MR을 만든다. UA 산출물과 git target branch가 같으면(예: Noble과 Jammy-Caracal의 `stable/2024.1`) [references/mr-process.md](references/mr-process.md)의 "개인 브랜치로 Push" 규칙에 따라 MR 하나로 다룰지 개인 branch를 나눌지 먼저 정한다.

### 3. 검증 (Verification)
- [ ] -proposed 포켓에서 빌드 성공을 확인한다(UA: `rmadison <binary-pkg> -s <release>-proposed`).
  - UCA는 UA `-proposed`가 아니라 UCA proposed pocket을 본다. `cmadison <source-pkg>` 출력에서 셋째 칸이 `<openstack-release>-proposed`인 줄(예: `caracal-proposed | jammy-proposed`)에 후보 버전(`~cloudN`)이 있어야 한다.
  - UCA test host는 `sudo add-apt-repository cloud-archive:<openstack-release>-proposed`로 그 pocket을 켠다. `apt policy <binary-pkg>`에서 설치 버전의 출처가 `ubuntu-cloud.archive.canonical.com`의 `<ubuntu-release>-proposed/<openstack-release>`인지 확인한다. base Ubuntu의 `-proposed`만 켜면 UCA 후보가 아닌 패키지를 검증하게 된다.
- [ ] 최종 verification은 공식 archive의 `-proposed` binary로 수행한다.
  - PPA/local build 결과로 대체하지 않는다.
  - test host에는 release/security/updates와 대상 source의 proposed binary만 둔다.
  - third-party archive와 관련 없는 proposed/backports는 끈다.
- [ ] 시험이 test host를 못 쓰게 만들 수 있으면 먼저 대비한다.
  - ssh, PAM, 네트워크, 암호 라이브러리처럼 원격 접속을 끊을 수 있는 변경은 되돌리는 타이머를 먼저 건다(예: `systemd-run --on-active=15min <되돌리는 명령>`). 새 ssh 접속이 되는 것을 확인한 뒤에 타이머를 끈다. 재부팅 시험에는 부팅 때 도는 unit을 쓴다.
  - 버그가 apt나 네트워크를 깨뜨리면, 재현하기 전에 `-proposed`를 켜고 수정 패키지를 받아 둔다(`apt-get download <pkg>`).
  - 버그에 올리는 로그에서 작업 PC의 호스트 이름, IP, ssh 키 fingerprint를 가리고, 가렸다는 사실을 로그에 적는다. 로그는 patch가 아닌 일반 첨부로 올린다.
- [ ] 설치된 source/version을 `apt policy` 등으로 기록하고, 버그의 Test Plan을 그대로 실행해 단계별 실제 결과를 남긴다.
- [ ] 검증 완료 보고는 아래 두 항목으로 끝낸다. LP verification 댓글 초안은 로그 발췌 없이 [references/templates.md](references/templates.md)의 짧은 형식(첫 줄 + before/after 한두 줄 + `dpkg -l` 출력)을 따른다.
  - 로그 발췌: 실행 로그에서 실패를 보여 주는 줄(수정 전 재현, 수정 후에도 남은 실패)과 성공을 보여 주는 줄을 단계별로 원문 그대로 인용하고, 각 발췌에 로그 파일 경로와 실행 시각을 붙인다.
  - 패키지 상태: 보고의 맨 마지막에 릴리스·환경별 `dpkg -l | grep <관련 패키지명>` 명령과 검증 환경에서 얻은 실제 전체 출력을 붙인다. 기존 버전과 수정 버전을 비교했으면 양쪽 출력을 full CLI log에 남긴다.
- [ ] autopkgtest 결과를 확인한다.
  - 실패는 실제 regression, flaky test, infrastructure/dependency 문제로 분류한다.
  - retry 또는 분석 근거를 버그에 기록한다.
  - 해결되지 않은 regression은 release를 막는다.
- [ ] 릴리스별 기능 검증을 한다. 환경은 [references/verification-env.md](references/verification-env.md)를 읽고 고른다.
  - OpenStack SRU exception 대상이면 지원되는 charm/CI 경로로 deployment 및 Tempest smoke test를 실행한다.
  - upgrade 위험이 있으면 archive version으로 배포·테스트한 뒤 proposed로 upgrade하고 같은 테스트를 반복한다.
  - 버그별 Test Plan도 별도로 실행한다.
- [ ] LP 버그에 verification comment를 쓴다. 쓸 때 [references/templates.md](references/templates.md)의 "SRU Verification Comment 템플릿"을 읽는다. 댓글에 넣는 단계와 결과는 그 버그의 Test Plan을 실행해 얻은 것만 쓴다.
- [ ] LP 버그에 verification 태그를 단다(**UA와 UCA는 어순이 다름**). 태그를 달 때 [references/templates.md](references/templates.md)의 "Verification 태그 규칙"을 읽는다.

### 4. 릴리스 및 사후 모니터링
- [ ] release gate를 모두 확인한다.
  - 모든 관련 버그에 정확한 version·절차·결과가 있는 QA comment와 done tag가 있다.
  - `block-proposed-*`가 없다.
  - 새 FTBFS와 미해결 autopkgtest regression이 없다.
  - proposed에서 7일이 지났다.
  - 후속 series가 먼저 release됐다.
  - 제기된 우려가 모두 해결됐다.
- [ ] 별도 예외가 없으면 금요일·토요일·일요일에는 publish하지 않는다. `-updates` migration과 phased percentage를 확인한다.
- [ ] 관련 버그 메일을 구독하고 release 후 최소 1주간 regression과 phasing error를 감시한다.
  - 회귀가 확인되면 `regression-update`를 단다. proposed 단계면 `regression-proposed`와 failed verification tag를 단다.
  - SRU team과 정확한 revert 또는 후속 upload를 진행한다.
- [ ] proposed에서 90일 동안 검증되지 않으면 call for testing을 남긴다. 추가 15일 후에도 응답이 없으면 removal 및 task `Won't Fix` 처리를 SRU team과 진행한다.
- [ ] status와 phasing은 https://ubuntu.com/project/docs/SRU/reference/status/ 에서 확인한다.
  - 권한 없는 upload는 sponsor/patch pilot을 쓴다.
  - 업로드 후 SRU 협의는 `#sru:ubuntu.com` 또는 `ubuntu-release` mailing list의 공개 채널을 쓴다.

## Kernel SRU

Ubuntu 커널 Git tree의 cherry-pick·backport를 `kernel-team@lists.ubuntu.com` 패치 메일로 낼 때는 이 체크리스트 대신 [references/kernel.md](references/kernel.md)를 따른다.

## Security Update (CVE 대상)

CVE 수정은 정식 SRU 워크플로가 아니라 Ubuntu Security Team 경로로 처리한다. 착수 판단, 정식 SRU와의 차이, 절차, 버전 규칙, changelog 템플릿은 [references/security-update.md](references/security-update.md)를 읽는다.
