## DEP-3 header convention (reference: LP#2130459)

**Official spec**: https://dep-team.pages.debian.net/deps/dep3/

Patch file format: **keep the git format-patch header** and add the DEP-3 fields after the commit message.
For OpenStack patches the commit message itself is a sufficient description, so **do not rewrite a Description**.
Adding `Origin` and `Bug-Ubuntu` is enough.

### DEP-3 field quick reference (from the official spec)

| Field | Purpose | Notes |
|------|------|------|
| `Description` or `Subject` | Required (one of the two) | The `Subject:` of git format-patch plays this role |
| `Origin` | URL the patch came from | Required for an Ubuntu SRU. Prefixes: `upstream`, `backport`, `vendor`, `other` |
| `Bug` | Upstream bug tracker URL | Ubuntu/UCA usually use LP, so use `Bug-Ubuntu` |
| `Bug-<Vendor>` | Per-vendor tracker (`Bug-Ubuntu`, `Bug-Debian`, and so on) | Can be used more than once |
| `Forwarded` | `no` / `not-needed` / URL | An implicit `yes` when a `Bug` field exists. **Required for vendor-specific patches** |
| `Author` or `From` | Author (several allowed) | The `From:` of git format-patch plays this role |
| `Reviewed-by` / `Acked-by` | Reviewer / approver | Can be used more than once |
| `Last-Update` | Date the metadata was updated (`YYYY-MM-DD`) | Optional |
| `Applied-Upstream` | Upstream version or commit URL that includes the patch | Used when already merged upstream (but not used in this skill) |

### Parsing rules
- The metadata is one or more RFC-2822 style header blocks, starting at the first non-empty line
- An empty line ends a header block
- A `---` (three dashes) line ends parsing → the same as the diff start marker of git format-patch
- All metadata is UTF-8
- **No blank lines inside the body of a multi-line field (for example `Description`).** A blank line is read by the parser as the end of that field. If you need a paragraph break, use a line with only `space + .` (the Debian control file convention):
  ```
  Description: Short summary
   First paragraph continues
   across multiple lines.
   .
   Second paragraph starts here.
  ```

### Choosing the Origin prefix
- **`upstream,`**: cherry-picked from upstream as is (no modification) — the usual case for an Ubuntu SRU
- **`backport,`**: an upstream patch applied with modifications (for example resolving context conflicts)
- **`vendor,`**: a patch made in Ubuntu itself (not in upstream) — in this case add `Forwarded: no` or `not-needed` as well
- **`other,`**: anything else

### Rules for Ubuntu SRUs (this skill's convention)
- Do not add `Description` (the commit message of git format-patch stands in for it)
- **Use either `Bug-Ubuntu:` or `Bug:` for the bug field** — actual uploads use both forms (both are valid under the DEP-3 spec). nova `lp2065084` uses `Bug-Ubuntu:`, nova `lp2095364` uses `Bug:`. For consistency this skill defaults to `Bug-Ubuntu:`, but if an existing patch uses `Bug:`, keep it.
- **Use the short bug URL `https://bugs.launchpad.net/bugs/<num>`** — a full survey of actual uploads found that most use the short form. `bugs/<num>` is current practice over the `+bug/<num>` form.
- `Applied-Upstream` and `Last-Update` are not used — the git format-patch header is enough. `Forwarded` is not used on `upstream` and `backport` patches, only on `vendor` patches (see "Choosing the Origin prefix" above)
- The commit URL in `Origin` is **the merge commit of that branch**. If there is none, use the commit of the parent branch (master)
- **Do not remove** the git format-patch header (`From <hash>`, `From:`, `Date:`, `Subject:`, body, `Change-Id`, `Signed-off-by`, `(cherry picked from ...)`)
- After `quilt import`, `quilt refresh` updates only the diff part and keeps the header

### Patch file naming (`debian/patches/`)
- Prefix: always starts with `lp<bug>-` (consistent in measured uploads)
- Single patch: `lp<bug>-<short-desc>.patch`
- **Several patches**: two patterns are seen — it differs by author
  - Numbered: `lp<bug>-0-<desc>.patch`, `lp<bug>-1-<desc>.patch` (for example nova `lp2065084-0-Avoid-setting-serial-...`, `lp2065084-1-Fix-device_type-lun-...`)
  - Unnumbered: `lp<bug>-<desc1>.patch`, `lp<bug>-<desc2>.patch` (for example nova `lp2095364-Add-...`, `lp2095364-Use-...`)
