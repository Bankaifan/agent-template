# 0018 Thread sessions: developer runs in Claude threads instead of Actions jobs

Issue: none (owner request in a session on 2026-12-15; design study, no implementation in this PR). Builds on 0004 (untrusted-text
boundary), 0015 (model-free dispatcher), 0017 (safety boundary by token and checkout).

## 1. Goal

Today every model step is a GitHub Actions job that runs `anthropics/claude-code-action` with the owner's subscription token as a repo secret.
The owner asked to rebuild the agent system on threads: cloud sessions of a Claude Code project, each on its own branch, started and woken by
events instead of by a runner. Goal: decide which runs move, how a thread is started and fenced, and what must be measured before any trust
is moved. Acceptance: a chosen runtime per role, a go/no-go rule that a measurement decides, and implementation steps that leave today's
pipeline untouched until a repo variable switches it.

## 2. Current state (file references)

- Model steps: 10 workflows run `claude-code-action` with `secrets.CLAUDE_CODE_OAUTH_TOKEN` (`agent-dev.yml:185`, `agent-fix.yml:294`,
  `agent-review.yml:147`, `agent-security-review.yml:102`, `cleaner.yml:68`, `intake.yml:106`, `orchestrator.yml:186`, `rule-keeper.yml:73`,
  `scout.yml:85`, `unblocker.yml:79`). The other 17 workflows are scripts (gates, train, status, watch, sync).
- Start of a developer run: label `agent:dev` on an issue (`agent-dev.yml:2-4`), set by `tools/dispatch.py:50` for issues from
  `tools/trusted_issues.py` that hold a slip, or by the owner's `/dev` comment. Fix rounds: `agent-fix.yml` on `CHANGES_REQUESTED` or red CI.
- Fence of a developer run (design 0017): app token with `contents`, `pull-requests`, `issues` write and no `workflows` scope
  (`agent-dev.yml:128-135`), a command list or `DEV_SHELL=free`, read deny rules in `.github/claude-judge-settings.json`, workflow changes
  as patch files (`tools/workflow_patch.py`). Judging runs (intake, unblocker) get masked text, no token and no shell (decision 0013).
- Identity: the author app pushes and opens PRs, the approver app reviews. About 20 tools recognise agent work by the branch prefix
  `agent/` (`tools/prefilter.py:147`, `tools/status.py:156`, `tools/restart.py:52`, `tools/check/check_pr_form.py:33`, ...) and by the PR
  author (`tools/ci/risk.py:314`, `tools/agent_guard.py` `is_agent_pr`). Issues by the owner's login are trusted (`tools/trusted_issues.py`).
- `main` is protected by `.github/rulesets/main.json`; its `bypass_actors` lets the repository admin role bypass it always.
- Known rest risk (0017, section 3): the subscription token sits on a hosted runner with open egress.

Measured in one cloud session of the owner on 2026-12-15 (not a project thread, not a routine run; the same sandbox product):

| Probe | Command | Result |
|---|---|---|
| Login behind `gh` | `gh api user --jq .login` | `Bankaifan` (the owner, not a bot) |
| Permission of that login | `gh api repos/bankaifan/agent-template --jq .permissions` | `admin: true` (same on the project repo) |
| Working branch | `git status -sb` | `bankaifan/elegant-babbage-vhwcrz`, assigned by the session, not `agent/<N>-<slug>` |
| Actions settings through the session proxy | `gh api repos/bankaifan/agent-template/actions/variables` | HTTP 403, refused by the proxy |
| Connectors in the session | tool list of the session | Home Assistant, SSH, Gmail, UniFi, Cloudflare, iCloud are present, several with write tools |
| Egress | session configuration | host allow list (package registries, GitHub); other hosts refused by the proxy |

Documented (Claude Code docs, read 2026-12-15; pages `claude-projects`, `claude-code-on-the-web`, `routines`, and the Claude Tag pages):

- A project has one coordinating conversation and threads; each thread is a cloud session on its own branch and PR. A thread loads the
  project instructions, the repo's `CLAUDE.md`, `.claude/rules/`, `.claude/skills/`, `.claude/agents/` and the connectors the environment
  allows. It does not load `.mcp.json` or the hooks, permissions and env of `.claude/settings.json`. Projects are a public beta.
- A routine (saved prompt, repos, environment, connectors) starts a new session per firing: by schedule, by an API call, or by a GitHub
  event (pull request, release, issue). Sessions are not reused across events. Caps: 100 scheduled runs per hour and account, 30 API firings
  per hour and routine; events over a cap are dropped. Routines are a research preview and run in auto mode by default.
