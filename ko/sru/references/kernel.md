# Ubuntu kernel SRU 패치 메일

이 절차는 Ubuntu 커널 Git tree의 cherry-pick·backport를 `kernel-team@lists.ubuntu.com`에 제출할 패치 메일로 준비할 때 쓴다. UA/UCA 패키지의 quilt·debdiff·MR 절차와 구분한다. 작업 시점의 [kernel SRU 개요](https://ubuntu.com/kernel/docs/explanation/stable-release-updates/), [stable patch format](https://documentation.ubuntu.com/kernel/reference/stable-patch-format/), [patch acceptance criteria](https://documentation.ubuntu.com/kernel/reference/patch-acceptance-criteria/)를 확인한다.

## 준비와 적용

1. 대상 커널과 릴리스별 Launchpad task, 현재 적용 여부를 확인한다. 일반 SRU에는 공개 Launchpad 버그와 각 패치·커버레터 첫 본문 줄의 짧은 `BugLink: https://bugs.launchpad.net/bugs/<번호>`가 필요하다. ESM/FIPS 등 별도 경로는 해당 케이스의 수신자·BugLink 규칙을 확인한다.
2. 업스트림 커밋이 mainline 또는 stable에 있는지 확인하고, 같은 문제의 후속 수정이나 `Fixes:` 참조가 있는지 검색한다. 대상 릴리스의 최신 `master-next`를 fetch한 뒤 릴리스마다 별도 브랜치를 만든다. 각 브랜치의 base와 작업 트리 상태를 확인한다.
3. 충돌 없이 적용되면 업스트림 저자·본문·기존 trailer를 보존하며 `git cherry-pick -s -x <sha>`로 가져온다. 사용자가 커밋에 GPG 서명을 쓰는 경우에는 `-S`를 붙이고, BugLink를 추가하거나 메시지를 고쳐 재작성한 커밋에도 붙인다. 충돌이나 코드 조정이 있으면 변경을 설명하고 provenance를 `(backported from commit <sha>)`로 바꾸며, 그 바로 아래에 `[이름: 조정 내용]`을 적는다. 단순 적용은 `(cherry picked from commit <sha>)`를 쓴다.
4. 기존 `Signed-off-by`는 전달 경로의 이력으로 보존하고, 제출자의 `Signed-off-by`를 마지막에 둔다. 업스트림 저자와 SRU 제출자가 같은 사람이어도 마지막 제출자 서명을 다시 추가한다. GPG 서명은 `Signed-off-by`와 별개이고 패치 메일에는 실리지 않는다. 사용자가 커밋 GPG 서명을 쓰는 경우에만 `-S`로 서명하고 `git verify-commit HEAD`로 확인한다.

## 메일 초안

- 각 패치의 제목은 `[SRU][릴리스 약자][PATCH i/N] <원래 제목>` 형식으로 만들고, 패치가 하나여도 커버레터를 포함한다. 커버레터에는 같은 BugLink와 버그의 `[Impact]`, `[Fix]`, `[Test Plan]`, `[Where problems could occur]` 근거를 넣는다. 실제로 수행하지 않은 테스트를 완료한 것처럼 쓰지 않는다.
- **한 릴리스당 패치 하나인 J/N/R 묶음**의 제목 형식은 커버 `[SRU][J/N/R][PATCH 0/1]`, 각 패치 `[SRU][J][PATCH 1/1]`, `[SRU][N][PATCH 1/1]`, `[SRU][R][PATCH 1/1]`이다. 다른 패치 개수에는 해당 시리즈의 `N`을 계산한다.
- 각 릴리스 브랜치에서 `git format-patch --cover-letter`로 생성하고, 여러 릴리스를 하나의 메일 묶음으로 조합할 때 제목·순서·diffstat를 확인한다. 메일 헤더의 `From:`은 발신자이며 첫 줄 `From <sha> Mon Sep 17 00:00:00 2001`은 mbox 형식 정보다. 커버레터의 첫 줄에는 실제 대응 커밋이 없을 수 있다.

## 제출 전 검증과 전송 경계

- 각 브랜치에서 base 대비 커밋 수·작업 트리·`git diff --check`를 확인한다(GPG 서명을 쓰면 `git verify-commit`도). 각 패치 메일의 제목·BugLink·마지막 sign-off를 확인하고, `git mailinfo`로 저자·제목·본문을 파싱한다. `git mailinfo`는 제목을 출력에 따로 반환하고 메시지 파일에는 본문만 쓴다. 각 패치를 해당 릴리스 base에 독립적으로 적용해 결과 tree가 커밋과 같은지 확인한다. 커밋을 재작성했다면 메일의 mbox SHA와 본문을 다시 맞춘다.
- 코드의 정적 적용 검사와 실제 하드웨어·회귀 테스트를 구별해 보고한다. 버그의 Test Plan을 실행할 환경이 없으면 미실시라고 적는다.
- 초안 생성·검사는 이메일 전송 승인이 아니다. `git send-email`은 실행 시 즉시 메일을 보낼 수 있으며 `--annotate`의 편집기를 닫은 뒤에도 전송 단계가 이어진다. 전송을 중단할 때 Vim에서는 `:cq`를 쓴다. 전송 설정은 `[sendemail]` 섹션이며 `[sendmail]` 오타를 `sendemail.forbidSendmailVariables=false`로 우회하지 않는다. SMTP 오류가 나면 성공 로그나 수신 확인 없이 발송 여부를 단정하지 않는다.
