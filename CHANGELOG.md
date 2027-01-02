# Changelog

## [Unreleased]
- README (EN and DE) and `docs/decisions/0007-template-sync.md`: six-step setup for the template sync, version gate, reuse by other projects.

## [1.126] - 2027-01-02
- Testkommentare nennen die richtige Orchestrator-Workflow-Datei statt eines fehlenden Patches.

## [1.125] - 2026-12-29
- publish risk as a commit status too, so a second validate run cannot hide it

## [1.124] - 2026-12-24
- create-github-app-token 3.5.0 und claude-code-action 1.0.298

## [1.123] - 2026-12-19
- Bei aktivem Dispatcher startet der Orchestrator keine Issues mehr selbst; ein solcher Lauf gilt deshalb nicht mehr als stiller Fehlschlag.
- Startanweisung im Orchestrator-Prompt nur bei abgeschaltetem Dispatcher
- Actions-Watcher zählt einen Lauf, den GitHub nicht erneut starten lässt, als Fehler statt den ganzen Durchlauf abzubrechen
- Läufe, die am Turn-Limit enden, erscheinen nicht mehr als wiederkehrender Fehler in der Wochenübersicht.
- Turn-Cap-Stopp auch bei Review- und Security-Review-Läufen ohne Fehler-Issue
- Rule-keeper-Prompt nennt `make check` als einzig erlaubte Befehlsform, damit der Aufruf nicht mehr abgelehnt wird
- Design-Studie 0018 zu Entwickler-Läufen in Claude-Threads statt in Actions-Jobs
- Entscheidung 0022: Entwickler-Läufe bleiben in Actions, bis Secrets und main gegen Branch-Workflows und Admin-Umgehung geschützt sind

## [1.122] - 2026-11-30
- Ein Workflow-Patch, der unangewendet auf main liegt, blockiert keinen Agenten-PR mehr, der ihn ersetzt oder entfernt.

## [1.121] - 2026-11-30
- Der Downstream-Kompatibilitätscheck wird in Projekten jetzt übersprungen und schlägt dort nicht mehr fehl.

## [1.120] - 2026-11-26
- Der Template-Sync scheitert nicht mehr an Workflow-Änderungen, die im Template noch auf Freigabe warten.

## [1.119] - 2026-11-26
- Der Template-Sync liest die Tool-Versionen wieder, auch in Projekten mit älterem Sync-Stand.

## [1.118] - 2026-11-26
- Der Template-Sync bricht nicht mehr ab, wenn der Runner ein neueres Python mitbringt.

## [1.117] - 2026-11-26
- Der Automerge-Lauf meldet keinen Fehler mehr, wenn GitHub das Auto-Merge wegen eines instabilen PR-Status vorübergehend ablehnt.
- Fehlt das Coverage-Werkzeug, bricht der volle Testlauf ab, wenn eine Coverage-Schwelle gesetzt ist, statt sie still zu überspringen.

## [1.116] - 2026-11-25
- Zählschritt des Orchestrators bricht bei GitHub-Lesefehlern nicht mehr ab
- Der Template-Sync übernimmt Dateien eines neu verwalteten Pfads jetzt im selben Sync, statt sie auszulassen.
- Ein Template-Sync installiert jetzt die Werkzeug-Versionen des neuen Template-Stands, damit der Check nicht mehr an einem neu hinzugekommenen Werkzeug scheitert.
- Scheitert ein Template-Sync an den Prüfungen, entsteht dafür nur noch das Sync-Issue und keine zweite Fehlermeldung mehr.
- Der Entwickler-Lauf zu einem Template-Sync-Issue darf jetzt 150 statt 60 Turns brauchen und endet dadurch nicht mehr jedes Mal rot.
- Entparken nach stillem Review startet die Prüfung zuerst und entfernt die Labels danach, ein Fehlschlag wird beim nächsten Durchlauf wiederholt.
- Fehlt das Coverage-Werkzeug, bricht der volle Testlauf jetzt ab, statt die Coverage-Schwelle still zu überspringen.

## [1.115] - 2026-11-25
- Die Fehlerüberwachung meldet Läufe ohne Job nicht mehr, wenn ein fremder Bot sie ausgelöst hat oder der zugehörige PR schon gemergt oder geschlossen ist.

## [1.114] - 2026-11-25
- Scope-Test nur im Template ausführen
- `make check` prüft jetzt die Typen unter `tools/` mit mypy und schlägt bei einem Typfehler fehl.
- Ein voller Testlauf prüft jetzt, dass die Testabdeckung von tools/ nicht unter die gespeicherte Untergrenze fällt.
- Die Prüfungen laufen in der CI als vier getrennte Jobs (Lint, Tests, Workflows, Repo-Regeln); ein rotes Ergebnis zeigt sofort, welcher Teil fehlgeschlagen ist.
- Der Code-Review wartet jetzt auf die Spezialisten, bevor er sein Urteil abgibt, und ein stiller Lauf bleibt als Protokoll nachlesbar.
- Ein wegen eines stillen Reviews geparkter PR wird jetzt neu geprüft, sobald sich agent-review.yml auf main geändert hat, statt 24 Stunden zu warten und neu zu starten.
- Ein bereits geparktes Element wird nicht erneut geparkt: kein weiterer Kommentar, die Abkühlzeit verdoppelt sich nicht mehr bei jedem Aufruf.
- Die Fehlerüberwachung meldet einen abgebrochenen Sicherheitsreview nicht mehr, wenn ein neuerer Lauf für denselben PR existiert.