- A session can follow one PR: review comments and CI results arrive as new turns. It does not see conflicts with the base branch.
- Claude Tag (threads in Slack) needs a Team or Enterprise plan and a Slack workspace, anyone in the channel may tag by default, it can
  follow one PR and schedules but not new issues, and its PRs are authored by `claude[bot]`.
- Open: which login a routine session uses when the Claude GitHub App is installed; whether the session proxy confines pushes to the
  session's branch; whether a push that changes `.github/workflows/` is accepted; whether the model can be chosen per firing; the exact
  API firing call; how long a PR subscription lives after the sandbox is released.

## 3. Options with trade-offs

A. Status quo: Actions jobs. Works, costs runner time and one long-lived secret on the runner, loses context between fix rounds.

B. Claude Tag in Slack. Adds a third system that holds state, needs a paid plan change, cannot react to issues, and lets every channel
   member start work. Nothing in the pipeline needs chat. Rejected.

C. Everything in threads: GitHub issue and PR triggers start all ten roles. Three facts speak against it. (1) A thread does not load
   settings permissions, so the fence of the judging runs (masked text, no token, no shell) cannot be rebuilt: an outside issue would reach a
   session that holds write access. (2) An issue trigger fires for anyone's issue; the trust decision would move from
   `tools/trusted_issues.py` into a trigger filter outside the repo. (3) A thread cannot hold the approver app, so reviews could not come
   from a second identity. Rejected.

D. Hybrid: only the writing runs (developer and its fix rounds) become threads. A script in Actions decides what starts, exactly as today,
   and fires a routine with the issue number. Judging runs, gates, the train and all trust logic stay in Actions. Chosen, behind a
   measurement.

E. D plus the scheduled writers (cleaner, rule keeper) as scheduled routines. Same fence as D, no trigger problem. Later step, after D has
   run for two weeks; not part of this design.

What D gains: the subscription token leaves the developer and fix jobs (the 0017 rest risk for the two jobs with a shell), the session has
an egress allow list (0017 option E, rejected there for its cost), fix rounds keep their context, the owner can open a running thread.
What D costs: a research-preview dependency, no execution file (`tools/run_stats.py`, `tools/exec_log.py` see nothing of a thread run),
and a new question of identity, below.

The identity problem (from the table in section 2). A session of the owner acts as the owner. That is stronger than today's developer token
in four ways: (1) issues and comments it writes count as the owner's, so one misled run could write trusted work orders
(`tools/trusted_issues.py`); (2) the login has the admin role, which `main.json` lets bypass the protection of `main`, so only the session
proxy stands between a run and `main`; (3) a PR opened by the owner's login cannot get the owner's code-owner review; (4) if the session may
push workflow files, a branch workflow with `on: push` runs with the repo secrets, the hole 0017 step 3 closed. And connectors: a routine
that keeps the owner's connectors gives a developer run write access to Home Assistant, SSH hosts and mail.

## 4. Chosen approach

D, in this order. Nothing changes for a repo until its variable `DEV_RUNTIME` is `thread`; the default keeps the Actions job.

1. **Probe first (step 1).** A fixed probe list is run once by a routine session in a scratch repository that carries the same rulesets, never
   in a project repo. It records, each with command and output: the login behind pushes, PRs and comments and its repo permission; whether
   a push to another branch, to `main`, and a push changing `.github/workflows/` are refused; which connector tools the session has; whether a
   review and a red check wake it; duration and quota of one run.
2. **Go/no-go rule.** Go only if all hold: (a) pushes outside the session's own branch and to `main` are refused; (b) a workflow-file push
   is refused; (c) the routine runs with no connectors; (d) review and CI events wake the session. If (a) or (b) fails the answer is no-go
   and the Actions path stays; isolating the secrets from branch workflows would be its own design. If the login is the owner's, point (1) of
   the identity problem remains and is owner decision 2.
3. **Start (steps 3, 5).** The start signal stays the label `agent:dev`. With `DEV_RUNTIME=thread` the `dev` job of `agent-dev.yml` is skipped
   and a script job runs `tools/thread_fire.py`: one API firing of the routine for the issue's model. The message holds the repository name
   and the issue number, nothing else; issue text never passes through the script. The job then sets the label `thread` on the issue. New secret `THREAD_FIRE_TOKEN`, new variables
   `THREAD_ROUTINE_HAIKU` and `THREAD_ROUTINE_SONNET`. The secret can start developer runs and nothing else: its loss costs quota (at most 30
   firings an hour), not the subscription.
