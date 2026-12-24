# GitHub triggers, Playwright, Bazel, and BuildBuddy

Continuous integration checks a change while it is still easy to amend. A trigger starts a workflow, a runner executes jobs, and checks report results to the pull request. Continuous delivery handles promotion of a tested artifact toward a deployment.

## Frontend and GitHub

A team can start PR checks with `pull_request`, run a branch workflow on `push`, and permit a manual rerun entrypoint with `workflow_dispatch`. Learn the difference between jobs that can run independently and jobs that depend on a build output. Use minimal workflow permissions and keep deployment credentials out of jobs that execute untrusted PR code. Upload Playwright traces on failure to make browser problems reproducible. [GitHub Actions triggers](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) · [Playwright on CI](https://playwright.dev/docs/ci)

## Backend builds

The meeting notes say “builtbody” and “bezo.” **BuildBuddy and Bazel** are plausible readings. Public documentation explains the tools, and the notes do not establish their exact use by Workplace. [BuildBuddy introduction](https://www.buildbuddy.io/docs/introduction/) · [Bazel guide](https://bazel.build/start/cpp)

- **Bazel** builds and tests named targets from dependency declarations. A label such as `//services/visitor:visitor_test` names a target in a package. Declared dependencies let the build system determine what to rebuild.
- **Hermetic actions** use declared inputs, tools, and outputs. Hidden dependencies such as hard-coded local paths make remote execution and caching unreliable.
- **Remote caching** shares action results. **Remote execution** runs actions on remote workers. BuildBuddy provides capabilities in both areas and a build and test UI.
- **Triage** starts with the failing target and its logs. Reproduce the same target locally, check inputs and test data, and use the browser trace for UI issues.

## Exercise

Sketch a PR check for the [capstone](../backend/go/capstone.md). Include Go formatting and unit tests, a database integration check, TypeScript checking, and one Playwright flow against a running test service. Decide which jobs can run independently. For each failure, name the report or artifact you would open first. Look up the team's actual Bazel targets and workflow names during onboarding.
