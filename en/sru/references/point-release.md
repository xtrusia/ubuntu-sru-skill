# OpenStack upstream point release SRU

Use this procedure when an OpenStack package gets a whole upstream stable point release instead of cherry-picked patches. The basis is the [OpenStack exception](https://ubuntu.com/project/docs/SRU/reference/exception-OpenStack-Updates/) in the SRU documentation; read it again when the work starts. Use [packaging-conventions.md](packaging-conventions.md) for version rules, [mr-process.md](mr-process.md) for the branch mapping and MR steps, and [templates.md](templates.md) for the description skeleton and verification tags. Uploads, Launchpad writes, and pushes follow the "External write boundary" in `SKILL.md`.

## 1. Scope and tracker bug

- Pick the targets from the supported UA releases and UCA distributions that carry the package. The mapping table in mr-process.md tells which OpenStack series each target is. The user decides the scope.
- Updating only one series can make a fix disappear on upgrade. If a fix in the new point release of a lower series is missing from the archive version of a higher series, widen the scope or fill the gap as in section 3.
- Create one tracker bug. Find the previous tracker of that package and match its title (for example `[SRU] <Project> stable point releases`, or `[SRU] <series> stable point releases` when several packages of one series are bundled). Open a task for each UA release and for each series of the `cloud-archive` project.
- First look for a stale tracker of the same package, other open SRUs, and open MRs. If there are any, coordinate as in section 8.
- Use the skeleton in templates.md for the description and put the following in it.
  - `[Impact]`: per target, the new upstream version, the previous version, and the number of upstream commits in that range.
  - `[Test Plan]`: section 7.
  - `[Where problems could occur]`: list each behaviour change in the range (defaults, config options, API responses, DB migrations, driver behaviour). Do not shorten it to "bug fixes only".
  - `[Other Info]`: patches dropped and kept, fixes added on top because the tarball lacks them, the upload order, and the result of the rehearsal with test PPAs before upload.
- The user decides whether other bugs fixed by the point release are closed with `(LP: #N)` in the changelog. A bug named in the changelog gets a verification request when the upload enters `-proposed`, so the default is to leave out bugs you cannot verify yourself (such as drivers that need a specific storage array) and close only the tracker.

## 2. Upstream version and range per series

- Find the latest tag of each series with `git ls-remote --tags https://opendev.org/openstack/<project>` or at `https://releases.openstack.org/<series>/`. If a `<series>-eom` or `<series>-eol` tag exists, numbered releases of that series have ended and the last numbered tag is the final point release.
- Commits that landed on `stable/<series>` or `unmaintained/<series>` after the last tag are in no release. If they are needed, handle them as "Fixes added on top" in section 3.
- Fetch the tarball and its signature with `uscan`. The OpenStack release signing key changes every cycle ("Cryptographic Signatures" at `https://releases.openstack.org/`). If signature verification fails, check the key fingerprint of that series on that page and replace `debian/upstream/signing-key.asc`. Do not turn verification off.
- Check that `debian/watch` matches only the major version of that series. If it matches more, `uscan` fetches the tarball of the next series.
- Read the range in the upstream repository. `<old>` is the upstream version now published for the target, `<new>` is the tag to upload.

```bash
git log --oneline <old>..<new> | wc -l                          # number of commits
git log --format='%h %s' <old>..<new>                           # read it, looking for behaviour changes
git diff --stat <old>..<new> -- '*migrations*' '*alembic*'      # DB migrations
git diff <old>..<new> -- requirements.txt                       # dependency lower bounds
```

- If a lower bound in `requirements.txt` went up, check that the archive of the target release has that version and match `(>= X)` in `debian/control`.
- If the range has a DB migration, put it in `[Where problems could occur]` and in the upgrade step of the Test Plan.

## 3. Gap check

- **Carried patches**: for each patch in `debian/patches/series`, check whether the new tarball contains it. If it does, drop it (`d/p/<name>.patch: Drop, included in release.`); if not, keep and refresh it. Keep Ubuntu-only patches that fix only tests or packaging.
- **Published source versus git**: for each target, fetch the currently published source with `pull-lp-source` or `dget` and compare `debian/` with the git branch. A UCA source can carry a patch that is in no branch of the team git. If there is a difference, ask the user whether to include it.
- **Upgrade path**: check that a fix in the current package of one series is also in the new version of the series one step above. Fixes that upstream did not backport to that series show up here.
- **Fixes added on top**: a fix that is not in the tag and is added on top of the point release is a normal SRU patch. Write the DEP-3 header, and say in `[Other Info]` what was added and why. If the unit tests of the original use a helper that the series does not have, a variant that changes only the tests may be needed; say in the patch header that it was changed.
- **Security fixes**: do not add a CVE fix that is not in the tag on your own. Security updates take a different path, so tell the user and get a decision.
- **Pending uploads**: look for uploads in `-proposed` that are not released yet, and uploads that are only in `<series>-staging` and have not moved to UCA `-proposed`. The new changelog includes those entries, and the source build uses `-v<version>` based on the published version.

## 4. Version

- UA: `<new upstream>-0ubuntu1` if no other Ubuntu release carries that upstream version, and `<new upstream>-0ubuntu0.YY.MM.1` if a newer release or devel carries or will carry the same upstream version. Both forms are in use (in noble, cinder `2:24.2.0-0ubuntu1` and neutron `2:24.2.2-0ubuntu0.24.04.1`). Check in the changelog which form the previous point release upload of that package used, and match it.
- UCA: a UCA distribution that carries the same series as a UA release appends `~cloud0` to that UA version. For a series that exists only in UCA, look at the form of the current version with `cmadison` and apply the UCA rules in packaging-conventions.md.
- If the devel release carries the same series, upload to devel first as a normal upload. The version in the stable release must be lower than the version in devel.
- After all target versions are decided, check the order with "Final verification" in packaging-conventions.md.

## 5. Branches and commits

The `~ubuntu-openstack-dev` team repositories use the gbp three-branch layout (mr-process.md). Look at the previous point release on that branch with `git log` and match its commit structure. The structure used in recent point releases is as follows.

1. The commits that `gbp import-orig --pristine-tar <tarball>` creates: `New upstream version <ver>` on the upstream branch, the merge `Update upstream source from tag '<tag>'` into the stable branch, and the commit on the pristine-tar branch.
2. One commit per change: adding or dropping a patch (the patch file and its `series` line are one commit), `d/control`, `d/watch`, `d/upstream/signing-key.asc`, `d/gbp.conf`. These commits do not touch the changelog.
3. One last commit writes the whole changelog entry. Its message is `releasing package <source> version <full version>`.

- Step 3 uses the target distribution when the person who prepared it also uploads it. For an MR that a sponsor will upload, follow the `UNRELEASED` rule in mr-process.md; the sponsor adds the `releasing package` commit.
- When UA and UCA share one branch (for example `stable/2024.1` for Noble and Jammy-Caracal), the branch carries the UA release and the UCA source is made from that branch at upload time.
- If a `stable/<series>` branch that the team repository does not have yet is needed, agree with the team first.
- Push to a personal repository (`~<lp-user>/ubuntu/+source/<source>`) and open MPs against the team repository, one for each of the stable, upstream, and pristine-tar branches, all linked to the tracker bug. Open the MPs before the upload; they are usually merged after `-proposed` acceptance.
- Recreating a signed commit changes its hash. Do not recreate commits after pushing.

## 6. Builds and test PPAs

- Build each target in a clean environment without `nocheck`, and record the `Ran N tests` number from the build log per target. If N is 0, treat it as a failure even when the build passes. When a dependency of the test runner is broken, no test runs and the build still passes.
- Put a time limit on the build in case a unit test hangs. If a rerun passes, record the name of the test that hung and the fact that it was rerun.
- If lpci (`.launchpad.yaml`) fails, first check whether the current head of the team branch fails in the same job. If it does, record it as an existing failure; if not, look for the cause in the new change.
- Create a separate test PPA for each group with different dependencies. For UA that is one based on `-updates` and one based on `-proposed`, for UCA one per series, and a UCA PPA depends on `ppa:ubuntu-cloud-archive/<series>-staging`. Versions uploaded to a PPA get `~ppaN` so that they stay lower than the real upload version.
- When the PPA builds finish, run autopkgtest against that PPA.
- For each target, make a debdiff against the currently published version and check that the `debian/` changes are only the intended ones. The upstream part of the diff must equal the range in section 2.

## 7. Test Plan

The exception document asks for four things. Tempest smoke passes completely in a deployment made after `-proposed` acceptance; where there is upgrade risk, deploy with the archive version, test, upgrade to `-proposed`, and test again; also test explicitly any specific test case written in the SRU bugs; and do not set verification tags before the result summary is attached to the bug.

Agree on the deployment method with the sponsor or the SRU team beforehand. The default in the document is a charm deployment. There is a precedent of deploying on a single VM with [regress-stack](https://github.com/canonical/regress-stack), running smoke, and attaching that result (LP: #2097425). Check in the README of that repository which components regress-stack supports, and use a charm deployment for packages it does not support.

Steps of the single-VM method (repeat per target):

1. Create a VM of the target release (the precedent used 8 CPUs, 16 GiB, 60 GiB). For a UCA target, enable only the `-updates` pocket of that series. Do not enable `-proposed` yet.
2. Fetch regress-stack, pin a commit, and follow the README to install packages and run `setup` and `test`. This is the baseline before the upgrade.
3. Create data that must survive the upgrade. For block storage, write data to a volume, record its checksum, then create a snapshot and a backup.
4. Enable `-proposed` and upgrade the target package to the exact version. Run the DB sync (`<service>-manage db sync`), restart the services, then record `apt policy`, `dpkg -l`, and the service state.
5. Run smoke again, compare the checksum of the data from step 3, and create and delete a new resource.
6. Attach the summary and logs to the bug, together with the autopkgtest results of the test PPAs.

Expected results and traps:

- The `Ran:` number is not 0 and no test of the package fails. List failures of other components separately, and tell their cause by whether the baseline before the upgrade fails the same way.
- Do not trust only the exit code of the runner. It can end with 0 when tests fail or when no test ran, so read the summary line.
- Catch repository errors as failures with `apt-get update --error-on=any`. If one repository drops out silently, you test a different version.
- The tempest of the base release may not work with the libraries in UCA. Limit a workaround that uses a newer tempest to the Tempest run and say so in the description.
- A service that the deployment tool does not configure (for example the backup service) must be configured by hand before step 3 can be tested.
- Driver changes that need specific hardware cannot be tested this way. Say in `[Where problems could occur]` that they were covered only by unit tests.
- Before uploading, rehearse the same procedure with the test PPA in place of `-proposed`, and say in `[Other Info]` that it was a rehearsal and what the result was. Do the real verification again after `-proposed` acceptance.

## 8. Upload order and coordination

- The order is devel first, then from the higher series down to the lower ones. If a lower series goes out first, there is a window in which an upgrade lands on a higher series without the fix.
- A middle series can stall (a UCA series near the end of its support can become `Won't Fix`). Look at the task status and the recent upload history of that series first, and plan so that a lower series can still go ahead based on the next higher series if one stalls.
- If someone else's SRU for the same package is waiting in `-proposed` or in an MR, tell that person and the sponsor. Bundle into one upload or agree on an order; each bug is verified by its own owner. When bundled, the changelog carries those entries and bug numbers.
- Do not write to other people's bugs and trackers before the user decides.

## 9. Checks before upload

- [ ] Tarball signature verified per target, `debian/watch` and the signing key checked
- [ ] Keep or drop decision and its basis per patch, `debian/` differences between the published source and git settled
- [ ] `requirements.txt` lower bounds match `debian/control`, DB migrations in the range checked
- [ ] User decisions on fixes missing from higher series, commits after the tag, and CVE fixes
- [ ] Builds pass without `nocheck`, `Ran N tests` recorded per target
- [ ] Test PPA builds and autopkgtest pass, debdiff reviewed per target
- [ ] Version order verified (lower than devel, UCA `~cloud` lower than UA, higher than pending uploads)
- [ ] The four sections of the description match the actual range, rehearsal result of the Test Plan attached
- [ ] Pending uploads and other people's SRUs coordinated, upload order fixed