## [1.113] - 2026-11-24
- Reviews laufen jetzt mit einem Code-Reviewer und passenden Spezial-Prüfern (verschluckte Fehler, fehlende Tests, neue Datenstrukturen); Fix-Runden gehen weiter, solange Befunde abgearbeitet werden, statt nach drei Reviews zu stoppen.

## [1.112] - 2026-11-24
- Ein neuer Test führt die Testsuite in einem Baum aus, der nur die synchronisierten Pfade enthält; ein Test, der in Projekten scheitern würde, fällt damit schon im Template auf.
- Ein Template-Sync-PR mit Aufgaben-ID-Titel (`V<Version>-TEMPLATE-SYNC: ...`) wird vom Schutz für verwaltete Dateien nun akzeptiert; die Doku nennt außerdem `--ignore=tests/agent` für Projekt-Testjobs.
- Wird nur Titel oder Text eines PRs geändert, laufen nicht mehr alle Tests neu, sondern nur die Prüfungen, die diesen Text lesen; Voraussetzung ist ein bereits grüner Testlauf für denselben Stand.

## [1.111] - 2026-11-24
- Der Test zur gelockerten Ruleset-Regel prüft die Entscheidungsnotiz nur noch im Template; in Projekten schlug er fehl und blockierte den Sync.

## [1.110] - 2026-11-24
- Ein Fix-Lauf zu einem PR, der währenddessen gemergt oder geschlossen wurde, gilt nicht mehr als stiller Lauf und erzeugt kein Folge-Issue mehr.
- Der Rollen-Vorschlag zählt als Fehlerklasse nur noch echte Fehlermeldungen des Runners; Skript- und Prompt-Texte im Log wurden weiter fälschlich als Fehler gewertet.
- Neue Variable REPORT_ISSUES: Mit dem Wert off entstehen keine Berichts-Issues mehr (Agent status, Weekly summary, Vorschläge); der Inhalt steht dann in der Zusammenfassung des Workflow-Laufs.
- Der Merge-Train läuft jetzt sofort, wenn ein Review fertig ist; ein gerade freigegebener PR, der hinter main liegt, wartet nicht mehr bis zu 30 Minuten auf den nächsten Takt.
- Canary-Issues starten jetzt sofort ohne vorgeschalteten Modell-Lauf.
- Die PR-Obergrenze zählt nur noch PRs, die die Agenten selbst geöffnet haben; von Hand angelegte PRs blockieren den Start neuer Arbeit nicht mehr.
- Aufträge über drei oder mehr Dateien bekommen von Anfang an das stärkere Modell.
- Freigegebene PRs müssen nicht mehr auf dem neuesten Stand von main sein, um zu mergen; sie warten damit nicht mehr aufeinander. Die Regel wird erst wirksam, wenn das Ruleset neu importiert ist.
- Ein Fehler, der sich in mehreren Modell-Läufen wiederholt, wird jetzt ein Arbeitsauftrag für die Agenten statt ein Rollen-Vorschlag, der auf eine Entscheidung wartet.

## [1.109] - 2026-11-24
- Ein Agent-PR bekommt den Namen seines Issues jetzt per Skript in den Titel; ein vom Entwickler frei erfundener Titel ließ die Formprüfung scheitern, bis der PR geparkt wurde.
- Ein Entwickler-Lauf, der feststellt, dass nichts zu bauen ist, meldet das jetzt mit einer Zeile Begründung; das gilt nicht mehr als stiller Lauf und erzeugt kein Folge-Issue.

## [1.108] - 2026-11-23
- Der Rückfallweg des Merge-Trains aktualisiert Branches jetzt wirklich per Rebase; bisher entstand dabei ein Merge-Commit von main im Agent-Branch.

## [1.107] - 2026-11-23
- Der Test für die Variable VALIDATE_TIMEOUT prüft die Doku nur noch im Template; in Projekten schlug er fehl und blockierte den Sync.

## [1.106] - 2026-11-23
- Das Zeitlimit der CI-Prüfung ist jetzt pro Projekt einstellbar (Variable VALIDATE_TIMEOUT, Standard 15 Minuten); ein am Limit abgebrochener Lauf ließ PRs ohne Review und ohne Fix-Runde liegen.
- Der Merge-Train scheitert nicht mehr, wenn im Changelog-Ordner alte, anders benannte Dateien liegen; er behandelt sie als nichts zu veröffentlichen.