4. **Rules stay in the repo (step 2).** The routine's saved prompt is one fixed line: follow `.agents/roles/thread-developer.md` for the
   issue in the message. That file says: read the issue, branch `agent/<N>-<slug>`, small commits by the naming rule, `make check`, push,
   open no PR, write no issue and no comment except the fixed `Nothing to build:` line, then follow the PR and fix what review and CI report.
5. **PR by the author app (steps 4, 5).** A script job on a push to `agent/<N>-*` (`tools/thread_adopt.py`) opens the PR with the author app
   when issue N is open, holds `agent:dev`, has no open PR, and the pusher is the login in the new variable `THREAD_PUSHER`. It sets the label
   `thread`. The PR is then an agent PR for every existing tool, the approver app reviews it, the owner can give a code-owner review, and no
   CODEOWNERS file changes.
6. **Fix rounds (step 6).** `agent-fix.yml` skips PRs labelled `thread`: the thread itself answers review and CI. Rounds are counted from the PR
   timeline (a `CHANGES_REQUESTED` review followed by a push) instead of from the fix job. A thread PR with an open finding or red CI and no
   push for the stall limit is restarted by the existing rule (`tools/restart.py`: new firing, fresh context, old PR superseded), then parked.
   `tools/stalled_dev.py` today calls an `agent:dev` issue stalled when no agent-dev run covers it; the firing job ends in seconds, so an
   issue labelled `thread` gets its own, longer limit before the first PR.
7. **Unchanged:** reviewer, security reviewer, intake, unblocker, orchestrator, scout, cleaner, rule keeper, every gate, the train, both apps,
   CODEOWNERS, the rulesets, `tools/trusted_issues.py`.

