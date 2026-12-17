# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

LxEBSbackups is a collection of Bash scripts that create, expire, and restore EBS volume snapshots for Linux EC2 instances. `SnapByCgroup.sh` snapshots the volumes that share a "Consistency Group" tag, and it can freeze filesystems first. `MaintSnaps.sh` deletes the instance's automatic snapshots that are older than the retention period. `RestoreByName.sh` creates volumes from snapshots.

This is a scripts repository. It has no build, no package, and no tests. Administrators clone it onto the instance to back up and run the scripts from cron, as the README describes. `Extras/` holds Python scripts, Lambda handlers, and JSON templates for bulk snapshot and expiry (see `Extras/README_BulkSnap.md` and `Extras/README_BulkExpire.md`) and `Extras/Reconstitute.py` (see `Extras/README_Reconstitute.md`).

### What not to run

The scripts call the AWS CLI and change real resources. Do not run them on an instance or with AWS credentials:

- `SnapByCgroup.sh` creates and tags snapshots and can freeze filesystems.
- `MaintSnaps.sh` deletes snapshots.
- `RestoreByName.sh` creates volumes from snapshots.
- `TagByDevNode.sh` and `AutoTag.sh` tag EBS volumes.
- `Extras/BulkSnap.py`, `Extras/BulkExpire.py`, and `Extras/Reconstitute.py`.

Several scripts also read the EC2 instance metadata service (`commonVars.env` does this when sourced). A person runs and tests all of these on a real instance. List that as a step for a person in your final report.

### Checks you can run

- `make lint`, the tardigrade-ci lint targets.
- `make help` lists the other targets.

### Files

- `Makefile` — only includes `.tardigrade-ci`; there are no repository-specific targets
- `commonVars.env` — shared variables (log directory, default retention in `DEFRETAIN`) that the scripts source
- `README_*.md` — one document per script, plus `README_dependencies.md` and `README_AWSpermissions.md`
- `Extras/` — the bulk snapshot, bulk expiry, and reconstitute tools, with their JSON templates and READMEs
- `Extras/Test/` — contains only a `.gitignore` that ignores everything else in the directory
- `.pydocstyle` — set so that no Python file matches

### Testing

There are no tests. Run `make lint`, which includes shellcheck on the scripts.

### CI/CD

- `.github/workflows/lint.yml` ("Run lint and static analysis checks") runs on every pull request. It calls the reusable `lint.yml` in `plus3it/actions-workflows`, pinned by commit SHA, and cancels an earlier run for the same branch.
- `.mergify.yml` approves and merges Dependabot pull requests.
- `.github/dependabot.yml` updates `github-actions` and `docker` (the `Dockerfile` pin) weekly.

### Releases

This repository is not versioned or released: it has no release workflow, `.bumpversion.cfg`, or `CHANGELOG.md`, and `git tag` lists no tags. Skip the version-bump steps in "Before you finish".