## [1.105] - 2026-11-23
- Ein kurzer Fehler der Modell-API im Orchestrator-Lauf lässt den Lauf nicht mehr fehlschlagen; der nächste Lauf versucht es erneut.
- Der Orchestrator-Gate-Schritt bricht nicht mehr ab, wenn GitHub das Abfragen der Läufe wegen des API-Limits ablehnt, sondern überspringt das Ereignis.
- Der Dispatcher schreibt beim Start eines Issues nur noch die Issue-Nummer ins Log, nicht mehr das Modell-Label.
- Die wöchentliche Zusammenfassung läuft wieder durch und bricht nicht mehr nach 10 Minuten ab.
- Ein Review- oder Fix-Lauf, der ohne Ergebnis endet, wird einmal automatisch wiederholt, bevor etwas geparkt wird.
- Der Reviewer nutzt nur noch einzelne Befehle; zusammengesetzte Befehle wurden abgelehnt und führten zu stillen Läufen.
- Der Merge-Train bringt Agent-Branches selbst per Rebase auf den Stand von main, entfernt dabei Merge-Commits und setzt die Commit-Titel auf die aktuelle Version.
- Ein Merge-Commit von main in einem Agent-Branch macht die Formprüfung nicht mehr rot.
- Ein neuer PR schließt einen älteren nur noch, wenn er dieselbe Arbeit enthält (dieselben Dateien oder die Zeile "Supersedes" mit der PR-Nummer).
- Issues werden nach dem Merge ihres PRs automatisch geschlossen.
- Neue Rolle Balancer: Verschiebt eine Änderung gemessene Balance-Werte, legt der Agent die neue Toleranz nach fester Regel selbst fest und begründet sie im PR.
- Die wöchentliche Zusammenfassung wurde nach 10 Minuten vom Zeitlimit abgebrochen; das Limit von 30 Minuten (bereits gemergt) behebt das, andere Workflows brechen sie nicht ab.
- Test sichert Zeitplan, manuellen Start und das 30-Minuten-Limit der wöchentlichen Zusammenfassung ab.
- Ein offenes Issue, dessen Teilschritt schon gemergt ist, bekommt wieder einen Auftrag statt jeden Orchestrator-Lauf als stillen Lauf scheitern zu lassen.
- Ein überfälliger geplanter Lauf wird zuerst automatisch gestartet; ein Issue entsteht nur noch, wenn das nicht hilft.
- Ein vom Status-Lauf angelegtes Issue wird sofort bearbeitet und wartet nicht mehr bis zum nächsten geplanten Orchestrator-Lauf.
- Ein Entwickler-Lauf ohne PR zu einem inzwischen geschlossenen Issue gilt nicht mehr als stiller Lauf und erzeugt kein Folge-Issue mehr.
- Der Rollen-Vorschlag der Wochenzusammenfassung fasst unterschiedliche Fehlschläge nicht mehr fälschlich zu einer Fehlerklasse zusammen.

## [1.104] - 2026-11-20
- Mehrere fertige Änderungen landen jetzt zusammen statt einzeln nacheinander: Der Merge-Zug fasst freigegebene Änderungen an unterschiedlichen Dateien in einem Sammel-PR zusammen und prüft sie einmal gemeinsam.
- Projekte können Template-Releases wieder selbst übernehmen, auch wenn sich dabei Workflow-Dateien ändern; bisher scheiterte der Sync dann am Hochladen.
- Eine zurückgestellte Aufgabe blockiert keine anderen Aufgaben mehr, die dieselben Dateien ändern.

## [1.103] - 2026-11-19
- claude-code-action 1.0.276
- Bootstrap-Doku zu Dependabot und projekteigenen Workflows bei managed_guard
- Projekte mit eigenen Test-Abhängigkeiten (z. B. ha-luxtronik-shi) bekommen Template-Änderungen wieder automatisch: Der Sync installiert jetzt ihre Test-Pakete.
- Die KI-Schritte dürfen weiterhin nur die ausdrücklich erlaubten Werkzeuge benutzen, auch nach dem anstehenden Update der Claude-Action; Korrektur-Runden und Aufräum-Schritte laufen damit unverändert weiter.
- Projekte können Template-Stände wieder sauber übernehmen: Prüfungen, die nur für das Template selbst gelten, laufen dort nicht mehr mit.
- Ein falsch benannter Commit blockiert keinen PR mehr: Die Benennung wird vor dem Hochladen per Skript gesetzt.
- Der Merge-Zug schlägt in Projekten ohne eigene Versionsdatei (z. B. ha-luxtronik-shi) nicht mehr bei jedem Lauf fehl.
- Ein einzelner Aussetzer (z. B. das API-Limit von GitHub) löst keinen Reparatur-Auftrag mehr aus; erst der zweite Fehlschlag derselben Stelle tut das.

