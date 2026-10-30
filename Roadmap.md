# Roadmap: what is left

This page lists what is not yet done. The source of truth is
[`docs/roadmap.md`](https://github.com/marshallguillory86/maintainability-agent/blob/main/docs/roadmap.md)
in the repository, which also records what has shipped and why; where the two
disagree, the repository file is right.

The audit is finished for the job it claims: sixteen languages parsed, the
rubric calibrated against 201 open-source repositories, a stable report
contract. Nothing below makes it do a different job.

## Next

- **Scoring the developer's own pipeline results.** Since 4.4.0 a repository
  can declare SARIF files its own build writes (Roslyn, Roslynator and the
  like), and they close the concepts they cover. Whether those findings should
  also *score* is the next decision, and it is not taken
  ([Decision 17](https://github.com/marshallguillory86/maintainability-agent/blob/main/docs/decisions.md#decision-17-the-developers-own-analyzers-are-read-from-their-pipeline)).
- **Two more languages, paused.** Scala (completes the JVM beside Java and
  Kotlin) and PowerShell (the Windows and enterprise side). Language support is
  paused until the maintainer decides otherwise; each would ship as its own
  minor release with its own scanner, a documented list of what it misses, and
  tests that pin them.
- **Test-honesty follow-ups** (after Ken Pugh's AlignThree Spectables, 5.1.0):
  unknown-type checks on `.spectable` files, which wait on a published list of
  Spectables' built-in types, and computed-expectation checks in languages
  other than Python.
- **Maintenance, automated.** The pinned analyzer pool, the calibration's age
  and the supported Python versions are each watched by a weekly job that opens
  an issue when a person is needed. None of it is feature work.

## Then

Named and wanted, not scheduled:

- **More analyzer adapters:** Semgrep, pytest/coverage and SonarQube export,
  each keeping its provenance.
- **Semantic policy beyond TypeScript** ([ADR 003](https://github.com/marshallguillory86/maintainability-agent/blob/main/docs/adr-003-deterministic-semantic-policy.md)):
  the TypeScript increment ships; other languages, and any hard gate, wait on
  measured precision.
- **Economic context beyond scenarios** ([ADR 004](https://github.com/marshallguillory86/maintainability-agent/blob/main/docs/adr-004-economic-context.md)):
  labelled scenarios ship; anything that predicts cost needs a study first.
- **More detectors:** docstring and signature drift, tests asserting private
  names, single-use abstractions, speculative generality, stale generated
  comments. Each scores only once given weight in the rubric.
- **Delivery to GitLab and Azure DevOps.** The GitHub Action, PR comments and
  trend reporting already ship.
- **Per-repository rubric overrides:** refused as things stand. Any override
  would have to label its output a house variant, so it cannot be compared to a
  standard score.

## Not scheduled: claims without warrant

A family of checks for code whose claims about itself are false: a citation
that names nothing, a comment claiming a mechanism the code lacks, a test that
defends nothing, a name that lies, configuration that cannot fire. Every
specimen is real and from this repository. None is scheduled, because their
precision cannot be measured on the one tree that has already been scrubbed of
them; building any of them needs a labelled outside corpus and a frozen
acceptance bar first.

## Distant future

- **Cross-repository transformation comparison.** Comparing one codemod across
  many repositories' histories. The hard part is proving a fleet shares one
  instrument; the first step is exporting a history.
- **Adversarial-properties detection** ([ADR 014](https://github.com/marshallguillory86/maintainability-agent/blob/main/docs/adr-014-absence-as-evidence.md)):
  code that reads an absent, empty or failed measurement as a pass.
  Exploitability classes belong to `secure-code-agent`. Non-gating, and nothing
  is built until a precision bar frozen in advance is met.

## Studies that would earn a claim

- **Outcome tuning:** whether a score predicts the following year's fix churn
  on held-out repositories.
- **Economic-impact validation** against held-out task effort.
- **Fix breadth, done properly:** the current result is exploratory.
- **Bounded-prompt effectiveness:** the pre-registered experiment was
  inconclusive; a better-powered design would settle it.

## Non-goals

Replacing SonarQube, Semgrep, Qlty, Code Climate, ESLint, Ruff, Radon or
language-native tools. Rewriting repositories automatically. Sending code to an
LLM by default. Treating maintainability as purely numeric. Claiming to detect
AI-written code.
