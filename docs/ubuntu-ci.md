# Audit Windows path portability on Ubuntu

Copy this workflow into `.github/workflows/winpathlint.yml` in the repository you
want to audit. Keep your Windows CI if you need to verify Windows checkout or
runtime behavior.

```yaml
name: Windows path portability

on:
  pull_request:
  push:

permissions:
  contents: read

jobs:
  winpathlint:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    env:
      CGO_ENABLED: '0'
      GOTOOLCHAIN: local
      GIT_MASTER: '1'
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
        with:
          go-version: '1.27.5'
          cache: false
      - name: Install winpathlint v0.2.0
        run: GOBIN="$RUNNER_TEMP/winpathlint-bin" go install github.com/otrumb/winpathlint@v0.2.0
      - name: Audit full Git index
        run: '"$RUNNER_TEMP/winpathlint-bin/winpathlint" --repo . --format json'
```

Installation needs network access to resolve the published `v0.2.0` Go module.
Go builds a Linux executable from source; no Linux release binary is required.
After checkout, the job scans the full Git index, not just changed paths. On a
normal PR run, this is the PR merge ref's index. Shallow checkout is enough.

| Exit | Result |
| --- | --- |
| `0` | Clean: `[]` on stdout; step passes. |
| `1` | Findings as JSON on stdout; step fails. |
| `2` | Error on stderr; step fails. |

Checkout or install failures stop the job before scanning. This is a read-only
[index audit](../README.md#scope-and-limitations), not a Windows checkout test.

## What the hosted pilot verified

[Pilot PR #6](https://github.com/otrumb/winpathlint/pull/6) ran at head
`966f89c1c4f5dadb27ffe32d348a4a18d80cd560`. The [Ubuntu 24.04 job](https://github.com/otrumb/winpathlint/actions/runs/52211572017/job/161456489035)
installed `v0.2.0` with Go 1.27.5 and returned `[]` for the PR merge index.
Clean, case-collision, and non-worktree fixtures matched exits `0`, `1`, and `2`
and the expected output streams. Existing fixture indexes stayed byte-identical.
[Windows CI](https://github.com/otrumb/winpathlint/actions/runs/52211571972/job/161456488835)
also passed.

The one-off pilot covered only a same-repository PR against `main` that changed
the pilot workflow. It did not exercise the example's `push` trigger or PRs from
forks. It does not establish a permanent rollout or independent adoption.
