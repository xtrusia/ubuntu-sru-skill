---
name: sru
metadata:
  last-verified: "2026-12-01"
description: "Track and manage Ubuntu SRU (Stable Release Update) progress for Ubuntu Archive and UCA packages, plus Ubuntu Security Team CVE update preparation. Use when the user says '/sru', 'SRU status', 'SRU progress', asks which stage an SRU is in or what comes next, asks about Ubuntu/UCA package backporting, or prepares a universe/multiverse CVE security update. Covered package classes and the security track are described in the body."
---

# Ubuntu SRU Tracker

Tracks the SRU process for backporting upstream patches to Ubuntu Archive (UA) and Ubuntu Cloud Archive (UCA) packages. The main targets are OpenStack components (nova, manila, keystone, and so on). LTS core packages that follow the same workflow (ceph, cloud-init, and so on) are covered too.

This file is a checklist to follow in order. Detailed rules, examples and the procedures of other tracks are in `references/`, and each checklist item says when to read which file.

| File | Contents |
|---|---|
| [references/templates.md](references/templates.md) | SRU bug description, verification comment, verification tags |
| [references/packaging-conventions.md](references/packaging-conventions.md) | DEP-3, changelog, version rules, final version check |
| [references/mr-process.md](references/mr-process.md) | OpenStack branch mapping, MR steps, UCA automatic sync |
| [references/package-notes.md](references/package-notes.md) | MRE targets, per-package specifics, useful commands |
| [references/point-release.md](references/point-release.md) | Uploading a whole upstream point release |
| [references/kernel.md](references/kernel.md) | Kernel patch mail |
| [references/security-update.md](references/security-update.md) | CVE security updates (a different track from a regular SRU) |
| [references/verification-env.md](references/verification-env.md) | Verification environment, installing `-proposed` packages |
| [references/test-ppa.md](references/test-ppa.md) | Test PPA workflow before upload |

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

- For the checklist items that say "attach", "write the comment", "add the tag", "push", "create the MR" or "upload", the default is to prepare the draft and the command to run and show them.
  - A "prepare it" or "go ahead" given when the work starts is not approval to publish.
  - A "post it" or "go ahead" given after the user has seen the draft and its target is the approval for that action.
- Approval covers one action. Do not stretch approval for one release or one comment to another release or the next comment.
- Lookups (`rmadison`, `cmadison`, reading Launchpad, queues and reports), fetching source, local builds and tests, and local commits proceed without approval.
- Right before writing to Launchpad, fetch the target bug again and check that its title matches the package and the subject. One wrong digit puts a comment or an attachment on someone else's public bug.
- Do not write numbers (LP bugs, CVEs, commit hashes) into a changelog, a patch header, or a comment from memory. After writing them, compare them against their source with `grep`.
- When changing a bug description, read the current text again right before writing.
  - If it differs from the text you read when drafting, someone edited it in between. Do not overwrite it; merge that change into the draft and show the draft again.
  - After writing, read it back and check that it is what you intended. The `+activity` page of the bug shows who changed what and when.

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
- UCA follows the same order as UA but in a different archive.
  - The upload goes to the `<openstack series>-staging` PPA and cloud archive admins move it staging → proposed → updates.
  - The verification tag word order also differs (references/templates.md, "Verification tag rules").
- When giving guidance, state "current stage / evidence (a link or command output) / next stage and owner / blocker" briefly. For numbers that change over time, such as queue size or days remaining, use only values looked up at that moment and attach the source and lookup time.
- If any Release gate item is missing, that item is the blocker. Example: verification is done but 7 days have not passed, so say "waiting on aging, releasable after YYYY-MM-DD".
- When giving guidance on someone else's SRU, do not guess who already owns a stage (sponsor assignment, who verifies). Check bug activity and the queues.

## SRU Process Checklist

