# AGENTS.md

## What this is

A formal specification, written in Quint, of how Cosmos SDK validators move through their pod lifecycle in Kubernetes (stop, start, chain halt, image pull, Recreate restart, crash, auto restart). It checks that no sequence of these events can leave two signing instances of one validator running, which would mean double signing and slashing. The repo is one spec file plus a README that GitHub Pages renders with Jekyll. It is a small, finished piece of work; the history has two commits.

## Layout

- `validator_ops.qnt`: the whole spec. Types, state, actions, the `step` relation, invariants, and the `run` tests.
- `README.md`: explanation of the model, invariants and results. Also the GitHub Pages home page.
- `_config.yml`: Jekyll config for GitHub Pages (remote theme).
- `LICENSE`: MIT.

## Commands

Quint must be on the PATH (the README installs it with `npm i -g @informalsystems/quint`; do not install global packages yourself, ask the owner).

```bash
quint typecheck validator_ops.qnt
quint test validator_ops.qnt
quint run --invariant=safety --max-samples=500 --max-steps=30 validator_ops.qnt
```

All three were run with Quint 0.31.0 and passed. The README quotes a larger run (`--max-samples=50000`). Use a small sample count while iterating and the larger one only before saying a change is done. Single invariants can be checked by name, for example `--invariant=no_double_signing`.

There is no build, no lint, no CI and no package manifest.

## Deployment

None beyond GitHub Pages serving the README from the default branch. Nothing here runs against a live system.

## Rules for agents

- Ask before large changes. Explain the problem and the proposed fix first. Keep diffs small.
- The point of this spec is the safety argument. Never weaken, delete or rename an invariant (`no_double_signing`, `valid_pod_count`, `running_means_pod`, `stopped_means_no_pod`, `upgrade_requires_image`, `safety`) to make a check pass. If a check fails, report the counterexample trace instead.
- When you add an action, add it to `step` and add or update a `run` test that exercises it.
- Keep the README tables (states, actions, invariants, tests, results) in sync with the spec. If you change the spec, rerun the commands and update the quoted output only with output you actually got.
- The model encodes the `strategy: Recreate` assumption. Do not model or suggest `RollingUpdate` as safe.
- Run typecheck, test and a simulation before saying a change is done. Say plainly what was not run.
- Commit messages: short, imperative, say what changed.
- Never delete this repository or rewrite published history.
- Do not change `_config.yml` unless that is the task.

## Never commit or publish

- This repository is PUBLIC. Do not add hostnames, IP addresses, usernames, home directory paths, or personal details about the owner. Describe infrastructure generically ("the validator node", "the cluster").
- No secrets of any kind: validator keys, node keys, mnemonics, tokens, `.env` files. Secrets live in a password manager.
- `node_modules/`, `tmp/` and logs are ignored; keep them out.
