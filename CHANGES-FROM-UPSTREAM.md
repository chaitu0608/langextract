# Changes from upstream

This repository is a copy of **[google/langextract](https://github.com/google/langextract)**, taken at upstream commit [`e086340b154a`](https://github.com/google/langextract/commit/e086340b154a7f377946f6ca1679b518a588b15a) (2026-12-01). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **133 files are identical to upstream**.

## Modified (3)

| File | Change |
|---|---|
| `.github/CODEOWNERS` | Replaced: the upstream code owners do not maintain this copy. |
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (5)

| File | Purpose |
|---|---|
| `.claude/skills/langextract/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (21)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/ISSUE_TEMPLATE` | 3 |
| `.github/PULL_REQUEST_TEMPLATE` | 1 |
| `.github/scripts` | 5 |
| `.github/workflows` | 12 |

## Verify it yourself

```bash
git clone https://github.com/google/langextract.git upstream && git -C upstream checkout e086340b154a7f377946f6ca1679b518a588b15a
diff -rq --exclude=.git upstream .
```
