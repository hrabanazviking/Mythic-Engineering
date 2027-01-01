# Sága's repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals from read-only daily repository reviews. These are suggested improvements, not accepted implementation plans, observed incidents, or tests already performed. Historical pins are provided where available; omitted pins were not recorded in the staged section. A short list or no qualifying proposal reflects review and evidence limits.

## 2026-12-16

Head `069bcaf0c5136c95aadc298478f445f78a2c8026`; read: publish workflow, Cursor manifest, PLATFORMS index.

1. Generate publish-skill.yml's matrix from a checked versioned package catalog; remove list drift; assert all package.json directories resolve.
2. Generate PLATFORMS.md index from that catalog; align discovery and publishing; check rendered count.
3. Add pre-release npm pack --dry-run for cursor-skill; catch missed .cursor rules; inspect packed file listing.
4. Validate package release version consistency before publishing; prevent half-published mismatches; fixture with one different version.
5. Add nonpublishing workflow on pull requests for package manifests; detect regressions before release; malformed manifest fixture.
6. Validate each manifest repository.directory against actual scope; repair install navigation; fixture moved directory.
7. Add a release summary reporting package success/failure and names; surface partial matrix runs; simulate one failed item.
8. Use registry version existence checks in release workflow before publish; safe reruns and explicit already-published state; stub registry outcomes.
9. Verify runtime adapter's expected installation path against cursor-skill files; avoid successful package install with no active rules; local installation fixture.
10. Across adapter packages check that license metadata matches distributed license/notice files; preserve redistribution context; compare packed artifact against expected inventory.

## 2026-12-17

1. PLATFORMS.md: generate a compatibility filter keyed by runtime capabilities instead of assuming equivalent skill behavior; verify an unsupported runtime appears as unsupported.
2. README architecture layers: add a machine-readable traceability map between named invariants and their verification methods; reject dangling example IDs in a docs check.
3. PLATFORMS.md: test links to externally hosted skill bundles against immutable release refs; a moved main branch should not change resolved content.

## 2026-12-18

1. PLATFORMS.md installation shapes: give each shape a small clean-install walkthrough with an expected completion marker; review all markers against documented outputs.
2. PLATFORMS.md composability: use stable bundle identifiers in examples and test that renaming the display title does not change the cross-reference.
3. PLATFORMS.md publishing: introduce a manifest receipt template for new packages; check example includes provenance and packaging shape.

## 2026-12-19

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. PLATFORMS.md: Connect installation-shape examples to package revision metadata so readers can reproduce a particular recipe; compare index version against each release.
2. PLATFORMS.md: Add a platform-declared list of composable versus exclusive entrypoints; test that each composability example matches those declarations.
3. README.md: Add a minimal change walkthrough showing when each role's artifact becomes required; trace the smallest example against the documented sequence.

## 2026-12-20

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. `PLATFORMS.md` Choosing an Installation Shape: give each shape a portable uninstall verification step, so a trial installation is reversible; check a fictional install/remove transcript restores the original asset list.
2. `PLATFORMS.md` Publishing: separate fields that identify a published package from the labels readers see; compare two releases whose display text differs but whose identifiers remain stable.

## 2026-12-21

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. `PLATFORMS.md` Composability Notes: provide a collision-resolution matrix for installing two packages that both supply a project instruction surface; walk through a mock composition and ensure neither author's guidance is silently overwritten.
2. `PLATFORMS.md` All Platforms: give platform rows stable adapter identifiers independently of section titles, so renamed headings do not break external references; check a renamed fixture maintains the old target.
3. `PLATFORMS.md` Choosing an Installation Shape: show one real distinction between a personal reusable install and a project-scoped install in the onboarding matrix; verify a novice can tell which will affect another project.

## 2026-12-22

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. In the Five Great Trials, make the Hallucinated Path exercise require a symbol declaration, call site and dependency version as three separate witnesses; have learners diagnose a fictitious installed-but-incompatible function instead of relying on an explanation alone.
2. In the Toolkit, distinguish a dependency inventory from the resolved version record using an example of two valid installations of the same package manifest; verify the example reproduces a specific release.
3. In the Forgotten Lore section, add a maintenance exercise for an obsolete architectural decision: preserve the superseded decision with a pointer rather than letting contradicting instructions remain equally authoritative; check a returning reader selects the current decision.

