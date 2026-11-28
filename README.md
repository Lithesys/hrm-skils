# HRM Skills

A small library of Codex skills for HRM workflows. Each skill is kept in its own folder under `.agents/skills/`.

## Included

- `$mnt-scan-cv` — read-only Manatal job discovery, candidate sourcing, duplicate checks, CV retrieval, and evidence-based screening.

## Use in Codex

Clone this repository and open its root folder as a Codex workspace. Codex discovers project skills from `.agents/skills/`; invoke this one with `$mnt-scan-cv [Job ID or Job Title]` or select it from the `/skills` picker.

To add this skill to another project, copy `.agents/skills/mnt-scan-cv/` into that project's `.agents/skills/mnt-scan-cv/` directory.

## Sync across machines

Clone this repository on each machine. Run `git pull` in the clone to receive updates. The `mnt-scan-cv` skill is self-contained in `.agents/skills/mnt-scan-cv/`.

The skill stops at a read-only screening report and does not modify ATS records or contact candidates.