- This skill's default is **to add `-N-` numbers when there are 2 or more patches** (to make the application order in the series file clear)

```
From <commit-hash> Mon Sep 17 00:00:00 2001
From: Author Name <email>
Date: ...
Subject: [PATCH] <subject>

<commit message body>

Closes-Bug: #NNNNNNN
Change-Id: I...
Signed-off-by: ...
(cherry picked from commit ...)

Origin: upstream, https://opendev.org/openstack/<project>/commit/<commit-hash>
Bug-Ubuntu: https://bugs.launchpad.net/bugs/<bug-number>

---
<diff content>
```

## Changelog convention (reference: LP#2130459)

```
package (version) release; urgency=medium

  * <high-level bug description> (LP: #NNNNNNN).
    - d/p/<patch-filename>: <patch-specific short description>

 -- Name <email>  Date
```

**Example** (the real entry of neutron `2:24.1.0-0ubuntu1.1` in noble, with only the trailer changed):
```
neutron (2:24.1.0-0ubuntu1.1) noble; urgency=medium

  * Allow multiple values for DHCP keys in ovn_dhcp4_global_options
    and ovn_dhcp6_global_options (LP: #2126923).
    - d/p/lp2126923-OVN-Allow-multiple-values-in-DHCPv4-v6-options.patch

 -- Your Name <you@example.com>  ...
```

## Version naming rules (SRU)

**Official documentation**: https://documentation.ubuntu.com/project/how-ubuntu-is-made/concepts/version-strings/#version-adding-a-change-in-ubuntu-as-a-stable-release-update

### Core principle
- Version structure: `[upstream]-[debian_revision]ubuntu[X].[Y]`
- **Increase only the `Y` of `ubuntuX.Y`**. **Never increase `X`** (increasing `X` is only for the development release)
- If there is no `ubuntu` suffix yet, the first SRU starts at `.1` (for example `-2` → `-2ubuntu0.1`, `-2ubuntu3` → `-2ubuntu3.1`)

### UA (Ubuntu Archive) — a single release
```
Existing: X.Y.Z-2              → SRU: X.Y.Z-2ubuntu0.1
Existing: X.Y.Z-2ubuntu0.1     → SRU: X.Y.Z-2ubuntu0.2
Existing: X.Y.Z-2ubuntu2       → SRU: X.Y.Z-2ubuntu2.1
Existing: X.Y.Z-2ubuntu2.1     → SRU: X.Y.Z-2ubuntu2.2
Existing: X.Y.Z-2build1        → SRU: X.Y.Z-2ubuntu0.1
```

### UA — the same version exists in several releases (`YY.MM` insertion)

> **`YY.MM` is inserted in two cases.** (1) The same base version exists in several releases (explained below). (2) A new upstream version goes to a stable release (MRE, point release): the form in the official documentation is `<upstream>-0ubuntu0.YY.MM.1`. In OpenStack, (1) is rare, because UCA separates the upstream version per OpenStack release (caracal 29.x, epoxy 31.x, flamingo 32.x…), so each Ubuntu series has a different upstream version. (2) is also used for OpenStack point release SRUs (rmadison on 2026-12-01: neutron noble `2:24.2.2-0ubuntu0.24.04.1`, horizon noble `4:24.0.1-0ubuntu0.24.04.2`). Check the form that package's earlier point release uploads used in the changelog and match it.
>
> A real example of (1) is a package like ceph, where the same `upstream-debian` revision is published to several Ubuntu series at once. (Example: when `ceph 19.2.3` was published to the 3 series noble/plucky/questing at once on 2025-12-10, `0ubuntu0.24.04.1`, `0ubuntu0.25.04.1` and `0ubuntu1.25.10.1` were needed) systemd and openssh have a different version per release and do not use `YY.MM` (noble `255.4-1ubuntu8.19`, `1:9.6p1-3ubuntu13.20`), and cloud-init uses the `~YY.MM.N` form (`26.2-0ubuntu1~24.04.2`).

