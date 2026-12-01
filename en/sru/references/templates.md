## SRU bug description template

The template to paste into the LP bug description. **The LP description does not render Markdown** → use bracket headers such as `[Impact]` instead of `##`, and put commands and code in 4-space indentation (a ``` fence shows up literally, so do not use it). Section names follow the "Create the Launchpad SRU bug" rule in the checklist — a new bug uses `[Where problems could occur]` (not the legacy `[Regression Potential]`) and `[Test Plan]` (not the legacy `[Test Case]`). Official source: https://documentation.ubuntu.com/project/SRU/reference/bug-template/

```
[Impact]

<One paragraph on the affected releases and scenario — include the failure symptom and error message>

<Root cause. When quoting the problem code or configuration, use 4-space indentation>

<Evidence of scale: number of duplicates, affected users, releases and versions where it reproduces>

[Test Plan]

<Run per release — compare behaviour before and after the patch>

Before the patch (reproduce the bug):

    <reproduction commands>

Expected (buggy) result:

    <failure output>

After the patch (confirm the fix):

    <verification commands — after installing the package with the patch>

Expected (fixed) result:

 * <success criterion 1>
 * <success criterion 2>

[Where problems could occur]

 * <regression scenario 1 — in parentheses, which test covers it>
 * <regression scenario 2>

[Other Info]

 * Proposed versions: <series>: <version> (per release)
 * devel is a normal upload, not an SRU — it satisfies "fix in devel first"
 * Excluded releases and the reason (EOL date, ESM/legacy, and so on)
 * Forwarded to Debian/upstream: <MR/BTS URL> (the delta goes away at the next sync)
```

Writing principles:
- **Semantic line breaks**: write prose one sentence per line — no fixed-column wrapping. Command and code blocks (4-space indentation) are the exception and stay as in the original.
- `[Impact]` states the real user's story and "what breaks and why" in a way that can be checked. Base it on the error message, the reproduction conditions and the actual scale of impact, and do not use subjective words such as "severe".
- `[Test Plan]` gives the Before/After **commands plus expected output** in full, so that someone seeing the SRU and the package for the first time can run it as written. Include a smoke test of the normal usage path, side-effect checks such as preserving admin files, and risk mitigation checks.
- When several source packages together complete one user story, run the end-to-end Test Plan with all of them in proposed.
- The final Test Plan uses the `-proposed` binaries from the official archive and does not depend on a PPA, a local build or a third-party archive.
- Do not write `None` for `[Where problems could occur]`. Describe what symptom the user would see if the change is wrong, the conditions under which that symptom appears, and the tests that prevent or detect each possibility. Do not substitute sentences such as "the change is narrow" or "it is safe" for the risk description.
- `[Other Info]` is optional — target version table, upstream/Debian forward links, reasons for exclusions.
- Keep it short. Do not overstate `[Impact]`. Keep `[Test Plan]` short and built around real commands and expected output instead of explanation. In `[Where problems could occur]` list only the few real regression paths. Do not put information that is not needed for the decision in `[Other Info]`. Use the length and density of SRU descriptions the user has posted before as the baseline.
- When updating an existing bug description, do not overwrite the original. Put the new SRU text on top and move the existing content as is into an `[Original Description]` section below.
- Actually run the Test Plan you prepared, and if a command or output is wrong, fix the text before posting.

## SRU verification comment template

The default for an LP verification comment is to keep it short. The form below was distilled from verification comments on real SRU bugs.

```
I verified it for <Series> as Test Plan.

before upgrading (<old version>), <one line of bug symptom>.
after upgrading from -proposed (<proposed version>), <one line of the fixed result>.

$ dpkg -l | grep <package>
<actual dpkg -l output from the verification environment>
```

- The first line has the shape `I verified it for <Series> as Test Plan.` (for UCA, put the OpenStack series name in place of `<Series>`; real examples: `I have verified it for Jammy.` and, for UCA, `Also verified for Caracal.` in LP #2130459).
- Write only one or two before/after lines for the result. Leave out tables, bulleted lists of numbers, an environment section, and tag notices such as `Marking verification-done-...`. Change the tag separately from the comment.
- The last part is the raw output of `dpkg -l | grep <package>`.
- If you could not run the Test Plan as written and confirmed it another way, add only that fact and the steps, briefly (a real example: comment #27 of LP #2126923 states that the reported symptom did not reproduce reliably and changes the Test Plan to steps that check the behaviour change directly).
- Numbers and log excerpts go only in the report to the user, not in the LP comment.

A skeleton for when the Test Plan asks for step-by-step results and the comment has to be long. Take the steps and results from that bug's Test Plan:

```
I verified <source package> for <RELEASE_NAME>.

<How it was deployed — charm, packages, and so on>

== Test environment ==
<Ubuntu version>
<Components the Test Plan needs, with versions>
Enabled archives: release, security, updates, and only the affected source from proposed
Third-party archives and unrelated proposed/backports: disabled

== Pre-proposed (<current package version>) ==
- <Test Plan step>: <actual result — the bug symptom, the error message verbatim>
- <Test Plan step>: <actual result>

== Post-proposed (<proposed package version>) ==
- <the same Test Plan step>: <actual result — the fix confirmed>
- <side-effect or regression check step>: <actual result>

== Packages ==
<apt policy <binary-package> output — must show the exact installed version and the <release>-proposed source>
<dpkg -l | grep <package> output>
```

## Verification tag rules (word order differs between UA and UCA)

A full survey of 12 real SRU bugs found a consistent rule with **zero exceptions**:

| Target | Tag form | Examples |
|------|----------|------|
| **UA** (Ubuntu release name) | `verification-done-<release>` / `verification-needed-<release>` | `verification-done-noble`, `verification-done-resolute` |
| **UCA** (OpenStack codename) | `verification-<ucarelease>-done` / `verification-<ucarelease>-needed` | `verification-caracal-done`, `verification-epoxy-done` |

When one bug has both a UA task and a UCA task, **both word orders coexist** (it is not the author being random). Evidence: LP #2126923, #2097539, #2095364, and others.
