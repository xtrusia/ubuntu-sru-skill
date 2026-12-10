## Launchpad MR process

Once the debdiff is ready, create an MR against the `~ubuntu-openstack-dev` git repository to get a sponsor review.

### Mapping of deliverable, changelog distribution, OpenStack series and git target branch

| Deliverable | changelog distribution | OpenStack | git target branch |
|--------|------------------------|-----------|-------------------|
| Ubuntu Archive Jammy 22.04 | `jammy` | Yoga | `stable/yoga` |
| UCA Jammy-Zed | `jammy-zed` | Zed | `stable/zed` |
| UCA Jammy-Antelope | `jammy-antelope` | Antelope (2023.1) | `stable/2023.1` |
| UCA Jammy-Bobcat | `jammy-bobcat` | Bobcat (2023.2) | `stable/2023.2` |
| Ubuntu Archive Noble 24.04 | `noble` | Caracal (2024.1) | `stable/2024.1` |
| UCA Jammy-Caracal | `jammy-caracal` | Caracal (2024.1) | `stable/2024.1` |
| UCA Noble-Dalmatian | `noble-dalmatian` | Dalmatian (2024.2) | `stable/2024.2` |
| UCA Noble-Epoxy | `noble-epoxy` | Epoxy (2025.1) | `stable/2025.1` |
| UCA Noble-Flamingo | `noble-flamingo` | Flamingo (2025.2) | `stable/2025.2` |
| UCA Noble-Gazpacho | `noble-gazpacho` | Gazpacho (2026.1) | `stable/2026.1` |
| Ubuntu Archive Resolute 26.04 | `resolute` | Gazpacho (2026.1) | `stable/2026.1` |
| UCA Resolute-Hibiscus | `resolute-hibiscus` | Hibiscus (2026.2) | `master` (no `stable/2026.2` branch yet) |
| Ubuntu Archive Stonking 26.10 | `stonking` | Hibiscus (2026.2) | `master` (no `stable/2026.2` branch yet) |

The three values are different axes.

- The git target branch stands for the OpenStack release.
- The changelog distribution stands for the combination of archive base and OpenStack release.
- An archive pocket/path such as `jammy-updates/caracal` or `jammy-staging/caracal` is a third axis. It is neither a git branch nor a changelog distribution.
- `stable/2024.1` is shared by `noble` for UA Noble and `jammy-caracal` for UCA Jammy-Caracal. `stable/2026.1` is likewise shared by `resolute` for UA Resolute and `noble-gazpacho` for UCA Noble-Gazpacho. Do not infer the changelog distribution from the git branch alone.

> **Note: this table is as of 2026-12-01 (checked against the nova repository branch list and `cmadison`) and keeps growing over time.** Interim UA releases that are EOL (Oracular, Plucky, Questing) are left out. Each new OpenStack release (for example the H/I/… series after 2026.1 Gazpacho) adds a `stable/YYYY.N` branch and opens a new distribution in UCA. At the time of work, always check the current branch list with `git ls-remote https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<pkg>`.

### Steps

#### 1. Clone the git repository and check out the branch
```bash
git clone https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<package>
cd <package>
git checkout stable/<openstack-series>
```

#### 2. Apply the patch
```bash
# Copy the patch file into debian/patches/
cp <patch-file> debian/patches/
# Add it to series
echo "<patch-filename>.patch" >> debian/patches/series
```

#### 3. Writing the changelog

**In a team repository MR for an OpenStack package, keep the top changelog distribution as `UNRELEASED` for both UA and UCA.** Record the actual target Ubuntu release or UCA distribution in the MR description. Keep existing released stanzas, and finalize to the distribution below only when preparing the actual archive upload.

Before writing or updating the changelog, do "Pocket and version pre-check" in [SKILL.md](../SKILL.md). Check the newest source in release, updates, security and proposed and any pending upload, and review the difference from the team Git base so that patches and changelog entries already applied are kept.

- **Adding a new entry** (when there is no existing UNRELEASED):
  ```
  package (version) UNRELEASED; urgency=medium

    * <high-level description> (LP: #NNNNNNN).
      - d/p/<patch-filename>: <short description>

   -- Name <email>  Date
  ```
