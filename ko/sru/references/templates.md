## SRU Bug Description 템플릿

LP 버그 description에 붙여넣는 템플릿. **LP description은 마크다운을 렌더하지 않는다** → `##` 대신 `[Impact]` 대괄호 헤더를 쓰고, 명령/코드는 4-space 들여쓰기로 넣는다(펜스 ``` 는 리터럴로 보이니 쓰지 말 것). 섹션명은 checklist의 "Launchpad SRU 버그 생성" 규칙을 따른다 — 새 버그는 `[Where problems could occur]`(legacy `[Regression Potential]` 아님), `[Test Plan]`(legacy `[Test Case]` 아님). 공식 출처: https://documentation.ubuntu.com/project/SRU/reference/bug-template/

```
[Impact]

<영향받는 릴리스/시나리오 한 문단 — 실패 증상과 에러 메시지 포함>

<근본 원인. 문제 코드/설정을 인용할 때는 4-space 들여쓰기를 사용>

<규모 근거: duplicate 수, affected users, 재현되는 릴리스/버전>

[Test Plan]

<릴리스별로 실행 — 패치 전/후 동작 비교>

Before the patch (버그 재현):

    <재현 명령>

Expected (buggy) result:

    <실패 출력>

After the patch (수정 확인):

    <검증 명령 — 패치 포함 패키지 설치 후 재설치>

Expected (fixed) result:

 * <성공 기준 1>
 * <성공 기준 2>

[Where problems could occur]

 * <회귀 시나리오 1 — 어느 테스트가 커버하는지 괄호로>
 * <회귀 시나리오 2>

[Other Info]

 * Proposed versions: <series>: <version> (릴리스별)
 * devel 은 SRU 아니라 일반 upload — "fix in devel first" 충족용
 * 제외 릴리스와 사유 (EOL 날짜, ESM/legacy 등)
 * Forwarded to Debian/upstream: <MR/BTS URL> (delta 는 다음 sync 때 소멸)
```

작성 원칙:
- **문장 단위 개행(semantic line breaks)**: prose 는 한 문장을 한 줄에 쓴다 — 고정폭 컬럼 wrap 금지. 명령/코드 블록(4-space 들여쓰기)은 예외로 원문 유지.
- `[Impact]` 은 실제 사용자의 user story와 "무엇이 왜 깨지나"를 검사 가능하게 쓴다. 에러 메시지·재현 조건·실제 영향 규모를 근거로 쓰고, "심각함" 같은 주관어는 쓰지 않는다.
- `[Test Plan]` 은 SRU와 패키지를 처음 보는 사람도 그대로 실행할 수 있게 Before/After의 **명령 + 기대 출력**을 빠짐없이 적는다. 일반 사용 경로의 smoke test, 관리자 파일 보존 같은 부작용 검사, 위험 완화 검사를 포함한다.
- 여러 source package가 하나의 user story를 완성하면 전부 proposed인 상태에서 end-to-end Test Plan을 실행한다.
- 최종 Test Plan은 공식 archive의 `-proposed` binary를 사용하고 PPA/local build 또는 third-party archive에 의존하지 않는다.
- `[Where problems could occur]` 은 `None`으로 쓰지 않는다. 변경이 잘못됐을 때 사용자에게 어떤 증상으로 나타나는지, 그 증상이 나오는 조건, 각 가능성을 막거나 탐지하는 테스트를 적는다. "변경 범위가 좁다", "안전하다" 같은 문장으로 위험 설명을 대신하지 않는다.
- `[Other Info]` 는 선택 — 타깃 버전표, upstream/Debian forward 링크, 제외 사유.
- 간결하게 쓴다. `[Impact]` 을 과장하지 않고, `[Test Plan]` 은 설명 대신 실제 명령과 기대 출력 위주로 짧게, `[Where problems could occur]` 는 실제 회귀 경로 몇 개만 적는다. `[Other Info]` 에 판단에 필요 없는 정보를 넣지 않는다. 사용자가 과거에 올린 SRU description의 분량과 밀도를 기준으로 삼는다.
- 기존 버그 description을 갱신할 때 원문을 덮어쓰지 않는다. 새 SRU 본문을 위에 두고 기존 내용은 아래 `[Original Description]` 섹션에 그대로 옮긴다.
- 준비한 Test Plan은 실제로 실행해 보고, 틀린 명령·출력이 있으면 본문을 고친 뒤 올린다.

## SRU Verification Comment 템플릿

LP verification 댓글은 짧게 쓰는 것을 기본으로 한다. 아래 형식은 실제 SRU 버그의 verification 댓글들에서 정리한 것이다.

```
I verified it for <Series> as Test Plan.

before upgrading (<기존 버전>), <버그 증상 한 줄>.
after upgrading from -proposed (<proposed 버전>), <해결 결과 한 줄>.

$ dpkg -l | grep <패키지>
<검증 환경의 실제 dpkg -l 출력>
```

- 첫 줄은 `I verified it for <Series> as Test Plan.` 꼴이다(UCA는 `<Series>` 자리에 OpenStack 시리즈 이름을 쓴다. 실제 예: LP #2130459의 `I have verified it for Jammy.`와 UCA의 `Also verified for Caracal.`).
- 결과는 before/after 한두 줄만 쓴다. 표, 불릿 수치 나열, 환경 설명 섹션, `Marking verification-done-...` 같은 태그 안내 문구는 넣지 않는다. 태그는 댓글과 따로 바꾼다.
- 마지막은 `dpkg -l | grep <패키지>` 출력 원문이다.
- Test Plan을 그대로 못 하고 다른 방법으로 확인했으면 그 사실과 단계만 짧게 덧붙인다(실제 예: LP #2126923 comment #27은 버그의 증상이 안정적으로 재현되지 않는다는 사실을 적고, 동작 변화를 직접 확인하는 단계로 Test Plan을 바꿨다).
- 수치·로그 발췌는 사용자에게 하는 보고에만 넣고 LP 댓글에는 넣지 않는다.

Test Plan이 단계별 결과를 요구해 길게 남겨야 할 때의 뼈대. 단계와 결과는 그 버그의 Test Plan에서 가져온다:

```
I verified <source package> for <RELEASE_NAME>.

<배포 방식 설명 — charm/패키지 등>

== Test environment ==
<Ubuntu 버전>
<Test Plan에 필요한 구성 요소와 버전>
Enabled archives: release, security, updates, and only the affected source from proposed
Third-party archives and unrelated proposed/backports: disabled

== Pre-proposed (<현재 패키지 버전>) ==
- <Test Plan 단계>: <실제 결과 — 버그 증상, 오류 메시지 원문>
- <Test Plan 단계>: <실제 결과>

== Post-proposed (<proposed 패키지 버전>) ==
- <같은 Test Plan 단계>: <실제 결과 — 수정 확인>
- <부작용·회귀 확인 단계>: <실제 결과>

== Packages ==
<apt policy <binary-package> 출력 — installed exact version과 <release>-proposed source가 보여야 함>
<dpkg -l | grep <패키지> 출력>
```

## Verification 태그 규칙 (UA vs UCA 어순 다름)

실제 SRU 버그 12건 전수 조사 결과, **예외 0건**으로 일관된 규칙:

| 타겟 | 태그 형식 | 예시 |
|------|----------|------|
| **UA** (Ubuntu 릴리스 이름) | `verification-done-<release>` / `verification-needed-<release>` | `verification-done-noble`, `verification-done-resolute` |
| **UCA** (OpenStack 코드명) | `verification-<ucarelease>-done` / `verification-<ucarelease>-needed` | `verification-caracal-done`, `verification-epoxy-done` |

한 버그 안에 UA 태스크와 UCA 태스크가 동시에 있으면 **두 어순이 공존**함 (작성자 랜덤 아님). 근거 LP: #2126923, #2097539, #2095364 등.