## 2026-12-23

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. In the Architect and Cartographer invocations include an explicit distinction between a dependency drawn from current implementation and one proposed in an architecture plan; compare two fictional maps where a planned edge is not implemented yet.
2. In the Auditor prompt add a requirement to state what evidence a reviewer could not access, alongside contradicted claims; evaluate a mocked review with a missing test log to ensure absence is not reported as failure.
3. In the Forge Worker invocation include a small patch acceptance contract listing permitted files and a condition requiring a revised plan when edits escape that set; use a toy two-module change to check escalation occurs instead of silent scope growth.

## 2026-12-24

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. PLATFORMS.md All Platforms: give each package row a validation scope field (syntax only, install tested or runtime tested), making a supported adapter claim independent of an install artifact; test that a row with no evidence renders unverified.
2. PLATFORMS.md Choosing an Installation Shape: include a simple migration receipt for moving a skill from a shared install to project-local integration, documenting command ownership across the transition; compare a mocked before/after inventory for duplicate entrypoints.
3. README architecture-first operating model: add a compact example of an abandoned slice whose partial implementation and decision record are retained but no acceptance claim is made, supporting honest project history; test a mock project timeline can render abandoned distinctly from completed.

## 2026-12-25

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. practical_mythic_engineering_step_by_step.md The Six Mythic Roles: provide example output envelopes that identify the role, input artifact revision and scope of claim without conflating the six roles; lint sample handoff records for a producer role and an evidence scope.
2. practical_mythic_engineering_step_by_step.md Sacred Setup: add acceptance criteria for an intentionally empty prototype repository distinct from an implementation-complete check, avoiding treating documentation scaffolding as delivered software; compare two synthetic project states.
3. practical_mythic_engineering_step_by_step.md Daily Devotional Practice: define a small resumable review receipt that marks a checkpoint's observed evidence versus a proposed next step, allowing interrupted work to resume without inventing a completed slice; inspect an invented stopped-session record.

## 2026-12-26

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. practical_mythic_engineering_step_by_step.md 10 Core Principles: provide a compact mapping of each principle to observable review evidence separately from optional process advice, allowing teams to assess adherence without requiring a specific workflow; check a fictional small feature against that mapping.
2. practical_mythic_engineering_step_by_step.md Core Idea in Practice: add a worked example with two possible domain owners and how stronger evidence decides between them, making ownership discussion actionable; assess an invented shared formatting feature with two alternative owners.
3. practical_mythic_engineering_step_by_step.md Reality outranks theory: specify how to amend a documented claim when newly observed evidence contradicts it while retaining earlier rationale as superseded history; verify a synthetic before/after decision entry shows both temporal states.

## 2026-12-27

