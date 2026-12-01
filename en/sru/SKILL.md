---
name: sru
metadata:
  last-verified: "2026-12-01"
description: "Track and manage Ubuntu SRU (Stable Release Update) progress for Ubuntu Archive and UCA packages, plus Ubuntu Security Team CVE update preparation. Use when the user says '/sru', 'SRU status', 'SRU progress', asks which stage an SRU is in or what comes next, asks about Ubuntu/UCA package backporting, or prepares a universe/multiverse CVE security update. Covered package classes and the security track are described in the body."
---

# Ubuntu SRU Tracker

Tracks the SRU process for backporting upstream patches to Ubuntu Archive (UA) and Ubuntu Cloud Archive (UCA) packages. The main targets are OpenStack components (nova, manila, keystone, and so on). LTS core packages that follow the same workflow (ceph, cloud-init, and so on) are covered too.

## Settings

This skill takes the values below from the user's environment. Ask the user for a missing value when entering a step that needs it (writing a changelog or commit, signing, pushing to the personal namespace, a test PPA). Read-only requests such as a status lookup or stage guidance proceed without these values.

| Value | Used for |
|---|---|
| `DEBFULLNAME`, `DEBEMAIL` | changelog trailer, git author and committer, the `From:` of `git format-patch` |
| `<lp-user>` | Launchpad account: personal git namespace, test PPA (`ppa:<lp-user>/lp<bug>`) |
| `<KEYID>` | GPG key that signs source packages and commits |

### Author identity check

- The Ubuntu packaging changelog entry, the git commit author and committer, and the `git format-patch` header must all be the same `$DEBFULLNAME <$DEBEMAIL>`. If the global git configuration differs, set it per repository.
- Before pushing an SRU branch, check all three:
  - Both sides of `git show --no-patch --format='%an <%ae> / %cn <%ce>' HEAD` are `$DEBFULLNAME <$DEBEMAIL>`.
  - The `debian/changelog` trailer is `$DEBFULLNAME <$DEBEMAIL>`.
  - The `From:` of the generated `git format-patch` file is the same value.

## External write boundary

By default this skill looks things up, works locally and writes drafts. The actions below change external state, so run them only after the user has seen the exact target and content and approved it.

- Launchpad writes: creating a bug, editing a description, comments, attachments (debdiff), tag, status and assignee changes, subscriptions (`ubuntu-sponsors` and so on), creating an MR and MR comments
- Uploads: `dput` (the archive, UCA staging and a test PPA alike) and creating a PPA
- `git push` (the personal namespace included) and pushing tags
- Sending mail (`git send-email`, `submittodebian` and so on) and reports to the Debian BTS or upstream

How it applies:

- For the checklist items that say "attach", "write the comment", "add the tag", "push", "create the MR" or "upload", the default is to prepare the draft and the command to run and show them. A "prepare it" or "go ahead" given when the work starts is not approval to publish. A "post it" or "go ahead" given after the user has seen the draft and its target is the approval for that action.
- Approval covers one action. Do not stretch approval for one release or one comment to another release or the next comment.
- Lookups (`rmadison`, `cmadison`, reading Launchpad, queues and reports), fetching source, local builds and tests, and local commits proceed without approval.
- Right before writing to Launchpad, fetch the target bug again and check that its title matches the package and the subject. One wrong digit puts a comment or an attachment on someone else's public bug. Do not write numbers (LP bugs, CVEs, commit hashes) into a changelog, a patch header, or a comment from memory; after writing them, compare them against their source with `grep`.
- When changing a bug description, read the current text again right before writing. If it differs from the text you read when drafting, someone edited it in between; do not overwrite it, merge that change into the draft and show the draft again. After writing, read it back and check that it is what you intended. The `+activity` page of the bug shows who changed what and when.

## SRU flow and stage guidance

When the user asks about progress or what to do next, first decide which stage of the flow below the SRU is in. Then tell them the evidence for that, the next stage, and who moves the next stage (the user, a sponsor, the SRU team, or automation).

```
Prepare ──> [only without upload rights: Sponsor request ──> Sponsoring queue ──> Sponsor review/upload] ──> Unapproved queue
        ──> SRU review (accept/reject) ──> -proposed (builds publish)
        ──> Release gate (all required: Verify · autopkgtest · Aging) ──> -updates (phased rollout)
```