When two releases share **the same base version**, you cannot simply append `.1` (the two uploads would have the same version and upgradability would break). In that case insert the **`YY.MM` release identifier** between `ubuntuX` and the increment.

```
Existing (both Noble 24.04 and Plucky 25.04): X.Y.Z-2
  → Noble SRU:  X.Y.Z-2ubuntu0.24.04.1
  → Plucky SRU: X.Y.Z-2ubuntu0.25.04.1

Existing (both releases): X.Y.Z-2ubuntu1
  → Noble SRU:  X.Y.Z-2ubuntu1.24.04.1
  → Plucky SRU: X.Y.Z-2ubuntu1.25.04.1

Next SRU on the same release:
  X.Y.Z-2ubuntu0.24.04.1 → X.Y.Z-2ubuntu0.24.04.2
```

**`YY.MM` mapping**: Jammy=`22.04`, Noble=`24.04`, Oracular=`24.10`, Plucky=`25.04`, Questing=`25.10`, Resolute=`26.04`, Stonking=`26.10`

**Deciding**: check the `rmadison <pkg>` output, and if **two or more releases share the same base version**, insert `YY.MM`. If the base version already differs per release, plain `ubuntuX.Y` is enough. An SRU that brings a new upstream version starts at `-0ubuntu0.YY.MM.1` per (2) above, and if the current version already has `YY.MM`, raise only the last number per "Persistence" below.

**The choice of form has nothing to do with the security/SRU track.** Regular SRUs and security updates **share the same `ubuntu0.YY.MM.N` sequence**, so whether to insert `YY.MM` is decided only by the two cases above (a collision on the same base version, a new upstream version). The pocket (`-security` vs `-updates`) and whether it is a CVE do not affect the form.

Verified cases (measured 2026-07-24, both `noble-security` uploads):
- **plain (no collision, version differs per release)**: `freetype 2.13.2+dfsg-1ubuntu0.1` (noble) / `2.14.2+dfsg-1ubuntu0.1` (resolute), `tar 1.35+dfsg-3ubuntu0.4`, `curl 8.5.0-2ubuntu10.11`. The majority case for dfsg+Debian-revision packages.
- **YY.MM (collision)**: `webkit2gtk 2.52.3-0ubuntu0.24.04.1` (noble) + `2.52.3-0ubuntu0.26.04.2` (resolute) — **the same `2.52.3-0` exists in two releases** → insert. `bind9`, `postgresql` and `redis` are also same-version multi-release syncs, so YY.MM.

**Persistence**: once a release has `ubuntu0.YY.MM.N`, later updates of that release **keep `YY.MM` and increase only `N`** (`.1 → .2`). Do not drop it or go back to plain. Conversely, the first update of a release that only has `buildN` (the no-change rebuild marker) starts at plain `ubuntu0.1` if the base does not collide (`2build2 → 2ubuntu0.1`).

### Native packages (no Debian revision)
The same rule applies without the `-` separator.
```
Existing: 2.0            → SRU: 2.0ubuntu0.1
Existing: 2.0ubuntu0.1   → SRU: 2.0ubuntu0.2
```

### ESM (Expanded Security Maintenance) — backports to an EOL LTS

**When it applies**: backporting OpenStack packages to an LTS whose standard support has ended (Trusty 14.04, Xenial 16.04, Bionic 18.04, and so on). Provided only to Ubuntu Pro subscribers.

