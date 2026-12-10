# Security update procedure (CVE targets — a different track from a regular SRU)

CVE fixes do not go through the regular SRU workflow in [SKILL.md](../SKILL.md) (git-ubuntu MR → `-proposed` → verification → `-updates`). They go through the Ubuntu Security Team path. Check the Ubuntu Security Team's current guidance before starting.

Source: `SecurityTeam/UpdatePreparation`, `SecurityTeam/UpdateProcedures` and `SecurityTeam/SponsorsQueue` on the old Ubuntu wiki (checked 2026-07-24). The old wiki was reorganised in 2026-08 and these pages are kept at https://github.com/ubuntu/wiki-archives.

## Scope of responsibility (deciding whether to start)

- `main`/`restricted`: handled entirely by the Ubuntu Security Team. The community does not touch them.
- `universe`/`multiverse`: the Security Team only tracks them. **The community prepares the patches for stable releases.** This is the part an outside contributor can actually take on.
  - If the UCT status is `needs-triage` and `Assigned-to:` is empty, nobody is working on it (you can start).

## Four key differences from a regular SRU

1. No `ubuntu-sru` ack is needed.
2. The default is not to go through `-proposed`.
   - Only rare cases such as a major version bump go through `-proposed`.
   - A `-proposed` upload by a Security Team member is accepted immediately without an ack.
3. **No pocket copies**. If it went through `-proposed`, it is not copied to `-updates`/`-security`. The version is bumped with a **no-change rebuild** in the `-security` queue. This prevents dependency problems for users who enable only `-security`.
4. Decide the version with "Pocket and version pre-check" in [SKILL.md](../SKILL.md). Check all of `release`/`-proposed`/`-updates`/`-security` and the corresponding ESM pockets, and choose a version higher than a rejected `-proposed` version too.

## Procedure

1. **Research**
   - Collect the CVE number, cause, impact, patch and workaround from the CVE database, full-disclosure, the Debian BTS and the upstream VCS.
   - If there is no LP bug, create one and link it with Launchpad's 'Link to CVE'.
2. **Packaging**
   - Base: from the pre-check result, use the **newest accepted version** of that release in the archive.
   - Minimal change principle. Use a proper patch plus DEP-3 (if the package has no patch system, record it in the changelog).
   - Version: follow the "Security version rules" table below, and do not use a version lower than the pre-check result.
   - If a version remains in `-proposed`, leave a "superseded by security update" comment on that LP bug, and put a line in the changelog saying the proposed changes are not included.
   - changelog: distribution `[release]-security`, `(LP: #num)`.
   - Urgency: `low` and `medium` are **both accepted**. Urgency has no functional meaning here (it exists for Debian testing migration). The wiki's UpdatePreparation says `low`, but most actual security uploads in the archive use `medium` (the dch default; measured on nginx/curl/samba in 2026-07).
   - Patch path notation: `debian/patches/<file>` in full and the `d/p/` abbreviation are **both accepted**. Security team uploads write the full path (measured from security upload changelogs); regular SRUs and OpenStack use the abbreviation.
3. **Testing** (5 required)
   - Build in a clean environment
   - Installs
   - Upgrades cleanly
   - Works normally
   - If a public PoC exists, verify the actual fix
   - Build with pbuilder or sbuild+umt, and test in a VM.
4. **Submission**: follow "Notes for Contributors" in `SecurityTeam/SponsorsQueue`.
   - Attach the debdiff to the LP bug (status Confirmed, Assignee Unassigned).
   - Confirm it applies cleanly with `patch -p1`.
   - Comment with the tests you ran.
   - **Subscribe the `ubuntu-security-sponsors` team.**
   - Write the "Details" section for the USN only for `main`/`restricted` (not needed for universe).
   - If Debian is not fixed, send the interdiff with `submittodebian` and CC `security@debian.org`. Link the Debian bug with LP's 'Also affects distribution'.
5. **Release**: only **ubuntu-security team members** can publish to the `-security` pocket (through a private Security PPA). On regression, the SRU regression policy applies.

## Security version rules

Separate from the regular SRU table.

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
- **ESM (universe on an EOL LTS)**: use the esm-apps pocket instead of `-security`, with the `+esmN` version suffix. For details see the ESM part of "Version naming rules (SRU)" in [packaging-conventions.md](packaging-conventions.md). The source documents above do not describe ESM, so confirm the esm-apps path with the UCT task `esm-apps/<release>_<pkg>`.

## Changelog template

Urgency `medium` and `low` are both accepted; most measured uploads use `medium`. Patch path `debian/patches/` in full and the `d/p/` abbreviation are both accepted.

```
[package] ([version]) [release]-security; urgency=medium

  * SECURITY UPDATE: [impact description] (LP: #num)
    - debian/patches/xxx.patch: [how it is fixed] in [file], [credit to original author]
    - CVE-YYYY-NNNN
```
