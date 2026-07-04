---
name: greenfield
description: Use when the user asks to run Greenfield, reverse engineer an existing codebase/app/binary/runtime into clean behavioral specs, sanitize Greenfield workspaces, or prepare clean-room reimplementation specs with provenance.
---

# Greenfield

Greenfield extracts behavioral specifications from existing software. It analyzes
all available evidence, writes source-backed raw specs, then sanitizes those
specs so an implementation team can rebuild the behavior without inheriting the
original structure.

## Routing

- For a fresh analysis, read `references/commands/analyze.md`.
- For sanitizing an existing workspace, read `references/commands/sanitize.md`.
- For source-heavy analysis, read `references/methodology/source-analysis.md`.
- For runtime or UI analysis, read `references/methodology/runtime-observation.md`
  and `references/methodology/visual-exploration.md`.
- For binary-only targets, read `references/methodology/binary-analysis.md`.
- For output writing rules, read
  `references/methodology/behavioral-spec-writing.md`,
  `references/methodology/spec-sanitization.md`, and
  `references/methodology/provenance-methodology.md`.
- For audits, read `references/methodology/second-pass-review.md`,
  `references/methodology/source-completeness.md`, and
  `references/methodology/fidelity-validation.md`.

Load only the references needed for the current phase.

## Codex Adaptation

The original Greenfield repo is a Claude Code plugin. In Codex:

- Treat Claude slash commands as procedures described by the command reference
  files. Parse the user's path and flags manually.
- Treat Claude worker prompts as role prompts. If the user explicitly authorizes
  subagents or asks for a full Greenfield run, dispatch Codex subagents for
  independent Greenfield roles; otherwise run the work sequentially in the main
  thread or ask before starting a multi-agent phase.
- Replace Claude `Read`, `Glob`, `Grep`, `Write`, `Edit`, and `Bash` tools with
  Codex filesystem and shell tools.
- Replace Claude `WebFetch`/`WebSearch` with Codex web browsing when current
  public documentation, community evidence, SDK metadata, or release data is
  needed.
- Use Computer Use for Windows desktop targets or other GUI-only software when
  no source code is available and the user authorizes UI driving.
- Keep the analysis workspace under the user-provided workspace path. Initialize
  it as a Git repo when starting fresh and commit each completed phase when
  practical.

## Output Contract

A complete Greenfield workspace uses this shape:

```text
workspace/
  public/      # public docs, SDK, ecosystem, community, contracts
  raw/         # source/runtime/binary/test/git evidence and raw specs
  output/      # sanitized specs for implementers
  provenance/  # citations, logs, and audit trail
```

Raw specs may contain source-derived provenance. `output/` must not contain
implementation contamination: no source paths, line numbers, internal function
names, minified identifiers, internal module boundaries, CSS classes, telemetry
event names, or app-owned database schema details. Preserve true external
contracts such as CLI flags, environment variables, API fields, file formats,
protocol constants, and third-party schema details.

## Completion Gate

Do not call a Greenfield run complete until:

- every approved intelligence source has been analyzed or explicitly marked
  unavailable/excluded;
- raw behavioral claims have provenance citations;
- test vectors and acceptance criteria exist for critical behavior;
- sanitized output, if requested, passes contamination review;
- fidelity review confirms critical raw behavior was not lost in sanitization;
- the final response names the workspace path and any skipped sources or failed
  gates.