### 0. Before you start
- [ ] Confirm the SRU basics.
  - Fix a real user's problem.
  - Keep the change minimal.
  - Leave the reasoning and test evidence in public documents.
- [ ] Read the bug description and all comments. `https://bugs.launchpad.net/bugs/<number>/+text` returns the description, tasks, tags, and comments as one page of text.
- [ ] Keep every related Launchpad bug public.
  - Do not reference a private bug in the changelog.
  - If the source package name changed, add the correct source task with `Also affects distribution/package`.
- [ ] The SRU driver and the sponsor subscribe to the related bugs. The driver owns preparation, verification and regression follow-up to the end. The sponsor supervises the work of a contributor without upload rights.
- [ ] Before uploading, read the official [package-specific notes](https://ubuntu.com/project/docs/SRU/reference/package-specific/) and [special SRU types](https://ubuntu.com/project/docs/SRU/reference/special/).
  - If a package note names an interest team, send them the test plan and results. Regression reports must be resolved.
  - For an ESM upload, subscribe `~ubuntu-esm`.
  - For a staged upload, record `block-proposed-<series>` and the reason, then verify right after accept.
  - For a NEW source or binary, get approval from both an Archive Admin and an SRU reviewer.
- [ ] Create the Launchpad SRU bug. The official section names are **Impact / Test Plan / Where problems could occur**.
  - When writing the description, read "SRU bug description template" in [references/templates.md](references/templates.md), copy the `[Impact]/[Test Plan]/[Where problems could occur]/[Other Info]` skeleton and fill it in.
  - For a new SRU bug, use the current standard "Where problems could occur" instead of "Regression Potential".
  - When reading an existing LP bug, accept the legacy "Regression Potential" as a section with the same purpose.
  - Reference: https://documentation.ubuntu.com/project/SRU/reference/bug-template/

### Identifying target releases

Include every affected supported release and every supported release after it. The list of supported releases changes over time, so check it again at the time of work. Detailed criteria: https://ubuntu.com/project/docs/SRU/reference/requirements/

- [ ] Check which releases are supported.
  - Ubuntu: `ubuntu-distro-info --supported` (it includes devel) and `ubuntu-distro-info --devel` (package `distro-info`). Check EOL dates at https://ubuntu.com/about/release-cycle
  - UCA: it does not show up in those commands. Check support status at https://ubuntu.com/about/release-cycle?product=openstack
  - **New OpenStack and Ubuntu releases are added over time.** The branch mapping table (references/mr-process.md) and the UCA distribution table (references/packaging-conventions.md) keep growing too, so re-check the current list of supported releases at the time of work.
- [ ] Check where the package is published with `rmadison <pkg>` (UA) and `cmadison <pkg>` (UCA).
  - **cmadison output runs from the newest UCA at the top to the oldest at the bottom. Do not read only part of it.** Focal-based UCA (Victoria/Wallaby/Xena/Yoga) can still be supported, so read to the end.
- [ ] Include or leave out releases by kind.
  - **Include interim (non-LTS) releases that have not reached EOL.** An interim release has 9 months of support; check which ones are supported at the time of work.
  - The development (unreleased) release is not an SRU target. Handle it with a normal upload.
  - The devel task should be `Fix Released` in principle. If the devel archive is not open yet, keep the upload ready and record the plan and readiness in the bug. Final Freeze by itself is not a general exemption from this requirement.
- [ ] Check the exceptions for leaving out a release.
  - When two later interim releases are supported at the same time, fixing only the newest one is allowed.
  - To exclude a release for resource reasons, document the reason publicly, set that task to `Won't Fix`, and get approval from an SRU team member.

### Choosing OpenStack UA/UCA targets

When an OpenStack package is published in both UA and UCA, the UA and UCA packages are separate deliverables. The support status of the corresponding Ubuntu base release decides the preparation order and upload path, not whether the UCA package can be skipped.

- [ ] If the corresponding UA base release is supported, build the UA package first, and if a matching UCA distribution exists, build the UCA package separately too.
- [ ] If the corresponding UA base release is EOL, build the UCA package directly on the matching UCA distribution. Do not use the EOL of the original interim UA as a reason to leave out UCA.
- [ ] Do not look only at the selected newest UCA series. Put the Jammy UCA Zed, Antelope, Bobcat and Caracal (Z/A/B/C) packages on the candidate list too, where that source package is published.
  - Whether to actually build a series that is EOL in the public support table is decided by asking the user (or the sponsor).
  - Exclude a series where the patch is already included or the package is not published, and record the reason.
- [ ] If the devel series does not carry the patch yet, it has to land in devel before the UA/UCA SRU uploads.
  - Ask an Ubuntu OpenStack core dev to put it in devel first.
  - Find the devel series with `ubuntu-distro-info --devel` (for example Tenacious 27.04).
  - Check whether devel has it from the devel line of `rmadison <source-pkg>` and that version's changelog.

### Pocket and version pre-check (UA and UCA)

Before creating a patch file or changelog, check the publishing state and version ordering of the target source package. Do not look only at `-proposed`, and do not use only the release pocket as the baseline.

- [ ] In the target distribution, check all of `release`, `-updates`, `-security` and `-proposed` that the archive provides. For ESM and UCA, include the corresponding pockets and distributions of that archive.
  - UA: check each suite with the full output of `rmadison <source-pkg>` and, where needed, `rmadison <source-pkg> -s <suite>`.
  - UCA: check the full output of `cmadison <source-pkg>`. If the pending or publishing state in UCA is not clear from the output, check Launchpad publishing history.
  - Read `cmadison` output from the newest UCA distribution to the oldest, to the end. Do not skip a supported distribution in the middle.
- [ ] Record the newest published version in each pocket.
  - If `-proposed` has a pending or rejected upload, check its version and changelog.
  - Choose a new version higher than the already published versions and any candidate left in proposed.
- [ ] Base the patch on the newest accepted source for the target release. If `-proposed` has a newer upload, review its patches and changelog, then decide whether to include it in the new change or keep it separate.
- [ ] Decide the version of the top `UNRELEASED` stanza.
  - If it has not been published in any pocket, use its version as the candidate.
  - If the same version is already published in another pocket, do not merge the existing released stanza with the new change. Add a separate stanza with the next version.
  - For the distribution of an OpenStack MR, follow the "Writing the changelog" rules in [references/mr-process.md](references/mr-process.md).
- [ ] Use a `[ Name ]` contributor header only when merging changes from several contributors into one stanza. In a single-contributor stanza, leave the header out and write the items directly.
- [ ] When keeping an existing released stanza and adding a new contributor's change as a separate top stanza, decide the contributor grouping of each stanza independently. Do not add a `[ Name ]` header based only on the author name in the trailer.

### 1. UA (Ubuntu Archive) patch — repeat per release
- [ ] `pull-lp-source <source-pkg> <release>`
- [ ] Check whether the patch is already included.
- [ ] Check whether the package is under an **MRE (Microrelease Exception)**.
  - When you need the MRE target list, per-package specifics such as UCA inheritance, or the Useful Commands collection, read [references/package-notes.md](references/package-notes.md).
  - For an MRE package, consider uploading the whole upstream point release with `uscan`/`dch` instead of individual cherry-picks.
  - When you do, read [references/point-release.md](references/point-release.md) (tracker bug, gap check, versions, branch layout, Test Plan, upload order).
- [ ] Download the upstream patch (`git format-patch`, or from Gerrit).
- [ ] Add the patch with `quilt import <patch>`.
- [ ] Add or check the DEP-3 header (Origin, Bug-Ubuntu, and so on). When writing it, read "DEP-3 header convention" in [references/packaging-conventions.md](references/packaging-conventions.md).
- [ ] Check with `quilt pop -a && quilt push -a` that the whole series applies without fuzz.
  - Look at both the new patch and the existing ones.
  - `dpkg-source` errors out on a patch that needs fuzz (`man dpkg-source`). `quilt refresh` a patch that reports fuzz and say in the changelog that it was refreshed.
- [ ] Update the changelog with `dch -i`.
  - When writing the changelog and version string, read "Changelog convention" and "Version naming rules (SRU)" in [references/packaging-conventions.md](references/packaging-conventions.md).
  - A regular SRU raises only the Y of `ubuntuX.Y` (for example `-0ubuntu2` → `-0ubuntu2.1`).
  - Insert `YY.MM` when the same base version exists in several releases or when bringing a new upstream version (for example `-0ubuntu0.24.04.1`). If the current version already has `YY.MM`, raise only the last number.
  - Merging `UNRELEASED` stanzas and choosing the version follow the result of "Pocket and version pre-check" above.
  - Put in the correct target release, a change description users can understand, and the public LP bug reference. Do not mix in unrelated changes.
- [ ] Build the source package. The method depends on the environment.
  - Build-deps installed: `debuild -S -d`
  - Build-deps not installed (for example `openstack-pkg-tools` or `dh-apache2` missing, so `rules clean` fails): `dpkg-buildpackage -S -uc -us -nc -d`. `-nc` skips clean and `-d` ignores build-deps.
- [ ] Test build with `sbuild` or `pbuilder`. **A rebuild in a clean environment is required** before a sponsor upload.
  - Include `dh_auto_test` and do not use `nocheck`.
  - On FAIL, stop signing and uploading.
  - On failure, build the original archive version in the same environment too, to tell an existing FTBFS from a regression caused by the patch.
- [ ] Run `lintian -I --pedantic <dsc>` on the new `.dsc` and on the old one and compare.
  - Fix only errors and warnings that are new.
  - Do not fix ones that the old version already has in an SRU; only report them (minimal change).
  - After the build, compare the binaries the same way.
- [ ] Generate the debdiff: `debdiff old.dsc new.dsc > lpXXXXXXX_RELEASE.debdiff`
  - This skill uses the file name `lpNNN_RELEASE.debdiff`. **There is no official convention for debdiff file names**, so authors also use `RELEASE-lpNNN.debdiff`, `lpNNN-RELEASE.debdiff`, `RELEASE.debdiff`, and others.
  - After generating all debdiffs, verify version ordering by following "Final verification" in [references/packaging-conventions.md](references/packaging-conventions.md).
- [ ] Review the debdiff and the source `.changes`.
  - Only the intended patch is included.
  - `Launchpad-Bugs-Fixed` lists every public LP bug.
  - A source build stacked on top of a `-proposed` upload uses `-v<archive-version>` so that the earlier changelog entries are in `.changes` too.
- [ ] Review it yourself against what an SRU reviewer checks in the queue. The items below are the ones the steps above do not cover.
  - It does not depend on another SRU that has to be released together with it. If it does, state the relation and the release order in the bug.
  - No new binary package appears in `debian/control`. If one does, follow the NEW procedure in step 0 (approval from an Archive Admin and an SRU reviewer).
  - Translatable strings do not change. If they must, state that and the reason in the bug.
  - If the fix involves the kernel, the Test Plan includes both the GA kernel and the HWE kernel.
  - If an earlier update of the same package is halted with errors on [phased-updates](https://phased-updates.ubuntu.com/), state in the bug whether this upload addresses those errors.
- [ ] Attach the debdiff to the LP bug.
- [ ] Decide how to submit.
  - For a package with a `~ubuntu-openstack-dev` team repository, create the Launchpad MR. When creating an MR, read [references/mr-process.md](references/mr-process.md) (branch mapping, MR steps, gbp/lpci repository structure).
  - Other packages go in as either an attached debdiff or a git-ubuntu MP.
- [ ] Build in a test PPA and share the verification result as an LP bug comment. For the procedure, read [references/test-ppa.md](references/test-ppa.md).
- [ ] Upload or request sponsorship (for the later stages, see "SRU flow and stage guidance" above).
  - With a debdiff, subscribe `ubuntu-sponsors` to one related bug.
  - With a generic git-ubuntu MP, set the reviewer to `ubuntu-sponsors` and link the LP bug.
  - Team repositories such as `~ubuntu-openstack-dev` follow the team reviewer rule in [references/mr-process.md](references/mr-process.md).
  - If you uploaded directly, set the LP task to `In Progress`.
  - If you find a defect while it is in the unapproved queue, ask the SRU team to reject it. The version of a rejected upload can be reused.
  - Official procedure: https://ubuntu.com/project/docs/contributors/uploading/request-an-upload/ and https://ubuntu.com/project/docs/SRU/howto/standard/

### 2. UCA (Ubuntu Cloud Archive) patch — repeat per release
- [ ] Repeat this section for each UCA target decided in "Choosing OpenStack UA/UCA targets" above. If the corresponding UA base is supported, prepare the UA package first, then the UCA package.
- [ ] Confirm the git target branch, the changelog distribution and the archive pocket/path as three different values. Read the mapping in [references/mr-process.md](references/mr-process.md). For example, the git target of Caracal is `stable/2024.1` and the Jammy UCA changelog distribution is `jammy-caracal`.
- [ ] Check the current UCA source version and distribution with `cmadison` and apply the UCA version rules in [references/packaging-conventions.md](references/packaging-conventions.md). Do not copy the UA changelog stanza as is, distribution included.
- [ ] Decide the UCA version from the state of the corresponding UA.
  - If the corresponding UA SRU is published in a supported release, raise the UA component and keep `~cloud0` (for example Noble/Caracal `4.6.0-0ubuntu2.1~cloud0`).
  - If the corresponding UA is EOL, keep the existing UA component and raise the cloud suffix (for example Zed, Antelope, Bobcat `~cloud0` → `~cloud1`).
- [ ] Fetch the source of the current UCA version with `dget <.dsc URL>`. For the URL format see "Useful Commands" in [references/package-notes.md](references/package-notes.md).
- [ ] Then follow the same process as UA.
- [ ] For the archive upload, use the UCA-specific changelog distribution (for example `jammy-zed`, `jammy-antelope`, `jammy-bobcat`, `jammy-caracal`, `noble-dalmatian`).
- [ ] Create a Launchpad MR for UCA as well. If it shares a git target branch with a UA deliverable (for example `stable/2024.1` for Noble and Jammy-Caracal), first decide whether one MR covers both or the personal branches are split, following the "Push to a personal branch" rule in [references/mr-process.md](references/mr-process.md).

### 3. Verification
- [ ] Confirm the build succeeded in the -proposed pocket (UA: `rmadison <binary-pkg> -s <release>-proposed`).
  - For UCA, look at the UCA proposed pocket, not UA `-proposed`. The candidate version (`~cloudN`) must be on the row of the `cmadison <source-pkg>` output whose third column is `<openstack-release>-proposed` (for example `caracal-proposed | jammy-proposed`).
  - On a UCA test host, enable that pocket with `sudo add-apt-repository cloud-archive:<openstack-release>-proposed`. Confirm in `apt policy <binary-pkg>` that the installed version comes from `<ubuntu-release>-proposed/<openstack-release>` on `ubuntu-cloud.archive.canonical.com`. Enabling only the base Ubuntu `-proposed` verifies a package that is not the UCA candidate.
- [ ] Do the final verification with the `-proposed` binaries from the official archive.
  - A PPA or local build result does not replace it.
  - On the test host, enable only release/security/updates and the proposed binaries of the target source.
  - Disable third-party archives and unrelated proposed/backports.
- [ ] If the test itself can make the test host unusable, prepare for that first.
  - For changes that can cut remote access (ssh, PAM, networking, crypto libraries), arm a timer that reverts the change first (for example `systemd-run --on-active=15min <revert command>`). Disarm it only after a new ssh login works. For a reboot test, use a unit that runs at boot.
  - If the bug breaks apt or networking, enable `-proposed` and download the fixed package before reproducing (`apt-get download <pkg>`).
  - In a log posted to the bug, redact the host name, IP address, and ssh key fingerprint of your own machine, and say in the log that it was redacted. Attach the log as a plain attachment, not as a patch.
- [ ] Record the installed source and version with `apt policy` or similar, run the bug's Test Plan as written, and keep the actual result of each step.
- [ ] End the verification report with the two items below. The draft LP verification comment has no log excerpts and follows the short form in [references/templates.md](references/templates.md) (first line + one or two before/after lines + `dpkg -l` output).
  - Log excerpts: quote verbatim, step by step, the lines of the run log that show failure (reproduction before the fix, failures remaining after the fix) and the lines that show success. Attach the log file path and run time to each excerpt.
  - Package state: at the very end of the report, attach the `dpkg -l | grep <related package name>` command per release and environment, with the full actual output from the verification environment. If you compared the old and fixed versions, keep both outputs in the full CLI log.
- [ ] Check autopkgtest results.
  - Classify failures as real regression, flaky test, or infrastructure/dependency problem.
  - Record the retry or analysis evidence in the bug.
  - An unresolved regression blocks the release.
- [ ] Do functional verification per release. Read [references/verification-env.md](references/verification-env.md) to choose the environment.
  - For an OpenStack SRU exception target, run deployment and the Tempest smoke test through a supported charm/CI path.
  - If there is upgrade risk, deploy and test with the archive version, upgrade to proposed, and repeat the same tests.
  - Run the per-bug Test Plan separately as well.
- [ ] Write the verification comment on the LP bug. When writing it, read "SRU verification comment template" in [references/templates.md](references/templates.md). The steps and results in the comment come only from running that bug's Test Plan.
- [ ] Add the verification tag to the LP bug (**word order differs between UA and UCA**). When tagging, read "Verification tag rules" in [references/templates.md](references/templates.md).

### 4. Release and post-release monitoring
- [ ] Check every release gate.
  - All related bugs have a QA comment with the exact version, procedure and result plus the done tag.
  - There is no `block-proposed-*`.
  - There is no new FTBFS and no unresolved autopkgtest regression.
  - 7 days have passed in proposed.
  - The later series released first.
  - Every concern raised has been resolved.
- [ ] Unless there is a specific exception, nothing is published on Friday, Saturday or Sunday. Check the `-updates` migration and the phased percentage.
- [ ] Subscribe to the related bug mail and watch for regressions and phasing errors for at least one week after release.
  - If a regression is confirmed, add `regression-update`. At the proposed stage, add `regression-proposed` and the failed verification tag.
  - Work with the SRU team on an exact revert or a follow-up upload.
- [ ] If it is not verified within 90 days in proposed, leave a call for testing. If there is still no response after 15 more days, work with the SRU team on removal and setting the task to `Won't Fix`.
- [ ] Check status and phasing at https://ubuntu.com/project/docs/SRU/reference/status/.
  - For an upload without rights, use a sponsor or patch pilot.
  - For SRU discussion after upload, use the public channels: `#sru:ubuntu.com` or the `ubuntu-release` mailing list.

## Kernel SRU

When submitting a cherry-pick or backport on an Ubuntu kernel Git tree as patch mail to `kernel-team@lists.ubuntu.com`, follow [references/kernel.md](references/kernel.md) instead of this checklist.

## Security update (CVE targets)

CVE fixes do not go through the regular SRU workflow; they go through the Ubuntu Security Team path. For deciding whether to start, the differences from a regular SRU, the procedure, the version rules and the changelog template, read [references/security-update.md](references/security-update.md).
