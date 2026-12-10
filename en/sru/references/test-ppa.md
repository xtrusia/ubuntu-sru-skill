# Test PPA workflow (verification evidence before upload)

Separately from the -proposed verification in checklist 3 of [SKILL.md](../SKILL.md), build evidence for the sponsor and the SRU team with a test PPA before uploading. The convention was confirmed from qemu SRUs (LP#2133188, LP#2131822).

## PPA and version

- **One PPA per bug, named `lp<bug number>`** (for example `ppa:<lp-user>/lp2133188`).
  - Create it at https://launchpad.net/~<lp-user>/+activate-ppa (without API credentials the web UI is the only way)
- **The version is the final SRU version plus `~ppaN`**, and N goes up on each re-upload (for example `1:8.2.2+ds-0ubuntu1.12~ppa3`). `~` sorts lower in dpkg ordering, so the real SRU version naturally replaces the PPA version.
- **Look at -proposed before choosing the version and base.** If the target series has a pending upload in proposed, not only updates:
  - Take the next free version after it as the SRU version.
  - Build the PPA source from the same base as the source you decided to submit. If "Pocket and version pre-check" in SKILL.md decided to stack on the pending upload, that -proposed version (`pull-lp-source <pkg> <version>`) is the base. If it decided to keep them apart, the newest approved version is the base.
- **The PPA source and the submission must match.** The debdiff or MR to be submitted and the PPA source differ only in the `~ppaN` part of the version. If the patch or the base of the submission changes, upload to the PPA again and verify again.

## Build

- Source build `debuild -S -d -sa` → `debsign` → `dput ppa:<lp-user>/lp<bug> *_source.changes`
  - A new PPA needs `-sa` to include the orig.
  - A PPA upload also runs only after user approval, per "External write boundary" in SKILL.md.
- **Build on every architecture the package supports.** A new PPA has only some architectures enabled. Under "Change details" of the PPA, enable the Processors that match `Architecture:` in `debian/control`. Even for a bug on one architecture, this is where build regressions on the others are caught.
- **Retry a build that failed without a log.** A failure with no build log is a builder problem, not a package problem. Retry it from the build page, and look for a cause only if it keeps happening.
- **You do not have to wait for publishing.** Once a build has finished, the `.deb` files under "Built files" on the build page can be tested right away. For a slow builder such as riscv64, note that it has not finished and go on.

## Verification and sharing

- **Verification is before/after.** In an LXD container of the target series, reproduce the bug with the archive version, then install the PPA version and confirm the fix.
- **Share the result as an LP bug comment.** Include the PPA link, package version and before/after result. This comment is the evidence for the sponsor upload and for SRU team acceptance (for example the PPA verification comment on LP#2133188).
