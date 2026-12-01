# ubuntu-sru-skill

An agent skill for preparing and tracking Ubuntu SRUs (Stable Release Updates) for Ubuntu Archive (UA) and Ubuntu Cloud Archive (UCA) packages.

[한국어 README](README.ko.md)

## What it does

- Tells you which stage an SRU is in and what comes next: Prepare → sponsor request and review (only without upload rights) → Unapproved queue → SRU review → `-proposed` → release gate (verification, autopkgtest, aging) → `-updates`.
- Walks through the SRU bug description (Impact / Test Plan / Where problems could occur), target release selection, version strings, patch and debdiff preparation, Launchpad merge proposals, test PPAs, verification and post-release monitoring.
- Covers OpenStack packages across UA and UCA (`~cloudN` versions, UCA distributions, branch mapping), OpenStack upstream point release SRUs, LTS core packages, the Ubuntu Security Team track for universe/multiverse CVE fixes, and kernel SRU patch mail.

## Layout

| Path | Language |
|---|---|
| `en/sru/` | English |
| `ko/sru/` | Korean |

Both directories hold the same skill with the same name (`sru`). Install one of them.

## Install

Copy one `sru/` directory into your agent's skills directory. For Claude Code, first install:

```bash
git clone https://github.com/xtrusia/ubuntu-sru-skill
mkdir -p ~/.claude/skills
cp -r ubuntu-sru-skill/en/sru ~/.claude/skills/sru
```

The first install expects `~/.claude/skills/sru` not to exist. If you already have another skill named `sru`, move it away first.

Update:

```bash
git -C ubuntu-sru-skill pull
rm -rf ~/.claude/skills/sru
cp -r ubuntu-sru-skill/en/sru ~/.claude/skills/sru
```

The update removes the installed directory first. `cp -r` onto an existing directory would nest the copy as `sru/sru` and leave the old files in use. Local edits under `~/.claude/skills/sru` are lost.

## Settings

The skill takes these values from your environment. It asks for a missing one only when a step needs it. Read-only status lookups need none.

- `DEBFULLNAME`, `DEBEMAIL`: changelog and commit author
- `<lp-user>`: Launchpad account (personal git namespace, test PPA)
- `<KEYID>`: GPG key for signing source packages and commits

## Tools

`ubuntu-dev-tools` (`rmadison`, `pull-lp-source`), `devscripts`, `quilt`, `sbuild` or `pbuilder`, `git-buildpackage`, `dput`. For UCA, `cmadison` from `cloud-archive-utils`, which is in `ppa:ubuntu-cloud-archive/tools`, not in the Ubuntu archive.

## Caveats

- This is a personal project. It is not official Ubuntu or Canonical documentation. The official SRU documentation is at https://documentation.ubuntu.com/project/SRU/. Where this skill and the official documentation differ, follow the official documentation.
- Release lists, OpenStack branch mappings and version tables were last refreshed on 2026-12-01. The skill tells the agent to re-check with `rmadison`/`cmadison` and the official documentation at the time of work.
- The skill prepares and tracks. It tells the agent to upload (the archive or a PPA), write to Launchpad, `git push` and send mail only after you have confirmed each action ("External write boundary" in `SKILL.md`).

## License

MIT. See [LICENSE](LICENSE).
