## Package-specific notes

### Common principle: a package absent from UCA inherits from the base LTS archive

UCA exists to "provide OpenStack components newer than the base Ubuntu", so when a package's upstream version is the same as or compatible with the base LTS archive, UCA **does not backport it separately**. In that case UCA users use the base LTS package as is.

**How to detect it**: if `cmadison <pkg>` has no entry for that UCA pocket, it is inherited. Alternatively, in a container, the output of `add-apt-repository cloud-archive:<openstack-release> && apt-cache madison <pkg>` shows only the base archive.

**Real cases**:
- `ceph` — not in the Dalmatian/Epoxy/Flamingo UCA. Inherits Noble UA 19.2.3
- `gnocchi` — not in the Dalmatian/Epoxy/Flamingo/Gazpacho UCA. Inherits Noble UA 4.6.0

**What it means for an SRU**: one Noble UA SRU covers those UCA releases automatically. No separate debdiff is needed. State `"Dalmatian/Epoxy/Flamingo inherit from noble archive"` in the LP bug.

### Ceph (verified: 2026-04-17, version tables looked up again on 2026-12-01, rmadison/cmadison + pull-lp-source cross-checked on 6 releases)

**Key classification**: Ceph is under an **MRE (Microrelease Exception)**. Uploading a whole upstream point release as is, instead of cherry-picking individual patches, is allowed.
- Basis: https://ubuntu.com/project/docs/SRU/reference/special/ (new upstream microreleases). Per-package exceptions are at https://ubuntu.com/project/docs/SRU/reference/package-specific/
- Measured case: the top of the `ceph (17.2.9-0ubuntu0.22.04.1) jammy` changelog records "New upstream point release (LP: #2100625)" — a whole bump 17.2.7 → 17.2.9, not individual cherry-picks
- Measured case: `ceph (19.2.3-0ubuntu0.24.04.1) noble` "New upstream stable release (LP: #2119024)"

Workflow branch when using the MRE:
- Download the upstream point release → `dch -v <newver>-0ubuntu0.<YY>.<MM>.1` → update `debian/rules` / `debian/control` → sbuild
- Skip the `quilt import` / DEP-3 / `debian/patches/` work of a regular SRU (but review whether Ubuntu-only patches are still kept)

**OpenStack ↔ Ceph version mapping** (cmadison as of 2026-12-01):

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
| dalmatian / epoxy / flamingo | (no separate UCA backport — uses noble base ceph 19.2.3) | Squid | noble |
| gazpacho | 20.2.0 | Tentacle | noble |
| hibiscus | (no separate UCA backport — uses resolute base ceph 20.2.0) | Tentacle | resolute |

**Ceph per UA release from rmadison** (2026-12-01):

| Ubuntu | Current version | Codename | Notes |
|---|---|---|---|
| focal (20.04) | 15.2.17-0ubuntu0.20.04.6 | Octopus | ESM (Ubuntu Pro) |
| jammy (22.04) | 17.2.9-0ubuntu0.22.04.4 | Quincy | LTS standard |
| noble (24.04) | 19.2.3-0ubuntu0.24.04.3 | Squid | LTS standard. The base upload was `19.2.0~git20240301.4c76c50-0ubuntu6` (stable was not out at release time → snapshot) |
| resolute (26.04) | 20.2.0-0ubuntu2.1 | Tentacle | LTS standard |
| stonking (26.10) | 20.2.4+ds1-0ubuntu1 | Tentacle | interim |
| tenacious (27.04) | 20.2.4+ds1-0ubuntu3 | Tentacle | devel (not an SRU target) |

Oracular, Plucky and Questing are now EOL (absent from rmadison output = removed from the archive).

**UCA policy — backports left out after the Noble LTS**:
- The cmadison ceph output has **no** dalmatian/epoxy/flamingo UCA entries. This is intentional: UCA exists to "provide OpenStack newer than the base Ubuntu", and ceph 19.2.3 is already provided up to noble and jammy UCA caracal, so it is not backported separately to the dalmatian/epoxy/flamingo UCA (gazpacho gets its own Tentacle 20.2.0 backport)
- So Dalmatian/Epoxy/Flamingo deployments **use noble's `ceph` package as is**. For an SRU, touching noble UA alone is inherited by these UCA releases automatically

**The `jammy-…/gazpacho` ERROR lines from cmadison** (checked 2026-12-01):
- Running `cmadison <pkg>` first prints `ERROR:root:Could not download source for jammy-proposed/gazpacho` / `jammy-updates/gazpacho`. The same lines appear for gnocchi and nova, not only for ceph
- They come from cmadison querying a jammy-based Gazpacho combination that does not exist, and say nothing about the package. The Gazpacho UCA is noble-based. Confirm it on the `gazpacho | noble-updates` row of the same output (for ceph, `20.2.0-0ubuntu2~cloud0`)

**A real regression case — reference for writing "Where problems could occur"**:
- `ceph (19.2.3-0ubuntu0.24.04.2) noble` changelog: "Remove entries added in 19.2.3 SRU to fix regression in rendering ceph-mgr-dashboard due to missing JavaScript files (LP: #2134985)" — entries added in the previous SRU caused dashboard JS files to go missing → a regression-fix SRU followed immediately. A case showing that missing build artifacts/assets need attention when using an MRE

