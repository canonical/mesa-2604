# Reusable snap workflows

The reusable workflows build one architecture or close one snap channel per call.
Callers own their event triggers, permissions, concurrency, matrix and any dependencies between jobs.
They are provided by `canonical/actions`; pin workflow references to a reviewed commit.

## Building

The reusable snap workflow requires `architecture`. It selects native runners by architecture.
The pinned PR #40 revision supports amd64 and arm64 for this repository's hosted builds.
The local workflow continues to build ppc64el and s390x directly because that reusable-workflow revision routes these architectures through Launchpad.

The reusable caller can configure `timeout-minutes`, `repository`, `ref`, `checkout-lfs`, `fetch-depth`, `snapcraft-channel`, `snap-review`,
`snap-review-opts`, `publish`, `publish-channel` and `upload-artifact`.
Explicitly map secrets in each caller; secrets are not passed automatically.

The optional `prepare` input contains Bash commands executed after checkout and before building; it receives `SNAP_ARCHITECTURE`.
Tests belong in dependent caller jobs, not in the build workflow.

The reusable workflow returns the artifact name, published revision and channel. Matrix callers should collect individual results explicitly.

## Closing

The close workflow accepts `channel` (defaults to `edge/pr-<number>`), `name` (defaults to the caller repository name), `snapcraft-channel`
and the `snapcraft-token` secret. Errors are ignored by default; set `continue-on-error: false` to make them fail the job.

The local `snap.yml` and `close-snap.yml` demonstrate how to call these reusable workflows,
including same-repository pull request publishing and matching per-pull-request channels.
Calling a reusable workflow changes the displayed check names; update any required status checks when migrating.