## [1.102] - 2026-11-19
- The actions watcher is no longer flagged overdue: every workflow_run delivery now ends as a successful run.
- Pending workflow patches are staged in validate, so check_drift no longer fails workflow-patch PRs in projects with generators.
- The rule keeper installs the CI tools and runs plain make check instead of failing on missing tools.
- Fixed a test of install_tools.sh that failed at random (curl and tar log order).
- Du gibst nur noch Releases frei: Es gibt genau einen Release-PR mit einer kurzen Liste der Änderungen, und die Version steigt pro Freigabe um genau einen Schritt.
- Nichts wartet mehr auf dich: Was hängt, wird zurückgestellt und später automatisch neu versucht; Ungelöstes steht in einer Zeile im Release-PR.
- Issues von Anwendern und Ideen werden automatisch gesichtet, beantwortet und umgesetzt, ohne Label von dir.
- Projekte bekommen Template-Änderungen einmal pro Template-Release statt bei jeder Einzeländerung.
- Ein Aufräum-Agent entfernt wöchentlich, was niemand mehr braucht.
- commit and title names carry the version (V1.101-NAME), run reports go to the job summary

## [1.101] - 2026-11-14
- The actions watcher skips with a warning when `GUARD_KEY` is unset instead of failing every scheduled run.

## [1.100] - 2026-11-14
- A downstream project no longer turns the template's own design studies into implementation issues or closes issues through their `Issue: #N` header (`TEMPLATE_DESIGNS` in `tools/design_origin.py`, delivered by template sync).

## [1.99] - 2026-11-14
- AGENTS.md no longer has a per-project placeholder: the project sentence lives in AGENTS.project.md, so a project needs no override of AGENTS.md.

## [1.98] - 2026-11-14
- Docs: `docs/bootstrap.md` describes the first PR of a project that imports the template (title for `managed_guard`, leave `HANDOVER.md` out, install both apps before `agent-smoke`).

## [1.97] - 2026-11-14
- Template tests no longer assert text in the root README: the README-link check is marked `template_only`, and the operator-switch check reads `docs/variables.md`, so a project can replace its README.

## [1.96] - 2026-11-14
- The fresh-downstream e2e test (`test_acceptance_3`) no longer fails in projects with their own `project.mk`: its scratch copy drops the project-owned extension files before `make check`.

## [1.95] - 2026-11-14
- A project can install its own tools with an optional unmanaged `.agents/install.sh`: `tools/ci/install_tools.sh` runs it once, only the version on the base branch (`origin/main`), before `make check`.

## [1.94] - 2026-11-14
- Template tests that check the template's own files (watch list, fresh-downstream e2e, README design rule, real checks.json, validate.yml shape) are marked `template_only` and no longer fail in downstream projects.

## [1.93] - 2026-11-13
- Dispatcher: a multi-step issue is no longer restarted from the slip of a step that already merged; it waits for the next slip instead of producing an empty run and `needs-human`.

## [1.92] - 2026-11-13
- Unblocker: a developer run whose step already landed on main is restarted by script (class 1) instead of being sent to Daniel as an owner decision.

## [1.91] - 2026-11-13
- Dispatcher: a one-line prose slip (`Slip. Goal: ... Files: a.py. Model: haiku.`) is read; before, only a `Files:` line at the start of a line counted, so such issues were never started.

## [1.90] - 2026-11-13
- managed_guard: every part of a split template sync (`Template sync <sha> part 2a`, `part 2b-1`, ...) is exempt like part 1, not only part 1.

## [1.89] - 2026-11-13
- Failure watch: a security review cancelled by a newer run of the same branch (cancel-in-progress) no longer opens a failure issue.

## [1.88] - 2026-11-12
- A settled dev run (merged PR, nothing left) now closes the issue as well as dropping agent:dev, so the dispatcher cannot restart it in a loop.

## [1.87] - 2026-11-12
- A dev run without a PR on an issue that already has a merged PR now drops agent:dev instead of retrying and opening a stuck-run issue.

## [1.86] - 2026-11-12
- The orchestrator changes its body files with Edit instead of a denied sed call.

## [1.85] - 2026-11-12
- A silent developer or fix run retries once by itself (fix: the task restarts from main) and then becomes one signed prio:1 issue for the agents instead of needs-human.

## [1.84] - 2026-11-12
- A PR title over 100 characters is cut at a word boundary by script instead of parking the PR with Daniel; the fix run's silent-run note now knows the author app and can offer a restart.

## [1.83] - 2026-11-12
- Developer and fix runs may pipe into head, tail, grep, sort, wc and jq (read-only filters; both runs already have python3).

## [1.82] - 2026-11-12
- The orchestrator writes long issue and comment bodies to `.agent-out/` (its only writable path) instead of a denied `/tmp` file.

## [1.81] - 2026-11-12
- Pipeline canary: a signed haiku issue after merges to workflows/tools, a 45 min check that names the stage where the chain stopped.

## [1.80] - 2026-11-12
- The developer model is chosen by script from the slip: haiku by default, sonnet for workflows, CI, trust or guard tools, CODEOWNERS and design docs, or after a failed round; a `Model:` line is only a hint.