**Official sources**:
- Version suffix rule: [ubuntu-cve-tracker README](https://git.launchpad.net/ubuntu-cve-tracker/tree/README) — definition of the `released-esm` status
- Pocket structure / APT pinning: [Ubuntu security docs - ESM](https://documentation.ubuntu.com/security/security-updates/esm/), [Pro Client docs - about_esm](https://documentation.ubuntu.com/pro-client/en/v32/explanations/about_esm/)

**ubuntu-cve-tracker README text (the released-esm status)**:
> "The package (for the given release) was vulnerable, but an update has been uploaded and published in the ESM PPA. The 'version' of such package will have a suffix, such as `+esmN` or `~esmN`, indicating that this version is available only via ESM."

#### Version suffix rule
- Basic form: `<base-archive-version>+esmN` (or `~esmN`)
- `+esm` (most cases): compares as **higher** than the base in dpkg → a natural upgrade path
- `~esm` (special cases): compares as **lower** than the base in dpkg → used when introducing a new upstream version, to stay below a later archive build
- N starts at 1 and goes up with each ESM update (real case: observed up to `5.5.9+dfsg-1ubuntu4.29+esm16`)

```
Existing (last archive version): 2.0-2ubuntu0.1
  → First ESM update:            2.0-2ubuntu0.1+esm1
  → Next ESM update:             2.0-2ubuntu0.1+esm2
  → ...
```

#### Pocket structure
| Component | Pocket name | For |
|----------|----------|------|
| Main | `<release>-infra-updates`, `<release>-infra-security` | Ubuntu core packages |
| Universe | `<release>-apps-updates`, `<release>-apps-security` | community packages |

- The pocket follows the package's component in that release. In `rmadison <source-pkg>` output, a suite followed by `/universe` is universe (the **`apps`** pockets) and a bare suite is main (the **`infra`** pockets). As of 2026-12-01, nova is in main and manila in universe on bionic through resolute, and on jammy through resolute keystone, cinder, neutron, glance, heat and horizon are in main and gnocchi is in universe
- Example distributions: `bionic-infra-security` (main), `bionic-apps-security` (universe)
- Older releases such as Trusty/Xenial sometimes use only a single `<release>-security` (from before the pockets were unified). `rmadison` does not show ESM pockets, so first check which pocket it is actually in with `apt policy <pkg>` on a host with Pro enabled, or with UCT

#### APT pinning behaviour
The Ubuntu Pro Client gives the esm pockets priority with the files below (priority 510, the regular archive is 500):
```
/etc/apt/preferences.d/ubuntu-pro-esm-infra
/etc/apt/preferences.d/ubuntu-pro-esm-apps
```
→ So **whether it is `+esm` or `~esm`, the esm version is selected automatically on a system with the esm pockets enabled**. Do not rely on a plain dpkg comparison. During verification, check with `apt policy <pkg>` that priority 510 is applied to the esm pocket.

#### Verification (`apt policy` example)
```bash
apt policy <pkg>
# the esm pocket should be shown with priority 510, like this
#   510 https://esm.ubuntu.com/apps/ubuntu xenial-apps-security/main amd64 Packages
```

#### When a CVE is closed
- A CVE in `released-esm` status **is retired only when the same version is also published in the regular `-security` pocket** (cve-tracker README)
- So an ESM-only fix is not promoted to the regular archive automatically. It is a separate track after standard LTS support ends

### UCA (Ubuntu Cloud Archive)
A UCA version is **the UA version + `~cloud0`**. The SRU version depends on whether the base UA is EOL:

**Case 1: the base UA is still supported** — raise the UA version part and keep `~cloud0`
```
Existing: X.Y.Z-0ubuntu2.2~cloud0   → SRU: X.Y.Z-0ubuntu2.3~cloud0
Existing: X.Y.Z-0ubuntu1~cloud0     → SRU: X.Y.Z-0ubuntu1.1~cloud0
```
- Verified: in the `nova` UCA Caracal/Epoxy history (before Plucky EOL)

**Case 2: the base UA is EOL** — UA cannot be raised any further, so raise the `~cloud` number
```
Existing: X.Y.Z-0ubuntu1~cloud0     → SRU: X.Y.Z-0ubuntu1~cloud1
Existing: X.Y.Z-0ubuntu1.1~cloud0   → SRU: X.Y.Z-0ubuntu1.1~cloud1
```
- Verified: in `keystone` UCA Epoxy (after Plucky EOL, 0ubuntu1.1~cloud0 → 0ubuntu1.1~cloud1)

**Deciding**: check whether the UA release that corresponds to the upstream version of the UCA package (for example Epoxy→Plucky, Dalmatian→Oracular) is EOL
- Oracular (24.10) EOL: 2025-07 → Dalmatian UCA raises the `~cloud` number
- Plucky (25.04) EOL: 2026-01 → Epoxy UCA raises the `~cloud` number
- Questing (25.10) EOL: 2026-07 → Flamingo UCA raises the `~cloud` number (cmadison on 2026-12-01: nova flamingo `~cloud1`)
- Resolute (26.04 LTS), Noble (24.04 LTS) and Jammy (22.04 LTS) have long-term support → keep `~cloud0`

Do not confuse the UCA host base with the corresponding UA release. Z/A/B/C below are all Jammy UCA, but the corresponding UA used for the version decision is the original Ubuntu release of the OpenStack release: Kinetic/Lunar/Mantic/Noble. Check EOL at [Ubuntu releases](https://documentation.ubuntu.com/project/release-team/list-of-releases/).

A UCA-only SRU case for `gnocchi`:

| OpenStack | Corresponding UA | UCA distribution | Current UCA source | UCA SRU version | Basis |
|-----------|---------|------------------|-----------------|-----------------|------|
| Zed | Kinetic (EOL) | `jammy-zed` | `4.4.2+git2022100517.b1742b0b-0ubuntu1~cloud0` | `4.4.2+git2022100517.b1742b0b-0ubuntu1~cloud1` | EOL UA, so the cloud suffix goes up |
| Antelope | Lunar (EOL) | `jammy-antelope` | `4.5.0-0ubuntu1~cloud0` | `4.5.0-0ubuntu1~cloud1` | EOL UA, so the cloud suffix goes up |
| Bobcat | Mantic (EOL) | `jammy-bobcat` | `4.6.0-0ubuntu2~cloud0` | `4.6.0-0ubuntu2~cloud1` | EOL UA, so the cloud suffix goes up |
| Caracal | Noble (supported) | `jammy-caracal` | `4.6.0-0ubuntu2~cloud0` | `4.6.0-0ubuntu2.1~cloud0` | Reflects the Noble SRU `4.6.0-0ubuntu2.1` and keeps `~cloud0` |

In this gnocchi Bobcat case, do not add `~23.10.1`, the [general Ubuntu multi-release disambiguation suffix](https://documentation.ubuntu.com/project/how-ubuntu-is-made/concepts/version-strings/). The current UCA version already started the `~cloud0` line, so raise the UCA revision to `~cloud1`. The current version of both Bobcat and Caracal is `4.6.0-0ubuntu2~cloud0`, so release the Caracal SRU `4.6.0-0ubuntu2.1~cloud0` first and then the Bobcat SRU `4.6.0-0ubuntu2~cloud1`. That keeps the order `Bobcat current < Bobcat SRU < Caracal SRU`.

Take the current UCA source version and distribution from the `cmadison <source>` output, and check the current/candidate version of the corresponding UA with `rmadison <source>`. Do not raise a past version of an EOL UA on your own. If the current UCA version has no `~cloud` suffix (cmadison on 2026-12-01: neutron epoxy `2:26.0.5-0ubuntu0.24.04.1`), do not add a new `~cloudN`. `~` sorts lower in dpkg, so the result would be lower than the current version. Raise the last number instead and check it with `dpkg --compare-versions` from "Final verification".

### UCA distribution
The distribution in a UCA changelog has the form `<ubuntu-release>-<openstack-release>`:
```
jammy-zed, jammy-antelope, jammy-bobcat, jammy-caracal,
focal-yoga, noble-dalmatian, noble-epoxy, noble-flamingo,
noble-gazpacho, resolute-hibiscus
```
`dch` does not set it automatically, so specify it manually or handle it in a script.

## Final verification (required after generating the debdiffs)

After generating all debdiffs, verify the version ordering against the `rmadison` and `cmadison` output.

### What to verify
1. **SRU version > archive version**: the new version must be higher than the existing archive version
2. **SRU version < devel/next version**: the new version must be lower than the development release version
3. **UCA SRU < UA SRU**: `~cloud0` is a tilde, so it sorts lower than the UA version automatically (confirm it)

### Verification commands
```bash
# Version comparison (dpkg --compare-versions)
dpkg --compare-versions "<SRU_VERSION>" gt "<ARCHIVE_VERSION>" && echo "✓ SRU > archive"
dpkg --compare-versions "<SRU_VERSION>" lt "<DEVEL_VERSION>" && echo "✓ SRU < devel"

# UCA tilde check
dpkg --compare-versions "<UCA_SRU_VERSION>" lt "<UA_SRU_VERSION>" && echo "✓ UCA < UA"
```

### Checking the current archive versions
```bash
rmadison <source-pkg>          # UA versions
cmadison <source-pkg>          # UCA versions
```
