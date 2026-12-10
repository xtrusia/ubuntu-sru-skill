# Security Update 절차 (CVE 대상 — 정식 SRU와 다른 트랙)

CVE 수정은 [SKILL.md](../SKILL.md)의 정식 SRU 워크플로(git-ubuntu MR → `-proposed` → verification → `-updates`)가 아니라 Ubuntu Security Team 경로로 처리한다. 착수 전에 Ubuntu Security Team의 현재 안내를 확인한다.

출처: 구 Ubuntu wiki의 `SecurityTeam/UpdatePreparation`, `SecurityTeam/UpdateProcedures`, `SecurityTeam/SponsorsQueue` (2026-07-24 확인). 구 wiki는 2026-08에 개편돼 이 페이지들은 https://github.com/ubuntu/wiki-archives 에 보관돼 있다.

## 책임 범위 (착수 판단 기준)

- `main`/`restricted`: Ubuntu Security Team 전담. 커뮤니티는 손대지 않는다.
- `universe`/`multiverse`: Security Team은 트래킹만 한다. **stable 릴리스용 패치는 커뮤니티가 준비한다.** 외부 기여자가 실제로 맡을 수 있는 건 이쪽이다.
  - UCT 상태가 `needs-triage`이고 `Assigned-to:`가 비어 있으면 진행 중이 아니다(착수 가능).

## 정식 SRU와의 핵심 차이 4가지

1. `ubuntu-sru` ack가 필요 없다.
2. `-proposed`를 거치지 않는 것이 기본이다.
   - 메이저 버전 업 등 드문 경우만 `-proposed`를 거친다.
   - Security Team 멤버의 `-proposed` 업로드는 ack 없이 즉시 accept된다.
3. **pocket copy 금지**. `-proposed`를 거친 경우 `-updates`/`-security`로 copy하지 않고, `-security` 큐에서 **no-change rebuild**로 버전을 올린다. `-security`만 켠 사용자의 의존성 문제를 막기 위해서다.
4. 버전은 [SKILL.md](../SKILL.md)의 "Pocket 및 버전 선행 점검"으로 정한다. `release`/`-proposed`/`-updates`/`-security`와 대응 ESM pocket을 모두 확인하고, rejected `-proposed` 버전보다도 높게 정한다.

## 절차

1. **Research**
   - CVE DB, full-disclosure, Debian BTS, 업스트림 VCS에서 CVE 번호·원인·영향·패치·우회책을 모은다.
   - LP 버그가 없으면 만들고 Launchpad 'Link to CVE'로 연결한다.
2. **Packaging**
   - base: 선행 점검 결과를 바탕으로 아카이브의 해당 릴리스 **최신 승인 버전**을 잡는다.
   - 최소 변경 원칙. proper patch와 DEP-3를 쓴다(패치 시스템이 없으면 changelog에 기록).
   - 버전: 아래 "Security 버전 규칙" 표를 따르고, 선행 점검 결과보다 낮은 버전은 쓰지 않는다.
   - `-proposed`에 잔존 버전이 있으면 그 LP 버그에 "보안 업데이트로 supersede" 코멘트를 남기고, changelog에 proposed 변경이 포함되지 않았다는 문구를 넣는다.
   - changelog: distribution `[release]-security`, `(LP: #num)`.
   - urgency: `low`와 `medium` **둘 다 수락된다**. urgency는 기능상 의미가 없다(Debian testing migration용). 위키 UpdatePreparation은 `low`를 명시하지만 실제 아카이브 security 업로드는 대부분 `medium`(dch 기본)이다(2026-07 nginx/curl/samba 실측).
   - 패치 경로 표기: `debian/patches/<file>` 전체와 `d/p/` 축약 **둘 다 수락된다**. security 팀 업로드는 전체 경로를 쓰고(security 업로드 changelog 실측), 정식 SRU/OpenStack은 축약을 쓴다.
3. **Testing** (5개 필수)
   - clean 환경 빌드
   - 설치 확인
   - 업그레이드 clean
   - 기능 정상
   - 공개 PoC가 있으면 실제 수정 검증
   - 빌드는 pbuilder 또는 sbuild+umt, 테스트는 VM에서 한다.
4. **Submission**: `SecurityTeam/SponsorsQueue`의 "Notes for Contributors"를 따른다.
   - debdiff를 LP 버그에 첨부한다(status Confirmed, Assignee Unassigned).
   - `patch -p1`로 clean 적용을 확인한다.
   - 수행한 테스트 내역을 코멘트로 남긴다.
   - **`ubuntu-security-sponsors` 팀을 구독시킨다.**
   - USN용 "Details" 섹션은 `main`/`restricted`만 쓴다(universe는 필요 없음).
   - Debian이 아직 고치지 않았으면 `submittodebian`으로 interdiff를 보내고 `security@debian.org`를 CC한다. LP 'Also affects distribution'으로 Debian 버그를 연결한다.
5. **Release**: `-security` 포켓 publish는 **ubuntu-security 팀 멤버만** 할 수 있다(비공개 Security PPA 경유). 회귀가 나면 SRU regression policy를 따른다.

## Security 버전 규칙

정식 SRU 표와 별개다.

| 기존 | 보안 업데이트 |
|---|---|
| `2.0-2` | `2.0-2ubuntu0.1` |
| `2.0-2ubuntu2` | `2.0-2ubuntu2.1` |
| `2.0-2ubuntu2.1` | `2.0-2ubuntu2.2` |
| `2.0-2build1` | `2.0-2ubuntu0.1` |
| `2.0` | `2.0ubuntu0.1` |
| `2.0-2` (두 릴리스 공통) | `2.0-2ubuntu0.11.10.1` / `2.0-2ubuntu0.12.04.1` |
| `2.0-2ubuntu1` (release + devel) | `2.0-2ubuntu1.1` / `2.0-2ubuntu2` |

- 회귀 다운그레이드: 되돌릴 버전보다 크고 다음 릴리스보다 작게 정렬되도록 `2.3.79really2.3.73` 형태를 쓴다. 다음 릴리스도 no-change 버전 업이 필요할 수 있다.
- **ESM (EOL LTS universe)**: `-security` 대신 esm-apps 포켓을 쓰고 버전에 `+esmN` 접미어를 붙인다. 상세는 [packaging-conventions.md](packaging-conventions.md) "Version Naming Rules (SRU)"의 ESM 부분을 본다. 위 출처 문서에는 ESM이 없으므로 esm-apps 경로는 UCT task `esm-apps/<release>_<pkg>`로 확인한다.

## changelog 템플릿

urgency는 `medium`/`low` 둘 다 수락되며 실측 다수는 `medium`이다. 패치 경로는 `debian/patches/` 전체와 `d/p/` 축약 둘 다 수락된다.

```
[package] ([version]) [release]-security; urgency=medium

  * SECURITY UPDATE: [영향 설명] (LP: #num)
    - debian/patches/xxx.patch: [수정 방법] in [파일], [원저자 크레딧]
    - CVE-YYYY-NNNN
```