## [1.79] - 2026-11-12
- Failure watch: a red validate run on a PR branch no longer opens or reopens a failing-workflow issue; only main does.

## [1.78] - 2026-11-12
- Automerge also runs when agent-security-review completes, so a security-review success that arrives after the approval no longer leaves the PR waiting.

## [1.77] - 2026-11-12
- The downstream e2e tests run their inner make check without the PR_*, GH_* and GITHUB_* variables of the outer CI run.

## [1.76] - 2026-11-12
- workflow-apply finds the security-approved agent PRs itself; the review run's branch name is always the default branch.

## [1.75] - 2026-11-12
- Validate checks an agent PR with its pending workflow patch applied, so the security review can start.

## [1.74] - 2026-11-12
- Decision record 0016 on the safety boundary (design 0017 step 7) and README entries for `agent-refs.json` and `DEV_SHELL`.

## [1.73] - 2026-11-12
- Repo variable `DEV_SHELL=free` gives developer and fix runs a free shell (bare `Bash`) with the deny settings kept; unset keeps the command list (design 0017 step 6).

## [1.72] - 2026-11-12
- The orchestrator model step is comment-only: no Edit, Write, git or make, and its app token has no contents scope. HANDOVER.md is committed and pushed by a script step.

## [1.71] - 2026-11-12
- The security reviewer is told which Bash forms it may use, so it no longer stops without a verdict after a denied piped command.

## [1.70] - 2026-11-12
- Background scripts (status, failure watch, orchestrator gate, dispatch) skip a tick while the GitHub API budget is low, a rate-limited run no longer becomes a failure issue, and agent runs read failed run logs through `tools/run_log.py`.

## [1.69] - 2026-11-12
- `tools/outside_intake.py`: script core of the outside intake (owed state per thread, author-app markers, cursor, daily run caps); no workflow or model step yet.

## [1.68] - 2026-11-12
- The answer receiver accepts a multi-line evidence quote when the owner comment uses CRLF line breaks; evidence is still checked as an exact, case-sensitive quote.

