# 테스트 PPA 워크플로우 (업로드 전 검증 근거)

[SKILL.md](../SKILL.md) 체크리스트 3번의 -proposed 검증과 별개로, 업로드 전에 테스트 PPA로 스폰서/SRU 팀용 근거를 만든다. 관례는 qemu SRU들(LP#2133188, LP#2131822)에서 확인했다.

## PPA와 버전

- **PPA는 버그당 하나, 이름은 `lp<버그번호>`**다(예: `ppa:<lp-user>/lp2133188`).
  - 생성: https://launchpad.net/~<lp-user>/+activate-ppa (API 자격증명이 없으면 웹 UI가 유일한 경로)
- **버전은 최종 SRU 버전 + `~ppaN`**이고, 재업로드마다 N을 올린다(예: `1:8.2.2+ds-0ubuntu1.12~ppa3`). `~`는 dpkg 정렬에서 낮으므로 정식 SRU 버전이 PPA 버전을 자연히 대체한다.
- **버전과 베이스를 고르기 전에 -proposed까지 조회한다.** 대상 시리즈의 updates뿐 아니라 proposed에 pending 업로드가 있으면:
  - SRU 버전은 그 다음 free 버전으로 잡는다.
  - PPA 소스는 제출하기로 정한 소스와 같은 베이스에서 만든다. 베이스는 [SKILL.md](../SKILL.md) "Pocket 및 버전 선행 점검"에서 정한 대로 고른다.
    - pending upload 위에 쌓기로 정했으면: 그 -proposed 버전(`pull-lp-source <pkg> <version>`)
    - 분리하기로 정했으면: 최신 승인 버전
- **PPA 소스와 제출물은 같아야 한다.** 제출할 debdiff·MR과 PPA 소스는 버전의 `~ppaN` 말고는 차이가 없어야 한다. 제출물의 패치나 베이스가 바뀌면 PPA도 다시 올리고 다시 검증한다.

## 빌드

- 소스 빌드 `debuild -S -d -sa` → `debsign` → `dput ppa:<lp-user>/lp<bug> *_source.changes`
  - 신규 PPA에는 orig를 포함하는 `-sa`가 필요하다.
  - PPA 업로드도 [SKILL.md](../SKILL.md) "외부 쓰기 경계"에 따라 사용자 승인 뒤에 실행한다.
- **패키지가 지원하는 모든 아키텍처로 빌드한다.** 새 PPA는 일부 아키텍처만 켜져 있다. PPA의 "Change details"에서 Processors를 `debian/control`의 `Architecture:`에 맞게 켠다. 한 아키텍처에서만 나는 버그라도 다른 아키텍처의 빌드 회귀를 여기서 잡는다.
- **로그 없이 실패한 빌드는 다시 돌린다.** build log가 없는 실패는 패키지가 아니라 빌더 쪽 문제다. build 페이지에서 retry하고, 같은 일이 반복되면 그때 원인을 찾는다.
- **게시를 기다리지 않아도 된다.** 빌드가 끝났으면 build 페이지의 "Built files"에서 `.deb`를 받아 바로 시험할 수 있다. riscv64처럼 느린 빌더는 끝나지 않았다고 따로 적고 진행한다.

## 검증과 공유

- **검증은 before/after로 한다.** 대상 시리즈 LXD 컨테이너에서 아카이브 버전으로 버그를 재현한 뒤, PPA 버전을 설치해 수정을 확인한다.
- **결과를 LP 버그 코멘트로 공유한다.** PPA 링크, 패키지 버전, before/after 결과를 넣는다. 이 코멘트가 스폰서 업로드와 SRU 팀 수락의 근거가 된다(예: LP#2133188의 PPA 검증 코멘트).
