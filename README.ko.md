# ubuntu-sru-skill

Ubuntu Archive(UA)와 Ubuntu Cloud Archive(UCA) 패키지의 SRU(Stable Release Update)를 준비하고 추적하는 에이전트 스킬입니다.

[English README](README.md)

## 하는 일

- SRU가 지금 어느 단계이고 다음이 무엇인지 알려 줍니다. Prepare → 스폰서 요청과 리뷰(업로드 권한이 없을 때만) → Unapproved queue → SRU review → `-proposed` → release gate(검증, autopkgtest, aging) → `-updates` 순서입니다.
- SRU 버그 설명(Impact / Test Plan / Where problems could occur), 대상 릴리스 선택, 버전 문자열, 패치와 debdiff 준비, Launchpad merge proposal, 테스트 PPA, 검증, 릴리스 후 모니터링을 단계별로 진행합니다.
- UA와 UCA에 걸친 OpenStack 패키지(`~cloudN` 버전, UCA distribution, 브랜치 매핑), OpenStack upstream point release SRU, LTS core 패키지, universe/multiverse CVE 수정의 Ubuntu Security Team 경로, 커널 SRU 패치 메일을 다룹니다.

## 구성

| 경로 | 언어 |
|---|---|
| `en/sru/` | 영어 |
| `ko/sru/` | 한국어 |

두 디렉터리는 이름이 같은(`sru`) 같은 스킬입니다. 둘 중 하나만 설치합니다.

## 설치

`sru/` 디렉터리 하나를 에이전트의 skills 디렉터리에 복사합니다. Claude Code에 처음 설치할 때:

```bash
git clone https://github.com/xtrusia/ubuntu-sru-skill
mkdir -p ~/.claude/skills
cp -r ubuntu-sru-skill/ko/sru ~/.claude/skills/sru
```

처음 설치는 `~/.claude/skills/sru`가 없는 상태를 전제로 합니다. 이미 `sru`라는 다른 스킬이 있으면 먼저 옮겨 두세요.

업데이트:

```bash
git -C ubuntu-sru-skill pull
rm -rf ~/.claude/skills/sru
cp -r ubuntu-sru-skill/ko/sru ~/.claude/skills/sru
```

업데이트는 설치된 디렉터리를 먼저 지웁니다. 이미 있는 디렉터리에 `cp -r`을 하면 `sru/sru`로 겹쳐 들어가고 예전 파일이 그대로 쓰입니다. `~/.claude/skills/sru`에서 직접 고친 내용은 사라집니다.

## 설정값

스킬이 사용자 환경에서 받아 쓰는 값입니다. 값이 필요한 단계에 들어갈 때만 없는 값을 묻습니다. 읽기만 하는 상태 조회에는 필요 없습니다.

- `DEBFULLNAME`, `DEBEMAIL`: changelog와 커밋 작성자
- `<lp-user>`: Launchpad 계정(개인 git namespace, 테스트 PPA)
- `<KEYID>`: source 패키지와 커밋에 서명할 GPG 키

## 도구

`ubuntu-dev-tools`(`rmadison`, `pull-lp-source`), `devscripts`, `quilt`, `sbuild` 또는 `pbuilder`, `git-buildpackage`, `dput`. UCA는 `cloud-archive-utils`의 `cmadison`이 필요합니다. 이 패키지는 Ubuntu archive가 아니라 `ppa:ubuntu-cloud-archive/tools`에 있습니다.

## 주의

- 개인 프로젝트입니다. Ubuntu나 Canonical의 공식 문서가 아닙니다. 공식 SRU 문서는 https://documentation.ubuntu.com/project/SRU/ 에 있습니다. 스킬과 공식 문서가 다르면 공식 문서를 따르세요.
- 릴리스 목록, OpenStack 브랜치 매핑, 버전 표는 2026-12-01에 마지막으로 갱신했습니다. 스킬은 작업할 때마다 `rmadison`/`cmadison`과 공식 문서로 다시 확인하도록 되어 있습니다.
- 스킬은 준비와 추적을 합니다. 업로드(아카이브, PPA), Launchpad 쓰기, `git push`, 메일 전송은 사용자가 동작마다 확인한 뒤에만 하도록 되어 있습니다(`SKILL.md`의 "외부 쓰기 경계").

## 라이선스

MIT. [LICENSE](LICENSE) 참고.