## [1.67] - 2026-11-12
- The orchestrator parks items with Daniel through `agent_guard.py park`, which refuses a note without a valid decision marker (#416).

## [1.66] - 2026-11-12
- Developer and fix runs are told that workflow changes are allowed and travel as a patch, so they no longer stop on old refusal comments.

## [1.65] - 2026-11-12
- The dispatcher restarts an agent:dev issue parked with `Waiting for #N` once #N is closed (no run in progress); while #N is open it holds no dev slot.

## [1.64] - 2026-11-12
- Agent workflow changes no longer stall: they travel as a patch file and are applied by script after the security review.

## [1.63] - 2026-11-12
- The version bump check test no longer fails on the release PR, where CI sets PR_HEAD_REF to release/next.

## [1.62] - 2026-11-12
- The merge train releases through a `release/next` pull request instead of pushing the release commit to main.

## [1.61] - 2026-11-12
- `tools/failure_watch.py`, `tools/actions_watch.py`: a failed `agent-dev` or `agent-fix` run that stopped at its `--max-turns` cap after a successful result (log: `reported a successful result after N turns, exceeding the configured maximum of M`) opens no failure issue and is not restarted; the run report prints the turn count (#562, Refs #439).

## [1.60] - 2026-11-12
- The dispatcher starts the first issues with a slip from the whole startable list, so slip-less issues ahead no longer take the free slots (#552).

## [1.59] - 2026-11-12
- Read-only gh calls in the liveness, unblocker, orchestrator gate and status tools retry transient failures twice and report stderr on the final error (#548).

## [1.58] - 2026-11-12
- The design split writes `Depends on:` with the final steps into the source issue, so a merged design no longer restarts its source issue (#544).

## [1.57] - 2026-11-12
- Judging model steps (review, security review, scout, unblocker, answer-receiver) are pinned read-only by `tests/test_judge_boundary.py` (design 0017, step 4).

## [1.56] - 2026-11-12
- `.github/workflows/agent-dev.yml`, `.github/workflows/agent-fix.yml`: the model step's token no longer has `workflows` or `actions` write, so a dev or fix push that changes `.github/workflows/` is refused and the run reports it on the issue or PR for Daniel; the CI trigger and the failed-log fetch use their own short-lived `actions` token (#539, Refs #421).

## [1.55] - 2026-11-12
- `.github/rulesets/agent-refs.json` confines branch creation, update and deletion to `agent/**` (plus the default branch), and `agent-tags.json` blocks tag creation for the app token (design 0017 step 2, #538).

## [1.54] - 2026-11-12
- `tools/run_stats.py denied [DAYS] [DIR]`: permission denials per workflow summed from saved execution files (design 0017 step 1, #537).

## [1.53] - 2026-11-12
- Projects add a make hook, rules, required checks and tool pins in four unmanaged files (`project.mk`, `AGENTS.project.md`, `.agents/checks.json`, `.agents/tool-pins.env`) instead of overriding managed files (design 0016).

## [1.52] - 2026-11-12
- Template tests moved to `tests/agent/` with their conftest; the managed prefix is `tests/agent/`, so `tests/` is free for project tests.

## [1.51] - 2026-11-12
- Required checks: `tools/ruleset.py build` writes the template ruleset plus the project's checks from `.agents/checks.json`; `status` reads the same set. `.agents/checks.json` is owned by Daniel (CODEOWNERS).

## [1.50] - 2026-11-12
- Tests pin the job names (`validate`, `changes`, `agent-smoke`) and triggers of `validate.yml`, which the required checks report under.

## [1.49] - 2026-11-12
- Test scoping accepts `tests/agent/` (template tests) and a project `tests/` tree side by side.

## [1.48] - 2026-11-12
- Projects can pin RUFF, ZIZMOR and ACTIONLINT in an optional `.agents/tool-pins.env` (`NAME=version` lines); any other line or name fails `install_tools.sh`.

## [1.47] - 2026-11-12
- CLAUDE.md imports `AGENTS.project.md` after `AGENTS.md`; projects put their rules there (new, unmanaged, empty by default) instead of overriding AGENTS.md (design 0016 step 2).

## [1.46] - 2026-11-12
- Makefile: `make check` runs `project-check` last; projects add its recipes in an optional `project.mk` instead of overriding the Makefile (design 0016).

## [1.45] - 2026-11-12
- The overlap guard no longer defers slips because of a `risk:security` PR that waits only for the owner (`needs-human` or approved head), nor because of that PR's own slip (#521).

## [1.44] - 2026-11-12
- `tools/actions_watch.py`: the sweep parks a restarted agent issue (`stalled:1`, then `needs-human`) only when the newest failed agent run was created after the `stalled:1` label (issue timeline). An older failed run, or a missing label event, waits for the restart's own run (design 0012 step 3, #508).

## [1.43] - 2026-11-12
- Task issues and their PR titles carry a short upper-case task ID (`NAMES: summary`); a PR whose linked issue has an ID must start its title with it (`check_pr_form`).

## [1.42] - 2026-11-12
- A denied tool call that the allow list does not cover opens one signed issue in the template repo (fixed text, capped per workflow, bumped by the next run); the source issue waits with `Depends on:` instead of needs-human, and a denied protected path still gets the note (#416, #489).

## [1.41] - 2026-11-12
- A denial note offers a retrigger ("ja") only after the allow list, the role file or the slip changed; a denied protected file (CODEOWNERS, judge settings) never gets one; the same call denied twice sets restart:1 and unblock:1; an owner answer to a question without a decision marker goes to the orchestrator (label owner-answer) instead of being guessed (#416, #488).

## [1.40] - 2026-11-12
- GUARD_KEY is no longer in any step that runs git in the agent checkout: the guard tools are fetched in a key-free step, and only the script step that runs `agent_guard.py` or `run_report.py` gets the key (#487).

## [1.39] - 2026-11-12
- The failure watch also closes open `<workflow> / - / -` issues when the last run was a cancelled run without any job and a newer run exists (#484).

## [1.38] - 2026-11-12
- Template sync docs: the developer role merges only the conflicted files of a sync; README, README.de and decision 0007 describe the scripted sync (design 0014, #414).

## [1.37] - 2026-11-12
- Template sync: an end-to-end test on a real template and downstream git repo: apply and materialize with conflicts, a sync without conflicts, a judge-settings sync with no model, and a fresh downstream `make check`.

## [1.36] - 2026-11-12
- Developer run for a template sync issue also writes the three versions of each conflicted file (`tools/template_sync.py materialize`) into `.template/`: `<path>.ours`, `<path>.base`, `<path>.theirs`.

## [1.35] - 2026-11-12
- Template sync: the daily poll applies managed template changes by script in one PR (`TEMPLATE_SYNC_APPLY`, default on). The build job holds read access only, the publish job pushes; conflicts still go to the developer as a part 1 PR and issue.

## [1.34] - 2026-11-12
- Template sync: `tools/template_sync.py apply` ports clean template files and three-way merges overridden ones on a checkout, in one commit; `materialize` writes the three versions of a conflicted file for the developer. Conflicts make a `part 1` PR that leaves `synced_sha` unchanged.

## [1.33] - 2026-11-12
- Template-only tests (`template_only` marker, `tests/conftest.py`) and `tools/check/check_version_bump.py` are skipped in downstream projects (`.agents/template.json` present); `managed_guard.py check` stays active (#476).

## [1.32] - 2026-11-12
- `TEMPLATE_SYNC_MODE` now defaults to `all`: every template version produces a sync PR; set `version` to keep the version gate.

## [1.31] - 2026-11-12
- A design study is required only when a change touches who or what is trusted, token or app permissions, CODEOWNERS paths, or what leaves the repo; other big or multi-PR work starts directly with a split in the issue.

## [1.30] - 2026-11-12
- Review rounds count only findings (owner decision 2026-11-12, #469): an approved head gives its round back (`agent_guard.py refund`), a red CI from PR form or `VERSION`/`CHANGELOG.md` counts no round and gets one fix run per PR (`form-failure`, label `formfix`; a second one counts a round), a conflict with main gets one uncounted fix run per head (`conflict:<sha7>`), a silent fix run on a green, approved PR is only logged, and `status.py` removes `needs-human` from a green, approved PR without CODEOWNERS paths. AGENTS.md (Review rounds) says so. Security follow-up: `release_settled` reads the paginated `pulls/N/files` with renamed-from paths and keeps `needs-human` when the list may be cut off; a `risk:security` PR gives its round back only after the security approve of the head.

## [1.29] - 2026-11-12
- `tools/release_fragments.py`, `tools/train.py`, `tools/check/check_version_bump.py`, `changelog.d/`: a PR no longer edits `VERSION` or a version heading; it adds `changelog.d/<issue>.md` (optional `step: x|y`). After the merge the train, as the one writer, assigns the next version per fragment, writes the `CHANGELOG.md` section and pushes one commit to main. `tools/rebump.py` and its train call are removed (#468).

## [1.28] - 2026-11-12
- The version check fails a PR whose new version already has a tag or is not above the highest tag (pre-releases sort before the final version).
- `tools/check/check_version.py --next minor|patch|major` prints the next version after the highest tag; roles take versions from it, not from memory.

## [1.27] - 2026-11-12
- The unblocker workflow also accepts runs started by the approver app, so a `needs-human` label set by that app gets a verdict again (#457).

## [1.26] - 2026-11-12
- `tools/liveness.py`: `watch.yml` is a scheduled workflow (60 min), so the status run raises the signed `Overdue scheduled run: actions watcher` issue when the watcher is dead; the watcher already watches `status` (mutual watch, design 0012 step 5, #430).

## [1.25] - 2026-11-12
- `tools/actions_watch.py`, `watch.yml`: the sweep self-heals. Fallback `agent:dev` on signed watch issues only while the orchestrator is unhealthy and `MAX_DEV` has room; one restart of failed agent work (`stalled:1`, then `needs-human` with the German note); `Kicked: n` counter in the signed `Unstarted run: orchestrator` issue, `needs-human` at 2. Unsigned or foreign-author issues are never touched (design 0012 step 3, #429).

## [1.24] - 2026-11-12
- The status issue shows a "Flow, last 24 h" block (lead time, slowest stage, model runs per merged PR, share needing the owner) from `tools/flow.py`; one CSV row per merged PR is uploaded as the `flow-metrics` artifact (#420).

## [1.23] - 2026-11-12
- Design split issues are created by `tools/design_split.py` (workflow `design-split`) when a design merges; section 8 of a design has a fixed format that `make check` parses; orchestrator prompt step 1b is removed (#417).

## [1.22] - 2026-11-12
- The release PR title is shortened to a version range when the version list would exceed the 100 character title limit.

## [1.21] - 2026-11-12
- agent-fix no longer fails when the PR is merged and its branch deleted between the prepare and fix jobs: the fix job re-checks that the PR is open and skips checkout and agent otherwise (#311).

## [1.20] - 2026-11-12
- `tools/failure_watch.py`, `tools/actions_watch.py`: a cancelled run whose job never started (no job, or no step ran) is expected when a newer run of the same workflow exists: no issue, no rerun. Open `<workflow> / <job> / cancelled` issues whose last run is expected are closed (#482, Refs #440).

## [1.19] - 2026-11-12
- `tools/template_apply.py`: step 1 of the template sync by script (design 0014): plan, path guard (relative managed paths only), three-way merge through `git merge-file` (a conflict leaves the file untouched), write and delete for clean files. Not wired into a workflow yet (#475, #414).

## [1.18] - 2026-11-12
- `strip-attribution.yml`, `tools/strip_attribution.py`, `tools/attribution.py`: tool attribution footers are removed from PR and issue bodies by a script (saved only when changed); `check_pr_form.py` shares the pattern list, keeps the rule for commit messages and judges the live body; the reviewer no longer reports a body footer (#471).

## [1.17] - 2026-11-12
- `.github/workflows/watch.yml` and `tools/actions_watch.py`: a failed, timed-out, cancelled or startup-failed run of any other workflow is rerun once (attempt 1, startup failure or never-started job) or opens/updates the signed `Failing workflow:` issue; a 30 min sweep catches undelivered events; `DRY_RUN` writes nothing (design 0012 step 2, #428).

## [1.16] - 2026-11-11
- `orchestrator.yml` prompt and role: `gh variable` and `gh secret` are named as not allowed, and the DISPATCH value is given in the prompt. A read of a repo variable was denied and ended a run without action as silent (run 43120189065, #313).

## [1.17] - 2026-11-11
- `tools/idea_route.py`: general router. `issue --number N` moves a project issue whose `Files:` line (or guard title: `Failing workflow:`, `Denied command in`, `Overdue scheduled run:`) touches only managed paths (minus overrides) to the template with a back link and a comment; mixed slips are asked to split; `check --number N` exits 3 when `agent:dev` must not be set. Skips with a log line without `TEMPLATE_GH_TOKEN` (#418; token and workflow wiring open, #117).

## [1.15] - 2026-11-11
- `risk.yml`: `cancel-in-progress: false`. The `pull_request_target` and `pull_request_review` runs for one PR share a concurrency group and cancelled each other within a second (#441, #459).

## [1.16] - 2026-11-11
- `tools/failure_watch.py`: an `orchestrator.yml` run cancelled while a newer run exists (pending run displaced in the concurrency group, with or without steps) is an expected cancel, no failure issue (#440).

## [1.14] - 2026-11-11
- `tools/train.py`: a DIRTY approved PR whose only conflicts are `VERSION` and `CHANGELOG.md` is re-bumped with `tools/rebump.py`, rebased onto main and force-pushed with lease, with no agent-fix run; any other conflict keeps the agent-fix path (design 0013 step 2, #450, closes #406).

## [1.13] - 2026-11-11
- `tools/rebump.py`: for a PR whose only conflicts with main are `VERSION` and `CHANGELOG.md`, re-bumps `VERSION` on top of main (x or y step) and moves the PR's changelog lines under the new heading; any other conflicting file is refused (design 0013 step 1, #449).

## [1.12] - 2026-11-11
- `orchestrator.yml`: comments by the author app no longer start an orchestrator run (they displaced pending runs, which ended `cancelled`; #440).

## [1.11] - 2026-11-11
- `.github/workflows/dispatch.yml` runs `tools/dispatch.py` on issue, comment, merge and hourly events when repo variable `DISPATCH` is `on` (default off). With it the orchestrator model only gets issues without a slip (`needs_slip`) and a due handover (`handover_due`), and a merged PR no longer wakes it (design 0015 step 4, #415).

## [1.10] - 2026-11-11
- `tools/slip.py` and `tools/dispatch.py`: model-free start of trusted, unblocked issues that already carry a `Files:` slip, and `agent:dev` removal after a merge; `prefilter.start_state()` is the shared slot and start-list computation (design 0015 steps 1 to 3, #415). Not wired into a workflow yet.

## [1.9] - 2026-11-11
- `tools/trusted_issues.py`: the signed `Unstarted run: ` issue family is trusted like the other guard issues (design 0012 step 4, #427).

## [1.8] - 2026-11-11
- `tools/failure_watch.py`: cancelled runs and startup failures are watched too (a cancelled job that never started is class `cancelled`); expected cancels (agent-review, validate.yml with a newer run of the branch) open no issue; the caller passes its own workflow file, `tools/status.py` passes `status.yml` (design 0012 step 1, #426).

## [1.7] - 2026-11-11
- Orchestrator starts every unblocked issue that fits the free slots in one run (`start` output of `tools/prefilter.py`); parked (`needs-human`) and done `agent:dev` issues no longer hold a slot. Default caps `MAX_DEV` 4 and `MAX_PRS` 5 for every repo.
- Design split issues run in parallel; a body line `Depends on: #N` (`tools/deps.py`) holds an issue back until #N is closed.
- Orchestrator: issue edits by the author app (status issue updates) no longer start a run; each one replaced a pending label or dispatch run, which GitHub then cancelled.

## [1.6] - 2026-11-11
- `tools/status.py` and `tools/train.py`: a PR's CI state (red, running) counts only the checks that `main.json` requires; a red or running non-required check no longer holds the train, and the status issue lists it as "red but not required" (#405).

## [1.5] - 2026-11-11
- `tools/check/check_budget.py` and `docs/budgets.json`: size caps for `AGENTS.md` and `.agents/roles/*.md`; growth past a cap fails `make check`, shrinking never does (#407).

## [1.4] - 2026-11-11
- Reviewer: from round 2 it reads only the delta since the last reviewed head (`tools/review_delta.py`, `.review/delta.diff`) plus its earlier findings; round 1, a rebase or a compare error keep the full diff (#404).

## [1.3] - 2026-11-11
- `tools/orchestrator_gate.py`: skipped runs no longer debounce the `approved` label trigger (#402).

## [1.2] - 2026-11-11
- `tools/design_parents.py`: a hand-written split issue titled `Design NNNN` now links to its design study, so the study closes when its split issues are done (#400).

## [1.1] - 2026-11-11
- `template-sync.yml` polls daily, gated by the template `x` version; `force` input and `TEMPLATE_SYNC_MODE=all` skip the gate.

## [1.0] - 2026-11-11
- First template version: `VERSION`, bump check for managed paths (`.agents/managed.json`), `x.y` accepted by `check_version.py`.
Sync: first versioned template; downstream repos record `synced_version` from here on.
