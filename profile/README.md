# Hermetiq

[Hermetiq](https://www.hermetiq.com) uses AI to help Bazel and Chromium teams diagnose and fix avoidable cache misses, build regressions, flaky tests, and build failures.

## Build Intelligence

[Build Intelligence](https://www.hermetiq.com/build-intelligence) works with your existing CI, remote cache, and execution provider. Connect Bazel build events or report Chromium builds from Siso.

[Barn Owl](https://www.hermetiq.com/docs/barn-owl), Hermetiq’s AI build engineer, uses your build history, test results, and available action data to explain what changed.

| You ask | Barn Owl investigates |
| --- | --- |
| Why did this action miss the cache? | Changes to inputs, commands, or execution environments between builds. |
| Why did my build get slower? | Actions on the critical path and time spent in queues or execution. |
| Is this test flaky? | Failures, passes, and retries across runs. |
| Why did this build fail? | The failing action and its logs. |

[Connect your coding agent through MCP](https://www.hermetiq.com/mcp-for-bazel) to investigate the problem alongside your code. With your permission, the agent can apply a targeted fix and rerun the affected build or tests to verify it.

## Managed Builds

[Managed Builds](https://www.hermetiq.com/managed-buildbarn) is an optional service for teams that want Hermetiq to run their remote cache and build workers. We operate [Buildbarn](https://github.com/buildbarn) in Hermetiq Cloud or on your infrastructure.

## Our contributions to Buildbarn

### [Python interpreter fallback in `bb-remote-execution`](https://github.com/buildbarn/bb-remote-execution/commit/57748b50469b0516780a5fd687db7ce7f9f8aa33)

When `rules_python` creates a virtual environment at runtime, the interpreter at `PYTHON_BINARY` may not exist when a remote worker starts the action. [Cesar (@acesar)](https://github.com/acesar) updated Buildbarn’s `fake_python` launcher so it can fall back to the bundled interpreter named by `PYTHON_BINARY_ACTUAL`.

The Buildbarn maintainers merged this change on December 23, 2026. It was Hermetiq’s first upstream contribution to Buildbarn.

Our [guide to worker selection](https://github.com/Hermetiq/hermetiq-k8s/blob/main/docs/how-actions-reach-workers.md#9-one-build-five-actions) follows five actions through the Buildbarn scheduler and explains how to troubleshoot `No workers exist` errors.