**Security and SRU uploads interleaved**:
- In the same Ubuntu release series, `<release>`-target SRUs and `<release>-security`-target uploads alternate in the changelog
- Regular SRU: based on an LP bug, target `<release>`
- Security Team upload: based on a CVE, target `<release>-security`
- The two kinds of upload share the iteration number even on the same upstream version (for example `17.2.9-0ubuntu0.22.04.1` jammy + `17.2.9-0ubuntu0.22.04.2` jammy-security). When creating a patch, run `dch -i` from the newest version number

### Gnocchi (verified: 2026-04-20, version tables looked up again on 2026-12-01, rmadison/cmadison + cross-checked on 7 releases)

**Key classification**: **universe-only, upstream is an independent project outside OpenStack**. `universe` in every Ubuntu archive series (Jammy/Noble/Resolute/Stonking). Upstream is `gnocchixyz/gnocchi` (GitHub), outside OpenStack governance and opendev Gerrit, and it keeps releasing (the 4.7 line in the table below). So there is no cherry-pick source on an OpenStack `stable/*` branch.

**Consequences**:
- It is a **universe package**, not main, so upload rights are on the MOTU side. The SRU procedure is the same as for main
- For each patch, first look for the same fix in `gnocchixyz/gnocchi`. If it is there, use DEP-3 `Origin: upstream, <commit URL>` (`backport` if you had to adapt it). Use `Origin: vendor` only for a fix upstream does not have, send it upstream and record `Forwarded: <URL>`. If you did not send it, write `Forwarded: no` and the reason

**gnocchi per UA release from rmadison** (2026-12-01):

| Ubuntu | Version | Notes |
|---|---|---|
| jammy (22.04) | 4.4.1+git2022033113.2339b9e9-0ubuntu1.1 | universe, Yoga |
| noble (24.04) | 4.6.0-0ubuntu2.1 | universe, based on Caracal |
| resolute (26.04) | 4.7.0+git2026012910.795f8f24-0ubuntu1.1 | universe, based on Gazpacho |
| stonking (26.10) | 4.7.1-0ubuntu1 | universe, interim |

**UCA backport status**:
- Focal-based (victoria/wallaby/xena/yoga) — present. yoga UCA: `4.4.1+git2022033113.2339b9e9-0ubuntu1~cloud0` (Focal ESM territory)
- Jammy-based (zed/antelope/bobcat/caracal) — present, in the **main** component. caracal is `4.6.0-0ubuntu2.1~cloud0`
- Resolute-based hibiscus — present (`4.7.1-0ubuntu1~cloud0`)
- **No gnocchi in the Noble-based ones (dalmatian/epoxy/flamingo/gazpacho)** — they inherit Noble UA 4.6.0 (see "Common principle" above)

**SRU target summary**:
- Jammy/Noble/Resolute/Stonking UA: universe SRU (MOTU)
- Focal UCA Yoga + Jammy UCA Zed/Antelope/Bobcat/Caracal + Resolute UCA Hibiscus: UCA SRU (main)
- Dalmatian/Epoxy/Flamingo/Gazpacho: no separate SRU — inherit from Noble UA

## Useful Commands
```bash
# Check versions
rmadison <source-pkg>          # all UA series
cmadison <source-pkg>          # all UCA pockets (sorted newest to oldest, top to bottom; scroll through all of it)

# Fetch the source (UA)
pull-lp-source <source-pkg> <release>

# Fetch the source (UCA) — URL format
dget <url-to-dsc>
# e.g. http://ubuntu-cloud.archive.canonical.com/ubuntu/pool/main/<init>/<pkg>/<pkg>_<version>~cloud0.dsc
#      http://ubuntu-cloud.archive.canonical.com/ubuntu/pool/main/g/gnocchi/gnocchi_4.6.0-0ubuntu2~cloud0.dsc

# Patch work
quilt push -a          # apply all existing patches
quilt import <patch>   # add the new patch
quilt push             # apply the new patch
quilt refresh          # refresh the patch
quilt header -e        # edit the DEP-3 header

# Build (build-deps installed)
debuild -S -d          # build the source package

# Build (no build-deps, debdiff only)
dpkg-buildpackage -S -uc -us -nc -d
#                           ^^^ no-clean: skip rules clean

# sbuild/pbuilder (clean rebuild before a sponsor upload)
sbuild -d <release>

# debdiff
debdiff old.dsc new.dsc > lpXXXXXXX_RELEASE.debdiff

# Git working tree reset (for automation scripts, Git 2.23+). Uncommitted changes and untracked files are all lost, so use it only in a disposable clone
git restore --staged --worktree .   # reset both staged and unstaged to HEAD
git clean -fdx                       # delete untracked files

# Non-interactive commit (replaces debcommit)
# Message and sign-off follow the "Commit" section of references/mr-process.md.
git commit -s -m "<subject>

 - d/p/lp<num>-<short>.patch: <summary>"
```