| Stage | What happens | Who moves it | Evidence for this stage | Where in this skill |
|---|---|---|---|---|
| Prepare | SRU bug description (Impact/Test Plan/Where problems could occur), patch and debdiff or MR, test PPA build and reproduction | Author (driver) | No SRU template yet, or no debdiff/MR | "SRU Process Checklist" 0–2 |
| Sponsor request | For a debdiff, subscribe `ubuntu-sponsors` to the bug. For a git-ubuntu MP, set the reviewer to `ubuntu-sponsors`. OpenStack team repositories follow the team reviewer rule | Author | Preparation is done and the author has no upload rights | Checklist 1, "Upload or request sponsorship" |
| Sponsoring queue | Waiting for a sponsor | Sponsor | The bug or MP shows in the [sponsoring overview](https://sponsoring-reports.ubuntu.com/) | — |
| Sponsor review / upload | The sponsor reviews reproduction, patch, version and build, then uploads or asks for changes | Sponsor | Sponsor comments, MP review status | — |
| Unapproved queue | The upload waits for SRU review | SRU team | The version shows at `https://launchpad.net/ubuntu/<series>/+queue?queue_state=1` | — |
| SRU review | On accept it goes to `-proposed` and the bug gets the `verification-needed-<series>` tag. On reject, fix the reason and upload again (a rejected version number can be reused) | SRU team | Gone from the queue, bug tags and comments | End of checklist 1 |
| -proposed | Builds finish per architecture and binaries are published | Automation | `rmadison -s <series>-proposed <pkg>`, [pending-sru](https://static-reports.ubuntu.com/pending-sru/pending-sru.html) | Checklist 3 |
| Release gate | **All three** conditions must hold. Verify: every related bug has a comment that ran the Test Plan with the `-proposed` binaries and the `verification-done-<series>` tag. autopkgtest: no unresolved regression (check [update_excuses](https://ubuntu-archive-team.ubuntu.com/proposed-migration/)). Aging: at least 7 days in `-proposed` | Author (verification), SRU team (decision) | Tags and day count in the pending-sru table, excuses | Checklist 3 and 4 |
| -updates | The SRU team releases it and phased updates roll it out gradually | SRU team, automation | `<series>-updates` in `rmadison`, [phased-updates](https://phased-updates.ubuntu.com/) | Checklist 4 |

- With upload rights, skip the bracketed part (Sponsor request to Sponsor review) and go from Prepare straight to the Unapproved queue.
- UCA follows the same order as UA but in a different archive. The upload goes to the `<openstack series>-staging` PPA and cloud archive admins move it staging → proposed → updates. The verification tag word order also differs (references/templates.md, "Verification tag rules").
- When giving guidance, state "current stage / evidence (a link or command output) / next stage and owner / blocker" briefly. For numbers that change over time, such as queue size or days remaining, use only values looked up at that moment and attach the source and lookup time.
- If any Release gate item is missing, that item is the blocker. Example: verification is done but 7 days have not passed, so say "waiting on aging, releasable after YYYY-MM-DD".
- When giving guidance on someone else's SRU, do not guess who already owns a stage (sponsor assignment, who verifies). Check bug activity and the queues.

## SRU Process Checklist

### 0. Before you start
- [ ] Confirm the SRU basics: fix a real user's problem, keep the change minimal, and leave the reasoning and test evidence in public documents.
- [ ] Read the bug description and all comments. `https://bugs.launchpad.net/bugs/<number>/+text` returns the description, tasks, tags, and comments as one page of text.
- [ ] Keep every related Launchpad bug public. Do not reference a private bug in the changelog. If the source package name changed, add the correct source task with `Also affects distribution/package`.
- [ ] The SRU driver and the sponsor subscribe to the related bugs. The driver owns preparation, verification and regression follow-up to the end. The sponsor supervises the work of a contributor without upload rights.
- [ ] Before uploading, read the official [package-specific notes](https://ubuntu.com/project/docs/SRU/reference/package-specific/) and [special SRU types](https://ubuntu.com/project/docs/SRU/reference/special/).
  - If a package note names an interest team, send them the test plan and results. Regression reports must be resolved.
  - For an ESM upload, subscribe `~ubuntu-esm`. For a staged upload, record `block-proposed-<series>` and the reason, then verify right after accept. For a NEW source or binary, get approval from both an Archive Admin and an SRU reviewer.
- [ ] Create the Launchpad SRU bug (official section names: **Impact / Test Plan / Where problems could occur**)
  - Reference: https://documentation.ubuntu.com/project/SRU/reference/bug-template/
  - When writing the description, read "SRU bug description template" in [references/templates.md](references/templates.md), copy the `[Impact]/[Test Plan]/[Where problems could occur]/[Other Info]` skeleton and fill it in
  - For a new SRU bug, use the current standard "Where problems could occur" instead of "Regression Potential"
  - When reading an existing LP bug, accept the legacy "Regression Potential" as a section with the same purpose
- [ ] Identify target releases — include every affected supported release and every supported release after it
  - Check the results of `rmadison <pkg>` (UA) and `cmadison <pkg>` (UCA)
  - **cmadison output runs from the newest UCA at the top to the oldest at the bottom. Do not read only part of it** — Focal-based UCA (Victoria/Wallaby/Xena/Yoga) can still be supported, so scroll through all of it
  - Check each release's EOL date at https://ubuntu.com/about/release-cycle
  - **Include interim (non-LTS) releases that have not reached EOL** (an interim release has 9 months of support; check which ones are supported at the time of work)
  - The development (unreleased) release is not an SRU target (handle it with a normal upload)
  - For UCA, check support status at https://ubuntu.com/about/release-cycle?product=openstack
  - **New OpenStack and Ubuntu releases are added over time** — the branch mapping table (references/mr-process.md) and the UCA distribution table (references/packaging-conventions.md) keep growing, so re-check the current list of supported releases at the time of work
  - Check the supported Ubuntu releases with `ubuntu-distro-info --supported` (it includes devel) and the devel release with `ubuntu-distro-info --devel` (package `distro-info`). UCA support does not show up in this command
  - The devel task should be `Fix Released` in principle. If the devel archive is not open yet, keep the upload ready and record the plan and readiness in the bug. Final Freeze by itself is not a general exemption from this requirement.
  - When two later interim releases are supported at the same time, an exception allows fixing only the newest one. To exclude a release for resource reasons, document the reason publicly, set that task to `Won't Fix`, and get approval from an SRU team member.
  - Detailed criteria: https://ubuntu.com/project/docs/SRU/reference/requirements/

### Choosing OpenStack UA/UCA targets

When an OpenStack package is published in both UA and UCA, the UA and UCA packages are separate deliverables. The support status of the corresponding Ubuntu base release decides the preparation order and upload path, not whether the UCA package can be skipped.

- [ ] If the corresponding UA base release is supported, build the UA package first, and if a matching UCA distribution exists, build the UCA package separately too.
- [ ] If the corresponding UA base release is EOL, build the UCA package directly on the matching UCA distribution. Do not use the EOL of the original interim UA as a reason to leave out UCA.
- [ ] For OpenStack UCA package work, do not look only at the selected newest UCA series. Put the Jammy UCA Zed, Antelope, Bobcat and Caracal (Z/A/B/C) packages on the candidate list too, where that source package is published. Whether to actually build a series that is EOL in the public support table is decided by asking the user (or the sponsor). Exclude a series where the patch is already included or the package is not published, and record the reason.

### Pocket and version pre-check (UA and UCA)

Before creating a patch file or changelog, check the publishing state and version ordering of the target source package. Do not look only at `-proposed`, and do not use only the release pocket as the baseline.

- [ ] In the target distribution, check all of `release`, `-updates`, `-security` and `-proposed` that the archive provides. For ESM and UCA, include the corresponding pockets and distributions of that archive.
  - UA: check each suite with the full output of `rmadison <source-pkg>` and, where needed, `rmadison <source-pkg> -s <suite>`.
  - UCA: check the full output of `cmadison <source-pkg>`. If the pending or publishing state in UCA is not clear from the output, check Launchpad publishing history.
  - Read `cmadison` output from the newest UCA distribution to the oldest, to the end. Do not skip a supported distribution in the middle.
- [ ] Record the newest published version in each pocket. If `-proposed` has a pending or rejected upload, check its version and changelog. Choose a new version higher than the already published versions and any candidate left in proposed.
- [ ] Base the patch on the newest accepted source for the target release. If `-proposed` has a newer upload, review its patches and changelog, then decide whether to include it in the new change or keep it separate.
- [ ] If the top `UNRELEASED` stanza has not been published in any pocket, use its version as the candidate. If the same version is already published in another pocket, do not merge the existing released stanza with the new change. Add a separate stanza with the next version. For the distribution of an OpenStack MR, follow the "Writing the changelog" rules in [references/mr-process.md](references/mr-process.md).
- [ ] Use a `[ Name ]` contributor header only when merging changes from several contributors into one stanza. In a single-contributor stanza, leave the header out and write the items directly.
- [ ] When keeping an existing released stanza and adding a new contributor's change as a separate top stanza, decide the contributor grouping of each stanza independently. Do not add a `[ Name ]` header based only on the author name in the trailer.

### 1. UA (Ubuntu Archive) patch — repeat per release
- [ ] `pull-lp-source <source-pkg> <release>`
- [ ] Check whether the patch is already included
- [ ] Check whether the package is under an **MRE (Microrelease Exception)**. When you need the MRE target list, per-package specifics such as UCA inheritance, or the Useful Commands collection, read [references/package-notes.md](references/package-notes.md). For an MRE package, consider uploading the whole upstream point release with `uscan`/`dch` instead of individual cherry-picks, and when you do, read [references/point-release.md](references/point-release.md) (tracker bug, gap check, versions, branch layout, Test Plan, upload order)
- [ ] Download the upstream patch (`git format-patch`, or from Gerrit)
- [ ] Add the patch with `quilt import <patch>`
- [ ] Add or check the DEP-3 header (Origin, Bug-Ubuntu, and so on)
  - When writing the DEP-3 header, read "DEP-3 header convention" in [references/packaging-conventions.md](references/packaging-conventions.md)
- [ ] Check with `quilt pop -a && quilt push -a` that the whole series applies without fuzz. Look at both the new patch and the existing ones. `dpkg-source` errors out on a patch that needs fuzz (`man dpkg-source`), so `quilt refresh` a patch that reports fuzz and say in the changelog that it was refreshed
- [ ] Update the changelog with `dch -i` (follow the version rules)
  - When writing the changelog and version string, read "Changelog convention" and "Version naming rules (SRU)" in [references/packaging-conventions.md](references/packaging-conventions.md)
  - Regular SRU: raise only the Y of `ubuntuX.Y` (for example `-0ubuntu2` → `-0ubuntu2.1`). Insert `YY.MM` when the same base version exists in several releases or when bringing a new upstream version (for example `-0ubuntu0.24.04.1`). If the current version already has `YY.MM`, raise only the last number
  - Merging `UNRELEASED` stanzas and choosing the version follow the result of "Pocket and version pre-check" above.
  - Put in the correct target release, a change description users can understand, and the public LP bug reference. Do not mix in unrelated changes.
- [ ] Build the source package — by environment:
  - Build-deps installed: `debuild -S -d`
  - Build-deps not installed (for example `openstack-pkg-tools` or `dh-apache2` missing, so `rules clean` fails): `dpkg-buildpackage -S -uc -us -nc -d` — `-nc` skips clean, `-d` ignores build-deps
- [ ] Test build with `sbuild` or `pbuilder` (**a rebuild in a clean environment is required** before a sponsor upload) — including `dh_auto_test`, no `nocheck`, stop signing and uploading on FAIL. On failure, build the original archive version in the same environment too, to tell an existing FTBFS from a regression caused by the patch.
- [ ] Run `lintian -I --pedantic <dsc>` on the new `.dsc` and on the old one and compare. Fix only errors and warnings that are new. Do not fix ones that the old version already has in an SRU; only report them (minimal change). After the build, compare the binaries the same way
- [ ] Generate the debdiff: `debdiff old.dsc new.dsc > lpXXXXXXX_RELEASE.debdiff`
  - **There is no official convention for debdiff file names** — authors use `lpNNN_RELEASE.debdiff`, `RELEASE-lpNNN.debdiff`, `lpNNN-RELEASE.debdiff`, `RELEASE.debdiff`, and others. This skill uses `lpNNN_RELEASE.debdiff`
  - After generating all debdiffs, verify version ordering by following "Final verification" in [references/packaging-conventions.md](references/packaging-conventions.md)
- [ ] Review the debdiff and the source `.changes`: only the intended patch is included, and `Launchpad-Bugs-Fixed` lists every public LP bug. A source build stacked on top of a `-proposed` upload uses `-v<archive-version>` so that the earlier changelog entries are in `.changes` too.
- [ ] Review it yourself against what an SRU reviewer checks in the queue. The items below are the ones the steps above do not cover.
  - It does not depend on another SRU that has to be released together with it. If it does, state the relation and the release order in the bug.
  - No new binary package appears in `debian/control`. If one does, follow the NEW procedure in step 0 (approval from an Archive Admin and an SRU reviewer).
  - Translatable strings do not change. If they must, state that and the reason in the bug.
  - If the fix involves the kernel, the Test Plan includes both the GA kernel and the HWE kernel.
  - If an earlier update of the same package is halted with errors on [phased-updates](https://phased-updates.ubuntu.com/), state in the bug whether this upload addresses those errors.
- [ ] Attach the debdiff to the LP bug
- [ ] For a package with a `~ubuntu-openstack-dev` team repository, create the Launchpad MR. When creating an MR, read [references/mr-process.md](references/mr-process.md) (branch mapping, MR steps, gbp/lpci repository structure). Other packages go in as either an attached debdiff or a git-ubuntu MP
- [ ] Build in a test PPA and share the verification result as an LP bug comment (see "Test PPA workflow" below)
- [ ] Upload or request sponsorship (for the later stages, see "SRU flow and stage guidance" above)
  - With a debdiff, subscribe `ubuntu-sponsors` to one related bug. With a generic git-ubuntu MP, set the reviewer to `ubuntu-sponsors` and link the LP bug.
  - Team repositories such as `~ubuntu-openstack-dev` follow the team reviewer rule in [references/mr-process.md](references/mr-process.md).
  - If you uploaded directly, set the LP task to `In Progress`. If you find a defect while it is in the unapproved queue, ask the SRU team to reject it. The version of a rejected upload can be reused.
  - Official procedure: https://ubuntu.com/project/docs/contributors/uploading/request-an-upload/ and https://ubuntu.com/project/docs/SRU/howto/standard/

### 2. UCA (Ubuntu Cloud Archive) patch — repeat per release
- [ ] Repeat this section for each UCA target decided in "Choosing OpenStack UA/UCA targets" above. If the corresponding UA base is supported, prepare the UA package first, then the UCA package.
- [ ] Read the mapping in [references/mr-process.md](references/mr-process.md) and confirm the git target branch, the changelog distribution and the archive pocket/path as three different values. For example, the git target of Caracal is `stable/2024.1` and the Jammy UCA changelog distribution is `jammy-caracal`.
- [ ] Check the current UCA source version and distribution with `cmadison` and apply the UCA version rules in [references/packaging-conventions.md](references/packaging-conventions.md). Do not copy the UA changelog stanza as is, distribution included.
- [ ] If the corresponding UA SRU is published in a supported release, raise the UA component and keep `~cloud0` (for example Noble/Caracal `4.6.0-0ubuntu2.1~cloud0`). If the corresponding UA is EOL, keep the existing UA component and raise the cloud suffix (for example Zed, Antelope, Bobcat `~cloud0` → `~cloud1`).
- [ ] Fetch the source of the current UCA version with `dget <.dsc URL>` (for the URL format see "Useful Commands" in [references/package-notes.md](references/package-notes.md))
- [ ] Then follow the same process as UA
- [ ] For the archive upload, use the UCA-specific changelog distribution (for example `jammy-zed`, `jammy-antelope`, `jammy-bobcat`, `jammy-caracal`, `noble-dalmatian`)
- [ ] Create a Launchpad MR for UCA as well. If it shares a git target branch with a UA deliverable (for example `stable/2024.1` for Noble and Jammy-Caracal), first decide whether one MR covers both or the personal branches are split, following the "Push to a personal branch" rule in [references/mr-process.md](references/mr-process.md)

### 3. Verification
- [ ] Confirm the build succeeded in the -proposed pocket (UA: `rmadison <binary-pkg> -s <release>-proposed`)
  - For UCA, look at the UCA proposed pocket, not UA `-proposed`. The candidate version (`~cloudN`) must be on the row of the `cmadison <source-pkg>` output whose third column is `<openstack-release>-proposed` (for example `caracal-proposed | jammy-proposed`).
  - On a UCA test host, enable that pocket with `sudo add-apt-repository cloud-archive:<openstack-release>-proposed` and confirm in `apt policy <binary-pkg>` that the installed version comes from `<ubuntu-release>-proposed/<openstack-release>` on `ubuntu-cloud.archive.canonical.com`. Enabling only the base Ubuntu `-proposed` verifies a package that is not the UCA candidate.
- [ ] Do the final verification with the `-proposed` binaries from the official archive. A PPA or local build result does not replace it. On the test host, enable only release/security/updates and the proposed binaries of the target source. Disable third-party archives and unrelated proposed/backports.
- [ ] If the test itself can make the test host unusable, prepare for that first.
  - For changes that can cut remote access (ssh, PAM, networking, crypto libraries), arm a timer that reverts the change first (for example `systemd-run --on-active=15min <revert command>`). Disarm it only after a new ssh login works. For a reboot test, use a unit that runs at boot.
  - If the bug breaks apt or networking, enable `-proposed` and download the fixed package before reproducing (`apt-get download <pkg>`).
  - In a log posted to the bug, redact the host name, IP address, and ssh key fingerprint of your own machine, and say in the log that it was redacted. Attach the log as a plain attachment, not as a patch.
- [ ] Record the installed source and version with `apt policy` or similar, run the bug's Test Plan as written, and keep the actual result of each step.
- [ ] End the verification report with the two items below. The draft LP verification comment has no log excerpts and follows the short form in [references/templates.md](references/templates.md) (first line + one or two before/after lines + `dpkg -l` output).
  - Log excerpts: quote verbatim, step by step, the lines of the run log that show failure (reproduction before the fix, failures remaining after the fix) and the lines that show success. Attach the log file path and run time to each excerpt.
  - Package state: at the very end of the report, attach the `dpkg -l | grep <related package name>` command per release and environment, with the full actual output from the verification environment. If you compared the old and fixed versions, keep both outputs in the full CLI log.
- [ ] Check autopkgtest results. Classify failures as real regression, flaky test, or infrastructure/dependency problem, and record the retry or analysis evidence in the bug. An unresolved regression blocks the release.
- [ ] Functional verification per release (see "Verification environment" below)
  - For an OpenStack SRU exception target, run deployment and the Tempest smoke test through a supported charm/CI path. If there is upgrade risk, deploy and test with the archive version, upgrade to proposed, and repeat the same tests. Run the per-bug Test Plan separately as well.
- [ ] Write the verification comment on the LP bug. When writing the comment, read "SRU verification comment template" in [references/templates.md](references/templates.md). The steps and results in the comment come only from running that bug's Test Plan
- [ ] Add the verification tag to the LP bug (**word order differs between UA and UCA**). When tagging, read "Verification tag rules" in [references/templates.md](references/templates.md)

### 4. Release and post-release monitoring
- [ ] Check every release gate: all related bugs have a QA comment with the exact version, procedure and result plus the done tag, there is no `block-proposed-*`, there is no new FTBFS and no unresolved autopkgtest regression, 7 days have passed in proposed, the later series released first, and every concern raised has been resolved.
- [ ] Unless there is a specific exception, nothing is published on Friday, Saturday or Sunday. Check the `-updates` migration and the phased percentage.
- [ ] Subscribe to the related bug mail and watch for regressions and phasing errors for at least one week after release. If a regression is confirmed, add `regression-update`, or at the proposed stage `regression-proposed` and the failed verification tag, and work with the SRU team on an exact revert or a follow-up upload.
- [ ] If it is not verified within 90 days in proposed, leave a call for testing. If there is still no response after 15 more days, work with the SRU team on removal and setting the task to `Won't Fix`.
- [ ] Check status and phasing at https://ubuntu.com/project/docs/SRU/reference/status/. For an upload without rights, use a sponsor or patch pilot. For SRU discussion after upload, use the public channels: `#sru:ubuntu.com` or the `ubuntu-release` mailing list.

## Kernel SRU

When submitting a cherry-pick or backport on an Ubuntu kernel Git tree as patch mail to `kernel-team@lists.ubuntu.com`, follow [references/kernel.md](references/kernel.md) instead of this checklist.

## Security update procedure (CVE targets — a different track from a regular SRU)

CVE fixes do not go through the regular SRU workflow above (git-ubuntu MR → `-proposed` → verification → `-updates`). They go through the Ubuntu Security Team path. Source: `SecurityTeam/UpdatePreparation`, `SecurityTeam/UpdateProcedures` and `SecurityTeam/SponsorsQueue` on the old Ubuntu wiki (checked 2026-07-24). The old wiki was reorganised in 2026-08 and these pages are kept at https://github.com/ubuntu/wiki-archives. Check the Ubuntu Security Team's current guidance before starting.

**Scope of responsibility (deciding whether to start)**:
- `main`/`restricted`: handled entirely by the Ubuntu Security Team. The community does not touch them.
- `universe`/`multiverse`: the Security Team only tracks them. **The community prepares the patches for stable releases.** This is the part an outside contributor can actually take on. If the UCT status is `needs-triage` and `Assigned-to:` is empty, nobody is working on it (you can start).

**Four key differences from a regular SRU**:
1. No `ubuntu-sru` ack is needed.
2. The default is not to go through `-proposed`. Only rare cases such as a major version bump go through `-proposed`, and a `-proposed` upload by a Security Team member is accepted immediately without an ack.
3. **No pocket copies**. If it went through `-proposed`, it is not copied to `-updates`/`-security`. The version is bumped with a **no-change rebuild** in the `-security` queue (this prevents dependency problems for users who enable only `-security`).
4. When deciding the version, use the common pre-check above to check all of `release`/`-proposed`/`-updates`/`-security` and the corresponding ESM pockets. It must also be higher than a rejected `-proposed` version.

**Procedure**:
1. **Research**: collect the CVE number, cause, impact, patch and workaround from the CVE database, full-disclosure, the Debian BTS and the upstream VCS. If there is no LP bug, create one and link it with Launchpad's 'Link to CVE'.
2. **Packaging**:
   - Based on the common pre-check result, use the **newest accepted version** of that release in the archive as the base.
   - Minimal change principle. A proper patch plus DEP-3 (if the package has no patch system, record it in the changelog).
   - Version: see the "Security version rules" table below. If a version remains in `-proposed`, leave a "superseded by security update" comment on that LP bug and a line in the changelog saying the proposed changes are not included. Do not use a version lower than the common pre-check result.
   - changelog: distribution `[release]-security`, `(LP: #num)`. Urgency has no functional meaning here (it exists for Debian testing migration). The wiki's UpdatePreparation says `low`, but most actual security uploads in the archive use `medium` (the dch default; measured on nginx/curl/samba in 2026-07). **Both are accepted.**
   - Patch path notation: security team uploads write `debian/patches/<file>` **in full** (measured from security upload changelogs). The `d/p/` abbreviation used in regular SRUs and OpenStack is accepted too. **Both are accepted.**
3. **Testing** (5 required): build in a clean environment / installs / upgrades cleanly / works normally / if a public PoC exists, verify the actual fix. Use pbuilder or sbuild+umt, and test in a VM.
4. **Submission**: follow "Notes for Contributors" in `SecurityTeam/SponsorsQueue`. Attach the debdiff to the LP bug (status Confirmed, Assignee Unassigned), confirm it applies cleanly with `patch -p1`, comment with the tests you ran, and **subscribe the `ubuntu-security-sponsors` team**. Write the "Details" section for the USN only for `main`/`restricted` (not needed for universe). If Debian is not fixed, send the interdiff with `submittodebian`, CC `security@debian.org`, and link the Debian bug with LP's 'Also affects distribution'.
5. **Release**: only **ubuntu-security team members** can publish to the `-security` pocket (through a private Security PPA). On regression, the SRU regression policy applies.

**Security version rules** (separate from the regular SRU table):

| Existing | Security update |
|---|---|
| `2.0-2` | `2.0-2ubuntu0.1` |
| `2.0-2ubuntu2` | `2.0-2ubuntu2.1` |
| `2.0-2ubuntu2.1` | `2.0-2ubuntu2.2` |
| `2.0-2build1` | `2.0-2ubuntu0.1` |
| `2.0` | `2.0ubuntu0.1` |
| `2.0-2` (same in two releases) | `2.0-2ubuntu0.11.10.1` / `2.0-2ubuntu0.12.04.1` |
| `2.0-2ubuntu1` (release + devel) | `2.0-2ubuntu1.1` / `2.0-2ubuntu2` |

- Regression downgrade: use the form `2.3.79really2.3.73`, so that it sorts higher than the version being reverted and lower than the next release. The next release may need a no-change version bump too.
- **ESM (universe on an EOL LTS)**: the esm-apps pocket instead of `-security`, with the `+esmN` version suffix. For details see the ESM part of "Version naming rules (SRU)" in references/packaging-conventions.md. (The base document does not describe ESM — confirm the esm-apps path with the UCT task `esm-apps/<release>_<pkg>`.)

**Changelog template** (urgency `medium` and `low` are both accepted, most measured uploads use `medium`. Patch path `debian/patches/` in full or the `d/p/` abbreviation are both accepted):
```
[package] ([version]) [release]-security; urgency=medium

  * SECURITY UPDATE: [impact description] (LP: #num)
    - debian/patches/xxx.patch: [how it is fixed] in [file], [credit to original author]
    - CVE-YYYY-NNNN
```

## Verification environment

The available deployment method differs by release. **Check charm support first.**

### Choosing the environment

| Release type | Deployment method | Notes |
|-------------|----------|------|
| Jammy (22.04) | Juju charm bundle (`yoga/stable`, `--base ubuntu@22.04`) | Without `--base` it deploys on Focal, so always specify it |
| Noble (24.04) | Juju charm bundle (`latest/edge`, `--base ubuntu@24.04`) | `openstack-origin=distro` is required, mysql-router is `latest/edge` |
| Releases without charm support (interim and so on) | **Package-based all-in-one VM** | No charm support, manual installation needed |
| UCA release | The base Ubuntu plus charm or packages | UCA source configuration needed |

### Notes for Juju charm deployment

1. **Always specify `--base`**: the `yoga/stable` charms deploy on `ubuntu@20.04` by default → for Jammy SRU verification always use `--base ubuntu@22.04`
2. **Noble charm channels**: most stable channels do not support 24.04 → check `latest/edge`, or `squid/stable` (Ceph), and so on
3. **`openstack-origin=distro`**: with `latest/edge` charms on Noble, leaving this unset leads to the wrong release being detected (bobcat, for example)
4. **`mysql-router`**: 8.0/stable does not support the 24.04 subordinate → use `latest/edge`
5. **`manila:remote-manila-plugin`**: use it instead of `manila-plugin` (scope:container) when manila-ganesha is on a separate machine
6. **`ceph-mon expected-osd-count`**: set `expected-osd-count=1` in a single-OSD environment
7. **Ceph pool size**: with a single OSD, `mon_allow_pool_size_one=true` plus `size 1, min_size 1` on each pool
8. **`default-share-backend`**: must be set manually on the manila charm (lowercase: `cephfsnfs1`)
9. **`juju info` is incomplete**: architecture information can be inaccurate → check the Charmhub API or the web directly
10. **MAAS proxy**: `archive.ubuntu.com` -proposed may be unreachable → download the .deb files directly from LP

### Package-based all-in-one deployment (releases without charm support; an example for manila with CephFS NFS)

Components:
1. Base: MariaDB, RabbitMQ, Memcached
2. Keystone
3. Ceph single node (mon + mgr + osd(loop) + mds + CephFS)
4. NFS-Ganesha (RADOS config backend)
5. Manila (API + scheduler + share, CephFS NFS backend)

Key notes:
- The Ceph bootstrap-osd keyring has to be created (`ceph auth get-or-create client.bootstrap-osd`)
- Set `mon_allow_pool_size_one=true` plus pool size 1
- On Questing (25.10) there was a sudo-rs compatibility problem → `update-alternatives --set sudo /usr/bin/sudo.ws`
- On Questing (25.10) some api-paste.ini files were missing → create them manually (keystone, manila, and so on)

### Installing -proposed packages

In a MAAS environment the proxy may block -proposed. Alternatives:

```bash
# Option 1: apt (when the proxy allows it)
echo "deb http://archive.ubuntu.com/ubuntu <release>-proposed main universe" > /etc/apt/sources.list.d/proposed.list
apt-get update
apt-get install -y -t <release>-proposed <binary-pkg> [<binary-pkg> ...]

# UCA: enable the UCA proposed pocket, not the base Ubuntu -proposed
add-apt-repository -y cloud-archive:<openstack-release>-proposed
apt-get update
apt-get install -y <binary-pkg> [<binary-pkg> ...]
apt policy <binary-pkg>   # the source must be <ubuntu-release>-proposed/<openstack-release>

# Option 2: download the .deb directly from LP (when the proxy blocks it)
wget "https://launchpad.net/ubuntu/+archive/primary/+files/<pkg>_<version>_all.deb"
# Drop the epoch (1:) from the version: 1:18.0.1-0ubuntu2.3 → 18.0.1-0ubuntu2.3
dpkg -i *.deb
```

## Test PPA workflow (verification evidence before upload)

Separately from -proposed verification (checklist 3), build evidence for the sponsor and the SRU team with a test PPA before uploading. The convention was confirmed from qemu SRUs (LP#2133188, LP#2131822).

- **One PPA per bug, named `lp<bug number>`** (for example `ppa:<lp-user>/lp2133188`). Create it at https://launchpad.net/~<lp-user>/+activate-ppa (without API credentials the web UI is the only way)
- **The version is the final SRU version plus `~ppaN`** (N goes up on each re-upload): `1:8.2.2+ds-0ubuntu1.12~ppa3`. `~` sorts lower in dpkg ordering, so the real SRU version naturally replaces the PPA version
- **Look at -proposed before choosing the version and base**: if the target series has a pending upload in proposed, not only updates, then (a) take the next free version after it as the SRU version and (b) build the PPA source from the same base as the source you decided to submit. If "Pocket and version pre-check" decided to stack on the pending upload, that -proposed version (`pull-lp-source <pkg> <version>`) is the base. If it decided to keep them apart, the newest approved version is the base
- **The PPA source and the submission must match**: the debdiff or MR to be submitted and the PPA source differ only in the `~ppaN` part of the version. If the patch or the base of the submission changes, upload to the PPA again and verify again
- Source build `debuild -S -d -sa` (a new PPA needs `-sa` to include the orig) → `debsign` → `dput ppa:<lp-user>/lp<bug> *_source.changes` (a PPA upload also runs only after user approval, per "External write boundary")
- **Build on every architecture the package supports**: a new PPA has only some architectures enabled. Under "Change details" of the PPA, enable the Processors that match `Architecture:` in `debian/control`. Even for a bug on one architecture, this is where build regressions on the others are caught
- **Retry a build that failed without a log**: a failure with no build log is a builder problem, not a package problem. Retry it from the build page, and look for a cause only if it keeps happening
- **You do not have to wait for publishing**: once a build has finished, the `.deb` files under "Built files" on the build page can be tested right away. For a slow builder such as riscv64, note that it has not finished and go on
- **Verification is before/after**: in an LXD container of the target series, reproduce the bug with the archive version, then install the PPA version and confirm the fix
- **Share the result as an LP bug comment** — include the PPA link, package version and before/after result. This comment is the evidence for the sponsor upload and for SRU team acceptance (for example the PPA verification comment on LP#2133188)