Default branch `main` at [`069bcaf0c513`](https://github.com/hrabanazviking/Mythic-Engineering/tree/069bcaf0c5136c95aadc298478f445f78a2c8026); active.

1. PLATFORMS.md All Platforms: add a source-format validator taxonomy distinguishing Markdown, frontmatter, and YAML configuration checks, so package checks can be selected without guessing from platform name; validate example rows against their documented formats.
2. PLATFORMS.md All Platforms: maintain a capability field for development-time versus reusable runtime instruction loading, making it easier to discover platforms with project instructions but no independent slash invocation; check two representative table rows with different loading mechanisms.
3. PLATFORMS.md navigation: add a separate compact checklist of platform-specific package locations to compare the documented table against the tree on each release, flagging missing package manifests without executing installer code; check a mock manifest inventory missing one expected file.

## 2026-12-28

Default branch `main` at [`913864c35339`](https://github.com/hrabanazviking/Mythic-Engineering/tree/913864c35339daf164b5c5260e5cb23d512130b5); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: documentation/skills; pinned actual text reviewed.

1. PLATFORMS.md Publishing: include a static release-manifest verification checklist that matches actual package revision, destination and declared version before upload, avoiding confusing a local source edit with a published skill; validate two fictional release artifacts.
2. PLATFORMS.md Composability Notes: document deterministic conflict resolution for shared versus project-level instruction files and a visible ambiguity diagnostic when equally scoped skills conflict; evaluate fictional conflicting and non-conflicting instructions.

Limitations: Read-only pinned source and cumulative proposal comparison; proposals only; no tests run.

## 2026-12-29

Default branch `main` at [`2b5468f563bc`](https://github.com/hrabanazviking/Mythic-Engineering/tree/2b5468f563bc765904e905d88754cdb70fee5df1); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Non-code methodology: practical_mythic_engineering_step_by_step.md.

1. practical_mythic_engineering_step_by_step.md MD Protocol in Full Depth: add a distinction between historical evidence and currently valid acceptance gates when a dependency changes; check a fictional old passing test with a newly changed interface.
2. practical_mythic_engineering_step_by_step.md Advanced Play: Scaling and Edge Cases: illustrate one intentionally serialized dependency and one independently parallel task, with a shared-input consistency check; inspect a two-worker dependency example.
3. practical_mythic_engineering_step_by_step.md Hands-On Techniques: include a decision record for preserving a known-good behavior while replacing an internal implementation, using independent input/output acceptance checks; verify a toy API migration.

Limitations: Static source review only; no tests executed or code changed.


## 2026-12-30

Default branch `main` at [`b56968d29175`](https://github.com/hrabanazviking/Mythic-Engineering/tree/b56968d291750680e800d25fa263c2596c1db2c2); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned static review: .github/workflows/publish-skill.yml, aider-skill/package.json; cumulative SAGA_IDEAS.md reviewed.

1. **.github/workflows/publish-skill.yml publish matrix** — Add a pre-publication pack-content verification step with declared required file set and no registry writes.
   - Payoff: An incomplete skill package fails before release upload.
   - Check: Mock package inventory missing CONVENTIONS.md.
2. **.github/workflows/publish-skill.yml release published workflow** — Record per-package publication outcome and distinguish already-published exact version from other rejected uploads.
   - Payoff: Operators can assess partially published matrix without guessing.
   - Check: Fixture already-published matching version, new successful version and rejected upload.
3. **aider-skill/package.json publishConfig/files** — Add a package-content manifest check that confirms intended entry points and excludes unrelated project documents.
   - Payoff: Release payload matches declared skill package boundaries.
   - Check: Compare synthetic npm pack manifest against allowlist.

Coverage note: Release tooling and package metadata only; no publish or tests performed.



## 2026-12-31

Default branch `main` at [`4a362585fdff`](https://github.com/hrabanazviking/Mythic-Engineering/tree/4a362585fdff5e96054351ea5ac8834bf1f3069a); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **.github/workflows/publish-skill.yml release workflow** — Add separate dry-run workflow with no package write permission
   - Payoff: Maintainers can check release preparation without publishing
   - Check: Verify synthetic dry-run event never reaches publish
2. **.github/workflows/publish-skill.yml matrix** — Pin explicit supported build tool version and record it in job summary
   - Payoff: Helps reproduce package assembly across runner updates
   - Check: Compare recorded node/npm versions on two mocked runs
3. **aider-skill/package.json repository.directory** — Cross-check package metadata directory against publishing matrix item
   - Payoff: Prevents copied metadata pointing to unrelated skill
   - Check: Use matching and intentionally mismatched package fixtures
4. **.github/workflows/publish-skill.yml strategy** — Provide an aggregate job receipt summarizing selected package count and incomplete matrix jobs rather than treating any one success as release success
   - Payoff: Operator can distinguish complete from partial matrix publication
   - Check: Mock one failed job among successful jobs

Coverage note: 4 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`277d36dbe58a`](https://github.com/hrabanazviking/Mythic-Engineering/tree/277d36dbe58ad4083a0d0c7db2861208715de4ca); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **PLATFORMS.md Publishing / .github/workflows/publish-skill.yml** — Package release tag consistency: Add a preflight checking an explicitly documented release-version policy against package versions, allowing intentional package-specific versions by manifest.
   - Payoff: Makes source tag and package version relationships explicit.
   - Check: Offline tag/manifest matching and approved unequal versions..
2. **PLATFORMS.md All Platforms** — Adapter compatibility update checklist: Record native rule-format revision separately from package release version.
   - Payoff: Maintainers know when syntax compatibility changes without methodology changes.
   - Check: Two fictional versions with same format and changed content..
3. **.github/workflows/publish-skill.yml setup-node** — Dependency acquisition receipt: Record package registry target and scope in non-secret build receipt with source revision.
   - Payoff: Makes artifact provenance easier to audit.
   - Check: Mock different registry/scope metadata, no publish..

Coverage note: 3 qualifying public proposals; bounded sample, no code changes or tests executed.
