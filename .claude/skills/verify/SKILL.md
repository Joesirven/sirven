---
name: verify
description: Check a sirven change end to end before you report it done. Use after any edit to install.sh, uninstall.sh, bin/sirven, lib/, components/, levels/, allowlist/ or tests/. Runs lint, the unit and golden tests, an installer dry run into a fake root, and (if Docker runs) the real-install container scenarios that match the change.
---

# Verify a sirven change

Run the steps in order. Stop at the first failure, fix it, and run that step again.
Report each command with its exit status. Do not report "done" from a reading of the code alone.

## Rules
- Never run `sudo bash install.sh` or a real install on the host. Real installs run only in the container harness.
- Never run `pkill -f` against harness runs. Stop one run with `kill -TERM <process number it printed>`.
- Exit status 77 from the harness is a skip (no container engine), not a pass. Say so in the report.

## Steps
1. Lint:
   `make lint`
   If shellcheck is not installed, run `make lint SIRVEN_SKIP_SHELLCHECK=1` and say in the report that shellcheck did not run.
2. Unit and golden tests that match the change (fast):
   `bash tests/run.sh <word>`, where `<word>` is part of the test file name (for example `cli`, `preflight`, `golden`).
3. All unit and golden tests:
   `make test`
4. Installer plan into a fake root (changes nothing on the host):
   `bash install.sh --dry-run --prefix /tmp/sirven-plan-$$`
   Read the plan. Check that it shows the change you made.
5. Real installs in a disposable container, only for the scenarios that the change touches:
   `bash tests/harness/run-linux.sh <filters>`, for example `01-install,02-uninstall,real-host`.
   List scenarios with `ls tests/harness/scenarios/linux`.
   If the change is about portability, also run the core subset on Fedora:
   `SIRVEN_HARNESS_IMAGE=fedora bash tests/harness/run-linux.sh 01-install,02-uninstall,real-host`
6. macOS only (skip on Linux and say so): `make test-menu-bar` and `make app-test` if the change touches `macos/` or `app/macos/`.

## Report
Give one line per step: the command, the exit status, and passed, failed or skipped.