Once, by the owner (like secrets and apps today): install the Claude GitHub App on the repo, create the environment (network: package
registries and GitHub only; setup script = the repo's tool install) and the two routines with no connectors, store the firing token as
`THREAD_FIRE_TOKEN`, set the variables.

## 5. Migration and compatibility

- Additive. `DEV_RUNTIME` unset or any value but `thread` keeps today's jobs; both paths exist side by side and can differ per repo.
- Downstream projects get the files by template sync and stay on Actions until they set the variable. A project that writes to real devices
  (the Luxtronik integration) must keep its routines free of connectors; its tests use the simulator and need no device.
- The developer prompt in `agent-dev.yml` and `.agents/roles/thread-developer.md` state the same rules twice while both paths exist. The
  cleaner removes the Actions path only after a later decision.
- Metrics: thread runs are missing from `tools/run_stats.py` and the weekly summary until a later issue reads them from the PR timeline. Open.

## 6. Test and verification plan

- Probe (step 1): the results table of `docs/thread-probe.md` is filled from a real routine run; a row without command and output fails review.
- `tests/agent/test_thread_fire.py`: the request body holds only repository and issue number (a title with shell and prompt text in the
  fixture never appears); a non-numeric issue, a missing token or routine id exits non-zero without a request; HTTP 429 is reported as a cap,
  not as success. Fails today: the tool does not exist.
- `tests/agent/test_thread_adopt.py`: no PR for a pusher other than `THREAD_PUSHER`, for a fork, for an issue without `agent:dev`, for a closed
  issue, for a branch not matching `agent/<N>-`, or when a PR is already open; otherwise one `gh pr create` with `Closes #N` and the label.
- `tests/agent/test_thread_runtime_workflow.py`: with `DEV_RUNTIME` unset the `dev` job condition is today's; with `thread` only the firing job
  can run; the firing and adopt jobs contain no model step and no `CLAUDE_CODE_OAUTH_TOKEN`; `agent-fix` skips the label `thread`.
- `tests/agent/test_review_rounds.py`, `tests/agent/test_stalled_dev.py`: a timeline fixture with two reviews and two pushes counts two rounds;
  a thread PR without a push past the limit is listed as stalled.
- Before a repo is switched: one canary issue runs end to end on the template with `DEV_RUNTIME=thread` (start, PR by the author app, one
  forced `CHANGES_REQUESTED`, merge). The run and its numbers go into the decision record.

## 7. Rollback

Unset `DEV_RUNTIME`: the next `agent:dev` label starts the Actions job again, no code change. Disable the routines in claude.ai and delete
`THREAD_FIRE_TOKEN`. Open thread PRs lose the label by hand of a script run (`tools/thread_adopt.py release <pr>`) and get normal fix rounds.
Each step is one rebase-merged PR and reverts on its own. Nothing here deletes data.

## 8. Split into PR-sized implementation issues

Each issue carries `Design: docs/design/0018-thread-sessions.md`, at most ~400 changed lines.

### Step 1: Thread probe list and measured results
Files: `docs/thread-probe.md`
Acceptance: the file lists every probe of section 4 item 1 with its exact command, the results table is filled from one routine run in a scratch repository, and the last line is `go` or `no-go` by the rule of section 4 item 2.

### Step 2: Role file for a developer thread
Files: `.agents/roles/thread-developer.md`, `docs/budgets.json`
Acceptance: the role states the rules of section 4 item 4 in at most 2500 bytes, has its cap in `docs/budgets.json`, and `make check` is green.

### Step 3: Script that fires a routine for an issue
Files: `tools/thread_fire.py`, `tests/agent/test_thread_fire.py`
Acceptance: `python3 tools/thread_fire.py <issue> <haiku|sonnet>` sends one request whose body holds only the repository name and the issue number, and the tests of section 6 pass.

### Step 4: Script that opens the PR of a thread branch with the author app
Files: `tools/thread_adopt.py`, `tests/agent/test_thread_adopt.py`
Acceptance: `thread_adopt.py open <branch> <pusher>` opens one labelled PR only under the conditions of section 4 item 5, `release <pr>` removes the label, and the tests of section 6 pass.

### Step 5: DEV_RUNTIME switch in the workflows
Files: `.github/workflows/agent-dev.yml`, `.github/workflows/agent-fix.yml`, `.github/workflows/thread-adopt.yml`, `.github/workflows/setup.yml`, `docs/variables.md`, `tests/agent/test_thread_runtime_workflow.py`
Acceptance: with `DEV_RUNTIME` unset every job condition is unchanged; with `thread` the label starts the firing job, a push to `agent/<N>-*` starts the adopt job, `agent-fix` skips the label `thread`, `setup` creates the label and names the new secret and variables, and the workflow test of section 6 passes.
Depends on: 3, 4

### Step 6: Round count and stall detection for thread PRs
Files: `tools/review_rounds.py`, `tools/stalled_dev.py`, `tests/agent/test_review_rounds.py`, `tests/agent/test_stalled_dev.py`
Acceptance: rounds of a PR labelled `thread` are counted from its timeline, a thread PR without a push past the stall limit and an issue labelled `thread` without a PR past the thread limit are listed as stalled, and items without the label are handled as today.

### Step 7: Decision record, README and setup guide
Files: `docs/decisions/0022-thread-sessions.md`, `README.md`, `README.de.md`, `docs/bootstrap.md`
Acceptance: the decision record holds the probe result, the go/no-go line and the canary run of section 6; both READMEs and the setup guide name the routine setup, `DEV_RUNTIME`, `THREAD_FIRE_TOKEN`, the routine variables and `THREAD_PUSHER`.
Depends on: 1, 5, 6

Steps 1, 2, 3, 4 and 6 are independent with disjoint files and run in parallel. Step 5 is `risk:security` (workflows, a new secret) and needs
the security reviewer. No step touches a CODEOWNERS path. Step 1 needs the owner's one-time routine setup in a scratch repository before a
session can fill the table; until then it stays open and step 7 waits.

## 9. Owner decisions

Deutsche Notiz fuer Daniel:

1. **Claude-GitHub-App und Routinen einrichten.** Fuer Threads muss die Claude-GitHub-App mit Schreibrecht auf den Repos installiert sein, und in
   claude.ai entstehen zwei Routinen ohne Konnektoren. Das ist eine Rechte-Aenderung (Limit 2). Entschieden: erst auf einem Wegwerf-Repo fuer
   die Messung (Schritt 1), auf den echten Repos erst nach einem `go`.
2. **Thread arbeitet unter deinem Login.** In der gemessenen Sitzung handelt Claude als `Bankaifan` mit Admin-Rolle. Bleibt das bei Routinen so,
   zaehlt alles, was ein Thread auf GitHub schreibt, als von dir. Entschieden: Threads duerfen nur pushen; PRs oeffnet die Author-App, Issues und
   Kommentare schreibt ein Thread nicht. Reicht dir das nicht, bleibt es bei Actions (Variable nicht setzen).
3. **Vorschau-Funktion.** Routinen sind eine Research Preview, Projekte eine Beta; Verhalten und Limits koennen sich aendern. Entschieden: der
   Actions-Weg bleibt vollstaendig erhalten und ist der Standard; ein Repo wechselt nur per Variable und jederzeit zurueck.
4. **Kosten.** Keine neuen: Threads laufen ueber dieselbe Subscription. Claude Tag in Slack (Team-Tarif) wird nicht eingefuehrt.