- **Adding to an existing UNRELEASED** (when someone else's changes are already there):
  Separate each contributor's changes with a `[ Author ]` tag.
  ```
  package (version) UNRELEASED; urgency=medium

    [ Original Author ]
    * d/gbp.conf: Create stable/XXXX branch.

    [ Your Name ]
    * <high-level description> (LP: #NNNNNNN).
      - d/p/<patch-filename>: <short description>

   -- Your Name <you@example.com>  Date
  ```
- **Two or more UNRELEASED entries** — common on OpenStack `stable/YYYY.N` branches. Branch creation and cloud-archive sync each touch the changelog in a separate commit without finalizing, so UNRELEASED entries pile up (for example gnocchi `stable/2024.1` = one maintainer's `-0ubuntu3 UNRELEASED` sync + another maintainer's `-0ubuntu3.1 UNRELEASED` create+sync = a stack of 2). **Merge every UNRELEASED plus your change into a single top UNRELEASED entry.**
  - **Decide the version from the published archive base** (check `rmadison`/`cmadison`). Do not follow the version numbers of the stacked UNRELEASED entries — those are stale placeholders that were never uploaded to the archive. (Example: noble published is `-0ubuntu2`, so even with UNRELEASED at `-0ubuntu3`/`-0ubuntu3.1` the SRU is `-0ubuntu2.1`.)
  - Keep the bullets of each UNRELEASED in `[ Author ]` blocks, but **dedupe identical bullets to one**.
  - After merging, confirm that the top is `UNRELEASED` and that `grep -c ' UNRELEASED;' debian/changelog` returns `1`. Keep the changelog in **descending version order** (the highest version on top), and do not leave a stale placeholder that was never published in the archive with a higher version than the new candidate.
- **Distribution for the archive upload**:
  - UA: the Ubuntu release name as is (for example `noble`, `jammy`, `resolute`)
  - UCA: `<ubuntu-release>-<openstack-release>` (for example `jammy-zed`, `jammy-antelope`, `jammy-bobcat`, `jammy-caracal`, `noble-dalmatian`, `noble-epoxy`)
  - Confirm the git target branch, the changelog distribution and the archive pocket/path as different axes of the mapping above.
- Keep `UNRELEASED` while the MR is being prepared and reviewed. When preparing the archive upload, set the actual target distribution and check the publishing state and version again.

#### 4. Commit

By default this skill splits the change on a personal SRU branch into two commits. If the target repository states a stricter rule, follow that rule.

1. Put only the patch file and `debian/patches/series` in the bug-fix commit.
2. Put only `debian/changelog` in the changelog commit. For a new OpenStack MR the changelog commit subject is `Update changelog`.

```bash
git add -- debian/patches/series debian/patches/<patch-file>
git commit -s -m "Fix <bug summary>" -m "<patch and LP bug details>"

git add -- debian/changelog
git commit -s -m "Update changelog" -m "<version>"
```

Reuse the approved subject and body of the two commits as they are for each series, and change only the values that must differ, such as version and distribution. If the changelog commit subject gets long, move the version to the body and keep the subject within 50 characters.

Even when past commits in the target repository have no `Signed-off-by`, this skill creates both commits with `git commit -s`. If a repository rule forbids sign-off, follow that rule. In a non-interactive environment, do not use `debcommit`, which opens EDITOR.

#### 5. Push to a personal branch
There is no direct push permission to the `~ubuntu-openstack-dev` repository, so push to your personal namespace.

**There is no official convention for branch names** — it is a temporary branch in a personal namespace, so any name you can recognise is fine. Patterns seen in active MRs:
- `stable/<series>-lp<bug>` (for example `stable/2025.2-lp2147372`)
- `lp<bug>-<release>` (for example `lp2119646-questing`, `lp2119646-noble`)
- `bug/<bug>-<series>`, `fix-<desc>-<uca>` — other free forms

This skill uses `stable/<openstack-series>/lp<bug-number>` (with a slash).

**When two deliverables share one git target branch** (for example UA Noble and UCA Jammy-Caracal on `stable/2024.1`): the name above is the same for both, so pushing the two deliverables to the same personal branch one after the other makes the second push change what the first MR contains. Decide on one of these before pushing.
- **One MR covers both (default)**: with the same target branch, the MR content (the patch and the `UNRELEASED` changelog) is the same for both deliverables. Where the branch has a `.launchpad.yaml`, one push makes lpci run both the UA and the UCA build (see the "repository structure" section below). List every deliverable the MR covers in its description.
- **Separate MRs** (when the user or a reviewer asked for one MR per deliverable): append the changelog distribution to the personal branch name. For example `stable/2024.1/lp<bug-number>-noble` and `stable/2024.1/lp<bug-number>-jammy-caracal`

```bash
git push git+ssh://<lp-user>@git.launchpad.net/~<lp-user>/ubuntu/+source/<package> \
  HEAD:refs/heads/stable/<openstack-series>/lp<bug-number>
```

#### 6. Create the MR on the Launchpad web UI (manual — done by the developer)
> **By default this skill leaves this step to the user, in the Launchpad web UI.** An MR can also be created through the Launchpad API (`createMergeProposal`), but creating an MR needs approval under "External write boundary" in SKILL.md.

1. Open `https://code.launchpad.net/~<lp-user>/ubuntu/+source/<package>/+ref/stable/<series>/lp<bug>`
2. Click **"Propose for merging"**
3. Target repository: `~ubuntu-openstack-dev/ubuntu/+source/<package>`
4. Target branch: `stable/<openstack-series>`
5. In the description, give the LP bug number and what changed
6. Submit with **"Propose Merge"**

### Notes
- **Several branches are pushed to one LP repository**, so always include the series in the branch name (for example `stable/2024.1/lp<bug-number>`). When deliverables on the same target branch get separate MRs, include the distribution too (see step 5)
- **UCA automatic sync principle**: only the UCA paired with an LTS is synced automatically from that LTS's UA SRU (`~cloud0`). The other UCA releases between LTSes (Dalmatian, Epoxy, Flamingo and so on) are uploaded directly to staging with `~cloudN` and need a separate MR. The pair is the UCA that puts the OpenStack release an LTS ships on top of the previous LTS.
  - A staging path such as `jammy-staging/caracal` is an archive path, not a git target branch or a changelog distribution.
  - Automatic sync is not a reason to reuse the UA changelog stanza on a UCA branch, or to leave out a UCA deliverable or MR that was requested separately.

  | UA LTS | OpenStack | Paired UCA (changelog distribution) |
  |---|---|---|
  | Jammy 22.04 | Yoga | `focal-yoga` |
  | Noble 24.04 | Caracal (2024.1) | `jammy-caracal` |
  | Resolute 26.04 | Gazpacho (2026.1) | `noble-gazpacho` |

- **Rewriting the history of a published personal branch**: get the user's approval for the push and the history rewrite, check the remote SHA, then use `git push --force-with-lease=refs/heads/<branch>:<expected-old-sha> ...`. After the push, check again that the remote SHA equals the intended local HEAD. Do not use `--force` just because it is a personal branch.
- Always confirm the commit was made on the intended branch (pushing from another directory uploads the wrong commit)

### Signing commits in a non-interactive environment (GPG)

Where `commit.gpgsign=true` is set globally, running `git commit` from a non-interactive bash fails with `gpg: cannot open /dev/tty`, because pinentry needs a TTY.

How to fix it:
1. Check for `allow-loopback-pinentry` in `~/.gnupg/gpg-agent.conf` (often already enabled on a default Ubuntu install)
2. Add `pinentry-mode loopback` to `~/.gnupg/gpg.conf` (not the default → add it yourself):
   ```bash
   echo 'pinentry-mode loopback' >> ~/.gnupg/gpg.conf
   chmod 600 ~/.gnupg/gpg.conf
   gpg-connect-agent reloadagent /bye
   ```
3. **Sign once in a separate terminal to load the passphrase into the agent cache**:
   ```bash
   echo test | gpg --clearsign > /dev/null
   # enter the passphrase (the gpg-agent cache defaults to 600 seconds, extended on each use, 2 hours at most; for longer set default-cache-ttl and max-cache-ttl in gpg-agent.conf)
   ```
4. After that, `git commit` in an automation script passes with the cached passphrase

Notes:
- `~/.gnupg/gpg.conf` is the global GPG configuration → restore it when the work is done: `rm ~/.gnupg/gpg.conf` (if the file did not exist before)
- Do not turn signing off with `commit.gpgsign=false` because it is blocked. Prepare the agent with the steps above and commit again.

## `~ubuntu-openstack-dev` repository structure: gbp + Launchpad CI

A `~ubuntu-openstack-dev` repository is not a plain packaging git. It combines the **git-buildpackage (gbp) 3-branch model** with **Launchpad's own CI (`lpci`)**. On a branch that has a `.launchpad.yaml`, pushing an MR is enough to run the UA/UCA builds and autopkgtest automatically.

### debian/gbp.conf (3-branch model)

The actual content of nova `stable/2025.1`:
```ini
[DEFAULT]
debian-branch = stable/2025.1
upstream-tag = %(version)s
pristine-tar = True
upstream-branch = upstream-epoxy

[buildpackage]
export-dir = ../build-area
prebuild = [ ! -f .launchpad.yaml ] || rm .launchpad.yaml
```

- **`stable/<series>` (debian branch)**: the packaging branch that holds the `debian/` directory — patches and changelog go here
- **`upstream-<codename>` (for example `upstream-epoxy`)**: the branch with the unpacked upstream tarball
- **`pristine-tar` branch**: where `pristine-tar` stores the delta for bit-exact tarball regeneration
- **`prebuild` hook**: `.launchpad.yaml` must not end up in the source package, so it is removed right before `gbp buildpackage`

So an MR touches only the `stable/<series>` branch, and the other two branches are managed by the sponsor or automation. An upstream point release is the exception. Importing a new tarball changes all three branches, so it needs one MR per branch (section 5 of [point-release.md](point-release.md)).

### .launchpad.yaml (lpci recipe — do not touch)

`.launchpad.yaml` is a **CI recipe managed centrally by cloud-archive-tools** (the comment at the top of the file says "do not modify"). Do not edit it in an individual package or branch.

A 4-stage pipeline runs. The series it builds on differ per branch (checked 2026-12-01: `stable/2024.1` uses noble and jammy, `stable/2025.2` uses questing and noble, `stable/2025.1` and `stable/2026.1` use devel and noble, `master` uses devel and resolute). Some branches have no `.launchpad.yaml` (for example nova `stable/2024.1`). No CI runs there, so a local build is the only evidence.
1. **`ubuntu-build`** — on the Ubuntu series of that branch (the first one in the list above) amd64, enable `-proposed` → `apt build-dep` → produce `.deb`/`.changes`
2. **`ubuntu-autopkgtest`** — if `debian/tests/` exists, autopkgtest against the UA build
3. **`cloud-archive-build`** — on the UCA base series (the second one in the list above) amd64, apply the `ca-patches` patches for that OpenStack series → build against the UCA staging PPA
4. **`cloud-archive-autopkgtest`** — autopkgtest against the UCA build

### What this means for the MR flow (important)

- On a branch that has a `.launchpad.yaml`, **the moment you push** to your personal branch, Launchpad triggers `.launchpad.yaml` and runs the 4 stages above → UA/UCA build and test results appear **without running sbuild locally**
- **The MR must include a `debian/changelog` entry.** The contributor prepares the candidate version, change description and LP bug reference, and the distribution follows the "Writing the changelog" rules above.
- **The actual archive upload (`dput`) is still manual** — an uploader checks the CI results and sends a signed source upload to the unapproved queue. Merging the MR is not the archive upload
- The contributor does not need to modify `.launchpad.yaml` or attach local build results to the MR. There is no need to create the gbp 3 branches either — change only the patch graph on `stable/<series>` (an upstream point release is the exception above)

### Reference paths
```bash
# Check gbp.conf
https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<pkg>/tree/debian/gbp.conf?h=stable/<series>

# Check launchpad.yaml (do not modify)
https://git.launchpad.net/~ubuntu-openstack-dev/ubuntu/+source/<pkg>/tree/.launchpad.yaml?h=stable/<series>

# Check CI build results
https://code.launchpad.net/~<lp-user>/ubuntu/+source/<pkg>/+ref/<branch>
```
