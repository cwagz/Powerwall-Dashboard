# AGENTS.md

Fork-only notes for agents in Chad's fork ([cwagz/Powerwall-Dashboard](https://github.com/cwagz/Powerwall-Dashboard)). This file stays on the fork.

## Purpose

Work here is meant to land upstream in [jasonacox/Powerwall-Dashboard](https://github.com/jasonacox/Powerwall-Dashboard). Upstream style and contribution norms win. The repo has no CONTRIBUTING file. Follow these instead of copying them:

* [README](https://github.com/jasonacox/Powerwall-Dashboard/blob/main/README.md#support) (Support): how to contribute. Design or UX changes start as an issue.
* Upstream [AGENTS.md](https://github.com/jasonacox/Powerwall-Dashboard/blob/main/AGENTS.md): design, compatibility, scripts, the release process, and secrets.
* [Pull request template](https://github.com/jasonacox/Powerwall-Dashboard/blob/main/.github/PULL_REQUEST_TEMPLATE.md).

Match that style. Examples: single-file shell tools, Bash 3.2-clean scripts, host `python3`, a `## Unreleased` note in `RELEASE.md` with no `VERSION` bump, and optional tools kept out of `setup.sh`, `upgrade.sh`, and `verify.sh`.

## This file and upstream branches

Start an upstream pull request from the latest `jasonacox/Powerwall-Dashboard` `main`. Add an `upstream` remote; this fork's `origin` may be stale. That branch must never include `AGENTS.md`.

## Principles

Simplicity, Security, Safety, Reliability, Accuracy, and Efficiency (tokens and code).

Tie-break: Safety and Security, then Accuracy and Reliability, then Simplicity and Efficiency. If a request conflicts with a principle, put a "Rule concern" at the top of the PR naming the rule, the principle, and the better option, and do only the unquestioned parts.

## Lean by default

Use the simplest change that fixes the root cause. Subtract before adding. If two fixes fail, question the premise. Use standard tools first. Comment only to record a non-obvious why.

## Verify what ships

Check every CLI flag, API path, and config key against the docs or source for the version this repo pins (for example the Grafana image in `powerwall.yml`) and cite that source in the PR. Do not assume ports, http or https, or paths. List assumptions under Risks.

## Tests

Test real logic only, with synthetic data or real sample output in a temp folder. Do not test documentation wording. Do not put test files in `tools/`. CI checks live under `.github/`.

## Pull requests

One small PR at a time (about 300 lines, or explain why it is larger). Chad reviews and merges. Never push to `main` or merge. Rebase before opening. Stop once the PR is open: do not watch CI or push fixes. Chad reviews CI first. Use a fresh agent per job. Reuse an agent only to fix its own open PR.

PR description: plain-English summary, Risks, branch name, check-then-apply commands, and expected results.

## Privacy and secrets

Never commit passwords, tokens, keys, or local files (`tools/tesla-history/tesla-history.auth`, `tools/pvoutput/pvoutput.env`, or any real env file such as `tools/dashboard-import/dashboard-import.env`, `grafana.env`, and `pypowerwall.env`). No real site data, IPs, hostnames, or serials in code, docs, or screenshots. Never put a secret on a command line or print one.
