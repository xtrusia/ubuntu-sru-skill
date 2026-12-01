# OpenStack upstream point release SRU

이 절차는 OpenStack 패키지를 패치 cherry-pick 대신 upstream stable point release 전체로 올릴 때 쓴다. 근거는 SRU 문서의 [OpenStack 예외](https://ubuntu.com/project/docs/SRU/reference/exception-OpenStack-Updates/)이고, 작업을 시작할 때 그 문서를 다시 읽는다. 버전 규칙은 [packaging-conventions.md](packaging-conventions.md), 브랜치 매핑과 MR 단계는 [mr-process.md](mr-process.md), 설명 골격과 검증 태그는 [templates.md](templates.md)를 같이 쓴다. 업로드, Launchpad 쓰기, push는 `SKILL.md`의 "외부 쓰기 경계"를 따른다.

## 1. 범위와 tracker 버그

- 대상은 그 패키지를 싣고 있는 지원 중인 UA release와 UCA distribution에서 고른다. 각 대상이 어느 OpenStack 시리즈인지는 mr-process.md의 매핑 표로 정한다. 범위는 사용자가 정한다.
- 한 시리즈만 올리면 업그레이드 때 수정이 사라질 수 있다. 낮은 시리즈의 새 point release에 들어간 수정이 높은 시리즈의 아카이브 버전에 없으면, 범위를 넓히거나 3절의 방법으로 메운다.
- tracker 버그를 하나 만든다. 제목은 그 패키지의 이전 tracker를 찾아 맞춘다(예: `[SRU] <Project> stable point releases`, 한 시리즈의 여러 패키지를 묶으면 `[SRU] <series> stable point releases`). task는 UA release마다, 그리고 `cloud-archive` 프로젝트의 시리즈마다 연다.
- 같은 패키지의 묵은 tracker, 열려 있는 다른 SRU, 열려 있는 MR이 있는지 먼저 찾는다. 있으면 8절대로 조율한다.
- 설명은 templates.md의 골격을 쓰되 아래를 넣는다.
  - `[Impact]`: 대상별 새 upstream 버전, 이전 버전, 그 구간의 upstream 커밋 수.
  - `[Test Plan]`: 7절.
  - `[Where problems could occur]`: 구간 안의 동작 변경을 하나씩 적는다(기본값, 설정 옵션, API 응답, DB migration, 드라이버 동작). "버그 수정만 있다"로 줄이지 않는다.
  - `[Other Info]`: 뺀 패치와 남긴 패치, tarball에 없어서 따로 얹은 수정, 올리는 순서, 업로드 전에 테스트 PPA로 미리 돌린 결과.
- point release가 고치는 다른 버그를 changelog의 `(LP: #N)`로 닫을지는 사용자가 정한다. changelog에 적힌 버그는 `-proposed`에 들어갈 때 검증 요청을 받으므로, 직접 검증할 수 없는 버그(특정 스토리지 장비가 필요한 드라이버 등)는 적지 않고 tracker만 닫는 쪽이 기본이다.

## 2. 시리즈별 upstream 버전과 구간

- 시리즈별 최신 tag는 `git ls-remote --tags https://opendev.org/openstack/<project>`나 `https://releases.openstack.org/<series>/`에서 확인한다. `<series>-eom`이나 `<series>-eol` tag가 있으면 그 시리즈의 번호 릴리스는 끝났고, 마지막 번호 tag가 최종 point release다.
- 마지막 tag 뒤에 `stable/<series>`나 `unmaintained/<series>` 브랜치에 들어간 커밋은 어떤 릴리스에도 없다. 필요하면 3절의 "따로 얹는 수정"으로 다룬다.
- tarball과 서명은 `uscan`으로 받는다. OpenStack 릴리스 서명 키는 주기마다 바뀐다(`https://releases.openstack.org/`의 "Cryptographic Signatures"). 서명 검증이 실패하면 그 시리즈의 키 fingerprint를 그 페이지에서 확인하고 `debian/upstream/signing-key.asc`를 바꾼다. 검증을 끄지 않는다.
- `debian/watch`가 그 시리즈의 major 버전만 잡는지 본다. 넓게 잡으면 `uscan`이 다음 시리즈의 tarball을 받는다.
- 구간은 upstream 저장소에서 읽는다. `<old>`는 대상에 지금 게시된 upstream 버전, `<new>`는 올릴 tag다.

```bash
git log --oneline <old>..<new> | wc -l                          # 커밋 수
git log --format='%h %s' <old>..<new>                           # 동작 변경을 찾으며 읽는다
git diff --stat <old>..<new> -- '*migrations*' '*alembic*'      # DB migration
git diff <old>..<new> -- requirements.txt                       # 의존성 하한
```

- `requirements.txt`의 하한이 올랐으면 대상 release의 아카이브가 그 버전을 갖고 있는지 확인하고 `debian/control`의 `(>= X)`를 맞춘다.
- DB migration이 구간에 있으면 `[Where problems could occur]`와 Test Plan의 업그레이드 단계에 적는다.

## 3. 빠지는 것 점검

- **들고 있던 패치**: `debian/patches/series`의 패치마다 새 tarball에 들어 있는지 본다. 들어 있으면 빼고(`d/p/<name>.patch: Drop, included in release.`), 없으면 남겨서 refresh한다. 테스트나 패키징만 고치는 Ubuntu 전용 패치는 남긴다.
- **게시된 소스와 git의 차이**: 대상마다 현재 게시된 소스를 `pull-lp-source`나 `dget`으로 받아 `debian/`을 git 브랜치와 비교한다. UCA 소스에는 팀 git 어느 브랜치에도 없는 패치가 들어 있을 수 있다. 차이가 있으면 넣을지 사용자에게 묻는다.
- **업그레이드 경로**: 어느 시리즈의 현재 패키지에 있는 수정이 한 단계 위 시리즈의 새 버전에도 있는지 본다. upstream이 그 시리즈에 백포트하지 않은 수정이 여기서 나온다.
- **따로 얹는 수정**: tag에 없는 수정을 point release 위에 얹으면 그 패치는 일반 SRU 패치다. DEP-3 헤더를 쓰고, 설명의 `[Other Info]`에 무엇을 왜 얹었는지 적는다. 원본의 단위 테스트가 그 시리즈에 없는 helper를 쓰면 테스트만 고친 변형이 필요할 수 있고, 변형한 사실을 패치 헤더에 적는다.
- **보안 수정**: tag에 없는 CVE 수정은 스스로 얹지 않는다. 보안 업데이트는 경로가 다르므로 사용자에게 알리고 결정을 받는다.
- **대기 중인 업로드**: `-proposed`에 있고 아직 release되지 않은 업로드, `<series>-staging`에만 있고 UCA `-proposed`로 넘어가지 않은 업로드를 찾는다. 새 changelog는 그 항목들을 포함하고, source build는 게시된 버전 기준 `-v<version>`으로 만든다.

## 4. 버전

- UA: 그 upstream 버전을 다른 Ubuntu release가 싣지 않으면 `<new upstream>-0ubuntu1`, 더 새 release나 devel이 같은 upstream 버전을 싣거나 실을 예정이면 `<new upstream>-0ubuntu0.YY.MM.1`이다. 두 형식 모두 쓰인다(noble의 cinder `2:24.2.0-0ubuntu1`, neutron `2:24.2.2-0ubuntu0.24.04.1`). 그 패키지의 이전 point release 업로드가 쓴 형식을 changelog에서 확인하고 맞춘다.
- UCA: UA release와 같은 시리즈를 싣는 UCA distribution은 그 UA 버전에 `~cloud0`을 붙인다. UCA에만 있는 시리즈는 `cmadison`으로 현재 버전의 형식을 보고 packaging-conventions.md의 UCA 규칙을 적용한다.
- devel release가 같은 시리즈를 싣고 있으면 devel에 일반 업로드로 먼저 올린다. 안정 release의 버전은 devel의 버전보다 낮아야 한다.
- 모든 대상의 버전을 정한 뒤 packaging-conventions.md의 "최종 검증 절차"로 순서를 확인한다.

## 5. 브랜치와 커밋

`~ubuntu-openstack-dev` 팀 저장소는 gbp 3-브랜치 구조다(mr-process.md). 커밋 구조는 그 브랜치의 이전 point release를 `git log`로 보고 맞춘다. 최근 point release에서 쓰인 구조는 아래와 같다.

1. `gbp import-orig --pristine-tar <tarball>`이 만드는 커밋: upstream 브랜치의 `New upstream version <ver>`, stable 브랜치로의 merge `Update upstream source from tag '<tag>'`, pristine-tar 브랜치의 커밋.
2. 변경 하나에 커밋 하나: 패치 추가나 삭제(패치 파일과 `series` 한 줄이 한 커밋), `d/control`, `d/watch`, `d/upstream/signing-key.asc`, `d/gbp.conf`. 이 커밋들은 changelog를 건드리지 않는다.
3. 마지막 커밋 하나가 changelog 엔트리 전체를 쓴다. 메시지는 `releasing package <source> version <full version>`이다.

- 3번에서 대상 distribution을 쓰는 것은 준비한 사람이 직접 업로드할 때다. 스폰서가 업로드할 MR이면 mr-process.md의 `UNRELEASED` 규칙을 따르고 `releasing package` 커밋은 스폰서가 붙인다.
- UA와 UCA가 한 브랜치를 같이 쓰면(예: Noble과 Jammy-Caracal의 `stable/2024.1`) 브랜치에는 UA release를 쓰고 UCA 소스는 업로드할 때 그 브랜치에서 따로 만든다.
- 팀 저장소에 아직 없는 `stable/<series>` 브랜치가 필요하면 팀과 먼저 맞춘다.
- 개인 저장소(`~<lp-user>/ubuntu/+source/<source>`)에 push하고 팀 저장소로 MP를 낸다. stable, upstream, pristine-tar 브랜치마다 하나씩이고 모두 tracker 버그에 연결한다. MP는 업로드 전에 열어 두고, 병합은 `-proposed` 수락 뒤에 되는 것이 보통이다.
- 서명한 커밋을 다시 만들면 해시가 바뀐다. push한 뒤에는 커밋을 다시 만들지 않는다.

## 6. 빌드와 테스트 PPA

- 대상마다 clean 환경에서 `nocheck` 없이 빌드하고, 빌드 로그의 `Ran N tests` 숫자를 대상별로 기록한다. N이 0이면 빌드가 통과해도 실패로 본다. 테스트 러너의 의존성이 깨지면 테스트가 하나도 돌지 않고 빌드만 통과하는 경우가 있다.
- 단위 테스트가 멈추는 경우에 대비해 빌드에 시간 제한을 건다. 다시 돌려 통과하면 멈춘 테스트 이름과 다시 돌린 사실을 기록한다.
- lpci(`.launchpad.yaml`)가 실패하면 팀 브랜치의 현재 head도 같은 잡에서 실패하는지 먼저 본다. 같으면 기존 실패로 기록하고, 다르면 새 변경에서 원인을 찾는다.
- 테스트 PPA는 의존성이 다른 묶음마다 따로 만든다. UA는 `-updates` 기준과 `-proposed` 기준, UCA는 시리즈마다 하나씩이고, UCA용 PPA는 `ppa:ubuntu-cloud-archive/<series>-staging`에 의존하게 한다. PPA에 올리는 버전은 `~ppaN`을 붙여 실제 업로드 버전보다 낮게 둔다.
- PPA 빌드가 끝나면 그 PPA로 autopkgtest를 돌린다.
- 대상마다 현재 게시된 버전과의 debdiff를 만들어 `debian/` 변경이 의도한 것뿐인지 본다. upstream 쪽 diff는 2절의 구간과 같아야 한다.

## 7. Test Plan

예외 문서의 요구는 네 가지다. `-proposed` 수락 뒤 배포한 환경에서 Tempest smoke가 전부 통과할 것, 업그레이드 위험이 있으면 아카이브 버전으로 배포해 시험한 뒤 `-proposed`로 올려 다시 시험할 것, SRU 버그에 적힌 개별 test case도 따로 시험할 것, 결과 요약을 버그에 첨부하기 전에는 verification 태그를 달지 않을 것.

배포 방법은 스폰서나 SRU 팀과 미리 맞춘다. 문서의 기본은 charm 배포다. VM 한 대에 [regress-stack](https://github.com/canonical/regress-stack)으로 배포해 smoke를 돌리고 그 결과를 첨부한 선례가 있다(LP: #2097425). regress-stack이 지원하는 컴포넌트는 그 저장소의 README에서 확인하고, 지원하지 않는 패키지는 charm 배포로 한다.

VM 한 대 방식의 순서(대상마다 반복):

1. 대상 release의 VM을 만든다(선례는 8 CPU, 16 GiB, 60 GiB). UCA 대상이면 그 시리즈의 `-updates` pocket만 켠다. `-proposed`는 아직 켜지 않는다.
2. regress-stack을 받아 커밋을 고정하고, README대로 패키지 설치, `setup`, `test`를 돌린다. 이것이 업그레이드 전 기준선이다.
3. 업그레이드 뒤에도 남아 있어야 할 데이터를 만든다. 블록 스토리지라면 볼륨에 데이터를 쓰고 checksum을 기록한 뒤 snapshot과 backup을 만든다.
4. `-proposed`를 켜고 대상 패키지를 정확한 버전으로 올린다. DB sync(`<service>-manage db sync`)와 서비스 재시작을 한 뒤 `apt policy`, `dpkg -l`, 서비스 상태를 기록한다.
5. smoke를 다시 돌리고, 3번 데이터의 checksum을 비교하고, 새 자원을 만들고 지운다.
6. 테스트 PPA의 autopkgtest 결과와 함께 요약과 로그를 버그에 첨부한다.

기대 결과와 함정:

- `Ran:` 숫자가 0이 아니고, 그 패키지의 테스트는 실패가 없어야 한다. 다른 컴포넌트의 실패는 따로 적고, 업그레이드 전 기준선에서도 같은지로 원인을 가른다.
- 러너의 종료 코드만 믿지 않는다. 테스트가 실패하거나 하나도 돌지 않아도 0으로 끝날 수 있으니 요약 줄을 읽는다.
- `apt-get update --error-on=any`로 저장소 오류를 실패로 잡는다. 저장소 하나가 조용히 빠지면 다른 버전으로 시험하게 된다.
- 기반 release의 tempest가 UCA의 라이브러리와 맞지 않을 수 있다. 더 새 tempest를 쓰는 우회는 Tempest 실행에만 한정하고 설명에 적는다.
- 배포 도구가 구성하지 않는 서비스(예: backup 서비스)는 손으로 구성해야 3번을 시험할 수 있다.
- 특정 하드웨어가 필요한 드라이버 변경은 이 방법으로 시험할 수 없다. 단위 테스트로만 확인했다고 `[Where problems could occur]`에 적는다.
- 업로드 전에 `-proposed` 자리에 테스트 PPA를 넣어 같은 절차를 미리 돌리고, 미리 돌렸다는 사실과 결과를 `[Other Info]`에 적는다. 실제 검증은 `-proposed` 수락 뒤에 다시 한다.

## 8. 업로드 순서와 조율

- 순서는 devel이 먼저이고, 그다음 높은 시리즈에서 낮은 시리즈로 간다. 낮은 시리즈가 먼저 나가면 그 수정이 없는 높은 시리즈로 업그레이드하는 구간이 생긴다.
- 중간 시리즈가 멈출 수 있다(지원이 끝나 가는 UCA 시리즈는 `Won't Fix`가 되기도 한다). 그 시리즈의 task 상태와 최근 업로드 이력을 먼저 보고, 멈추더라도 더 낮은 시리즈는 다음으로 높은 시리즈를 기준으로 진행할 수 있게 계획한다.
- 같은 패키지에 다른 사람의 SRU가 `-proposed`나 MR로 걸려 있으면 그 사람과 스폰서에게 알린다. 한 업로드로 묶거나 순서를 정하고, 검증은 버그마다 각자 한다. 묶으면 changelog에 그 항목과 버그 번호가 들어간다.
- 다른 사람의 버그와 tracker에는 사용자가 정하기 전에 쓰지 않는다.

## 9. 업로드 전 확인

- [ ] 대상마다 tarball 서명 검증 통과, `debian/watch`와 signing key 확인
- [ ] 패치마다 유지·삭제 판정과 근거, 게시된 소스와 git의 `debian/` 차이 정리
- [ ] `requirements.txt` 하한과 `debian/control` 일치, 구간의 DB migration 확인
- [ ] 상위 시리즈에 없는 수정, tag 뒤 커밋, CVE 수정에 대한 사용자 결정
- [ ] `nocheck` 없는 빌드 통과와 대상별 `Ran N tests` 기록
- [ ] 테스트 PPA 빌드와 autopkgtest 통과, 대상별 debdiff 검토
- [ ] 버전 순서 검증(devel보다 낮고, UCA `~cloud`는 UA보다 낮고, 대기 중인 업로드보다 높음)
- [ ] 설명의 네 절이 실제 구간과 맞음, 미리 돌린 Test Plan 결과 첨부
- [ ] 대기 중인 업로드와 다른 사람의 SRU 조율, 업로드 순서 확정
