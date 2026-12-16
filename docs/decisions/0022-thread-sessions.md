# 0022 THREAD-SESSIONS: developer runs stay in Actions

Name of the work: `THREAD-SESSIONS`. Design: `docs/design/0018-thread-sessions.md` (read it for the measurements and the target).

## Decision
1. Developer runs (and their fix rounds) stay GitHub Actions jobs running `claude-code-action` with the subscription
   token as a repo secret. No Claude thread, routine or session gets standing access to a project repository.
2. Nothing is built for threads now: no repo variable `DEV_RUNTIME`, no routine, no firing secret, no workflow or
   settings change.
3. The hybrid of design 0018 (section 4, option D) is the target. It is built only when both preconditions hold, each
   with its own design study, because both change trust logic and CODEOWNERS paths:
   - P1 Secrets out of reach of branch workflows: no workflow file on a branch other than `main` may see
     `AUTHOR_APP_KEY`, `APPROVER_APP_KEY` or `GUARD_KEY`.
   - P2 `main` without a bypass for the session's login: the admin bypass in `.github/rulesets/main.json` is gone, or
     threads run under a login without the admin role.

## Measured reasons
Measured on 2026-12-15 in one interactive cloud session of the owner, probes in the scratch repository
`Bankaifan/thread-probe` (design 0018, section 2):
- The session's login is the owner's, with `admin: true` on the project repo.
- A push to a branch the session was not given was accepted; a direct push to `main` (no ruleset in the scratch repo)
  was accepted; a push that added workflow files was accepted and the workflows ran.
- So a session can change any branch, `main` and the workflows under the owner's login. A misled run could approve its
  own PR (the secrets sit in branch workflows), and a PR opened by that login cannot get the owner's review.
- The session's connectors (Home Assistant, SSH, mail, and others) include write tools.

Not measured: a direct push to `main` under the `main.json` ruleset with its admin bypass. The ruleset import into the
scratch repo was refused, and a project repo is no place for that attempt. This stays an open point of P2.

## Why
The pipeline's trust model (design 0017: the token and checkout boundary, the masked judging runs) does not hold for
a session of the owner's login. Until P1 and P2 hold, the Actions runtime keeps the fence, and the subscription token
stays on the runner as the known rest risk of design 0017.

## Consequences
- The developer workflows, the trust logic and the settings are unchanged.
- The open questions of design 0018 section 2 (which login a routine uses, the API firing call, the subscription
  lifetime) are answered only when P1 or P2 is designed.
- This record is revisited when P1 or P2 is merged, or when the owner changes the login or the ruleset.
