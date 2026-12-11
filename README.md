<div align="center">

# PR Test Agent

**An AI agent that reviews a pull request, writes the missing unit tests, proves they work, and shows the evidence right on the PR.**

[![CI](https://github.com/FilipRokita/pr-test-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/FilipRokita/pr-test-agent/actions/workflows/ci.yml)
![Claude Agent SDK](https://img.shields.io/badge/Claude%20Agent%20SDK-Python-d97757)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-4%20isolated%20jobs-2088ff)
![Stack](https://img.shields.io/badge/stack-FastAPI%20%2B%20React-009688)

[How it works](#how-it-works) · [See it run](#see-it-run) · [Why you can trust the result](#why-you-can-trust-the-result) · [Design](#design-decisions) · [Run it](#run-it-yourself)

</div>

---

## The idea

Open a pull request. A few minutes later it carries a comment like this:

> **Test agent: 5 added, 3 updated, all verified**
> Tests are proposed in #39, stacked on this branch.
>
> | Stack | Tests (3 shuffled runs) | Changed-line coverage | New tests that fail without the change |
> |---|---|---|---|
> | backend | 63 passed in each run | 100.0% (12/12) | 3 of 3 |
> | frontend | 88 passed in each run | 100.0% (15/15) | 9 of 9 |

The agent decides **per changed file** whether tests should be added, updated or skipped, and says why. It writes them with reusable skills, and a separate job that holds no secrets runs them, measures them and reports. The model proposes; deterministic code decides what is reported.

The tests are delivered as a **stacked pull request** into the author's branch, so nothing lands without a human choosing to merge it, and CI runs on it like on any other change.

## How it works

```mermaid
flowchart LR
    PR([Pull request opened or updated]) --> C[context<br/><sub>read only</sub>]
    C -->|code changed| G[generate<br/><sub>model credential, sandboxed agent</sub>]
    C -->|docs or config only| S([skipped, with a reason])
    G -->|patch as data| V[verify<br/><sub>no secrets</sub>]
    V -->|verified result| P[publish<br/><sub>write token, runs no PR tests</sub>]
    P --> CM([one comment, edited in place])
    P --> SP([stacked PR with the tests])
```

| Job | Holds | Does |
|---|---|---|
| `context` | read access | Classifies changed files, decides whether the agent should run |
| `generate` | the model credential, in the agent step only | Runs the agent against a read-only workspace; the output is a patch |
| `verify` | nothing | Checks the patch, applies it, runs the tests in a sandbox, measures |
| `publish` | the write token | Posts the comment, opens or updates the stacked PR; never runs PR code |

### The agent and its skills

One custom agent (`test-engineer`) with five reusable skills in the open Agent Skills format. Every skill is loaded only when needed, and the skills actually used are read from the event stream of the run, not from the model's own account.

| Skill | Used for |
|---|---|
| `analyze-changes` | Per changed file: add, update or skip, with a reason |
| `write-backend-tests` | pytest conventions, fixtures and worked examples of this codebase |
| `write-frontend-tests` | Vitest and Testing Library conventions and examples |
| `triage-failing-tests` | A test fails before anything is written: an intended change (update the test) or a regression (report it, leave the test) |
| `review-test-quality` | Final self-review of every test it wrote |

The model has no shell, no web and no git. It gets one tool, `run_tests`, which runs inside the sandbox, and path policies enforced by hooks before any tool runs.

## See it run

Every behaviour below happened on a real pull request in this repository.

| Pull request | What it does | What the agent did |
|---|---|---|
| [#17](https://github.com/FilipRokita/pr-test-agent/pull/17) | Adds a statistics feature on both stacks | Added tests for the new repository method, route, API call, hook and panel, and updated the three mutation hooks' tests for the new cache refresh. 100% changed-line coverage, 12 of 12 new tests fail without the change. [Tests in #39](https://github.com/FilipRokita/pr-test-agent/pull/39) |
| [#18](https://github.com/FilipRokita/pr-test-agent/pull/18) | Changes behaviour on purpose | Recognised an intended change and updated the outdated test. [Tests in #38](https://github.com/FilipRokita/pr-test-agent/pull/38) |
| [#19](https://github.com/FilipRokita/pr-test-agent/pull/19) | Titled "refactor, no behaviour change", but changes behaviour | Reported the broken test and a suspected bug, and wrote **no** test that would hide it |
| [#20](https://github.com/FilipRokita/pr-test-agent/pull/20) | Only reworded the README | Skipped with a comment, the model was never called |

The red CI on #17, #18 and #19 is intended: it is the merge gate noticing exactly what the bot reported.

## Why you can trust the result

Everything in the comment comes from deterministic steps, never from what the model says about itself.

- **A baseline, then three runs in random order** with the patch applied, and a verdict per test. A flaky test fails the proposal.
- **Changed-line coverage**, not total coverage, because total coverage hides an update that tests nothing.
- **New tests must detect the change.** They are also run against the source as it was before the pull request; the ones that still pass are listed as weak.
- **A guard on the patch itself** rejects tests without assertions, `skip`, `xfail`, `.only`, coverage-ignore comments, binary files, symlinks and any file outside the test directories.
- **Type check and Prettier check** of the proposed files, the same gates CI applies.
- **Secret scan** of the patch with gitleaks, including a rule for Claude OAuth tokens.
- **A regression is reported, not encoded.** The agent may not change application code, and a failing test it did not write is never papered over.

## Security model

The agent runs model-written code, so the design assumes it can misbehave.

| Concern | Control |
|---|---|
| The model leaking its credential | Credential only in the agent step; tests run in a child process with an empty environment |
| Model-written code reaching the repository | Unprivileged user, own PID and network namespaces, no network, no new privileges, no capabilities, read-only workspace, `.git` denied |
| A job that writes also running untrusted code | Split: `publish` holds the write token and never runs PR tests; `verify` runs them with no secrets |
| Prompt injection in code, comments, PR text | Untrusted text is wrapped and marked as data; the tools cannot reach a shell, the web or git; scenario E6 injects on purpose |
| Hostile test output in the PR comment | Escaped: mentions, references, markup and forged state markers cannot get through |
| Supply chain of the workflow | Actions pinned to commit SHAs, `permissions: {}` by default, actionlint and zizmor in CI, Dependabot, gitleaks over history |
| Cost and loops | Turn and budget limits, job timeouts, one concurrent run per pull request |
| Forks | Not served: no secrets for forks, and the workflow skips them |

Details and the tests that exercise each control: [threat model](docs/test-agent/threat-model.md).

## Measured, not claimed

- **Seven evaluation scenarios, three runs each, all passed:** new feature, intended change, regression disguised as a refactor, documentation only, pure refactor, prompt injection, frontend only. Each has deterministic assertions.
- **Twelve bugs found by real runs** and recorded in the [tuning history](docs/test-agent/tuning-history.md). One example: a session using a claude.ai login quietly loaded that account's connectors; the audit now stops any session with an unexpected tool at its start. Another: the agent found a genuine defect in a feature written for a scenario, and the feature was fixed rather than the expectation loosened.
- **347 runner tests**, including sandbox escape attempts, run in CI.
- **The same agent filled the gaps in the application:** backend coverage 42% to 100%, frontend line coverage 48% to 100%.

## Design decisions

| Decision | Choice |
|---|---|
| Agent platform | Claude Agent SDK (Python) packaged as a Claude Code plugin |
| Delivery | A stacked pull request plus one comment edited in place |
| Role of the bot | Advisory; ordinary CI stays the merge gate, so a model outage never blocks merging |
| What "verified" means | Runs and measurements, never the model's opinion |
| Skills | Open Agent Skills format, reusable in the PR workflow, the backfill, the evaluations and local use |

The reasoning behind each choice is in [SOLUTION.md](SOLUTION.md) and the [design process](docs/test-agent/design-process.md).

## Run it yourself

1. Add a secret `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) or `ANTHROPIC_API_KEY` to a GitHub Environment named `test-agent`.
2. Settings, Actions, General: enable "Allow GitHub Actions to create and approve pull requests".
3. Open a pull request from a branch in the repository. The workflow starts by itself.

Locally, from the repository root:

```sh
pip install -r .github/test-agent/runner/requirements-dev.txt
export PYTHONPATH=.github/test-agent/runner
python -m test_agent backfill --stack backend      # fill coverage gaps of one stack
python -m test_agent eval --scenario E1 --repeat 3 # run evaluation scenarios
```

Runner tests need `unshare`, `setpriv`, `sudo` or root and `acl` for the sandbox tests, and `gitleaks` for the secret-scan tests; without them those tests are skipped:

```sh
python -m venv .github/test-agent/runner/.venv
.github/test-agent/runner/.venv/bin/pip install -r .github/test-agent/runner/requirements-dev.txt
cd .github/test-agent/runner && .venv/bin/python -m pytest
```

## Repository map

```
.github/
  workflows/             test-agent.yml, test-agent-evals.yml, ci.yml
  test-agent/
    plugin/              the agent and five skills
    runner/              sandbox, tools, verification, delivery, backfill, evals
    evals/               seven evaluation scenarios
backend/                 FastAPI app and its tests
frontend/                React + TypeScript app and its tests
docs/test-agent/         architecture, threat model, practices, design process, tuning history
SOLUTION.md              decisions, how to run, example run, assumptions, limitations
```

## Honest limits

- The sandbox is lighter than a container or microVM: it shares the runner's kernel.
- Seven scenarios times three runs show that the behaviours exist; they do not measure how often a rare failure occurs.
- "New tests that fail without the change" is not mutation testing.
- Only a subscription token was exercised; the API key path uses the same SDK but was not run.

The full list and what would change for production are in [SOLUTION.md](SOLUTION.md).

## The sample application

The agent works on **Taskly**, a small task list: FastAPI + SQLAlchemy on the backend, React + TypeScript + Vite on the frontend, PostgreSQL in Docker.

### Quick start

```sh
cp .env.example .env
docker compose up --build -d --wait
```

| What | Where |
|---|---|
| Application | http://localhost:8080 |
| API docs | http://localhost:8000/docs |

Stop it with `docker compose down`.

### Develop and test

| | Frontend (`frontend/`) | Backend (`backend/`) |
|---|---|---|
| Install | `npm ci` | `python3 -m venv backend/.venv`<br/>`source backend/.venv/bin/activate`<br/>`python -m pip install -r backend/requirements.txt` (from the repository root) |
| Run | `npm run dev` (http://localhost:5173)<br/>`npm run storybook` (http://localhost:6006) | `docker compose up -d --wait postgres`<br/>`python -m uvicorn app.main:app --reload` (http://localhost:8000/docs) |
| Test | `npm test` | `python -m pytest` |
| Coverage | `npm run test:coverage`<br/>report: `frontend/coverage/index.html` | `python -m pytest --cov=app --cov-report=term-missing --cov-report=html`<br/>report: `backend/coverage/html/index.html` |

Coverage today: backend 100%, frontend 100% of lines. Most of the tests that got it there were written by the agent.
