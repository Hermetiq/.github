# Hermetiq

We run [Buildbarn](https://github.com/buildbarn) for teams that build with Bazel. [Hermetiq Managed Builds](https://www.hermetiq.com/managed-buildbarn) handles the remote cache, scheduler, and workers in Hermetiq Cloud or on your own infrastructure.

## Our contributions to Buildbarn

### [Python interpreter fallback in `bb-remote-execution`](https://github.com/buildbarn/bb-remote-execution/commit/57748b50469b0516780a5fd687db7ce7f9f8aa33)

When `rules_python` creates a virtual environment at runtime, the interpreter at `PYTHON_BINARY` may not exist when a remote worker starts the action. [Cesar (@acesar)](https://github.com/acesar) updated Buildbarn’s `fake_python` launcher so it can fall back to the bundled interpreter named by `PYTHON_BINARY_ACTUAL`.

The Buildbarn maintainers merged this change on December 23, 2026. It was Hermetiq’s first upstream contribution to Buildbarn.

## Running Buildbarn

**Why did my action land on that worker?** [Follow five actions through the scheduler](https://github.com/Hermetiq/hermetiq-k8s/blob/main/docs/how-actions-reach-workers.md#9-one-build-five-actions) to see how Buildbarn chooses a worker pool and what to check when Bazel reports `No workers exist`.
