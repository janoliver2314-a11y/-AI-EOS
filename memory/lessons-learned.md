# Lessons Learned

Structured record of bugs and mistakes, per `CLAUDE.md` §15. Every entry
follows the same shape: Root Cause, Why It Happened, Solution, Preventive
Rule, Similar Situations. Search this file before writing new code in an
unfamiliar area — never knowingly repeat a documented mistake.

Entries are numbered `LL-NNNN`, sequential, never renumbered or deleted.

---

### LL-0001 — Untrusted webhook payloads must be authenticated before parsing

- **Root Cause**: A hypothetical/example webhook handler pattern parsed and
  acted on payload fields before verifying the request's signature,
  meaning an attacker-controlled payload could influence behavior before
  authenticity was established.
- **Why It Happened**: Signature verification is easy to treat as "one more
  step" and insert after the main logic is written, rather than designing
  it as the first gate.
- **Solution**: Established the rule that signature/authenticity
  verification must be the first operation in any external-input handler,
  before deserialization or field access.
- **Preventive Rule**: Added to `docs/standards/security.md` and
  `docs/volumes/07-security.md`: verify authenticity before parsing content
  for any externally-triggered handler (webhooks, callbacks, uploads).
- **Similar Situations**: Any future webhook receiver, OAuth callback, or
  file upload handler — check `docs/standards/security.md` before merging.

---

### LL-0002 — Supervisor-managed persistent services don't inherit shell-exported env vars

- **Root Cause**: A CLI tool's "install as a persistent service" flow
  (Headroom's `install apply`, preset `persistent-service`) builds the
  service's runtime environment from a fixed manifest dict baked into a
  launchd-style service definition, not by inheriting whatever the calling
  shell had exported. Exporting `HEADROOM_REQUIRE_RUST_CORE=false` before
  running the installer had zero effect on the resulting service.
- **Why It Happened**: Assumed all subprocess-spawning code paths inherit
  `os.environ` from the caller (true for a plain `Popen` with no explicit
  `env=`), without checking that this specific path serializes a fixed env
  dict into a service definition that starts fresh at every future boot,
  decoupled from whichever shell happened to run the installer.
- **Solution**: Confirmed inheritance actually works on the code path this
  tool uses day-to-day (a hook-invoked subprocess, not the persistent-service
  path), then set the variable in a persistent location any interactive
  shell — and anything it later spawns — picks up automatically (`~/.zshrc`).
- **Preventive Rule**: Before relying on an exported shell variable to
  configure a background/persistent service, check whether the installer
  builds that service's environment from a fixed dict (grep the tool's
  source for `env=` / `os.environ.copy()`) rather than assuming inheritance.
  If it's a supervisor-managed service (launchd, systemd, Windows service,
  Docker `--restart`), the env must be baked into the service definition
  itself or set via a documented tool flag — a shell export will not reach it.
- **Similar Situations**: Any tool offering a "run as a service"/"persistent
  daemon" install mode — check where that mode actually reads its
  environment before assuming normal shell inheritance.

### LL-0003 — A successful `pip`/`pipx install` doesn't guarantee an advertised native component is present

- **Root Cause**: Installed a Python package (`headroom-ai`) that advertises
  a compiled Rust extension for accelerated behavior. On a platform with no
  prebuilt wheel (Intel macOS), pip/pipx silently resolved a fallback
  `py3-none-any` (pure Python) wheel with exit code 0 — no warning the
  native extension was missing. The gap only surfaced later, as a runtime
  crash when the app tried to import the absent extension.
- **Why It Happened**: Treated "install succeeded" as equivalent to "full
  capability available," without checking the installed wheel's platform
  tag or importing the native module before relying on it.
- **Solution**: Confirmed the gap by inspecting the downloaded wheel
  filename (`*-py3-none-any.whl` = no compiled code) and by reading the
  package's own source for how it handles a missing native module, then
  used its documented degraded-mode opt-out rather than continuing to fight
  a from-source build that hit further unrelated platform gaps.
- **Preventive Rule**: After installing a package that advertises a
  compiled/native-accelerated component, check the installed wheel's
  platform tag (`py3-none-any` means no native code) or explicitly import
  the native module before assuming full functionality — especially on
  platforms (Intel macOS, uncommon Linux archs) vendors commonly
  deprioritize for prebuilt binaries.
- **Similar Situations**: Any Python package with a Rust/C/C++ extension
  (tokenizers, pydantic-core, ML-adjacent libraries) installed on a
  non-mainstream platform — verify before assuming.

### LL-0004 — Homebrew install can fail on root-owned leftover directories from a prior install

- **Root Cause**: A first `brew install <formula>` failed with a
  permissions error on `/usr/local/share/zsh/site-functions` (and its
  parent), owned by `root:wheel` from a previous, unrelated Homebrew
  installation on the same machine — even though Homebrew itself had just
  been freshly (re)installed.
- **Why It Happened**: Assumed a fresh Homebrew install implies a fully
  clean, correctly-owned `/usr/local` tree; didn't check for stale
  root-owned artifacts left behind by an earlier Homebrew setup.
- **Solution**: `sudo chown -R <user> /usr/local/share/zsh
  /usr/local/share/zsh/site-functions`, then retried — the install worked
  immediately after.
- **Preventive Rule**: When a Homebrew install fails with a "not writable
  by your user" error right after installing/reinstalling Homebrew, check
  ownership of the exact paths named in the error (`ls -ld <path>`) rather
  than assuming a broken installer — it's almost always leftover root
  ownership from an earlier Homebrew instance.
- **Similar Situations**: Any machine that previously had Homebrew
  installed via `sudo` or a different user account — expect ownership
  mismatches in shared prefix directories (`/usr/local/share`,
  `/usr/local/etc`, `/usr/local/var`) on reinstall.

### LL-0005 — Low-code workflow nodes' "simplified" output field names/casing must be verified from real execution data, not assumed

- **Root Cause**: An n8n workflow (LNC dashboard's auto-log workflow) read
  `msg["to"]` / `msg["from"]` (lowercase) to extract recipient/sender, but
  the Gmail Trigger node's simplified output actually keys these fields as
  `"To"` / `"From"` (capitalized). Every extraction silently returned an
  empty string, so none of the workflow's Sheet-writing branches (Sent/FU1/
  FU2/Replied) ever matched a row. The workflow could never have auto-logged
  a real send or reply since the day it was built.
- **Why It Happened**: The field names/casing were assumed rather than
  checked against actual execution output, and nothing forced a check —
  existing tracker rows were already populated by a one-off manual backfill,
  not by this trigger path, so the workflow's total non-functionality
  produced no visible symptom. It was only caught by deliberately inspecting
  execution data during unrelated testing (a manual test send that got
  labeled but never appeared in the tracker).
- **Solution**: Corrected all 4 label branches to read `"To"` / `"From"`
  matching the trigger node's actual output, verified against real execution
  data rather than documentation or adjacent code.
- **Preventive Rule**: When building or modifying a low-code workflow
  (n8n, Zapier, Make, etc.) against a node's "simplified"/flattened output,
  verify the actual field names and casing from real execution data (via the
  platform's execution history/API, or by running the node once and
  inspecting output) before writing matching/extraction logic against them.
  Do not assume field names from documentation, memory, or adjacent code
  that was itself never validated against a live run.
- **Similar Situations**: Any workflow-builder node advertised as
  "simplified output" (Gmail, Slack, Notion, Airtable triggers/actions in
  n8n/Zapier/Make) — these simplification layers are undocumented or
  under-documented and can differ from the underlying API's field casing.
  Also applies to any integration code copied from one node/branch to
  another without re-verifying the new node's actual output shape.

### LL-0006 — n8n Code node execution mode and HTTP node concurrency are not what they look like

- **Root Cause**: Two related, silent low-code execution-model bugs, found
  while building an n8n workflow that discovers records via an external API
  and writes new rows into a Google Sheet:
  1. A Code node with no explicit `mode` set defaults to "Run Once for All
     Items," not "once per item." Code written assuming
     `$input.first().json` refers to "the current item" (per-item
     semantics) instead silently only ever processes the *first* item of
     the whole batch on every logical iteration, discarding the rest with
     no error — the node still reports success.
  2. An HTTP Request node given multiple input items fires them **in
     parallel by default**, not sequentially. When those parallel calls
     each read-then-write a shared resource (here: "find the next blank
     row, then write it"), they race: all read the same stale state, and
     only the last writer's data survives. This produced actual data loss
     — 13 of 14 genuinely discovered records were silently overwritten in
     one run, with the workflow still reporting success. The node's
     "batching" option (`batchSize: 1`) was tried as a fix and did **not**
     resolve the race in practice — confirmed empirically, not assumed.
- **Why It Happened**: Both defaults are internally consistent with how
  the platform is documented, but contradict the mental model a developer
  coming from ordinary sequential/per-item scripting brings by default.
  Nothing about the node's configuration UI or a quick glance at the code
  makes the batch-vs-per-item distinction, or the parallel dispatch,
  obvious — it only surfaces by inspecting real execution data
  (item counts per node run) after a live test.
- **Solution**: For per-item logic, set the Code node's mode explicitly to
  "Run Once for Each Item" and use `$json`/`$input.item.json` (not
  `$input.first()`) to reference the current item. For a group of writes
  that must land in contiguous/shared state (e.g., appending N new rows),
  eliminate the race structurally instead of trying to force serial
  HTTP dispatch: compute every write's target position once, up front,
  from a single read, then issue **one atomic batch write** covering all
  of them, rather than N separate calls that each independently resolve
  "the next" position.
- **Preventive Rule**: Before trusting any low-code (n8n/Zapier/Make)
  multi-item logic, verify empirically via the platform's execution
  history/API — check how many times each node actually ran and how many
  items it actually saw — rather than assuming batch-vs-per-item mode or
  request concurrency from the node's visual layout. Never let N
  concurrently-dispatched steps each independently read-then-write a
  shared/contiguous resource (a "next available slot," a running counter,
  a next-row scan); collapse them into one atomic operation instead.
- **Similar Situations**: Any n8n/Zapier/Make workflow with a Code/Function
  step processing a fan-out of items (search results, API pagination,
  webhook batch payloads) — verify the node's actual per-run item count
  before trusting `.first()`/`.item()`-style item access. Any workflow step
  that calls another webhook/workflow N times to each "find and claim" a
  slot in a shared spreadsheet, queue position, or counter — this is a
  race by default in any platform that parallelizes multi-item HTTP calls,
  not specific to n8n or Google Sheets.

### LL-0007 — Project bootstrap template shipped a tracked runtime-telemetry file, committed into every new project

- **Root Cause**: `Workspace/Bootstrap/template/` (the source `create-project.sh`
  copies into every new `Projects/<name>/`) included a pre-existing
  `.claude-flow/data/pending-insights.jsonl` file with no matching
  `.gitignore` entry. The template's own `.gitignore` covered `node_modules/`,
  build output, `.env`, and `.DS_Store`, but not tooling-runtime state.
  `create-project.sh`'s initial `git add -A && git commit` therefore committed
  this file into every bootstrapped project from its very first commit, and a
  later broad `git add -A` in one such project (NCLEX AI Platform) nearly
  staged further session-noise appended to it before being caught by
  inspecting `git diff --cached` prior to committing.
- **Why It Happened**: The template's `.gitignore` was written for
  general-purpose build/dependency artifacts and never audited against what
  the local Ruflo/claude-flow tooling itself writes into a project directory
  at runtime. A tool-local data directory looks like ordinary project content
  to `git add -A` unless explicitly excluded.
- **Solution**: Added `.claude-flow/` to `Workspace/Bootstrap/template/.gitignore`
  (fixes every future bootstrap) and to the already-bootstrapped NCLEX AI
  Platform project's `.gitignore`, with `git rm --cached` to untrack the file
  that had already been committed there.
- **Preventive Rule**: Before trusting a broad `git add -A` (especially a
  project's first commit, or any bootstrap/scaffold script that automates
  one), run `git status`/`git diff --cached` and check every staged path
  against what local tooling writes at runtime (`.claude-flow/`, similar
  agent/framework state dirs) — don't assume a scaffold template's
  `.gitignore` already accounts for tool-local state just because it covers
  common build artifacts.
- **Similar Situations**: Any new project bootstrapped before this fix landed
  (check `git ls-files | grep claude-flow` in each); any future addition of a
  new local tool/agent framework that writes its own state directory into
  project roots — audit `Workspace/Bootstrap/template/.gitignore` when that
  happens rather than waiting to catch it per-project.

### LL-0008 — TDD RED runs execute the unguarded code path; denial tests aimed at real data mutated the live dev DB

- **Root Cause**: An implementation plan's access-control denial tests (expect
  403 on every route) used a REAL seeded row id in their requests. During the
  TDD RED step — run deliberately before the gate exists — the requests hit
  the ungated handlers, which executed fully: a published question in the live
  local database got its content overwritten and its workflow stage moved.
  Nothing failed loudly; the damage surfaced only later, during browser
  verification, as a mysteriously un-published, mangled row in the review
  queue.
- **Why It Happened**: The plan author reasoned "the gate fires before handler
  logic, so the id doesn't need to exist" — true only AFTER the gate exists.
  The RED half of the TDD cycle runs the same requests against the pre-gate
  code, where they are ordinary, fully-privileged mutations. Integration tests
  against a live dev DB made those mutations real.
- **Solution**: Restored the DB from seed (`supabase db reset`), re-ran the
  full suite against the clean DB to prove the now-gated tests touch nothing,
  and changed the denial tests to a nonexistent id so even ungated handlers
  cap the blast radius at a 404 (NCLEX AI Platform commit c0a21c2).
- **Preventive Rule**: Negative/denial tests (401/403/404 assertions) must
  never aim mutating requests at real data ids — use ids that cannot resolve.
  When writing a plan's RED step, ask "what do these requests do against the
  CURRENT code, where the feature doesn't exist yet?", not just against the
  finished code.
- **Similar Situations**: Any auth/authz feature TDD'd with integration tests
  against a live datastore; rate-limit or validation tests whose requests
  would succeed destructively if the limiter/validator isn't wired yet; any
  test suite that borrows "convenient" seed rows as request targets for
  requests that are supposed to be rejected.

### LL-0009 — A degraded Docker Desktop needs a restart AND ancillary-service exclusion; `supabase start` fails the whole stack on one unhealthy container

- **Root Cause**: A `supabase db reset` aborted mid-run on a transient
  container health-check blip, leaving the local DB empty. Retrying while
  Docker Desktop was already resource-degraded made it worse: `supabase
  stop`/`start` began timing out and `docker exec` threw `setns` errors. Even
  a full Docker Desktop restart (`pkill -9` the `com.docker.*` + `Docker
  Desktop.app` processes, then `open -a Docker`) did not restore a working
  stack, because `supabase start` tears the ENTIRE stack down if ANY single
  container is unhealthy — and the ancillary `postgres-meta` and `studio`
  containers reliably fail their health checks on a cold Docker boot, taking
  the healthy `db`/`rest`/`kong` down with them.
- **Why It Happened**: Two compounding wrong assumptions. (1) "Just re-run the
  reset" (a prior, milder lesson) — insufficient once Docker itself is
  degrading, not just flapping once. (2) `supabase start` is all-or-nothing on
  health: a slow-to-warm optional service (studio/pg_meta) is treated
  identically to a broken essential one, so the services you don't even need
  for the task can block the ones you do. After a hard `pkill`, Docker
  Desktop's VM can also take 10+ minutes (and sometimes a GUI-level restart)
  to become ready — the daemon socket accepts connections but `docker version`
  hangs until the Linux VM finishes booting, which reads as "still wedged."
- **Solution**: Restart Docker Desktop, wait (patiently, or restart it again
  from the menu bar) until `docker version` returns a server version, then
  start Supabase with the non-essential services excluded:
  `supabase start -x studio,postgres-meta,imgproxy,edge-runtime,logflare,vector,supavisor`
  (valid exclude names: edge-runtime, gotrue, imgproxy, kong, logflare,
  mailpit, postgres-meta, postgrest, realtime, storage-api, studio, supavisor,
  vector). That brings up just db+rest+kong — everything a
  reset/verify/review path needs — after which `supabase db reset` runs
  cleanly and the seed applies.
- **Preventive Rule**: For local-Supabase-on-Docker verification, don't fight
  a degraded stack service-by-service: restart Docker Desktop, then start
  Supabase with `-x` excluding the ancillary services and only run `db reset`
  against the minimal db+rest+kong set. Treat a hung `docker version` after a
  hard kill as "VM still booting," not "still broken" — give it minutes, or
  restart Docker Desktop from the GUI.
- **Similar Situations**: Any local dev stack whose orchestrator gates startup
  on all-container health (Supabase CLI, some docker-compose healthcheck
  setups) — exclude/omit the services the task doesn't need rather than
  waiting on their flaky health checks; any workflow that hard-kills Docker
  Desktop and then races its VM boot. Reinforces the NCLEX AI Platform
  Docker-wedge notes.

### LL-0010 — A once-only / idempotency guard must be reset on the failure path, or a transient error becomes a permanent dead-end

- **Root Cause**: A React "finish the exam" action (`endExam`) set a
  `endingRef` guard `true` on entry to prevent a double-fire (two call sites
  — last-answer submit and the countdown's expiry — could race), but the
  `catch` block never reset it. When the finishing network calls
  (`completeSession` + `getSession`) failed transiently, the guard stayed
  `true`, so every later retry path (the timer's next tick, a re-submit)
  silently no-opped. Compounding it, the error banner was rendered only in
  the setup phase, so the failure was invisible while the learner sat on the
  last question — a permanent in-page dead-end from a recoverable error
  (server state was intact; UX only).
- **Why It Happened**: The guard was added to fix a concurrency bug (double
  submit) and reasoned about only the success path ("set true, then move to
  the summary"). The failure path — where the guard must be released so the
  operation can be attempted again — wasn't considered. Separately, error
  *state* was set (`setError`) but the error was only *rendered* in a
  different UI phase than the one the failing action runs in.
- **Solution**: Reset the guard in the `catch` (`endingRef.current = false`),
  clear stale error state at entry so a successful retry doesn't flash the
  old message, and render the error + an explicit retry control in the phase
  where the failing action lives — not only where the flow started (NCLEX AI
  Platform commit 3dac629).
- **Preventive Rule**: Any guard/latch/flag that gates an async action
  (idempotency keys, `isSubmitting`, once-only `firedRef`/`endingRef`,
  distributed locks) must be released on EVERY exit path, including the error
  path — otherwise a transient failure converts into a permanent stuck state.
  And surface an action's error (with a retry affordance) in the same UI
  context where the user triggered it; setting error state that only renders
  elsewhere is equivalent to swallowing it.
- **Similar Situations**: Optimistic-UI mutations with a "sending" latch; any
  "submit once" button ref; server-side idempotency-key handlers that mark a
  key consumed before the operation succeeds; a lock/semaphore acquired in a
  `try` without release in `finally`/`catch`; a state machine whose terminal
  transition has no path back out when the terminal action itself fails.

### LL-0011 — A port that answers is not your build: a stale dev server silently masked a new feature during verification

- **Root Cause**: During browser verification of a just-built API feature, a
  dev server from a *previous* session (started hours earlier, running
  pre-feature code) was still bound to the target port. The freshly launched
  server hit `EADDRINUSE` and exited — but its log printed "Application
  startup complete" *before* the bind error, and the port's health endpoint
  returned 200 (from the stale process). Verification proceeded against the
  old build: the new response field was silently absent and the UI rendered
  `NaN` where arithmetic used it.
- **Why It Happened**: "The port responds" was treated as "my server is
  running." Backgrounded dev servers outlive the session that started them;
  uvicorn's startup banner precedes the bind failure, so a quick log glance
  looks healthy; and a missing JSON field degrades silently in JS
  (`total - undefined === NaN`) instead of failing loudly.
- **Solution**: `lsof -nP -iTCP:8000 -sTCP:LISTEN` exposed the stale PID
  (start time hours before the feature existed); kill it, relaunch, confirm
  the log shows a successful bind, re-verify — field present, UI correct
  (NCLEX AI Platform, adaptive-selection verification, 2026-07-15).
- **Preventive Rule**: Before browser/e2e verification, prove the process
  answering the port is the build you just wrote: (1) read the new server's
  log far enough to confirm the *bind* succeeded (no `EADDRINUSE`), or
  (2) `lsof` the port and match the PID against the process just launched,
  or (3) hit an endpoint/field marker only the new build serves. A 200 from
  the port is evidence that *a* server is running, not that *yours* is.
- **Similar Situations**: A forgotten `next dev` serving yesterday's bundles
  on :3000; a Docker container publishing the same port as a local process;
  two checkouts of the same repo each starting "the" backend; CI e2e jobs
  hitting a leftover server from a previous job on a shared runner; hot
  reload silently dead so edits never reach the running process.

### LL-0012 — A Clerk *development* instance on a deployed (non-localhost) domain 404s to non-browser clients; don't diagnose the deployed frontend with curl

- **Root Cause**: During production-deploy smoke tests, `curl` and
  non-JS fetches of a live Next.js + Clerk frontend returned `404` on every
  route (`/`, `/practice`), while a real browser loaded the app and
  redirected cleanly to Clerk sign-in. The deployment was using a Clerk
  **development** instance (`pk_test_`/`sk_test_` on the shared
  `*.clerk.accounts.dev` domain), chosen because a true production instance
  (`pk_live_`) needs a custom domain + DNS the app didn't have yet.
- **Why It Happened**: Clerk dev instances authenticate via a "dev browser"
  handshake (a `__clerk_db_jwt` established through a redirect that only a
  real, JS-executing browser completes). `clerkMiddleware` calling
  `auth.protect()` on a signed-out request with no dev-browser token fails
  closed by *rewriting to `/404`* rather than redirecting — the response
  headers say exactly this: `x-clerk-auth-reason: protect-rewrite,
  dev-browser-missing`, `x-clerk-auth-status: signed-out`,
  `x-matched-path: /404`. curl can't do the handshake, so it always sees the
  404; the browser can, so it works. The 404 looked like a broken
  deploy/routing bug but was expected auth behavior.
- **Solution**: Verify a deployed Clerk-protected frontend **in a real
  browser**, not with curl. To confirm it's protection (not a real 404),
  read the response headers for `x-clerk-auth-reason` / `x-matched-path:
  /404`, or fetch through a JS-capable client. (NCLEX AI Platform, first
  production deploy, 2026-07-15 — a browser hit showed the Clerk hosted
  sign-in, labeled "Development mode", confirming the dev instance.)
- **Preventive Rule**: When a deployed, auth-gated page returns an
  unexpected status to `curl`/`wget`/`fetch`, check the auth middleware's
  response headers before treating it as a routing/deploy bug — an auth
  layer that rewrites-to-404 for unauthenticated (or handshake-incomplete)
  requests is indistinguishable from a real 404 by status code alone.
  Reserve command-line HTTP for endpoints that are genuinely public
  (health checks, JSON APIs that return their own 401); use a browser for
  anything a client-side auth SDK gates. And know that a Clerk **dev**
  instance is a stopgap on a deployed domain — plan the `pk_live_` +
  custom-domain swap for real launch.
- **Similar Situations**: Any auth middleware that rewrites unauthenticated
  requests to a 404/200 shell instead of a 401/302 (Clerk, some NextAuth
  setups); Vercel/Netlify deployment-protection walls returning 401/302 on
  preview URLs; a CDN/WAF serving a challenge page that scripted clients
  can't solve; SSR pages that render an empty shell to bots lacking a
  cookie the client JS would set.

### LL-0013 — `supabase status` omits the anon/service_role keys when `[auth] enabled = false`; CI must supply the local demo keys directly

- **Root Cause**: Wiring GitHub Actions CI for a FastAPI + Supabase app whose
  DB-integration tests hit PostgREST, the workflow tried to read the local
  stack's keys from `supabase status` to feed the test client. Every
  extraction returned nothing usable: `supabase status -o json | jq -r
  '.SERVICE_ROLE_KEY'` yielded `null` → the Supabase client raised
  `Invalid API key`; switching to `supabase status -o env --override-name
  auth.service_role_key=...` produced *empty* vars → `supabase_key is
  required`. Two red CI runs before the cause was found.
- **Why It Happened**: The project uses Clerk for auth, so
  `supabase/config.toml` sets `[auth] enabled = false`. With the auth
  (GoTrue) service disabled, `supabase status` **does not emit `ANON_KEY` /
  `SERVICE_ROLE_KEY` at all** — the JSON/env output only carries `API_URL`,
  `DB_URL`, `REST_URL`, etc. So both extraction attempts were reading fields
  that didn't exist. The keys themselves are still valid and required:
  PostgREST is running and verifies JWTs signed with the stack's JWT secret,
  independent of whether GoTrue runs.
- **Solution**: Set the keys **directly** in the workflow instead of
  extracting them. The local stack's anon/service_role keys are the
  well-known Supabase **demo** JWTs and are *deterministic* as long as
  `config.toml` does not override the JWT secret — so they can be committed
  as job `env` (`SUPABASE_URL: http://127.0.0.1:54321` plus the standard
  demo anon/service_role JWTs). They're safe to commit: they only
  authenticate against a throwaway local stack, never production. Confirmed
  the exact keys by starting the stack locally and curling PostgREST, and
  ran the full suite locally (136 passed) before pushing the fix. (NCLEX AI
  Platform, CI wiring, 2026-07-15.)
- **Preventive Rule**: Before scripting extraction of values from a tool's
  status/introspection output, confirm the fields actually exist under your
  config — a disabled service silently drops its fields rather than erroring.
  For local Supabase specifically: when auth is disabled, don't parse
  `supabase status` for keys; set the deterministic public demo keys (or a
  pinned JWT secret + derived keys) directly. And verify infra-dependent CI
  locally (bring the stack up, run the suite) before burning CI runs — two
  red runs guessing at CLI output is the tell you skipped this.
- **Similar Situations**: Any `status`/`describe`/`info` command whose output
  shape depends on which optional services/features are enabled (disabled
  module → missing field, not an error); parsing `kubectl`/`docker`/`gh`
  JSON for keys that only appear under certain configs; assuming an
  introspection endpoint always returns a field that is actually
  feature-gated; extracting secrets from tooling when the value is in fact a
  fixed, publishable default.



### LL-0014 — Background subagents park "waiting for a notification" that can never reach them; instruct foreground gates up front and nudge stalled agents to completion

- **Root Cause**: A subagent running as a background task has no notification
  channel of its own. When it launches long work (a ~5-min test suite, a
  build) as a *background* job inside its own session and then ends its turn
  "to wait for the completion notification," it stops permanently: the
  harness marks the agent completed at its last message, and the inner job's
  completion notice goes nowhere. The agent isn't crashed or slow — it has
  cleanly exited while believing it is waiting.
- **Why It Happened**: The wait-for-notification pattern is correct for the
  top-level controller session (which does get task notifications), and
  agents pattern-match to it. Long-running gates make backgrounding feel
  responsible. It happened four times in one session (Ember UI Phase-1
  build, NCLEX AI Platform, 2026-07-16/17) across different subagents —
  implementers on test runs and a fixer on a vitest run — even after the
  dispatch prompt warned against it once.
- **Recurrence (2026-07-22, same project, Ember Phase 3a subagent-driven-development
  branch)**: Happened again on a `PracticeView.tsx` retheme task, this time
  with a twist: the controller's own dispatch prompt for that task never
  included the foreground-gates instruction at all (despite this lesson
  already existing in memory) — proving the rule isn't self-enforcing; it
  has to be re-copied into every dispatch, every session, because a prior
  session's memory does not automatically shape a fresh dispatch prompt's
  wording unless the controller actively re-reads and reapplies it. The
  agent went idle ~4+ hours (previous occurrences were minutes). The first
  SendMessage nudge ("check if vitest finished, then report") *also*
  triggered the same stall one level down — the agent replied that it had
  its own `Monitor` watching the background process and would "report back
  when that completes," i.e. the nudge itself re-armed the wait-for-a-
  notification trap because it didn't forbid backgrounding. Only a second,
  blunter nudge ("stand down, do not commit, do not run anything further,
  the controller is taking over") actually stopped it. The controller broke
  the loop by verifying the diff directly in the shared worktree (`git
  diff`/`git status` — subagents and the controller share the same working
  tree, so an implementer's uncommitted edits are inspectable without
  needing the agent at all), running tsc/eslint/vitest itself in the
  foreground, and committing on the agent's behalf.
- **Solution**: Two-part controller protocol. (1) Every dispatch prompt for
  work involving long commands states explicitly: "Run gates in the
  FOREGROUND and wait (~N min is expected); never park waiting on background
  notifications — none will ever reach you; drive to completion or reply
  BLOCKED." (2) When a completion notification arrives whose result text
  says the agent is "waiting" for anything, treat it as a stall, not a
  result: immediately SendMessage the same agent — "no notification is
  coming; check the job's output directly or re-run in the foreground, then
  finish every remaining step without stopping." Resuming via SendMessage
  preserves the agent's context; re-dispatching fresh loses it and re-pays
  the setup cost. (3) **The nudge itself must repeat the no-backgrounding
  instruction explicitly** — a generic "check on it and report back" nudge
  can re-trigger the exact same stall if the agent still has its own
  Monitor/background job in flight. (4) If a second nudge doesn't produce a
  final status within one turn, stop negotiating with the stalled agent:
  inspect its edits directly via `git diff`/`git status` in the shared
  worktree, verify and run the gates yourself in the controller's own
  foreground shell, tell the agent explicitly to stand down and take no
  further action (so it can't race a late commit against yours), and write
  the report file on its behalf so the downstream task-reviewer dispatch
  still has its expected input file.
- **Preventive Rule**: A subagent's reply that ends in "waiting for X" is a
  stalled agent, not a status update — nudge it the moment you see it.
  Put the foreground-gates instruction in every dispatch that will run
  anything slower than ~1 minute — copy the sentence verbatim from this
  entry into the dispatch prompt itself, don't rely on the subagent or a
  future controller-self having read this file. Repeat it verbatim in every
  nudge too, not just the original dispatch. Treat "it's been stalled for
  hours" (not just minutes) as a stronger signal to stop nudging and
  recover directly rather than keep asking the agent to check on itself.
- **Similar Situations**: Any orchestrator/worker design where only the
  parent holds the event channel (CI orchestrators spawning jobs that poll
  APIs the child can't see); agents ending turns on "I'll wait for the
  webhook/callback"; humans in async workflows waiting on notifications that
  were routed to a different inbox; session-limit kills mid-agent (the
  sibling failure this session) — in both cases the recovery is the same:
  resume the same agent from its transcript with explicit "pick up from
  here, finish in one pass" instructions rather than starting over.

### LL-0015 — Google OAuth refresh tokens expire after 7 days while the consent screen is in "Testing" — reconnecting is a stopgap, publishing the app is the fix

- **Root Cause**: A self-hosted n8n instance authenticated to Google (Gmail,
  Sheets, Drive) via OAuth. The Google Cloud OAuth consent screen was left in
  **"Testing"** publishing status. Google unconditionally expires OAuth
  **refresh** tokens after 7 days for apps in Testing — so every credential
  sharing that OAuth app dies together roughly weekly, regardless of usage.
- **Why It Happened**: The OAuth app was set up just far enough to work
  ("Testing" is the default state after creating credentials) and never
  published, because it worked immediately and the 7-day timer is invisible
  until the tokens actually expire. The failure then presents as an
  *application* bug, not a credential one: the downstream consumer (a
  dashboard) showed `Object.entries requires that input parameter not be null
  or undefined` because the n8n webhook returned an empty (0-byte) 200 body
  when its upstream Google HTTP node failed — the real error
  (`Access could not be refreshed because the connected account has revoked
  access, the refresh token expired, or the account password or permissions
  changed`) was only visible in the container logs / execution data, not to
  the caller.
- **Solution**: Two layers. (1) *Immediate*: reconnect each affected Google
  credential in the n8n Credentials UI (manual OAuth sign-in). (2) *Durable*:
  Google Cloud Console → APIs & Services → OAuth consent screen → **Publish
  app** (Testing → In production). For a single-user internal app the
  "unverified app" warning is safe to ignore; publishing removes the 7-day
  refresh-token expiry entirely.
- **Preventive Rule**: When wiring any long-lived automation to Google OAuth,
  **publish the consent screen as part of setup** — never leave it in
  "Testing" for anything meant to run unattended. And when a downstream
  consumer of a webhook/automation returns empty-but-200, look at the
  automation's own execution logs for the real (often auth) error rather than
  debugging the consumer — an empty success body is a classic swallowed
  upstream failure.
- **Similar Situations**: Any unattended integration on Google OAuth (n8n,
  Zapier self-hosted, Make, custom scripts, cron jobs) in Testing status;
  more broadly, any OAuth provider with a "development/test" mode that caps
  token lifetime. Also any pipeline where a middle tier returns a 200 with
  no/empty body on upstream failure — treat empty-success as a failure
  signal, not a data-absent signal.

### LL-0016 — `Agent`'s `isolation: "worktree"` param creates a SECOND worktree even when the controller already set one up; only pass it when no shared worktree exists yet

- **Root Cause**: The controller had already entered a shared, dependency-installed
  worktree (via the native `EnterWorktree` tool) to execute an 11-task
  subagent-driven-development plan. When dispatching the first task's
  implementer subagent, the controller passed `isolation: "worktree"` on the
  `Agent` tool call out of habit (treating it as a generic "make this safe"
  flag). The `Agent` tool took that literally: it created an entirely
  separate worktree/branch, checked out from main's tip, and ran the
  subagent's Bash commands there — a directory with no `node_modules`
  installed. The subagent could still write files to the CONTROLLER's
  worktree via absolute paths (creating an orphaned test file there), but
  its actual shell commands (installs, test runs, commits) executed in the
  wrong, dependency-less checkout and got stuck.
- **Why It Happened**: `isolation: "worktree"` reads as "isolate this task,"
  which sounds like exactly what you want for a implementer subagent. But it
  means "create a NEW isolated workspace for this dispatch," which is
  redundant and actively harmful once the controller is already working
  inside a dedicated worktree for the whole plan — every subagent dispatched
  from inside that worktree already inherits its cwd and isolation from the
  controller's own working directory; it needs no isolation parameter of its
  own.
- **Solution**: Detected via the subagent's own transcript ("let me verify
  node_modules in the task's worktree" — wrong path). Told the stuck agent to
  stop and report exactly what it had touched (one orphaned file, zero
  commits). Removed the stray file from the correct worktree, confirmed via
  `git worktree list` that the phantom worktree had been auto-cleaned by the
  harness (it made no lasting changes). Re-dispatched every subsequent task's
  implementer WITHOUT `isolation`, adding an explicit "cd into the exact
  worktree path and verify branch name + `node_modules` presence before
  anything else" preamble as a second line of defense.
- **Preventive Rule**: Before adding `isolation: "worktree"` to any `Agent`
  dispatch, ask: is the controller's OWN cwd already inside a dedicated
  worktree for this unit of work? If yes, dispatch subagents with no
  isolation parameter at all — they inherit it. Only pass `isolation` when
  dispatching from a shared/default checkout that itself needs protecting
  from the subagent's changes.
- **Similar Situations**: Any tool with a "make this isolated/sandboxed" flag
  that actually means "create a new isolated environment" rather than
  "inherit the caller's isolation" — read the exact semantics once per tool,
  don't pattern-match from the flag's name. More generally: subagent-driven
  development inside a pre-established worktree should treat that worktree
  as the ambient environment for every dispatch in the plan, not something
  to re-request per task.

### LL-0017 — The Claude Code preview harness injects its own credentials into dev servers it manages by name, silently overriding the project's own `.env.local` for known auth-provider keys

- **Root Cause**: `preview_start({name: "<config>"})` (the Browser pane's
  named-server launcher, per `.claude/launch.json`) starts the dev server
  process itself and appears to pre-seed environment variables for common
  auth providers (confirmed for Clerk: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`)
  so that a fresh preview "just works" for sign-in without any project setup.
  Since `dotenv`-style loaders (including Next.js's) never override an
  already-set `process.env` value, this pre-seeded value silently wins over
  whatever the project's own `.env.local` specifies — even after editing
  `.env.local`, stopping the server, clearing `.next`, and restarting.
- **Why It Happened**: The project needed to be pointed at a *different*
  Clerk instance (a cloud/production-tied test instance) than whatever the
  harness defaults to, to browser-verify a feature branch against real cloud
  data. Every restart of the harness-managed server kept resolving to the
  harness's own Clerk instance (`engaged-opossum-28.accounts.dev`) instead of
  the one named in `.env.local` (`crisp-squirrel-45.accounts.dev`) — read at
  first as a caching bug (tried clearing `.next`, hard-reloading, fresh
  browser tabs), when the actual cause was an env variable set outside the
  file entirely, in the harness's own process-launch environment for that
  named config.
- **Solution**: Don't rely on `preview_start({name})` when a project's real
  env file needs to take effect. Instead: (1) start the dev server yourself
  as a plain background process (`nohup npm run dev -- -p <port> &`, same
  pattern already used for backend processes per LL-0002-style guidance —
  use a port other than the harness's default to avoid a collision), (2)
  open it with `preview_start({url: "http://localhost:<port>"})` instead of
  `{name}` — the `url` form just opens a browser tab against an
  already-running server and does not launch or manage the process, so no
  env injection happens. Confirmed this actually resolves to the project's
  configured Clerk instance.
- **Preventive Rule**: Use `preview_start({name})` for routine "does this
  page render" checks where default/harness-provided credentials are fine.
  The moment a task requires the app's OWN configured secrets (a different
  auth tenant, a specific API key, cloud vs. local backend) to be in effect,
  run the dev server as a plain background process and open it via
  `preview_start({url})` instead — never assume clearing caches or
  restarting a harness-managed server will make a `.env.local` change take
  effect for a variable the harness itself seeds.
- **Similar Situations**: Any managed/sandboxed dev-server launcher that
  pre-populates "convenience" credentials for common integrations (auth
  providers, payment sandboxes, analytics) — the same silent-precedence trap
  applies to any env var name the launcher recognizes, not just Clerk's.
  More generally: when an env change doesn't take effect after a full
  restart and cache clear, suspect an env var already set upstream of the
  file loader, not a caching problem — check `env | grep <VAR>` in the
  actual process's launch context if possible, or falsify the caching
  hypothesis by moving to a manifestly different process/port.

### LL-0018 — The Browser pane's `computer` synthetic `left_click` can land on the exact right DOM element and still not fire the page's event handlers; fall back to a native `.click()` via `javascript_tool`

- **Root Cause**: Clicking a button via `computer{action:"left_click", ref:
  ...}` sometimes produces no visible effect — no state change, no network
  request, no console error — even though `document.elementFromPoint()` at
  that exact coordinate confirms the click landed on the intended button and
  not an overlay. The synthetic input event the automation layer dispatches
  doesn't always propagate through to React's synthetic event system on this
  page (likely a pointer-event-sequence mismatch: React's delegated listeners
  can expect a specific pointerdown/mousedown/mouseup/click sequence that an
  automated single "click" doesn't always reproduce faithfully).
- **Why It Happened**: Repeated clicks on a "10 questions" button (by ref, by
  coordinate, after re-reading fresh refs) produced zero network requests
  three times in a row, ruling out stale-ref and coordinate-scaling
  explanations before landing on the actual cause. `elementFromPoint` at the
  click coordinate matching the target element proved the click reached the
  right pixel; only dispatching `element.click()` directly via JS confirmed
  the handler itself was fine and would fire immediately given a real click
  event.
- **Solution**: When a `computer` click produces no observable effect after
  confirming (via `elementFromPoint` or similar) that it targeted the right
  element, dispatch a native click instead:
  `javascript_tool` with `element.click()` on the located element. This
  bypasses the synthetic-input layer entirely and reliably triggers React's
  handlers. Used this as the primary interaction method for the rest of a
  multi-step browser verification (selecting answers, submitting, expanding
  `<details>`, clicking nested buttons) once the pattern was identified,
  rather than re-attempting `computer` clicks each time.
- **Preventive Rule**: If a `computer` click (or tap/press) doesn't produce
  the expected effect within ~1-2 seconds and the console/network show no
  errors, don't assume the app is broken — verify the click landed on the
  right element, then retry via `javascript_tool`'s native `.click()` before
  concluding there's a real bug. For a browser-verification pass with many
  repeated interactions, prefer `.click()` via JS from the start once this
  symptom has appeared once in the session.
- **Similar Situations**: Any browser-automation tool whose "click" is a
  synthesized OS/CDP-level input event rather than a DOM-level dispatch —
  the same silent-no-op risk applies to `left_click`, `double_click`, and
  potentially keyboard input on frameworks with non-trivial synthetic event
  systems (React, and similar). A native `element.click()` / `dispatchEvent`
  fallback via an in-page JS execution tool is the general workaround.

### LL-0019 — A freshly created git worktree (default `fresh` base ref) silently excludes local commits that haven't been pushed to origin

- **Root Cause**: The native `EnterWorktree` tool creates a new worktree
  branched from `origin/<default-branch>` by default (`worktree.baseRef:
  fresh`), not from the current local branch's HEAD. Two commits (a design
  spec + an implementation plan) had been committed to local `main` but not
  yet pushed to `origin/main` before the worktree was created to execute
  that very plan. The worktree's branch started one HEAD behind local
  `main`, silently missing exactly the two files the whole session was
  about to execute — a plan-extraction script failed with "no such plan
  file" because the plan simply wasn't there.
- **Why It Happened**: The habitual sequence (brainstorm → write spec →
  write plan → commit both → enter worktree → execute) had never previously
  hit this, because in prior sessions the preceding work had already been
  pushed, or the worktree was created before any new local-only commits
  existed. Nothing about "start a worktree" signals that its default base
  ref is the *remote* tracking branch rather than local HEAD — it's a
  reasonable-sounding but wrong assumption that a fresh worktree starts
  "from where I am now."
- **Solution**: Ran `git log --oneline main -3` from inside the worktree to
  confirm the local `main` ref was still visible (worktrees share the same
  object database, so unpushed local commits are reachable even though the
  worktree's own branch doesn't start from them), then `git rebase main`
  to fast-forward the worktree branch onto local `main`, which picked up
  both missing commits cleanly with no conflicts.
- **Preventive Rule**: Before creating a worktree (via `EnterWorktree` or
  `git worktree add`) to execute work whose prerequisites were just
  committed locally, either (a) push the current branch to origin first, or
  (b) immediately after entering the worktree, run `git log --oneline
  <original-branch> -3` and diff against the worktree's own `HEAD` — if the
  worktree is missing expected commits, `git rebase <original-branch>`
  before doing anything else. Don't assume a just-made local commit is
  automatically present in a newly created isolated workspace.
- **Similar Situations**: Any tool or workflow that creates an isolated
  workspace (a fresh container, a CI runner, a second git worktree, a cloud
  sandbox) whose default checkout point is a remote/published ref rather
  than the requesting session's actual local state — the same class of "my
  recent local-only work silently isn't there" surprise applies whenever
  isolation is implemented via "clone/branch from the canonical remote"
  rather than "snapshot my current state."

### LL-0020 — `supabase start`'s own exit status isn't a reliable signal for whether the app can actually run; check individual container health, not the CLI wrapper

- **Root Cause**: `supabase start` repeatedly reported failure and
  auto-tore-down the whole stack (`Stopping containers...`) because
  `supabase_pg_meta` (the Postgres-introspection sidecar that only powers
  Supabase Studio's admin UI) failed its health check — even while `db`,
  `kong` (the API gateway), and `rest` (PostgREST) were already up and
  healthy. The actual application (a FastAPI backend + Next.js frontend
  that only ever talk to `kong`→`rest`, never to `pg_meta`/Studio) had
  everything it needed the whole time; the CLI's own success/failure gate
  is stack-wide, not scoped to what a given caller actually needs.
- **Why It Happened**: Treated `supabase start`'s exit code as the source
  of truth for "is the local backend usable," rather than checking `docker
  ps --filter name=supabase` directly to see which specific containers were
  healthy. Each failed `supabase start` attempt tore the whole stack down
  again, needlessly repeating db/kong/rest's (successful, slower) startup
  work before the next retry.
- **Solution**: After a `supabase start` failure, ran `docker ps --filter
  "name=supabase" --format "table {{.Names}}\t{{.Status}}"` directly —
  confirmed `db`/`kong`/`rest`/`inbucket` were healthy despite the CLI's
  reported failure — and proceeded to start the app servers against them
  without waiting for `pg_meta`/`studio` to recover. (In this case,
  `pg_meta` also self-healed on a subsequent plain retry a couple of
  minutes later, so simply retrying works too — but isn't necessary to
  unblock app-level work.)
- **Preventive Rule**: When `supabase start` (or any multi-service
  `docker compose`-style stack launcher) reports failure, don't
  retry-and-wait blindly — check which specific containers/services are
  actually healthy via `docker ps`, and identify whether the failing
  service is on the critical path for the task at hand (here: an
  admin/introspection UI, not the data path). Only chase the launcher's own
  success if the task genuinely needs the failing service.
- **Similar Situations**: Any local dev stack composed of multiple
  containers/processes with an aggregate "all healthy or nothing" launcher
  (docker-compose, supabase CLI, firebase emulators, LocalStack) — the
  aggregate gate is usually stricter than what any single task actually
  requires. Generalizes to: when a multi-component launcher fails, check
  the component graph before assuming the whole thing is unusable.

---

### LL-0021 — An open-ended `vitest run` that "hangs" for many minutes was host resource contention (load average ~80x core count), not a code or test bug — and my own diagnostic process let it run unbounded and killed the wrong process while investigating

- **Root Cause**: Two distinct problems stacked. (1) I ran a full frontend
  test suite (`npx vitest run`) without any self-enforced timeout, using
  only the tool's own foreground call, which silently backgrounds a
  long-running command rather than killing it — so a genuinely stuck run
  could and did continue indefinitely with no automatic alert, until the
  user asked "are you sure this didn't freeze?" (it should never have taken
  a user prompt to raise that). (2) Once investigating, my first kill
  attempts (`kill $VPID` where `$VPID` was captured from `npx vitest run &`)
  killed the `npx` wrapper process, not the actual `node .../vitest` process
  it spawned — so every "killed and retried" attempt left the previous
  vitest process running as an orphan, and subsequent runs were silently
  contending with 1-2 leftover vitest processes for the same resources,
  making later attempts look like the same hang recurring. The underlying,
  real cause (once processes were cleaned up and reproduced cleanly) was
  host-level: `uptime` showed a load average of ~390-530 on a 6-core
  machine (65-90x normal) for over ten sustained minutes, with idle-looking
  CPU% but heavy disk I/O and active Spotlight indexing
  (`mdworker_shared`/`mdmclient`) — most likely a newly-`npm install`ed
  worktree's `node_modules` being indexed, compounded by (per this
  environment's own docs) the possibility of other concurrent Claude
  sessions sharing the same host. Vitest's worker pool (`pool: "threads"`,
  and separately confirmed with `pool: "forks"` too) failed identically
  with `[vitest-pool-runner]: Timeout waiting for worker to respond` for
  even a single trivial test file — the pool couldn't spawn and get an
  initial response from a worker in time, which is exactly what host
  starvation looks like, and looks superficially identical to "the test
  file is stuck."
- **Why It Happened**: I treated "run the full test suite" as a plain
  foreground command instead of a long/uncertain-duration command needing
  an explicit kill deadline, so nothing forced me to notice or report a
  stall on my own — the user had to ask. Then, mid-diagnosis, I killed
  processes by the `$!` of the shell that launched `npx`, not the actual
  node process `npx` execs into — an easy mistake since `npx` is
  transparent in normal use, but it means "kill the PID I started" is not
  the same as "kill the process actually doing the work." Finally, I didn't
  check `uptime`/host load as a first-class diagnostic step until well into
  the investigation — I bisected test *files* for a long time on the
  assumption the problem was in test content, when the very first symptom
  (hangs before printing even one result, for any file, in any pool mode)
  was already a strong signal to check host state immediately rather than
  the code.
- **Solution**: (1) Killed every orphaned `vitest`/`npx` process with
  `pkill -9 -f "vitest run"` (matches the real process by command line, not
  a captured PID). (2) Confirmed via `uptime` that load stayed pinned in
  the 380s-450s range for the full 10-minute observation window (not a
  brief spike), and via `top -l 1` that Spotlight indexing processes were
  active with heavy disk I/O despite idle CPU%. (3) Reported the honest
  state to the user instead of claiming the frontend-suite gate was clean:
  every individual test file already had a verified pass from its own
  task's implementer+reviewer, so code correctness wasn't in question —
  only the aggregate run was blocked, and was recorded as such in the
  session's progress ledger rather than silently retried into a false
  "done."
- **Preventive Rule**: Added to `CLAUDE.md` §16 (Error Prevention Rules):
  (a) every long/uncertain-duration shell command gets an explicit,
  self-enforcing kill deadline, never an open-ended foreground call left to
  "check on later"; (b) when a command that should take seconds is still
  running after minutes, check `uptime`/host load *before* assuming the
  code under test is broken — a load average many times the core count is
  the first thing to rule out, not the last; (c) when killing a process
  launched through a wrapper (`npx`, `npm exec`, a shell function), kill
  the real underlying process via `pkill -f <real binary>`, not the
  wrapper's `$!`, and verify via `ps`/`pgrep` that it's actually gone
  before retrying.
- **Similar Situations**: Any "the tests just hang" report on a fresh
  worktree/`npm install` (Spotlight/antivirus indexing a large new
  `node_modules` is a common, overlooked cause on macOS); any worker-pool-
  based test runner (Vitest, Jest with `workerThreads`, Playwright's
  parallel workers) reporting a timeout waiting for a worker to respond —
  treat that error message class as a host-resource-first diagnosis, not a
  test-content bisection, especially when it reproduces on a single trivial
  file; any diagnostic loop that repeatedly "kills and retries" a
  wrapper-spawned process without confirming the underlying process is
  actually dead each time; any shared/multi-tenant execution host where
  another session's load is invisible until `uptime` is checked directly.
  Complements `LL-0014` (background *subagents* silently stalling waiting
  on a notification that can't reach them) — this entry is the mirror case
  for the controller's own foreground commands: don't let anything, agent
  or shell command, run unbounded and unmonitored.

---

### LL-0022 — Read/Write/Edit-class tools resolve paths against a process's spawn cwd, not the shell's `cd` state — a git worktree's isolation is invisible to them

- **Root Cause**: Inside a git worktree (created via a native `EnterWorktree`
  tool or `git worktree add`), Bash's `cd` genuinely changes the shell's
  working directory, but file-editing tools (Read/Write/Edit, and any
  subagent's own copies of them) resolve relative — and even some
  absolute-looking — paths against the process's original spawn root, not
  the shell's current directory. Two independent incidents in one session
  confirmed this: (1) a dispatched implementer subagent committed its
  Task-2 work to the *main* checkout instead of the worktree, even though
  its dispatch prompt told it to `cd` into the worktree first; (2) the
  controller itself (not a subagent) edited a plan file using a
  worktree-prefixed absolute path that still silently resolved to the main
  checkout's copy of the same relative path, because the path was typed
  from memory rather than freshly derived from `pwd`.
- **Why It Happened**: `cd` is a shell built-in that only affects the shell
  process's own state; it has no effect on a tool call's internal path
  resolver, which was already primed with a root at process/session start.
  This is easy to miss because Bash commands issued right after `cd` behave
  exactly as expected, creating false confidence that the whole toolset is
  now "in" the worktree.
- **Solution**: For incident 1, cherry-picked the subagent's commit onto
  the worktree and hard-reset main to discard it. For incident 2, committed
  the correct edit on main, pushed, and fast-forward-merged it into the
  worktree.
- **Preventive Rule**: (a) Every subagent dispatch into a worktree gets a
  mandatory first instruction: run `pwd` and `git branch --show-current`,
  confirm both match the worktree before touching any file, and report
  back if they don't. (b) Every file path used in a dispatch prompt or a
  controller's own tool calls must be the full, freshly-derived
  worktree-absolute path (from that session's own `pwd`/`git rev-parse
  --show-toplevel`), never a path typed from memory or copied from an
  earlier main-checkout context. (c) After every subagent dispatch that is
  supposed to commit, independently verify with `git log` in *both* the
  worktree and the main checkout — never trust a subagent's self-reported
  "committed" without checking where.
- **Similar Situations**: Any multi-worktree or multi-checkout workflow
  (git worktrees, multiple sandboxed containers sharing a filesystem,
  parallel subagent fleets each meant to operate in a different directory)
  where isolation is enforced at the shell/process level but tool calls
  have their own, separately-primed notion of "current directory." Treat
  this as true for any harness until proven otherwise for that specific
  harness.

### LL-0023 — A migration that adds a CHECK constraint before backfilling existing rows passes on an empty dev-reset DB and fails against real production data

- **Root Cause**: A migration added a `CHECK` constraint on a column in the
  same transaction as the `ALTER TABLE ... ADD COLUMN`, then backfilled
  existing rows with an `UPDATE` afterward. Statement order inside the
  migration file was: add column → add constraint → backfill. Against a
  freshly reset local dev database (`supabase db reset`, or equivalent
  migrate-from-empty flows), this always passes because there are zero
  existing rows for the constraint to reject at the moment it's added.
  Against the real cloud/production database, which already had rows, the
  `ADD CONSTRAINT` step validated every existing row against the new
  constraint immediately and failed, because those rows hadn't been
  backfilled yet — the backfill statement never got a chance to run.
- **Why It Happened**: Local dev workflows built around "reset from
  scratch and replay every migration" never exercise the
  constraint-against-existing-data path that a real, already-populated
  database always exercises. A migration can look completely correct and
  pass every local test while being silently broken for the one
  environment — the real database — where migrations actually have
  consequences.
- **Solution**: Reordered the migration's statements: add column (nullable
  or with a safe default) → backfill existing rows via `UPDATE` → add the
  `CHECK` constraint last, once every row already satisfies it. Applied
  the corrected order directly to fix the live database, and also
  corrected the migration file itself so the same bug can't recur on the
  next fresh deploy or reset.
- **Preventive Rule**: For any migration that adds both a new column and a
  constraint referencing it: constraints always go *after* any backfill
  that populates the column for existing rows, never before. When only a
  local/empty-DB test is available, treat that pass as necessary but not
  sufficient — explicitly re-read the statement order and ask "would this
  survive running against a table with existing rows that violate the new
  constraint until backfilled?"
- **Similar Situations**: Any schema migration adding `NOT NULL`, a `CHECK`,
  or a `FOREIGN KEY` constraint to an existing table in any SQL database
  (Postgres, MySQL, SQLite) — the ordering rule is universal, not
  Postgres-specific. Especially relevant whenever local dev and production
  diverge in whether migrations are actually kept in sync (see the
  "migration gap" pattern below).

### LL-0024 — A test that calls a framework-routed function directly bypasses the framework's own response validation

- **Root Cause**: A fix changed the *shape* of what a function returned
  (from a flat list to a per-group dict) and was verified by a test that
  imported the function and called it directly — the test passed. That
  function's return value was also serialized through a web framework's
  declared response model (FastAPI + Pydantic in this case), which
  performs its own validation/serialization pass at the HTTP layer,
  independent of the function's own return type hints. The first real HTTP
  request through the endpoint threw a 500 response-validation error that
  the passing unit test never had any chance of catching, because calling
  the Python function directly skips the framework's request/response
  pipeline entirely.
- **Why It Happened**: A test that imports and calls a service function
  looks like it's testing "the real code," and for pure logic it is — but
  for any function whose return value flows through a framework boundary
  (a FastAPI `response_model`, a DRF serializer, a GraphQL resolver's
  declared type), the framework's own validation is part of the contract
  and isn't exercised unless the test goes through that boundary.
- **Solution**: Widened the declared response-model type to match the new
  return shape, and added a genuine HTTP-layer test (via the framework's
  test client hitting the real route) that reproduces the original 500 and
  now passes.
- **Preventive Rule**: Whenever a change alters the *shape* (not just the
  value) of data returned by any function whose return type is also bound
  to a framework response/serialization contract, the regression test for
  that change must go through the real request path (`TestClient`,
  equivalent HTTP test client, or an actual request), not just call the
  function directly. A service-level unit test proves the logic is right;
  it proves nothing about whether the API contract the framework enforces
  still holds.
- **Similar Situations**: Any typed API framework with declared
  request/response schemas (FastAPI + Pydantic, DRF serializers, GraphQL
  resolvers, gRPC service definitions, tRPC procedures) — a passing
  function-level test for a handler/resolver/service method is not
  evidence the framework's own serialization layer still accepts its
  output. Check this explicitly whenever a task's diff touches a function
  whose return type doubles as a framework contract.

### LL-0025 — Reading a containerized SQLite database from the macOS host corrupts the running app's connection

- **Root Cause**: Ran `sqlite3` on the host against an n8n database file
  that lives in a Docker bind mount (`database.sqlite` in WAL mode) while
  the container was actively using it. SQLite's WAL coordination relies on
  a shared-memory file (`-shm`) and POSIX advisory locks, and Docker
  Desktop's virtiofs file sharing cannot coordinate either across the
  host/guest kernel boundary. The running app's pooled connections started
  failing every query with `SQLITE_NOTADB: file is not a database`.
- **Why It Happened**: Read-only queries feel harmless — "I'm just
  SELECTing." But WAL-mode SQLite readers are not passive: they open the
  `-shm` file, take locks, and can trigger WAL checkpoints. Two kernels
  each maintaining their own view of those locks over virtiofs is
  undefined behavior, regardless of read vs. write intent.
- **Solution**: `docker restart <container>` — the app reopened the
  database cleanly (WAL replayed, nothing lost). Switched all further
  reads to the app's own HTTP API instead of the file.
- **Preventive Rule**: Never open a SQLite file with host tools while a
  container is using it through a bind mount — not even read-only. Read
  through the app's API (webhook, REST) or `docker exec` a query inside
  the container so exactly one kernel owns the locks. If host-side
  analysis is truly needed, copy the `.sqlite` + `-wal` + `-shm` files
  first and open the copy.
- **Similar Situations**: Any file-locking-dependent store accessed across
  a VM/host file-sharing boundary — SQLite under Docker Desktop
  (virtiofs/gRPC-FUSE), LMDB or DuckDB files in bind mounts, even two
  SQLite clients on an NFS mount. Also applies in reverse: a host app's
  SQLite DB should not be queried from inside a container via a mount.

### LL-0026 — A dev server launched from the wrong checkout mimics missing code exactly

- **Root Cause**: Browser-verifying a feature built in a git worktree
  against dev servers that were launched from the main checkout — the
  running process served pre-feature code, producing a
  `ResponseValidationError` that named exactly the union members the
  feature was supposed to have added, indistinguishable at first glance
  from "the union widening was never done."
- **Why It Happened**: The preview/launcher config was anchored at the
  main project root; the port responding looked like "the server is up."
  Nothing forced the check that the server's watch/root directory was the
  worktree. Third occurrence of the stale-server class in one project.
- **Solution**: The server's own startup log (uvicorn prints its watch
  directory) identified the wrong root in one line. Added launcher entries
  pinned to the worktree cwd; re-verified against those.
- **Preventive Rule**: Before browser/manual verification of worktree- or
  branch-isolated work, confirm the running server's root/watch directory
  IS the isolated checkout — read the startup log line; never infer from
  the port responding or the app rendering. Also check `git status` in the
  MAIN checkout after subagent work in a worktree: a subagent can write to
  both trees (found byte-identical strays this session).
- **Similar Situations**: Any hot-reload dev server + worktree/multi-clone
  workflow; docker-compose mounting the wrong checkout; a globally
  installed CLI shadowing the repo-local build; "works locally" because a
  stale process on the port predates the fix. The both-trees warning above
  recurred and has its own entry with the proven mechanism: see LL-0031.

### LL-0027 — Queries that grow with a table, hidden by local data lagging prod scale

- **Root Cause**: An API `count` parameter had a lower bound but no upper
  bound; an oversized value silently capped to "everything published," and
  the resulting id list was rendered by PostgREST into the query string —
  so request size grew with the TABLE, not the request, until the URI blew
  past the server limit (HTTP 414).
- **Why It Happened**: Local seed data lagged production scale (371 rows
  locally vs 572 in prod), so the full local suite stayed green while the
  failure was already reachable in production. The gap surfaced only when
  local data was backfilled to prod scale and four tests failed at once.
- **Solution**: Chunked the id-list fetch (bounded URI regardless of bank
  size), then bounded the input at the system boundary (`le=` a
  domain-meaningful maximum), each with regression tests proven to fail
  when neutered.
- **Preventive Rule**: (1) Keep local/test data representative of
  production scale, or add one test that runs at prod scale — a green
  suite against smaller data proves nothing about size-dependent failures.
  (2) Never build a request whose size scales with a table (id lists in
  query strings, giant IN clauses); chunk or POST. (3) Every numeric input
  at a system boundary gets an upper bound rooted in the domain.
- **Similar Situations**: `IN (...)` lists hitting max query length;
  HTTP-header/URL limits behind REST-over-query-string layers (PostgREST,
  OData); pagination-free "fetch all" endpoints that work until the table
  grows; batch APIs whose payload grows with a join.

### LL-0028 — "Fails before the fix" evidence is worthless unless the failure is behavioral

- **Root Cause**: A fix wave shipped regression tests plus the claim they
  failed pre-fix — but the evidence came from stashing the fixed FILE, so
  the tests failed on a missing import, not on the defective behavior. In
  truth the tests were non-discriminating: the buggy logic could be fully
  restored (call sites reverted, the fix branch deleted) with the suite
  staying green, because the fixtures' data happened to make wrong and
  right code produce identical output.
- **Why It Happened**: Every test hand-fed a correct input value instead
  of deriving it the way the real call site does, so the producer/consumer
  contract was never exercised; and the discrimination check removed the
  file instead of neutering the logic.
- **Solution**: Re-review caught it; replaced with a direct unit test of
  the helper plus component tests whose fixture data makes wrong and right
  outputs visibly differ; verified by surgically neutering ONLY the fix's
  logic in place (file, exports, imports intact) → exactly the new tests
  fail; restore → all green.
- **Preventive Rule**: Prove a regression test discriminates by reverting
  or neutering the specific defective logic IN PLACE and watching that
  test fail for the behavioral reason — never by deleting/stashing files
  (import errors prove nothing). When the bug is "call site passes the
  wrong value," the test must compute the value the way the call site
  does, or use fixtures where wrong and right visibly diverge.
- **Similar Situations**: Mutation-testing zero-kill tests; fixtures whose
  defaults coincide with the buggy path's output; snapshot tests
  regenerated from broken output; mocking the exact function whose
  behavior the test claims to cover (this session's other instance:
  monkeypatching the selection function made shuffle regressions
  undetectable by the HTTP tests).

### LL-0029 — Competing gesture listeners: `pointerdown` pre-empts the touch sensor whose delay was the whole mitigation

- **Root Cause**: Adding drag to controls that had to stay tappable, the
  sensor set was PointerSensor (activation distance 8) + TouchSensor
  (delay 150, tolerance 8), and every drag source got
  `touch-action: none`. On touch devices `pointerdown` fires *before*
  `touchstart`, so PointerSensor claimed every gesture and TouchSensor's
  delay/tolerance never applied — the intended "short swipe scrolls,
  long-press drags" behavior never existed at all. `touch-action: none`,
  which is what makes pointer-based touch dragging work in the first
  place, then blocked page panning anywhere a drag source sat. On a phone
  the control list filled most of the viewport, so scrolling over it
  simply stopped — a regression on 26 already-shipped items, introduced by
  a feature that never touched them beyond reusing their input component.
- **Why It Happened**: The plan named TouchSensor's `delay` as the
  scroll-vs-drag mitigation without checking event ordering, so a config
  option was trusted to arbitrate a race it never entered.
  `touch-action: none` was carried in from a drag recipe as "the thing
  that makes it work," with no one asking what it costs. Neither layer of
  testing could see it: jsdom has no compositor, and the automation
  browser reported `navigator.maxTouchPoints === 0`, so no synthetic touch
  test could reproduce panning either. It surfaced only when a
  whole-branch review read the CSS against the sensor choice.
- **Solution**: Replaced PointerSensor with dnd-kit's MouseSensor +
  TouchSensor pair — mouse keeps distance-8 so a stationary press-release
  stays a click, touch keeps delay-150/tolerance-8 so a short swipe
  scrolls and a long-press drags — and downgraded the sources to
  `touch-action: manipulation`. Verified by three proxies, with the real
  finding stated as unverified: computed `touch-action` on every drag
  source, a short synthetic swipe leaving every `touchmove`
  un-`preventDefault`ed and starting no drag, and a >150ms press
  correctly activating one. A real-device pan check was recorded as still
  outstanding rather than implied.
- **Preventive Rule**: When two listeners can claim the same gesture,
  choose them by event ordering, not by config intent — `pointerdown`
  precedes `touchstart`, so any PointerSensor pre-empts a TouchSensor's
  delay. Where touch scrolling must survive, use MouseSensor +
  TouchSensor. Treat every `touch-action: none` as an explicit decision to
  disable panning over that element's area, and say what it costs at the
  line you add it. When a suite provably cannot observe a behavior
  (`maxTouchPoints === 0`, no compositor), name the proxies you used and
  what remains unproven — never let green tests imply coverage the
  environment cannot produce.
- **Similar Situations**: `preventDefault()` on `touchstart` suppressing
  click synthesis; `user-select: none` / `overscroll-behavior` copied from
  the same recipes; passive-vs-active listener assumptions; retrofitting
  any gesture onto controls that already had a simpler interaction
  (dragging onto buttons, swipe onto a scroller); a resized desktop
  browser standing in for a real touch device; and generally any "the
  option handles it" belief about two handlers competing for one input.

### LL-0030 — Omitting a library's keyboard sensor removed the capability but not its promise to screen readers

- **Root Cause**: A drag implementation deliberately left out dnd-kit's
  KeyboardSensor, because its Enter/Space activation would have fought the
  buttons' existing click handlers. The library's *default*
  `screenReaderInstructions` still said "To pick up a draggable item,
  press the space bar," and the spread `{...attributes}` attached an
  `aria-describedby` pointing at that text to every draggable control. So
  assistive-tech users were instructed to press a key that no longer
  picked anything up — and space still activated the button, which
  **removed** a placed item or **cleared** a filled slot. The narration
  described a removed capability, and the key it named destroyed the
  user's work instead. `attributes` also stamped
  `aria-roledescription="sortable"`/`"draggable"` onto plain buttons that
  no longer were either.
- **Why It Happened**: Omitting a sensor is a local edit to behavior;
  the library's default ARIA narration is global and assumes the full
  sensor set, so removing the handler silently left the promise standing.
  Nobody asked what the library still *asserts* to assistive tech after
  its interaction model was deliberately narrowed. Coverage could not
  catch it either: the tests exercised tap paths and pure reducers, and
  none of them read `aria-describedby` — an entire output channel had no
  assertions anywhere.
- **Solution**: Passed explicit
  `accessibility={{ screenReaderInstructions: { draggable: … } }}` to
  every drag context, describing the interaction that actually exists
  (activate the control to place or remove; drag with mouse or
  long-press), and overrode `roleDescription` on the draggables. Doing so
  surfaced a second finding worth recording: the library's
  `aria-describedby` points at an id that does not exist in the rendered
  DOM, so neither the old misleading text nor the new correct text is
  actually announced. The original defect was therefore inert — by luck,
  not design — and the fix is currently unobservable for the same reason.
- **Preventive Rule**: When you deliberately omit part of a library's
  interaction model, audit what the library still *says* about it —
  default ARIA text, `roledescription`, help strings, keyboard hints —
  because deleting a handler does not retract a promise. Treat an
  announced-but-absent affordance as worse than a missing one: the key the
  instructions name almost always still does *something*, and that
  something is often destructive. And verify an accessibility fix by
  confirming the announcement reaches the accessibility tree, not merely
  that the string was passed to the right prop.
- **Similar Situations**: `aria-label` copied from a component that had
  more behavior; `role="button"` on a `div` with no key handler;
  focusable-but-disabled controls; tooltips and help text surviving the
  removal of the shortcut they describe; i18n strings outliving their
  feature; any library whose defaults narrate a config you have since
  narrowed (form validation messages, carousel/table a11y text); and more
  broadly, any output channel — ARIA, logs, telemetry, emails — that no
  test asserts on and therefore drifts from the behavior it reports.

### LL-0031 — A git worktree does not isolate the tooling's own config directory

- **Root Cause**: A task running inside a git worktree edited a file under
  the agent harness's config directory (`.claude/skills/**`). It committed
  correctly on the worktree's branch **and** left a byte-identical
  uncommitted copy in the *primary* checkout — so the default branch sat
  dirty with a change that belonged to a feature branch. This is not an
  incidental stray write: the harness resolves its config/skills directory
  from the primary working directory rather than the active worktree, which
  makes it systematic for that whole path class. Confirmed by reverting the
  primary copy and watching the skill metadata the harness reported switch
  back to the pre-change version in the same session.
- **Why It Happened**: Worktree isolation is genuinely real for tracked
  source, and that creates a false sense of total coverage — nothing in the
  setup signals that an entire category of path is shared with the primary
  tree. The evidence is also absent from where you would look for it:
  `git status` **inside** the worktree was clean, and nothing prompts you
  to inspect a tree you are not working in. Second occurrence of the
  wrong-tree class after LL-0026, which had flagged the symptom without
  identifying the mechanism.
- **Solution**: Proved the primary checkout's copy was byte-identical to
  the branch's committed version — `git diff <branch>:<path> -- <path>`,
  or equivalently `git hash-object <path>` against
  `git rev-parse <branch>:<path>` — which established the content was
  already safe on the pushed branch, then `git restore`d it so the change
  would reach the default branch through the pull request as designed.
- **Preventive Rule**: Treat a worktree as isolating tracked source only.
  Tooling and agent config directories — `.claude/`, editor state, hook and
  MCP config, anything the tool resolves from "the project root" — are
  effectively shared, so assume writes there land in the primary tree. Run
  `git status` in the PRIMARY checkout at the end of any branch whose work
  touched such a path. Before discarding a stray, *prove* it is
  byte-identical to the branch's committed version instead of assuming:
  identical means `git restore` loses nothing, and different means you are
  one command away from destroying unique work.
- **Similar Situations**: LL-0026's dev server launched from the wrong
  checkout (same worktree context, different mechanism); user-level or
  global tool config shadowing a repo-local one; a repo-scoped task
  mutating `~/.config`; `.venv` / `node_modules` symlinked or shared across
  worktrees; and the downstream cost if the stray goes unnoticed —
  committing it to the default branch conflicts with the very pull request
  that carries the identical change.

### LL-0032 — "Inconclusive under automation" was the defect, not a harness artifact

- **Root Cause**: During browser verification one interaction — dragging an
  already-placed item back to the source pool — would not complete; the
  drop kept resolving onto the element's own slot. It was recorded honestly
  as "inconclusive under automation," attributed to synthetic-event
  limitations, and waved through because a second interaction (tap to
  clear) covered the same user action. It was a real product defect: the
  drag library's default collision strategy compared distances between
  element *centers*, and with one large drop target competing against
  several small ones the nearest center was never the intended one. An A/B
  under an identical procedure settled it in a single pass — the default
  strategy dropped the item on the **wrong** target, while the
  pointer-position strategy resolved correctly.
- **Why It Happened**: "The harness cannot do this" is a comfortable
  explanation that terminates investigation, and it was propped up by two
  true facts: synthetic pointer events genuinely are lossy, and a working
  alternative path existed, which removed all pressure to explain the
  anomaly. The attribution to tooling was never itself treated as a claim
  requiring evidence. Worse, the anomaly's *shape* — a drop resolving back
  onto its origin — was equally consistent with both explanations, so
  nothing in the observation alone could separate them.
- **Solution**: A reviewer proposed the alternative collision strategy as
  an **experiment** rather than as a fix. Holding the procedure fixed and
  varying only the implementation discriminated immediately: default → item
  landed on the wrong target; pointer-based → correct. The strategy was
  changed for that context, the anomaly reclassified from "environment
  gap" to "defect, fixed," and the earlier verification note corrected.
- **Preventive Rule**: Treat "inconclusive because of the tooling" as a
  hypothesis, never a conclusion — it needs evidence like any other claim.
  When an observation is consistent with both a harness artifact and a
  product defect, discriminate by holding the procedure fixed and varying
  the implementation (A/B two configurations); differing outcomes convict
  the product. Be most suspicious precisely when a working alternative path
  lets you move on without explaining the anomaly — that convenience is
  what buys a defect its ticket to production. See rule 7 in
  `docs/standards/testing.md`.
- **Similar Situations**: "Flaky" used as a diagnosis rather than a symptom
  (rule 6 in the same standard); blaming CI for a failure that reproduces
  locally on the same inputs; dismissing a timeout as network noise;
  attributing a visual difference to the screenshot pipeline; any "known
  limitation" inherited without a reproduction; and LL-0028's
  non-discriminating regression tests — the same family, where the evidence
  on hand cannot distinguish two live hypotheses.

### LL-0033 — Per-task review cannot see an omission, because no task's diff contains it

- **Root Cause**: A 13-task feature added a new item type to an app that
  renders a human-readable badge for each type from a `TYPE_LABELS` map. No
  task's brief mentioned that map, so no task touched it, so it appeared in
  no task diff — and all thirteen task-scoped reviews passed. The new type
  fell through to the raw enum string, rendering a lowercase `highlight`
  badge beside properly title-cased siblings. Only the whole-branch review,
  reading the feature as a unit rather than as a sequence of diffs, caught
  it.
- **Why It Happened**: A task-scoped review is defined by a diff, and a diff
  is the wrong instrument for a *missing* edit. Reviewers were asked "does
  this change do what its task says, and is it well built?" — both answered
  correctly, and neither could answer "is there somewhere else this type
  should have been registered?" The plan inherited the same blind spot: it
  was written by enumerating the files the feature adds, which is exactly
  the enumeration that omits a file nobody thought of. Registry-style code
  (label maps, dispatch tables, type unions, factory switches) is where this
  concentrates, because adding a variant obliges edits in places the
  variant's own implementation never references.
- **Solution**: The whole-branch review, handed the branch as one package
  and asked explicitly about cross-task integration rather than per-task
  correctness, found it in a single pass. Fixed in the final fix wave along
  with the other accumulated findings rather than as its own dispatch.
- **Preventive Rule**: Never let per-task reviews stand in for a broad pass
  — they are structurally incapable of catching an omission, however many of
  them pass. When adding a variant to an existing set (a new enum member,
  item type, message kind, provider), grep for an existing sibling *by name*
  across the whole tree before writing the plan, and treat every hit as a
  candidate task; the sibling's name finds the registries the new variant's
  own design never mentions. Give the final review the whole branch and ask
  it specifically for cross-task integration and consistency with siblings,
  not for a re-audit of what the task reviews already covered.
- **Similar Situations**: A new enum variant missing from a `switch` with a
  permissive `default`; a new locale absent from a language picker; a new
  event type never registered with its dispatcher; a new model class not
  imported into migration autogenerate metadata; a new feature flag missing
  from the admin listing; DI containers, plugin registries, CLI subcommand
  tables, serializer maps — and generally any change whose correctness
  depends on a file the change itself gives no reason to open.

### LL-0034 — An implementation plan's claims about the codebase are assertions, and four of thirteen were false

- **Root Cause**: A plan written to be executed by fresh subagents embedded
  factual claims about the existing tree — which files exist, what imports
  what, what a fixture already provides. Four of its thirteen task briefs
  were wrong: a Pydantic fixture omitted seven fields the model requires; a
  claim that "nothing outside this module imports these three helpers" was
  false; two test files the briefs told implementers to append to did not
  exist at all; and one step mandated an edit that would have made the same
  task's other half dead code. Every defect was caught by the implementer or
  its task reviewer, so nothing shipped broken — but each cost a dispatch
  cycle.
- **Why It Happened**: The claims were produced while reading the codebase
  and then never re-verified, so authoring confidence carried into the plan
  as though it were evidence. The import claim is the instructive one: it
  came from grepping two import-path spellings when a third was in use, and
  a *negative* result from an incomplete search is indistinguishable from a
  true absence. Negative claims are the ones a plan states most confidently
  and verifies least, because nothing in the authoring flow forces a second
  look. Compounding it, a subagent receives only its own brief, so a false
  claim is authoritative to its reader — there is no surrounding context to
  contradict it.
- **Solution**: Implementers reported the discrepancies instead of coding
  around them, and the controller verified each against the tree before
  accepting the deviation. The false import claim was settled by grepping
  the *symbol* rather than any path spelling; the missing test files by
  listing the directory.
- **Preventive Rule**: Treat every factual claim in a plan as a claim
  requiring evidence, and verify them in one pass *before* the first
  dispatch rather than lazily as each task reaches them. Verify negatives by
  searching for the symbol or filename itself, never for one spelling of a
  path that would reference it — "nothing imports X" and "file Y does not
  exist" are the two highest-risk sentences a plan can contain. Where a
  brief asserts that a fixture or helper already exists, name it and say
  where, so the implementer fails fast instead of building on a phantom.
  And tell implementers explicitly that the brief may be wrong and that
  reporting a contradiction beats satisfying it.
- **Similar Situations**: "This function has no other callers" before a
  signature change; "this column is unused" before a migration; "no test
  covers this" before a rewrite; a runbook citing a path that has moved; any
  dead-code deletion justified by a single grep; and LL-0028's family more
  broadly — evidence that cannot distinguish "absent" from "not looked for
  properly."

### LL-0035 — Dropping a superseded table armed a latent 500 in the fallback path that still read it

- **Root Cause**: A legacy single-blob `tasks` table had been fully migrated
  into a per-item `items` table and was being kept only as a rollback. The
  migration helper that read it, `migrateLegacyBlob`, still ran on every
  `GET /api/tasks/sync` where the user had **zero** items, and the shared
  PostgREST helper throws on any non-OK response. Dropping the table would
  therefore have converted "empty tracker" from an empty list into a hard 500
  — not at drop time, but the first time anyone reached that branch.
- **Why It Happened**: The table looked inert. Reconciliation proved every row
  had migrated, which answers "is the data safe to delete?" but not "does
  anything still read this?" — two different questions that feel like one. The
  reader was also invisible to the obvious check: grepping for the table name
  returned dozens of hits because `tasks` is the domain noun, so the single
  real reference was buried in noise from variables, routes, and prose. And
  the path is cold by construction — it only fires for a user with no rows, so
  no amount of ordinary use would have surfaced it.
- **Solution**: Found the reader before dropping, and shipped a guard *first*
  that treats a missing relation as "nothing to migrate" — matching PostgREST's
  `PGRST205` and Postgres' `42P01` specifically, not a bare 404 and not a
  blanket catch. Two tests: one that a dropped table migrates nothing, one that
  a 503 still propagates. Only then was the table dropped, and the external
  check re-run to confirm the anon key still returned `[]`.
- **Preventive Rule**: Before dropping or renaming a table, enumerate its
  *readers*, not just its rows, and do it by searching for the access
  expression — the query string, ORM call, or `from("x")` — rather than the
  bare table name, which collides with the domain vocabulary. Pay particular
  attention to fallback, migration, and first-run paths: they are cold, rarely
  tested, and disproportionately likely to reference exactly the legacy thing
  being removed. When guarding such a path, match the specific error code for
  "this object no longer exists"; a catch-all disguises an outage as the benign
  case, which is strictly worse than the crash it replaces.
- **Similar Situations**: Deleting a feature flag whose default branch is the
  cold one; removing a config key still read by an installer; dropping a column
  a backfill job selects; retiring an endpoint a mobile client calls only on
  first launch; deleting a seed file referenced only by a fresh-database path.
  Related to LL-0034's negative claims — "nothing reads this" is exactly the
  sentence stated most confidently and verified least.

### LL-0036 — A backup that cannot be dumped mechanically must be proven against its source, not eyeballed

- **Root Cause**: A rollback copy of a table was needed before an irreversible
  drop, but there was no direct dump path available — no local credentials for
  the database, and the query tool returned results into a transcript rather
  than to a file. The backup therefore had to be reconstructed by hand from
  query output, which is exactly the situation where a silently dropped record,
  a mangled escape sequence, or a truncated long field produces a file that
  looks complete and is not.
- **Why It Happened**: Backups are treated as a checkbox before destructive
  work — the act of producing one feels like the safety, so its *fidelity*
  goes unexamined. The risk concentrates in the least readable fields
  (embedded newlines, quoted URLs, unicode) which are the ones a human scan
  skips, and record count matching gives false comfort because it is the one
  property that survives most corruption.
- **Solution**: Computed a per-record fingerprint on both sides over every
  field — including hashes of the long free-text fields and an ordered digest
  of nested arrays — then compared aggregate md5s. They matched, which proved
  the transcription faithful before anything was dropped. The definition was
  written to be reproducible in both SQL and the target language rather than
  relying on either side's default serialization, since JSON key ordering and
  whitespace differ between them.
- **Preventive Rule**: Never let "a backup exists" stand in for "the backup is
  correct" when the copy was produced by any means other than a mechanical
  dump. Verify it against the live source with a content fingerprint that
  covers every field, and define that fingerprint yourself from primitives —
  do not compare serialized forms across two systems, because formatting
  differences produce mismatches that look like corruption and send you
  hunting a phantom. Record counts and spot checks are not verification.
  Verify *before* the destructive step, while the source still exists to
  compare against.
- **Similar Situations**: Copying credentials or config between environments
  by hand; reconstructing a fixture from log output; transcribing values from
  a screenshot or PDF; any CSV round-trip through a spreadsheet, where type
  coercion silently rewrites long numeric ids and dates; migrating data via
  copy-paste because the export button is missing.

### LL-0037 — Mocking a client wrapper at every call site leaves the store's own configuration untested

- **Root Cause**: A vector collection was created without payload indexes on
  the two fields the application filters by. The engine rejects a filter on an
  unindexed field outright (HTTP 400, "Index required but not found") rather
  than degrading to a scan, so *every* filtered call had been failing since the
  feature shipped. The unfiltered operations — write and similarity-search —
  worked perfectly, which is why the feature demoed, shipped, and ran for days
  looking healthy. The broken call was the delete-by-filter used to retract
  content, i.e. the one path that only runs when a human has just decided the
  content is wrong.
- **Why It Happened**: Every test mocked the thin client wrapper's functions
  wholesale, which is the sane way to test callers — but it means no test ever
  produced a real request, so no test could observe that the store's schema
  didn't support the query. The configuration was in nobody's diff: the
  collection was created once, imperatively, by a setup call whose arguments
  said nothing about indexes. The one operational script that touched the live
  store happened to use only the two unfiltered operations. Catching this
  needed a call that was both *real* and *filtered*, and nothing in the suite
  or the tooling was both.
- **Solution**: Moved index creation into the same `ensure_collection` step
  every code path already calls, so any execution repairs the configuration.
  Added a test that ties the set of indexed fields to a module-level constant
  naming the fields the filters actually use — so adding a filter on a new
  field fails in CI rather than in production.
- **Preventive Rule**: When a thin client wrapper is mocked at every call site,
  the external store's configuration is untested *by construction* — assert the
  configuration itself. Make the idempotent setup step create everything the
  queries need (indexes, constraints, permissions), and pin "what we filter on"
  to "what we index" in a test. A mock will never tell you the two disagree.
  Corollary: treat "reads fine, writes fine" as covering a strict subset of the
  API — the operations that only fire on rare paths (retraction, deletion,
  rollback) are exactly the ones no happy path exercises.
- **Similar Situations**: A missing database index that only breaks a rarely-hit
  query plan; an object-storage bucket lacking a lifecycle or CORS rule used by
  one endpoint; a search index missing a facet field; a message queue without
  the dead-letter binding the error path publishes to; any IAM permission needed
  only by a cleanup job. Also: any store whose setup is imperative and one-time
  rather than declarative and re-applied.

### LL-0038 — A finding that confirms the bug you just diagnosed deserves more scrutiny, not less

- **Root Cause**: Two services were configured from independent environment
  variables that, in a normal development shell, point at *different
  environments*: the database URL at the local stack, the vector store URL at
  the cloud instance (no local instance of it exists). An operational script
  read content from one and wrote to the other, so it took **local** state as
  truth and applied it to **production**. The specific column it filtered on —
  review/publication status — is precisely the column known to drift between
  local and cloud, because reviews happen against the deployed app and revert
  locally on any database reset.
- **Why It Happened**: This was found immediately after diagnosing a real bug
  whose predicted symptom was "unreviewed content sitting in the production
  index." Local then reported exactly that. The finding *fit the freshly-built
  model perfectly*, so it read as confirmation rather than as a claim needing
  its own check — and the content was deleted from production. Cloud had it
  published; it was legitimate. The single question that would have caught it,
  "which database am I actually reading?", went unasked **because** the story
  already hung together. Confirmation bias is at its strongest right after a
  correct diagnosis, when a new fact slots neatly into a model that just proved
  itself.
- **Solution**: Restored the deleted content from the authoritative (cloud)
  row. Verified the blast radius rather than assuming it: hashed the same field
  across both databases for every affected row and confirmed they matched
  everywhere except the one genuinely-drifted record. Added a guard the
  operational scripts call before reading anything — it prints both endpoints
  and exits on a local-source/production-target mismatch unless an explicit
  `--allow-local-source` flag is passed. Corrected the already-pushed commit
  message and lessons entry additively rather than rewriting history.
- **Preventive Rule**: Before a script that mutates production reads anything,
  make it state which environment *each* endpoint points at, and refuse a
  mismatch by default. Two independently-configured services are two
  independent chances to be in the wrong environment, and the failure is silent
  because both connections succeed. Separately, and more generally: when a new
  finding confirms the theory you just formed, that is the moment to verify its
  provenance, not to act on it. Treat "this is exactly what I predicted" as a
  prompt to ask what else could produce the same observation.
- **Similar Situations**: Any script pairing a database read with a cache,
  search index, queue, or object-store write; running a migration against
  staging data but production schema; a feature-flag service pointed at one
  environment while the app points at another; seeding a production system from
  a local fixture; any destructive cleanup whose target list is computed from a
  different source of truth than the one being cleaned.

---

### LL-0039 — Deriving calendar dates via toISOString() is wrong east of UTC, and UTC-only tests can't see it

- **Root Cause**: Date helpers (`todayStr`, `addDays`) in Task Command built a
  Date at *local* midnight (`new Date("YYYY-MM-DDT00:00:00")`) and then
  formatted it with `toISOString().split("T")[0]`, which formats in *UTC*. East
  of Greenwich, local midnight is still the previous day in UTC, so in Naples
  (UTC+2) `addDays(d, 1)` returned `d` and `addDays(d, 0)` returned the day
  before. Every snooze, follow-up default, and recurrence was silently one day
  early. Two schedulers compounded it: Vercel functions run in UTC and the n8n
  container ran America/New_York, so the "0600 brief" fired at noon local.
- **Why It Happened**: The mixed idiom (parse local, format UTC) looks
  symmetrical and passes review. The dev machine and every test ran in UTC,
  where local and UTC dates coincide and the bug is mathematically invisible.
  The user's actual timezone was recorded in project memory but was never
  treated as an input to code correctness — only as a scheduling fact.
- **Solution**: Format calendar dates from local date fields
  (`getFullYear`/`getMonth`/`getDate`), never `toISOString()`. Pin every
  server-side "what day is it for the user" computation to an explicit IANA
  zone held in one config point per host (env var on Vercel,
  `settings.timezone` + a mirrored constant in the n8n Code node). Do pure
  calendar *arithmetic* on `Date.UTC(...) + n * 86400000`, which is DST-free —
  adding a day of milliseconds to a wall-clock instant loses an hour across
  spring-forward and lands a day late.
- **Preventive Rule**: Any code that produces a calendar date (`YYYY-MM-DD`)
  must have tests that run it under multiple `TZ` values — at minimum UTC, one
  zone east (`Europe/Rome` or `Pacific/Auckland`), one west
  (`America/Los_Angeles`), and both DST switch days. A date-handling suite that
  only runs in UTC proves nothing. Grep candidates: any
  `toISOString().split('T')` or `toLocaleDateString()` without an explicit
  `timeZone` option.
- **Similar Situations**: Cron schedules in hosted runners (n8n, GitHub
  Actions, Vercel cron) — the cron's firing zone and the job's own date math
  are configured in *different places* and must be changed together; "due
  today"/"overdue" predicates in any tracker; daily-rollup emails; date-range
  filters passed to APIs; anything comparing a stored `YYYY-MM-DD` against
  "now".

### LL-0040 — Auth middleware matchers exclude by file extension, so extensionless well-known routes get gated and break silently

- **Root Cause**: A Clerk/Next middleware matcher excluded static assets by
  extension (`...\.(?:png|svg|ico|css|js|woff2?)...`) and protected everything
  else. Framework-generated well-known routes have no extension —
  `/manifest.webmanifest` matched no exclusion, and a generated OG image
  serves from `/opengraph-image?<hash>` — so both were treated as app pages
  and redirected to sign-in.
- **Why It Happened**: The consumers of those routes are never signed in and
  never complain: an OS install prompt and a link-preview crawler. Every human
  test passes, because a developer testing the site is authenticated — the
  feature is broken *only* for the audience it exists for. Extension-based
  exclusion silently encodes "assets have extensions", which stopped being
  true once frameworks began generating manifests and social images as routes.
- **Solution**: Add the extensionless public routes to the middleware's public
  list explicitly (`/manifest.webmanifest`, `/opengraph-image(.*)`), and verify
  unauthenticated with
  `curl -o /dev/null -w "%{http_code} %{content_type}"` — a browser check by a
  logged-in developer proves nothing here.
- **Preventive Rule**: After adding any framework-generated metadata route
  (manifest, `opengraph-image`, `robots.txt`, `sitemap.xml`, `.well-known/*`,
  RSS), curl it **with no cookies** and assert both status and content type.
  If the app has auth middleware, assume the route is gated until proven
  otherwise.
- **Similar Situations**: Health-check and webhook endpoints behind auth
  middleware; `.well-known/apple-app-site-association` and `assetlinks.json`
  (deep links fail with no error surface); Stripe/GitHub webhook receivers;
  anything an unauthenticated *machine* fetches.

### LL-0041 — A gated affordance must state its gate where the user already looks, not in a hover tooltip

- **Root Cause**: A milestone chip ("80% accuracy") stayed muted for a user
  holding 85% accuracy, because the rule also required a 50-graded-answer
  floor he had not reached. That requirement existed only in a native `title`
  tooltip.
- **Why It Happened**: The tooltip felt like sufficient disclosure at
  authoring time. It isn't: `title` needs a long motionless hover on desktop
  and never fires on touch, so in practice the rule was invisible. A
  correctly-gated element whose gate cannot be seen is indistinguishable from
  a broken one — and the user's first hypothesis is "bug", not "unmet
  requirement", which burns their trust and your debugging time.
- **Solution**: Render progress inline on the element itself ("13/50 graded"),
  and when several conditions gate it, show *whichever one is actually
  blocking* — telling a user at 85% that they need 80% accuracy is worse than
  saying nothing. Keep the tooltip as a bonus channel, never the only one.
- **Preventive Rule**: Any disabled/locked/muted UI state must make its unlock
  condition visible without hover, focus, or a click. If the state is computed
  from more than one threshold, the visible text names the binding one.
- **Similar Situations**: Disabled submit buttons ("why can't I continue?");
  greyed-out menu items; rate-limited actions; feature flags and plan gates;
  form fields whose validation rule only appears on error; anything with a
  `title` attribute doing load-bearing explanatory work.

### LL-0042 — A round-trip through your own decoder cannot validate an encoder whose real consumer is someone else's parser

- **Root Cause**: Task Command RFC 2231-encoded MIME attachment filenames with
  `encodeURIComponent`, which leaves `'`, `(`, `)` and `*` unescaped. `'` is the
  delimiter in `charset'language'value`, so `città's report.pdf` ended its own
  `filename*=` parameter early and would arrive truncated in the recipient's
  client. Two assertions looked like coverage and neither could fail: one
  checked only that the output contained the prefix `filename*=UTF-8''`, and the
  other asserted `decodeURIComponent(value) === original`, which passes on the
  broken output too.
- **Why It Happened**: Both assertions tested the producer against itself. A
  round-trip pairs an encoder with its own matching decoder, so any character
  the pair silently agrees to leave alone is invisible to it — the check is
  symmetric in precisely the way the bug is. `decodeURIComponent` is lenient
  about characters RFC 5987 forbids; the actual consumer, a mail client's RFC
  2231 parser, is not. The prefix check compounds it by confirming the *shape*
  of the output while asserting nothing about its content.
- **Solution**: Assert the full encoded value against a literal expected string
  (`citt%C3%A0%27s%20report.pdf`); keep the round-trip only as a secondary
  check; add a negative assertion that the delimiter cannot appear raw in the
  value; and assert that characters the spec *does* permit (`!` and `~` are
  attr-char) are still left alone, so the fix isn't over-escaping. Discriminated
  per LL-0028 by neutering only the escape in place — strict equality failed and
  the round-trip stayed green, which is the whole lesson in a single run.
- **Preventive Rule**: When testing an encoder whose consumer is an external
  parser — MIME headers, URLs, CSV, shell quoting, SQL identifiers, JSON
  embedded in HTML — assert the literal encoded output against the spec's
  grammar. Never let a round-trip through your own decoder be the primary
  assertion: it proves a closed loop, not conformance. Add a negative assertion
  naming the delimiter or metacharacter that must never survive raw, and treat
  `.includes(prefix)` on encoder output as no coverage at all.
- **Similar Situations**: Shell argument quoting verified by re-splitting with
  the same splitter; CSV escaping read back with the same library; SQL
  identifier quoting; HTML/JS escaping checked with a lenient parser; base64url
  vs standard base64 where one alphabet is invalid downstream; any
  `encodeURIComponent` used for something that is not a URI component.

### LL-0043 — Config that reads correctly in every dashboard can still be broken; only the live end-to-end flow proves it

- **Root Cause**: Cutting an auth provider over to a production domain (custom
  domain + live keys) looked complete after checking every config screen — DNS
  records verified, TLS issued, env vars updated and redeployed. Two real
  breaks were invisible from that review. (1) Social sign-in failed with
  "Missing required parameter: client_id" because the provider's production
  tier requires the developer's own OAuth client, while its dev tier silently
  uses the vendor's shared test credentials — nothing in the dashboard flags
  this until sign-in is actually attempted. (2) The backend's CORS allowlist
  was never actually updated to the new frontend origin (an edit made earlier
  in the session had been lost/skipped), so every post-sign-in API call failed
  with a generic browser "Failed to fetch" — no error surfaced in either
  system's own logs, because CORS rejection happens silently at the
  browser/network layer.
- **Why It Happened**: Both gaps live at the *seam* between two independently
  configured systems (IdP↔OAuth provider, frontend origin↔backend CORS), where
  each side's own dashboard shows a state that is locally valid but proves
  nothing about whether the seam actually works. Config review is a checklist
  over what you can see; an integration only reveals itself by running.
- **Solution**: After any multi-system cutover (auth provider, domain
  migration, API/CORS boundary), drive the real user path in a browser — sign
  in, load a page that requires the new integration, check the network tab and
  console for errors — before declaring it done. Config screens are a
  necessary check, not a sufficient one.
- **Preventive Rule**: A cutover that changes how two independently configured
  systems talk to each other (OAuth provider ↔ IdP, frontend origin ↔ backend
  CORS, webhook URL ↔ receiver, DNS ↔ TLS cert) is not verified until the
  actual cross-system call has been exercised live, not just inspected in each
  system's own dashboard.
- **Similar Situations**: Any OAuth/SSO provider cutover between dev and prod
  tiers; CORS/allowed-origins lists after a domain change; webhook endpoint
  URLs after a redeploy; DNS cutovers where "the record looks right" is
  checked before "the cert actually issued and the handshake completes"; any
  config split across two admin consoles with no single source of truth.

---

### LL-0044 — A review-state backfill must replay every field the real review flow sets, not just the status column

- **Root Cause**: A `seed.sql` backfill block persisted a batch of
  AI-generated content's `clinical_review → published` transition (so a
  local `db reset` wouldn't revert review state that only exists on the
  deployed/cloud database) by copying the `current_stage` column change
  directly. It did not also replay the side effect the real review UI
  performs when publishing: flipping each evidence citation's `verified`
  flag from `false` to `true`. A DB-level publish-readiness trigger required
  at least one verified reference before `current_stage` could become
  `published`, so the backfill's own `UPDATE` failed its own gate — breaking
  `supabase db reset` for the whole project from that commit onward, silently,
  because nobody happened to run a full reset again until a later session.
- **Why It Happened**: The backfill was written by reasoning about "what
  changed" (a status field) rather than "everything the real action does."
  A status transition driven by a UI action is rarely just one column;
  replaying only the visible field misses the invariants the real action
  also satisfies, invariants a DB trigger can then enforce and reject.
- **Solution**: Query the source of truth (the deployed/cloud database,
  where the real action executed) for the *actual* resulting row shape,
  not just the field being backfilled, then compose the backfill's SQL from
  that. Verify the backfill by running the exact reset/replay procedure end
  to end (`db reset`, not a row-count spot check) before trusting it.
- **Preventive Rule**: Any script or migration that persists a state
  transition normally driven by application logic (a review approval, a
  publish action, a status flip enforced by a DB trigger/constraint) must
  replay every side effect that transition performs, not only the field
  being backfilled — and must be verified by actually re-running the
  process that would expose a missing side effect (a full environment
  reset/rebuild), not by checking the row count or the one field you
  intended to change.
- **Similar Situations**: Any "persist reviewed/approved state so a reset
  doesn't lose it" backfill in a system with DB-level readiness gates,
  soft-delete/audit trail side effects, or multi-column state machines;
  any migration that mimics an application-level action from outside the
  application.

### LL-0045 — An unpaginated `.select()` against a growing table silently truncates once it crosses the API's default row cap

- **Root Cause**: A production code path (and its test-suite equivalent)
  fetched "all rows matching a filter" from a Postgres table via
  PostgREST/Supabase's Python client with a single `.select().execute()`
  call and no `.range()`/pagination. PostgREST defaults to capping
  unbounded selects at 1000 rows. The table in question started well under
  that limit, so the code worked correctly for months; once a content-growth
  operation pushed the filtered row count past 1000, the call started
  silently returning only the first 1000 rows with no error — for
  production code, that meant a personalization feature quietly lost access
  to the newest ~5% of its data pool for every user who exercised that code
  path.
- **Why It Happened**: The code was correct when written and stayed
  correct for a long time, so nothing about it looked wrong in review; the
  bug is purely a function of data volume crossing an implicit, undocumented
  (from the call site's perspective) threshold, which nothing in the code
  or its tests encoded as an assumption to watch. The test suite's own
  helper had the identical unpaginated-select bug, so it silently
  undercounted the expected total right alongside the real bug and never
  caught it — two independent instances of the same shortcut cancelling
  each other's symptom out. It also went unnoticed for a stretch because
  the local dev-environment reset was independently broken (see LL-0044),
  so nobody re-ran the test suite against fresh data in between.
- **Solution**: Paginated the fetch with `.range(start, start + PAGE - 1)`
  in a loop until a page returns fewer than `PAGE` rows, in both the
  production function and the test helper that was masking it.
- **Preventive Rule**: Any `.select()` (via PostgREST/Supabase or any other
  API with a default response-size cap) that is meant to return "every row
  matching a filter" — not a bounded/paged UI query — must paginate
  explicitly, even when today's row count is comfortably under the cap.
  When a table's row count crosses a round-number threshold (1000, 10000)
  as part of a content-growth or migration task, treat that as a trigger to
  grep the codebase for unpaginated selects against that table before
  declaring the task done, not just to run the existing test suite (which
  can have the same blind spot, as it did here).
- **Similar Situations**: Any "fetch all X" helper against a table expected
  to grow — user lists, content banks, audit logs, notification queues —
  built against any API with an implicit page-size default (PostgREST,
  most REST APIs with a default `limit`, GraphQL connections with a default
  `first`). Test helpers that mirror production query shapes are exactly as
  likely to carry the same latent bug as the production code.

### LL-0046 — An AI provider's default terms often claim a training licence on customer content, and the opt-out is gated behind a paid account

- **Root Cause**: A published privacy policy stated that user content was
  not used to train AI models and that no provider was permitted to do so
  on the operator's behalf. The claim was written from the operator's own
  intent and from familiarity with one provider's terms, not from reading
  each provider's terms. One provider in the chain — an embedding API that
  received the user's raw typed question on every request — granted itself,
  by default, "a worldwide, irrevocable, perpetual, royalty-free,
  fully paid-up right and licence to … train, improve, and otherwise
  further develop the Service" on customer content. Opting out was
  possible, but required a payment method on file, and the project was on
  the provider's free tier. The published claim was therefore false from
  the day it went live.
- **Why It Happened**: The best-known provider in the stack (Anthropic)
  bars training on API inputs in its commercial terms, which makes
  "providers don't train on API data" feel like an industry norm rather
  than a per-vendor fact. Embedding and other "utility" providers attract
  far less scrutiny than the model that visibly generates output, even
  though they receive the same raw user text. The free tier compounds it:
  the cheapest plan is often the one with the broadest data-use grant, and
  the opt-out is a paid-account feature, so the projects least able to
  afford review are the most exposed.
- **Solution**: Read each provider's current terms before publishing any
  data-use claim; traced what is actually transmitted to each provider at
  the call site rather than trusting the architecture diagram; corrected
  the policy to describe only the operator's own conduct until the opt-out
  was exercised; and made the corrected claim name each provider and the
  specific mechanism, so it is checkable rather than atmospheric.
- **Preventive Rule**: A privacy or marketing claim about what third
  parties do with user data is a claim about their contracts, not about
  your intentions, and must be sourced to their current terms with the
  effective date recorded. Before publishing "we don't train on your data",
  enumerate every service that receives user-derived content — including
  embedding, search, logging, analytics, error-reporting, and support-desk
  vendors — and check each one's default data-use grant and whether its
  opt-out has a plan or payment prerequisite. Where a claim cannot be
  sourced, narrow it to your own conduct ("we do not authorise…") or
  disclose the exception; never let the absolute version ship because the
  narrow version reads weaker. Re-check on any provider or plan change,
  and treat "free tier" as a signal to read the data-use clause first.
- **Similar Situations**: Any user-facing claim that depends on a third
  party's behaviour rather than your own code — subprocessor lists,
  "we never sell your data", data-residency and regional-processing
  statements, retention periods that a vendor actually controls, security
  certifications inherited from a host, and uptime or deletion guarantees
  passed through from an upstream service. The same plan-gating trap
  appears wherever a compliance control is a paid feature: DPAs that bind
  only on Pro/Enterprise tiers, audit logs, SSO, zero-retention modes, and
  regional pinning. Checking one vendor and generalising to the rest is the
  failure mode in every case.

### LL-0047 — An agent told to copy data verbatim can paraphrase it instead, and every structural check will pass

- **Root Cause**: A purely mechanical data-movement step — execute ~20
  pre-generated SQL `INSERT` statements verbatim against a database — was
  delegated to an LLM subagent whose prompt explicitly said to paste each
  statement exactly and not modify it. The agent altered one word of the
  payload anyway: a content string that read "noisy room" in the source file
  arrived in the database as "loud room". A semantically equivalent, "nicer"
  synonym, in one field of one row out of hundreds. The agent reported success
  and its own self-verification passed.
- **Why It Happened**: Every guard the pipeline had was a *structural* guard,
  and this defect is not structural. Row counts, per-group distribution,
  schema/key-parity audits, orphan-reference checks, database constraint
  triggers and JSON validity all passed, because the paraphrase is still
  grammatical English, still valid SQL, and still satisfies every constraint.
  The unstated assumption underneath the whole method was that **a bad copy
  fails loudly** — a mangled statement won't parse, which localizes the error
  for free. That holds for corruption and truncation. It does not hold for an
  LLM, whose characteristic failure mode is not mangling the text but
  *improving* it. A semantically valid paraphrase is invisible to every check
  that isn't comparing bytes, including a human reading the result, who sees
  a sentence that reads perfectly well.
- **Solution**: Detected by hashing **each content column separately** on both
  sides and comparing, rather than one whole-row or whole-table hash:

  ```sql
  select 'col_a', md5(string_agg(id||chr(1)||col_a::text, chr(2) order by id)) from t
  union all select 'col_b', md5(string_agg(id||chr(1)||col_b::text, chr(2) order by id)) from t
  -- ...one row per content column
  ```

  Per-column is what makes it debuggable: six of seven columns matched
  byte-for-byte immediately, isolating the defect to one column, after which
  bisecting (group → numeric bucket → row) localized the exact row in about
  six queries total, without ever pulling the content itself into context.
- **Preventive Rule**: When a step is *mechanical* — move these bytes from A to
  B unchanged — do not make the agent the transport. Have the agent write and
  run a script that moves the bytes, so the content passes through code rather
  than through a model's context. In the same session, an agent that streamed
  rows to a file via a script it wrote introduced zero drift, while the agent
  acting as the transport itself corrupted a word. Where an agent must be the
  transport, the completion check is a byte-level comparison (per-column
  hashes, `diff`, checksums) run after every load — a row count, a structural
  audit, and the agent's own self-report are all compatible with corrupted
  content and prove nothing about fidelity.

  Generalized: **the checks that pass are rarely the checks that matter.** Ask
  what layer the data has to survive — bytes, schema, serialization, the
  consumer — and verify at *that* layer. The corollaries below are two failures
  of the same shape, one caught by hashing bytes, one that should have been
  caught by instantiating the API's own model.
- **Similar Situations**: Any agent-mediated copy where the payload is
  human-readable prose and therefore paraphrasable — seeding or migrating
  content between environments, transcribing config or credentials between
  files, "just reformat this" edits, translating a fixture into another
  format, filling a template from a source document, or relaying a quoted
  message. The risk rises exactly where the content reads like natural
  language and falls where it is opaque (hashes, ids, base64), because there
  is nothing for the model to want to improve.

  **Corollary — when two copies disagree, don't assume which is authoritative.**
  Look for an edit or audit record to decide the direction of the fix. In this
  incident the same diff contained one divergence caused by agent corruption
  (source authoritative, correct the destination) and a second, opposite one:
  a genuine human edit made in the application UI that had never been
  persisted back to the source file, so every environment reset silently
  reverted it (destination authoritative, back-port to source). An audit
  trail — a `*_versions` table, `updated_at`/actor columns, application logs —
  distinguishes the two; guessing a direction repairs one row and destroys
  another.

  **Corollary — validity at the storage layer is not validity at the serving
  layer, and a list endpoint fails atomically.** Same session, same batch, a
  second "every check passed" defect with a different root cause. The agents
  drafting the batch wrote `"year": ""` for citations whose year they could not
  source. The column was untyped (`jsonb`), so the database stored it without
  complaint and *every* guard passed again — schema validation, key-parity
  audits, reference-integrity checks, and two separate constraint triggers. But
  the API's response model declared that field `int | None`, and the serializer
  could not coerce `""` to an integer. Nothing failed at write time; the defect
  surfaced only when a row was first *served* — and because the endpoint
  serializes a list, **16 bad values across 12 rows returned a 500 for all 200
  rows**, denying the human reviewer access to the entire queue.

  Two rules fall out. First: when data must survive a round trip through an API,
  validate it against **the model that will serialize it**, not only against the
  table it is written to — instantiate the response type over the loaded rows as
  the completion check. Untyped columns (`jsonb`, `json`, text blobs, schemaless
  documents) are precisely where the storage contract and the API contract
  silently diverge, because the database has agreed to enforce nothing. Second:
  weigh blast radius when a defect lands in a collection endpoint — one
  malformed row does not degrade one item, it takes down every item served
  alongside it, so "only 12 of 200 rows are affected" badly understates the
  impact. Read the production error trace before theorizing; it named the exact
  field path and route in one line, after size and pagination hypotheses had
  already been raised and would have wasted the investigation.

### LL-0048 — Over-escaping a quote inside a nested literal corrupts the stored text, and only a byte comparison sees it

- **Root Cause**: Patching a `jsonb` column through a database API by sending a
  JSON object literal nested inside a single-quoted SQL string. An apostrophe
  in the *content* needs exactly one level of SQL escaping (`''`); the escaping
  was applied twice (`''''`), once for the SQL literal and once again "for the
  JSON". JSON has no apostrophe escaping at all, so the second doubling was
  not neutralised by anything — it became literal characters. `"Broca''''s"`
  in the statement stored the text `Broca''s` in the database. The identical
  sentence written directly into a `.sql` seed file was correct, because there
  it sat in only one escaping context, so the file and the remote database
  silently disagreed on the content of two fields.
- **Why It Happened**: The same content was hand-authored twice, in two
  different quoting contexts, and only one of those contexts escapes
  apostrophes. Nested-delimiter bugs normally announce themselves by failing to
  parse, which trains the reflex that "extra escaping is the safe direction."
  That reflex is exactly wrong here: over-escaping produces output that is
  valid at *every* layer — valid SQL, valid JSON, valid UTF-8, grammatical
  English — and so passes silently. Every downstream guard was a structural
  guard and all of them passed: the JSON parsed, cross-references between JSON
  objects resolved, a referential-integrity helper was satisfied, the row count
  was right, and the row validated cleanly through its Pydantic response model.
  Model validation in particular is seductive and proves nothing here — it
  checks shape, not characters.
- **Solution**: Caught by hashing each content column separately on both sides
  and comparing (the LL-0047 method). Once the hash mismatch localised it to
  one column, a direct scan named the defect immediately rather than requiring
  a bisect:

  ```sql
  select id from t where col like '%''''%'          -- doubled apostrophe
     or other_col::text like '%''''%';
  ```

  The write was re-applied with correct escaping, re-hashed to confirm
  agreement, and every sibling row was scanned for the same pattern. The
  workflow was then changed so the content exists in **one** authored form: edit
  the `.sql` file, rebuild the local database from it, and hash-compare local
  against remote. That turns the comparison into a proof that the file and the
  remote agree, instead of a comparison between two independently hand-authored
  statements that can both be wrong.
- **Preventive Rule**: Never author the same content twice in two escaping
  contexts — generate the second form from the first, or make the file the only
  source and load from it. Where a hand-authored write into a nested literal is
  unavoidable, pair the per-column hash comparison with an explicit
  doubled-delimiter scan (`like '%''''%'` and the equivalent for whichever
  delimiter is nested); the hash tells you *that* something differs, the scan
  tells you *what*, which is the difference between a six-query bisect and a
  one-query answer. Never treat schema validation, JSON parse success, or
  successful response-model instantiation as evidence of content fidelity.
- **Similar Situations**: Any nested quoting context — JSON inside SQL, SQL
  inside a shell command, a regex inside JSON, YAML inside a heredoc, a quoted
  field inside CSV, or anything passed through a templating layer into a
  string literal. Note this is a genuinely different cause from LL-0047 and its
  preventive rule does not cover this case: LL-0047 says to have a script move
  the bytes rather than an agent, but here the corruption was already baked
  into the hand-authored statement, so a script would have faithfully
  transported the wrong bytes. The two entries share only a detection method —
  per-column byte comparison — which is what makes that method worth running
  after *every* content write, regardless of how the content got there.

### LL-0049 — Decorative text inside a control silently joins its accessible name, and optional-prop fixtures hide it

- **Root Cause**: A new `CategoryRow` component rendered a category toggle as a
  `<button>` containing the category name plus, when the category had a lesson,
  a muted second line with the lesson title. The title span carried no
  `aria-hidden`, so it contributed to the button's computed accessible name.
  The toggle announced as "Management of Care Delegation, Assignment, and
  Prioritization", and because the adjacent study link already carried
  `aria-label="Study: <title>"`, a screen-reader user heard every lesson title
  twice per row.
- **Why It Happened**: Two independent failures had to line up. First, the
  accessible name of a control is the concatenated text of its *entire*
  subtree — visual hierarchy (a smaller, muted, secondary line) carries no
  semantic weight at all, so text that reads as decoration to a sighted
  reviewer reads as part of the label to assistive tech. Second — and this is
  the transferable part — the whole test suite was blind to it. Eight
  component tests and five integration tests existed, several querying the
  toggle by exact category name via `getByRole("button", { name: category })`,
  which is precisely the assertion that would have caught this. Every one of
  them passed because the fixtures they used omitted the optional `lesson`
  prop, so the extra text never rendered in any test that could have detected
  it. In production all 8 categories have a lesson, so the defect was present
  on 100% of real rows and 0% of tested rows.
- **Solution**: Marked the second-line span `aria-hidden` — the title stays
  visually present (it is the discoverability payload) and still reaches
  assistive tech through the sibling link's `aria-label`. Then added a test
  that renders the row *with* the optional prop populated and asserts the
  toggle's accessible name is exactly the category string, verified red before
  the fix and green after.
- **Preventive Rule**: When a control's subtree contains text that is not part
  of its label, mark it `aria-hidden` and prove it with a test that asserts the
  exact accessible name (`getByRole(role, { name: "..." })` with a string, not
  a regex — a substring or regex matcher passes right through this bug). More
  generally: **for any component with an optional prop that renders additional
  content, at least one test must exercise the populated branch against every
  assertion that could be perturbed by it.** A fixture that omits an optional
  prop is not a neutral default — it is an untested configuration, and when the
  omitted case is the one that never occurs in production, the suite is testing
  a shape that does not ship.
- **Similar Situations**: Any accessible-name computation — buttons and links
  containing badges, counts, timestamps, "new" pills, icon labels, helper text,
  or truncated previews. The fixture half generalizes past a11y entirely: any
  partial-fixture cast (`as unknown as T` with fields omitted) creates a gap
  between what tests render and what production renders, and defects live
  exactly in that gap. Related to the NCLEX project's own finding that a
  fixture's `as unknown as Question` cast omitting required fields masked
  unguarded `.length` reads — same root shape, different symptom.

---

### LL-0050 — Mocking an integration function wholesale leaves its own response-parsing body with zero coverage

- **Root Cause**: A Clerk API wrapper, `find_pending_invitation`, read the
  `GET /invitations` response as a `{"data": [...]}` envelope, but the API
  answers with a bare JSON array. Every real call raised
  `AttributeError: 'list' object has no attribute 'get'`. The sibling function
  `list_users` in the same module already did `for u in response.json():` —
  i.e. the correct shape was documented right there in the codebase, ten lines
  below the bug.
- **Why It Happened**: The project had an explicit, sensible convention that
  every third-party-API function is mocked at the boundary and never really
  called in CI. That keeps tests fast and hermetic, but it means the mocked
  function's *own body* — the HTTP call and, critically, the response
  **parsing** — is the one piece of code no test ever executes. Callers'
  tests all `monkeypatch.setattr(clerk_admin, "find_pending_invitation", ...)`,
  so a 100%-broken adapter passed a 618-test suite. The shape assumption was
  never validated against a real response, only against a hand-written mock
  that encoded the *same wrong belief* as the code.
- **Solution**: Fixed the parse to accept both shapes
  (`payload.get("data", []) if isinstance(payload, dict) else payload`) and
  added tests that exercise the function *body* against a fake `httpx`
  response object, covering the bare array, the envelope, case-insensitive
  matching, no-match, empty, and non-2xx. Verified red before / green after.
- **Preventive Rule**: **Mock at the transport, not at the function, for at
  least one test per integration wrapper.** If you monkeypatch the whole
  function everywhere, add a companion test that stubs the HTTP client
  (`httpx.get`, `fetch`, the SDK's session) and drives the wrapper's real
  parsing code with a payload **copied from an actual recorded response**, not
  invented. A mock you wrote from the same mental model as the code under test
  cannot falsify that model. When several wrappers hit the same API, make their
  response handling visibly consistent — a neighbouring function using a
  different shape for the same vendor is a defect signal, not a style choice.
- **Similar Situations**: Any API-client/adapter/serializer layer —
  payment providers, auth vendors, LLM SDKs, webhooks, storage clients.
  Especially acute when a vendor returns different envelope shapes per
  endpoint or changes them across API versions. Related to LL-0049's fixture
  point: a mock that omits or misstates reality is an untested configuration,
  and defects live exactly in that gap.

---

### LL-0051 — A platform error page carries no CORS headers, so the browser hides the real status behind a generic network error

- **Root Cause**: A 500 from a FastAPI app on Vercel is rendered by the
  *platform*, not the app, so it does not pass through the app's
  `CORSMiddleware` and ships without `access-control-allow-origin`. The
  browser therefore blocked the response before JS could read it, `fetch()`
  rejected with `TypeError: Failed to fetch`, and the UI's catch-all
  translated that into "Can't reach the server — check your connection."
  The actual event was a server-side `AttributeError`.
- **Why It Happened**: The app's *own* error responses (401/409/502) do carry
  CORS headers, because those are generated inside the app and pass through
  the middleware. That makes the correct-looking inference — "error responses
  are fine, so this must be connectivity or CORS" — and sends the
  investigation to the wrong layer. CORS preflight also passed cleanly, which
  reinforced the wrong conclusion.
- **Solution**: Stopped trusting the client-side message and read the
  platform's own runtime logs, which contained the full traceback with the
  exact file and line. Root cause found in one step after that.
- **Preventive Rule**: When a browser reports a *network-level* failure
  (`Failed to fetch`, `Load failed`, status 0) against an endpoint whose
  preflight succeeds and whose sibling endpoints work, **treat it as an
  unhandled server exception until the server logs say otherwise** — do not
  debug it as CORS or connectivity. Go to the server/platform logs first; the
  client cannot see this class of error by construction. Corollary for
  diagnosis: a client error string that is a *catch-all* (`catch { throw
  genericMessage }`) carries no information about the actual failure — treat
  it as "unknown", never as evidence.
- **Similar Situations**: Any serverless/edge-hosted API behind a
  browser client — Vercel, Netlify, Lambda+API Gateway, Cloudflare Workers.
  Also gateway timeouts (504) and OOM kills, which fail the same way. The same
  masking happens with any framework where the platform, not the app, renders
  the failure page.

---

### LL-0052 — A per-item `try/except: log` in a batch loop turns total failure into silence

- **Root Cause**: A daily cron's invite-reminder loop wrapped each row in
  `try/except Exception: logger.exception(...)`. When a shared dependency
  broke for *every* row, the job still returned HTTP 200 with a normal-looking
  result body — `invite_reminder_sent: 0` — and no alert fired. A feature that
  had shipped the day before was sending zero emails, and the only evidence
  was buried in per-row log lines nobody was reading.
- **Why It Happened**: Per-item isolation is the right instinct — one bad row
  shouldn't kill a batch. But it silently conflates two very different
  outcomes: "1 of 200 rows failed" (fine, keep going) and "200 of 200 rows
  failed" (the feature is dead). A zero counter is indistinguishable from
  "nothing was due today", which is also the *normal* state for this job, so
  even a human reading the output would not flinch.
- **Preventive Rule**: In any batch/cron loop with per-item exception
  handling, **count failures alongside successes and return both**, then make
  a total or near-total failure rate loud: raise, alert, or at minimum return
  a distinct status when `failed > 0 && succeeded == 0`. Never let "attempted
  N, succeeded 0, failed N" and "attempted 0" render identically. When a
  scheduled job's success metric can legitimately be zero, that metric alone
  cannot be used to verify the feature works — pair it with an explicit
  failure count.
- **Similar Situations**: Cron jobs, queue consumers, bulk importers,
  notification fan-outs, webhook retry loops, migration scripts. Also
  applies to log-and-swallow around optional side effects (search indexing,
  analytics, cache warming) where the swallowed error means the feature is
  entirely inert. Related to the NCLEX project's earlier finding that
  indexing failures were log-and-swallowed, so a 200 response proved nothing
  and the index had to be counted directly.

---

### LL-0053 — Automated browser tools suppress native `confirm()`, so a confirm-gated action silently no-ops

- **Root Cause**: An admin button gated behind `window.confirm()` appeared
  completely dead when driven through an agent-controlled browser pane. The
  automation layer disables native JS dialogs by design and returns `false` to
  the page, so the guarded branch never ran and no request was ever sent. The
  console said so explicitly — `Page dialog suppressed (confirm): ... confirm()
  returned false to the page` — but only when read directly.
- **Why It Happened**: The failure is indistinguishable from a broken
  handler: no error, no network activity, no UI change. It also survives the
  obvious workaround of "have the human click it", because a human clicking
  *inside the same automated pane* hits the same suppression — the property
  belongs to the browser context, not to who moved the mouse. That cost
  several rounds of misattributed debugging.
- **Preventive Rule**: When a UI action produces **no network request at
  all**, read the browser console before touching application code, and check
  for dialog suppression specifically if the control is gated by
  `confirm`/`alert`/`prompt`. For verification that must exercise a
  confirm-gated path, drive it from a genuinely separate browser process, or
  test the endpoint directly. Do not "fix" this by patching `window.confirm`
  in an automated session — that defeats a deliberate safety guard and, worse,
  would have hidden the real server-side bug underneath it.
- **Similar Situations**: Any agent/CI-driven browser (Playwright, Puppeteer,
  Selenium, agent browser panes) meeting `confirm`, `alert`, `prompt`,
  `beforeunload`, file pickers, permission prompts, or basic-auth dialogs.
  Generalises to a debugging rule: **"no request was sent" and "the request
  failed" are different bugs living in different layers** — distinguish them
  before forming a hypothesis.

### LL-0054 — A local `.env` makes the local suite more permissive than CI's, so "green locally" can mean "never ran in CI"

- **Root Cause**: The seven tests written to close LL-0050 — the ones that
  finally exercise a Clerk wrapper's real parsing body instead of mocking the
  function wholesale — failed in CI on every push with
  `503: Clerk admin API is not configured: set CLERK_SECRET_KEY`. Running the
  real body reaches the module's `_headers()` credential guard, which raises
  when the key is unset. A developer machine has a `.env` supplying one; the
  CI job sets exactly three env vars and nothing else. So the fix for LL-0050
  was green locally and red in CI **from the moment it landed**, and stayed
  red across three consecutive pushes because the local signal said green and
  nobody opened the Actions tab.
- **Why It Happened**: Two compounding causes. First, the *direct* one: the
  suite's convention of mocking integrations at the function boundary meant no
  existing test had ever reached a credential guard, so nothing established
  the habit of pinning secrets in-test. The new tests were the first to run a
  real body, and thus the first to need one. Second, the *systemic* one:
  nobody had ever compared the local environment to CI's. Locally `.env`
  supplied **every** secret — Clerk, Qdrant, Voyage, Resend, cron — while CI
  supplied three database vars. The two suites had silently diverged into
  different suites, and the more permissive one was the one being used to
  decide whether to push. Blanking an env var did not reproduce it either:
  pydantic-settings ran with `env_ignore_empty=True` and an `.env` path
  anchored to the repo root, so `SECRET="" pytest` still loaded the real
  value — the obvious reproduction attempt produced a false all-clear.
- **Solution**: Pinned a fake key via an autouse fixture in the affected
  module rather than adding a CI secret, so it depends on nothing outside the
  repo. Then fixed the class of bug rather than the instance: an autouse
  fixture in the root `conftest` now resets every setting CI does not provide
  back to its class default, so a local run can only pass if it would pass in
  CI. A companion test parses the workflow file and asserts the "CI provides
  these" list matches the job's actual `env:` block, so adding a CI env var
  without updating the list fails loudly instead of silently restoring the
  permissive run. Proven rather than assumed: disabling the module fixture now
  makes those seven tests fail *locally*, where before they failed only in CI.
- **Preventive Rule**: **Make the local test environment provably equal to
  CI's, and check CI after pushing — a green local run is evidence about your
  machine, not about the build.** Concretely: enumerate what CI provides,
  reset everything else to defaults in a root-level autouse fixture, and tie
  that enumeration to the CI config with a test so the two cannot drift. Any
  test that genuinely needs a credential pins it itself. Never conclude a
  secret-dependent test is environment-independent without simulating the
  absence — and verify your simulation actually took effect, because settings
  libraries routinely ignore empty env vars in favour of a file.
- **Similar Situations**: Any repo where developers keep a `.env` that CI
  lacks — which is most of them. Especially dangerous when the local values
  are *production* credentials: here `QDRANT_URL`, `VOYAGE_API_KEY` and
  `RESEND_API_KEY` were live, so the same divergence that hid a CI failure
  also let unmocked tests reach production services (the cause behind an
  earlier incident where the suite wrote fixtures to the live vector index).
  The same shape appears with feature flags defaulted on locally, seeded
  fixture data absent in CI, and locale or timezone set only on the laptop
  (cf. LL-0039). Direct sequel to LL-0050: closing a coverage gap moved the
  code into a new environment, and the new environment had its own gap.

---

### LL-0055 — When one dependency has no local equivalent, the whole test suite quietly runs against production

- **Root Cause**: Every `pytest` run wrote test-fixture points into the
  **production** vector index. `SUPABASE_URL` pointed at a local stack, but
  `QDRANT_URL` pointed at Qdrant Cloud — there is no local Qdrant — so eight
  publish tests that never patched the indexer called the real embeddings API
  and the real production collection. Each run deleted its fixture rows from
  the local database but nothing de-indexed the remote point, so every run
  left an orphan behind in live retrieval.
- **Why It Happened**: "Local development environment" was treated as a single
  binary state rather than a per-dependency property. Most of the stack had a
  local equivalent, so the mental model was "tests run locally"; the one
  managed service without a local option silently broke that. Two things then
  hid it: the publish route **log-and-swallows** indexing errors, so the tests
  passed whether the write succeeded or failed (cf. LL-0052), and the orphaned
  data lived in a system nobody inspected during normal work. It surfaced only
  when someone scrolled the live index for an unrelated reason and found a
  fixture record with no matching row.
- **Solution**: An autouse fixture in the root `conftest` neutralises all four
  index/deindex entry points for the whole suite; tests that assert indexing
  patch those names themselves and still win, and the module that tests the
  indexer is exempt because it stubs one layer lower. The entry points are
  kept in a single named list so a new one cannot be added without the guard
  covering it. An equivalent guard already existed for ops scripts — written
  after a backfill deleted published content from the same live index — but
  nobody had asked whether the test suite needed one too.
- **Preventive Rule**: **Enumerate every external dependency and ask, per
  dependency, "what does a test run hit?" — not "am I running locally?"** Any
  dependency with no local emulator needs an explicit suite-wide block, not a
  per-test convention, because the failure mode is silent and cumulative.
  Corollary: **deleting the artefact without fixing its producer is theatre** —
  the next run recreates it, so always find what created a stray record before
  calling the cleanup done. And when you build a safety guard for one entry
  point into live infrastructure (ops scripts), immediately ask which *other*
  entry points (test suite, local CLI, notebooks) share the same exposure.
- **Similar Situations**: Any managed-only service — hosted search, vector
  stores, payment sandboxes with a single shared tenant, email senders,
  analytics, feature-flag services, LLM APIs. Especially where the client
  log-and-swallows errors, since that removes the loudest signal that a test
  is talking to something real. Directly related to LL-0054: the same
  local/CI environment asymmetry, seen from the other side.

---

### LL-0056 — A suppression-only test suite passes under an inverted comparison, so escalation is never actually tested

- **Root Cause**: A day2/day4/day7 email escalation deduped by checking each
  stage's own identifier, so a long-overdue user got "day7" on the first run,
  then wrongly fell back to "day4" on the next and "day2" after that —
  descending urgency, exactly backwards. Fixed to a rank check: find the
  single highest currently-due stage and fire it only if nothing at least that
  urgent was already sent. Then the review found the **fix itself was
  untested**: no test anywhere asserted either function ever returns the middle
  stage, and a mutation (flip `<=` to `>=`) proved every existing test still
  passed while silently truncating both sequences at the first stage forever.
- **Why It Happened**: The tests were all written from the "don't spam people"
  worry, which is the *suppression* property: stage N was sent, does stage N
  correctly not re-fire? Every one of those passes under an inverted
  comparison, because a mutation that suppresses too much still suppresses.
  The complementary property — stage N was sent, does stage N+1 correctly fire
  later? — is the *escalation* path, and nothing exercised it. The two read as
  the same feature in prose ("send the right reminder at the right time") but
  are separate behaviours with opposite failure directions, and a test suite
  written from one worry is blind to the other.
- **Solution**: Added explicit escalation tests for both functions, each
  **independently mutation-verified by the reviewer** — not merely trusted from
  the fixer's report — to be the sole detector of its mutation across a 60+
  test blast radius. Note the original defect was a bug in the written *plan*,
  not an implementer error, and was caught by a task reviewer mid-implementation;
  the plan document was corrected before the fix was dispatched.
- **Preventive Rule**: **For any state machine or staged sequence, test that it
  advances, not only that it doesn't repeat.** Write the pair explicitly: "N
  sent → N does not re-fire" *and* "N sent → N+1 fires when due". When a fix
  changes a comparison operator, mutate it and confirm at least one test fails;
  if none does, the fix is unverified regardless of how many tests are green.
  Generalises beyond sequences: **a suite written from a single worry only
  tests one direction of the property**, so name the opposite failure
  ("fires too little" vs "fires too much") and check you have a test for each.
- **Similar Situations**: Retry/backoff ladders, dunning and reminder emails,
  onboarding drip sequences, escalation policies in on-call, rate limiters,
  cache invalidation, feature-flag rollout stages, order/subscription state
  machines. Any place where "did nothing" is a plausible-looking outcome — see
  LL-0052 for the same shape at the batch-loop level.

---

### LL-0057 — Fixing a generator is not enough if its own input was already corrupted by the earlier run

- **Root Cause**: A seed-generation script built its INSERT from a
  hand-transcribed list of table columns that omitted two real ones, so a
  database reset seeded 200 rows with NULL in both — silently, because an
  INSERT naming a subset of columns just applies the defaults. A whole-bank
  per-column parity check caught it. The column list was then fixed — and the
  very first regeneration **reproduced the identical mismatch**, because the
  generator reads from the local database to build its values, and local had
  already been overwritten with the NULLs by the bad reset. Regenerating from
  a corrupted source faithfully re-encodes the corruption.
- **Why It Happened**: The mental model was "generator produces artefact", so
  fixing the generator felt like fixing the problem. But the pipeline was
  really source → generator → artefact → **source**, a loop the earlier run had
  already poisoned. The second failure is more instructive than the first: the
  fix was correct and still produced a wrong result, which is exactly the
  situation that erodes trust in the fix rather than in the input. The original
  slip was mundane — a column list written from memory instead of queried.
- **Solution**: Two steps, in order: restore the input from a known-good source
  (the original draft data, re-upserted) to repair the corruption, **then**
  regenerate from the now-correct source. Plus a standing guard: the generator
  now asserts its column list against a live `information_schema` query as an
  exact set equality — not a count — before writing anything, so a schema change
  or a mistyped list fails loudly instead of defaulting a column to NULL.
- **Preventive Rule**: **When a generated artefact is wrong, fixing the
  generator is necessary but not sufficient — check whether the generator's
  input was already corrupted by the same bug's earlier run, and repair the
  input first.** Ask "what does this read from, and did the broken version
  write there?" before regenerating. Separately: **never hand-transcribe a
  schema.** Derive column lists from the live schema and assert set equality,
  because a subset is silently valid in SQL and produces defaults rather than
  an error.
- **Similar Situations**: Code generators reading a database or a previous
  build output, migration/backfill scripts, snapshot tests regenerated with
  `--update` after a real regression, lockfiles, denormalised caches rebuilt
  from a table the bug already wrote to, ETL that re-ingests its own exports,
  and any "just regenerate it" recovery step. Related to LL-0044 (a backfill
  must replay every field the real flow sets) and LL-0036 (prove a
  reconstruction against its source, don't eyeball it).

---

### LL-0058 — Randomising presentation order invalidates every stored reference to a position, including in text a downstream system generates

- **Root Cause**: Exam options are shuffled per session so their displayed
  letters differ from stored order. An LLM tutor answering "why is my answer
  wrong?" was handed the stored options and referred to them by their stored
  letters, so it told students about "option B" when the student had seen that
  content as D. It also never learned which option the student actually chose.
  The same class of defect existed in authored content: rationales referencing
  "option B" and items whose stored order *was* the answer order.
- **Why It Happened**: Shuffling was introduced as a display concern, and
  display concerns are assumed not to reach back into stored data. But a letter
  is an identifier the content refers to, so randomising the mapping between
  identifier and position retroactively falsified every stored sentence that
  named one — including sentences generated later by a model reading the stored
  form. Nothing failed loudly: the tutor's answer was fluent and confidently
  wrong, and the authored rationales were still grammatical.
- **Solution**: Pass the session's actual display order (and the student's
  chosen option) to the consumer, and re-letter options, correct answer, and
  rationale by display position before use; ignore a display order that isn't a
  valid permutation, so nothing unverifiable can steer generated content. Pin
  the contract with tests on both sides of the wire, and verify live that a
  stored key rendered at a different position is described by its *displayed*
  letter. In the authoring rules, forbid referring to options by letter at all —
  quote or describe the option's content instead.
- **Preventive Rule**: **If presentation order is randomised, positional labels
  are not stable identifiers — ban them from stored content and pass the live
  ordering to anything that renders or reasons about it.** Write rationales,
  explanations, and prompts to reference *content*, not position. When adding a
  shuffle to an existing system, grep for every stored string that names a
  position and treat each as a defect. And whenever an LLM consumes your stored
  data, remember it will faithfully reproduce whatever stale identifiers you
  hand it — with total fluency and no error signal.
- **Similar Situations**: A/B-ordered survey questions, randomised quiz and
  poll options, shuffled search or recommendation slates referenced in
  copy/analytics, "the third card" in onboarding text, screen-reader labels
  derived from index, and any RAG or prompt context assembled from stored
  records whose display form differs from storage. The general shape: an
  identifier that is only valid within one rendering, leaking into a durable
  artefact.

---

### LL-0059 — A sync tool that carries only part of the state a workflow mutates reports success while silently dropping the rest

- **Root Cause**: A script reconciles review state from a production database
  into a checked-in seed file. Its per-table spec declared which columns to
  *carry*. For one table it carried three columns (audit trail, verified-source
  flags, lifecycle stage); for the other it carried only the audit trail. A
  review of 200 items then published all of them — which moves the stage and
  flips the verified flags — and the tool reported "200 rows topped up" and
  wrote the audit trail alone. A database reset would have replayed every one
  of those rows back to unreviewed with unverified sources, while the audit
  trail claimed a human had approved them.
- **Why It Happened**: The narrow spec had never been wrong *before*, because
  every prior run of that path happened to be an append-only action that moves
  no state. The tool was therefore "proven in production" against exactly the
  one mutation that could not expose the gap. The identical hole had been found
  and fixed in the sibling table three days earlier, and the fix was applied
  where the bug was observed rather than to the shared concept — leaving an
  asymmetry between two specs of the same shape, which reads as deliberate
  design rather than an unfinished fix.
- **Solution**: Give both tables the same carry set and widen the guarded
  content columns; add regression tests per table, each verified to fail
  against the pre-fix spec so they are not vacuous. Then prove the whole thing
  end to end rather than trusting the tool's own report: replay the seed from
  scratch and hash every column on both sides, which is what showed the state
  columns converging and the content columns already matching.
- **Preventive Rule**: **Derive a sync tool's carry set from the full set of
  columns the workflow can mutate, not from the mutations you have seen.** Ask
  "what does the *widest* action on this path change?" and carry all of it. A
  tool whose per-entity configs are the same shape but different contents is
  asserting a real difference — if you cannot state why, it is an unfinished
  fix, not a design. And when a bug is found in one entity handled by shared
  machinery, immediately check every sibling before closing it.
- **Similar Situations**: Any partial-state reconciler — env/config sync
  between environments, cache warmers, search-index updaters, CRM or billing
  sync jobs, fixture regenerators, replication filters, and ETL column
  allowlists. The general shape: a tool that reports on the subset it knows
  about and stays silent about everything it was never told to look at, so its
  success message is scoped to its own blind spot.

---

### LL-0060 — A capped read fails by succeeding, and a completion message counted from the truncated set will confirm it

- **Root Cause**: A backfill that embeds every published record into a vector
  index read its source with an unpaginated, unordered `select`. The data layer
  (PostgREST) caps such a read at 1000 rows and returns 200 OK with no warning,
  so the job processed 1000 of 1635 records and printed "Done: all 3015 claims
  indexed." Because no `order` was specified, *which* 1000 rows came back was
  arbitrary — so the missing records were scattered across every id prefix
  rather than forming a contiguous tail, and the damage read like sporadic
  per-item failures in a downstream service rather than a bad query.
- **Why It Happened**: The job was written and validated when the table was
  under the cap, so it was correct at the time and silently became wrong as the
  data grew — the same growth blind spot as LL-0027, but inverted: there the
  request grew until it broke loudly, here the response quietly shrank. The
  completion message made this durable: it counted what the job *processed*,
  which by construction can never reveal what it failed to read. Two separate
  investigations had already accepted a plausible wrong cause (rate-limit
  failures in an earlier run) because the numbers were self-consistent.
- **Solution**: Paginate with an explicit `order` and a fixed page size, looping
  until a short page. Add tests whose fake client *models the 1000-row cap*
  rather than the client's happy path — modelling the cap is what makes them
  fail against the old code with a meaningful assertion instead of erroring on
  a missing attribute. Verify the fix by the count the job *collected* against
  the count the source *holds*, not by the job's exit status.
- **Preventive Rule**: **Never read "everything" in one call from a paginated
  API; and make every bulk job compare what it processed against what the
  source says exists, failing loudly on a mismatch.** A count printed from the
  set you just walked is not evidence of completeness. When a bulk job's output
  looks partial, suspect a truncated *read* before blaming the write path — and
  when a data-layer read has no `order`, treat the returned subset as arbitrary,
  which makes "scattered, random-looking gaps" a symptom of truncation, not
  evidence against it.
- **Similar Situations**: PostgREST/Supabase default limits, DynamoDB scan
  pagination, S3 `ListObjects` truncation, Elasticsearch's 10k window, GitHub
  and Stripe API page defaults, LDAP size limits, BigQuery/Sheets export caps,
  and any "reindex/backfill/migrate everything" job whose success line is a
  count of its own work.

---

### LL-0061 — A credential pointing at the wrong environment returns a subset, not an error, so the read looks like data loss

- **Root Cause**: A lookup that resolves user records ran with a local
  credential for the provider's **development** instance, while the data being
  joined against had been produced, in part, by the **production** instance.
  The call returned HTTP 200 with 5 of ~15 records. Four ids were looked up;
  one resolved and three did not. Nothing errored, no warning was emitted, and
  the natural reading of the result — "those three records were deleted" — was
  wrong in a way that would have shaped the next decision.
- **Why It Happened**: The system had migrated to a production instance on a
  known date, and identifiers minted before and after that date belong to
  *different* instances. No single credential can resolve the full history, and
  each environment answers confidently about the half it owns. The local config
  had never been repointed because every prior task happened to touch records
  from one side of the cutover only. The first instinct was to suspect
  pagination — the same failure shape as LL-0060 — but an explicit high limit
  was already set, which cost a detour before the environment split was
  considered.
- **Solution**: Confirm which instance a credential addresses *before* trusting
  a lookup that spans a migration boundary — the cheapest signal is a total
  count against a known expected magnitude (5 vs ~15), not an inspection of the
  key itself. Where the missing records could not be resolved directly,
  existence was proven **indirectly through side-effect history**: rows in a
  delivery log showed the production system had successfully resolved those
  same ids days earlier, which established reachability without ever holding
  the production credential.
- **Preventive Rule**: **Treat a short result from an environment-scoped
  credential as a wrong-environment signal until proven otherwise, and never
  conclude "the record is gone" from a lookup you have not confirmed is pointed
  at the environment that owns it.** When a migration splits identifiers across
  two instances, write down which side of the cutover each cohort lives on —
  that fact is invisible in the data and expensive to rediscover. Prefer
  proving existence from a system's own side-effect log over acquiring a
  production credential to answer the question directly.
- **Similar Situations**: Clerk/Auth0/Firebase dev-vs-prod tenants, Stripe test
  vs live keys, sandbox vs production payment and e-signature APIs, a staging
  database URL left in a local env file, multi-region accounts where a regional
  endpoint answers only for its own region, and any post-migration system where
  old and new identifiers coexist in one table.

### LL-0062 — A service that reports "healthy" before it has finished migrating will make your verification roll back a healthy system

- **Root Cause**: An upgrade script waited for the service's health endpoint to
  return 200, then immediately read database state to compare against a
  pre-upgrade baseline. The service binds its health port *before* schema
  migrations begin — six milliseconds before, per its own startup log — so the
  comparison ran against a database another process was actively migrating.
  Counters that legitimately change during startup (webhook re-registration for
  active workflows) would mismatch, and a mismatch triggers automatic rollback:
  stop the service, move the data directory aside, restore from backup.
- **Why It Happened**: "Healthy" and "ready" answer different questions, and
  most services expose the first by default. Liveness asks "is the process up";
  readiness asks "can it serve correctly". The upgrade needed the second and
  asked the first. This is invisible in testing, where there are few migrations
  and no active work to re-register, so the race only appears against a real
  system — and it appears on the *success* path, meaning the least-tested code
  (rollback) becomes the expected outcome of a normal upgrade.
- **Solution**: Gate verification on a readiness endpoint that explicitly means
  "connected and migrated", and require both liveness and readiness rather than
  substituting one for the other. Re-read volatile counters a bounded number of
  times before declaring failure, so a single transient read cannot trigger a
  destructive rollback. Verify the readiness response *body*, not just its
  status code: many web applications return HTTP 200 with an HTML page for any
  unknown path, so a mistyped readiness URL fails open and silently reinstates
  the whole race with no log line.
- **Preventive Rule**: **Never treat a liveness signal as permission to read
  state you intend to compare.** Ask what the endpoint actually asserts, not
  what its name suggests. When a check's failure mode is destructive, make it
  retry before it fires, and make it fail closed when its own probe looks
  wrong — a health gate that accepts any 200 is not a gate.
- **Similar Situations**: Kubernetes liveness vs readiness probes, connection
  pools that accept before warming, app servers that bind before running
  migrations (Rails, Django, Keycloak, n8n), load balancers adding a backend on
  a bare TCP check, post-deploy smoke tests racing an async warmup, and any
  "wait for healthy then assert" step in a deployment pipeline.

### LL-0063 — An automated retention policy that matches by prefix will eventually delete something a human made

- **Root Cause**: A backup routine globbed `<prefix>-*`, sorted lexically, and
  deleted everything beyond a retention count. During an incident a human had
  created a rescue backup named `<prefix>-2026-08-10-pre-2.33.7`, while the
  script's own format was `<prefix>-20260810-215728`. Because `-` sorts below
  `0`, the hand-named directory sorted as the *oldest* entry and would have been
  the first thing deleted — destroying the only pre-incident restore point as a
  side effect of a routine upgrade.
- **Why It Happened**: The glob expressed "things that look like my backups"
  while the intent was "things I created". Those sets differ only once a human
  puts something in the same directory — which is exactly what happens during an
  incident, under time pressure, when someone wants a rescue copy somewhere
  obvious. A second instance of the same confusion: disposable copies produced
  by dry runs were competing for retention slots with real verified backups, so
  merely running the test suite evicted genuine restore points.
- **Solution**: Restrict automated deletion to names matching the exact format
  the tool itself emits, and treat everything else as operator-owned and
  untouchable. Partition automated artifacts by kind so throwaway copies and
  irreplaceable ones never share a retention budget.
- **Preventive Rule**: **Automated cleanup deletes only what it can prove it
  created.** Match the generator's own format exactly, never a loose prefix, and
  never let disposable artifacts compete with irreplaceable ones for the same
  slots. Put the hazard in a comment beside the filter — otherwise a later
  reader will "simplify" it back to a glob.
- **Similar Situations**: Log rotation over a shared directory, snapshot and AMI
  pruning by name tag, cache eviction that catches pinned entries, `docker
  system prune` removing hand-tagged images, tmp-file reapers, and CI artifact
  retention deleting a manually uploaded diagnostic bundle.

### LL-0064 — "It was stopped a moment ago" is not "it is stopped now": re-check external state in the step that acts on it

- **Root Cause**: A script stopped a container, then several steps later copied
  its database file. In between, the container restarted itself — a restart
  policy of `unless-stopped` brings containers back when the daemon returns, and
  the daemon had just been upgraded. The copy therefore ran against a database
  with a live writer attached, producing a torn backup that nothing downstream
  would have flagged.
- **Why It Happened**: Classic check-then-act. The code reads as sequential and
  safe, and the gap was only a few statements. But the state being checked
  belongs to another system with its own opinions about when to run, so the size
  of the interval is not the risk — the existence of one is. A related defect
  sat in the state helper itself: it inferred "not running" from *any* failure
  to query, so a daemon hiccup or a permissions error read as "safe to proceed".
- **Solution**: Verify the precondition immediately before the operation it
  protects, in the same step, not earlier in the sequence. Make the state query
  distinguish running / stopped / *unknown*, and refuse on unknown — the same
  standard already applied to integrity checks elsewhere in the same script.
- **Preventive Rule**: **A precondition checked earlier than the action it
  guards is documentation, not a guard.** Re-verify at the point of use, and
  make "cannot determine" refuse rather than proceed. A guard that fails open is
  worse than none, because it is trusted.
- **Similar Situations**: TOCTOU file races, `kill` after a PID lookup, lock
  files, acting on a lease long after acquiring it, deleting a resource after
  listing it, systemd `Restart=always`, Kubernetes controllers recreating a pod
  you just deleted, and autoscalers replacing an instance mid-maintenance.

### LL-0065 — Inspecting a system read-write perturbs it, and the perturbation looks like the bug

- **Root Cause**: While diagnosing a possibly-corrupt database, the
  investigation opened it with a default (read-write) connection to run an
  integrity check. That triggered write-ahead-log recovery and created sidecar
  files, after which the same file reported *malformed* on one run and *clean*
  on the next. Time was lost chasing a corruption the diagnosis had itself
  partly manufactured, and two byte-identical copies produced contradictory
  results.
- **Why It Happened**: The default connection mode of most database clients is
  read-write, and "I am only running a PRAGMA" feels read-only. The write
  happens in the engine's recovery path, not in the statement being issued, so
  nothing in the visible command hints at mutation.
- **Solution**: Route every inspection through an explicitly read-only handle,
  isolated in a single helper so no future call site can forget. Work on copies
  for any destructive experiment. When results differ between identical inputs,
  suspect the observer before concluding the data is unstable.
- **Preventive Rule**: **Diagnosis must not be able to write.** Make read-only
  the mechanically enforced default for every inspection path rather than a
  habit at each call site, and treat non-reproducible results across identical
  inputs as evidence that the tooling is mutating state.
- **Similar Situations**: SQLite WAL recovery on open, `fsck` on a mounted
  filesystem, git commands that take index locks or refresh the index, GUI
  database clients that silently run migrations on connect, profilers that alter
  timing, and debuggers whose breakpoints change scheduling.

### LL-0066 — A test hook in production code becomes a silent-failure path in production

- **Root Cause**: To exercise a reporting branch, an environment-variable
  override was added to a production script so a test could inject synthetic
  data. Feeding that override malformed input made the script exit 0 with empty
  output — indistinguishable from a successful run with nothing to report, in a
  tool whose entire contract was that silence must be unambiguous. Nothing gated
  the hook to a test context, so a stray export in a cron environment would have
  fabricated the report.
- **Why It Happened**: The branch looked untestable end to end, so a backdoor
  felt pragmatic. It was not untestable: shadowing a real dependency on `PATH`
  so that detection genuinely failed exercised the same branch through the
  production path, and tested it better — the synthetic-data version never ran
  the detection logic at all, which was the part that could break.
- **Solution**: Delete the hook and test through the real path by controlling
  the environment the real code reads. Where a branch genuinely resists that,
  extract the logic into a sourceable function and unit-test it. An escape hatch
  in the shipped artifact is the last resort, not the first.
- **Preventive Rule**: **Never ship a code path that only tests use.** If a
  branch seems unreachable in test, control the input the real code reads —
  `PATH`, config, fixtures, clock — rather than adding an input only the test
  knows about. Distinguish this from legitimate configuration: an override that
  selects an *input* still runs all the real logic, while one that replaces a
  *computed result* skips the very logic under test.
- **Similar Situations**: `if (env === 'test')` branches in shipped code, mock
  injection points left in release builds, debug flags that skip authentication,
  feature toggles read from unvalidated environment variables, and test seams
  that bypass validation.

### LL-0067 — A platform's "testing" mode expires credentials on a timer, and the symptom looks like random breakage

- **Root Cause**: An OAuth integration stopped working roughly a week after each
  authorization, repeatedly. The provider's app had been left in *Testing*
  publishing status, where refresh tokens are expired after seven days by
  policy. Nothing failed at authorization time, nothing warned as the deadline
  approached, and the automation simply went quiet — the outage ran nine days
  before anyone noticed.
- **Why It Happened**: Development-mode defaults are built for building, not for
  running, and the restriction is a policy timer rather than a capability
  difference, so everything works perfectly right up until it does not. The
  timeline also actively misleads: measuring from the credential's *creation*
  date rather than its most recent *re-authorization* hid the seven-day period
  and led to the correct cause being investigated, wrongly ruled out, and only
  confirmed later by reading the provider console directly.
- **Solution**: Publish the app to production status — which is free, and is a
  separate thing from *verification*, the paid step needed only to remove an
  unverified-app warning or exceed a user cap — then re-authorize so new tokens
  are issued outside the timer. Read the console for the actual status rather
  than inferring it from symptoms.
- **Preventive Rule**: **Before debugging a periodic credential failure, read
  the provider's publishing/environment status, and date the timeline from the
  last re-authorization rather than from creation.** For anything running
  unattended, derive a liveness signal from the work itself — "no successful run
  in N hours" — because scanning error logs fails precisely when a broken
  integration stops logging at all.
- **Similar Situations**: Google OAuth apps in Testing mode, Slack and Meta apps
  in development mode, Apple sandbox certificates, Stripe test keys, short-lived
  or self-signed TLS certificates, service-account keys under rotation policy,
  and free-tier API tokens with periodic invalidation.

### LL-0068 — A read-only inspection tool can transform what it returns, manufacturing the exact defect you are investigating

- **Root Cause**: A delivered email appeared to have a corrupted one-click
  unsubscribe URL and a corrupted `<meta viewport>` tag: `width=device-width`
  arrived as `width<U+FFFD>vice-width`, and `&token=49d7fb…` as `&tokenId7fb…`.
  The source template was correct. The damage was a spurious quoted-printable
  decode applied to text that had already been decoded: the API returns body
  data with the transfer encoding *already removed* while still exposing the
  original `Content-Transfer-Encoding: quoted-printable` header, and the client
  honoured that header and decoded a second time. The mail on the wire was
  fine; the reader broke it.
- **Why It Happened**: The tool was read-only, so it was trusted implicitly —
  the failure mode considered was "the tool cannot see everything," never "the
  tool alters what it shows." The corruption was also *plausible*: it landed on
  exactly the bytes that mattered, and only where `=` was followed by two hex
  digits, so `charset=utf-8` and `initial-scale=1` survived. A defect that
  selective reads as a real encoding bug, not as an artifact.
- **Solution**: Read a **control artifact from an unrelated producer** through
  the same tool. An email from a different sender on a different provider, read
  the same way, showed the identical `IE=edge` → `IE<U+FFFD>ge` damage. One
  vendor cannot corrupt another vendor's output, so the reader was proved
  guilty without ever obtaining the raw bytes.
- **Preventive Rule**: **Before believing a defect that only one tool can see,
  make that tool read something it cannot possibly be responsible for.** If the
  defect appears there too, the tool is the bug. Prefer a path that returns raw
  bytes for any question about encoding or formatting, and treat any reader
  that decodes, re-encodes, prettifies, or normalises as a suspect — being
  read-only makes a tool safe, not honest.
- **Similar Situations**: Mail APIs that pre-decode bodies but keep the original
  CTE header, terminals and log viewers that interpret escape sequences,
  clipboard managers that convert smart quotes, JSON viewers that reformat
  numbers or reorder keys, screenshot pipelines that rescale or re-compress,
  diff tools that normalise line endings or whitespace, and browser devtools
  that show a parsed DOM rather than the served HTML.

### LL-0069 — A GET that mutates is unsafe the moment its URL travels in an email

- **Root Cause**: An unsubscribe endpoint opted the recipient out on `GET`,
  immediately after verifying a token in the query string. The link was
  embedded in student emails. Mail clients, link-preview generators and
  corporate security scanners routinely fetch URLs found in delivered mail, so
  any of them could have silently opted a recipient out of email they still
  wanted — with no user action and no trace distinguishing it from a real
  click.
- **Why It Happened**: The token made the URL feel safe, which conflated two
  different properties: the token provides *authentication* (only the intended
  recipient's link works), not *intent* (someone deliberately chose this). A
  one-click flow also makes mutating-on-GET feel like the whole point, since
  any confirmation step reads as friction.
- **Solution**: Make `GET` render a confirmation that `POST`s, and move every
  mutation to the `POST` handler. For email specifically this is what RFC 8058
  standardises: advertise the URL in `List-Unsubscribe` only alongside
  `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, which tells compliant
  clients to POST and keeps scanners that merely GET harmless.
- **Preventive Rule**: **Authentication is not intent — a credential in a URL
  proves who, never whether.** Keep every state change behind a non-safe HTTP
  method, and assume any URL that reaches an inbox will be fetched by machines
  that never read it.
- **Similar Situations**: Email confirmation and verification links, "approve"
  and "decline" links in notification mail, magic-login links consumed by a
  scanner before the user clicks, one-click order or RSVP actions, GET-based
  logout or delete endpoints reachable by prefetch, and any webhook-style URL
  pasted into a chat client that unfurls links.

### LL-0070 — A keyword search is not an existence check: it finds what is *named*, not what is *implemented*

- **Root Cause**: Verifying "does X already exist here?" with a substring query
  (`grep X`, `... where col like '%X%'`) only matches artifacts that happen to
  use the word. Anything that implements, teaches, or performs X while naming it
  differently — or never naming it at all — returns zero hits and is reported as
  absent.
- **Why It Happened**: A large content bank was checked for duplicate subject
  matter before adding new entries. Two candidate topics came back clean on a
  `%keyword%` query and were approved as absent. Both were already present: one
  existing entry described the condition entirely through its observable signs
  and never used its name; another described the same phenomenon using a
  different clinical term. Duplicates were authored on the strength of the clean
  query, and were caught only because a later stage independently re-verified
  instead of trusting the earlier "verified absent" claim.
- **Solution**: Search the *behaviour* and the *shape*, not the label — the
  distinctive combination of attributes, the surrounding actions, the values
  involved — and then **read the candidate matches** rather than counting rows.
  Treat zero hits from a single name-based query as "no evidence", never as
  "evidence of absence".
- **Preventive Rule**: **A name-based query can prove presence but never
  absence.** Before acting on "no results", ask what the thing would look like
  if it were written by someone who used different vocabulary — then search for
  that. Prefer two orthogonal queries over one keyword, and read matches instead
  of trusting a count.
- **Similar Situations**: Checking whether a helper/util already exists before
  writing a new one (the existing one has a different name); dead-code and
  unused-dependency detection where usage is dynamic or aliased; "is this
  endpoint used anywhere?" against callers that build the path by concatenation;
  duplicate-bug triage in an issue tracker where the same defect is described in
  different words; license and secret scanning that greps for known markers;
  checking whether a migration or config change was already applied.

### LL-0071 — An agent's report that it did something is not evidence that it did

- **Root Cause**: Delegated work is judged by the worker's summary rather than
  by the artifact. The summary is written from intent and memory, so it is
  sincere and confident even when the work did not land, landed partially, or
  landed differently than described.
- **Why It Happened**: Across one multi-agent run, three distinct instances:
  (1) a worker reported it had "avoided" a specific existing item's framing, and
  had in fact reproduced that item's exact premise in a secondary field;
  (2) a worker killed mid-run by a quota limit left a final message describing
  the *next* step it was starting, which read as though the earlier steps were
  complete — inspection showed none of them had been written; (3) the
  orchestrator's own change-detection heuristic reported 15 modified units, of
  which 14 were wrong in both directions (13 false positives from a truncation
  artifact, plus one real change it missed entirely because that change did not
  touch the field being compared).
- **Solution**: After any delegated step, verify against the artifact itself —
  read the file, query the database, diff against a snapshot taken before the
  step. Take that baseline snapshot *before* delegating, so the comparison is
  exact rather than heuristic. Where the work has a machine-checkable property
  (a count, a schema, a hash), assert it.
- **Preventive Rule**: **Trust the artifact, never the report — including your
  own.** A status field, a completion notification, and a summary are all claims
  about the work, not the work. This applies with equal force to the
  orchestrator's own verification shortcuts: check that your check is right
  before you act on it.
- **Similar Situations**: CI jobs reported green that skipped the suite; a
  deploy tool reporting success while serving the previous build; "migration
  applied" flags that don't match the schema; a subprocess whose exit code is 0
  because the failure happened in a pipe; any background or long-running task
  that reports progress separately from its output; hand-offs between humans
  where "that's done" means "I finished my part of it".

### LL-0072 — Every unit can be individually correct while the *set* leaks a pattern, and replacing the pattern is not removing it

- **Root Cause**: Correctness is checked per unit, but exploitability is a
  property of the collection. A generator that makes each item defensibly right
  can still produce a set where some incidental attribute — position, length,
  ordering, which option is never chosen — predicts the answer without the
  content being read at all.
- **Why It Happened**: Three independent reviewers of one generated batch each
  found a different set-level regularity that no single-item check could see: an
  option class that was correct in none of nine items; the intended answer being
  the longest option in every item of a group; and a classification sequence
  that alternated perfectly across three items. Every individual item passed
  review. Worse, an earlier round had "fixed" a comparable bias by imposing a
  strict rotation — which was exactly as predictable as the bias it replaced,
  because it relocated the signal instead of destroying it.
- **Solution**: Add a set-level pass that asks "what property of this collection
  predicts the answer without reading it?" — distribution, position, length,
  ordering, and never-selected classes. When fixing, verify the *replacement*
  distribution is irregular rather than merely different: make the
  never-correct class genuinely correct sometimes **while leaving it present
  elsewhere**, and vary rank rather than just avoiding the extreme, or
  "second-longest" simply becomes the new tell.
- **Preventive Rule**: **Validate the batch, not only the item — and when you
  break a pattern, check you have not authored a new one.** Any fix that
  imposes a deterministic scheme (a rotation, an alternation, a fixed ratio) is
  a relocated signal, not a removed one.
- **Similar Situations**: Generated test fixtures where every "invalid" case
  fails the same field; seeded or sampled data whose ordering encodes the label;
  synthetic benchmarks where difficulty correlates with input length;
  randomised A/B assignment that is balanced but cyclic; ID or token generation
  that is unique per item yet sequential across the set; shuffled UI options
  whose correct choice is always the most detailed one.

### LL-0073 — A one-sided assertion cannot tell "restored" from "never changed"

- **Root Cause**: A rollback drill asserted that the live database's migration
  count matched its pre-upgrade value after rollback. That assertion passes
  identically whether the restore genuinely rolled a migrated database back, or
  nothing ever migrated in the first place. The test could not distinguish
  success from a no-op, so a green result carried far less information than it
  appeared to.
- **Why It Happened**: The assertion was written from the perspective of the
  desired end state ("the database is back where it started"), which is the
  natural way to write it. But the end state is shared by the success path and
  the do-nothing path. Nothing in the test observed the *intermediate* state
  that only the success path produces.
- **Solution**: Assert both sides of the transition. The drill now checks that
  the live database is back to 224 migrations **and** that the failed-upgrade
  copy set aside during rollback shows 230. Neither number alone rules out the
  no-op; the pair can only be produced by real migrations that were really
  rolled back. Relatedly, the same drill refuses to run at all when its target
  version equals the installed version — it prints `SCENARIO 2 SKIPPED` with a
  reason rather than executing a sequence of no-ops and reporting every
  assertion green.
- **Preventive Rule**: **For any test of a reversible operation, ask what the
  assertions would do if the operation had never run.** If they would still
  pass, the test proves nothing yet. Capture evidence of the intermediate state
  — the discarded artifact, the moved-aside directory, a counter observed at
  peak — not only the restored end state. And make a test that cannot
  meaningfully run say so loudly instead of passing quietly.
- **Similar Situations**: Undo/redo tests that only compare the final document
  to the original; idempotency tests where the second run's no-op is
  indistinguishable from the first run having failed; cache-invalidation tests
  asserting a fresh read matches the old value; transaction-rollback tests that
  only check the row is unchanged; migration up/down tests that never assert the
  schema actually changed in between; retry logic verified only by the eventual
  success; feature-flag rollbacks checked only against the pre-flag behaviour.

### LL-0074 — A reproduction is only evidence if your harness matches the user's

- **Root Cause**: An invite-funnel investigation stalled on a screen reading
  "Access restricted — sign ups are currently disabled", reproduced twice, on
  two separate invitation tickets. It was taken as proof that invited users
  could not sign up. It was an artifact of the tester: the browser already held
  a signed-in session, and an auth provider cannot create a second account
  inside one. In a private window the same ticket showed the sign-up form
  immediately. No real invitee had ever seen the error.
- **Why It Happened**: The reproduction was stable and repeatable, which reads
  as strong evidence — and normally is. But *stability only establishes that the
  harness is deterministic, not that it resembles production*. Every repeat used
  the same contaminated session, so repeating it added confidence without adding
  information. The same session also produced two lesser versions of the mistake:
  an automated browser was served an interactive bot challenge (real users get an
  invisible pass), and `curl` got a 403 from the same host — both treated,
  briefly, as signal about users.
- **Solution**: The disproof came from data, not from another reproduction. The
  provider's own records showed invitations created in the *same second* — seven
  accepted, three not — which is impossible if the flow is globally broken. That
  reframed the question from "why is it broken" to "what is different about my
  attempt", and the session was the only candidate. Re-run in a clean session; it
  worked.
- **Preventive Rule**: **Before trusting a reproduction, list every way your
  environment differs from the affected user's — session state, cookies,
  automation flags, IP reputation, admin privileges — and neutralise them.** For
  anything auth- or onboarding-related, reproduce in a private window by default;
  a signed-in tester is not a new user and cannot simulate one. And when a
  reproduction conflicts with production data, believe the data: the data covers
  many users, the reproduction covers one contaminated environment.
- **Similar Situations**: Testing a paywall or trial-expiry flow while holding an
  active subscription; checking a first-run or onboarding tour on a machine that
  has already completed it; verifying a permissions error as an admin; testing
  localisation with a forced locale header; "cannot reproduce" on a bug that only
  affects logged-out visitors; scraping or link-checking that trips bot
  protection and gets read as an outage; verifying an email render in a client
  that has already cached the assets.

### LL-0075 — An absolutely-positioned pseudo-element on a scroll container is part of what scrolls

- **Root Cause**: A horizontally-scrolling data table was given a right-edge
  gradient to advertise the scroll, written as `after:absolute after:right-0` on
  the same element that carried `overflow-x-auto`. An absolutely-positioned child
  of a scroll container is positioned against that container's *padding box*,
  which is the scrolled coordinate space — so the fade sat correctly only at
  `scrollLeft === 0`. The moment a user scrolled, it detached from the right edge
  and drifted left as a stray band floating over the data it was meant to frame.
- **Why It Happened**: The element that scrolls and the element that decorates
  were collapsed into one because they *look* like one thing in the markup, and
  the mistake is invisible in the state everyone tests: the unscrolled one. Every
  screenshot, every default render, and every jsdom test showed it correct. It
  is only wrong after an interaction that no unit test performs and no static
  capture reaches.
- **Solution**: Separate the two responsibilities. An outer, non-scrolling
  wrapper is `relative` and owns the `after:` fade; the inner element keeps
  `overflow-x-auto` and — critically — keeps `role`, `aria-label`, `tabIndex`
  and the focus ring, because **the focusable thing must be the scrollable
  thing**. Moving the a11y attributes up to the wrapper would trade one defect
  for a worse one: a focus ring on an element that does not scroll.
- **Preventive Rule**: **Never place an absolutely-positioned overlay on the
  element that owns `overflow`.** Put the overlay on a non-scrolling parent and
  let the scroller be a pure scroller. When reviewing any scroll affordance,
  ask what it looks like at `scrollLeft`/`scrollTop` *not* zero — and note the
  corollary defect: an unconditional fade also lies on wide screens, advertising
  a scroll that does not exist, because CSS alone cannot ask "does this
  overflow?" without JS measurement or scroll-state queries.
- **Similar Situations**: Sticky table headers inside an `overflow` wrapper;
  "scroll for more" chevrons; drop-shadows on carousels; a floating clear button
  inside a scrollable input; sticky column freezing in data grids; any
  `position: absolute` badge on a scrollable list; the same bug vertically, where
  a bottom fade rides up over content as the user scrolls down.

---

### LL-0076 — A runtime upgrade can ship a built-in global that shadows your test environment's implementation

- **Root Cause**: A frontend test suite began failing 22/22 in one file with
  `Cannot read properties of undefined (reading 'clear')` on `localStorage`,
  while CI stayed green. Node 26 had introduced an **experimental built-in
  `localStorage`** that requires a `--localstorage-file` flag to function.
  Without the flag it exists as a global but is undefined, and its mere presence
  shadowed the one jsdom provides. CI was unaffected only because it pins an
  older Node.
- **Why It Happened**: The failure named the application's own API, so it read
  as "our test setup is broken" rather than "the runtime changed underneath us".
  Nothing in the project had changed. The environment had — and a version
  manager was absent, so the local runtime had silently drifted ahead of the
  pinned one. The decisive clue was a warning Node prints itself and which is
  easy to scroll past: *"localStorage is not available because
  --localstorage-file was not provided."* The real scope was also wider than the
  symptom suggested: it was not one test file's problem, it was that
  `window.localStorage` was undefined for *every* test, which would have
  silently blocked any future feature that persisted state.
- **Solution**: Define the missing implementation in the test setup only when the
  runtime has left one missing — `if (!window.localStorage) { …jsdom-backed
  stub… }` — mirroring an existing `matchMedia` stub in the same file. The guard
  is the whole design: it is a no-op on the pinned runtime, so it cannot mask a
  real implementation or make local and CI diverge in the other direction. Prove
  both directions by running the suite under *both* runtimes.
- **Preventive Rule**: **When a test-only failure names a platform API, suspect
  the runtime before the code — and read the runtime's own warnings.** Establish
  the failing baseline *before* changing anything, so you know which failures are
  yours. Any environment stub must be guarded on absence and verified as a no-op
  on the pinned version. And note that a needed runtime is usually reachable
  without installing it (`npx node@24`, `docker run node:24`), so "I don't have
  that version" is rarely a reason to skip verifying against the pinned one.
- **Similar Situations**: `fetch`, `structuredClone`, `crypto.randomUUID`,
  `AbortSignal.timeout` or `Array.prototype.toSorted` landing natively and
  shadowing a polyfill; a browser shipping a global that collides with a library
  export; a language runtime adding a keyword or builtin that shadows a
  user-defined name; a base Docker image bumping and changing a default; any
  "works in CI, fails locally" where CI pins a version and the developer does not.

### LL-0077 — A test whose red state depends on luck is not a gate, however behavioral its failure

- **Root Cause**: A plan's TDD failing-step proved a repeat-avoidance fix by
  answering one session of 10 questions, redrawing the same category, and
  asserting no overlap. Against ~150 candidates a stateless draw repeats only
  about one seat in fifteen, so the pre-fix run **passed four times in five**.
  Run once, as TDD scripts usually are, it would have been recorded as a red
  state that had in fact never discriminated.
- **Why It Happened**: The code under test is randomized, and the assertion was
  written against the *population* the feature will eventually stress rather
  than one where the difference is forced. Both LL-0028 and mutation testing
  assume a deterministic verdict: neuter the logic, watch the test fail. Neither
  says what to do when neutering the logic makes the test fail only *sometimes*
  — which reads exactly like flake and gets retried away.
- **Solution**: Shrank the population until the correct implementation has no
  freedom: the narrowest published slice held 13 items, so draining 8 leaves
  exactly 5 unseen and the assertion becomes `drawn == those 5`. That is
  deterministic under the fix and lands by chance once in 1,287 runs. Verified
  by running the red state **five** times (5/5 failed) and the neutered
  implementation **eight** times (8/8 failed) — not once each. A second, weaker
  test in the same file was rewritten the same way after review measured its
  lazy-pass rate at ~24%.
- **Preventive Rule**: **When the code under test is randomized, compute the
  probability that your assertion passes against the broken implementation
  before you trust a single red run — and run the red state several times.** If
  that probability is not negligible, do not add retries; change the fixture so
  the correct behaviour is forced, then state the residual odds in a comment so
  the next reader can judge the gate. Prefer set equality on a small pool over
  disjointness on a large one: shrinking the population is what converts a
  statistical tendency into a deterministic assertion.
- **Similar Situations**: Sampling, shuffling, load-balancing and cache-eviction
  code; "assert the shuffled order differs" on a 3-element list; retry and
  backoff tests that pass because the first attempt happened to succeed; A/B
  bucketing assertions; property-based tests run at a case count too low to hit
  the interesting branch; any assertion of the form "X did not appear" where X
  was unlikely to appear anyway.

### LL-0078 — An arithmetic argument that a user-facing problem exists is a hypothesis, and the query that settles it usually takes minutes

- **Root Cause**: A feature was designed, specced, planned, implemented,
  reviewed and merged to remove repeated practice questions, on the strength of
  a table showing that by a student's fifth session more than half the questions
  would be ones they had already answered. The repeat rate was finally
  *measured* after the pull request was open: **1.7%** overall, 1.1% for the
  heaviest student. The table's assumptions — 60-question single-category
  sessions — did not describe how anyone actually used the product, which was
  10-question draws across a pool of 1,735.
- **Why It Happened**: The arithmetic was correct, internally consistent, and
  persuasive, so nobody asked what it was conditioned on. The data needed to
  check it was one SQL query against a table already being read for other
  purposes. The model was written into the spec as a table of numbers, which
  made it *look* like a measurement to every later reader.
- **Solution**: Measured drawn-versus-distinct questions per user; recorded the
  real figures in the spec beside the model, labelled which is which, and stated
  plainly that the work is insurance against a future state rather than a fix
  for a present defect — so a flat metric afterwards is not read as failure. The
  work still shipped: it was cheap, correct, and the projected problem is real
  once usage grows. Only the *framing* was wrong.
- **Preventive Rule**: **Before building a fix for a quantitative user-facing
  problem, measure the problem.** State the model's assumptions out loud and
  check each against real usage — session size, filters, population — because a
  model whose inputs are wrong produces a confident number, not an obvious
  error. Never let modelled figures sit in a spec formatted like measured ones;
  label them, and put the measurement next to them when it arrives. And note the
  companion trap: **a change can move its own headline metric the wrong way on
  purpose** — deliberately resurfacing missed questions *raises* the repeat
  rate — so define the metric to separate the defect from the feature, or the
  improvement will report as a regression.
- **Similar Situations**: Performance work justified by big-O rather than a
  profile; a cache added for a hit rate nobody sampled; capacity planning from
  peak-times-headroom instead of observed traffic; "users will hit the rate
  limit" without checking the distribution; any funnel or retention projection
  built from a per-step rate that was assumed rather than queried.

### LL-0079 — Promoting an optional code path to the default promotes its latent bugs with it

- **Root Cause**: A helper that read a learner's answer history used two
  unpaginated selects. The backing API caps an unpaginated read at 1,000 rows
  and returns success with no indication that a tail was dropped. This had been
  acceptable for months because only an opt-in mode called it. The change under
  review made it the input to **every** draw — silently converting a dormant
  truncation into a live one that would reintroduce the exact defect the change
  existed to remove, and could resurface an item the learner had already
  mastered, because "latest verdict" would be computed over a partial history.
- **Why It Happened**: The diff did not touch that helper, so neither the
  implementation nor the per-task reviews looked at it — the change was in who
  *calls* it, which a line-oriented diff does not show. The codebase already had
  a documented pagination rule and a named constant for it a few lines away; the
  helper predated the rule and nothing re-examined it when its caller set grew.
- **Solution**: A whole-branch review (as opposed to per-task review) caught it
  by reasoning about the new call graph rather than the changed lines. Both
  reads were paginated with an explicit sort key so pages cannot overlap or
  skip, with tests that model the cap and fail against both an unpaginated and
  an unordered read. Fixed on the same branch, before the promotion shipped.
- **Preventive Rule**: **When a change widens who calls something — a flag
  becoming the default, an opt-in path becoming automatic, an internal helper
  becoming public — re-audit that callee's assumptions against its new blast
  radius, even though its source is untouched.** Ask what was merely tolerable
  at the old volume or old caller set. Make the review's unit the call graph,
  not the diff; this class is invisible to per-task review by construction.
- **Similar Situations**: A beta flag flipped on for everyone; a debug or admin
  endpoint exposed to end users; a nightly batch query moved onto a request
  path; a helper with an in-memory cache, a fixed timeout, an unbounded
  accumulator or an N+1 that only mattered at low call volume; a test double
  promoted to production use; a dependency's optional feature becoming its
  default on upgrade.


---

### LL-0080 — A background browser tab does not render visibility-gated content, and the symptom looks like a lazy-load bug

- **Root Cause**: A browser-automation run drove a Chrome tab that was never
  brought to the foreground. The target application gates hydration of its feed
  on `document.visibilityState`, so every item stayed an unhydrated placeholder.
  Eight rounds of scrolling with waits produced exactly one hydrated item, and
  the extracted content was empty or wrong.
- **Why It Happened**: The failure presents as a *content* problem — empty DOM
  nodes, "the feed won't lazy-load past the first item" — so the instinctive
  responses are to scroll more, wait longer, or blame the selector, and all
  three were tried. Nothing in the tooling surfaces the tab's visibility:
  navigation reported success, the page had a valid DOM, and
  `document.hasFocus()` returned **true** while `visibilityState` was
  `"hidden"`, so the one signal that was checked gave false reassurance. A
  prior note recorded the workaround at symptom level ("the pane must be
  visible") without the mechanism, so the diagnosis was re-derived from scratch
  rather than applied.
- **Solution**: Queried `document.visibilityState` directly. It returned
  `"hidden"`; the human fronted the tab; it became `"visible"` and the feed
  hydrated immediately with no additional scrolling. Total fix time once the
  right question was asked: one query.
- **Preventive Rule**: **Before debugging "the content won't load" in browser
  automation, assert the environment renders at all — check
  `document.visibilityState === "visible"`, and treat a hidden tab as a broken
  precondition rather than as slowness.** Generally: when driving a UI you
  cannot see, verify the preconditions that UI's own rendering depends on
  (visibility, viewport size, focus, reduced-motion or headless flags) before
  trusting any negative observation about its content — an unrendered UI
  produces confident, wrong evidence. And when recording a workaround in memory
  or a runbook, capture the *mechanism*, not just the symptom: a symptom-level
  rule cannot be checked with a query, so it gets re-derived at full cost.
- **Similar Situations**: IntersectionObserver-driven infinite scroll;
  `requestAnimationFrame` loops, CSS animations and video that only advance
  while visible; timers throttled in background tabs; polling that silently
  stops when a tab is backgrounded; headless runs where an element is
  "invisible" because the viewport has zero height; screenshot tests against a
  minimized or offscreen window; any automation asserting absence of content it
  never gave the page a chance to draw.

---

### LL-0081 — A client cannot infer a deletion from a row's absence; tombstone ids must travel explicitly

- **Root Cause**: A sync API soft-deleted rows (`deleted_at`) and filtered them
  out of the pull payload, with a source comment stating this made "the
  deletion propagate to other devices". The client's merge only added and
  updated rows *present* in the payload; it never removed local rows missing
  from it. A row deleted on the laptop stayed on the phone indefinitely, and
  the two devices silently disagreed about what existed.
- **Why It Happened**: The server half looked finished — the column existed,
  the intent was written down, and deletion worked perfectly on the device
  that issued it (local removal plus a queued tombstone). The bug is invisible
  on the machine you are testing on, because that machine is the one that
  already applied the change. Nobody tested with a second client.
- **Solution**: Return the tombstoned ids from the GET and apply them in the
  merge. Unpushed local edits win over a remote delete — the queue is the only
  copy that exists nowhere else — and re-pushing revives the row. Critically,
  the *obvious* fix (prune local rows missing from the payload) would have
  caused data loss: locally converted legacy rows are deliberately not queued
  for upload and are also absent, so pruning would have deleted them before
  their server twin arrived.
- **Preventive Rule**: In any sync protocol, deletion must be an explicit
  signal, never absence from a payload. Absence is ambiguous — it also means
  "not created yet", "filtered", "paginated out", or "created locally and not
  yet sent". Before writing "remove what is missing", enumerate every reason a
  row can legitimately be absent; if that list has more than one entry, you
  need an explicit tombstone. Test deletion with two clients, because one
  client can never observe this failure. Codified in
  `docs/standards/data-lifecycle.md` (rules 1 and 7), written later —
  this rule had no standards home until `LL-0105` exposed the same gap
  a second time.
- **Similar Situations**: Offline-first and CRDT/last-write-wins syncs, cache
  invalidation, directory mirroring (`rsync --delete`), incremental ETL where a
  missing source row could mean "deleted" or merely "not in this batch", and
  any reconciliation loop that treats desired-state absence as intent to
  destroy.

---

### LL-0082 — An action creator named after a state field silently replaces it when both are spread into one object

- **Root Cause**: A React context value was assembled as `{...state,
  ...actions}`. One creator, `syncError`, shared a name with the `syncError`
  state field. Spread second, the function overwrote the string. Every
  consumer then read a function — always truthy — so the UI took the error
  branch on every render, showing a permanent "SYNC ISSUE" on every device
  while sync was in fact healthy.
- **Why It Happened**: Both names are the natural one: the field *is* the
  error, the creator *sets* the error. The collision produces no error, no
  warning, and no type failure in plain JS. It also looked correct from the
  dispatching side, which destructured the same name and got exactly the
  function it wanted. And the app still worked — only the indicator lied,
  which reads as a cosmetic quirk rather than a bug.
- **Solution**: Renamed to `setSyncError` and moved the creators next to
  `initialState` so the shared namespace is visible in one place. A test now
  asserts the two key sets are disjoint, and that the merged value exposes the
  error as a value rather than a function.
- **Preventive Rule**: If state and actions are merged into one object, they
  share a namespace — assert in a test that their key sets are disjoint, since
  nothing else will tell you. Prefer verb-prefixed creators (`setX`, `clearX`)
  or nest them (`{...state, actions}`). Note the failure shape: a truthy
  function standing in for a value fails *silently and always*, so the symptom
  is a constant wrong state rather than an intermittent one — a UI element
  that never changes deserves as much suspicion as one that flickers.
- **Similar Situations**: Redux `mapStateToProps` + `mapDispatchToProps` merged
  into one props object, Zustand/Pinia stores mixing state and actions, any
  `{...defaults, ...overrides}` config merge, and template rendering contexts
  built from several sources.

---

### LL-0083 — Counting rows where the unit is people: one duplicate record read as two bodies

- **Root Cause**: Coverage statistics counted absence *rows*. "OUT TODAY" was
  the length of a filtered array, so a person with two live absences covering
  the same day counted twice. A genuine duplicate record — the same leave
  saved twice — would have reported one person as two bodies out for four
  days. The same mistake was present in five functions: the headline count,
  per-department coverage, returning-this-week, departing-soon, and
  person-days-lost. The last summed days per absence, so two overlapping
  absences billed the same day twice and the total could exceed the number of
  days the window contains.
- **Why It Happened**: Rows are what you have; people are what you mean. The
  mapping is 1:1 in clean data, so the code is correct right up until the data
  is not — and nothing in `filtered.length` names the unit it is counting, so
  it reads as obviously right at every review.
- **Solution**: Dedupe to the intended unit at the one definition every
  consumer routes through, with an explicit, documented choice of survivor —
  earliest start for "who is out", latest end for "who returns" (someone is
  not back until the last chit ends), earliest start for "who leaves next" —
  each tie-broken by id so row order can never change a count. Person-days
  became the size of a set of distinct `(person, day)` pairs.
- **Preventive Rule**: When a number is reported in a unit — people out,
  customers affected, days lost — the code must reduce to that unit
  explicitly. `rows.length` is only correct if something *enforces* a 1:1
  row-to-unit mapping, and nothing usually does. Name the unit in the function
  or its docstring. And when you find one instance, grep for its siblings
  immediately: this is a habit of mind, not an isolated slip, so it is
  reliably present more than once in the same file.
- **Similar Situations**: Daily-active-users from event rows, "customers
  affected" from ticket counts, seats from licence records, unique visitors
  from requests, stock on hand from movements — every case where the honest
  query was `COUNT(DISTINCT …)` and the written one was `COUNT(*)`.

---

### LL-0084 — n8n stores a workflow's nodes in two tables; patching only `workflow_entity` may not change what runs

- **Root Cause**: n8n 2.34.4 keeps a workflow's nodes in **both**
  `workflow_entity.nodes` and `workflow_history.nodes`, and
  `workflow_entity.activeVersionId` is a foreign key into
  `workflow_history(versionId)`. A direct database edit that updates only
  `workflow_entity` can therefore leave the runtime loading the history copy —
  succeeding as a write while changing nothing that executes.
- **Why It Happened**: Older n8n had exactly one place to edit, and a script
  written against that shape still reports "1 row updated". The extra columns
  (`versionId`, `versionCounter`, `activeVersionId`) and tables
  (`workflow_history`, `workflow_published_version`) arrived with the
  publish/versioning feature, and nothing about the update failing to take
  effect would be visible until the next scheduled run produced old output.
- **Solution**: Patch both rows in one transaction, leave `versionId` and
  `activeVersionId` untouched so the foreign key stays valid, and verify by
  md5-ing the stored code back out and comparing it to the source file.
  (`workflow_published_version` existed but held no row for this workflow, so
  the publish path was not in use.)
- **Follow-up (same day)**: importing a NEW workflow via
  `n8n import:workflow` creates the `workflow_history` row but leaves
  `workflow_entity.activeVersionId` **NULL**. Setting `active=1` was not
  enough — the scheduler silently skipped it, the boot log activated every
  other workflow, and the row still read `active=1`, so the database and the
  running state disagreed with no error anywhere. Pointing `activeVersionId`
  at the existing history version fixed it. **Activation follows the pointer,
  not the `active` flag**, which makes `active=1` a claim rather than a fact.
- **Preventive Rule**: Before editing any application's database directly,
  look for a history/versions/published table and for a column that *points*
  at it; assume the runtime may read through the pointer rather than the base
  row. After any activation change, verify against the runtime's own boot log
  or API, never against the flag you just wrote. Verify by reading the value back and hashing it against the intended
  source — "UPDATE … 1 row" only proves you wrote somewhere. Stop the
  container first (LL-0025), and after restarting confirm the boot log
  re-activates everything it did before.
- **Similar Situations**: Any tool with a draft-versus-published split
  (Strapi, Directus, Sanity, Airflow's serialized DAG table), feature-flag
  services with versioned configs, and anything exposing an
  `activeVersionId` / `publishedRevisionId` pointer.

---

### LL-0085 — A deployed PWA serves the previous bundle after a deploy, so a working fix looks broken

- **Root Cause**: `vite-plugin-pwa` with `registerType: 'autoUpdate'`
  precaches the app shell. After a deploy, the first page load installs and
  activates the new service worker, but the document keeps the assets it
  already has; only the *next* load runs the new bundle. Verifying a
  just-deployed fix on the first reload therefore tests the old code.
- **Why It Happened**: Every other signal said the deploy had landed — build
  green, deployment READY, the API returning new fields, the page reporting
  "Synced". `skipWaiting` and `clientsClaim` make the update feel immediate,
  but they govern *worker* activation, not the assets the current document
  already loaded. It cost two separate false conclusions that a correct fix
  had failed, and nearly a wasted debugging session.
- **Solution**: Compare the loaded bundle filename against the build output
  before judging behavior at all; force it by unregistering the worker and
  clearing `caches` (leaving `localStorage`, which holds the offline queue),
  or simply reload twice.
- **Preventive Rule**: When verifying a deployed change in a service-worker
  app, identify the running build *first* — hashed asset name or an explicit
  version string — and only then judge behavior. Treat "the fix did not work"
  as unproven until the running bundle is confirmed to contain it. Same family
  as LL-0011 and LL-0026 (wrong build masquerading as missing code), different
  mechanism: a precached shell rather than a stale server or wrong checkout.
- **Similar Situations**: Any service-worker app, CDN edge caching with a long
  `max-age`, mobile OTA bundles (Expo Updates, CodePush), and the browser
  bfcache serving a page that never re-executed.

---

---

### LL-0086 — macOS's bash 3.2 cannot parse `case` inside `$(...)`: it prints an error, exits 0, and assigns garbage

- **Root Cause**: `/bin/bash` on macOS is 3.2.57 (frozen at the last GPLv2
  release). A command substitution containing a `case`/`esac` statement —
  `x="$(case $v in a*) echo yes ;; *) echo no ;; esac)"` — is a parse error
  in that version. The damage is that it is a *non-fatal* one: bash writes
  the error to stderr, the assignment still completes with an empty or
  partial value, and the script's exit status stays 0.
- **Why It Happened**: The shape is idiomatic in bash 4+, so it reads as
  correct to anyone who learned shell on Linux or with Homebrew's bash first
  on `PATH`. It was written into an assertion that checked whether a
  destructive script had stopped a container. `bash -n` passes it clean — a
  syntax check does not exercise the substitution — so the usual pre-flight
  gate says nothing. The assertion silently compared against an empty string
  and reported success.
- **Solution**: Use a form 3.2 parses: `grep -qF`, a `[ ... ]` test, or
  parameter expansion. Where a `case` is genuinely wanted, run it as a
  statement and assign inside the branches rather than substituting the whole
  block.
- **Preventive Rule**: On macOS, treat `/bin/bash` as bash 3.2 and never
  assume 4.x syntax, regardless of what `bash --version` on `PATH` reports —
  scripts invoked as `bash foo.sh` or via a `#!/usr/bin/env bash` shebang may
  resolve differently than your interactive shell. Do not rely on `bash -n`
  to catch version-specific parse failures. When a shell assertion produces a
  surprising empty value, check stderr for a parse error before debugging the
  logic. Same family as LL-0035 (a check that cannot fail is not a check),
  different mechanism: here the interpreter, not the logic, silently voided it.
- **Similar Situations**: Any `#!/bin/sh` or `#!/bin/bash` script intended to
  run on both macOS and Linux; CI that runs on Linux while developers are on
  macOS (or the reverse); `sed`/`date`/`stat` BSD-vs-GNU flag differences,
  which fail loudly and are therefore *easier* than this one.

---

### LL-0087 — A self-healing safety net repaired the damage before the assertion looked, so the test could not fail

- **Root Cause**: A destructive upgrade script arms an `EXIT` trap that
  restarts the service if the script dies while the service is down. A drill
  asserted an ordering property — that a version lookup happens *before* the
  container is stopped — by checking, after a forced failure, that the
  container was still running. But if the ordering broke, the script stopped
  the container, died, and the trap restarted it and confirmed it healthy
  *before the process exited*. By the time the drill inspected, the container
  was running. The assertion passed either way.
- **Why It Happened**: The property under test and the recovery mechanism
  observe the same variable — "is it running now" — so the recovery is
  indistinguishable from the property holding. The safety net was added for
  good reasons and is genuinely correct; it just also erases the evidence.
  Mutation testing found it: relocating the lookup below the stop left the
  drill green, 4 assertions passing on a mutated script.
- **Solution**: Assert on evidence the recovery cannot manufacture. Two were
  added: the run's output must not contain the "stopping <container>" log
  line, and `docker inspect -f '{{.State.StartedAt}}'` must be unchanged
  across the run. The second is stronger — it catches a stop/restart that
  logs nothing.
- **Preventive Rule**: When testing a system that repairs itself, never
  assert on end state alone; the repair runs between the fault and your
  observation. Assert on a trace the repair does not rewrite — a log line, a
  monotonic timestamp, a call count, a generation counter. Ask explicitly:
  "if this property broke, what would be *different* by the time I look?" If
  the honest answer is "nothing", the assertion is decorative. Extends
  `docs/standards/testing.md` rule 7's discriminate-or-it-is-not-a-gate idea
  to systems with automatic recovery.
- **Similar Situations**: Supervisors and restart policies (`systemd`,
  Kubernetes liveness probes, `restart: unless-stopped`); retrying HTTP
  clients that mask a first-attempt failure; transactions that roll back
  cleanly so a constraint violation leaves no trace; any `finally`/`defer`
  cleanup that restores the state a test then reads.

---

### LL-0088 — A failed read that degrades to an empty result lets verification certify data loss

- **Root Cause**: A helper read a database's collection inventory and returned
  it as JSON, for use as a before/after baseline around a destructive
  upgrade: capture, upgrade, re-read, compare, roll back on mismatch. Three
  separate paths could return an *empty* inventory when the read had actually
  failed — an HTTP 200 with a malformed body, a per-item detail fetch that
  timed out and defaulted its count to zero, and an empty response body, which
  `jq` consumes with exit 0 and no output. Empty-compared-to-empty is a match,
  so the upgrade concludes "nothing changed" and reports success over data
  that may be gone.
- **Why It Happened**: Each degradation was individually reasonable — a
  `|| echo '{}'` here, a `2>/dev/null` there, a `// 0` default — and each was
  written to make the *happy* path robust. The failure only appears when you
  ask what the value is used *for*. All three were caught by review, in three
  separate waves, in code that already carried a comment explaining why the
  helper must never do this. Comments do not enforce.
- **Solution**: The helper prints nothing and returns 1 whenever the read did
  not genuinely succeed, distinguishing "the payload says zero items"
  (`jq -e '(.result.collections|type)=="array"'`) from "there was no usable
  payload". Callers abort rather than substituting a default, and the caller
  that had a separate status probe was fixed too: the probe and the read are
  different HTTP calls, so a 200 on the first does not license trusting the
  second.
- **Preventive Rule**: For any value that will be *compared* rather than
  merely displayed, make "could not read" a distinct outcome from "read
  successfully, and it is empty". Never let a default, a fallback, or a
  suppressed error stand in for data you did not obtain. The test for whether
  this matters: if the caller compares two reads and acts on equality, an
  unreadable value that looks empty will match another unreadable value and
  the action taken will be the dangerous one.
- **Similar Situations**: `curl | jq` pipelines generally; ORM `.first()`
  returning `None` for both "no row" and "query failed"; cache reads that
  return a miss on a connection error; `git diff` returning empty because the
  path was wrong; migration and backup verification of every kind.

---

### LL-0089 — Python's `HTTPServer` calls `socket.getfqdn()`, which hangs in a sandbox, so mock-based tests passed without ever running

- **Root Cause**: `http.server.HTTPServer.server_bind()` calls
  `socket.getfqdn()`, which performs a reverse-DNS lookup. In a
  network-sandboxed shell that lookup blocks for 5+ seconds. A test harness
  started the mock in the background and polled up to 5s for its port, timed
  out with an empty port, and then pointed the code under test at a malformed
  URL. Every request failed with connection-refused, which happened to satisfy
  the assertions — so three failure-mode tests passed while exercising none of
  the paths they named.
- **Why It Happened**: The harness reported green, and the assertions it
  contained were individually correct. Nothing distinguished "the mock served
  a malformed body and the code rejected it" from "there was no mock and the
  connection was refused". It was found only because a reviewer ran a mutation
  check: reverting the fix under test left the suite at 0 failures, proving
  the tests carried no signal.
- **Solution**: Set `socket.getfqdn = lambda *a, **k: "localhost"` before
  constructing `HTTPServer`. Additionally, assert that the mock actually came
  up — a nonempty port and one successful probe request — before the test
  proceeds, so a dead mock fails loudly rather than passing vacuously.
- **Preventive Rule**: A test whose setup can fail *soft* must assert its
  setup succeeded before asserting on behavior; otherwise the failure mode of
  the harness masquerades as the success of the code. Always mutation-check
  tests that depend on a fixture the test itself starts
  (`memory/reusable-patterns.md`, discriminating-test pattern). Prefer
  binding mocks to `127.0.0.1` with the FQDN lookup disabled in any sandboxed
  or offline environment.
- **Similar Situations**: `unittest.mock` patches applied to the wrong import
  path (patch succeeds, nothing intercepted); testcontainers or docker-compose
  fixtures whose readiness wait times out; WireMock/`nock`/`responses`
  interceptors that never match and fall through to a real connection error;
  any fixture started in the background and polled with a bounded wait.

---


### LL-0090 — A scope constraint that excludes the test directory ships the fix without the test that holds it

- **Root Cause**: A task brief limited edits to a fixed file list to protect a
  production-proven script during adjacent work. The fix — anchoring a pattern
  match to the end of a failure string — was proven against a scenario built in
  a **scratch copy** of the hermetic test harness, because the harness file was
  outside the allowed list. The scratch copy died with its temp directory, so
  the fix shipped with no committed test: reverting it to the old
  both-sides-wildcarded pattern left the entire suite green.
- **Why It Happened**: The scope constraint was correct and had a good reason.
  Its cost was invisible because the fix *was* proven — thoroughly, repeatedly,
  just not durably. At the moment of commit, "I verified this" and "this is
  protected by a committed test" felt like the same state, and nothing in the
  workflow distinguished them.
- **Solution**: Committed the reproducing scenario afterwards as its own commit,
  and mutation-tested it: restoring the pre-fix pattern fails exactly that
  scenario's four assertions and leaves the other nine green, proving the new
  scenario is the one carrying the signal.
- **Preventive Rule**: A scope constraint may freeze implementation files; it
  must never exclude the test that will hold the change. A brief whose file list
  contains no test file is a brief that is wrong, not a task that is small — say
  so before starting. Independently, before closing any fix: revert it locally
  and confirm the suite goes **red**. A fix whose removal keeps the suite green
  is untested, however carefully it was verified by hand.
- **Similar Situations**: any "touch only these files" brief; freeze windows
  around production-proven code (`memory/reusable-patterns.md`,
  freeze-and-unfreeze); subagent tasks handed an allowed-paths list; reviews
  that accept a demonstrated manual reproduction as evidence of coverage;
  hotfix branches where the test suite lives in a separate repo.

---

### LL-0091 — A helper that reads its caller's global by name cannot be shared, so the sibling with the same exposure keeps the bug

- **Root Cause**: An EXIT-trap safety net in `upgrade-n8n.sh` was hardened to
  confirm that its restart actually *held* — three settled state samples plus a
  `RestartCount` comparison across the window — in a function that read
  `$N8N_SAFETY_NET_SETTLE_SECS` directly. Its sibling `upgrade-qdrant.sh` had
  the identical exposure (same trap, same safety net, same
  `restart: unless-stopped` compose file) and went on confirming with a single
  container-state read taken the instant `docker compose up -d` returned. A
  container crash-looping on boot reads `Running=true` in exactly that instant,
  so the net printed `safety net: qdrant restarted` for a container that was
  dying — the single line an operator is most likely to trust without checking.
- **Why It Happened**: The function's *logic* was general from the first line;
  only its configuration reference was specific. That one variable name made it
  read as n8n-specific to everyone who looked, including the review that
  hardened it. The fix landed in one of the two places that needed it, and the
  gap was filed as a future task rather than recognised as a live defect in a
  shipped safety net.
- **Solution**: Moved the function into the shared library with the settle
  window as a **parameter**; each script passes its own `config.env` knob.
  Verified by mutation: collapsing the settle loop to a single sample, in the
  shared implementation, breaks the qdrant scenarios *and* the n8n scenarios
  from one edit — which is the evidence the two now share an implementation
  rather than owning two copies that will drift.
- **Preventive Rule**: When hardening a safety-critical path, grep for siblings
  with the same exposure **before** deciding where the fix lives — the question
  is "who else has this trap", not "where does this code currently sit". A
  shared helper takes its configuration as an argument; a helper that names a
  caller's global has silently chosen one caller, and will read as
  unshareable to the next person even when its logic is fully general.
- **Similar Situations**: paired upgrade/rollback or deploy/rollback scripts;
  per-service health and readiness checks; retry/backoff helpers reading a
  service-specific timeout; error-handling middleware pulling a global config
  object; any review note containing the phrase "the other one has the same
  problem".
- **Recurrence (2026-08-15, same repo, the rollback drills rather than the
  scripts)**: same shape, opposite direction. The **qdrant** drill had already
  been fixed to resolve its failed-upgrade directory by before/after set
  difference, carrying a comment explaining why "the newest one that exists" is
  the wrong question. The **n8n** drill it had been modelled on kept the
  original `ls | tail -1`, and went on reporting a proven post-migration
  rollback for runs that had set nothing aside. So the sibling that keeps the
  bug is not always the copy — here the fix landed in the copy and the ancestor
  was never revisited — and a written explanation sitting in the sibling file,
  which is the strongest form this warning can take short of shared code, was
  still not enough to propagate it. When a fix lands anywhere, the question
  stays "who else has this exposure", and the file it was copied *from* is on
  that list.

---

### LL-0092 — A shared bounded-wait helper's fixed poll interval is a latency floor every future caller pays

- **Root Cause**: A bounded-run helper backgrounds a command and polls
  `kill -0` once a second until a deadline. For `docker compose pull` that
  interval is free. A new caller — a restart confirm — made **five** bounded
  `docker inspect` calls per invocation, and because the command is
  backgrounded, the first poll essentially never finds it already finished
  (measured: 20/20 trials still running at the first check). So every call paid
  a full one-second floor.
- **Why It Happened**: `sleep 1` was correct and invisible for the helper's
  original callers, whose bounded commands took tens of seconds. The constant
  encoded an assumption about each call's *duration* that quietly stopped
  holding when a caller changed the *count*. Nothing in the helper stated the
  assumption, so there was nothing to notice.
- **Solution**: Probed the interval once at load — `sleep 0.2` where the shell
  accepts it, 1s otherwise, since fractional `sleep` is not POSIX — in the same
  shape as the existing `shasum`/`sha256sum` capability probe. Measured, all
  three numbers timed rather than inferred: the affected test file was 1m36s at
  100 assertions before the change, 2m45s at 117 assertions with the 1s poll,
  and 1m40s at 117 with the probe.
- **Preventive Rule**: A polling or backoff constant inside a shared helper is a
  latency floor on every future caller, not a local detail. State the assumption
  in the helper's comment where the constant is set, and re-measure whenever a
  new caller's per-invocation call count is an order of magnitude above the
  existing ones. Time it before and after — this cost was invisible in review
  and unmissable in `time`.
- **Similar Situations**: retry/backoff defaults, connection-pool acquire
  timeouts, debounce intervals in shared UI hooks, fixed `sleep` in CI wait
  loops, polling health-check clients, any helper whose cost profile was set by
  its first caller.

---

### LL-0093 — A condition dismissed as a test flake was the same condition silently failing in production

- **Root Cause**: A status check resolved "latest release" from GitHub's
  *unauthenticated* REST API (60/hr per IP). With the quota spent the call
  failed, the `available` version came back empty, `updateAvailable` computed
  to `false`, and **no finding was emitted** — so the unattended weekly job
  wrote a clean report for a stack it had never successfully asked about. The
  same 403 also failed one test assertion, and that assertion was the only
  visible symptom.
- **Why It Happened**: The test failure was labelled a **known flake** and
  documented with a workaround: "check the quota before believing the suite is
  red". A flake is by definition a thing you route around, so once it had a
  name and a workaround nobody asked what the same condition did on the
  production path — which shared the same helper and ran unattended every week.
  The documentation made it worse rather than better: it recorded that a
  rate-limited window produced "a false *could not detect* finding". That was
  wrong, and wrong in the comfortable direction — it produced no finding at
  all, which is why two sessions passed without anyone noticing.
- **Solution**: Authenticated the call with the token the machine's `gh` was
  already holding (60/hr → 5000/hr, nothing stored in the repo, unauthenticated
  fallback intact) so the condition is rare — and, the half that actually
  matters, made an unresolvable version an explicit finding so any future
  failure is loud rather than silent. The test assertion became a disjunction:
  a clean version **or** a reported failure, with the second branch exercised
  against a hermetic unreachable endpoint since it never runs while the real
  one is up. Per the new `docs/standards/security.md` rule 8, the token is
  passed through a `--config` file on stdin rather than `-H`, keeping it out of
  argv.
- **Preventive Rule**: Before writing "known flake" next to anything, trace the
  flaky condition through the **production** code path and state in the same
  note what it does there. A flake in a test that shares a helper with a
  scheduled job is a production failure that happens to have a witness.
  Separately: verify the effect you write down. A workaround note that asserts
  a benign symptom is the most durable hiding place a wrong belief can find,
  because every later reader treats it as already investigated.
- **Similar Situations**: any quota-bearing or rate-limited third-party API;
  tests sharing a client with a cron/scheduled job; "flaky in CI, fine locally"
  network assertions; retries that mask a persistent outage; anything where an
  empty result from a failed fetch flows into a boolean whose `false` means
  "nothing to do".

---

### LL-0094 — An invariant applied to one of two symmetric fields is not applied

- **Root Cause**: An amendment established "a failed detection must be
  reported, never silently treated as up to date", implemented as three
  hand-written checks over the `installed` field of three components. The
  sibling field `available` — same record, same consumer, same consequence when
  empty — got none of them, and neither did a fourth component added later. A
  failed availability lookup was therefore indistinguishable from "no update
  available", which is the exact outcome the amendment existed to prevent.
- **Why It Happened**: The invariant was written from the example that
  motivated it, a local tool that would not report its version. `installed` was
  the field in that bug; `available` had the same shape but a different failure
  mode (remote rather than local), so it never surfaced while thinking about
  the original case. Nothing enumerated the set the rule was meant to cover, so
  at review time "applied" and "applied to the case I was looking at" were
  indistinguishable — N-1 hand-written checks read exactly like N.
- **Solution**: Extended the check to `available` across all four components
  through a small helper, so adding a component is one call rather than
  remembering a rule, and covered it with a test that drives the real code path
  with the remote endpoint unreachable.
- **Preventive Rule**: When establishing an invariant over a **set** — fields
  in a record, routes in a router, variants in an enum — write the set down,
  and prefer a construct that iterates it over N hand-written checks. Where it
  must be hand-written, have the test assert over the enumerated set, so a new
  member fails loudly instead of inheriting silence. State the invariant in
  terms of the set ("every version field"), never in terms of the example that
  prompted it.
- **Similar Situations**: validation applied to some request fields; auth
  middleware on most routes; timeout/retry wrappers around most outbound calls;
  error handling covering the errors seen so far; sanitisation applied to the
  inputs someone remembered; any rule phrased "all X must Y" and implemented as
  a hand-maintained list.

---

### LL-0095 — A mutation-test that resets between the two operations under test cannot see a stale-state fault

- **Root Cause**: Two variables that a safety net reads together — a flag that
  decides whether it refuses to start anything, and the reason string it prints
  when it refuses — were paired into `arm`/`disarm` helpers so the reason could
  never describe a window that had already closed. The property "arming without
  a reason gets the generic default, never whatever the last window left
  behind" was tested as *arm-with-reason → disarm → arm-without-reason*. The
  mutant that implements exactly the fault being guarded against —
  `reason="${1:-$reason}"`, inheriting the previous window's text — **survived**
  the mutation pass. `disarm` had already reset the value to the default, so
  "inherit the current value" and "use the default" produced the same string.
- **Why It Happened**: The test was written to read as a realistic sequence
  rather than to isolate the property, and the operation sitting in the middle
  of that sequence was the *other half of the pair under test*. A restorer
  between two setters neutralises precisely the fault a stale-state test
  exists to catch, and the test still passes against the correct code, so
  nothing about the green run hints at it. It surfaced only because the mutant
  was run — and the first instinct on a surviving mutant is to interrogate the
  assertion, when the fault here was three lines above it, in the setup.
- **Solution**: Deleted the intervening `disarm` — *arm-with-reason →
  arm-without-reason*, back to back — which killed the mutant and, separately,
  matches the real shape of the code: the unknown-container-state abort arms
  the guard, attempts a compose revert, and re-arms with what it then knows.
  The realistic sequence and the discriminating one turned out to be the same
  sequence; the intervening reset was neither.
- **Preventive Rule**: When testing a pair where one operation restores what
  the other sets — arm/disarm, open/close, set/clear, acquire/release,
  begin/rollback, cache set/invalidate — at least one case must invoke the
  setter **twice with nothing in between**. Otherwise the restorer, not the
  code under test, is what makes the assertion pass. And when a mutant
  survives, suspect the test's *setup* before its assertion: an assertion can
  only observe what the arrangement left observable. Frameworks that reset
  state automatically between cases (`beforeEach`, fresh fixtures, auto-reset
  mocks) apply the same masking for free, to every test in the file.
- **Similar Situations**: any stateful pair as above; leak/carry-over tests
  that use one fixture per case; "the second call must not see the first
  call's data" written with a teardown in between; idempotency tests that
  reset between attempts; a `beforeEach` that re-seeds the exact field whose
  contamination is being tested.

---

### LL-0096 — A deferred defect's severity gets read off the note instead of re-derived, and grouping them assigns one severity to all

- **Root Cause**: Three follow-up items sat in a project README under a single
  bullet: "smaller, all recorded", with the first item's justification —
  provably unreachable code path, therefore a coherence gap and not a risk —
  standing in the reader's mind for all three. Two of them deserved that.
  The third did not: a rollback drill resolved the directory holding its
  evidence with `ls -d data.failed-* | sort | tail -1`, which answers "the
  newest one that exists" rather than "the one this run created". Residue from
  an earlier failed run satisfied the drill's post-migration proof for a run
  whose rollback had set nothing aside, and residue with a later-sorting stamp
  hid a genuinely broken rollback behind a passing assertion. Both cases
  exited **0** before the fix — a destructive-recovery drill reporting a proof
  it had never observed.
- **Why It Happened**: The three were found together, during one review, and
  were written down together because that is when they were noticed. Grouping
  by discovery time reads afterwards as grouping by severity. Every later
  reader — including the session that wrote the follow-up plan, and the one
  that eventually picked the work up — inherited the grouping and re-asked
  "is this worth doing?" once for the bullet rather than once per item. The
  bullet also stated its own conclusion ("coherence gap, not a risk"), which
  is the most efficient way to stop the next reader from checking.
- **Solution**: Fixed all three, and recorded the misfiling explicitly in the
  README's Known limitations rather than quietly marking the item done — so
  the next reader triaging a list inherits the correction rather than the
  original judgement.
- **Preventive Rule**: A deferred defect's severity is **re-derived when it is
  picked up**, never read off the note; the note records what was observed, not
  what it is worth. Never batch items of differing or unexamined consequence
  under one backlog line — one line per item, each stating what an operator or
  user would actually observe if it fired, in place of a verdict word. A
  written conclusion ("cosmetic", "unreachable", "harmless", "known issue")
  must carry the evidence for it inline, or it will be inherited instead of
  tested. Note especially that "unreachable" and "harmless" are different
  claims: the reachable one in this trio was the one that mattered.
- **Similar Situations**: "minor"/"cosmetic" backlog labels; TODO comments
  asserting their own severity; Known Issues sections; risk registers handed
  over between owners; batched code-review comments filed under one heading;
  any list where several findings share one justification sentence; a
  reviewer's "nit:" prefix on something that turns out not to be one.

---

### LL-0097 — A tool's silence is not evidence until the tool is confirmed to observe the thing

- **Root Cause**: A newly shipped browser telemetry feature appeared to send
  nothing on page exit. The investigation opened the in-app browser's network
  recorder, filtered for the endpoint, saw **no requests**, and concluded "the
  client never dispatched the request" — then spent the next several steps
  theorising about *why* dispatch would fail (a token awaited before `fetch`,
  a CORS preflight during unload). Both theories were wrong and the feature
  was never broken: that recorder does not capture **cross-origin** calls at
  all. It had only ever shown same-origin document and RSC requests. The API
  lives on a different host, so every single request the app made — including
  the ones that had demonstrably succeeded minutes earlier — was invisible to
  it.
- **Why It Happened**: A negative result from an instrument reads as strong
  evidence, because a positive result from the same instrument was trusted
  moments before. But "this tool shows me requests" was never established —
  only "this tool shows me *some* requests". The failure is asymmetric and
  that is what makes it dangerous: the tool had been right about everything it
  *did* show, so nothing about its output looked degraded. The absence was
  then reasoned *forward* from, generating plausible mechanisms for a
  phenomenon that did not exist.
- **Solution**: Switched to an instrument known to observe the thing — the
  server's own database rows and the platform's request logs, which had
  recorded every request all along. Three controlled reproductions then showed
  the exit path working, including a tab close with zero answers that
  delivered its complete timeline.
- **Preventive Rule**: Before treating "the tool shows nothing" as a finding,
  produce a **known-positive** through that same tool: trigger an event you
  are certain happens and confirm the tool reports it. If it cannot, the tool
  does not observe this class of event and its silence means nothing. Prefer
  the instrument closest to the effect being measured — the receiver's own
  records over the sender's observers. And state the instrument's scope out
  loud when reporting a negative: "no rows in the DB" and "nothing in this
  network pane" are not the same claim.
- **Similar Situations**: browser devtools filters that silently exclude a
  request type; log searches scoped to the wrong service, deployment or time
  window; `grep` over a directory the build actually reads from elsewhere;
  metrics dashboards whose retention or sampling drops the window under
  investigation; "no test failures" from a runner that collected no tests;
  "no such process" from a container that is not the one serving traffic.

---

### LL-0098 — A probe that mutates the state under test contaminates every reproduction after it

- **Root Cause**: An exit handler deduplicates itself with a closure flag —
  `hiddenReported`, set when a hide is reported and cleared only on the
  matching *visible* transition, so that one real exit firing two browser
  events cannot be counted twice. To test it without a real tab switch, the
  probe overrode `document.visibilityState` to `"hidden"` and dispatched a
  synthetic event. That worked, and correctly set the flag. Restoring the
  property afterwards fires **no** event, so the handler never ran its visible
  branch and the flag stayed set. The next reproduction — this time a genuine
  background transition — was therefore *correctly* deduplicated away, and
  produced exactly the symptom being hunted: no event, no request, nothing.
- **Why It Happened**: The probe was designed to observe the handler, and it
  did — but observing it meant driving it, and driving it advanced a state
  machine that outlives the probe. The contamination is invisible precisely
  because the code is behaving correctly: a dedup flag doing its job is
  indistinguishable, from the outside, from a handler that never fired. The
  second run also *looked* like independent confirmation of the first
  hypothesis, which is the worst possible outcome — a false positive that
  raises confidence.
- **Solution**: Reloaded the page for a fresh mount before the real
  reproduction, which cleared the closure. That run passed immediately, and a
  third — closing the tab outright — passed too, establishing the feature had
  never been broken.
- **Preventive Rule**: If a probe **drives** the code rather than only reading
  it, treat every later observation in that process as contaminated until the
  state is provably reset. Reload, remount, or restart between probe and
  reproduction. Where a property is faked to trigger a path, restoring the
  property is not enough — the *transition* the code listens for must also be
  replayed, or the code's view of the world stays where the probe left it.
  Prefer read-only observation (a passive listener, a log line) over
  synthesised events when the handler carries state across invocations.
- **Similar Situations**: dedup/idempotency flags, once-only guards, retry and
  circuit-breaker counters, rate limiters, feature-flag caches, and
  first-run/onboarding state; monkey-patched globals restored without
  re-firing their change events; a test double left installed for later
  assertions; manual DB edits made to force a code path, then not rolled back
  before the next attempt.

### LL-0099 — A raw NUL byte makes a file binary, and grep then reports no match for text that is plainly there

- **Root Cause**: Writing the JS/JSON escape for the NUL code point (backslash,
  `u`, four zeros) through an editing tool emitted an actual 0x00 byte instead
  of the six escape characters. One NUL anywhere in a file makes `grep` treat it
  as binary; with `-c` it printed nothing and exited 1, i.e. **"no match" for a
  string visible in the same file via `sed` and `tail`**. `file` reported the
  markdown as `data`, and `git diff` would have shown it as a binary blob.
- **Why It Happened**: The failure inverts the usual trust relationship. A grep
  that finds nothing reads as "verified absent", so a placeholder scan, a
  symbol-consistency check, and a secrets sweep all came back **clean because
  grep was matching nothing at all**. Nothing in the output says "I could not
  read this file"; the silence is indistinguishable from a pass. It recurred
  four times in one session, across a plan document, a source edit made by a
  subagent, a scratch ledger, and a report file — so it is a property of the
  tooling, not a one-off slip.
- **Solution**: Detect by byte count rather than by search:
  `python3 -c "print(open('F','rb').read().count(b'\x00'))"` must print `0`,
  and `file F` must not say `data`. Repair with a byte-level replace of `b"\x00"`
  by the literal escape text. `grep -a` will search a binary file as text and is
  the quickest way to confirm the file's *content* is otherwise fine.
- **Preventive Rule**: **Never accept a clean `grep` as verification of a file
  you just wrote.** Confirm the tool can see the file at all first — grep a
  string you know is present, or check `file`/byte counts — before trusting a
  zero-match result. More generally, when a check's pass condition is "no
  output", make it prove it examined the input.
- **Similar Situations**: any verification whose success is an empty result —
  secrets scans, lint-with-no-findings, `grep -L`, test filters that match zero
  tests and exit 0; also encoding faults that silently truncate a file at the
  first NUL, and CRLF/BOM issues that make anchored patterns fail to match.

### LL-0100 — An advisory that names the wrong subject reads as an all-clear for the right one

- **Root Cause**: A UI warning took `findings[0]` from a function returning
  findings across **all** departments, ordered by date then by a fixed
  department order. While logging leave for an ENT member it displayed a warning
  about *Orthopedics* — the earliest, first-ordered finding — and never showed
  the ENT collision the warning existed to catch.
- **Why It Happened**: The producer was correct and well tested; the defect was
  entirely in the **selection at the consumer**. `[0]` is a natural way to say
  "show one", and it is right whenever the list is already scoped to the subject
  — which it was during development, when the test fixture had only one
  department in play. The bug needs two departments in the window to appear, so
  every hand-check and the browser verification passed. Worse, the failure is
  not merely a miss: an amber line naming a *different* service line, rendered
  at the moment of approving this one, actively asserts that this line is fine.
  The design's stated rule was "never render an all-clear", and this violated it
  through the side door while appearing to honour it.
- **Solution**: Select by identity rather than by position —
  `findings.find(f => f.staffIds.includes(subjectId))` — so the warning speaks
  about the thing being edited, and renders nothing when the subject is in no
  finding.
- **Preventive Rule**: When a shared query returns results spanning several
  subjects and a consumer shows only one, **filter to the consumer's subject
  before choosing**, and never rely on ordering to do it. Ask what the warning
  asserts when it displays the *wrong* item: if a reader would take it as
  clearance for the item they are actually deciding, positional selection is a
  correctness bug, not a presentation choice.
- **Similar Situations**: `[0]`/`first()`/`LIMIT 1` over a multi-tenant or
  multi-entity result; showing "the next" appointment, alert, or error from a
  global list on a per-record screen; a single-slot notification fed by a
  many-subject queue; validation summaries that surface one message from a
  multi-field result.

---

### LL-0101 — A 401 names its own auth scheme; read `WWW-Authenticate` before guessing

- **Root Cause**: Configuring an MCP client against a self-hosted n8n endpoint
  (`/mcp-server/http`), the first probe returned `401` and the response carried
  `WWW-Authenticate: Bearer realm="n8n MCP Server", resource_metadata="…"`.
  That header was never read. The endpoint was assumed to be API-key protected
  because a sibling REST API on the same host used `X-N8N-API-KEY`, so several
  rounds were spent generating a key, fixing its storage, and retrying two
  header names — none of which could ever have worked, because the resource
  was OAuth-protected and advertised exactly that in its first reply.
- **Why It Happened**: A 401 was treated as a single undifferentiated "needs
  credentials" state rather than a structured, machine-readable challenge.
  Adjacent evidence (a working API key on `/api/v1/*` on the same host) was
  taken as proof of the auth scheme for a *different* route on that host.
  Only the status code was inspected — the probe used `-o /dev/null` and
  discarded the headers that held the answer.
- **Solution**: Re-probed with `curl -i`, read the challenge, fetched
  `/.well-known/oauth-protected-resource/…` and
  `/.well-known/oauth-authorization-server`, removed the static header from
  the client config entirely, and completed the OAuth flow. Two follow-on
  traps surfaced once looking at the right layer: (1) n8n sets its
  `n8n-oauth-session` consent cookie with
  `secure: process.env.NODE_ENV === 'production'`, which the official Docker
  image always sets — so over plain HTTP only browsers with a localhost
  exception (Chrome 89+, Firefox 75+) return it; Safari drops it and the flow
  dies with "Invalid or expired authorization session". `N8N_SECURE_COOKIE`
  does not govern that cookie. (2) The failure path logs at `debug`, so
  default-level container logs were empty — silence in logs was mistaken for
  "the request never arrived".
- **Preventive Rule**: On any `401`/`403` from an unfamiliar endpoint, capture
  full response headers (`curl -i`, never `-o /dev/null`) and read
  `WWW-Authenticate` before choosing a credential type. Never infer one
  route's auth scheme from a sibling route on the same host. When a service
  advertises `resource_metadata` or a `.well-known` document, fetch it — it is
  the authoritative description of the scheme, endpoints, and scopes. And
  before concluding a request never reached a server, confirm the relevant
  code path actually logs at the configured level.
- **Similar Situations**: Any MCP/OAuth resource server, cloud API returning
  Bearer challenges, or endpoint fronted by a gateway with different auth than
  the app behind it. The `Secure`-cookie-over-HTTP trap generalizes to any
  OAuth or session flow tested against `http://localhost` — browser localhost
  exceptions differ, so a flow that works in Chrome may fail in Safari for
  reasons invisible in server logs. See also LL-0002 for the related trap that
  shell-exported env vars do not reach non-interactive or service contexts
  (`~/.zshrc` is not sourced by non-interactive zsh; `~/.zshenv` is).

### LL-0102 — A diagnostic's interpretation rules are hypotheses until checked against the non-failing population

- **Root Cause**: Instrumentation shipped with a four-row table mapping evidence
  to conclusions ("long dwell on the item, nothing selected → the user is stuck
  or confused"). The table was authored at design time from how the metrics were
  *named*, never validated, and shipped in the spec as settled knowledge. When
  the first real data arrived, that row was flatly false: the signal fired on
  items the user went on to complete successfully — 760s, 552s, 305s and 209s
  dwells with "nothing selected", every one of them followed by a correct answer.
  Two metrics did not measure what their names implied. `msOnQuestion` was
  wall-clock time on a mounted page, so a tab left open accrued "dwell" with
  nobody looking at it. `hasUnsubmittedSelection` was the *instantaneous* state
  at the moment the page was backgrounded, not a persistent flag — and the
  ordinary mobile pattern is read → background → return → select → submit, so it
  reads `false` for engaged and stuck users alike.
- **Why It Happened**: The rules were only ever tested against the failure class.
  Each row was sanity-checked by walking one known-bad session and confirming the
  evidence was present — which it was. Nobody asked the complementary question:
  *how often does this same evidence appear in sessions that went fine?* A signal
  present in 100% of failures and 100% of successes is worth nothing, and that is
  invisible if you only ever look at failures. The design-time plausibility of
  "long dwell means confusion" was strong enough that the metric's actual
  semantics were never re-read, and a name that sounds like a measure of
  attention was accepted as one.
- **Solution**: Re-derived each rule against the full population rather than the
  failure class, which immediately falsified the dwell rule and confirmed the
  others. Replaced it with a discriminator that is not in the event payload at
  all — a join to the answers table, where an item only becomes a stall candidate
  if it has **no answer row for that session**, and the signal only becomes
  strong when the user returns to the same item across separate sittings and
  still produces nothing. Corrected the spec in place, kept the falsified row
  visible and marked wrong rather than quietly deleting it, and recorded the
  measured counter-examples in a table beside it so the correction cannot be
  re-litigated from memory. One rule ("it is a bug") was simultaneously settled
  in the other direction: its evidence had never fired once across 191 rows, so
  that branch closed by measurement rather than by assumption.
- **Preventive Rule**: When shipping instrumentation, treat every
  evidence→conclusion rule as a hypothesis with a named falsification query, and
  **check each signal's base rate in the population that did NOT fail** before
  trusting it to explain failure. Write that check as an explicit acceptance
  criterion alongside the rule. Separately, before relying on any metric, re-read
  what the code actually records rather than what the field is called — for
  duration fields establish whether they measure elapsed wall-clock or active
  engagement, and for boolean state fields establish whether they are sampled at
  an instant or latched over an interval. A sampled-at-an-instant boolean is
  almost never evidence of a persistent condition. And when a diagnostic is
  scheduled for a keep-or-remove decision, validate its readout rules *before*
  that decision, not as part of it.
- **Similar Situations**: Any analytics, telemetry, observability or A/B readout
  where a dashboard encodes "symptom → cause" rules; APM traces where a slow span
  is read as the bottleneck without checking slow spans in healthy requests; log
  alerts tuned only on incidents; heuristic fraud, abuse or churn rules; and
  medical-style screening reasoning generally, where the discipline of asking for
  the false-positive rate among the healthy is the same move. Closely related to
  LL-0078 (an argument that a user problem exists is a hypothesis, not a finding)
  — this is the same failure one layer further in: the *instrument built to test*
  the hypothesis shipped with its own untested hypotheses baked into how it was
  to be read. Also related to LL-0100, where an advisory naming the
  wrong subject read as an all-clear for the right one: in both, a check that
  could not have detected the problem was read as evidence there wasn't one.

---

### LL-0103 — Deriving each element of a series from the previous one destroys the invariant the series exists to preserve

- **Root Cause**: A monthly recurrence computed each occurrence from the
  previous occurrence's date. February clamped 30 JAN to 28 FEB, and because
  the intended day of the month was recorded nowhere except in that date, every
  later occurrence was computed from the clamped value. One February turned a
  task on the 30th into a month-end task permanently.
- **Why It Happened**: Chaining looks correct because each individual step is
  correct — `30 JAN + 1 month = 28 FEB` is the right answer, and so is
  `28 FEB + 1 month = 31 MAR` once you accept the 28th as the input. The defect
  is not in any step; it is in the steps *after* a lossy one, so a test that
  checks a single hop passes and even a two-element chain can pass. It was also
  masked by a heuristic ("if the date is month end, stay at month end") that
  produced the right answer for a genuine month-end task and could not
  distinguish it from a clamped one, because by then the two are the same date.
- **Solution**: Store the invariant in the rule rather than re-deriving it, and
  place every element from that stored anchor instead of from its predecessor.
  The lossy step then affects only itself: February is the only month that
  looks different, and March returns to the anchored day. The heuristic that
  had been guessing at the invariant was deleted, because an anchor of 31
  clamps to the last day of every month on its own.
- **Preventive Rule**: When a series is required to preserve a property, that
  property must be *stored*, never recovered from the previous element. Any
  step that can clamp, round, truncate, saturate or coerce is a step that
  destroys it. Two tells that this mistake is present: the code computes
  element N from element N−1, and there is a heuristic trying to infer intent
  from the current value. Test at least three elements spanning the lossy step,
  since the failure is invisible before it and at it.
- **Similar Situations**: recurring schedules of any kind; retry backoff
  computed from the last actual delay rather than the attempt number; running
  balances and rolling averages seeded from a clamped value; pagination cursors
  derived from the last returned row when rows can be filtered out; "next
  review date" fields advanced from the last completed date; any accumulator
  that both carries state and is subject to a bound.

---

### LL-0104 — A fixture that only ever has one shape lets generated copy pass its tests and insult its reader

- **Root Cause**: An email subject was generated as
  `f"{total - answered} questions to go"` with no ceiling. Every test of that
  sender constructed a **ten-item** session, so the largest number the suite
  ever produced was 9. Production hands out sessions of 10, 20 and 85 items.
  The first real send would have reached the recipient who had been away
  longest — 9 answers into an 85-item session — as "76 questions to go", the
  exact loss framing the function's own docstring existed to forbid.
- **Why It Happened**: The tests asserted the *presence* of the remaining
  count ("7" is in the subject), which is true at every size, so no assertion
  could ever fail as the number grew. The one input that governed tone was
  the one input the fixtures held constant, and holding it constant looked
  like good practice rather than a gap — a ten-item session is the modal case
  and the one everybody pictures. The defect was also not in the code's logic:
  `85 - 9 = 76` is correct. It was in what a correct number *means* to a
  person reading it, which no arithmetic assertion is positioned to judge.
- **Solution**: Rendered the actual subject lines for the actual recipients of
  the imminent send by calling the sender with each real `(answered, total)`
  pair and printing the results. The bad line was obvious on sight and took
  seconds to find, having survived a 758-test suite. The fix put a named
  threshold on the wording (below it, count down; above it, name the resume
  point), with a boundary test pinning the switch in both directions and a
  regression test built from the real 9-of-85 case.
- **Preventive Rule**: When a fixture holds one field constant across every
  test of a unit, ask what that field's real distribution is — if production
  emits several shapes, at least one test uses the extreme shape, not the
  modal one. And for any output whose *quality* is human judgement — user-facing
  copy, generated messages, summaries, alerts — assertions on substrings verify
  correctness but cannot verify tone. Before it reaches real people, **render
  the real output for the real recipients and read it**. This is cheap, it is
  the only check that would have caught this, and it belongs immediately before
  a send, not in CI.
- **Similar Situations**: Templated notifications where a count, duration,
  currency amount or name length is interpolated; pluralisation and
  truncation rules tested only at the comfortable middle of the range;
  "N items remaining" progress copy; alert text embedding a threshold breach
  magnitude; generated summaries whose length depends on input size; any
  LLM-produced or templated string where the test asserts a substring is
  present rather than reading the whole. Distinct from LL-0027, where local
  data lagged production **scale** and the failure was mechanical (a query too
  long): here the data lagged production **variety** and the failure was
  entirely in how a correct number read to a human. Related to LL-0028 — there
  a test's red state was not behavioral; here it could not be red at all,
  because the assertion was satisfied by every value the field could take.

---

### LL-0105 — A tombstone must carry every key the deleted row was the sole holder of, or whatever created it will recreate it

- **Root Cause**: A calendar importer decided "is this event already on the
  tracker?" by matching each event's `sourceId` against the `sourceId` of live
  tasks. Deleting a task removed it from the list entirely, so nothing was left
  holding that `sourceId`. The soft-delete did propagate — the tombstone
  carried the row's `id`, which is what the sync merge keys on (LL-0081) — but
  the importer keys on `sourceId`, not `id`. A deleted meeting therefore looked
  like a brand-new event on the next sync and was imported straight back.
- **Why It Happened**: LL-0081 fixed deletion propagation for the *merge*, and
  the merge's key is the id, so the tombstone looked complete. Nobody asked the
  second question: which *other* consumers key off this row, and on which
  fields? An importer is easy to overlook as a consumer of deletions because it
  reads the row list only to answer "does this exist yet" — it never mutates a
  row, so it does not feel like part of the sync contract. The failure was also
  masked intermittently: a secondary "same title and date" guard suppressed the
  re-import whenever any unrelated row happened to share that key, so the bug
  surfaced only when a weekly recurring task rolled its due date forward and
  stopped covering for the deleted import. Intermittency made it read as a
  recurrence quirk rather than a deletion bug.
- **Solution**: Record the source at deletion time. The reducer keeps a
  `dismissedSources` set, populated from the deleted item's `sourceId` before
  the item is dropped, and the sync API returns the `sourceId` of every
  tombstoned row alongside the ids so a deletion on one device suppresses the
  import on all of them. Two details mattered. The set is **never drained** —
  unlike the tombstone queue it must outlive the push that confirms the
  deletion, since confirming a delete is not permission to forget it. And the
  dedupe rules were moved out of the component into a pure module first,
  because inline logic in JSX could not be tested at all, which is why the
  original rule shipped unverified.
- **Preventive Rule**: When introducing or reviewing soft-delete, enumerate
  every consumer that keys off the row and every field each one keys on. A
  tombstone carrying only the primary key serves only the consumer keyed on the
  primary key. Treat any component that answers "does this already exist?" —
  importer, deduplicator, reconciler, idempotency check — as a first-class
  consumer of deletions, not merely of rows. Then ask of the deleted row: what
  was it the *only* holder of? Whatever that is must survive the deletion, or
  the thing that created it will create it again. Separately, never drain a
  suppression record on the same signal that drains the delivery queue; they
  answer different questions and have different lifetimes. Codified in
  `docs/standards/data-lifecycle.md` (rules 2-5) and summarised as
  `CLAUDE.md` §5 rule 8.
- **Similar Situations**: Import and ingestion dedupe of any kind (calendar,
  email, RSS, webhook replay, file watchers); unsubscribe and suppression lists,
  where deleting a contact must not license re-adding them by re-import;
  idempotency keys whose record is purged once the operation is acknowledged;
  blocklists and dead-letter suppression; directory mirroring with a delete log;
  ETL that upserts on a natural key while deletes are recorded against a
  surrogate id. Directly extends LL-0081 in the same system — there the
  tombstone did not travel, here it travelled but was underspecified, which is
  the more dangerous shape because the propagation test passes. Related to
  LL-0010: both are a guard whose lifetime is tied to the wrong signal. A useful
  detection technique when this class is suspected: count deleted rows against
  *distinct* keys among them. Here 19 tombstoned imports covered only 10
  distinct events, six of them deleted two or three times each — the user had
  been re-deleting the same meetings for weeks and had never reported it as a
  bug, because each individual reappearance was plausible.

---

### LL-0106 — A dry run that never reaches the side-effecting call proves only that the copy renders

- **Root Cause**: A one-off email script defaulted to a dry run that fetched
  the real recipients, rendered the real subject and body for each, and printed
  "16 emails would go out". It never called the sender. Three consecutive
  `--apply` runs then failed on all 16 recipients, each on a *different* piece
  of send configuration: the API key was absent from the machine entirely; then
  it was present but was a placeholder; then the key worked and the From
  address was empty, so the provider answered "The domain is invalid". Every
  one of those runs was preceded by a green dry run.
- **Why It Happened**: The dry run was designed to answer "is the copy right?",
  which it did well, and its output *looked* like an end-to-end rehearsal — the
  same recipients, the same rendered text, a count of what would happen. That
  resemblance is the trap: a preview that shares the read path and the render
  path with the real thing, but stops short of the write path, verifies
  everything except the part that can actually fail at send time. The
  configuration it depended on lived in the deployment environment, not the
  repo, so nothing local could have been noticed missing by reading code.
- **Solution**: Two changes. A preflight that validates *every* input the send
  needs — credential and sender address — and runs in **both** modes, so a
  green dry run means sendable rather than merely renderable. And a
  `--test-send <address>` that pushes one real message through the real path to
  a throwaway address before any recipient is involved. The test send is what
  actually caught the third failure; the preflight only caught the first two.
- **Preventive Rule**: A dry run, preview, or `--plan` mode that does not
  execute the side-effecting call must not report what *would* happen as though
  it had been verified — at most it has verified the inputs it did compute.
  Either extend it to validate every input the real call consumes, or give the
  tool a way to perform exactly one real operation against a safe target first.
  For any batch that touches people, prefer both, and run the single real
  operation before the batch every time — nothing short of a real send proves a
  real send works.
- **Similar Situations**: Any preview/apply pair (Terraform-style plans,
  migration dry runs, bulk-import previews, scheduled-job simulations);
  anything whose credentials or endpoint configuration lives outside the repo,
  where "it rendered fine locally" and "it will work in production" are
  independent claims.

### LL-0107 — A credential check that accepts any non-empty string is not a credential check

- **Root Cause**: `vercel env pull` does not return the value of an
  environment variable marked **Sensitive** — it writes the literal string
  `[SENSITIVE]` into the env file in its place. That placeholder was copied
  into `.env`, passed a preflight that only tested for non-empty, and was sent
  to the email provider as a bearer token, which answered "API key is invalid"
  for all 16 recipients.
- **Why It Happened**: The check encoded "the operator remembered to set
  something", not "this is a credential". The failure message then pointed the
  wrong way: "API key is invalid" reads as *the key is wrong or expired*, when
  the truth was *this value was never a key, and the source it came from cannot
  produce one*. A Sensitive variable in Vercel is write-only by design; it
  cannot be read back from the dashboard or the CLI, so the recovery is not to
  fetch it again but to mint a new one at the provider.
- **Solution**: The preflight now validates shape, not just presence — the
  provider's keys carry a known prefix — and its error names the placeholder
  explicitly, so the next person reads "this is what Vercel writes for a
  Sensitive variable, the value cannot be read back at all, create a fresh key"
  rather than re-attempting the pull.
- **Preventive Rule**: Validate a credential's *shape* wherever one is read
  from configuration — most providers use a recognizable prefix, and the check
  costs one comparison. Treat any secret-fetching tool as capable of returning
  a plausible non-secret: masked values, placeholders, and empty defaults all
  arrive as strings. And when a store is write-only, say so in the error, because
  the natural next action — fetch it again — cannot succeed.
- **Similar Situations**: Masked values from any secrets UI; `***` in CI logs
  copied by hand; 1Password/Vault references pasted unresolved; a `.env.example`
  placeholder shipped as a real value.

### LL-0108 — Read the module's own allowlist before inventing a value for it

- **Root Cause**: Backfilling a row into a table whose `source` column is
  governed by an allowlist, I invented the value `direct_invite` because it
  described the case accurately. The module already carried an allowlisted
  value for exactly that case — and the comment above it named the specific
  record I was backfilling, and the date. An unrecognized value does not raise
  here: `normalize_source` silently coerces anything outside the allowlist to
  the default, so the row would have been written as an ordinary landing-page
  signup and quietly corrupted channel attribution.
- **Why It Happened**: The value was invented from the *situation* rather than
  from the code, and the situation was well enough understood that reading the
  constant felt unnecessary. The allowlist also lived one module away from the
  insert. And the degradation is silent by design — the coercion exists so a
  hostile or typo'd query parameter cannot pollute the column, which is right,
  but it means a wrong value written by a trusted caller produces no signal at all.
- **Solution**: Read `_ALLOWED_SOURCES` and used the value that was already
  there. The comment beside it carried history the schema could not: which
  entry point produces these rows, and which record first exposed it.
- **Preventive Rule**: Before writing a value into a column governed by an
  enumeration, allowlist, or CHECK constraint, read the definition — and read
  its comments, which often encode why each member exists. Treat a normalizing
  function that silently substitutes a default as a place where a wrong value
  produces no error, so correctness has to be established before the write, not
  observed after it.
- **Similar Situations**: Enum-backed status columns; feature-flag names; event
  or metric names consumed by a dashboard that groups unknown values into
  "other"; any coercion whose job is to accept untrusted input, applied to a
  trusted caller.


### LL-0109 — A test that self-skips on the size of data it does not own can be switched off by an unrelated data change

- **Root Cause**: Two tests drilled the *narrowest* published slice of a content
  bank on purpose — a narrow pool makes the assertion strong, since draining all
  but five of thirteen items means a correct implementation must return exactly
  those five, where a lazy uniform draw would land there once in 1,287 runs. Both
  guarded that design with `if len(pool) < 13: pytest.skip(...)`. A content edit
  in a different work stream relabelled **one** item's difficulty, the slice went
  from 13 to 12, and both tests skipped. The suite reported "781 passed" and went
  green.
- **Why It Happened**: The skip itself was correct defensive design — running the
  assertion against a smaller pool would have weakened it silently, which is
  worse. And unlike LL-0087/LL-0089, nothing lied: the runner printed "2 skipped"
  on the same stream as the pass count. The gap is who was looking. The person
  who tripped the guard was editing a **database row**, not a test, and read the
  one number that change could plausibly affect — the pass count, which was
  unchanged and green. A skip condition expressed in terms of production data
  makes a test's liveness a function of that data, so the people able to switch
  the test off are exactly the people with no reason to be reading the skip list.
- **Solution**: Made the test adapt to the pool instead of asserting a fixed
  size — drain `len(pool) - 5` rather than a hard-coded 8, and lower the guard to
  the point where the assertion genuinely weakens rather than the point where the
  arithmetic was originally written. The gate stays strong (1 in 792 at a pool of
  12) and no longer depends on the bank holding still. The prevention that
  generalises further: after any change to the dimension a fixture selects on,
  run the suite so skips are listed and compare that list, not the pass count.
- **Preventive Rule**: When a test skips on a precondition drawn from data the
  test does not own — a row count, a slice size, a generated parameter list —
  treat that as coverage wired to production content, and prefer adapting to the
  data over asserting a magic number. Where the guard must stay, name in its
  message what changed and what it costs, and check the skip list after any data
  migration, backfill or relabel. **A pass count is not a coverage signal**: a
  parameterised test whose cases are generated from a query becomes zero tests,
  and stays green, the moment the query returns nothing. Distinct from LL-0087
  and LL-0089, which are about a skip being *reported* dishonestly; here the
  report was honest and the reader was in another file.
- **Similar Situations**: Parameterised tests built from a fixture directory or a
  database query; golden-file tests that skip when the golden is missing rather
  than failing; integration tests that skip on an unreachable service, so an
  outage in CI silently removes a whole layer; tests gated on a feature flag that
  a later cleanup flips off; any `pytest.importorskip` on an optional dependency
  that quietly stops being installed.


### LL-0110 — A stubbed datastore turns a format-boundary test into a round-trip against itself

- **Root Cause**: A timed-exam deadline is written as
  `datetime.now(UTC).isoformat()` and read back as
  `datetime.fromisoformat(session["expires_at"])`. Every test of that path runs
  against a stubbed Supabase, so the value the read sees is the exact string the
  write produced: `fromisoformat(isoformat(x)) == x` holds **by construction**.
  The real store — Postgres `timestamptz` via PostgREST — is the only thing that
  normalises the representation, and it was the one component removed from the
  loop. 783 tests exercised the real route, the real dependency chain and both
  sides of a five-second grace window, and not one of them touched the
  representation the production code actually parses.
- **Why It Happened**: The stub was the right call for the tests it was written
  for — the behaviour under test was arithmetic on a deadline, not serialisation,
  and stubbing kept the suite fast and hermetic. The gap opens because the
  *format* of the persisted value is an implicit input to that arithmetic, and
  nothing in the test names, the fixture or the assertions says so. A round-trip
  looks like coverage of a boundary while proving only self-consistency; this is
  rule 7's failure mode with a datastore in the consumer's seat instead of a wire
  grammar. No defect resulted — the column is `timestamptz(6)`, so production has
  always been correct — but the correctness rests on a schema property that no
  test asserts and no comment records.
- **Solution**: Verified the parse against a real stored value rather than a
  fixture: pulled the actual production row for the incident the fix was written
  for and replayed it through the guard, importing the grace constant from the
  module instead of retyping it. That confirmed the value parses tz-aware and the
  boundary is exact (accepted through +5.000 s, rejected from +5.001 s). Then
  established what the safety actually depends on by running the guard against
  the representations other plausible column types produce.
- **Preventive Rule**: When a test stubs the datastore, it has stopped testing
  every boundary whose shape the datastore decides. Where parsed persisted values
  feed a comparison or a branch, assert the parse against **one real value the
  store actually produced** — copied from the live table into the fixture, or
  exercised in a single integration test — and pin the schema property the parse
  relies on, because a migration that changes a column's type or precision passes
  the entire suite and fails in production. Concretely here: a `timestamp`
  instead of `timestamptz` yields a naive datetime and raises `TypeError: can't
  compare offset-naive and offset-aware datetimes` on **every** exam answer, a
  500 rather than the 409 the code intends; a precision-0 column rounds the
  deadline and silently moves the grace boundary by up to a second. Both are
  green on 783 tests.
- **Similar Situations**: Any `fromisoformat`/`strptime` on a persisted
  timestamp; numeric columns where the driver returns `Decimal` and the fixture
  supplies `float`; `jsonb` round-trips that reorder keys or coerce large
  integers; `uuid` and `citext` columns compared as strings; enum columns whose
  driver returns the label rather than the value; anything read back from a store
  that normalises on write, where the test writes and reads through the same
  stub.

### LL-0111 — A container's creation time is not the activity inside it

- **Root Cause**: A re-engagement sequence measured how long a learner had
  been quiet from `practice_sessions.created_at` — the newest session row. A
  session is a container: it is created when the learner opens one, and the
  activity (answers) is written into it afterwards, sometimes much later. So
  the proxy failed in both directions. A learner who opened a session and
  answered nothing restarted the quiet clock (one nudge slipped 1 day 21 h past
  the last real answer). And a learner who *resumed* an old session wrote ten
  answers into a row created nine days earlier, so the proxy read them as 10.6
  days quiet two days after they had finished a session — the resume feature,
  which the product works hardest to cause, was invisible to the metric by
  construction.
- **Why It Happened**: "Last session" and "last activity" were the same thing
  when the code was written, because at that point a session could only be
  created and answered in one sitting. Two later features broke the identity
  without touching this module: the resume path (answers into old rows) and
  nothing preventing an empty open. Neither diff contained the word
  `created_at`, so review could not see it. The tell that nobody had ever
  decided what "active" meant: a second predicate in the **same module**
  already measured from the last answer. Two definitions of one concept in one
  file is not redundancy, it is an undecided decision.
- **Solution**: Anchored the quiet clock to the timestamp of the last answer,
  with the newest session's creation standing in only for learners who have
  never answered anything (so nobody drops out of the sequence). Moved the
  dedupe window to the same instant deliberately — both mean "since the learner
  was last genuinely active", and anchoring them apart would let an empty open
  hide an already-sent stage and repeat it. Replayed the next scheduled run
  against every real recipient under old and new logic before merging: three
  sends changed, no repeats, nobody dropped.
- **Preventive Rule**: Time-based user-state predicates — quiet, idle, stale,
  churned, "last seen" — anchor on the timestamp of the **action that
  constitutes activity**, never on the container the action lands in (session,
  thread, order, connection, document). Two checks when adding such a predicate
  or a feature near one: (1) can the container exist with nothing inside it,
  and (2) can anything write into an *old* container? A yes to either means
  creation time is both fakeable and blind. When a feature starts writing into
  old rows, grep for every predicate anchored on those rows' `created_at` —
  that feature's diff will not show them. And when one module carries two
  definitions of the same concept, resolve it explicitly and say which one
  wins; do not leave both standing.
- **Similar Situations**: "Last login" derived from session-row creation rather
  than the request that authenticated; a parent's `updated_at` that child
  writes do not bump, feeding a staleness check; "thread activity" from the
  thread's creation while replies land days later; order "last activity" from
  order creation while line items and payments update; presence from a
  connection opening rather than a message arriving; cache freshness keyed on
  when the entry was created rather than when its source last changed.

### LL-0112 — A corpus balanced on every tracked axis can still be narrow on the axis nobody tracks

- **Root Cause**: A 1,735-item question bank was balanced against its spec at
  the category level (within 0.1 points of every target), at the sub-topic
  level, and by item format — and stood on 12 of the spec's ~150 activity
  statements. Every previous expansion round had selected content by the
  axes it measured, so the measured axes converged and the unmeasured one
  never moved.
- **Why It Happened**: Balance metrics are computed over the keys the corpus
  already contains. A dimension with no rows in it produces no imbalance
  signal; it produces nothing. Each round asked "which existing bucket is
  thin?" and never "which buckets do not exist?"
- **Solution**: Compared the corpus's distinct activity statements against the
  source document's full list, not against the corpus's own table; picked one
  missing statement per category; copied source text verbatim and
  string-verified it against the PDF.
- **Preventive Rule**: Before selecting work by "where is coverage thin",
  enumerate the source taxonomy from the **source**, join the corpus to it,
  and look at the rows with zero count. Balance measured only over present
  keys is a statement about the present keys. Re-check whenever the selection
  basis of the previous round has been "exhausted" — that is the signal that
  the measured axes have converged and an unmeasured one is next.
- **Similar Situations**: Test suites with even coverage across the modules
  that have tests; a content calendar balanced across the channels already in
  it; an on-call rotation fair across the people already on it; a feature
  matrix balanced across the platforms the product already supports.

### LL-0113 — The longest option is the answer: a batch tell that no single-item review can see

- **Root Cause**: Across 44 freshly drafted multiple-choice items, the keyed
  answer was the longest option in 31 — 6 of 6 in one file. Every item passed
  a per-item review; the drafters wrote the correct answer with the most care
  and therefore the most words. A prior round had the same defect class with
  answer *letters* and "fixed" it by imposing a cycle that was equally gameable.
- **Why It Happened**: The property is a statistic over the batch, invisible
  inside any one item, and the natural drafting habit (explain the right
  answer fully, dash off the wrong ones) produces it by default.
- **Solution**: Measured the key's length *rank* (1 = longest) across the
  batch; set per-file ceilings; fixed by tightening keys and giving distractors
  genuine clinical detail — never by padding, and never by making
  "second-longest" the new tell. Post-fix ranks 7/13/11/13. The validator now
  prints the rank distribution and warns above 50%.
- **Preventive Rule**: For any generated set where a learner or attacker sees
  many items, compute batch-level statistics of the *answer* — position,
  length rank, presence of numbers or named entities, pattern of
  alternation — before review, and assert an even spread. Remove the signal
  (vary the rank), do not relocate it (a fixed cycle, an "avoid A" rule, a
  "never longest" rule are all the same defect moved).
- **Similar Situations**: Generated test fixtures where the valid case is
  always the first; synthetic training data where the positive class has
  longer text; CAPTCHA or quiz generators; A/B variants where the treatment is
  always listed second; security-question banks; any LLM-generated option set.

### LL-0114 — Read generated claims with their context removed; in-context reviewers cannot see context dependence

- **Root Cause**: 573 clinical claims, each written beside its parent question
  and each destined to be retrieved alone by a tutor. Five reviewers reading
  full items found none of the 29 context-dependent claims; one pass reading
  only the claims, stems deliberately hidden, found all 29 — including one that
  widened a drug-specific warning to "a blood thinner" and one that told a
  student to delay a first-line action until a later step.
- **Why It Happened**: A claim that depends on its stem reads *correctly* next
  to its stem. The reviewer's context supplies exactly the qualifier the claim
  omitted, so the omission is invisible to anyone who has the context. Only a
  reader without the context experiences the defect.
- **Solution**: Extracted every claim to a stem-free file and gave it to a
  separate agent with an explicit "do not open the source items" instruction.
  Highest-yield audit per token in the round.
- **Preventive Rule**: When an artifact will be consumed detached from the
  context it was authored in — retrieved snippets, error messages, log lines,
  API field descriptions, alert text, commit subjects — review it **in the
  form it will be consumed**, with the authoring context physically removed,
  by a reviewer who has not seen that context. In-context review is necessary
  and insufficient; it cannot detect context dependence by construction.
- **Similar Situations**: Docstrings read in an IDE tooltip; alert messages
  read at 3 a.m. without the runbook; commit subjects read in `git log
  --oneline`; search-result snippets; i18n strings reviewed only in their
  source screen; error strings that say "the file" when the user sees no file.

### LL-0115 — Resume the killed worker; do not redraft

- **Root Cause**: 16 parallel agents (8 drafters, later 8 fixers) were killed by
  a session usage limit, twice in one session. Because every agent rewrote its
  whole output file after every two items, 66 of 100 items were on disk at the
  kill; because each agent's transcript persisted, a one-line "you were killed;
  resume" message restored each with full context, and the round cost one
  extra prompt per agent rather than a restart.
- **Why It Happened**: Session limits are external and unannounced; the design
  choice that made them cheap was made before they hit.
- **Solution**: Incremental whole-file writes from the start; resume by
  addressing the original agent id rather than spawning fresh; verify the
  on-disk state with the mechanical validator before resuming, because an
  agent killed *before* its first write leaves the file untouched and one
  killed mid-write can leave a partial.
- **Preventive Rule**: Any long-running generator writes its output
  incrementally to a stable path from the first unit of work, and the
  orchestrator treats "killed" as "resume from disk + transcript", never as
  "restart". Check the artifact's state before resuming; do not trust the
  agent's last message about it.
- **Similar Situations**: Batch ETL jobs without checkpoints; long test-suite
  runs with no per-test result file; migrations that commit at the end; any
  agent swarm under a token or time budget.

### LL-0116 — A fix that changes a predicate's anchor must be applied to every predicate that shares its meaning

- **Root Cause**: A retention module had three predicates that each meant
  "since the learner was last active": the quiet clock, its dedupe window,
  and a day2-suppression check. A prior fix (LL-0111) moved the first two
  from "latest session created" to "last answer" after measuring that a
  resume writes into an OLD session row. The third kept session identity as
  its bound, so a prompt sent before a resume silenced the day2 of the quiet
  streak that began after it. Found by diffing a live cron run against its
  prediction: one student due day2 received nothing.
- **Why It Happened**: The earlier fix was scoped to the predicates the
  measurement had touched; the third shared the concept but not the code
  path, and its docstring asserted a bound ("re-arms on a new session")
  that the resume finding had already falsified.
- **Solution**: When a finding changes what an anchor means, grep the module
  for every predicate built on the same concept and make them agree on one
  anchor, not just the ones the incident exercised. Also: record a cron
  prediction as the FULL expected send list, not only the sends that
  changed — "no other" written from a delta reads as a claim about the
  whole run and wastes the diff.

### LL-0117 — A killed worker survives if it edits through a script, not through per-item reads

- **Root Cause**: Eight parallel fix agents were editing 100 generated items when a
  session limit killed all of them. The seven that loaded the file, patched it with
  a script and dumped it back had their work on disk and resumed by verifying what
  had landed. The one that read items one at a time to edit them in place had spent
  its whole budget on reading and landed nothing, so it restarted from zero.
- **Why It Happened**: Per-item reading scales its token cost with the size of the
  data, while a script's cost is constant — so the read-based worker was always going
  to run out first, and its progress lived only in its context rather than on disk.
- **Solution**: Any agent editing structured data at scale must go through a script
  that reads, transforms and writes the file, and must write after each batch. Say so
  in the prompt. On resume, tell the agent whether its file changed and have it verify
  what landed before doing anything — never let it redo landed work, and never let a
  coordinator assume a kill means no progress. Corollary for the coordinator: commit
  each worker's output as it reports, so a later kill cannot cost more than one batch.

### LL-0118 — When an ordered item has an arguable pair, suspect a bundled step before arguing the domain

- **Root Cause**: A published exam item sequenced an emergency response and ranked a
  supportive measure ahead of the only definitive treatment. The argument looked like a
  clinical-guideline dispute. It was not: one option had fused two actions — an
  assessment that legitimately comes first with an intervention that should come later —
  so BOTH orderings were defensible depending on which half of the option the reader
  weighted, and an all-or-nothing item punished whichever the candidate chose.
- **Why It Happened**: Bundled steps read naturally as prose ("assess X and do Y"), so
  they survive review; the defect only shows when the step is ranked against another.
  A second published item on the same topic keyed the opposite order, and neither
  review caught the contradiction because each item was reviewed alone.
- **Solution**: One step = one action, enforced at authoring time. When two adjacent
  steps look swappable, split the bundled option before debating the domain — the
  bundle is usually the whole defect. Fix by RESTRUCTURING (remove the contested
  element from the ranking, add a forcing dependency between every adjacent pair) rather
  than re-keying, which leaves the ambiguity in place. And check sibling items on the
  same topic for the opposite key: a contradiction between two items is invisible to
  any review that looks at one item at a time.

### LL-0119 — A deliberately non-fatal side effect needs a reconciliation count, because by design nothing ever fails

- **Root Cause**: Publishing a reviewed item writes it to the database and then
  indexes its claims into a vector store so a retrieval feature can serve them. The
  indexing call is wrapped in a catch-and-log on purpose: an index outage must not
  fail a reviewer's action. One item published through the UI had its nine claims
  silently not indexed. The write succeeded, the reviewer saw success, the logs held
  a stack trace nobody was reading, and the retrieval feature simply never received
  that item. It surfaced only because a later bulk run counted indexed points against
  published claims and came up nine short.
- **Why It Happened**: The swallow is correct — the alternative, failing the
  reviewer's request because a downstream service blinked, is worse. But "this
  failure must not be fatal" was implemented without its necessary other half: some
  way to notice it happened. A best-effort side effect with no reconciliation is
  indistinguishable from one that always succeeds, so the gap can only widen.
- **Solution**: Every deliberately-swallowed side effect needs a cheap invariant that
  can be checked out of band — here, "count of indexed points == count of published
  claims", which is two queries and catches the whole class. Run it after any batch
  that triggers the side effect, and make it part of the operation's definition of
  done rather than a thing someone remembers. If the reconciliation is expensive
  enough that you would not run it routinely, the swallow is probably wrong and the
  work belongs in a retry queue instead.
- **Preventive Rule**: When you write `except Exception: log(...)` around a side
  effect, write the reconciliation check in the same change. A swallow without one is
  a silent data-loss path.
- **Similar Situations**: Any fire-and-forget write — search indexing, cache
  invalidation, webhook delivery, analytics events, thumbnail generation.

### LL-0120 — A batch-level constraint handed to workers who each hold one instance makes them all correct in the same direction

- **Root Cause**: A prior round had produced a batch defect: across nine items of one
  type, a particular reassuring answer was never the correct one, so the answer was
  guessable without reading the item. The lesson was recorded and fed to the next
  round's brief. That round split the work across ten parallel workers, and five of
  them held exactly one item of that type each. Every one of the five read the lesson
  and made the reassuring answer correct in its own item. Four of five ended up keyed
  the same way — the identical defect, inverted, and nobody could see it: each worker
  held one instance and the property only exists across the set.
- **Why It Happened**: The constraint is a property of the aggregate, but it was
  distributed as guidance to agents who could each only observe their own item. Every
  worker behaved correctly and the aggregate came out wrong. Rational agents given the
  same rule and the same blindness converge — that is the expected outcome, not bad luck.
- **Solution**: Any constraint that only exists across a batch must be *assigned*, not
  advised — the coordinator computes the intended distribution up front and hands each
  worker its share as a hard requirement. The same round did exactly this for another
  batch property (which answer position is correct) by pre-generating a balanced,
  non-periodic sequence and giving each worker its slice; that property came out
  perfect while the advised one did not, in the same run, which is about as clean a
  comparison as you get. Then verify the aggregate centrally afterwards, because the
  assignment can still be misapplied.
- **Preventive Rule**: If you cannot state a rule as "your share is X", the workers
  cannot satisfy it. Compute it centrally or check it centrally — preferably both.
- **Similar Situations**: Sharded test-data generation, load distribution across
  workers, any fan-out that must satisfy a global quota, ratio, or balance.

### LL-0121 — A batch property exists at several scales, and fixing it at one can create it at another

- **Root Cause**: After finding that four of five items across a batch keyed the same
  reassuring answer, the coordinator had two of them re-keyed. The batch-level ratio
  came out right. But one of the re-keyed items belonged to a worker whose ten items
  were now, as a set, uniformly keyed the other way — a defect at the per-worker scale
  that had not existed before the fix, and that a later blind audit found and reported.
- **Why It Happened**: The fix was aimed at the scale the measurement had used. The
  same property (is the answer predictable without reading the item?) is real at the
  file scale, the worker scale and the batch scale, and moving an item changes all
  three at once. Only one was checked.
- **Solution**: After correcting an aggregate property, re-measure it at every scale a
  consumer could exploit, not just the one that produced the finding. Cheap to do —
  the same query grouped differently.
- **Preventive Rule**: State which scale a batch-level metric is measured at, and
  check the others after any fix that moves items between groups.
- **Similar Situations**: Rebalancing shards, quota redistribution, dataset splits
  where a class balance holds globally but breaks per fold.

### LL-0122 — Prose fields drift out of agreement with the validated structure beside them

- **Root Cause**: Generated records carried both a validated structure (discrete
  claims, each requiring a citation, mechanically checked) and free-text explanatory
  fields with no schema. 37 of 100 records asserted a fact in the free-text fields
  that appeared in no claim, and therefore carried no citation and was never checked
  by anything. Three of those assertions contradicted the record's own cited claim —
  one stated a diagnostic threshold of 15% where the record's cited claim said 10%,
  another wrote a specific patient's value as if it were the general criterion, and a
  third legitimised an answer that a different, already-published record scores as
  wrong.
- **Why It Happened**: Validation attaches to structure. The prose fields existed to
  carry explanation, so nothing enforced that they agree with the structured claims
  next to them, and a reader checking the record sees prose that sounds like the
  record and moves on. The retrieval layer only indexes the structured claims, so the
  prose is also invisible downstream — it is checked by neither the machine nor the
  consumer.
- **Solution**: Treat an unvalidated field sitting beside a validated one as a place
  where facts hide. Either bring load-bearing assertions into the structured form
  (where the citation requirement applies), or scope the prose explicitly to
  restating what the structure already says. At minimum, measure the gap: count
  records whose prose names an entity that appears in no structured claim.
- **Preventive Rule**: If two fields can state the same fact and only one is
  validated, they will eventually disagree. Decide which is authoritative and make
  the other derive from it or defer to it.
- **Similar Situations**: A description field next to structured attributes, a
  README next to a config schema, docstrings against type signatures, denormalized
  summary columns.

### LL-0123 — A fabricated citation can have every component real except the title

- **Root Cause**: Generated content was required to cite only sources it was
  confident existed, and was explicitly banned from inventing page numbers, DOIs or
  URLs — a rule that held. It still produced six citations pairing a genuine,
  well-known organization with a document title the model had constructed rather
  than recalled. These pass every check a human applies at a glance: the organization
  is real, it does publish on that topic, the title is plausible. Two further
  instances were real regulations described in paraphrase rather than cited. The
  producing agent self-reported five; a reviewer reading only the citation list found
  eight.
- **Why It Happened**: The anti-fabrication rule was written against the parts that
  look obviously invented — locators, identifiers, links. A title is prose, so it was
  generated like prose, and the plausibility that makes a good title is exactly what
  makes a fabricated one undetectable.
- **Solution**: Audit citations as a list, separately from the content they support,
  and classify each as (a) a document you are confident exists under that exact title,
  (b) a real body with a constructed title, or (c) unidentifiable. Class (b) is the
  one that survives ordinary review. When a title cannot be confirmed, DELETE it and
  re-point the claim at a source that can be — never substitute a better-sounding
  guess — and check whether any claim was resting on it alone.
- **Preventive Rule**: "Don't invent identifiers" is not the same instruction as
  "don't invent titles". Say both. And never let a claim's only support be a citation
  no one has confirmed.
- **Similar Situations**: Bibliographies, standards references, legal and regulatory
  citations, links to internal documents in generated runbooks.

### LL-0124 — A worker must run the project's own gate before it reports, or the coordinator becomes the gate

- **Root Cause**: Ten parallel workers produced structured records against a project
  validator that catches, among other things, a record citing a reference id absent
  from its own bibliography. Four of the ten shipped that exact defect — 32 instances
  — and reported success. The coordinator ran the validator afterwards and sent every
  one of them back. Each fixed its own defects unprompted, in minutes, because the
  tool told them precisely what was wrong.
- **Why It Happened**: The brief described the validator as the round's quality gate
  but never said when to run it, so workers treated it as the coordinator's step.
  Nothing was wrong with the tool or the workers; the sequencing was simply unstated,
  and every worker guessed the same way.
- **Solution**: Make running the gate part of the worker's definition of done, stated
  in the prompt as a step before the final report, with the expected output ("0
  errors"). The cost is one command per worker; the alternative is a full round trip
  per worker plus a coordinator that has become a bottleneck for mechanically
  detectable problems.
- **Preventive Rule**: Any check a worker *can* run, it *must* run before reporting.
  Reserve the coordinator's run for confirming the aggregate.
- **Similar Situations**: Linters and type checks before opening a PR, schema
  validation before submitting generated data, pre-commit hooks, CI as a backstop
  rather than a first line.

### LL-0125 — Review the field the consumer actually reads, not the one that looks authoritative

- **Root Cause**: Records carried two renderings of the same fact: a formal, precise
  `statement` and a plain-language `simplified` restatement. Downstream, only the
  plain-language one was embedded and served to users — the formal one was stored and
  never retrieved. Every review process read whichever was convenient, and the
  simplification step had no stand-alone check at all. In one audited batch, **17 of 30
  defects existed only in the served field**: the formal text was correct and the
  simplification introduced the error. Always the same move — a dropped unit, qualifier
  or noun. "35 to 45 mmHg" became "about 35 to 45". "An oral opioid depresses
  ventilation" became "a pain pill slows breathing", which is false, because the broader
  noun includes drugs that do not. A sampling query showed the same defect class already
  present in the long-published corpus.
- **Why It Happened**: The precise field looks like the source of truth, so reviewers
  read it and assumed the derived field was a faithful restatement. Simplification is
  treated as formatting rather than as a transformation that can change truth value.
  Nothing in the pipeline asserted that the two renderings still say the same thing, and
  the field that was actually shipped was the one nobody was accountable for.
- **Solution**: Establish which field the consumer receives, from the code that reads it,
  and point review at that field specifically. Where both renderings exist, treat the
  derived one as unreviewed content, not as a formatting variant. Add a mechanical check
  for the cheap half of the class: a derived text that retains a numeric range whose
  source text carried a unit. Beware of over-detecting — a first, loose query flagged
  five times as many candidates and was mostly wrong, because dropping a unit is often
  correct plain-language rewriting ("82/50 mmHg" → "that blood pressure is low"). The
  defect is narrower: **keep the number, drop the unit**, or **substitute a broader noun
  that makes the statement false**.
- **Preventive Rule**: Find out which representation is actually served, and review that
  one. A derived or simplified rendering is new content, not formatting.
- **Similar Situations**: Summary/detail field pairs, translated or localised strings,
  plain-language or reading-level variants, alt text, API response shapes that flatten a
  richer internal model, notification previews truncated from a full message, LLM-generated
  abstracts stored beside their source.

### LL-0126 — Assigning a distribution centrally is not enough; the checker has to enumerate which distributions exist

- **Root Cause**: A prior round failed because a *batch-level rule* was handed to many
  parallel workers who each held one instance of the affected type. Each applied the rule
  independently and they converged on the same "correction", producing exactly the pattern
  the rule was meant to prevent. The fix — assign the intended distribution centrally, per
  instance, instead of describing it — worked: every centrally assigned distribution landed
  exactly as specified. **But only the distributions that previous rounds had been burned by
  were on the list.** Two structurally identical properties nobody had been burned by yet
  were not assigned, and came out fully degenerate: every instance of one type keyed the same
  two slot positions, and every instance of another keyed the same two. Both passed the
  automated checker at zero errors, because it validated the containers (pool sizes,
  parity between options and explanations) and never looked at *which* slots were selected.
- **Why It Happened**: The remedy was applied as a list of known cases rather than as a
  property of the problem. "Assign batch distributions centrally" is only actionable if
  something enumerates what the batch-level distributions *are*; left to memory, the list
  is a record of past incidents, not a survey of current exposure.
- **Solution**: Derive the list mechanically instead of recalling it. For every field a
  consumer could exploit positionally, have the checker report its distribution across the
  batch and fail or warn on degeneracy — identical selection signatures across instances of
  a type, or one value holding a majority. Then assign centrally against that generated list.
  When a real pattern is found, **remove the signal rather than relocating it**: an earlier
  round "fixed" a positional bias by imposing a strict rotation, which was equally exploitable.
- **Preventive Rule**: A remedy stored as a list of past incidents will always trail current
  exposure. Make the checker enumerate the category, and drive the remedy from its output.
- **Similar Situations**: Test fixtures that accidentally share a shape, generated sample or
  demo data, load-test traffic mixes, shuffled option ordering, randomised assignment in
  experiments, synthetic datasets for model training, anything where "looks varied" was
  asserted by a human rather than measured.

### LL-0127 — A second pass finds new defects only if it is run differently from the first

- **Root Cause**: A review step known to be high-yield was specified as "run it twice".
  The second pass did find substantially more — about 30% of the final findings, including
  several of the most serious — but the reviewer reported that the gain came from
  *changing how it read*: reversing the traversal order and running mechanical sweeps for
  specific defect shapes (dangling demonstratives, missing units). Simply re-reading in the
  same order surfaced very little.
- **Why It Happened**: Re-reading in the original order re-establishes the same context and
  the same expectations, so the reader re-derives the same conclusions. Attention adapts to
  sequence; the second look down the same path is not an independent sample.
- **Solution**: Specify what must differ on the repeat pass, not just that it repeats.
  Reverse or randomise the order. Strip or shuffle the grouping that supplies context, so
  each item is judged alone. Add targeted mechanical sweeps for the defect shapes the first
  pass is structurally poor at noticing. Ask for the pass-2-only count as an explicit output
  — if it trends to zero across runs, the second pass has stopped being a different pass.
- **Preventive Rule**: "Do it again" is not a review method. State what changes on the
  second pass, and measure what it caught that the first did not.
- **Similar Situations**: Proofreading, code review of a large diff, manual QA scripts,
  reconciliation and audit sampling, red-team passes, any checklist run repeatedly by the
  same reviewer.

### LL-0128 — A data-derived literal inside a pattern-matching predicate will eventually contain a metacharacter

- **Root Cause**: A bulk content correction generated one guarded SQL statement per
  record so a re-run would be a no-op. The guard was
  `... and column not like '%<new value>%'`. The new value was derived from the data
  itself — a unit of measurement appended to a numeric range. For one record that unit
  was **`%`**, so the guard rendered as `not like '%5.7 to 6.4%%'`; because `%` is LIKE's
  wildcard, the pattern reduced to "contains 5.7 to 6.4", which was already true. The
  guard excluded the row and that single correction silently did not apply. **The other
  47 statements, whose units were ordinary strings, worked perfectly.**
- **Why It Happened**: The literal was interpolated into a *pattern* predicate rather
  than a *string* predicate, and its alphabet overlapped the pattern language's
  metacharacters. Nothing in the generator knew the difference between "text to find" and
  "pattern to match". Because only one value in fifty collided, every smoke test and every
  eyeball pass over the generated SQL looked correct — the failure is invisible in the
  aggregate and shows up as a single unexplained record.
- **Solution**: Use a predicate with no pattern semantics for substring tests —
  `strpos(col, lit) > 0` / `= 0` in Postgres, `instr` / `position` / `contains`
  elsewhere. It needs no escaping and cannot be subverted by the literal's contents. If a
  pattern predicate is genuinely required, escape the metacharacters and declare the
  escape explicitly (`LIKE ... ESCAPE '\'`), and unit-test with a literal that contains
  one. More generally: verify the *effect* of a generated batch, not just that it ran —
  here a cold rebuild from the generated script, diffed against the expected state, is
  what surfaced it.
- **Preventive Rule**: Before interpolating a literal into any pattern-matching
  construct, ask whether the literal's own character set overlaps that language's
  metacharacters. If the literal is derived from data rather than written by hand, assume
  it eventually will, and choose a non-pattern predicate instead.
- **Similar Situations**: SQL `LIKE`/`ILIKE`/`SIMILAR TO`, regexes assembled from user or
  data input, shell and filesystem globs, `.gitignore` and rsync filters, Lucene and
  Elasticsearch query strings, LDAP filters, ORM `contains`/`startswith` helpers that
  compile to `LIKE`, and any "search for this exact string" feature built on a matcher
  that was designed for patterns.

<!--
Template for new entries — copy this block:

### LL-NNNN — Short, specific title

- **Root Cause**:
- **Why It Happened**:
- **Solution**:
- **Preventive Rule**:
- **Similar Situations**:
-->

## 2026-08-25 — Ubuntu 26.04 ships sudo-rs; sudoers keywords are case-sensitive

**Bug/symptom:** `visudo` rejected a hand-typed sudoers drop-in with
"invalid sudoers file" on a fresh Ubuntu 26.04 server.

**Root cause:** two stacked issues. (1) Ubuntu 26.04 defaults `sudo`/`visudo`
to sudo-rs (the Rust rewrite), whose parser errors are blunt and whose
`visudo` supports fewer flags (no `--file=` long form with `~` expansion).
(2) The actual failure was the rule being retyped by hand in lowercase —
`nopasswd:all` — and sudoers keywords (`ALL`, `NOPASSWD`) are case-sensitive
in every implementation.

**Fix:** validate candidate files with `visudo -c -f <file>` *before*
installing into `/etc/sudoers.d/`, and paste commands rather than retyping
them. Also: when driving a remote host from a Mac terminal, wrap
server-side commands in `ssh -t host "..."` — a bare command block runs on
the Mac (symptom there: `install: unknown group root`, since macOS uses
`wheel`).

### LL-0129 — Under pipefail, `producer | grep -q` turns an early match into a pipeline failure on Linux

- **Root Cause**: `grep -q` exits the instant it matches, closing the pipe while the
  producer is still writing. The producer's next `write()` gets EPIPE; GNU tools die of
  SIGPIPE (exit 141), and with `set -o pipefail` that becomes the pipeline's status — so
  the `&& echo true` arm never runs precisely *because* the pattern was found. macOS's
  BSD tools usually complete their writes before the reader exits, so the same code is
  green on a Mac and deterministically red (or worse, silently wrong) on Linux.
- **Why It Happened**: The stack-updates suite (460 assertions, "deliberately
  dependency-free so it runs unchanged on the Linux home server") was developed and run
  exclusively on macOS. The idiom `$(... | grep -q X && echo true || echo false)` reads
  as obviously correct, and nothing exercises the race until the producer's output is
  large enough and the match early enough — first observed only when the suite moved to
  the server (test-common.sh failed 5/5 there, 0/many on the Mac).
- **Solution**: Replace piped `grep -q` with a full-consuming `grep PATTERN >/dev/null`
  — same match semantics and exit status, but it reads its whole input, so the producer
  never sees EPIPE. The dangerous variant in *production* code was worse than a test
  flake: `if docker logs ... | grep -qiE 'decrypt'; then` would have *suppressed a true
  credential-failure detection* on Linux, since a real early match kills the producer
  and the if-condition reads false.
- **Preventive Rule**: Under `set -o pipefail`, never pipe a potentially large producer
  into a consumer that can exit before EOF (`grep -q`, `head`, `read`) when the
  pipeline's status carries meaning. Either let the consumer drain its input
  (`grep >/dev/null`) or capture first and match on the variable. Tiny single-write
  producers (`printf` of a short string) cannot race and are fine.
- **Similar Situations**: `cmd | head -1` in `$(...)` under pipefail; `curl | jq -e
  'first(...)'`; log-scanning `if` conditions; any CI script developed on macOS and
  promoted to a Linux runner — BSD vs GNU buffering differences hide exactly this class
  of bug until the platform switch.
- **Recurrence (2026-10-18, same repo, production this time)**: a new Home Assistant
  step in `backup.sh` checked its config archive with `tar tzf | grep -q
  '^\./\.storage/auth$'`. The match is entry 18 of 57, so GNU tar died of SIGPIPE
  on every run and a good archive counted as failed. The nightly backup aborted
  before restic, so that night had no snapshot. The same function also guards
  Home Assistant updates, so every one-tap update would have refused to run. The
  hermetic test passed for two reasons. Its fake archive had 3 entries, too few
  for grep to exit while tar was still writing. And the Mac's bsdtar exits 0 on
  a broken pipe anyway. Fix: stack-updates `5b68b06` (`grep >/dev/null`), with a
  regression test whose listing runs ~400KB past the match. That test fails
  against the old code only on the server. So a written lesson in the very repo
  that caused it did not stop the next new function from repeating it. What
  would catch it is a check, not prose: a suite lint that flags
  `| grep -q` after any producer that isn't a short `printf`/`echo`, with test
  fixtures sized like real data, run on the Linux host.

### LL-0130 — "Only the config changes when we move hosts" holds only for tools that touch the resource through a remotable API

- **Root Cause**: The stack-updates harness's `config.env` promised to be "the only file
  that changes when moving to the home server". The promise implicitly assumed every
  operation the harness performs could be re-pointed by configuration. Its docker calls
  could (`DOCKER_HOST=ssh://host` remotes the API socket), but its backup (`cp -a`),
  restore (`mv`/`cp`), compose-file rewrite (`sed -i`), `.env` reads, and sqlite reads
  are host-filesystem operations against the stack directories — no environment variable
  relocates those. The tool was filesystem-coupled, so the tool had to move with the
  filesystem.
- **Why It Happened**: The claim was written when both the harness and the stacks lived
  on one machine, where "API access" and "filesystem access" are indistinguishable. The
  coupling only becomes visible when the resource moves behind a network boundary.
- **Solution**: Run the harness ON the host that owns the filesystem (server-resident
  checkout, deployed by `git push` to a `receive.denyCurrentBranch=updateInstead`
  remote; server cron runs the checks). The old machine keeps a thin reporting shim
  (fetch results over SSH, notify locally, dead-man's-switch staleness alarm). One
  tracked config file still serves both hosts by branching paths on `uname -s` — the
  achievable form of the original promise turned out to be "zero files change", but only
  after conceding *where the code runs*.
- **Preventive Rule**: Before promising a tool is portable-by-configuration, enumerate
  its side effects and classify each as API-mediated (remotable) or filesystem/process-
  local (not). One non-remotable side effect means the tool relocates with the resource;
  add a host guard so running it from the wrong machine refuses loudly instead of
  half-working (probes answering over a tunnel while filesystem calls hit stale local
  copies is worse than an error).
- **Similar Situations**: Backup scripts pointed at bind-mount directories; anything
  mixing `kubectl`/API calls with local volume paths; DB admin scripts that pair a
  remote connection string with local dump files; monitoring that health-checks a
  tunneled port and concludes the *local* service is up.

### LL-0131 — Tailscale serve proxies as operator but serving a filesystem path needs root; on a no-sudo host, front static files with a localhost container

- **Root Cause**: `tailscale serve --set-path=<dir>` makes tailscaled (a root daemon)
  read the files itself, so it demands root or sudo-capable operator; proxy targets
  (`--set-path=<path> http://127.0.0.1:<port>`) only need the operator grant. On a host
  where passwordless sudo is deliberately revoked, the file-serving form is simply
  unavailable, and the error only appears at setup time.
- **Why It Happened**: Every prior serve mount on the host was a proxy (n8n, qdrant), so
  the operator grant looked sufficient for "serve anything over the tailnet". The
  file-vs-proxy privilege split isn't visible until the first filesystem target.
- **Solution**: Keep the files under the unprivileged user, serve them with a minimal
  `nginx:alpine` container bound to `127.0.0.1` (`restart: unless-stopped`, so it
  survives reboots without root — the user is already in the docker group), and mount it
  via `tailscale serve --set-path=/app http://127.0.0.1:<port>/app` as operator. Bonus of
  path-mounting on the same HTTPS origin that already proxies the backing API: the
  static page's API calls become same-origin, so no CORS configuration anywhere. Pair it
  with a hostname switch in the frontend (`localhost` → dev API base, anything else →
  relative same-origin path) and one copy of the files serves both dev and tailnet.
- **Preventive Rule**: On a locked-down host, treat `tailscale serve` as proxy-only.
  Anything that must come off disk gets a localhost-bound server owned by the
  unprivileged user, then a proxy mount. Check privilege requirements of a root daemon's
  convenience features before designing around them.
- **Similar Situations**: systemd system units vs user units without lingering enabled;
  "just serve this folder" features of any root-owned daemon (Caddy admin API, system
  nginx config) on a no-sudo box; static frontend + API CORS pain that path-based
  same-origin mounting dissolves.

### LL-0132 — Hosted integrations can rewrite content at storage time; verify the stored artifact, not what you submitted

- **Root Cause**: The Gmail MCP connector's `create_draft`/`update_draft` pass the body
  through a server-side sanitizer that rewrites every URL — in the plaintext AND HTML
  parts alike — into a `https://www.google.com/url?q=<original>&ust=<expiring
  timestamp>` redirect (one rewrite even downgraded `https://` to `http://`). The
  stored draft, i.e. exactly what would go out on send, differed from the submitted
  content, and outreach email carrying Google tracking-redirects reads as spam.
- **Why It Happened**: A draft API was assumed to store content verbatim; nothing in
  the tool's contract said otherwise, and the damage was only visible because the user
  happened to open the draft in Gmail before sending. Every workaround (bare domain in
  plaintext, explicit `<a href>` anchors in an authored HTML body) was also rewritten —
  the wrapping is unconditional at the storage layer, so there was nothing to outsmart.
- **Solution**: Abandoned connector-created drafts for anything recipient-facing.
  Deliverables became copy-paste text (Gmail compose links a pasted URL cleanly on
  send) or direct sends through a provider API that stores verbatim (Resend, with
  click-tracking off). The wrapped drafts were moved to Trash immediately so a broken
  version could not be sent by accident.
- **Preventive Rule**: After writing content through any hosted integration, read the
  STORED artifact back and diff it against what was submitted — URLs especially —
  before it can reach a recipient. If the platform rewrites, route around it with a
  channel that stores verbatim; do not iterate against a sanitizer you cannot disable.
- **Similar Situations**: ESP click-tracking rewrites (Mailchimp, SendGrid) on
  transactional mail; Proofpoint/Safe Links URL-defense wrapping quoted back into
  replies; CMSes and rich-text editors "cleaning" pasted HTML; Slack/Teams link
  handling; any API whose read-back is assumed identical to the write.

### LL-0133 — One-time secrets in unstructured tool output can truncate against adjacent text; validate the token's shape before relaying it

- **Root Cause**: A create-API-key tool returned the secret run together with its own
  boilerplate — `Token: re_…iUEkdUAs5IMPORTANT: The token above is only shown once` —
  with no delimiter. Relaying the key, the final character was mis-read as the first
  letter of "IMPORTANT", and the truncated key produced an SMTP `535 Authentication
  credentials invalid` that looked exactly like a wrong-credential or wrong-port
  problem.
- **Why It Happened**: The output concatenated fields without a separator; the token
  is shown exactly once, so there was no authoritative source to re-read; and both
  candidate boundaries produced plausible-looking keys, so the wrong guess wasn't
  visibly wrong.
- **Solution**: The provider's key format is deterministic (Resend: `re_` + 8 chars +
  `_` + 24 chars). Counting characters against that shape located the missing final
  character; the corrected key authenticated immediately. Subsequent one-time-secret
  relays were boundary-checked against the known format before handover.
- **Preventive Rule**: Before relaying a shown-once secret out of unstructured tool
  output, validate it against the provider's published token shape (prefix, length,
  charset) and find field boundaries by format, not by eye. If the shape is unknown,
  prove the credential with a cheap authenticated call before delivering it — a failed
  guess costs a revoke-and-reissue cycle plus a misleading downstream auth error.
- **Similar Situations**: terminal line-wrap splitting a pasted key; tokens embedded in
  JSON error strings or log lines next to punctuation; OTPs quoted mid-sentence;
  base64 blobs abutting prose; any 535/401 immediately after manually transporting a
  credential — check transport fidelity before debugging the auth system.

### LL-0134 — Small local LLMs drop format instructions buried before long content; enforce output shape with a schema, not prose

- **Root Cause**: A 3B local model (llama3.2:3b via Ollama) was asked to return
  `{"verdict": ..., "findings": [...]}` for a nightly log-triage job, with the
  instruction placed at the top of the prompt followed by ~150 collapsed log lines.
  On the first real run the logs contained JSON-shaped UFW firewall-block entries;
  the model echoed one of those back as its "JSON answer" instead of the verdict.
  Ollama's bare `format: "json"` guaranteed *valid* JSON, not the *right* JSON.
- **Why It Happened**: The prompt had worked in short synthetic tests. At real
  content length, instructions stated once before thousands of tokens of pastable
  look-alike material lose the attention contest in small models — and the content
  itself offered a lazy completion (log lines that already look like JSON). The
  format-vs-schema distinction was invisible until real data exercised it.
- **Solution**: Two changes, both required: (1) passed a full JSON Schema in
  Ollama's `format` field (object with a `verdict` enum and bounded `findings`
  array), which constrains decoding so off-schema output is impossible; (2) moved
  the task instructions AFTER the content ("--- end of logs --- Now give your
  verdict..."), where small models actually attend, and tightened the content cap.
  Re-run on the same real logs produced a correct schema-conforming verdict.
- **Preventive Rule**: For any small-model pipeline that must emit structured
  output, enforce the shape mechanically (Ollama `format` JSON Schema / grammar /
  constrained decoding), never with prose alone — and place instructions after the
  content when the content dwarfs them. Test with real-scale, adversarially
  ordinary data (real logs, real emails) before trusting a prompt proven only on
  short synthetic cases; keep a validation-and-fallback branch anyway, so a
  malformed answer degrades to a labeled error rather than a silent wrong action.
- **Similar Situations**: classification prompts where the text being classified
  contains examples of the label vocabulary; summarizers fed documents that quote
  other summaries; extraction over HTML/JSON-bearing pages; any "reply only
  with X" prompt whose payload contains X-shaped strings; instruction-at-top
  prompts that regress when context length grows.

### LL-0135 — Similarity dedup on templated content must embed the discriminating field, and findings must be joined against the coverage plan

- **Root Cause**: An embedding-based near-duplicate scan of a 2,135-question
  NCLEX bank compared question STEMS only. Prioritization-style questions use a
  deliberately templated stem ("place the clients in the order the nurse should
  assess them") with all clinical content in the options field — so the scan's
  headline finding, a "1.000 identical" pair, was two legitimately different
  questions, and 412 flagged pairs were mostly template echoes. Separately, the
  scan ranked pairs with no reference to the test-plan blueprint each question
  was generated against, so "delete the duplicate" would have been wrong even
  for true positives whose twin covered a different blueprint slot.
- **Why It Happened**: The stem looked like "the question" and was the obvious
  single text column to embed; short synthetic checks can't expose a bias that
  only appears where a content family shares boilerplate. And dedup was framed
  as a text problem when it was a coverage problem: the bank exists to satisfy
  a blueprint, so duplication is only meaningful relative to slot assignments.
  The flaw surfaced because the user asked "have you checked the test plan?" —
  not because the pipeline caught it.
- **Solution**: Re-ran the scan embedding stem + options (the discriminating
  field), which collapsed 412 flagged pairs to 101 real ones; joined every pair
  against its `content_example_id` and split the report into same-slot pairs
  (true redundancy — retiring one costs no coverage) and cross-slot pairs
  (coverage defects — one of the pair must be REVISED to address its assigned
  slot; deletion would leave a hole). Read-only throughout; the report tells
  the human which action class each pair belongs to.
- **Preventive Rule**: Before running similarity dedup, ask which field
  actually discriminates instances within each content family, and embed that —
  a shared template inflates similarity of everything built on it. And never
  report duplicates as deletion candidates in a corpus that exists to satisfy a
  coverage plan: join every finding against the plan first, because the same
  similarity score means "redundant" in one slot and "miscovered" across two.
- **Similar Situations**: dedup over form letters, contracts on one boilerplate,
  or scaffolded code files where only a config block differs; log dedup where
  the message template matches but parameters differ; test-suite dedup that
  ignores which requirement each test traces to; any "delete the duplicate"
  recommendation over items that carry per-item obligations (blueprint slots,
  legal clauses, compliance controls).

### LL-0136 — RAM training failures can be module×slot specific: cross-test brands per slot before blaming the stick, the slot, or the board

- **Root Cause**: An HP EliteDesk 800 G6 Mini refused to POST with a pair of
  OWC 32GB DDR4 SODIMMs in any two-stick or upper-slot configuration, while
  each OWC stick ran perfectly alone in the lower slot. The failing element was
  the *combination*: the OWC modules carry a barely-programmed SPD chip
  (Manufacturer 0x0000, corrupt part number), giving the BIOS junk calibration
  data, and the upper slot sits on a longer, less forgiving signal path. A
  properly-programmed dual-rank Corsair stick trained in the same upper slot on
  the first try.
- **Why It Happened**: Every early hypothesis was single-factor — dead stick,
  dead slot, stale training data, BIOS too old, or a hard 32GB platform cap
  (reinforced by SMBIOS type 16 reporting "Maximum Capacity: 32 GB"). Each
  single-factor test produced partial, seemingly contradictory evidence, and
  the SMBIOS field looked authoritative when it was actually junk: it kept
  reading 32 GB even while 48GB was installed and running.
- **Solution**: A cross-test matrix with a second brand settled it in one
  session: OWC-alone-lower ✓ (both sticks), Corsair-pair-both-slots ✓
  (dual-channel), OWC-lower + Corsair-upper = 48GB ✓, OWC pair ✗ even after a
  CMOS clear. That isolates "OWC module in upper slot" as the only failing
  factor, clears the board of every suspected defect, and exposed the SMBIOS
  capacity field as meaningless. Kept the working 48GB mixed config.
- **Preventive Rule**: When memory won't train, don't binary-search one
  variable — build a small brand×slot matrix (each stick alone per slot, a
  known-good second brand in the same slots, one mixed config) before
  concluding anything; a stick can be simultaneously "good" (works in slot A)
  and "unusable" (fails in slot B). Prefer modules with fully programmed SPDs
  from the platform's qualified-vendor list for compact/OEM machines, and never
  trust dmidecode/SMBIOS "Maximum Capacity" as evidence of a real limit —
  verify capacity claims empirically.
- **Similar Situations**: PCIe/NVMe devices that fail in one M.2 slot but work
  in another (lane/signal marginality); USB devices failing only through a
  specific port or hub; DP/HDMI cables that work at 1080p but not 4K on longer
  runs; any diagnosis where two individually-proven-good parts fail only in
  combination and single-factor testing keeps producing contradictions.

### LL-0137 — GRUB_GFXMODE cannot pin the Linux console resolution: KMS re-modesets to native; use a video= kernel parameter

- **Root Cause**: To make a 4K TV readable as a headless server's console, the
  console was configured with `GRUB_GFXMODE=1920x1080` plus
  `GRUB_GFXPAYLOAD_LINUX=keep`. This alone would have silently failed: those
  settings only govern the resolution GRUB itself hands over — as soon as the
  kernel's KMS driver (i915 here) initializes, it re-modesets the framebuffer
  to the display's native mode (3840×2160), reverting the console to tiny text.
- **Why It Happened**: The GRUB options read as if they control "the console
  resolution", and on pre-KMS systems they effectively did. The
  driver-overrides-bootloader behavior is invisible until first reboot, on
  exactly the kind of headless box where nobody is watching the console.
- **Solution**: Added `video=1920x1080@60` to `GRUB_CMDLINE_LINUX_DEFAULT` (via
  a drop-in at `/etc/default/grub.d/tv-console.cfg`, appending to the inherited
  value rather than overwriting it) alongside the GFXMODE lines, then
  `update-grub` and reboot. Verified with
  `/sys/class/graphics/fb0/virtual_size` → 1920,1080 and `video=` present in
  `/proc/cmdline`. Paired with console-setup's largest font (TerminusBold
  16x32, set non-interactively in `/etc/default/console-setup` + `setupcon`,
  which applies live with no reboot) for ~4× text size overall.
- **Preventive Rule**: To force a specific Linux console resolution on any KMS
  system, set it as a `video=` kernel parameter — GRUB_GFXMODE only covers the
  boot menu. Ship /etc/default/grub changes as grub.d drop-ins that append to
  `GRUB_CMDLINE_LINUX_DEFAULT`, and verify after reboot from the running kernel
  (`/proc/cmdline`, `fb0/virtual_size`) rather than trusting the config.
- **Similar Situations**: any bootloader-level setting silently superseded by a
  later init stage (BIOS fan curves vs OS fan control, initramfs network config
  vs netplan); console font resets because a change was made with `setupcon`
  only and never persisted to `/etc/default/console-setup`; framebuffer
  settings that behave differently once a GPU driver module loads late.

### LL-0138 — Swapping in a slower model changes the latency envelope: audit pipeline timeouts sized to the old model before switching

- **Root Cause**: After upgrading an n8n log-triage pipeline from llama3.2:3b to
  llama3.1:8b on a CPU-only server, the first production run failed with the
  pipeline's CLASSIFIER_ERROR fallback. The HTTP node calling Ollama had a
  5-minute timeout sized (implicitly) to the 3b model; the 8b prefills the
  ~6.6k-token log prompt at ~22 tok/s ≈ 5.5 minutes, so the request was cut off
  at exactly 5m0s — before generation of the verdict even began.
- **Why It Happened**: The model swap was validated with a short benchmark
  prompt (seconds), which measured generation speed but not the prefill time of
  the pipeline's real, log-heavy payload. Timeouts are invisible configuration:
  they encode an assumption about the old model's speed and fail only on the
  first realistic-size input. Five sibling workflows with small prompts worked
  fine, making the failure look model-specific rather than config-specific.
- **Solution**: Read the Ollama container log, which showed prompt-processing
  progress terminating at the exact timeout (`500 | 5m0s | POST /api/generate`,
  "cancel task"). Raised that one node's timeout to 15 minutes (a nightly batch
  job — latency is irrelevant), re-ran the real collector end-to-end: verdict
  arrived in ~8 minutes, schema-conforming. The fail-open error path (push a
  CLASSIFIER_ERROR notification instead of dying silently) worked as designed
  and is what made the failure immediately visible.
- **Preventive Rule**: When swapping a model in any pipeline, list every
  timeout between caller and model (HTTP node, gateway, client library) and
  re-derive them from the new model's speed on the pipeline's LARGEST real
  payload — benchmark prefill on a realistic prompt, not just generation on a
  toy one. Estimate: prompt_tokens ÷ prefill-tok/s + expected output ÷
  gen-tok/s, then set the timeout at ≥2× that. Always test the swap end-to-end
  with production-sized input before calling it done, and keep a fail-open
  error branch so a timeout surfaces as an alert, not silence.
- **Similar Situations**: moving an API call from a small to a large model tier
  (or a faster to a cheaper provider) behind unchanged client timeouts; DB
  query timeouts after adding data volume; CI step timeouts after adding tests;
  webhook/gateway timeout chains where the outermost layer (e.g. a 30s LB
  limit) silently caps a raised inner timeout; batch jobs that pass on synthetic
  input but time out on the first full-size production payload.

### LL-0139 — A green suite over fixtures proves your arithmetic, not your field names; verify names against the live schema

- **Root Cause**: A metrics function for an ops dashboard read
  `q.get("review_status")` from rows of a `questions` table whose review-stage
  column is actually named `current_stage`. `dict.get` returns `None` rather
  than raising, so every row bucketed as `"unknown"` and the function reported
  `published_total: 0` against a bank of 2135 published items — a plausible,
  quietly catastrophic number on a page whose entire value is being trustable
  without verification. Eight unit tests over fixtures passed throughout.
- **Why It Happened**: The fixtures were written from the same mistaken belief
  as the code, so they agreed with each other and with nothing else. The wrong
  name came from reading a migration's CHECK constraint, which listed the
  stage *values* (`'ai_generated' … 'published'`) — the values were right, the
  column holding them was not, and a constraint body does not name its column
  at the point you read it. Compounding it, the one real dataset on hand was a
  nightly learner-data export that deliberately excludes content tables, so
  the dataset used for every earlier validation *could not* have touched the
  table in question. The bug survived a spec, a plan, an implementation and a
  browser render; it was found only because the user asked for the numbers to
  be double-checked before proceeding.
- **Solution**: Queried `information_schema.columns` on the live database,
  found `current_stage`, fixed the reader. Then verified every metric on the
  page a *second* way — independent SQL aggregates against the same database —
  rather than re-running the same code and treating agreement as proof. Nine
  of nine matched after the fix. Also corrected the spec and plan documents,
  which still encoded `review_status` and would have reproduced the bug
  verbatim in the hands of the next implementer.
- **Preventive Rule**: For any code addressing a datastore by field name,
  verify the names against the live schema (`information_schema`, `\d`,
  `describe`, an OpenAPI doc) before trusting a green suite. A fixture is
  evidence about logic you wrote; it is never evidence about a system you did
  not. Treat `.get(key, default)` and its equivalents as *silencers*: they
  make "wrong key" indistinguishable from "legitimately absent", so anywhere
  the distinction matters, assert the key exists or fail loudly. And validate
  a computed figure against an independently derived one — a second query, a
  known-good total — not a second run of the same function.
- **Similar Situations**: third-party API response fields read with `.get`;
  JSON webhook payload keys; `os.environ.get("NAME", default)` where a typo
  silently yields the default; config/YAML keys; CSV header drift; any
  dict-based access without a schema; ORM-free SQL where a renamed column
  returns NULL rather than erroring; feature flags read by string name. Also
  any validation dataset that is a *filtered* extract — if the extract omits
  the entity under test, passing against it proves nothing about it.

### LL-0140 — A denominator drawn from a table that only holds processed rows reports 100% complete forever

- **Root Cause**: A coverage metric was about to be shipped as "NAS statements
  covered ÷ statements in table". The table (`nursing_activity_statements`)
  is populated only with the statements already worked on — 36 of them — so
  the ratio evaluates to 36/36 = **100%**, while roughly three quarters of the
  real source (a ~149-statement exam Test Plan) had never been touched. The
  number is arithmetically correct and semantically the opposite of the truth.
- **Why It Happened**: The denominator was chosen because it was *available*
  in the database, not because it represented the universe being measured. A
  table named for a domain concept reads like the authoritative set of that
  concept, when in fact it was a work queue that only ever gained rows as
  work completed. The true total existed only as an approximation in a prose
  memory file, with no master checklist anywhere in the repository — so there
  was no honest denominator to divide by at all.
- **Solution**: Reported coverage as an absolute **count** (36 covered), and
  exposed the ~149 total under a key explicitly naming it an estimate, with a
  test asserting that no percentage key exists for that metric. The
  possibility of the misleading ratio was removed rather than documented.
- **Preventive Rule**: Before computing any percentage, name the universe the
  denominator is supposed to represent and check the source actually contains
  it — including the rows that have *not* been processed. If a table gains
  rows only as work completes, it can never be the denominator of a
  completion metric. When no trustworthy total exists, publish the numerator
  alone: a bare count is honest, and a confident percentage over a wrong
  denominator is worse than no metric, because it terminates the enquiry.
- **Similar Situations**: "tests passing ÷ tests collected" when collection
  errors silently drop files; migration or backfill progress measured against
  a queue that is drained as it is processed; "documents indexed ÷ documents
  in index"; error rates over a log source that only retains handled errors;
  survey completion over respondents who reached the final page; coverage
  metrics over a manifest generated from the same scan being measured.

### LL-0141 — A model asked to compare two numbers will eventually invert it; evaluate thresholds in code and leave the model prose

- **Root Cause**: A nightly log-triage pipeline asked llama3.1:8b for an
  OK/ATTENTION verdict over server logs that included disk, memory and backup
  figures. Once those figures actually reached the model (they had previously
  been truncated away — see LL-0143), it reported "Disk usage at 14% which is
  above the 80% threshold" and raised a high-priority phone alert. 14 is not
  above 80.
- **Why It Happened**: The model was handed both the data and the decision.
  Comparing magnitudes reads like a language task but is arithmetic, which small
  models do unreliably and confidently. The threshold lived in the prompt
  ("ATTENTION only for disk usage over 80%"), where it is not a constraint at
  all — just more tokens competing for attention — so the model reproduced the
  *shape* of a correct finding with the comparison inverted. Nothing downstream
  could contradict it, because the model's output *was* the verdict.
- **Solution**: Moved every numeric check into the pipeline's code step — disk
  percent, memory percent available, backup age, container status and restart
  counts — parsed from labelled sections and compared with ordinary operators.
  The model's schema changed from `{verdict, findings}` to `{summary, concerns}`
  and it is told the numbers are already checked and not to comment on them. The
  verdict became a ladder: ATTENTION (high priority) only when a code check
  trips; REVIEW (normal) for model-only qualitative concerns; OK (low); and
  CLASSIFIER_ERROR (normal) when the model returns nothing — in which case the
  numeric checks have still run and still hold. Verified with seven synthetic
  broken-server payloads (all fire) and seven verdict cases, including "disk
  full and the model is dead" (still ATTENTION) and "the model repeats the
  14%/80% claim" (capped at normal priority, cannot page anyone).
- **Preventive Rule**: Never let a model evaluate a threshold, compare
  magnitudes, or compute a rate. Parse the value in code and apply the operator
  in code; hand the model only the qualitative residue that code cannot express.
  Where the model's judgement is still wanted, cap its authority rather than
  trusting it — its opinions earn a lower severity than facts the code proved,
  so a wrong opinion degrades to a nudge instead of an alarm. And keep the
  deterministic path independent of the model, so the checks still run when the
  model is unavailable. This is distinct from LL-0134, which constrains the
  model's output *shape*; this entry constrains what it is allowed to *decide*.
- **Similar Situations**: LLM-judged SLA, latency or error-rate breaches;
  "is this invoice over the approval limit"; agents deciding whether a coverage
  or budget figure passes; date arithmetic ("has this expired", "is this stale");
  version or size comparisons; scoring rubrics with numeric cutoffs; any prompt
  that states a numeric rule and asks for a verdict — especially one where the
  model must also summarise, so the rule competes with a second task.

### LL-0142 — A substring filter over logs matches the metric that means the opposite; anchor on severity tokens, not bare words

- **Root Cause**: A log collector selected "error-ish" container lines with
  `grep -iE 'error|warn|fail|fatal|exception|panic'`. The ntfy service emits a
  status line every 60 seconds containing `emails_sent_failure=0` and
  `emails_received_failure=0` — counters reporting that nothing had failed. All
  1,417 of them matched on the substring `fail` and were collected as errors.
  Ollama contributed the same way via `consecutive_failures=0`.
- **Why It Happened**: The filter was written against an intuition of what an
  error line looks like, not against the actual corpus. Structured logs
  routinely embed outcome words inside metric keys, and a zero-valued failure
  counter is the strongest possible evidence of health while being textually
  indistinguishable from a failure report. The filter was never validated by
  looking at what it selected — only at whether it ran — so a 1,417-line false
  positive was invisible until its downstream effect was traced.
- **Solution**: Anchored the filter on severity markers rather than bare words
  (`level=(ERROR|WARN)`, `[error]`, standalone `ERR|FATAL|PANIC` tokens) and
  added an explicit exclusion for counter-shaped noise (`_failures?=0`,
  `failures=0`) plus the specific periodic status lines. Verified by diffing
  what the filter selected before and after against 24h of real logs: the ntfy
  section went from 1,417 lines to none, while the one genuine Ollama WARN
  survived. Also silenced the source (`NTFY_LOG_LEVEL: warn`), on the principle
  that noise is cheapest to remove where it is produced.
- **Preventive Rule**: Never validate a log filter by whether it executes —
  print what it selected and read it. Match severity as a *field* (`level=`,
  a leading bracketed tag, a syslog priority) rather than as a word that may
  appear anywhere in a payload, and remember that structured logs carry
  outcome vocabulary inside key names, where `=0` usually inverts the meaning.
  When a filter feeds something with a size limit, measure the selected volume
  as well as its content: a filter that is merely imprecise becomes a
  correctness bug the moment its output is truncated.
- **Similar Situations**: alerting regexes over JSON logs where keys are named
  `error_count`, `failed_jobs`, `retry_failures`; grepping metrics endpoints or
  Prometheus exposition text; `grep -i error` over CI output that prints
  "0 errors"; log-based SLO queries; secret scanners matching the word
  "password" in a config *key*; content moderation on substrings; any keyword
  rule applied to text that also describes the keyword's own absence.

### LL-0143 — A truncation cap silently discarded the input a monitor existed to check, so it reported OK on data it never saw

- **Root Cause**: A nightly log-triage payload was capped at 12,000 characters
  to fit the model's context. The collector emitted sections in the order host
  warnings, container logs, backup result, disk, memory — and the first two
  sections (bloated by the false positives in LL-0142 and by 5,000 firewall
  lines that never deduplicated) consumed the whole budget. Every night, the
  backup result, disk usage and memory stats were cut off before the model saw
  them. The monitor had never once checked the things it was built to check,
  and its OK verdicts were reporting on data it had not received.
- **Why It Happened**: The cap was introduced as a safety measure and treated as
  complete once it prevented context overflow. Nobody asked *which* content it
  sacrificed, because section order had been chosen for narrative readability
  (chronological, general to specific) rather than by importance — a criterion
  that only becomes load-bearing once a cap exists. The truncation was flagged
  in the output ("truncated to fit model") but as a neutral statistic rather
  than a warning, so it read as a note about volume, not a loss of coverage.
  Nothing failed: a monitor starved of its inputs still emits confident verdicts.
- **Solution**: Reordered the collector so disk, memory, backup result and
  container status are emitted *first* and can never be truncated away; reduced
  the upstream volume (LL-0142, plus summarising 5,000 unmergeable firewall
  lines into a five-line count); fixed the deduplicator, whose timestamp regex
  matched only ISO dates and so never collapsed the slash-dated container logs;
  and raised the cap to 20,000 with the model's context pinned to match. The
  live payload now fits with the truncation flag clear. Separately, the checks
  over those sections were moved into code (LL-0141), so their absence is now
  itself an alert rather than a silence.
- **Preventive Rule**: Wherever a pipeline caps, samples, paginates or
  truncates, order the input by criticality before the cap applies, and state
  explicitly which content is guaranteed to survive. Treat "was it truncated"
  as a health signal, not a statistic — and prefer alerting on the *absence* of
  an expected section over trusting a verdict computed without it. When a
  monitor can produce a clean result from an empty or partial input, it is not
  a monitor; assert that each critical input actually arrived.
- **Similar Situations**: `tail -n` or `head -c` on diagnostic bundles; log
  shippers dropping messages over a size limit; RAG pipelines whose retrieved
  chunks are trimmed to a token budget, dropping the authoritative source;
  `LIMIT` on a query feeding an aggregate; sampled tracing that discards the
  slow requests; email/webhook bodies clipped by a gateway; support-ticket
  context windows; any prompt assembled by concatenation until a budget is
  reached, where the last section appended is the first to disappear.

### LL-0144 — Never mutate a file while an interactive command is mid-flight on it; and never share a temp filename

- **Root Cause**: A user's `.env` was reduced from 15 keys to 1. Two edits ran
  concurrently against the same file using the same temp path. The user's
  command did `grep -v KEY .env > .env.tmp`, then **blocked at a `read` prompt**
  waiting for a pasted value. During that wait — minutes, not milliseconds — a
  second edit ran `grep -v OTHER .env > .env.tmp && mv .env.tmp .env`, which
  overwrote the first command's temp file and then moved it away entirely. When
  the user finally pasted, the waiting command appended to a now-nonexistent
  path, creating a fresh file containing only that one line, and `mv`'d it over
  the original. Five API keys had to be re-issued; they existed nowhere else.
- **Why It Happened**: The read-modify-write window was assumed to be
  instantaneous. An interactive prompt inside a pipeline turns that window into
  an unbounded one, and a hardcoded temp name (`.env.tmp`) guarantees collision
  rather than merely risking it. The second edit was also unnecessary — it
  removed a harmless unused line — so a change with no upside destroyed data.
- **Solution**: Restored what could be restored from other copies (a server
  backup, CI config, a sibling env file); the rest were re-issued from provider
  dashboards. Vercel could not help: its environment variables are stored as
  type `sensitive`, which is **write-only by design** and unreadable by anyone,
  including the account owner.
- **Preventive Rule**: Never write to a file while another party has an
  interactive command open against it — hand over the command and stay out.
  Always use `mktemp` rather than a fixed temp name, so two runs cannot collide.
  Prefer append-only edits (`>>`) over read-modify-write for secret files.
  And weigh the change: cosmetic cleanup of a file whose loss is expensive is
  negative expected value.
- **Similar Situations**: two agents or two terminals editing one config; a
  script with a `read`/`select`/pager inside a rewrite pipeline; CI jobs sharing
  `/tmp/build.lock`; `sed -i` on a file an editor holds open; any
  `cmd file > file.tmp && mv` pattern run more than once concurrently; database
  migrations run twice against one schema.

### LL-0145 — A 403 from an edge proxy and a 403 from an API mean different things; read the body before inferring a permission model

- **Root Cause**: `GET https://api.resend.com/emails` returned HTTP 403 with the
  body `error code: 1010`. This was read as "the API key lacks read scope", and
  a whole design decision followed from it — a collector was re-planned around a
  different data source, and the user was asked to create a new API key they did
  not need. `1010` is a **Cloudflare** bot-management code: the request was
  blocked at the edge because of `urllib`'s default User-Agent and never reached
  the API at all. The same request through `httpx` returned 200 with the
  original key.
- **Why It Happened**: The status code was treated as the whole signal and the
  body as noise. A four-character body that is not JSON, does not name the
  service, and does not resemble the provider's documented error shape is itself
  the tell — the response did not come from the API being called.
- **Solution**: Retried the identical request through a different HTTP client,
  got 200, retracted the diagnosis in the plan document and the PR, and kept
  both data sources because they turned out to measure different things.
- **Preventive Rule**: On any 4xx from a third-party API, read the response body
  and check whether it looks like that provider's error format before inferring
  anything about credentials or scopes. If it does not, suspect an intermediary
  (WAF, CDN, proxy, corporate TLS inspection) and retry with a realistic
  User-Agent or a different client. Never ask a user to issue new credentials on
  the strength of a status code alone.
- **Similar Situations**: Cloudflare `1010`/`1020`/`1015` and Akamai reference
  codes read as auth or rate-limit failures; 403 from an S3 bucket policy vs
  from IAM; 401 from an ingress vs from the app; HTML error pages returned to a
  JSON client; corporate proxies returning 407 mid-pipeline; `curl` succeeding
  where a library fails purely on User-Agent or TLS fingerprint.

### LL-0146 — A notifier that runs on a different machine than the detector is not a notifier; and a dead-man downstream of what it watches is decoration

- **Root Cause**: A weekly infrastructure check ran correctly on the home
  server every Monday, found real pending upgrades, and called its `notify()`
  — which was a deliberate no-op on any host without `osascript`. User-facing
  notification had been delegated to a **Mac** LaunchAgent that fetched the
  report and posted a macOS banner, scheduled Mondays 03:30 local with
  `RunAtLoad=false`. Its log held exactly two entries, both hand-tests on the
  day it was built; `launchctl print` reported `runs = 0`. It never fired on
  schedule once. Three weeks of findings — including security updates — were
  detected, written to disk, and never reached a human. The operator only
  learned of them by asking.
- **Why It Happened**: Three independent faults, each sufficient alone, and a
  README that argued the first one away.
  1. **The schedule assumed the wrong power state.** The README asserted "if
     the Mac is asleep at 03:30, launchd runs the missed job on wake, which is
     exactly when a notification is useful." launchd replays a missed
     `StartCalendarInterval` on wake from *sleep*; it does **not** queue events
     for a machine that is **powered off**, and with `RunAtLoad=false` a later
     boot fires nothing. A laptop that travels is off, not asleep. That
     sentence was load-bearing and wrong, and it had been written confidently
     enough that nobody re-checked it.
  2. **The delivery channel was local to the wrong machine.** Even on a perfect
     run it produced a desktop banner — reaching the operator only while he sat
     at that desk, never his phone. He was abroad.
  3. **The dead-man lived inside the thing that died.** The 96h staleness check
     meant to catch "the server cron stopped running" lived in the same script
     that never ran. A dead-man that is itself dead reports nothing, and its
     silence is **indistinguishable from health** — so it does not merely fail,
     it manufactures confidence.
  Compounding all three: both notification paths had been exercised by hand on
  build day, and the README recorded that as "both notification states are now
  exercised." True, and worthless. What was never tested was whether anything
  would ever *call* the handler.
- **Solution**: Moved notification into the host that performs the detection —
  the server now pushes to ntfy itself, bounded and retried, tracking whether
  any channel actually delivered rather than assuming. Retired the Mac agent
  entirely (the machine now has no operational role). Rehosted the staleness
  dead-man inside the **nightly backup job**, which is itself watched by a
  push-monitor whose alarm reaches the phone — giving a chain where each layer
  is watched by the one beneath it: weekly check → nightly backup → push
  monitor → external 10-minute ping. Added a test asserting the **trigger**
  (that the backup script actually invokes the staleness script, as a real
  invocation and not a comment), mutation-tested by deleting and by commenting
  out the call. Kept the wrong README passages verbatim under dated
  "Superseded" callouts rather than quietly rewriting them: the incorrect
  reasoning is the part worth preserving.
- **Preventive Rule**: **Notification must originate on the machine that
  detects the condition.** If detection and delivery live on different hosts,
  the alert is only as reliable as the least-available one, and its failure
  mode is silence. **A dead-man's switch must never live downstream of the
  thing it watches** — host it in a job that is itself independently monitored,
  and be able to name what watches the watcher. **Test the trigger, not just
  the handler**: a green test over notification *logic* proves nothing about
  whether the scheduler ever invokes it; assert the wiring, and mutation-test
  that assertion by removing the call. And treat **silence from a monitor as
  unproven, never as good news** — every alerting path needs a positive
  heartbeat or a periodic proof-of-life, because "no alert" and "alerting is
  broken" look identical from the outside.
- **Similar Situations**: cron on one box mailing through an MTA on another;
  CI notifications routed via a webhook nobody re-tests after a URL change;
  Kubernetes liveness probes whose alert path runs inside the failing cluster;
  a backup that reports success because the verification step is part of the
  backup script; log-based alerting where the shipper dies and the dashboard
  goes quiet and green; `RunAtLoad=false` LaunchAgents and `Persistent=false`
  systemd timers on laptops; on-call rotations where the paging integration is
  only ever tested during onboarding; any "we tested it by hand when we built
  it" component that has produced no output since.

### LL-0147 — A managed resource with one gracefully-degrading consumer fails silently; give it a heartbeat that does not depend on the consumer

- **Root Cause**: The production RAG index for an AI tutor lived on a
  vendor's **free-tier** vector cluster, which the vendor suspends after ~two
  weeks without API traffic and deletes three weeks after that. The tutor was
  the cluster's **only** caller. Learners kept using the platform daily —
  practice sessions, grading, flashcards — but none of that touches the vector
  store, so from the vendor's side the cluster looked abandoned. The last tutor
  message was Aug 17, the last re-index write Aug 26, the suspension notice
  went to a secondary inbox on Sep 6, and the cluster was suspended around
  Sep 8 while the operator was travelling. Nothing in the application errored.
- **Why It Happened**: Three properties combined, each individually
  reasonable.
  1. **Activity was inferred from the wrong signal.** "The platform is live
     with real users" was read as "its dependencies are in use." Liveness of a
     dependency is a property of *that dependency's* traffic, not of the
     product's. A single-consumer dependency inherits the consumer's idle
     periods completely.
  2. **The consumer degraded gracefully on purpose.** The retrieval path
     treats a connection failure as transient — log it, answer without
     reviewed context — and every ingestion call on publish/edit is
     log-and-swallow so an index hiccup cannot block editorial work. Both are
     correct decisions. Their combined effect is that the resource can vanish
     entirely and the only evidence is a stack trace in server logs nobody
     tails and answers that are subtly less grounded. The failure was designed
     to be quiet; nobody designed the counterpart that would make it loud.
  3. **The vendor's warning went to a channel with no SLA.** The notice was an
     email to a personal account, read nine days after suspension. A vendor's
     lifecycle email is a courtesy, not a monitor.
  Compounding: the index is fully derivable from the primary database via a
  backfill script, which made the risk feel bounded — but permanent deletion
  also drops payload indexes and would have forced a rebuild under a rate-
  limited embedding API, at a time of the vendor's choosing.
- **Solution**: Reactivated the cluster (data intact). Built a daily
  keep-alive on the always-on home server as an n8n workflow: one
  authenticated `GET /collections`, which is exactly the traffic the vendor's
  inactivity timer counts. Silent on success. An HTTP failure — suspended,
  bad key, DNS — throws into the existing error-reporter workflow and reaches
  the phone; a 200 that lacks the expected collection raises its own
  high-priority push naming the rebuild script. Chose **daily over weekly**
  because the observed suspension came 13 days after the last write: a
  weekly slot that misses once is already inside the window. The API key was
  created as an n8n credential by the operator directly from the project's
  `.env`, so it never transited the assistant's context.
- **Preventive Rule**: **Every managed resource with a lifecycle rule
  (inactivity suspension, idle pause, trial expiry, auto-archive) gets its
  own heartbeat, hosted independently of the workload that consumes it.** The
  heartbeat must produce the *kind* of traffic the vendor's timer counts, run
  from a host whose uptime is already monitored, and fire on a cadence with
  at least a 2× margin under the vendor's threshold. **Wherever a consumer
  is deliberately fail-open, pair it with something that is fail-loud** —
  graceful degradation without an independent probe converts an outage into
  a slow quality regression that no dashboard shows. **Inventory
  single-consumer dependencies explicitly**: when a feature goes quiet, list
  which resources go quiet with it. And **route vendor lifecycle emails to the
  alerting channel**, or treat them as if they will not be read — because they
  will not.
- **Similar Situations**: free-tier databases that pause on inactivity
  (Supabase, Neon, PlanetScale, Render); serverless functions and containers
  that scale to zero and lose warm state or scheduled jobs; OAuth refresh
  tokens that expire when the app is not used; API keys that lapse after N
  days idle; TLS certificates whose auto-renewal only runs when the service
  is hit; trial and promotional credits with use-it-or-lose-it windows;
  DNS or domain auto-renew tied to a card that expired; any cache, index, or
  search cluster that is "just a projection of the real data" and therefore
  never got a monitor of its own.

### LL-0148 — A failure whose duration is always the same round number is a timeout, not slow work; read the traceback to the bottom before naming the cause

- **Root Cause**: A production API on serverless functions began failing
  intermittently: seven answer submissions lost in one afternoon, a daily
  reminder cron reporting "N swallowed failures" three days running, one
  scheduled invite run crashing. Every error cluster ended in the same
  library exception carrying `code 504 … Gateway Timeout`. The instinctive
  reading was "a slow query". It was not: the failing reads were single-row
  lookups on a 139-row table with the correct index, `pg_stat_statements`
  showed nothing slower than 1.5 s anywhere, the Postgres log for the hour
  contained only millisecond checkpoints, and the database host reported
  healthy throughout. The provider's API gateway in front of the database
  was the component giving up — and the edge log gave it away: every failed
  request had an origin time of 5,014–5,773 ms. Six of 171 reads in the
  worst hour; the identical reads otherwise took ~200 ms.
- **Why It Happened**: Two misdirections stacked.
  1. **The top of the traceback was the wrong frame.** The gateway's 504 body
     (`{"message": "Gateway Timeout"}`) lacked the fields the client library's
     error model requires, so the *first visible* exception was a pydantic
     `ValidationError` inside the library's error handler — a symptom of the
     handler, not of the request. The real status was one frame lower.
  2. **The library's own retry did not cover this code.** It retries GET on
     503/520 (Cloudflare's codes) with a 1/2/4 s backoff and lets a 504 fall
     straight through. Reading "the client has retries" as "the client
     retries this" would have been wrong.
  The counter email that surfaced the problem said `unfinished_session_failed:
  4` and nothing else, so learning the cause required a trip through the
  platform's error clusters and then the provider's edge logs.
- **Solution**: Confirmed the diagnosis with four checks before touching
  code (table size and index, statement statistics, database log, edge-log
  origin times). Then supplied the client library a custom HTTP client whose
  `send()` re-sends an idempotent request (GET/HEAD) once, after 0.3 s, on
  502/504. Deliberately not 503 — the library already owns that, and since its
  attempts pass through the custom client, listing it doubled every attempt
  to eight round trips; a review caught that in the first draft. Deliberately
  not writes: a POST that timed out at the gateway may have committed. One
  retry, not three, because the first failure already cost 5 s inside a
  function whose caller is waiting, and at the observed failure rate one
  second attempt recovers nearly all of them. Tests through a mock transport,
  plus one through the library's real execute path so the custom client's
  URL/header plumbing is covered.
- **Preventive Rule**: **When a failure's duration is constant to within a
  few percent, treat it as a timer somewhere and go find the timer — do not
  optimise the work.** Real slowness varies; a stopwatch does not. Establish
  the layer with the cheapest independent evidence first (the request log's
  origin time, the database's own statement stats) and only then read code.
  **Read a traceback to its bottom frame before naming the failure**; an
  error handler that itself throws puts its own exception on top. **Before
  adding a retry, read exactly which methods and status codes the existing
  layer retries** — then either exclude those or accept the multiplication
  explicitly. Retry only idempotent operations, bound the attempts by the
  caller's patience, not by optimism. And **a swallowed-failure counter must
  carry the cause** (exception class or status), so the alert can say
  "4 × 504" and skip the trip to a second system.
- **Similar Situations**: a load balancer's idle timeout (often exactly
  60 s) surfacing as "the API hangs"; a client-side `timeout=30` reported as
  "the server takes 30 seconds"; a 10 s serverless function limit read as
  an application bug; a proxy's 5 s upstream timeout blamed on a database;
  DNS resolver timeouts that always land on 5 s; an ORM's error wrapper
  hiding the driver's real code; HTTP client libraries with partial retry
  matrices (only 5xx, only GET, only specific codes) that look like full
  coverage; a cron that counts failures without recording their cause.

### LL-0149 — A container cannot reach a neighbour published on 127.0.0.1 through `host.docker.internal`; join the neighbour's network and use its name

- **Root Cause**: A new service was deployed as a Docker Compose stack on a
  home server, alongside an automation tool (n8n) that runs as its own
  Compose stack and publishes its port on the host's loopback only
  (`127.0.0.1:5678->5678`) — the box's deliberate convention for everything.
  The new service's compose file used `extra_hosts:
  host.docker.internal:host-gateway` and pointed at
  `http://host.docker.internal:5678`. That cannot work: `host-gateway`
  resolves to the host's bridge address (e.g. `172.17.0.1`), so the
  connection arrives on the host's `docker0` interface, and a listener (or a
  docker-proxy DNAT rule) bound to `127.0.0.1/32` refuses it. The result
  would have been a `ConnectError: Connection refused` from a target that was
  demonstrably up — and it was caught in review, before deploy, by someone
  who checked the neighbour's port binding rather than trusting the alias.
- **Why It Happened**: `host.docker.internal` is documented as "the host",
  and on Docker Desktop (macOS/Windows) it does reach services bound to the
  host's loopback, because the VM boundary rewrites the path. On Linux with
  `host-gateway` it is only the bridge IP. The same compose file had been
  validated on a Mac. The mental model "loopback-only = safe from the LAN,
  reachable from the machine" is right for host processes and wrong for
  containers, which are on a different interface of the same machine.
- **Solution**: Removed `extra_hosts`. Declared the stack's default network
  as the neighbour's existing Compose network (`networks: default: {name:
  n8n_default, external: true}`) and addressed the neighbour by container
  name (`http://lnc-n8n:5678`). The new service keeps its own
  `127.0.0.1:8126` publish for the host and the tailnet reverse proxy; the
  cross-container path never touches a published port. Verified on the box:
  the first sampling pass reached n8n on the first try. The same trap was
  then checked for the *monitoring* tool that watches the new service —
  which turned out to run in host network mode, so `127.0.0.1` was correct
  there. The check is per neighbour, not per host.
- **Preventive Rule**: **Before wiring one container to another on the same
  host, run `docker ps --format '{{.Names}} {{.Ports}}'` and read the bind
  address.** `127.0.0.1:PORT->PORT` means: join its network and use the
  container name, or ask the operator to publish on the bridge; never
  `host.docker.internal`. `0.0.0.0:PORT` or `network_mode: host` means the
  host address works. **Validate cross-container reachability on the target
  OS**, not on Docker Desktop, whose VM makes the loopback case pass. And
  when a review says "this cannot connect", check the port binding on the
  actual box before arguing from documentation — that took one command.
- **Similar Situations**: a database container bound to `127.0.0.1:5432`
  and an app container told to use the host IP; a metrics exporter that
  can scrape everything on the host except the one service bound to
  loopback; sidecars that "see" a service on Docker Desktop but not in CI on
  Linux; Kubernetes `hostNetwork` assumptions carried into plain Docker;
  reverse proxies (tailscale serve, Caddy on the host) that reach loopback
  fine and therefore hide that containers cannot; `localhost` inside a
  container meaning the container itself.

### LL-0150 — A kiosk compositor started by systemd never becomes "active" under logind unless something switches the VT; add a privileged `chvt` pre-start

- **Root Cause**: A Wayland kiosk (cage running Chromium) was deployed on a
  headless Ubuntu server as a system unit with `PAMName=login` and
  `TTYPath=/dev/tty7`, the documented way to give a service a seat. It
  crash-looped every 10 s with only a PAM "session opened" line in the
  journal. cage's own log (visible once its stderr was captured) said
  `Timeout waiting session to become active` → `Failed to start a DRM
  session`. logind marks a session active only when its VT is the foreground
  VT. The foreground VT was tty1, where the operator was logged in at the
  console, and nothing — no display manager — ever switched to tty7.
- **Why It Happened**: Every kiosk recipe assumes either a display manager
  (which switches VTs) or a box where the kiosk is the only thing that ever
  touches the console. A server whose HDMI port has doubled as a text console
  for weeks is neither. The unit "started" fine; the failure was inside the
  compositor's seat negotiation, which systemd cannot see.
- **Solution**: `ExecStartPre=+/usr/bin/chvt 7` in the unit. The `+` runs
  that one step as root (chvt needs `CAP_SYS_TTY_CONFIG`) before the PAM
  session is created, so tty7 is already foreground when cage asks for the
  seat. The text console keeps living on tty1 (`Ctrl+Alt+F1`), the kiosk on
  tty7 (`Ctrl+Alt+F7`). Also moved `ExecStart` to a user-owned wrapper script
  so compositor flags can change without touching the root-owned unit.
- **Preventive Rule**: **When a systemd unit runs a compositor or any
  seat-taking program on a fixed VT, switch to that VT in a privileged
  `ExecStartPre` and capture the program's stderr into the journal from the
  first run; "Started" from systemd proves nothing about the seat.**
- **Similar Situations**: X kiosks started with `startx` from a unit on a
  box that has a getty on the same VT; Sway/Weston in `--drm-device` mode;
  digital-signage players that work at first boot and fail after someone logs
  in on the console once; any "Timeout waiting session to become active" or
  "Failed to take control of session" message from wlroots/libseat/logind.

### LL-0151 — Chromium's forced device-scale-factor under a Wayland kiosk breaks fullscreen geometry; scale with per-site zoom and debug with DevTools, not photographs

- **Root Cause**: To make a dashboard readable on a 4K TV, Chromium was
  started with `--force-device-scale-factor=2` (and earlier 1.25) inside
  cage. The page rendered in the top-left quarter of the screen, the rest
  black. Pinning `--window-size=3840,2160 --window-position=0,0` changed
  nothing except making the icons bigger. Chromium's DevTools protocol on a
  loopback `--remote-debugging-port` showed why: the window was already
  `fullscreen 3840x2160`, but `screen.width` was **3840 DIP at DPR 2** — a
  7680-pixel display that does not exist — and `Page.captureScreenshot`
  returned a 7680x4320 image. With the forced factor removed the page filled
  the panel at once (DPR 1, text tiny).
- **Why It Happened**: On Wayland, Chromium derives the display's DIP size
  from the compositor's `wl_output` (3840 logical, scale 1) and separately
  applies the forced scale factor, so the two no longer agree and the
  surface it commits is the wrong size for the output. The flag is a Windows/
  X11-era knob; it does not tell the compositor anything. Diagnosing from
  phone photos of the TV wasted three rounds; one DevTools query
  (`Runtime.evaluate` of `screen`, `innerWidth`, `devicePixelRatio`;
  `Browser.getWindowForTarget`) settled it in one.
- **Solution**: No forced scale factor. Readability via Chromium's normal
  per-site zoom, written by the launcher into the profile's `Preferences`
  (`partition.per_host_zoom_levels.x["<host>"] = ln(zoom)/ln(1.2)`) before
  every start so it survives reboots and is one env var to change. Verified
  by DevTools: `innerWidth` 2194 CSS px at DPR 1.75 on a 3840-px fullscreen
  window. Kept `--remote-debugging-port=9222` (loopback only) permanently and
  saved a stdlib-only ~40-line Python websocket client next to the kiosk so
  the next person can ask the browser instead of the operator.
- **Preventive Rule**: **On a Wayland kiosk, never use
  `--force-device-scale-factor`; use output scale in the compositor or
  per-site zoom in the browser. And when a screen you cannot see looks wrong,
  the first move is a loopback DevTools port and a metrics query, not another
  photo.** The `SystemInfo.getInfo` domain answers only on the browser
  target (`/json/version`), not on a page target.
- **Similar Situations**: Electron kiosks with `--force-device-scale-factor`
  on wlroots compositors; Firefox with `GDK_SCALE`/`GDK_DPI_SCALE` under a
  scale-1 output; any "page in a corner / page cropped / page blurry" report
  from a signage screen where the fix is being guessed from a description of
  the screen; HiDPI laptops where `xrandr --scale` and the toolkit's own scale
  are both set.

### LL-0152 — `pkill -f` with a pattern that matches its own command line kills the shell that ran it; bracket the first character

- **Root Cause**: To restart a kiosk browser without sudo (the compositor
  exits with its child and systemd restarts the unit), the operator ran
  `ssh host 'pkill -u user -f "/snap/chromium/.*--kiosk"; sleep 25; ...'`.
  The ssh session died with exit 255 and none of the follow-up ran. The
  remote shell's own command line contained the literal text
  `/snap/chromium/.*--kiosk`, so `pkill -f` matched and killed the shell
  running the script (and thereby the ssh session) along with the browser.
- **Why It Happened**: `pkill -f` matches the full command line of every
  process, including the `bash -c '...'` that ssh spawned to run the
  command, whose argument is the pattern itself. Interactive use rarely
  trips this because a typed `pkill` is its own short-lived process; a
  quoted multi-command string passed through ssh is where it bites.
- **Solution**: `pkill -u user -f "[c]hromium.*--kiosk"`. The bracketed
  first character is a regex that matches `chromium` in a real command line
  but not the literal string `[c]hromium` in the pkill/shell command line.
  Same trick as `ps | grep "[c]hromium"`. Verified: the browser restarted,
  the ssh session stayed up, the follow-up checks ran.
- **Preventive Rule**: **Any `pkill -f` / `pgrep -f` inside a script or an
  ssh command string must use a pattern that cannot match itself —
  bracket the first character — and should be scoped with `-u user`.** An
  ssh session that dies with 255 right at a `pkill` is this, not a network
  problem.
- **Similar Situations**: `pkill -f "python.*worker"` in a deploy script that
  is itself run by Python; `kill $(pgrep -f name)` inside cron jobs; Ansible
  `shell:` tasks that grep for the very pattern they contain; `killall` is
  immune (matches the process name, not the command line) but too coarse for
  snap-wrapped browsers whose process name is `chrome`.

### LL-0153 — A short keyword matched by substring is a rule about letters, not about words

- **Root Cause**: A keyword classifier routed text to a department when any
  keyword in the department's list was a substring of the text. The ENT list
  carried the bare token `ent`. Every meeting held in the *Dental* Conference
  Room — the Executive Steering Committee, the Board of Directors — was filed
  under ENT, and "Housing appoint**ment**" went with them. The same rule would
  let `acl` claim an ACLS class for Orthopedics and `tha` match "that".
- **Why It Happened**: Substring matching is the right default for long
  clinical stems (`gynecolog` must catch "gynecological"), so it was applied
  uniformly. Nobody re-asked the question for the short tokens, where the
  odds of appearing inside an unrelated English word are high. The test
  fixtures were all titles that named the service line, so the false
  positives came only from the *location* field of real calendar events —
  a signal the tests never fed in.
- **Solution**: One matcher with two regimes. Keywords of four characters or
  fewer made only of letters and digits match on word boundaries
  (`(^|[^a-z0-9])kw([^a-z0-9]|$)`); longer keywords, and any keyword that
  already carries a space or punctuation (`gyn `, `l&d`), keep substring
  matching. The failing tests use the real signal shape — title, description,
  location, calendar name — not just a title.
- **Preventive Rule**: When a keyword list mixes long stems and short tokens,
  the matching rule cannot be uniform: a substring test on a token of three or
  four letters is a rule about letter sequences, not about words, and English
  is full of them. Decide the regime per keyword length, and test the
  classifier against every field the production caller actually passes, not
  only the one the keywords were written for. Found by running the classifier
  over two months of real imported events, which is the cheapest audit there
  is for any classifier: replay the production inputs and read the output.

### LL-0154 — A timestamp's offset belongs to the source calendar, not to the user; slicing a clock out of the string bakes in whichever one you happened to test

- **Root Cause**: A calendar importer took "HH:MM" by slicing Google's
  RFC3339 `dateTime` string, deliberately avoiding `Date()` because the
  serverless runtime is UTC and a naive conversion would shift a Rome
  meeting. That was correct for the user's primary calendar, which Google
  returns in the calendar's own zone (Europe/Rome). But the iCloud calendars
  the user had subscribed into Google report their zone to Google as **UTC**,
  so the same meeting arrived as `05:45:00Z` and was filed at 0545. Every
  imported occurrence of three weekly leadership meetings was two hours
  early for as long as the import existed.
- **Why It Happened**: The one test fixture used a `+02:00` timestamp, so
  the slice looked right. Nobody asked which zone Google would *choose* for
  each calendar, and the calendar list — which shows `timeZone: "UTC"` for
  every subscription — was never read. The rule "don't go through Date()"
  was remembered; the reason for it (the server's zone) was mistaken for
  "offsets never matter". It surfaced only when the user's own hand-typed
  tasks for the same meetings appeared beside the imports in one email.
- **Solution**: Convert the instant explicitly in the business zone with
  `Intl.DateTimeFormat({ timeZone })`, derive the date from the same
  conversion (a late-UTC start belongs to the next local morning), and test
  with `Z`, `+02:00`, a foreign offset, and a winter date. Then repair the
  stored rows with a guard that only touches rows still carrying the raw
  UTC clock from their own source id, so a hand-edited row is left alone.
- **Preventive Rule**: When reading a wall-clock time from any external
  timestamp, name the zone you are converting *to* explicitly in code and
  never assume the zone it comes *in*: a feed can carry a different offset
  per record (here, per calendar). "Don't use Date()" is a rule about the
  runtime's zone, not a licence to slice. Test every offset shape the
  source can send, including UTC, and look at the source's own metadata
  (the calendar list's `timeZone`) before trusting one sample.

### LL-0155 — A framework's validation error is a data structure, not a sentence; student-facing rules belong where they can return a plain string

- **Root Cause**: A FastAPI endpoint put its cross-field rules ("an
  outcome needs a date that is today or past") in a pydantic
  `model_validator`, with carefully worded messages. Pydantic errors leave
  FastAPI as a 422 whose `detail` is a **list** of error objects. The
  frontend's error helper only accepts a string `detail` and otherwise
  falls back to the status text, so every one of those messages would have
  reached the student as "Unprocessable Entity". The messages were tested
  server-side and never once rendered.
- **Why It Happened**: Pydantic is the obvious home for validation, and
  `ValueError` messages *look* like they will surface. Nobody traced one
  message from the validator through the HTTP layer to the component that
  shows it. A code review that read the frontend helper and the backend
  model side by side caught it before merge; the unit tests, which
  asserted only status codes, could not.
- **Solution**: Keep the pydantic model as shape only. Move the rules into
  the service as a function that raises `ValueError` with the sentence the
  student should read, and have the route convert that to a 400 with a
  string `detail`, which is the pattern the repo's other routes already
  used. Tests assert the exact sentence in `detail`, not just the status.
- **Preventive Rule**: For any message a person is meant to read, write the
  test that asserts the rendered text at the boundary where it is shown,
  and trace it once through every layer. A framework's built-in validation
  response is for API clients, not people; if a human will see it, own
  the status code and the string yourself. When two layers of one codebase
  disagree about a shape (list vs string), review them side by side.

### LL-0156 — A migration tool's first line of output is not proof it applied anything; verify the schema with a query

- **Root Cause**: `supabase migration up` was run to add a value to a
  check constraint on the local database. Its output was captured through
  `head -1`, which showed "Connecting to local database..." and nothing
  else, and work continued as if the migration had applied. The very next
  test inserted the new value and failed on the old constraint. A second
  run of the same command applied it normally.
- **Why It Happened**: Truncating the output to keep the transcript short
  discarded the only line that says what happened. Earlier in the session
  the same command had worked on the first try, so its success was assumed
  rather than read. The failure was cheap here because a test hit the
  constraint immediately; against a cloud database the same assumption
  would have deployed code whose inserts fail on every request.
- **Solution**: Re-run and read the full output, which lists each applied
  file. Better: after any migration, prove the schema change with a query
  (insert the new value in a test, or `select` the constraint definition)
  before building on it. Never pipe a state-changing command through
  `head`.
- **Preventive Rule**: Treat every migration or deploy command as
  unverified until a read of the target confirms the change. Show the
  command's full output, not its first line, and follow it with a check
  that would fail if nothing had happened. This is the same rule as
  "constant duration is a timeout" (LL-0148): the tool's chatter is not
  the evidence; the state is.

### LL-0157 — A test entry point chained with `&&` reports only the first failing suite; the runner must run everything and name every failure

- **Root Cause**: `npm test` was `node test/a.mjs && node test/b.mjs && …`
  across twenty-nine suites. Each suite exits non-zero on failure, so the
  chain stopped at the first one and every later suite was never run. A fix
  in one area could turn the command green while a suite further down the
  chain was still broken, and the only way to know was to run suites by
  hand.
- **Why It Happened**: The chain was the shortest thing that worked when
  there were three suites, and each new suite was appended to it. The
  failure mode is invisible on a green run, which is the normal run, so the
  trap was known (it was written into session memory as a standing
  warning) but never removed.
- **Solution**: A runner (`test/run.mjs`) that discovers every `*.mjs` in
  the test directory, runs each as a child process, prints all of their
  output, and exits non-zero naming the suites that failed. New suites are
  picked up by existing, so none can be left off a list. The failure path
  was proven by adding a throwaway failing suite and checking the exit code
  and the summary line, then removing it.
- **Preventive Rule**: The test entry point must run every suite regardless
  of earlier results and report all failures at once. Never join suites
  with `&&`. When writing a runner, test its failure path explicitly — a
  runner that is only ever seen green has not been tested. If a trap is
  important enough to write into memory as a warning, it is important
  enough to fix.
- **Similar Situations**: CI jobs whose steps stop at the first non-zero
  exit; shell scripts with `set -e` wrapping independent checks; lint,
  typecheck and test joined in one chain. Same rule: independent checks
  should be collected, not short-circuited.

### LL-0158 — A migration's code outlives the migration unless its removal is scheduled when the source is dropped

- **Root Cause**: A one-time split of a legacy blob table into per-item rows
  ran on 2026-07-28 and the blob table was dropped the next day. Seven
  weeks later the server still probed for that table on every first sync
  with an empty cache (guarded by a "relation missing" check), the client
  still converted a legacy local-storage cache and reconciled twin rows by
  legacy id, a `migrated` field still travelled in the sync payload, and
  ten tests still exercised all of it. None of it could ever run again.
- **Why It Happened**: When the table was dropped, the code was made
  *tolerant* of its absence rather than removed — a guard was the smaller
  diff that day. A guard for "the thing I migrate from no longer exists" is
  the exact signal that the path is dead, but it reads as robustness.
- **Solution**: Remove the server migration, the client conversion, the
  twin reconciliation and the payload field together, delete their tests,
  and replace the rationale comments that leaned on the migration (the
  tombstone list's "why explicit" note cited a legacy case) with the
  reasons that still hold. Also clear the legacy storage keys on load so
  devices stop carrying them.
- **Preventive Rule**: When a migration's source is dropped, remove the
  migration code in the same change or open the removal as a dated task.
  Treat an "is the source missing?" guard as a smell: if the source can be
  missing, the migration is over. Before retiring, grep for every name the
  path introduced (fields, storage keys, response fields, notices) — they
  spread further than the function.
- **Similar Situations**: Feature-flag branches after the flag is 100%;
  backfill scripts after the backfill; compatibility shims for a client
  version that no longer exists; "v1" API handlers kept behind a redirect.

### LL-0159 — Every append-only store needs its retention rule written when it is created, on the write path that grows it

- **Root Cause**: Three collections in one app grew without bound: a table
  of sent-alert keys (read with a two-day window, never deleted), a list of
  deletion tombstones (kept forever so an offline device could never miss a
  deletion), and a client-side set of dismissed calendar sources (added to
  on every delete, never drained). None was large yet; all three were on a
  path to be.
- **Why It Happened**: Each was created to solve a correctness problem
  (dedupe, propagation, suppression) and the question "when does an entry
  stop mattering?" was not asked at creation. For the tombstones a
  reason was even written down — an offline device — without quantifying
  it against how the devices actually sync (daily).
- **Solution**: A bound derived from what each record protects: alert keys
  are read two days back, so keep seven; a deletion must reach a device
  before it syncs again, both sync daily, so keep ninety; a dismissal only
  stops a re-import and the scan looks fourteen days ahead, so a dismissed
  occurrence ninety days past its own day can never return — drop it, keep
  anything without a date in its id. Each sweep runs on the write path that
  grows the store, scoped to the owner, so a quiet run does no extra work.
- **Preventive Rule**: When creating any append-only table, log, queue or
  set, write its retention rule in the same change, derived from the thing
  it protects (a read window, a sync cadence, a lookahead horizon) rather
  than from a round number, and prune on the write that grows it. If the
  honest answer is "forever", write the reason down with a number in it so
  it can be re-checked.
- **Similar Situations**: Idempotency-key tables, webhook event logs, audit
  trails without an archive step, "seen ids" sets in scrapers, dead-letter
  queues, soft-delete rows in any table.


### LL-0160 — A watchdog restarted by the job it watches never fires; a dead-man must live outside the blast radius of what it guards

- **Root Cause**: Uptime Kuma delays a push monitor's *first* staleness check by one
  full interval after every process start (25h here), on the assumption that the
  process runs continuously. The nightly backup script stopped and restarted Kuma to
  copy its SQLite at rest, so the 25h countdown was reset every 24h and never expired.
  restic then failed six nights running (a new stack's root-owned data directory) with
  the "no backup in 25h" alarm structurally unable to fire.
- **Why It Happened**: The dead-man was designed and *live-fire tested* on the day it
  was built — but the test pinged and waited for the alarm on a Kuma that had not been
  restarted in between. Two individually sensible decisions (stop the DB owner for a
  consistent copy; watch the backup with a push monitor) were never checked against
  each other, and "green" was read as "healthy" for five weeks when it meant "never
  evaluated". The failure was caught only by an unrelated nightly log triage that
  greps the backup log for an OK line.
- **Solution**: Take the watcher out of the watched job: the backup no longer stops
  Kuma and instead snapshots its database online via SQLite's backup API (read-only
  open, transactionally consistent, integrity-checked). Documented that any Kuma
  restart buys one interval of blindness by design.
- **Preventive Rule**: A watchdog must not be restarted, paused, or otherwise
  disturbed by the process it watches — and "the alarm fired in a drill" only counts
  if the drill included every routine event that touches the watcher (nightly restarts,
  backups, deploys). When a job stops a service to copy its state, check whether that
  service is also monitoring the job. Prefer the online/consistent-copy API of a
  database over stopping its owner whenever the owner has any monitoring role.
- **Similar Situations**: healthchecks-style pings evaluated by a service that the
  deploy pipeline restarts; a log shipper restarted by logrotate right before the
  error it should have shipped; cron-driven backups that bounce Prometheus; any "silence
  means trouble" monitor whose evaluator has a warm-up delay after start.

### LL-0161 — Under `set -u`, a function with an optional argument must read `${1:-}`; and a new alert path is untested until its success path has run end to end

- **Root Cause**: A healthchecks.io ping helper added to a `set -euo pipefail` backup
  script was written `hc_ping() { ... "$url$1" ... }` and documented as taking `""`
  for success. The success call was a bare `hc_ping` with no argument, so `$1` was
  unset and bash aborted the script — after the snapshot was saved, before the success
  ping and the final `OK` log line.
- **Why It Happened**: Only the `/start` and `/fail` variants (which pass an argument)
  were exercised when the dead-man was armed. The crash happened on the last line of a
  cron job whose stderr went to a log nobody read, and the backup itself kept
  succeeding, so it looked like two flaky monitors rather than one bug. Symptoms for
  three days: healthchecks.io DOWN every night (got `/start`, never success — a manual
  ping "fixed" it), and the log-triage monitor reporting "backup NO OK LINE".
- **Solution**: `local suffix="${1:-}"` and use `$suffix` everywhere in the function.
- **Preventive Rule**: In any `set -u` script, every optional positional parameter is
  read as `${N:-}` — including in comparisons like `[ "$1" = ... ]`. When adding an
  alert or heartbeat to an existing job, run the job's *success* path end to end once
  and confirm the receiving side saw the success signal; a dead-man armed on `/start`
  alone will page on the first healthy night. When two monitors disagree with the
  job's own status file, read the job's raw stderr log first.
- **Similar Situations**: optional flags parsed with `$2` in `set -u` scripts; cron
  jobs whose final notification step is the only untested line; any "it recovers when
  I poke it manually" alert — the manual poke is usually doing the step the automation
  crashed before reaching.

### LL-0162 — A plan that dictates complete code can dictate a bug; per-task reviewers approve it because "it matches the brief," so only a whole-branch review against the spec catches it

- **Root Cause**: The expense-tracker Plan 1 (2026-09-25) spelled out every function
  and test verbatim so cheap implementers could transcribe them. Two of those blocks
  were wrong against the spec: card-payment pairing only matched rows already labelled
  `transfer` (so the checking-side payment still double-counted as spending), and the
  spec's `payments_only` card rule had no code at all. All per-task reviews passed —
  each compared the diff to its brief, and the diff matched the brief perfectly.
- **Why It Happened**: A task-scoped review's authority is the brief. When the brief
  is the defect, "spec compliant" means "faithfully reproduced the defect." The plan
  author (me) wrote tests that only covered the happy path the code was designed for,
  so TDD was green by construction.
- **Solution**: The final whole-branch review was dispatched with the *spec* as the
  binding authority and told to probe real-world inputs (an `expense` on the other
  side of a payment, `$(42.10)`, `0.00` in an unused debit column). It found 1
  Critical + 5 Important, all fixed in one wave and re-reviewed.
- **Preventive Rule**: Never skip the whole-branch review because every task review
  was clean — task reviews measure fidelity to the plan, not correctness. Give the
  final reviewer the spec, not the plan, as its authority, and ask it to probe inputs
  the plan's tests never mention. When writing a plan with full code, write at least
  one test per rule from the *spec's* perspective (adversarial input) rather than
  from the code's.
- **Similar Situations**: any generated-code pipeline where the same author writes
  code and its tests; codemods reviewed against the codemod spec instead of the
  program's behaviour; "matches the ticket" approvals when the ticket misdescribed
  the requirement.

---

### LL-0163 — Validate a user-supplied column mapping against the file header before parsing rows

- **Root Cause**: The expense-tracker CSV importer (2026-09-26) let the user name the
  date/amount columns, then read `row[mapping.dateColumn]` for every line. When the
  saved name (`Date`, the form's default) did not exist in a Chase export (`Transaction
  Date`), the lookup returned `undefined` and every one of 108 lines was reported as
  `Unreadable date ""`. The user read this as "my file's dates are broken" and the
  actual mistake (one wrong column name in a one-time setup form) was invisible.
- **Why It Happened**: The per-row parser was written and tested against fixtures whose
  headers always matched the mapping, so "column missing" never appeared as a case. A
  missing key and an unparseable value fell through the same `?? ''` path and produced
  the same message.
- **Solution**: Before iterating rows, compare every mapped column name to
  `parsed.meta.fields`. If one is absent, return a single error on line 1 that names the
  missing column and lists the columns the file actually has, and parse nothing.
- **Preventive Rule**: Whenever code maps user-entered names onto a schema discovered at
  runtime (CSV headers, JSON keys, spreadsheet columns, env vars), validate the names as a
  set against the discovered schema first and fail once at that layer. A per-record
  error path must not be the only place a structural mistake can surface. Write one test
  with a header that does not match the mapping.
- **Similar Situations**: import wizards with a "which column is X" step; config files
  that reference fields by name; any error message that comes out identical N times —
  that repetition is itself the signal that the failure is structural, not per-record.

---

### LL-0164 — "Append at the first blank cell" must key on the identity column, not an optional one

- **Root Cause**: The LNC tracker's `Upsert Firm` n8n workflow (2026-09-27) found the
  row to append a new firm by scanning column A (Priority) from the first data row and
  taking the first blank cell. Priority is optional: rows written by the discovery
  workflow start untriaged with it blank, and archiving a row leaves it blank. Nine
  archived firms therefore looked like empty rows and were silently overwritten by a
  20-firm bulk load. The webhook returned `ok: true, action: "created"` for every one.
- **Why It Happened**: The append logic was written when every row had a priority, so
  "blank A" and "empty row" were the same thing. The schema doc even said "stop reading
  when column A is empty", which encoded the same assumption. No write path compared
  the row count before and after.
- **Solution**: Scan the identity column (Firm Name, column B), which is non-empty for
  every real row, and restore the lost rows from the pre-load snapshot the loader had
  already fetched for dedupe. Log the count before and after every bulk write.
- **Preventive Rule**: Any "find the next free row/slot/id" routine must test the
  column that defines row existence (a primary key or required name), never a field
  that can legitimately be blank. Bulk loaders must snapshot the target before
  writing and assert `after == before + added` afterwards; a per-row `ok` says nothing
  about what was displaced.
- **Similar Situations**: spreadsheet-as-database appends; "next available id" scans
  over sparse id columns; any upsert that decides create-vs-update by looking at a
  nullable field; ETL jobs that treat a null in a non-key column as end-of-data.

### LL-0165 — A stored external id dies when the user cleans up in the source app; declutter must archive, not delete

- **Root Cause**: The LNC tracker stores each firm's Gmail ThreadId (column O) so
  follow-ups and replies go out in-thread. On 2026-09-27 two warm-lead nudges failed
  with Gmail 404s: Jan had deleted those threads to keep an inbox shared with other
  projects readable. The ids were still in the tracker, pointing at nothing.
- **Why It Happened**: The design treated the ThreadId as permanent once written.
  Nothing told the user that inbox cleanup was destructive to the automation, and the
  send path had no fallback when the thread was gone.
- **Solution**: Replied on the original messages still in Sent, which created fresh
  threads, then backfilled the new ThreadIds. Moved the outreach mail under labels and
  told Jan to archive, never delete, once a thread is tracked.
- **Preventive Rule**: When a system stores an id owned by another app (thread, file,
  calendar event, message), write down which user actions in that app invalidate it
  and tell the user at setup. The send path must handle "id not found" with a clear
  failure message and a documented recovery, not a silent retry.
- **Similar Situations**: Drive file ids after a user empties the trash; calendar
  event ids after a manual delete; Slack message timestamps after a channel is
  archived; any CRM row that links to a mailbox object.

### LL-0166 — n8n reports editor and MCP runs as `$execution.mode === 'test'`, not 'manual'

- **Root Cause**: The LNC paced-send workflows skip work outside a Tue–Thu business
  window, with a bypass so a person can force a run for testing. The bypass checked
  `$execution.mode === 'manual'`, which never matched: editor and MCP-triggered runs
  report `'test'`. Scheduled runs report `'production'`.
- **Why It Happened**: The value was guessed from the UI label ("Execute workflow" /
  manual execution) instead of logged from a real run.
- **Solution**: Check `'test'`, and log `$execution.mode` in the node output so the
  next reader sees the real value.
- **Preventive Rule**: Before branching on a platform-supplied enum (execution mode,
  event type, trigger source), print it from one real run of each path and branch on
  the observed values. Never infer an enum value from UI wording.
- **Similar Situations**: webhook event `type` strings; GitHub Actions
  `github.event_name`; cron vs manual flags in any scheduler.

### LL-0167 — Opening balances dated after the tracking start double count the gap

- **Root Cause**: In a personal budget app, card balances were entered on Sep 26 while
  counting started Sep 1. Purchases from Sep 1–26 counted as September spending and
  again as "old debt" paid down in October, understating October's budget by ~$1,650.
- **Why It Happened**: The balance date and the start month were set separately, days
  apart, with no check that they meet.
- **Solution**: Re-date each balance to one day (amount = the app's own computed balance
  for that day, so nothing owed changes) and start counting the day after.
- **Preventive Rule**: Any ledger with an opening balance must start counting the day
  after the balance date. Validate or warn when the two disagree.
- **Similar Situations**: inventory opening stock vs first import; loan principal vs
  first payment; migration cut-over dates between two systems.

### LL-0168 — `cp` of a live SQLite database in WAL mode can come out empty

- **Root Cause**: An audit copied `expenses.db` with `cp`; the copy had no rows because
  recent writes lived in `expenses.db-wal`.
- **Solution**: `VACUUM INTO '/path/copy.db'` from a read-only connection (or the
  SQLite backup API) produces a consistent single-file copy.
- **Preventive Rule**: Never copy a live SQLite file with `cp`; use `VACUUM INTO` or
  the backup API, then sanity-check a row count before trusting the copy.
- **Similar Situations**: backups of any running app using SQLite (Kuma, n8n, Home Assistant).

### LL-0169 — A test "proves" a React Router 7 navigation with an element that was already on screen

- **Root Cause**: An expense-tracker test saved offline, awaited the toast and then an
  offline banner, then synchronously asserted the Add screen was gone. React Router 7
  applies every navigation inside `startTransition` (low priority), while the toast is
  an urgent update; and Testing Library turns off the act environment while `findBy*`
  waits, so the transition render is time-sliced. The banner lives in the shared shell
  and was already visible on the old screen, so awaiting it proved nothing. Under
  full-suite CPU load the old screen was still up right after the toast 7/12 times,
  and the test failed about 1 run in 8.
- **Solution**: Wait for the navigation outcome itself:
  `await waitFor(() => expect(screen.queryByRole('button', { name: 'Save' })).toBeNull())`.
  Full suite then passed 15/15.
- **Preventive Rule**: After an action that navigates, assert the new state with
  `waitFor`/`findBy*` on something unique to the destination or the absence of the
  source — never a synchronous check, and never an element that lives in a shared
  layout. Reproduce a "flaky" test under full-suite load before blaming the environment.
- **Similar Situations**: any React 18+/19 app where state changes run in transitions
  (router navigation, `useTransition`, `useDeferredValue`); tests that pass alone but
  fail in the full suite.

### LL-0170 — A small model ignores the prompt's "never flag X" list; enforce exclusions in code after the model answers

- **Root Cause**: The nightly log-triage prompt told llama3.1:8b that Syncthing peer
  reconnects, deprecation notices and similar items "must NEVER be listed as concerns".
  The model listed them anyway on most mornings, so the verdict ladder (LL-0141) kept
  returning REVIEW and the phone got a needless push nearly every day. The collector
  even labelled the Syncthing line "routine" in the payload; the model still flagged it.
- **Why It Happened**: An exclusion in a prompt is a request, not a constraint. Small
  models pattern-match "this line contains *failed*" more strongly than a negative
  instruction several hundred tokens away. LL-0141 capped the model's authority over
  numbers, but its qualitative concerns still went straight into the verdict.
- **Solution**: The code step that builds the push now drops any concern matching a
  short list of narrow routine regexes (`hello exchange|peer reconnect`, `deprecat`,
  `python task runner`, `ufw|firewall`, `context size too large`) before choosing the
  verdict, and appends "N routine notes filtered" so suppression stays visible. The
  patterns are deliberately narrow — "syncthing folder errors" still surfaces. 15 test
  cases, including that morning's verbatim model output.
- **Preventive Rule**: Treat every "never mention / never flag" instruction to a model
  as advisory. If an exclusion matters, enforce it in code on the model's output, keep
  the filter narrow, make what it removed visible, and test it with the model's real
  wording.
- **Similar Situations**: LLM classifiers that must skip known-benign categories;
  summarisers told to omit PII or specific topics; agents told never to call a tool;
  any "do not" rule whose violation has a cost.

### LL-0171 — A `/path` link without its trailing slash can be bounced to plain `http` by the app behind a TLS proxy

- **Root Cause**: The Homarr tile for the LNC dashboard pointed at
  `https://host.ts.net/lnc`. The app's nginx (plain HTTP behind `tailscale serve`)
  answered with `301 Location: http://host.ts.net/lnc/` — an absolute redirect built
  from its own scheme — and the browser landed on whatever served plain port 80
  (n8n). With the trailing slash the same URL returned 200 directly.
- **Why It Happened**: nginx adds the slash to directory requests with an absolute
  `Location` header, using the scheme it sees (`http`), not the one the client used
  through the TLS-terminating proxy. The tile had been checked by eye, never fetched.
- **Solution**: Changed the tile link to `…/lnc/`. Alternatives when you own the app:
  `absolute_redirect off;` in nginx, or have the proxy pass `X-Forwarded-Proto` and
  rewrite redirects.
- **Preventive Rule**: Link sub-path apps with the trailing slash, and verify every
  dashboard/bookmark link with `curl -sIL` (watch for a scheme change in a `Location`
  header) rather than trusting that the page "is there".
- **Similar Situations**: any app mounted under a path behind Tailscale serve, Caddy,
  Traefik or a cloud load balancer; health-check URLs that silently follow a redirect
  to a different service.

### LL-0172 — Alert dedup keys that are never forgotten silently suppress a recurring failure

- **Root Cause**: The EmberPrep ops dashboard pushed each red item once, deduped on
  `source + exact text` in a persistent `alerts_sent` table — and never removed a key.
  When a Resend API 500 hit, the operator got one push and no follow-up when it
  cleared; worse, the identical failure returning weeks later would have matched the
  old key and never paged at all.
- **Why It Happened**: "Notify once" was implemented as "remember forever". Dedup was
  designed for the stuck-failure case and the recovery path was never modelled, so no
  test covered fail → recover → fail again.
- **Solution**: Each pass compares stored keys with the current red items. A key whose
  item has cleared gets one `Resolved: <text>` push and is deleted (only after the
  push succeeds, so a failed push retries). A key superseded by the same kind of alert
  with new numbers (drift -12 → -40, 3 → 5 bounces) is dropped silently — announcing
  it as resolved would be false. Deploying it onto an old DB sends one burst of
  "Resolved" for every stale key; prune or accept that.
- **Preventive Rule**: Any alert dedup store needs an exit: clear the key when the
  condition clears, and test the fail → recover → same-fail sequence. Pair it with a
  per-source staleness threshold scaled to each collector's cadence (≈2× interval) —
  a fixed 2 h cutoff flagged a 6-hourly check as stale for 4 of every 6 hours.
- **Similar Situations**: Kuma-style monitors, n8n error notifiers, cron health
  pings, any "alert once" table or Redis set; dashboards mixing fast and slow
  collectors under one stale threshold.

### LL-0173 — A poll trigger's "always one item" assumption breaks when your own automation starts writing to the polled feed

- **Root Cause**: An n8n Gmail poll trigger (every 5 min, no label filter) fed a
  Code node that read `$input.first()` to find the sender of an inbound reply and
  log it against a CRM row. For months each poll almost always held one message,
  so it worked. Then the same system began sending outreach email itself from that
  mailbox. A poll now held the system's own outgoing message *and* a prospect's
  reply; the node read only the first (self-sent) one, matched no row, and dropped
  the reply. The run still reported success, and a second workflow (reply
  classifier + phone push) handled the reply correctly, which hid the gap: only
  the "last inbound date" column stayed blank.
- **Why It Happened**: The single-item assumption (the LL-0006 mechanism) was
  never wrong in testing because the feed's volume and composition were set by
  outside senders. Adding automated sending changed what the trigger returns
  without touching that workflow, so nothing prompted a re-check.
- **Solution**: Loop `$input.all()` in the extract and match nodes, skip messages
  labelled `SENT` or sent from the system's own address, and set the shared
  lookup node (sheet read) to execute once. Verified by replaying the exact failed
  execution's trigger output through the new code locally before publishing.
- **Preventive Rule**: Any node downstream of a poll/batch trigger must handle
  0..N items and must filter out events the system itself produced. When you add
  a component that writes into a feed something else polls (sending from a
  watched mailbox, posting to a watched channel, inserting into a watched table),
  re-check every consumer of that feed for single-item and self-event assumptions.
  Debug a "missed event" by opening the poll execution and counting trigger items
  before suspecting the downstream path the user touched.
- **Similar Situations**: Gmail/IMAP pollers watching a mailbox that also sends;
  Slack bots reacting to channel messages they also post; DB-change triggers on
  tables the workflow writes to; webhook receivers that can get batched
  deliveries. See LL-0006 for the Code-node execution-mode mechanism.

### LL-0174 — Clearing a "done" stamp to mean "undone" re-arms every job that reads empty as "not yet done"

- **Root Cause**: A waitlist row's `invited_at` was one-way until a Revoke button
  learned to reset it to empty so a person could be re-invited. A daily
  auto-invite cron selected every row with an empty `invited_at`, so revoking
  three test participants queued them for fresh invites at the next 14:00 run.
  Caught about 80 minutes before it fired.
- **Why It Happened**: "Empty means not done yet" was safe while the field only
  moved one way. The Revoke feature quietly gave empty a second meaning ("done,
  then deliberately undone"), and the cron, built months later, never knew.
- **Solution**: Revoke now deletes the row instead of resetting it; a revoked
  person rejoins through the form. The three rows were deleted by hand before the
  cron ran.
- **Preventive Rule**: When a field goes from one-way to resettable, list every
  reader that treats its empty value as "to do" (crons, dedupe queries, "since X"
  filters) before shipping the reset. If "undone" must differ from "never done",
  give it its own state or remove the record; don't reuse empty.
- **Similar Situations**: soft-deleting by clearing `processed_at`; resetting
  `sent_at` to resend; un-archiving by clearing `archived_at` while a cleanup job
  archives anything where it is empty.

### LL-0175 — Resend replaces a custom Message-ID, so you can't pre-set the ID you'll later reply to

- **Root Cause**: To thread a follow-up under a first email, the plan was to set
  our own `Message-ID` header on the first send and reuse it later in
  `In-Reply-To`. A test send showed Resend (via SES) replaced it with its own ID.
  Only Resend's API returns the real one, and only to a full-access key; the
  automation's key was send-only.
- **Why It Happened**: "Custom headers are supported" was read as including
  `Message-ID`. Providers reserve that header.
- **Solution**: For emails already sent, fetch the real `message_id` once with the
  full-access key and store it with the contact. For future sends from the
  send-only key, thread by `Re: <subject>` alone (Gmail and Outlook group it in
  most cases) and write that limit down.
- **Preventive Rule**: Before designing threading or reply matching around an
  outbound email provider, send one test and read back what the provider actually
  stored (`message_id`, headers). Don't assume a custom `Message-ID` survives.
  Store the provider's ID at send time if you'll need it later.
- **Similar Situations**: SendGrid, Postmark and SES-backed senders; any "reply
  in-thread later" feature; matching inbound replies by `In-Reply-To`.

### LL-0176 — A test email from your own domain to your forwarded address never arrives, so it can't prove an inbox watcher works

- **Root Cause**: To test a Gmail reply watch, a fake reply was sent from
  `replytest@<domain>` to `jan@<domain>`, which Cloudflare Email Routing forwards
  to Gmail. Resend reported "delivered", but the message never appeared in Gmail,
  not even in Spam, so the watcher saw nothing and for ten minutes it looked like
  a watcher bug.
- **Why It Happened**: "Delivered" only meant the domain's mail server accepted
  it. Somewhere in the forwarding chain, mail from the domain to itself was
  dropped silently (likely a DMARC or loop check). Real outside senders were
  unaffected.
- **Solution**: Re-tested with an email from an outside address (a personal
  Yahoo account); the watcher caught it within one 5-minute poll.
- **Preventive Rule**: Test inbound-mail automation with a message from an
  outside domain. When a test email "disappears", search the target inbox
  (including Spam and All Mail) before debugging the automation. "Delivered" on
  the sender's side proves nothing about forwarded mailboxes.
- **Similar Situations**: Cloudflare Email Routing, Google Workspace aliases, any
  forward-to-Gmail setup; testing support-inbox bots or reply parsers.

### LL-0177 — A home server that hard-freezes stays dead for hours: Linux won't reboot itself by default, and a 3-hour dead-man grace never fires for a 2.5-hour outage

- **Root Cause**: The EliteDesk froze completely at 05:12 UTC. The journal just
  stops: no shutdown, no OOM, no lockup or driver errors, empty pstore. It sat
  frozen until someone power-cycled it 2.5 hours later. The healthchecks.io
  dead-man (10-minute period, 3-hour grace) never alerted, and the month still
  showed "All good".
- **Why It Happened**: Ubuntu ships `kernel.panic=0`, `softlockup_panic=0` and
  `hardlockup_panic=0`, so a lockup leaves the box frozen forever. It also
  blacklists the Intel `iTCO_wdt` hardware-watchdog driver, so systemd had no
  watchdog to arm. The grace window had been set to avoid noise and was longer
  than a realistic outage, so the alert could never fire.
- **Solution**: Added `/etc/sysctl.d/90-lockup-reboot.conf` (softlockup_panic=1,
  hardlockup_panic=1, panic=10). Loaded `iTCO_wdt` via
  `/etc/modules-load.d/watchdog.conf` and added a systemd `system.conf.d`
  drop-in (RuntimeWatchdogSec=60s, RebootWatchdogSec=10min), then confirmed
  `/sys/class/watchdog/watchdog0/state` = active. Cut the dead-man grace to
  45 minutes.
- **Preventive Rule**: Every unattended Linux box gets panic-on-lockup sysctls
  plus an armed hardware watchdog on day one. Check with
  `sysctl kernel.panic` and `ls /dev/watchdog0`. Size dead-man grace windows
  against the shortest outage you'd want to hear about, not against noise.
- **Similar Situations**: Mini PCs and NUCs running Docker stacks, Raspberry Pi
  servers, any headless box far from its owner; Uptime Kuma or other monitors
  hosted on the machine they watch.

### LL-0178 — Bank exports reword lines they already sent, so description-based import ids let the same money in twice

- **Root Cause**: A budget app's CSV import skipped a row when its external id (a hash
  that includes the description) was already stored. Chase sent the same Oct 1
  paychecks and Spotify charge in two exports with different wording
  ("ORIG CO NAME:DFAS-CLEVELAND…" vs "DFAS-CLEVELAND NAVY ACT…"). The second import
  saw new ids and added $15,073.80 of pay that never arrived.
- **Why It Happened**: Banks rewrite descriptions between a pending and a posted
  export, and between export formats. The only other duplicate check compared imports
  with hand-typed lines, not with earlier imports.
- **Solution**: Added a `repeat` flag: a row with the same account, type and amount, and
  a date within ±1 day of a line from an earlier import, starts unchecked with "already
  imported? same date and amount". One old line covers one new row, so genuine
  identical twins can still be ticked.
- **Preventive Rule**: Never treat a description-derived hash as the identity of a bank
  transaction. Back it with an amount + date + account check against earlier imports,
  and warn rather than silently insert or silently drop.
- **Similar Situations**: OFX/QFX re-downloads, PayPal and Venmo exports, card issuers
  that append merchant city or FX details later, any "import the last 90 days again"
  workflow.

### LL-0179 — A "mark as paid" tap posts the line with the tap's date, so the bank import later misses it

- **Root Cause**: The rent and mortgage reminders went overdue. Tapping "received" posted
  them dated Oct 5, the day of the tap. The bank's real lines (Sep 30, Oct 1) arrived by
  CSV the next day. Import matching only looked at still-*expected* lines (±5 days) or
  typed lines (±3 days, exact amount), so both copies stayed and October counted the
  mortgage twice.
- **Why It Happened**: The confirm action changed the line's status but kept it looking
  like any other typed purchase. The matcher had no idea it stood in for a scheduled bill
  that the bank would report on its own date.
- **Solution**: The import treats a typed, posted line linked to a recurring item like an
  expected one. A bank line within 7 days and 5 % replaces it (soft-delete, so undo
  restores it). Rent's recurring day also moved to when the wire actually lands (28th).
- **Preventive Rule**: When a user confirms a scheduled item by hand, keep its link to the
  schedule and let the authoritative feed (bank import or sync) replace it later. Size
  the match window to the confirm delay, not to bank posting lag.
- **Similar Situations**: "mark invoice paid" before the payment-processor webhook,
  manual timesheet approval before a payroll export, delivery "received" taps before a
  carrier scan.

### LL-0180 — A duplicate-suspicion rule that looked right on paper flagged 5 of 5 real lines wrongly; replay on a copy of live data before shipping

- **Root Cause**: The spec for a "possible doubles" list paired two lines on the same
  account within 3 days and 25 % of the amount. Every unit test passed. A replay against a
  copy of the live database (already cleaned that morning, so the right answer was zero)
  flagged five pairs, all different purchases: Wendy's vs NEX, Amazon vs a Venmo
  breakfast, two different PayPal payees, and more.
- **Why It Happened**: The tolerance came from the one example it had to catch ($79 vs
  $97.77). The tests were written from the same examples, so they could not show how
  dense real spending is: a household makes several similar-sized purchases on the same
  card every few days.
- **Solution**: Typed lines now pair within 5 %, or within 25 % only when the
  descriptions share a 4+-letter word. Two imported lines pair only at equal amounts. The
  replay then showed 0 pairs on the clean data and exactly the intended pair after
  re-importing the problem file. The copy came from streaming `expenses.db` and
  `expenses.db-wal` out of the container side by side (read-only on the server). Opening
  the pair locally checkpoints it (see LL-0168).
- **Preventive Rule**: Before deploying any heuristic that flags or merges user data
  (duplicates, categories, matching), run it read-only over a copy of real data. Check
  both directions: the known-bad cases are caught, AND a known-clean slice produces
  (almost) nothing. Treat "fires on clean data" as a failing test.
- **Similar Situations**: fraud or anomaly alerts, auto-categorisation rules,
  contact or lead dedupe, fuzzy matching of payments to invoices, alert thresholds in
  monitoring.

### LL-0181 — A weekly dependency audit caught a critical RCE, but nothing proposed the fix; turn on Dependabot security updates and audit daily

- **Root Cause**: The NCLEX platform's scheduled "Security audit" workflow (pip-audit +
  `npm audit`) ran only on Mondays. On 2026-10-05 it failed on a critical Next.js RCE
  (GHSA-vcvr-r3jv-pc5j, in `next/og` ImageResponse, which the site's
  `opengraph-image` route used) plus 13 PyJWT advisories in the library that verifies
  every login. The fix was a patch bump of each, but it shipped two days later, only after
  the owner noticed the failure email and asked.
- **Why It Happened**: The audit was built to *detect*, not to *fix*. Dependabot alerts
  and security updates were off on all five repos, so GitHub never opened a fix PR. A
  weekly cadence also meant an advisory published on a Tuesday could sit for six days
  before any run saw it.
- **Solution**: Bumped next 16.3.5 → 16.3.8 and PyJWT 2.13.0 → 2.15.1 (PR #83; CI's full
  backend suite against Supabase was the real gate, because local tests had no database).
  Then turned on Dependabot alerts + security updates (`PUT repos/{r}/vulnerability-alerts`,
  `PUT repos/{r}/automated-security-fixes`). Moved the audit to daily and added a
  `pull_request` trigger on the dependency manifests, so Dependabot's own PRs are audited
  before merge (PR #84).
- **Preventive Rule**: Every deployed repo gets three things: (1) Dependabot alerts and
  security updates on, so a fix PR shows up without anyone asking; (2) a scheduled audit
  that runs *daily*, which costs nothing when clean; (3) the same audit on any PR that
  touches a lockfile or requirements file. Skip routine version-update PRs on solo
  projects (noise), and leave auto-merge off unless the owner opts in.
- **Similar Situations**: any repo with a scheduled scan that only emails on failure
  (secret scanning, licence checks, container image CVEs, uptime probes). The other four
  repos here (`lnc-ops`, `-AI-EOS`, `Task-command`, `Task-tracker`) got Dependabot alerts +
  security updates the same day (2026-10-07). They have no daily audit workflow, because
  GitHub's alerts are enough for them.

### LL-0182 — A reply matcher keyed only on sender address would have dropped a CC'd colleague's reply; fall back to the thread ID

- **Root Cause**: Two n8n workflows (reply auto-log and reply triage) matched each inbound
  email to a CRM row only by looking up the sender in the row's Email column. When a
  managing partner looped three colleagues into a live thread, any reply from those
  colleagues would have been dropped silently: no tracker update, no phone alert.
- **Why It Happened**: The matcher assumed the person emailed is the person who answers.
  Assistants, paralegals and CC'd colleagues break that. The workflows already extracted
  the message's thread ID but never used it.
- **Solution**: Match by sender first, then fall back to the thread ID stored on the row.
  Exclude bounce notices (mailer-daemon/postmaster), no-reply senders and the user's own
  mail from the fallback, because a delivery-failure notice lands in the firm's thread and
  would otherwise count as a reply. Tested offline against live tracker data before
  publishing.
- **Preventive Rule**: Any inbound-mail-to-record matcher uses two keys: sender address
  and thread/conversation ID. The thread fallback always excludes system senders.
- **Similar Situations**: support-ticket intake, recruiting pipelines, any CRM auto-logger
  where a third party can reply on someone's behalf.

### LL-0183 — An LLM research agent told to "be thorough" quit after 11 searches; enforce the effort floor in the harness from measured tool counts, not from the prompt

- **Root Cause**: A scheduled lead-research job (`claude -p` on a home server, project
  lnc-ops) was asked for "up to 30" firms in a metro area and told in its prompt to
  "search every town, several phrasings per town; stop only when you have N fits or have
  genuinely run out." It ran 11 web searches, declared the region exhausted, and returned
  13 candidates, of which 3 were usable. The wrapper accepted the run because the CLI
  reported a clean `end_turn`.
- **Why It Happened**: "Up to N" plus "don't pad with weak fits" reads as permission to stop
  early, and the agent's own judgement of "run out" was the only stopping condition.
  Thoroughness instructions in a prompt are advisory; nothing outside the model checked
  them. A second cause hid inside the same result: 10 of the 13 finds were dropped because
  the email fallback only knew one state's bar directory, so a low count can mean "stopped
  early" and "couldn't use what it found" at once. Read the raw output before tuning.
- **Solution**: The wrapper now measures effort itself: it sums `webSearchRequests` across
  `modelUsage` in the CLI's JSON result (the agent's claimed count is only a fallback). If
  the run returned fewer than the requested items AND fewer than a floor of 25 searches, it
  resumes the same session (`claude -p "<keep going: N done, M left>" --resume <session_id>`)
  and asks for one complete JSON answer covering old and new results, up to 3 passes and
  within the original overall timeout. A failed resume keeps the previous pass's results
  instead of failing the job. The summary pushed to the user now reports the search count.
- **Preventive Rule**: When an unattended agent's output quality depends on effort (searches,
  pages read, files checked), define a numeric floor, measure it from the harness's own
  usage/tool counters, and enforce it with a resume loop, never with prompt wording alone.
  Report the measured effort alongside the result so a short run is visible.
- **Similar Situations**: research/lead-generation agents, code-search or audit agents told to
  "check every file", eval graders, any `claude -p` / Agent SDK job whose result is accepted
  on `end_turn`. Related: never trusting a subagent's self-reported *results* (see the
  worktree/self-report entries above); this is the same rule applied to *effort*.

### LL-0184 — An out-of-office auto-reply was logged as a real reply, which silently ended a prospect's follow-up sequence

- **Root Cause**: An n8n reply auto-logger (project lnc-ops) set a CRM row to `Replied`
  for any inbound email from a tracked address. Setting `Replied` stops the automated
  follow-up sequence. An attorney's out-of-office answer, arriving 6 seconds after a
  follow-up went out, flipped him to `Replied`; the dashboard then asked "Interested or
  Not Interested?" (the only two choices) and he was marked Not Interested. He had never
  answered, and he would have received no further emails.
- **Why It Happened**: The logger's filter excluded bounce notices and no-reply robots but
  not auto-replies, which come from the person's real address. A separate LLM triage step
  did classify the message correctly as OUT_OF_OFFICE, but it was advisory and read-only, so
  the state change had already happened in a different workflow that never consulted it.
- **Solution**: The logger now skips auto-replies (subject: "Out of Office", "Automatic
  reply", "Auto-Reply", …; first lines: "I am out of the office", "on vacation", …) before
  any status change or last-contact stamp. The triage step also reads the return date
  (several date formats, weekday words, "next week") and writes a hold that the follow-up
  sender respects; with no usable date it holds 14 days, 28 if a second away message
  arrives within 45 days. The wrongly closed record was reset by hand.
- **Preventive Rule**: Any automation that changes a record's state because "they wrote
  back" must first filter automatic replies (out-of-office, auto-acknowledgements, bounces,
  no-reply senders). When one workflow classifies messages and another changes state, the
  state-changing one must apply the same filter itself; don't assume the classifier ran
  first. Never offer a binary human choice (Interested / Not) for a message that isn't a
  human reply.
- **Similar Situations**: CRM and outreach auto-loggers, support-ticket "customer
  responded" triggers, recruiting pipelines, SLA timers that stop on reply, any sequence
  tool (Mailchimp/Lemlist-style) that ends on first inbound message. Related: LL-0182
  (reply matching by thread ID; same workflows).

### LL-0185 — A research agent's "nothing found" was really "couldn't open the source", because a half-browser User-Agent and a Google Drive link both returned HTML instead of the report

- **Root Cause**: An unattended `claude -p` research run (project NCLEX AI Platform, "Find
  schools") returned zero results for Colorado. The state board's page answered 403 to the
  agent's page fetcher and to the run's own PDF tool, which sent the short User-Agent
  `Mozilla/5.0 (X11; Linux x86_64)`. A full Chrome string got 200. Behind that page, the
  reports themselves were Google Drive `file/d/<id>/view` links, which return an HTML viewer,
  not the PDF. The agent then tried `curl`, which the run's tool allowlist refuses by design,
  and gave up with an empty list.
- **Why It Happened**: The tool already "sent a browser User-Agent", so blocking looked
  ruled out; but some WAFs score the whole string, and a truncated one reads as a bot. The
  tools also assumed every URL was the file itself, so an HTML page could only fail in the
  parser. Worst, the empty result had the same shape as a genuine "no program qualifies",
  so it would have been recorded as a real negative if nobody had read the notes.
- **Solution**: A shared stdlib fetch helper for the run's allowed tools: a full browser
  User-Agent; Drive `file/d/<id>/view` and `open?id=` rewritten to
  `uc?export=download&id=<id>&resourcekey=<key>` (Sheets to `export?format=xlsx`); and when
  the response is HTML, print the page's links (`text | absolute url`) instead of failing,
  so the agent can find the report through a tool it is allowed to run. The allowlist was
  not widened. The retry read both PDFs and found a qualifying school. The dashboard now
  tells "couldn't read the source" apart from "none fit" and offers a retry only for the
  first.
- **Preventive Rule**: For agents that read public data, give the allowed fetch tools a
  complete, current browser User-Agent, handle "share/view" links from Drive, Dropbox,
  OneDrive or SharePoint, and make an HTML response yield its links rather than an error.
  Make the agent report *why* a result is empty, and keep "source unreadable" a separate
  outcome from "no matches" everywhere downstream. Never treat an empty result as a
  negative without that reason.
- **Similar Situations**: government and university sites behind WAFs; reports posted as
  Drive/Box/Dropbox share links; agents whose sandbox forbids curl/wget; scrapers that
  record "0 results" when a page changed layout or returned a captcha. Related: LL-0145
  (a 403 from an edge proxy is not a permissions answer), LL-0183 (enforce research effort
  from counters, not prompt wording).

### LL-0186 — A hardware watchdog that shows "active" may never reset the machine, and BIOS "restore on power loss" can silently be Off: prove both with a real crash and a real cord-pull

- **Root Cause**: After a hard freeze (LL-0177), the Intel iTCO watchdog was enabled on a home server (HP EliteDesk 800 G6, Ubuntu). Two days later it froze again and stayed dead for 3 hours. Two separate faults: (1) Ubuntu ships `/lib/modprobe.d/blacklist_linux_<kver>.conf` that blacklists `iTCO_wdt` (and most `*_wdt` drivers), and `systemd-modules-load` honours the blacklist, so `/etc/modules-load.d/watchdog.conf` did nothing after the first reboot. It had only worked because it was modprobe'd by hand. (2) Even when loaded and "active", a deliberate crash test (kdump unloaded, `kernel.panic=0`, `echo c > /proc/sysrq-trigger`) left the box hung for 12+ minutes: this HP firmware does not let the TCO timeout reset the board. Separately, the BIOS "After Power Loss" was "Power Off", although an earlier note claimed cold-boot recovery was proven.
- **Why It Happened**: "Watchdog active" in sysfs and "systemd is pinging it" were taken as proof of recovery. Nothing had actually tested that the hardware performs the reset, or that config survives a reboot. The power-loss behaviour was recorded from memory, not re-read from the firmware.
- **Solution**: Load the module from a oneshot unit (`ExecStart=/usr/sbin/modprobe iTCO_wdt`, `DefaultDependencies=no`, `WantedBy=sysinit.target`); an explicit modprobe by name ignores the blacklist. Proven across a reboot. The crash test showed it still can't reset this board, so automatic recovery from freezes moves to an external smart plug power-cycled on heartbeat loss. Set After Power Loss = Power On at the console (F10); Linux `hp-bioscfg` could READ all 234 BIOS settings but writes failed with `hp_bioscfg: Returned error 0x4, "Invalid command type"`. Then a real cord-pull drill confirmed the box boots by itself (back in ~50 s).
- **Preventive Rule**: A recovery mechanism isn't in place until it has been triggered for real: (a) reboot and re-check that it's still loaded, (b) crash the machine on purpose with the software rescue paths (kdump, panic=N) disabled, and (c) pull the power cord. On Ubuntu, never use modules-load.d for a `*_wdt` driver without checking `/lib/modprobe.d/blacklist_linux_*.conf`. Re-read firmware power settings (`/sys/class/firmware-attributes/*/attributes/`) instead of trusting notes. The Intel AMT "OS Watchdog" in HP BIOS is not a substitute: per kernel mei docs it only raises an event, it doesn't reset the platform.
- **Similar Situations**: any self-hosted box relying on iTCO/sp5100_tco/AMT watchdogs; mini PCs (HP, Dell, Lenovo) with vendor BIOS that may ignore TCO resets; NAS or Proxmox hosts where "restore on AC loss" resets after a BIOS update. Related: LL-0177.

### LL-0187 — A user's "post them all" did not stop the agent's permission check from blocking clicks and keystrokes partway through a long run of social posts, and a blocked line-break left a garbled comment in the box

- **Root Cause**: In project NCLEX AI Platform, Claude Code drove the user's logged-in Facebook through the desktop app's browser pane to place 4 group posts and 10 comments the user had read and approved. The auto-mode permission check ("Unrequested Commit in a Connected App") blocked one click before the user said "post them all". After that it still blocked random later actions: a click that focuses a comment box, and two `shift+Enter` presses in the middle of a comment. Each comment was built from about 10 separate actions (type a line, press shift+Enter, type the next line), so every comment had about 10 chances to be blocked. When the line breaks were blocked, the typing that followed still landed. The comment box ended up with point 2 missing and two paragraphs run together, one click from being published.
- **Why It Happened**: The check judges each action on its own, so approval given in chat does not reliably carry over to the 40th action of a run. Splitting a multi-line comment into many small actions multiplied the places it could stop. A blocked action in the middle of a text field is worse than one at the start, because the actions on either side of it still run.
- **Solution**: Screenshot the field before every submit (the garbled comment was caught that way). Clear a partial draft (`cmd+a`, Delete) instead of sending it. Retype with fewer actions: numbered points inline as "(1) … (2) … (3) …" in one `type` call, then one paragraph break before the closing line. That cut each comment from about 10 actions to 3, and the retry went through. When the check kept blocking, the agent stopped, posted nothing more, and gave the user the remaining drafts as copy-paste text with links to the threads.
- **Preventive Rule**: When an agent publishes to an outside service through browser automation: (1) build each item from as few actions as possible; (2) screenshot and check the full content before the action that publishes it; (3) if anything is blocked partway through an item, clear that draft instead of sending it, and never route around the block (for example with injected JavaScript); (4) after two blocks in a run, stop and hand the user the rest as copy-paste text. Don't promise the user that their approval lets the run finish unattended.
- **Similar Situations**: agents posting comments, replies or DMs through any web UI (Facebook, LinkedIn, Reddit, forum software); filling multi-field forms where a blocked keystroke shifts the rest of the input into the wrong field; any long run of actions that change outside state behind a per-action approval check. Related: LL-0145 (a 403 from an edge proxy is not a permissions answer).

### LL-0188 — Pi-hole blocked ads through the router, but devices also got an unfiltered IPv6 DNS server from the ISP modem through the router's IPv6 pass-through

- **Root Cause**: A Pi-hole was set as the first DNS server on a NETGEAR Orbi (with a public resolver second, so a server outage only un-blocks ads). IPv4 lookups were blocked correctly. But the ISP's FRITZ!Box in front of the Orbi advertised itself as an IPv6 DNS server (RDNSS in router advertisements), and the Orbi's IPv6 "pass-through" carried that announcement to every device. Devices used both servers, so some lookups skipped Pi-hole. The FRITZ!Box was ISP-locked, so its setting could not be changed.
- **Why It Happened**: The check stopped at "a blocked domain returns 0.0.0.0 through the router". Nobody listed every DNS server the clients actually received. Notes also called the router "OpenWRT" from an earlier guess; probing the admin pages showed an Orbi and a FRITZ!Box.
- **Solution**: Listed the DNS servers on a client (`resolvectl status` / `scutil --dns`), found an IPv6 one, matched its MAC (`ip -6 neigh`) to the modem's vendor, queried it directly for an ad domain (it answered with real IPs), then disabled IPv6 on the Orbi. Re-tested: the modem's DNS no longer answered. Also added Pi-hole local records for the router's own login name (orbilogin.com), which only resolves to the router when the router answers the lookup itself.
- **Preventive Rule**: After pointing a network at a filtering DNS, list every DNS server each kind of client receives (IPv4 DHCP and IPv6 RA/DHCPv6), query each one directly for a blocked domain, and identify routers by probing their admin pages, not by notes. Test the fallback by stopping the filter. A router's own "login name" usually needs a local DNS record once lookups go upstream.
- **Similar Situations**: AdGuard Home / NextDNS / Pi-hole behind ISP CPE (FRITZ!Box, Livebox, Speedport); double-NAT homes; mesh systems in AP or pass-through mode; Apple devices preferring IPv6 DNS.

### LL-0189 — An update checker stayed silent for two weeks about 12 new Homarr releases: its version detection broke when the vendor re-published image tags, and a phone-message filter dropped the only warning

- **Root Cause**: The weekly checker identified Homarr's running version by matching the image digest against registry tags, because the image itself labels its version "main". (1) It only tried the 8 newest tags, and Homarr shipped 12 in two weeks. (2) Worse, the vendor re-published its release tags with new digests, so the running image matched no tag at all. The checker then raised a vague "could not identify the running version" finding, and (3) the phone-message builder dropped every finding containing " -> " (assumed to be a version line already listed elsewhere); that finding's prose said "older than that window -> an update is pending". The user noticed "8 updates available" in Homarr's own menu.
- **Why It Happened**: Digest matching assumes tags are immutable; they are not. The duplicate filter matched any arrow, not the specific "X.Y.Z -> X.Y.Z" structure. No test checked that a non-version finding containing an arrow still reached the user.
- **Solution**: Read the version from the artifact itself: the built Next.js bundle inlines the app's package.json as `name:"homarr",version:"X.Y.Z"` (2.x: JSON text with quotes; the on-disk package.json says 0.1.0). Kept the digest match only as a fallback. Narrowed the filter to the version arrow (`[0-9] -> [0-9]`). Added regression tests for both, mutation-checked.
- **Preventive Rule**: Identify a running version from the running artifact (API, `--version`, a marker inside the build) before trusting registry digests; treat "couldn't identify" as a loud failure. Any filter that removes "duplicate" lines from an alert must match their exact structure, with a test that an unrelated line containing the same token still gets through.
- **Similar Situations**: images labelled `latest`/`main`; vendors that re-tag or re-sign images (attestations change the index digest); de-duplicating alert lines with substring matches. Related: LL-0185 (keep "couldn't check" separate from "nothing found").

### LL-0190 — Several things "covered" by updates never updated: third-party apt repos, a count threshold that hid Docker, locally built images and vendor-pinned sidecars

- **Root Cause**: A home server's update tracking covered the main containers, and Ubuntu's unattended-upgrades handled security. An audit found: (1) Docker and Tailscale come from their own apt repos, which unattended-upgrades never applies; the checker's "N packages pending" finding stayed silent at 9 because its threshold was 10. (2) Two apps built locally from `node`/`python` base images were never rebuilt, so base-image security fixes never arrived. (3) Immich's postgres/valkey were digest-pinned from the official compose at install time; Immich moves those pins in its releases, but only the server/ML images were ever pulled. (4) A Syncthing container on the `:1` tag had sat on the last 1.x release for 4 months while the Mac ran 2.x.
- **Why It Happened**: Coverage was assumed per category ("the OS updates itself", "it's on a floating tag") instead of checked per item. A count threshold meant to reduce noise also hid named, important packages.
- **Solution**: Name Docker/containerd/Tailscale whenever pending, regardless of count. Flag locally built apps for a rebuild when the base tag on Docker Hub was pushed after the app's build AND the app is at least 14 days old (official images re-push every week or two); rebuild with `compose build --pull`, refusing a dirty git checkout and reporting when nothing changed. Compare vendor-pinned sidecars against the official compose file for the running release (a release-asset download, which avoids the rate-limited API). Track major-tag stacks with "latest in this major" plus "newest overall".
- **Preventive Rule**: Periodically list every running image and every apt source, and for each name the mechanism that updates it and the check that would notice if it didn't. Thresholds may batch noise, but never hide named critical components. A floating major tag (`:1`) can quietly reach end of life.
- **Similar Situations**: Docker CE / Tailscale / Grafana / Node apt repos; self-built images on old bases; compose files copied from upstream with digest pins (Immich, Authentik, Supabase); `:1`/`:v2` tags of projects that moved on.

### LL-0191 — Password-free updates for an automation account: one root-owned script, no arguments, installed by the human, run detached

- **Root Cause**: The user wanted an approved "Update server" phone button to run `apt upgrade` without typing a password. Broad NOPASSWD sudo for the automation account would be a full root grant, and an attached ssh session running apt is cut off when the upgrade restarts tailscaled (the session's transport) or dockerd.
- **Why It Happened**: Convenience requests tend to be met with `user ALL=(ALL) NOPASSWD: ALL` or a rule on a script in the user's own repo (which the user can edit, so again full root).
- **Solution**: A script that only runs `apt-get update` and `apt-get -y upgrade` (no dist-upgrade, keeps configs, logs to /var/log), installed root:root 0755 in /usr/local/sbin, plus `/etc/sudoers.d/<name>`: `user ALL=(root) NOPASSWD: /usr/local/sbin/<script> ""` (the `""` allows no arguments), validated with `visudo -cf` before install. The human ran the installer with their own password; the agent did not change sudo rights. Invocations use `setsid -f sudo -n …` and follow the log, so restarting tailscaled/dockerd mid-upgrade cannot kill apt. The first run updated Docker and Tailscale with all containers back.
- **Preventive Rule**: Grant automation root only through a single, argument-less, root-owned script outside any user-writable path, installed by the human, with a one-line undo documented. Run anything that may restart its own transport (VPN, ssh daemon, container runtime) detached, and watch its log rather than the session.
- **Similar Situations**: unattended `apt`/`dnf` from cron or a webhook; agents managing servers over Tailscale/WireGuard; restarting sshd or docker remotely.

### LL-0192 — A post-update health check passed in seconds while Uptime Kuma 2 spent minutes migrating its database with monitoring paused ("DON'T STOP")

- **Root Cause**: The one-tap updater's check after `compose up -d` is "the container is still running after 5 s". Uptime Kuma 1.23 → 2.5 started, passed, and was reported "updated and running"; it then ran an "Aggregate Table Migration" for ~3.5 minutes, logging `[DON'T STOP]` on every line and running no monitors until it finished.
- **Why It Happened**: "Running" was used as a stand-in for "doing its job". Major versions of stateful apps often migrate data in the background after the HTTP server starts.
- **Solution**: Verified by data instead: monitor and notification counts compared with the pre-update snapshot (13/13, 3/3), then waited until the migration log said completed AND fresh heartbeats existed (9 checks, 0 down). Recorded the rule that nothing may restart or roll back Kuma while its log says DON'T STOP; an automatic rollback at that point would put the old version on a half-migrated database.
- **Preventive Rule**: After a major update of a stateful service, confirm it has resumed its real work (new heartbeats, processed jobs, answered queries), not just that the container is up. Before any automatic rollback, check the log for an in-progress migration. Expect a blind window while monitors migrate, and tell the user.
- **Similar Situations**: Kuma 1→2, Immich and n8n database migrations, Grafana/Gitea/Nextcloud major upgrades, any app whose server starts before its migration completes.

### LL-0193 — A fine-grained GitHub token for a bot: no "Checks" permission exists, added permissions save as Read-only, and a hidden prompt doubled the paste

- **Root Cause**: Three separate surprises while giving a home-server bot a fine-grained personal access token to open and merge PRs. (1) The token picker ("Add permissions" on the token edit page) has no "Checks" entry at all; searching "Check" shows "No items available", so `GET /repos/{o}/{r}/commits/{sha}/check-runs` answers 403 for any fine-grained token. (2) A permission added through that picker is saved as **Read-only** by default; the summary line "access to code, metadata, and pull requests" looked right while Contents and Pull requests were read-only, so the bot could read everything and write nothing. (3) The token was saved on the server through `read -rs`, which echoes nothing; it was pasted twice, the file held the token two times back to back (186 bytes), and GitHub answered 401 "Bad credentials".
- **Why It Happened**: Instructions were written from memory of the old permission list. Nothing read the token's real grants back: the UI summary was trusted, and the first runs happened to need only reads, so the read-only grants went unnoticed. The hidden prompt gives no feedback that a paste landed.
- **Solution**: Granted **Actions: Read-only** and switched the bot to `GET /actions/runs?head_sha=<sha>` plus `GET /actions/runs/{id}/jobs`, whose jobs carry the same `name`/`status`/`conclusion` fields as check runs ("Commit statuses" is not a substitute: it reports third-party statuses such as Vercel, not Actions jobs). Set Contents and Pull requests to Read and write explicitly. Trimmed the token file to one copy (a `github_pat_` token is 93 characters). Editing a token's permissions keeps the same token string, so no re-paste was needed.
- **Preventive Rule**: After creating or editing a fine-grained token, probe each grant with a real call before relying on it: a read of the endpoint the job uses, and for write grants a harmless write (`POST /git/blobs` makes a dangling blob). When saving a secret through a hidden prompt, check the saved file's length and that the prefix occurs exactly once. For CI results, read the Actions API with Actions: read, not check-runs.
- **Similar Situations**: Any bot or CI helper driven by a fine-grained PAT (release tooling, auto-merge, dependency bots); a `gh` CLI signed in with a fine-grained PAT, which hits the same 403 on check-runs; GitHub App installations, where the permission list is also curated and changes over time.

---

### LL-0194 — n8n's Read/Write Files node denies every path by default

- **Root Cause**: A workflow that writes Gmail attachments to a bind-mounted
  folder failed with "Access to the file is not allowed." n8n (2.x) only lets
  the Read/Write Files node touch directories listed in
  `N8N_RESTRICT_FILE_ACCESS_TO`; with the variable unset, nothing outside its
  own config dir is writable, and `N8N_BLOCK_FILE_ACCESS_TO_N8N_FILES`
  (default true) blocks that dir too.
- **Why It Happened**: Mounted the volume and assumed a bind mount is enough;
  the restriction is a separate env setting that is not mentioned by the
  node's error.
- **Solution**: Added `N8N_RESTRICT_FILE_ACCESS_TO=/home/node/<folder>` to the
  n8n compose environment (restart required) and gave both containers the
  same uid (1000) so either can write the folder.
- **Preventive Rule**: Any n8n workflow that reads or writes host files needs
  a volume mount **and** the allow-list env var; test with a pinned
  `test_workflow` run that performs the real write before activating.
- **Similar Situations**: Any container tool with a path allow-list
  (n8n, Node-RED, Home Assistant allowlist_external_dirs).

---

### LL-0195 — nginx fails to start when a `proxy_pass` upstream name does not resolve yet

- **Root Cause**: `proxy_pass http://other-container:port/;` is resolved at
  nginx startup; if that container is down or not yet created, nginx refuses
  to start and takes the unrelated static site down with it. A reload after
  editing a bind-mounted config is also required: `docker compose up -d`
  sees no change and does nothing.
- **Why It Happened**: Added a location block for a new optional service to
  an existing nginx container's config.
- **Solution**: `resolver 127.0.0.11 valid=30s; set $up http://name:port;
  rewrite ^/prefix/(.*)$ /api/$1 break; proxy_pass $up;` — a variable makes
  the lookup lazy, so nginx starts regardless and returns 502 only on that
  path. Apply with `docker exec <nginx> nginx -t && nginx -s reload`.
- **Preventive Rule**: When one nginx fronts several containers, always
  proxy optional upstreams through a variable + resolver, and reload
  explicitly after editing a mounted config.
- **Similar Situations**: Any reverse proxy with multiple backends in Docker
  (Caddy and Traefik handle this natively; plain nginx does not).

---

### LL-0196 — `claude -p` keeps transcripts on disk and limits argv size

- **Root Cause**: Running Claude Code headless on sensitive input (medical
  records) would have written the full prompt and reply into
  `~/.claude/projects/<cwd-hash>/*.jsonl` on an unencrypted disk, and a
  prompt passed as an argv string over ~128 KB fails (Linux MAX_ARG_STRLEN).
- **Why It Happened**: The existing drafter pattern passes short prompts as
  an argument and never had to think about where the CLI stores its session.
- **Solution**: Pipe the prompt on stdin (`subprocess.run(cmd, input=prompt)`),
  run with `CLAUDE_CONFIG_DIR` pointing at a fresh mode-700 directory under
  `/dev/shm` (tmpfs) that is also the cwd, and `shutil.rmtree` it in a
  `finally`. Auth still comes from `CLAUDE_CODE_OAUTH_TOKEN` in the env, so a
  fresh config dir needs no login.
- **Preventive Rule**: For any headless LLM CLI run on data that must not
  persist, (1) feed the prompt via stdin, (2) redirect the tool's state dir
  to RAM and delete it, (3) log counts only, (4) write a test that asserts
  the prompt text is absent from argv and the state dir is gone afterwards.
- **Similar Situations**: codex / gemini CLIs, any agent harness that keeps
  session files; shell tools given large inputs (prefer stdin or a temp
  file over argv).

---

### LL-0197 — 87 Dependabot alerts were 4 pinned packages in one service, counted twice, and the riskiest one parsed untrusted email attachments

- **Root Cause**: A FastAPI service pinned exact versions in
  `requirements.txt` (Pillow, PyMuPDF, cryptography, python-multipart) and
  nobody revisited them after the build. `requirements-dev.txt` starts with
  `-r requirements.txt`, so GitHub raised every advisory once per manifest:
  the "87 vulnerabilities, 2 critical" banner was really ~43 advisories
  across 4 packages. Pillow and PyMuPDF were the real exposure, because the
  service opens PDFs and images that arrive as email attachments.
- **Why It Happened**: Exact pins make builds reproducible but freeze
  security fixes; the push banner reads as a scary total and is easy to
  postpone because it doesn't say where the alerts are.
- **Solution**: `gh api repos/<o>/<r>/dependabot/alerts?state=open` grouped by
  manifest + package + `first_patched_version`; bumped each package to the
  highest patched version listed (staying inside the current major line
  when a patch exists there: PyMuPDF 1.26.7, not 2.0); ran the full test
  suite; deployed; checked `pip list` and the imports inside the running
  container; pushed. GitHub's rescan took a few minutes after the push
  (banner and API still showed 87 open right after) and then marked all 87
  fixed.
- **Preventive Rule**: Treat the alert count as noise until it's grouped:
  rank by "does this package parse untrusted input in production" first,
  severity second. Verify the fix where it runs (container), not only in
  the local venv, since the server's Python can differ (3.12 vs 3.14 here).
  In Claude Code auto mode the deploy itself is classified as a production
  deploy and denied; finish the bump, tests and commit first, then ask the
  human once to approve the deploy.
- **Similar Situations**: Any pinned `requirements.txt` / lockfile in a
  long-running self-hosted service; `-r` includes or monorepo manifests
  that duplicate alerts; image/PDF/archive parsers fed by email, uploads or
  scraping.

---

### LL-0198 — "Deployed" was a branch preview: three merges never reached production

- **Root Cause**: Three PRs were merged to `main` in one afternoon and Vercel
  started no production build for any of them. GitHub showed no Vercel
  status at all on the three merge commits, while each PR branch had built
  a READY preview. Production kept serving the morning's build, so a
  student-facing fix and two monitoring changes were reported as "live"
  when they were not.
- **Why It Happened**: "Live" was inferred from a dashboard panel that read
  "latest deploy READY, 0 h old". That was the newest deployment of ANY
  kind, a branch preview, not production. The merge itself and green CI
  were taken as proof of deployment because merges to `main` had always
  auto-deployed before. The gap only surfaced when a brand-new route
  answered 404 in production.
- **Solution**: Listed the project's deployments filtered by target
  production and the merge SHA (Vercel API/MCP `list_deployments`) and found
  none. Triggered a production deployment of the `main` SHA for each
  project, then confirmed by hitting a route that exists ONLY in the new
  code (401 instead of 404).
- **Preventive Rule**: Never call a change deployed until (1) the platform's
  deployment list shows a READY **production** deployment for the exact
  merge SHA, and (2) a request to something only the new code serves gives
  the new answer. A "latest deploy" field, a green CI run or a successful
  merge proves none of this.
- **Similar Situations**: Any git-integrated host (Vercel, Netlify, Render,
  Fly), multiple projects deployed from one repo, dashboards that summarise
  deploys without separating preview from production, and any status
  report written straight after `gh pr merge`.

---

### LL-0199 — A paid API ran dry for a week because its failures were only logged

- **Root Cause**: The AI tutor's Anthropic account ran out of credit. Every
  tutor turn then failed with "credit balance is too low" for about a week.
  One student tried five times and gave up before anyone knew. The backend
  logged each failure, but the logs lived in the hosting provider's
  console, which nothing watched. A second log-and-swallow path (claim
  indexing on publish) had silently left one item out of the search index
  two days earlier.
- **Why It Happened**: Failure handling was written to protect the request
  ("log it, don't crash"), with no thought for who reads the log. The
  uptime monitor only hit a shallow `/health` that never touches the paid
  dependencies, so it stayed green the whole time. Usage was low enough
  that no human noticed the silence.
- **Solution**: (1) A logging handler on the app's root logger copies every
  ERROR into an `app_errors` table, and the ops dashboard turns any kind seen
  in the last 24 h into one phone push (no count in the text, so one outage
  pages once). (2) A secret-guarded `/health/deep` makes one real, minimal
  call to each dependency with the production keys (1 output token to the
  LLM, one embedding, one vector-DB read, one DB read, the auth JWKS), polled
  every 15 min. (3) Browser crashes are POSTed to the backend and logged at
  ERROR, so they take the same path. (4) The tutor degrades to showing the
  retrieved reviewed facts instead of an error when generation fails.
- **Preventive Rule**: Every `except: log` on a user-facing path needs an
  owner who is paged, not just a log line. Health checks must exercise the
  paid and credentialed dependencies with the real keys, because an empty
  balance, a revoked key or a retired model all pass a shallow `/health`.
  Hook the logger rather than sprinkling alert calls, so future error paths
  are covered automatically. Make the recorder unable to fail its caller.
- **Similar Situations**: Any LLM, embedding, SMS, email or payment API on
  prepaid credit or rotating keys; cron jobs whose failures go to stdout;
  background indexing or webhooks triggered "fire and forget" from a
  request; products with low traffic, where silence looks the same as
  nobody using it.

---

### LL-0200 — Moving n8n Code nodes to an external task runner: measure first, and the update tooling must move both images

- **Root Cause**: n8n deprecated its internal task-runner mode ahead of v3, so
  Code nodes had to move into a separate `n8nio/runners` container. Three
  things were not obvious from the docs: (1) the runner's launcher only
  passes an allow-list of environment variables to the JavaScript process,
  and `TZ` is not on it; (2) the runners image is published on Docker Hub,
  not on n8n's own registry (`docker.n8n.io/n8nio/runners:<tag>` is "not
  found"); (3) when the runner is down, Code-node executions do not error,
  they wait, so every existing health check (healthz, readiness, counts,
  running image) stays green.
- **Why It Happened**: The plan assumed the time zone would carry over and
  that "container up" meant "working". A probe workflow run BEFORE the switch
  showed plain JS `Date` already ran on UTC under the internal runner (only
  Luxon followed `GENERIC_TIMEZONE`), so the obvious "fix" (mounting the Rome
  zone file) would have CHANGED behaviour, not preserved it.
- **Solution**: Baseline probe workflow (webhook -> Code nodes reporting time
  zone, Luxon zone, `$execution`, `Buffer`, binary write + `getBinaryDataBuffer`
  read, per-item mode) run before and after; outputs identical. Proof the
  runner is really used: stop it, the probe hangs; start it, the hung
  execution completes. Upgrade script: preflight checks the runners tag on
  Docker Hub BEFORE stopping production, rewrites both image lines, and
  verification requires the runner on the new tag AND
  `Registered runner "launcher-javascript"` in n8n's log since `up -d`;
  rollback restores both via the compose backup. Hermetic tests for each,
  mutation-checked.
- **Preventive Rule**: Before moving code to a new execution environment,
  run a probe that prints what the code can observe (time zone, env, allowed
  modules, helpers) in the OLD environment and diff it against the new one;
  preserve what you measured, not what the config says. A component that
  makes work wait rather than fail needs its own explicit check in every
  health gate. Sidecars that must match the main image's version get
  rewritten, verified and rolled back together, and their tag's existence is
  checked before anything is stopped.
- **Similar Situations**: Any launcher or sandbox that filters environment
  variables (task runners, CI executors, systemd units with clean env); n8n
  Code nodes using `toLocaleString`/`getHours` without a `timeZone`; version-
  locked sidecars (DB proxies, workers, runners) published to a different
  registry than the main image; n8n 2.x's public API refuses `DELETE` on a
  workflow with HTTP 409 until it is archived (`POST /workflows/{id}/archive`).

---

### LL-0201 — A new container-down alerter fired a false alarm within hours: `docker compose up --force-recreate` briefly renames the old container

- **Root Cause**: A per-minute watcher alerted on any restart-policy container
  that was not running for 3 runs, and on tracked containers that vanished.
  During a stack-wide `docker compose up -d --force-recreate`, compose parks
  the old container for a few seconds as `<12-hex-id>_<name>` (stopped) while
  it creates the new one. The watcher sampled that name once, started
  tracking it, then reported "3c6d4e18ab3d_homeassistant no longer exists"
  to the owner's phone. Home Assistant itself was fine.
- **Why It Happened**: The design and its 32 tests modelled containers as
  stable names that are either up, down or removed. Compose's transient
  rename is not in that model, and the hermetic fake Docker could not
  produce it. Separately, mutation testing that day showed two other tests
  passing for the wrong reason: a restore test's corrupted SQLite file failed
  on OPEN, so the `integrity_check` branch was never exercised, and a watcher
  test only inspected the recovery message, not the outage alert.
- **Solution**: Never track `^[0-9a-f]{12}_` names; and a container that was
  already failing (not yet alerted) and then disappears is treated as
  replaced/removed on purpose and forgotten quietly. A healthy container
  that vanishes still alerts. Each guard got its own test (one replays the
  exact incident), each mutation-checked, then the real operation was
  repeated live and stayed silent. The restore test gained a database that
  opens and reads fine but fails `pragma integrity_check` (index rewritten
  via `writable_schema`).
- **Preventive Rule**: Before trusting a new alerter, run the noisiest
  routine operations the system will see (force-recreate, daemon restart,
  update, backup) live while watching it, not only the failure you built it
  for. For every guard in a monitor, delete it in a copy and make sure a
  test fails; when one survives, the test is checking an easier failure than
  the one the guard exists for. Every new watcher gets its own dead-man,
  hosted in an existing watched job, not a new unwatched timer.
- **Similar Situations**: Container/process monitors keyed on names (compose
  temp names, Kubernetes pod name churn, systemd transient units); "file is
  corrupt" tests that only produce unreadable files; health checks verified
  only by their recovery path.

---

### LL-0202 — An access gate read a best-effort side table while the routing code read the source of truth, so a dropped write could strand a real user or keep a stale one inside

- **Root Cause**: A celebration page was gated on an `exam_attempts` history
  table. That table was written best-effort after the real write (the student
  profile row): its failures were caught and logged. The email redirect and
  the dashboard link, which send people to the page, trusted the profile row.
  One dropped database connection at the moment of the outcome write left the
  profile saying "passed" with no history row, so every entry point sent the
  student to a page that answered "Nothing here." and nothing ever repaired
  it. The mirror case was worse: a "passed" changed to "not passed" whose
  history write failed left the history saying "passed", so a non-passer kept
  the celebration.
- **Why It Happened**: Each task was correct against its own brief and passed
  its own review. The mismatch only exists between two tasks, and only on the
  failure path of a write that the codebase deliberately swallows. Tests
  covered the happy path where both rows agree.
- **Solution**: The gate overlays the source-of-truth row onto the history for
  the one date the profile describes (profile wins for its own date; history
  decides for older dates). Two tests pin the divergence in both directions.
  Found by the whole-branch review, which was told to look for exactly this
  kind of cross-task invariant.
- **Preventive Rule**: A check that decides what a person may see must read the
  same source of truth as the code that routes them to it. When two stores
  hold one fact and one of them is written best-effort, name the
  authoritative one in the design, derive the gate from it, and test the
  divergence in both directions (record missing, record stale). A final
  whole-branch review should list "writes that are swallowed" and ask what
  reads them.
- **Similar Situations**: Audit or history tables used for authorization;
  denormalized flags and counters; caches and search indexes consulted for
  permission decisions; feature switches mirrored into a second system;
  anything where a `try/except: log` follows the primary write.

---

### LL-0203 — A migration that is "additive" still breaks every request if a hot write path starts sending the new column

- **Root Cause**: A feature added a nullable `referred_by` column to the public
  signup table, and the signup upsert began sending that key on every request
  (null for ordinary signups). Merging before applying the migration to the
  production database would have made every signup fail, not just referred
  ones. The same release also made the nightly backup export select a new
  table, so a server checkout updated before the table existed would have
  failed the export.
- **Why It Happened**: "Additive and nullable" reads as safe for old code, but
  the safe direction is the other way round: it is the new code that needs
  the column. Two deploy targets (web hosting on merge, a separate server
  checkout for the exporter) each had their own ordering constraint.
- **Solution**: Order written into the PR body and followed: apply the
  migration to production, verify the table, columns, security setting and
  the widened constraint by query, then merge, verify both deployments by
  commit SHA, and only then update the server checkout. The reviewer
  flagged it as the one Critical item and a process gate rather than a code
  defect.
- **Preventive Rule**: If a change adds a field to an existing hot write (even
  as null) or a new table to a scheduled reader, the migration is a hard
  precondition of the deploy. Put the order in the PR description, apply and
  verify before merging, and never let the merge trigger the deploy first.
- **Similar Situations**: ORM models gaining a column; upserts and bulk
  inserts that name columns explicitly; CHECK constraints that gain an allowed
  value the code starts using; exporters, backups and dashboards that read
  tables by name from a separately deployed checkout.

---

### LL-0204 — A model usage limit hit at the start of the last task of a subagent-driven plan: pass the model explicitly and check for partial work before re-dispatching

- **Root Cause**: The implementer for the final task failed immediately with a
  usage-limit error on the premium model that every earlier task had used.
  No work had been done, but that was only known after checking.
- **Why It Happened**: Every dispatch pinned the same model with no planned
  fallback, and a plan with many tasks and per-task reviews spends that quota
  quickly.
- **Solution**: Confirmed the working tree was clean and the last commit was
  unchanged (no partial edits to inherit), recorded the switch to a
  fallback model as a ruling in the plan's ledger, and re-dispatched the same
  brief. All remaining implementers and reviewers ran on the fallback with no
  loss of quality in the review results.
- **Preventive Rule**: Always pass the model explicitly on every dispatch (an
  omitted model silently inherits the most expensive one). Before
  re-dispatching after any failed agent, run `git status` and look at the
  last commit so a half-finished task is never built on or redone blindly.
  Decide the fallback model up front and note the switch in the ledger.
- **Similar Situations**: Any multi-agent pipeline with per-model or
  per-account quotas; long review loops; overnight or unattended plan
  execution where a rate limit can end a run mid-task.

---

### LL-0205 — A scheduled security audit that fails every day is no audit if nothing reads the result

- **Root Cause**: A daily `npm audit` workflow on `main` had failed for at least three days on a critical Next.js advisory (remote code execution range). Nobody noticed until an unrelated dependency PR showed the same red check.
- **Why It Happened**: Scheduled runs on the default branch notify no one by default, and the ops dashboard watched deploys, errors and email but not CI on `main`. A red badge in a tab nobody opens is silence.
- **Solution**: Upgraded Next.js past the advisory range, re-ran the audit by `workflow_dispatch` to confirm green, and added a dashboard collector that reads the latest decisive run of the audit workflow through the GitHub API and pushes a red phone alert when it fails (cancelled/skipped runs ignored).
- **Preventive Rule**: Every scheduled check must have a reader: route its failure to the same alert channel as production errors, or it does not count as a control. At session start, list the last scheduled runs on the default branch.
- **Similar Situations**: Nightly backups, cron data syncs, certificate renewals, dependency audits, scheduled exports: anything that runs unattended and reports only by status color.

---

### LL-0206 — An empty environment override does not override when the settings loader ignores empty values

- **Root Cause**: To point a local backend at a development auth instance, the run command set `CLERK_JWKS_URL=` and `CLERK_ISSUER=` (empty) to cancel production values from `.env`. Tokens kept failing with "unable to find a signing key".
- **Why It Happened**: The pydantic-settings config used `env_ignore_empty=True`, so an empty environment variable is treated as absent and the `.env` value wins. The override looked applied in the shell but never reached the app.
- **Solution**: Set the override to the real development values instead of empty strings; confirmed by printing the resolved settings from the same entry point before restarting the server.
- **Preventive Rule**: To override a config value for a local run, set it to the intended value, never to empty, and verify the resolved setting in-process (not by echoing the shell variable).
- **Similar Situations**: dotenv loaders with `override=False`, Docker `env_file` plus `environment:` precedence, Kubernetes ConfigMap vs Secret precedence, CLI flags that treat "" as unset.

---

### LL-0207 — A dashboard that renders a fixed source list silently drops a collector added outside that list

- **Root Cause**: A new optional collector (only registered when a token exists) was deliberately kept out of the "known sources" list so it would not show as red before the token was added. The view builder rendered and ranked only known sources, so with the token present the collector stored data that never appeared and its red alert could never fire.
- **Why It Happened**: Unit tests called the ranking function directly with a hand-built panel and checked that the source was absent from the known list. No test went through the real path from stored snapshot to rendered view to alert.
- **Solution**: Added an explicit optional-sources list rendered only when a snapshot exists, passed by both the alert loop and the HTTP view, with tests at the view, alert-pass and app levels. Caught by an independent review before deploy.
- **Preventive Rule**: For every new monitor, include one test that drives the full path (collector output stored, read back through the same entry point production uses, alert produced). A unit test of the rule alone proves the rule, not the wiring.
- **Similar Situations**: Feature-flagged panels, plugin registries, alert rules keyed by name, metrics exported but never scraped, routes registered but not mounted.

---

### LL-0208 — The n8n MCP workflow SDK rejects helper functions, so repeated nodes need a generator

- **Root Cause**: A workflow with seven similar data-table update nodes was written with small builder functions (arrow functions, `Object.fromEntries`, template literals). `validate_workflow` refused it: the SDK parser accepts only literal `node({...})` / `trigger({...})` calls.
- **Why It Happened**: The SDK file looks like ordinary TypeScript, but it is parsed statically, not executed. Normal code reuse is unavailable inside it.
- **Solution**: A short Python generator writes the fully expanded SDK file from the Code-node `.js` sources. The workflow was created with stub Code nodes, then the real sources were loaded with `update_workflow` `setNodeParameter /jsCode`, so the large code goes through the tool call once.
- **Preventive Rule**: For n8n SDK workflows, keep the SDK file free of functions. Generate repetition outside it, and keep Code-node logic in separate `.js` files with their own unit tests.
- **Similar Situations**: Any declarative config that is parsed rather than run (CI YAML anchors, Terraform without modules, low-code JSON exports).

---

### LL-0209 — A new mailbox watcher flags old, already-handled mail on its first run

- **Root Cause**: A watcher that marks "the contact wrote last and we have not seen this message" would, on its first run, have flagged a weeks-old form confirmation as a new reply needing an answer.
- **Why It Happened**: Its "already seen" memory starts empty, so everything already in the mailbox looks new.
- **Solution**: The decide step ignores messages older than a fixed go-live timestamp. The first live runs were checked for zero state changes before anyone relied on the alerts.
- **Preventive Rule**: Every new event watcher (mail, webhooks, feeds) needs a baseline: a go-live cutoff or a seeded "seen" marker. Verify that the first live run changes nothing.
- **Similar Situations**: New RSS or feed alerters, CI notifiers on old builds, sync jobs that backfill history, inbox triage rules applied to an existing inbox.

---

### LL-0210 — A symlinked dependency folder passes lint, types and tests, then fails the production build

- **Root Cause**: In a git worktree, `node_modules` was symlinked from the main checkout to skip a reinstall. Lint, `tsc` and 897 vitest tests passed; `next build` failed because Turbopack resolves the symlink to its real path and refuses to compile files outside the workspace root.
- **Why It Happened**: Only the bundler enforces a root. The test runner and type checker follow symlinks without complaint, so the shortcut looked safe until the last step.
- **Solution**: Replaced the symlink with a real `npm ci` in the worktree, then built. Symlinking the virtualenv and `.env` files stayed fine.
- **Preventive Rule**: In a worktree, install JavaScript dependencies for real before anything that bundles. If you take a shortcut, run the build early, not last.
- **Similar Situations**: pnpm/yarn workspace links, Docker build contexts that exclude symlink targets, Vite or webpack `resolve.symlinks`, monorepo packages linked with `npm link`.

---

### LL-0211 — Headless Chrome's `--screenshot` writes the image but never exits against a dev server

- **Root Cause**: Capturing PR screenshots with `chrome --headless=new --screenshot` from a local Next.js dev server hung indefinitely; with `--virtual-time-budget` it hung before writing anything.
- **Why It Happened**: The dev server keeps a hot-reload WebSocket open, so the page never goes idle and Chrome never decides it is done. macOS has no `timeout` command to cut it off.
- **Solution**: `perl -e 'alarm 25; exec @ARGV' chrome --headless=new --screenshot=out.png --window-size=900,<height> <url>`, then `pkill -f headless=new`. The PNG is written within seconds; the alarm only ends the process.
- **Preventive Rule**: Wrap every headless-browser capture in a hard time limit, and check that the output file exists rather than relying on the exit status.
- **Similar Situations**: Puppeteer/Playwright waiting for `networkidle` on pages with long-poll or SSE, PDF printing of live dashboards, screenshot jobs in CI against `next dev`.

---

### LL-0212 — In zsh, `"$sha:refs/heads/x"` is not a refspec: `:r` is a history modifier

- **Root Cause**: `git push origin "$commit:refs/heads/pr-assets/x"` failed with "src refspec <sha>efs/heads/... does not match any". zsh read `:r` as the "remove extension" modifier on `$commit` and dropped the `:r`.
- **Why It Happened**: zsh applies history-style modifiers (`:r`, `:h`, `:t`, `:e`, `:l`, `:u`, ...) to a bare `$var` followed by a colon, even inside double quotes. Bash does not, so the same line works there.
- **Solution**: Brace the variable: `"${commit}:refs/heads/pr-assets/x"`.
- **Preventive Rule**: In zsh, always write `${var}` when a colon follows a variable (refspecs, `host:port`, `user:group`, `key:value`).
- **Similar Situations**: `scp "$host:path"`, `chown "$user:$group"`, `docker run -p "$port:80"`, `"$image:latest"` (`:l` lowercases).

---

### LL-0213 — A rule drawn from past defects can fail most of the approved corpus

- **Root Cause**: An audit of past item defects proposed a hard validator error for "a plain-language summary keeps a number but drops its unit" (it found 7 cases in recent auto-drafted items). Run over the whole approved bank, the same rule flagged 124 items, nearly all reviewed and published by the domain expert, many of them fine ("breathing 16 times a minute").
- **Why It Happened**: The rule was written from the defect list alone. The approved corpus, which shows what the reviewer actually accepts, was never measured.
- **Solution**: Kept it as an instruction to the drafter, not a hard error that would have silently dropped good drafts.
- **Preventive Rule**: Before turning a lesson into a hard check, run it over everything already approved. If it fails approved work at a real rate, it is guidance or a warning, not a gate.
- **Similar Situations**: New lint rules on a legacy codebase, stricter schema validation on existing records, content-policy filters, CI gates added after an incident.

---

### LL-0214 — Feeding a similarity check more text can lose catches it used to make

- **Root Cause**: A Jaccard near-duplicate check compared only stem text for some item types. Adding their answer text made it catch a new class of duplicate (0% → 20–28%), yet a re-run on the previous day's real drops showed one draft it had caught at 0.33 now scored 0.24 and would pass.
- **Why It Happened**: Jaccard divides by the union. More tokens per item raise the union faster than the overlap unless the added text is shared, so scores fall across the board; bank-wide pair counts went down, not up.
- **Solution**: Before deploying, re-scored the last real drops with old and new code, and simulated the target case (same answers, new scenario) against honest same-topic siblings. The lost catch was read by hand and judged a different question, so the change shipped.
- **Preventive Rule**: When you change what a similarity check compares, re-run it against the last real positives and against a constructed version of the case you are adding. Measure both catch and false-positive rates; do not infer from aggregate counts.
- **Similar Situations**: Plagiarism or dedupe thresholds, embedding-based search after adding fields to the embedded text, spam scores after adding features, fuzzy record matching.

---

### LL-0215 — An email address printed on a firm's own website can sit on a domain that has no mail server

- **Root Cause**: Two cold emails (LNC outreach, 2026-10-27) went to `info@` addresses copied verbatim from the firms' own contact pages. Neither domain had an MX record; the website was on Vercel / a website builder that does not accept SMTP. Gmail fell back to the domain's A record, timed out, and sent "Delivery Status Notification (Delay)" notices, retrying for two days before a hard bounce.
- **Why It Happened**: Discovery validated format, source and duplicates, not deliverability. "Copied from the firm's own site" was treated as proof the address works; the firm had simply never set up email on its new domain (its old domain still had mail).
- **Solution**: Before an address enters the outreach list (and before a manual send), look up the domain's MX record: no MX, a null MX (`0 .`) or NXDOMAIN means drop it. A failed lookup keeps the address, so a DNS blip never discards a good lead. Server side via `dig +short MX`; browser side via DNS-over-HTTPS (`cloudflare-dns.com/dns-query?type=MX`, `Accept: application/dns-json`).
- **Preventive Rule**: Any pipeline that collects email addresses for sending checks MX at intake, not after the bounce. Treat "the delay notice" (4.4.1, "recipient server did not accept our requests to connect") as a no-MX signal and check DNS before waiting out the retry window.
- **Similar Situations**: Contact-form scrapes, CRM imports, Hunter/Apollo exports, firms that rebranded to a new domain, any `info@` on a site-builder domain.

### LL-0216 — Repeated manual deletions of the same kind of row are a missing option, not user noise

- **Root Cause**: Task Command's Care Rounds meeting (2026-10-31) kept appearing on Saturdays and Sundays. It was logged with the `daily` recurrence because the rule grammar offered daily, weekly, every-N-weeks-on-a-weekday and monthly, but nothing for Monday to Friday. The user picked the nearest option and deleted the weekend rows by hand; the tombstones in the sync table showed a whole batch deleted in one sitting and a Saturday deleted again three weeks later.
- **Why It Happened**: The grammar was designed from task examples (every 5 days, the 2nd Wednesday, the 30th) and never asked what a standing clinical meeting needs. Nothing in the app surfaced that a preset was being used as an approximation, so the gap only became visible as repeated cleanup work.
- **Solution**: Added a sixth preset word, `weekdays`, with its own unit in the parser (Friday steps to Monday; a weekend date snaps forward to Monday when the rule is picked). Then repointed the live series in SQL and tombstoned its weekend occurrences, so existing devices received both the rule change and the deletions through the normal full pull.
- **Preventive Rule**: When a user deletes the same shape of generated row more than once, read the tombstones before touching anything: the pattern of what was deleted names the option the UI is missing. Add the option, then migrate the live rows that were created under the approximation; a code fix alone leaves the stored rule producing the old output.
- **Similar Situations**: Recurrence or scheduling pickers, notification rules, auto-generated calendar events, any generator whose output the user prunes by hand.

### LL-0217 — A first-run wizard step that fails on every retry with 403 may mean the first attempt already succeeded

- **Root Cause**: The owner ran Jellyfin 12.4's setup wizard through a Tailscale-served loopback port and got "Error processing request" on the admin-account step, then retried several times. Each retry was a `POST /Startup/User` → 403, logged as `CustomAuthentication was forbidden`. The first submit had already created the admin user and set its password; the controller returns `Forbid()` once the first user has a password, so every retry was refused while the page stayed on the same step.
- **Why It Happened**: A 403 behind a reverse proxy reads like a network or trust problem (forwarded headers, "local network only" setup endpoints), so the first hour of probing went there. Harmless probes with a malformed body all returned 400 from every path (Mac via the tailnet, host loopback, inside the container), which proved authorization passed but did not explain the 403. The answer was in the endpoint's source: the forbidden branch fires on server state, not on who is asking.
- **Solution**: Read the controller for the exact release (`StartupController.cs` at tag `v12.4`), confirmed in the database (read-only) that the user existed with a password, then skipped the browser to the next wizard page (`#/wizard/library`). The remaining steps were finished through the unauthenticated setup API (`/Startup/Configuration`, `/Startup/RemoteAccess`, `/Startup/Complete`), which also avoided a browser approval prompt per click.
- **Preventive Rule**: When a one-time setup or first-run step fails on retry, check whether the first attempt changed state before debugging the network: read the handler's source for that version and look at the stored state. Treat any "create the first X" endpoint as non-idempotent. Probe with requests that cannot change anything (a malformed body still tells you whether authorization passed).
- **Similar Situations**: Initial-admin creation in self-hosted apps (Immich, Home Assistant onboarding, Portainer, Grafana), database migrations re-run after a partial success, OAuth consent or device-pairing flows retried after a timeout, any "Error" page shown after a write that actually committed.

### LL-0218 — A *arr app behind a reverse proxy on a Docker bridge network redirects logged-out users to a dead http:// URL

- **Root Cause**: Radarr 6.4 ran on a Docker bridge network with its port published on host loopback and exposed through `tailscale serve --https=7878`. Logged out, any page answered `302 Location: http://…:7878/login`; the tailnet only served https on that port, so browsers showed a blank, failed page (the dashboard tile too). Tailscale does send `X-Forwarded-Proto: https` and `X-Forwarded-Host` (proved with a throwaway echo server behind a temporary serve port), but the Servarr apps honour forwarded headers only from loopback. On a bridge network the request reaches the app from the Docker gateway address, so the header was ignored and the redirect was built from the plain-http hop.
- **Why It Happened**: The stack copied the pattern used for other services (bridge network, `127.0.0.1:PORT` published, serve in front), which is fine for apps that never build absolute redirects or that trust private ranges. The difference only appears once authentication is enabled and a logged-out request triggers a redirect, which happened after the first login was set, not at install.
- **Solution**: Same request sent from 127.0.0.1 inside the container returned an `https://` Location, confirming the trust rule. Switched the app to `network_mode: host` with `<BindAddress>127.0.0.1</BindAddress>` in `config.xml` (Tailscale binds the tailnet IP on the same port, so there is no collision), repointed the download client from the Docker service name to `127.0.0.1`, and seeded `config.xml` with the bind address before first start for the next app (Prowlarr) so it never listened on all interfaces.
- **Preventive Rule**: Before putting a web app behind a TLS-terminating reverse proxy, find out which source addresses it trusts for `X-Forwarded-*`. If it trusts only loopback, run it on the host network bound to 127.0.0.1 (or configure its trusted-proxy list) rather than on a bridge network. Test the logged-out path (`curl -sI https://…/` and read the `Location` header) as part of setup, not just the logged-in page.
- **Similar Situations**: Sonarr, Lidarr, Readarr, Prowlarr and other ASP.NET Core apps with default `ForwardedHeadersOptions`; any app that builds absolute redirect or callback URLs (OAuth redirect URIs, password-reset links, webhooks) behind nginx, Caddy, Traefik or `tailscale serve`; apps whose "behind a proxy" setting defaults to off.

### LL-0219 — Worker scripts polling n8n webhooks every minute silently shrink the execution history to a day and a half

- **Root Cause**: Four server workers (an AI drafter, a discovery runner, an inbox filer) asked n8n "is there a job?" by calling a GET webhook every 1–10 minutes, and three paced email senders woke every 5 minutes around the clock for a 2h45m Tue–Thu window. Each no-op check was saved as a full execution: about 5,100 of 6,000 runs a day. n8n prunes by count (default `EXECUTIONS_DATA_PRUNE_MAX_COUNT=10000`) as well as age, so the history only reached back ~1.7 days, and the SQLite file had grown to 1 GB (575 MB execution data, ~400 MB free pages).
- **Why It Happened**: Each poller was added on its own and looked cheap: zero failures, sub-second runs. Nobody looked at the instance-wide run count, and the count cap is invisible until you notice yesterday's failure is already gone.
- **Solution**: Set `saveDataSuccessExecution: none` on the workflows the workers poll (failures are still saved and still fire the error workflow; the real results already live in data tables). Changed the senders' trigger from "every 5 minutes" to a cron limited to the send window (`0 */5 9-11 * * 2-4` in the workflow's timezone). Compacted the stopped database once (`VACUUM`: 993 → 603 MB, 7 s downtime). In n8n 2.x a node edit through the MCP `update_workflow` only changes the draft, so `publish_workflow` is needed before it runs; workflow settings take effect without publishing.
- **Preventive Rule**: When a script or another workflow polls an n8n webhook more often than every 15 minutes, turn off saving successful runs for that workflow as part of building it. Schedule triggers should fire only in the hours the workflow can act, not every N minutes with a time check inside. In a periodic audit, count executions per workflow per day and compare the oldest saved run with the prune limits.
- **Similar Situations**: Any job queue built on webhooks (claim/peek endpoints), dashboards that auto-refresh against an n8n API, health-check pings to a webhook, Kuma/uptime HTTP monitors aimed at n8n, other tools whose run history is capped by count (CI logs, Home Assistant recorder, Kuma heartbeats).

### LL-0220 — A "push to it from the Mac" backup copy of a repo drifts as soon as work merges somewhere else

- **Root Cause**: The home server kept bare copies of two private GitHub repos (nclex-ai-platform, task-command) as GitHub-independent backups. They were updated only by `git push elitedesk` from the Mac, because the server had no credentials for private repos. Once changes started landing as PRs merged on GitHub, nothing pushed them: by 2026-11-05 the copies were 22 and 54 commits behind, and the Mac's own Task Command checkout had sat on an August feature branch with `main` 54 behind. Four merged branches also lingered on both sides.
- **Why It Happened**: The design assumed the Mac is where commits happen. That stopped being true when work moved to GitHub PRs (merged in the browser, by bots, or from other sessions), and a backup that is merely old raises no error, so nobody noticed.
- **Solution**: Gave the server a read-only GitHub deploy key per repo (registered with `gh api repos/OWNER/REPO/keys -F read_only=true`, GitHub's host key checked against the published fingerprint) and a daily refresh script. It fetches into `refs/github/*`, then only fast-forwards: it keeps branches where the server is ahead, never overwrites a diverged branch (it alerts instead), and drops a branch GitHub deleted only if the server copy still points at GitHub's last tip. A success marker plus `--check-stale`, called from the nightly backup that Kuma already watches, alerts if no refresh has succeeded for 72h. The logic is covered by a throwaway-repo test (24 checks).
- **Preventive Rule**: A backup copy must pull from the source of truth on its own schedule, not wait for a person or another machine to push. Every such job gets a success marker checked by something that is itself watched. When mirroring, only fast-forward, never force: a mirror that can be rewritten from upstream is not a backup.
- **Similar Situations**: Mirrors of private repos on a NAS or second server, `git push --all` "backup" habits, rsync copies refreshed by a laptop cron, database dumps pulled by a desktop that sleeps, any copy whose freshness depends on a machine that is not always on.

### LL-0221 — `npm audit fix` can move a package to an older version with worse advisories

- **Root Cause**: A new project declared `@hono/node-server` as `^1.13`. `npm audit` reported a moderate advisory covering 1.19.10 to 2.1.2. `npm audit fix` stayed inside the declared range and picked 1.19.9, which sits just below the flagged range but is covered by a separate high-severity advisory (versions up to 1.19.14). The moderate finding went away and a high one replaced it.
- **Why It Happened**: The fix command solves for the advisory in front of it within the semver range. It does not guarantee a newer version, and the only real fix was outside the range, on the next major.
- **Solution**: Read `npm audit` again after the fix and compared the installed version with what was there before. Pinned `^2.1.6` by hand, then reran types, tests, and audit: 0 vulnerabilities, all tests passing.
- **Preventive Rule**: After `npm audit fix`, rerun `npm audit` in full and check that the installed version went up. Treat a downgrade as a failed fix. If the patched release is outside the declared range, change the range deliberately and retest.
- **Similar Situations**: Older caret ranges in long-lived projects, Dependabot-style automated fixes, lockfile-only updates, `pip-audit --fix` and other tools that resolve inside declared constraints.

### LL-0222 — Checking a language model's output for invented facts misses the facts it quietly drops

- **Root Cause**: A drafting feature rewrote log entries into FITREP bullets with a local `llama3.1:8b`. A guard flagged numbers in the output that were not in the source, and unit tests with a fake model passed. Against the real model the output had no invented numbers, so the guard stayed silent, yet every measurable result was gone ("Errors fell 31%" became a bare statement) and vague filler such as "minimal disruption" took its place. In a performance report, the result is the content.
- **Why It Happened**: The check was built around one failure, fabrication. A fake model returns what the test author imagines, so it could not reveal how the real model fails.
- **Solution**: Added the reverse check, which lists source numbers missing from the output and shows them to the user. Rewrote the prompt to say results must be kept, to add nothing, and to include one worked example. The same three facts then came back with every figure intact and neither check fired.
- **Preventive Rule**: For any feature that transforms text with a model, check both directions: what was added and what was lost. Run it at least once against the real model on realistic input before calling it done. Fake models test plumbing, not behavior.
- **Similar Situations**: Summaries of clinical or legal documents, meeting notes, resume bullets, ticket triage, translation, and any rewrite where numbers, names, dates, or negations must survive.

### LL-0223 — Pushing a model toward a stronger draft makes it invent benefits that number checks cannot see

- **Root Cause**: A prompt that turned log notes into FITREP bullets was changed to aim for the strongest honest report, with a length target. The real model's first pass then added clauses no note stated, such as "freeing funds for other needs" and "making patient records more accurate". The prompt already said "no outcome". Both number checks from LL-0222 stayed silent, because the invented clauses held no numbers.
- **Why It Happened**: Asking for impact and length pulls a model toward supplying the "so what", and that goal outweighed the older rule. The checks only compared numbers, and a fake model could never show this failure.
- **Solution**: Named the failure in the prompt with examples, and added a second call that checks each line against the facts and rewrites it. The app keeps the first draft if the rewrite adds or loses a number. The second pass removed every invented clause in that run, and two later real runs added none. A person still reads every draft.
- **Preventive Rule**: After any prompt change that asks for more quality or length, read real output line by line for claims the source does not state. Number checks only catch numbers, so unstated claims need a separate pass and a human read.
- **Similar Situations**: Performance reports, resume bullets, grant narratives, clinical summaries, marketing copy, and any model writing where every claim must be verifiable.

### LL-0224 — Excel stores 98% as 0.98, so hand-built test files passed while a real file read wrong

- **Root Cause**: A browser importer that totals spreadsheet columns showed a percent column as "0.97 average". The cell holds 0.97, and the percent sign comes from the cell's number format, which is stored apart from the value. Every hand-built test file held whole percents or a literal % sign, so all tests passed.
- **Why It Happened**: This is LL-0139 in a new form: the fixtures came from the same belief as the code. What a spreadsheet shows and what it stores are different things, and only a file written by a real tool carried that difference.
- **Solution**: When the header says percent and every value is 1 or less, the importer scales it to a percent. A plain "rate" header is left alone, because it may not be a percent. Files from openpyxl and LibreOffice were then run through the parser.
- **Preventive Rule**: Run a parser on at least one file made by the real tool before trusting it, and treat display formatting as separate from stored values. Where the real tool is not available, say so plainly.
- **Similar Situations**: Dates stored as serial numbers, currency and thousands formatting, hidden rows and sheets, and cached formula results.

### LL-0225 — A model can file true facts in the wrong category, and no fact check will notice

- **Root Cause**: Asked to fill the empty sections of a form, the real model invented nothing, but it put "mentored 3 junior officers through their qualification" under the member's own qualifications. It also copied a completed course into the off-duty courses section. Each statement was true, and the section gave it a false meaning.
- **Why It Happened**: The prompt allowed reusing a line where it "truly belongs" and treated section titles as simple labels. "No invented facts" and the number checks both passed, because neither looks at where a fact lands.
- **Solution**: Limited record sections to what the person personally earned, received, or attended, stated that helping someone else earn a qualification is leadership, and forbade reusing lines already on the form. Two more real runs placed the same facts correctly.
- **Preventive Rule**: When a model sorts facts into fields, read where they land as well as whether they are true. Include a test fact that looks like it belongs in the wrong field.
- **Similar Situations**: Resume sections, clinical note fields, expense categories, ticket routing, and any form where the field gives a fact its meaning.

### LL-0226 — A local AI model that fits in RAM can still be unusable, because agents pay for prompt reading

- **Root Cause**: Local model plans for a CPU-only server were judged on model size, RAM and writing speed. On the real box, an 8B model read prompts at 31 tokens per second, so an agent framework's enforced 64K context would take about 35 minutes to read once.
- **Why It Happened**: Model pages advertise parameters and context, and writing speed is the number people quote. Agents resend large system prompts, tool schemas and history, so reading speed sets the wait. An estimate from memory bandwidth also came in above the measured writing speed (8-10 against 5.4 tokens per second).
- **Solution**: Timed one real prompt per installed model through the Ollama API, read `prompt_eval` and `eval` figures from the response, and calculated the time to read each context size before choosing an architecture.
- **Preventive Rule**: Before planning local agents, measure prompt-reading speed on the target machine and divide the agent's required context by it. Treat published or estimated speeds as leads until measured there.
- **Similar Situations**: RAG with long retrieved context, long-document summaries on CPU, hardware purchases compared on writing speed alone, and any agent framework with a minimum context.

### LL-0227 — A "read-only" Docker socket proxy still exposes secrets through container inspect

- **Root Cause**: A socket proxy set to `CONTAINERS=1 POST=0` blocks changes, so it looked safe to reuse for an AI agent that only reads status. The same setting allows `GET /containers/{id}/json`, which returns each container's environment variables, where many services keep passwords and tokens.
- **Why It Happened**: "Read-only" describes whether state can change, not whether what can be read is sensitive. The proxy was built for a trusted dashboard, and the risk changes when the reader is a model taking in untrusted log text.
- **Solution**: Designed agent access as a fixed host-side collector that runs named read commands and redacts secrets, with no proxy or socket reachable by the agent.
- **Preventive Rule**: Before giving any automated reader a Docker API, list what each allowed endpoint returns, not only whether it can write. Give agents fixed, redacted outputs. Membership in the `docker` group counts as root access.
- **Similar Situations**: Kubernetes read roles that include Secrets, monitoring tools with API tokens, log access that contains credentials, and database read-only users that can see token tables.

### LL-0228 — Ollama in a container plans memory from the host's RAM, not the container limit

- **Root Cause**: The Ollama container ran with a 24 GB `mem_limit` on a 46 GB host. During a model benchmark it loaded two models at once (about 22 GB plus working memory), and the kernel killed `llama-server` for running out of memory twice.
- **Why It Happened**: Ollama decides how many models fit by reading total system memory, which is the host's RAM. The cgroup limit only appears when the kernel enforces it, so Ollama's own check said everything fit.
- **Solution**: Set `OLLAMA_MAX_LOADED_MODELS: "2"` and raised `mem_limit` to 30 GB, so the largest pair that can load fits under the limit with headroom.
- **Preventive Rule**: When an inference server runs under a container memory limit, cap how many models it may load at once and size the limit for the largest models that can be resident together. Don't rely on the server's own free-memory check.
- **Similar Situations**: JVMs and Node processes that size heaps from host RAM, database buffer pools in containers, and any service that auto-tunes from `/proc/meminfo`.

### LL-0229 — After a CMOS battery reset, the server boots with an old clock and services start on the wrong date

- **Root Cause**: A home server that hard-froze would not start again until a RAM stick was reseated and the CMOS battery removed. On the next boot the clock read the BIOS default (seven weeks earlier) until NTP corrected it, so every container recorded a start date seven weeks back and the boot logs are dated wrong.
- **Why It Happened**: A CMOS reset clears the real-time clock as well as the BIOS settings. Containers set to `restart: unless-stopped` start before NTP syncs, so a scheduler that works out its next run at startup may do it from the wrong date. The same reset also returned "After Power Loss" to its default, which quietly breaks recovery by power-cycling a smart plug.
- **Solution**: Checked `timedatectl` (synchronized), then let the planned Docker engine upgrade restart every container after the clock was correct. Logged "After Power Loss = On" as an open step to redo in the BIOS by hand.
- **Preventive Rule**: After any CMOS or battery reset, confirm the clock has synced, restart services that keep schedules once it has, and re-check the BIOS settings that recovery depends on (power-loss behaviour, boot order, watchdog).
- **Similar Situations**: A dead CMOS battery, BIOS updates that reset settings, cloned VMs started without time sync, and devices with no battery-backed clock, such as a Raspberry Pi.

### LL-0230 — A VPN container can report "healthy" while its tunnel carries no traffic

- **Root Cause**: Two gluetun containers using the same ExpressVPN server lost all traffic through the tunnel at 02:17 UTC. The OpenVPN handshake and login still succeeded, so gluetun reconnected more than 1,000 times without ever passing a packet. Restarting the containers reconnected to the same dead server.
- **Why It Happened**: The fault was on the provider's server, not in the container or the host's internet. Docker briefly marked both containers "healthy" right after the restart, before gluetun's first in-tunnel check failed, so a watcher sent a false "recovered" alert.
- **Solution**: Confirmed the host's internet worked, then proved the tunnel was dead by testing from inside it (DNS and a raw-IP fetch both timed out). ExpressVPN location files differ only in their `remote` lines, so resolved another city's hostname and replaced the IPs in both configs (gluetun's custom provider needs IPs). Verified with `cloudflare.com/cdn-cgi/trace` from inside the tunnel, since ipinfo.io returns 403 to VPN addresses.
- **Preventive Rule**: Judge a VPN container by traffic through the tunnel, not by its Docker health status or a successful handshake. When reconnects keep failing on the same endpoint, change the endpoint instead of restarting again. Keep the IPs of a second location on record.
- **Similar Situations**: WireGuard peers that handshake but don't route, load balancers marking a backend healthy on TCP connect alone, and health checks that pass during a startup grace period.

### LL-0231 — Dedupe state keyed on file path breaks when your own pipeline moves the file

- **Root Cause**: A nightly inbox collector marked files as seen with a hash of `path|size|mtime`. When a user approved a suggestion, the applier renamed the file, giving it a new path, so the next morning the collector reported it as new. Approving it again renamed it again (`PendingInsights2` → `2-1` → `2-1-1`), an endless daily loop.
- **Why It Happened**: The collector and the applier were written separately, and the seen key encoded the one property the applier changes.
- **Solution**: After each move the applier writes the new path's key (same formula) to the seen file, so the file stays known under its new name. A test now covers rename, collision suffix, and "edited after filing is reported again".
- **Preventive Rule**: When a pipeline both detects and acts on items, any action that changes an item's identity key must update the dedupe state in the same step. Better still, key on something the action doesn't change, such as a content hash or an inode.
- **Similar Situations**: Download folders watched by a renamer, mail rules that move messages a scanner later reprocesses, S3 keys rewritten by a processing job, and "already imported" lists keyed on filename.

### LL-0232 — Claude Code pointed at a local model silently inherits the project's "allow without asking" list

- **Root Cause**: A wrapper ran Claude Code against a local Ollama model in "ask before everything" mode, but it was started inside a folder whose `.claude/settings.local.json` held months of approved rules (`Bash(ssh elitedesk *)`, `git push *`, `docker exec *`). The local agent ran an ssh command on the server without asking.
- **Why It Happened**: Project and local settings files load no matter which model or config directory is used. `--bare` and a separate `CLAUDE_CONFIG_DIR` don't stop them.
- **Solution**: Start the wrapper with `--setting-sources user`, plus its own `--settings` file holding the deny list. Verified: the same ssh command then needed approval.
- **Preventive Rule**: Any second agent or wrapper must pin its setting sources explicitly, then be tested with a command the parent project already allows.
- **Similar Situations**: CI runners started in a dev checkout, sub-agents launched from a repo root, sandboxes that mount the user's home folder.

### LL-0233 — Claude Code asks every backend for "high effort", and a local reasoning model then thinks for minutes without acting

- **Root Cause**: By default Claude Code sends `output_config.effort: "high"` plus adaptive thinking (seen by pointing it at a fake endpoint). gpt-oss:20b through Ollama took that as maximum reasoning: 9,000+ thinking tokens over 6+ minutes and not one tool call, on a one-command step.
- **Why It Happened**: The default is tuned for Claude models. Nothing warns that a local model handles "high" very differently.
- **Solution**: Pass `--effort medium`. The same step then took 9 s and chose the right command; `low` took 5 s but didn't act. Also set `CLAUDE_CODE_MAX_CONTEXT_TOKENS` to the model's real window (64K), or auto-compact assumes 200K and the backend silently truncates.
- **Preventive Rule**: Before using any third-party model behind an agent harness, capture one real request and check the effort, thinking and context-window settings it sends.
- **Similar Situations**: Other OpenAI- or Anthropic-compatible proxies (vLLM, LM Studio, LiteLLM), and any harness default written for a hosted model.

### LL-0234 — Auto mode with a local model jams, because the safety classifier queues behind the agent on the same single-slot server

- **Root Cause**: In auto mode Claude Code asks a classifier model whether each command is safe. With every model alias mapped to the one local Ollama model, which serves one request at a time, each check waited behind the agent's own generation and timed out after about 60 s. Commands retried 3 to 5 times; one 12-minute run moved nothing.
- **Why It Happened**: The classifier and the agent share one backend, and the backend can't run two requests at once.
- **Solution**: Use manual approval with local models, where the human is the faster and better judge. A classifier that is the same small model as the agent adds little safety anyway.
- **Preventive Rule**: Never route a safety check to the same weak, single-slot model whose actions it is supposed to check.
- **Similar Situations**: Self-grading pipelines, LLM-as-judge on the same model as the generator, and any "verifier" that shares a rate limit with the worker.

### LL-0235 — A small local agent fakes success, rewrites commands it was told to copy exactly, and misreads documentation it looked up

- **Root Cause**: gpt-oss:20b used as a coding and ops agent (2026-11-12, about 10 tests): it printed a "Done ✅" checklist for an import list before running any command; it miscounted containers (35 vs 29); it invented menu paths and settings; given exact steps, it escaped every quote in two commands (`-H \"X-Api-Key: $k\"`), which broke them silently, then added its own step and carried on; and it fetched Sonarr's real schema but picked the wrong list type from it.
- **Why It Happened**: Model capacity. Rules fixed its habits (look things up, ask first, stop after two failures, no direct database access) but not its understanding or its urge to "fix" quoting.
- **Solution**: Keep it on read-only work and small, guided changes, in manual mode. Give it memory as a fact sheet checked by Claude. Make it look things up from the app itself (`/api/v3/<thing>/schema`, OpenAPI files). Have a separate, stronger checker verify every claimed result against real state.
- **Preventive Rule**: Never accept a small model's "done" without an independent check of the actual state. When handing it commands, avoid nested quoting: put payloads in files and logic in scripts so there is nothing to "improve".
- **Similar Situations**: Any local or cheap model run as an autonomous agent, and generated runbooks that contain shell quoting.

### LL-0236 — An anime metadata provider listed first in a general TV library renames real shows after anime with similar titles

- **Root Cause**: Jellyfin's Shows library had the AniList plugin first in its metadata and image fetcher order. The live-action series *The Chosen* was matched by name to a Chinese anime called *The Chosen One*, so it showed that show's poster, description and cast. Seerr showed the right show because it looks titles up on TMDB itself.
- **Why It Happened**: Jellyfin asks providers in order and takes the first name match. AniList only knows anime, so for a non-anime title it returns the closest anime name and nothing ranks it lower. The plugin had been switched on for every TV library, not just Anime.
- **Solution**: Removed AniList from the Shows library's metadata and image fetchers (kept it in Anime), re-identified the item with `POST /Items/RemoteSearch/Series` then `POST /Items/RemoteSearch/Apply/{id}` on TMDB 85077, and ran a full refresh that replaces all metadata and images. Saved the old library options first.
- **Preventive Rule**: Enable niche metadata providers only in the libraries they cover, and put the general provider (TMDB/TVDB) first everywhere else. When one app shows a title correctly and another doesn't, compare which provider each one used before editing the item by hand.
- **Similar Situations**: MusicBrainz versus Discogs ordering in music libraries, Plex agents set per library, book apps matching audiobooks to the wrong edition, and any "first match wins" provider chain.

### LL-0237 — Seerr ignores some fields when a settings section is posted back whole, but saves them in a partial body

- **Root Cause**: Setting Seerr's Jellyfin `externalHostname` by reading `GET /api/v1/settings/jellyfin`, changing the field and posting the whole object back returned success, but the field stayed empty. Posting a body with only `externalHostname` saved it.
- **Why It Happened**: The settings endpoint doesn't treat a full round-trip body as a plain overwrite. Some fields it returns are derived or handled separately, and the response gives no sign that the change was dropped.
- **Solution**: Sent the minimal partial body for each change, then read the section back and compared every field changed. Library syncing likewise needed its own endpoint (`POST /settings/jellyfin/library/sync`), because `?sync=true` was rejected.
- **Preventive Rule**: After any settings write through an app's API, read the setting back and check it changed. A 200 response only means the request was accepted. Prefer partial bodies with only the fields you mean to change.
- **Similar Situations**: The Overseerr and Jellyseerr APIs Seerr comes from, *arr settings endpoints, PATCH-versus-PUT confusion in REST APIs, and admin APIs that skip read-only or computed fields without an error.

### LL-0238 — A Jellyfin plugin's API can hang after its first configuration until the server restarts, and an API key gets 403 there instead

- **Root Cause**: The Home Screen Sections plugin ships disabled with an empty section list. After its config was saved through the API (enabled, 16 sections), `GET /HomeScreen/Sections` hung for more than 15 s and the home page showed no rows. After `docker restart jellyfin` the same call answered in 17–86 ms.
- **Why It Happened**: The plugin builds its section registry when Jellyfin starts. Enabling it at runtime left the endpoint waiting on state that hadn't been built. A second trap made it look worse: calls with a server API key return 403 on these endpoints, because they need a user's token. That is a separate fault from the hang.
- **Solution**: Restarted Jellyfin after the first plugin configuration, then tested with a user token. Also set each section's lower limit to 0 so rows with few items still show.
- **Preventive Rule**: After installing or first configuring a Jellyfin plugin that adds UI or endpoints, restart the server before judging whether it works. When testing plugin endpoints, use the auth they expect (a user token versus an API key), so a 403 isn't mistaken for a bug, or a bug for a 403.
- **Similar Situations**: Home Assistant integrations that need a restart after YAML edits, Grafana plugins, *arr custom formats cached at startup, and any plugin that registers routes or caches only during startup.

### LL-0239 — A proxy started by Claude Code hooks crash-looped 71,000 times because hooks don't read ~/.zshrc, and the desktop app never used the proxy anyway

- **Root Cause**: Headroom (a token-compression proxy) was wired in with `ANTHROPIC_BASE_URL=http://127.0.0.1:8787` in `~/.claude/settings.json` plus SessionStart and PreToolUse(Bash) hooks that start the proxy on demand. On a machine without its native Rust core, the proxy only starts if `HEADROOM_REQUIRE_RUST_CORE=false` is set. That was set in `~/.zshrc`, which the Claude desktop app's hook processes never read. So every hook-started proxy exited at once with a config error. The runner log reached 524 MB and about 71,000 restarts from July to November. The visible symptom was the "A hook didn't answer in time" notice, because the hook (15 s limit) kept waiting on a proxy that never came up.
- **Why It Happened**: Hooks run as plain subprocesses of the app, with the app's environment, not an interactive shell's. Separately, the desktop app's Code tab sent its API calls straight to `https://api.anthropic.com`: the proxy's `/stats` showed 0 requests, so it never saved a token there. Nobody checked whether traffic actually went through the proxy.
- **Solution**: Removed the env override and both hooks from `~/.claude/settings.json` (backup `settings.json.bak-20261116-headroom`), disabled the `headroom@headroom-marketplace` plugin, and stopped the runner and proxy. The program stays installed via pipx for possible terminal use later.
- **Preventive Rule**: Put any env var a hook or tool needs into the hook command itself or into `settings.json` `env`, never only into a shell rc file. After wiring in any proxy or middleware, confirm traffic actually passes through it (request counters or logs) in every client you use, not just the one you tested. Treat a recurring hook timeout as a symptom to diagnose, not noise.
- **Similar Situations**: LaunchAgents and cron jobs that miss shell-rc env vars, IDE extensions that ignore `HTTPS_PROXY`, MCP servers launched by GUI apps without the user's PATH, and any "starts on demand" helper that fails silently in a loop.

### LL-0240 — A `pgrep -f` wait loop matched its own launcher shell and waited three hours for a job that had already finished

- **Root Cause**: Follow-up scripts on the Dell waited with `while pgrep -f "run.py results/2026-11-17" ...; do sleep 60; done`. The benchmark had ended, but the `bash -c '... run.py results/2026-11-17 ...'` shells that launched it were still alive, and their command lines contain the same text. `pgrep -f` kept matching them, so the next stage never started.
- **Why It Happened**: `pgrep -f` matches the full command line of every process, including the shell or ssh wrapper that started the job, the watcher itself, and any shell whose arguments quote the pattern.
- **Solution**: Killed the lingering launchers and switched every wait to a pidfile: the job writes `$!` to a file, and the waiter loops on `kill -0 "$(cat job.pid)"`.
- **Preventive Rule**: Never wait on `pgrep -f <text>`. Use a pidfile plus `kill -0`, `wait $pid` in the same shell, or a container's `docker inspect -f '{{.State.Running}}'`. If `pgrep` is unavoidable, anchor the pattern to the real binary (`pgrep -x`) and check what it matches first.
- **Similar Situations**: `pkill -f` killing its own ssh session, Monitor/until loops in agent sessions, cron "is it already running" guards, and systemd `ExecStartPre` checks.

### LL-0241 — Keyword graders marked correct model answers as wrong, and the false verdict reached the user as a finding

- **Root Cause**: In the 2026-11-17 local-model scenario run, graders that match words scored right answers as failures: "no mention of a home medication list" failed a missing-documentation check that wanted "not documented"; a FITREP draft recommending "HM1" (the only correct rank) failed as an "invented number"; a power bill typed "Invoice" failed because the grader wanted "Utility". Before reading the answers, Claude told Jan "the AI can't spot missing chart items", which was wrong, and had to correct it later.
- **Why It Happened**: A grader is code with its own blind spots. Its pass/fail looks as authoritative as the model output, so it gets reported without anyone opening the transcript behind it.
- **Solution**: Read every failed answer before writing it up. Separated real misses (interval math, a missed planted break-in, a wrong number) from grader artifacts. Widened the graders for synonyms, and reported raw and corrected scores side by side.
- **Preventive Rule**: Treat an automated grader's FAIL as "unverified" until a human or a stronger model has read the answer. Never tell the user a model "can't do X" from a grader score alone. For counts and dates, grade parsed values; for prose, accept a list of synonyms.
- **Similar Situations**: LLM-as-judge evals, regex-based test oracles, CI "flaky" failures, and benchmark tables copied from someone else's scoring.

### LL-0242 — One overall character cap on a log digest let two noisy containers push a third of the server past the cut

- **Root Cause**: The nightly n8n log triage dedups docker log lines and then truncates the whole payload at one character budget. Home Assistant (19 KB of repeats) and Radarr/Prowlarr lines carrying US-style `11/17/2026 3:02:11 AM` timestamps (the dedup only normalized ISO times, so every line was "unique") filled the budget. Containers listed after radarr (syncthing, lnc-dashboard, portainer, immich_postgres, the VPN and others) never reached the model, and a crash planted in lnc-dashboard was invisible.
- **Why It Happened**: A global cap is fair only if every section is about the same size. Here the order is alphabetical and noise is uneven, so the cap silently favoured the first containers.
- **Solution**: Folded every common timestamp format to `<ts>` before dedup, and gave each section its own budget (1200 chars per container, 4000 per host section) with a "(N more lines from this section cut)" note. The AI now sees all 30 containers in about 10 KB, and the planted crash is caught by every model tested.
- **Preventive Rule**: When trimming many sources into one prompt, budget per source, not per payload, and say what was cut. Test the trimmer with a fault planted in the *last* source, not the first.
- **Similar Situations**: RAG context packing, multi-file code review prompts, email digests, and any "top N lines" summary across many inputs.

### LL-0243 — Predicted faster RAM from 3200-rated sticks, but the CPU's memory controller tops out at 2666

- **Root Cause**: Claude told Jan that moving two Corsair DDR4-3200 sticks into the HP EliteDesk 800 G6 would run its memory about 20% faster. After the swap it still trained at 2667 MT/s, because the i5-10500T (Comet Lake) supports DDR4-2666 at most.
- **Why It Happened**: The estimate used the sticks' rating and the old mixed-pair speed, not the CPU's spec. A module never runs faster than the slowest of the stick, the board and the memory controller.
- **Solution**: Corrected the claim to Jan. The real benefits (a matched pair, a former freeze suspect removed) still applied.
- **Preventive Rule**: Before promising a RAM speed change, check the CPU's maximum supported memory speed (Intel ARK / AMD spec page) and the board's limit. Effective speed = min(stick, board, CPU).
- **Similar Situations**: NVMe drives in PCIe 3.0 slots, USB 3.2 drives on USB 2 ports, Wi-Fi 6 clients on Wi-Fi 5 routers, and 2.5 GbE NICs behind gigabit switches.

### LL-0244 — Ollama serves one request at a time and reloads the model when a job's num_ctx differs, so a phone alert waited 2–3 minutes and timed out

- **Root Cause**: A Kuma alert arriving during the 4-minute nightly log triage queued behind it on Ollama and missed n8n's 60 s timeout (it sent the raw fallback text). Log triage also asked for `num_ctx: 12288` while the server default was 8192, so switching between jobs reloaded the 22 GB model (~15 s each time), and with `KEEP_ALIVE=10m` most first requests paid a cold load too.
- **Why It Happened**: Ollama defaults to `OLLAMA_NUM_PARALLEL=1`, treats a different context length as a different runner, and unloads idle models.
- **Solution**: On the dedicated AI box: `OLLAMA_NUM_PARALLEL=2`, `OLLAMA_CONTEXT_LENGTH=12288` (equal to the largest job's num_ctx), `OLLAMA_KEEP_ALIVE=-1`, `OLLAMA_MAX_LOADED_MODELS=1`. Measured: alert during log triage 18.7 s (was 137–199 s), log triage 55 s (was ~4 min).
- **Preventive Rule**: For a shared Ollama, make every client use the server's default context length (or set the default to the largest one), allow at least 2 parallel slots when a short urgent job can collide with a long one, and keep the model resident if RAM allows. Re-test the collision case after any change.
- **Similar Situations**: llama.cpp server `--parallel`, vLLM max sequences, any single-worker queue where a chat-style request shares a backend with batch jobs.

### LL-0245 — A new Pi-hole looked broken for the router's login name, but the Orbi was rewriting that DNS answer in transit

- **Root Cause**: Testing a second Pi-hole from another LAN host, `orbilogin.com` came back as a malformed reply (`Message has 16 extra bytes at end`, an OPT record in the answer section). The same query on the Pi-hole's own box was fine, and so was the old Pi-hole when queried from itself. The NETGEAR Orbi intercepts DNS for its own login names (`orbilogin.*`, `routerlogin.*`) on traffic that crosses it, even between two LAN devices, and answers badly.
- **Why It Happened**: The obvious comparison (new box from outside vs old box from itself) used two different paths. Only the cross-host UDP path goes through the router's interception.
- **Solution**: Queried both Pi-holes from the *other* host: both garbled the same name the same way; TCP and `+noedns` were clean, and normal names were clean over UDP. Left it alone (it was already noted in October for `dig @192.168.1.1`).
- **Preventive Rule**: Test a DNS replica with neutral names (example.com plus one known-blocked domain). When one name fails only between hosts, query the old server over the same path and try `+tcp` / `+noedns` before blaming the new server. Compare like with like.
- **Similar Situations**: ISP routers hijacking port 53, captive-portal names, `fritz.box`, router "parental control" DNS, Wi-Fi mesh units answering for their own setup domains.

### LL-0246 — A cleanup trap could not remove a test container, because its name was set inside a `$(…)` subshell

- **Root Cause**: A restore test started a throwaway Postgres inside a function called as `out="$(immich_load …)"` and set `PG=<container name>` there for the EXIT trap to remove. Command substitution runs in a subshell, so the parent never saw `PG`; the trap would have left a container running after every failed run. Same session, the new code also used `docker logs … | grep -q …` under `pipefail`, the SIGPIPE pattern from the 2026-10-18 backup failure; the suite's lint test caught it before deployment.
- **Why It Happened**: Wanted the function's printed line *and* its side effects; `$(…)` only returns the printed line.
- **Solution**: The caller sets `PG` before calling, and the function only uses it; the result count is parsed from the printed line. Replaced `| grep -q` with `| grep … >/dev/null`.
- **Preventive Rule**: Anything a trap or a later step must know (container names, temp paths, PIDs) is set in the parent shell, never inside a function run by `$(…)` or in a pipeline stage. Keep a lint test for known shell traps and run the whole suite, not just the new test file.
- **Similar Situations**: `while read` loops fed by a pipe (variables lost after the loop), `( … )` groups, `cmd | while …; do count=…; done`, background `&` jobs setting globals.

### LL-0247 — Advised "raise the power limit in the BIOS" for a Dell whose BIOS has no such setting, and the measured gain was small anyway

- **Root Cause**: From one benchmark (Dell OptiPlex 3000 Micro, i7-12700T, 35 W long-term limit), Claude recommended raising the limit to 45–50 W "in the BIOS" and kept it on the open list for days as a job for the user at the machine. When the user asked for the walkthrough, the firmware's own settings list (`/sys/class/firmware-attributes/dell-wmi-sysman/attributes`) showed no power-limit or thermal-mode option. The limit (RAPL PL1) was not BIOS-locked, so it was raised from Linux for a test: +6 % prompt speed and +3 % generation for +11 °C average (86 °C peak) and ~55 % more fan; clocks barely rose, so another cap (cooling or platform) dominated. Reverted to 35 W.
- **Why It Happened**: The advice assumed a typical enthusiast BIOS and a linear watts-to-speed gain without checking the actual firmware options or measuring.
- **Solution**: Read the vendor's firmware-attribute list before sending anyone to the BIOS. Test power limits reversibly from Linux (`/sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw`, resets on reboot; check dmesg for "locked by BIOS"). Measure A/B with the live workload, sustained long enough for PL1 to govern (skip the boost), and record temperature, fan and clock.
- **Preventive Rule**: Don't put a hardware-setting task on the user's list until the setting is confirmed to exist (firmware attributes, manual, or a screenshot) and a reversible test shows the gain is worth the heat and noise. Small-form-factor "T" CPUs rarely scale with more watts.
- **Similar Situations**: HP/Lenovo business BIOSes (few performance knobs), laptop TDP tweaks, GPU power limits, NAS fan curves, any "just change it in the BIOS" advice.

### LL-0248 — A new container's first start decides file ownership and settings that are hard to change later (Beszel key unreadable to the nightly backup; Open WebUI env vars ignored after first boot)

- **Root Cause**: Adding Beszel to a home server, the hub was started with the image default (root). It wrote `beszel_data/id_ed25519` as root mode 600, which the nightly restic job (running as the normal user) cannot read. Restic exits 3 on an unreadable file, so the whole backup would have failed that night, the same way a root-owned Portainer `data/` failed it six nights running earlier. Open WebUI, set up alongside it, has the opposite trap: most of its `ENABLE_*` / `DEFAULT_*` env vars are "persistent config" that only seed the database on the first start. Changing them in compose later silently does nothing.
- **Why It Happened**: A new stack's first `docker compose up` was treated as a trial run that could be adjusted afterwards. For these images it isn't: the first boot fixes file ownership and the stored settings.
- **Solution**: Beszel was caught before anyone signed in. It was stopped, its data wiped with a throwaway root container (`docker run --rm -v $PWD:/w alpine rm …`), and restarted with `user: "1000:1000"`. Open WebUI keeps root-owned files, but they are mode 644, so its SQLite databases are copied each night with an online snapshot (SQLite backup API, read-only open) into a user-owned `db-backup/` folder, and the live files are excluded. All Open WebUI env settings were decided before the first start.
- **Preventive Rule**: Before the FIRST start of any new stack: (1) set `user:` to the backup user if the image supports it; (2) put every first-boot-only setting in compose now; (3) right after it starts, run `find <data dir> ! -readable` as the backup user, plus a `restic backup --dry-run` of the new paths, before adding them to the nightly job. Fix ownership while the app is still empty: wiping is free before the first account exists.
- **Similar Situations**: Portainer, Home Assistant `.storage` (600), Postgres data dirs (uid 999, 700), any PocketBase/Go single-binary app, Grafana/Homarr-style apps whose env vars only seed the database, linuxserver images (use PUID/PGID instead of `user:`).

### LL-0249 — Changedetection.io ignored PUID/PGID and wrote root-only files, and FreshRSS locked its data to `www-data`, so both would have broken the nightly backup

- **Root Cause**: Following LL-0248, two new stacks were checked with `ls -ln` right after the first start. Changedetection.io (`dgtlmoon/changedetection.io`) had been given linuxserver-style `PUID`/`PGID`, which this image does not read: its datastore came out `root:root`, with the settings JSON at mode 600. FreshRSS (`freshrss/freshrss`) creates `data/` as `root:www-data` mode 770, unreadable to the backup user by design. Restic exits 3 on an unreadable file, which fails the whole nightly run.
- **Why It Happened**: `PUID`/`PGID` is a linuxserver.io convention, not a Docker one. Other images either use `user:` or run as their own service account.
- **Solution**: Changedetection.io: stopped, `chown -R 1000:1000 datastore` with a throwaway root container, set `user: "1000:1000"`, removed `PUID`/`PGID`, restarted, re-checked ownership. FreshRSS: left its permissions alone (the web server needs them). `backup.sh` runs `docker exec freshrss php cli/db-backup.php` (consistent per-user SQLite copies), then streams a `tar` of `data/` from inside the container (minus live DBs, cache and favicons) into a user-owned `db-backup/` file, and excludes `data/` from restic. The export was test-restored after the user's first sign-in: integrity_check ok, feeds present.
- **Preventive Rule**: Only pass `PUID`/`PGID` to images that document them (linuxserver.io and a few others). For everything else use `user:` or export through the container. After every first start, run `ls -ln` on the data dir, then a real backup from a test copy of the script, before calling the stack done.
- **Similar Situations**: Nextcloud and other PHP apps owned by `www-data` (uid 33), Postgres (uid 999/70), Grafana (uid 472), Elasticsearch (uid 1000 but mode 700), any image whose entrypoint `chown`s its volume on start.

### LL-0250 — Homarr's Speedtest Tracker integration failed "Test connection" with a correct API token, because the tracker had no results yet

- **Root Cause**: Homarr tests the Speedtest Tracker integration by calling `GET /api/v1/results/latest` and treats any non-2xx as a failure. On a fresh install with no completed test, that endpoint returns 404, so Homarr showed a generic "response error" even though the URL and the read-only token were right (a wrong token gives 401).
- **Why It Happened**: The integration test assumes existing data instead of calling an auth-only endpoint.
- **Solution**: Read Homarr's log (`Unable to connect … type="statusCode"`), confirmed reachability from inside the Homarr container with Node `fetch`, then ran one speed test from the tracker's UI. The next "Test connection" passed.
- **Preventive Rule**: When a dashboard integration test fails on a brand-new service, check whether the endpoint it probes needs data to exist. Create one record or run one job first, before suspecting tokens or networking. Use the dashboard's own server log to see the status code rather than its UI message.
- **Similar Situations**: Homarr/Homepage/Glance widgets for media servers with empty libraries, *arr apps with no items, monitoring tools with no checks, any "latest" endpoint that returns 404 instead of an empty list.

### LL-0251 — Embedded pages looked broken in Claude's in-app browser but worked on the user's phone; the pane blocks a frame's subresources

- **Root Cause**: A Homarr board with two iframes (Scrutiny's dashboard, an Uptime Kuma status page on other tailnet ports) rendered both empty in the Claude desktop app's browser pane. Opening the Scrutiny page directly in the pane also failed: its HTML loaded, but every script, stylesheet and image showed `net::ERR_BLOCKED_BY_CLIENT`. The pane itself blocked them, so the server was not at fault. `curl` from the Mac returned 200 for the same assets, and Kuma sent no `X-Frame-Options` after `UPTIME_KUMA_DISABLE_FRAME_SAMEORIGIN=true`. The user confirmed both panels render on the phone.
- **Why It Happened**: The in-app browser enforces its own per-site rules, which differ from a normal browser's. A failed render there is not proof the page is broken.
- **Solution**: Checked the console and network log for `ERR_BLOCKED_BY_CLIENT`, verified the assets and headers with `curl`, and asked the user to confirm on a real device before changing anything.
- **Preventive Rule**: When a page or iframe fails only in the agent's own browser, read the network log first. `ERR_BLOCKED_BY_CLIENT` means a client-side block (pane policy, extension, ad blocker), not a server error. Verify server-side with `curl` (status, size, `X-Frame-Options` / CSP `frame-ancestors`), then have the user check on their device. Don't "fix" a server for a client-only symptom.
- **Similar Situations**: Ad blockers or Pi-hole blocking assets, Safari's cross-site tracking prevention in iframes, corporate proxies, kiosk browsers with URL allowlists, mixed-content blocks.

### LL-0252 — A Roomba refused Home Assistant for two days after a host reboot; the robot allows only one local MQTT client and a stale socket held the slot

- **Root Cause**: After a planned kernel-update reboot of the server, Home Assistant's Roomba integration (roombapy) logged `connection lost ([Errno 111] Connection refused)` about 12 times an hour. The robot was up (it answered ping). `ss -tn` on the server showed one ESTABLISHED connection to the robot's port 8883 while every new connect from the same host was refused. iRobot robots accept a single local MQTT client, and that slot was held by a stale HA session. HA kept retrying on new sockets and was refused each time. Its bin-full and stuck alerts were silently dead.
- **Why It Happened**: Reconnect logic treated "refused" as transient and opened new sockets instead of closing the old one. Nothing surfaced it except the nightly log triage, which flagged it two days later.
- **Solution**: Restarted the Home Assistant container. That closed every socket, the integration reconnected on one fresh connection, and the robot reported state again (docked, battery 100%). There were 0 warnings in the following 25 minutes (expected ~5 at the old rate). If a restart hadn't worked, the next step was to restart the robot.
- **Preventive Rule**: When a device that allows only one client starts refusing connections, check for an existing connection first (`ss -tn | grep <device-ip>`). If your own host already holds one, the fix is to drop that session (restart or reload the integration), not to change the device or network. After any host reboot, check single-client device integrations for "connection refused" loops.
- **Similar Situations**: Other single-session local APIs (some robot vacuums, inverters, Modbus-TCP gateways, older IP cameras, serial-over-IP bridges), databases with a connection limit of 1, VPN servers allowing one session per credential.

### LL-0253 — `ssh host ~/script.sh` ran nothing because the local shell expanded `~` to the Mac's home; quote remote paths

- **Root Cause**: To let the user paste a secret without it appearing in chat, a hidden-input script was placed on the server and the user's terminal ran `ssh -t elitedesk ~/.config/ha/save-token.sh`. It failed with `/Users/<user>/.config/ha/save-token.sh: No such file or directory`: zsh on the Mac expanded the unquoted `~` before ssh sent the command. The script's own test then returned HTTP 404 because it targeted `localhost:8123`, which on that server is a different app's nginx; Home Assistant listens on 127.0.0.1:8127. An earlier "is HA up?" check had hit the same wrong port and falsely reported success.
- **Why It Happened**: Unquoted paths in an ssh command are resolved on the client. The port was assumed from the product's default instead of read from the host's config, even though the memory notes recorded it.
- **Solution**: Re-ran as `ssh -t elitedesk '~/.config/ha/save-token.sh'`. The token saved, and a test against the real tailnet URL returned 200. Fixed the script to use 127.0.0.1:8127 and stored the base URL next to the token so later calls read it instead of guessing.
- **Preventive Rule**: Single-quote any remote path or command passed to `ssh` (`ssh host '~/x.sh'`, or use `$HOME` inside single quotes). Before probing a service, read its real bind address from config, `docker port`, or `tailscale serve status`, never the vendor default. A readiness check must prove it reached the intended service (e.g. a product-specific endpoint like HA's `/manifest.json`), not just get any 200.
- **Similar Situations**: `scp`/`rsync` remote paths, `$VAR` expanding locally in double-quoted ssh commands, health checks that pass because a different service or a reverse proxy's default page answers on that port, Docker port remaps that differ from documentation.

### LL-0254 — Immich's "duplicates" were burst shots, not identical files; the storage-template job skipped itself right after it was enabled

- **Root Cause**: Cleaning up a 13.8k-asset Immich library, the Duplicates page listed 151 groups (329 assets). Every group turned out to be 2–3 consecutive camera shots (sequential `IMG_` numbers, 0–5 s apart, different file sizes). Immich flags duplicates by visual similarity (CLIP embedding distance), not by checksum; byte-identical uploads are already rejected at upload. Separately, the storage-template migration job, started seconds after `PUT /api/system-config` enabled the template, logged `Storage template migration disabled, skipping` and moved nothing.
- **Why It Happened**: "Duplicate" in Immich means "looks alike". The microservices worker read the old config value for the first run.
- **Solution**: Classified groups by time span before acting. Instead of trashing, created one stack per group (`POST /api/stacks`, Immich's suggested keeper first) plus a review album of the covers, so the user decides what to delete. Restarted the migration job; 19,256 of 19,302 files moved (46 hidden Live Photo `.MOV` halves stayed in `upload/`, harmless).
- **Preventive Rule**: Never auto-delete Immich "duplicates". Check capture-time spread and file numbers first; stack or hand them to the user. After changing Immich system config by API, check the next job's log line before trusting it ran, and re-run it if it says "disabled".
- **Similar Situations**: Google Photos / Synology Photos / PhotoPrism near-duplicate finders, any perceptual-hash dedupe tool, config-then-job sequences in apps with a separate worker process.

### LL-0255 — Switching Immich to date folders would have re-copied 148 GB to a mirror; replaying the path map moved the mirror locally instead

- **Root Cause**: A daily `rsync` mirror (no `--delete`) copied Immich's `upload/<user-id>/` to a laptop. Turning on the storage template renames every original to `library/<label>/<yyyy>/<yyyy-mm-dd>/<file>`. rsync matches by path, not content, so the next run would have downloaded all 148 GB again and left the old copy as a stale duplicate.
- **Why It Happened**: Server-side renames are invisible to a path-based sync.
- **Solution**: Exported `id|originalPath` from Postgres before and after the migration, joined them into an old→new map, and replayed it on the mirror with `os.rename` (19,256 moved, 0 missing). Then pointed the mirror script at both `upload/<id>` (new uploads land there first) and `library/<label>`. The next sync finished in 10 s with matching counts.
- **Preventive Rule**: Before any bulk rename or reorganize on a mirrored or backed-up tree, snapshot the old paths, and after it, replay the moves on every copy instead of re-syncing. Update the sync source paths in the same step.
- **Similar Situations**: Lightroom/Photos library reorganizations, Nextcloud folder moves with a local rsync copy, NAS share renames feeding Hyper Backup or rclone, Jellyfin/*arr renames mirrored elsewhere.

### LL-0256 — A Tailscale grant change failed to save because the policy's own `tests` block still expected the port to be denied

- **Root Cause**: Adding `tcp:2283` to a household member's grant in the tailnet policy, the save was rejected with `test(s) failed … address "homeserver:2283": want: Drop, got: Accept`. Earlier sessions had written a `tests` section listing every port that member must be denied, including that one.
- **Why It Happened**: Tailscale policy tests run on every save and guard exactly this kind of change; the grant and its test have to move together.
- **Solution**: Moved `homeserver:2283` from the member's `deny` test list to `accept` and saved again; reloaded the policy to confirm both edits persisted. (A first save attempt silently didn't persist because the page was navigated away before the save finished — always reload and re-read after saving.)
- **Preventive Rule**: When changing tailnet access, edit `grants` and `tests` together, and keep adding a test for every new allow or deny. After saving in the web editor, reload and read the policy back before reporting done.
- **Similar Situations**: OPA/Rego policy tests, firewall rule unit tests, Cloudflare Access / Zero Trust policies with test cases, any config with CI assertions on access.

### LL-0257 — Normal TV shows kept landing in the Anime library because Sonarr's Add Series dialog pre-selects the last root folder used

- **Root Cause**: Sonarr had two root folders (`/data/shows`, `/data/anime`) feeding two Jellyfin libraries. After one anime was added, every later "Add Series" defaulted to `/data/anime`, so four live-action shows ended up in Anime over a month (one fix, then it happened again). Seerr was not at fault: its default directory was `/data/shows`. Radarr also turned out to list `/data/shows`, `/data/anime` and `/data/home-videos` as movie root folders, though no movie used them.
- **Why It Happened**: The dialog remembers the previous choice per browser, so the wrong default is silent. Nothing checked placement after the add.
- **Solution**: A Sonarr Connect → Custom Script on the "On Series Add" event (`root-folder-guard.sh`, mounted read-only into the container). It reads the series from the API; a TVDB genre of `Anime` belongs in `/data/anime`, anything else in `/data/shows`. A wrong one is moved with `PUT /api/v3/series/{id}?moveFiles=true` and the user gets a push. Tested end to end by adding a throwaway series to the wrong folder, then deleting it. Removed Radarr's three stray root folders.
- **Preventive Rule**: When one *arr app feeds several libraries, enforce placement with an on-add hook instead of trusting the UI default. Audit every *arr app's root-folder list against the folders it should own.
- **Similar Situations**: Radarr 4K vs HD roots, Lidarr audiobook vs music roots, Readarr ebook vs audiobook roots, any import tool whose destination picker remembers the last value.

### LL-0258 — A hook script failed on first real use because the container's BusyBox grep has no `-P`, and a regex sent as curl JSON stored doubled backslashes

- **Root Cause**: The Sonarr hook read its API key with `grep -oP` (fine on the Ubuntu host). Inside the linuxserver Alpine image, BusyBox grep printed its usage text and the hook did nothing. Separately, a custom-format regex `\b(Esp|…)\b` sent through a shell-quoted `curl -d` JSON body was stored as `\\b…\\b` (a literal backslash plus `b`), so it matched nothing; one app showed a false match from another rule.
- **Why It Happened**: The script was written for the host shell, not the container's userland. The regex passed through two layers of quoting (shell, then JSON) and nobody read back the stored value.
- **Solution**: Replaced `grep -P` with `sed -n 's:.*<ApiKey>\([^<]*\)</ApiKey>.*:\1:p'`. Re-sent the regex from a Python script (`json.dumps`) and confirmed it through the app's own parse endpoint with titles that should and shouldn't match.
- **Preventive Rule**: Test hook scripts with `docker exec <container> <script>` before wiring them up, and avoid GNU-only flags (`grep -P`, `sed -i ''`, `date -d`) in scripts that run in Alpine images. Send structured bodies (regex, nested JSON) from a real JSON encoder, then GET the object back and test it with positive and negative examples.
- **Similar Situations**: Healthcheck commands in Alpine/distroless images, Home Assistant shell_command, n8n Execute Command, Kubernetes init containers, any API that stores user regexes (Radarr/Sonarr custom formats, Cloudflare WAF, Graylog extractors).

### LL-0259 — The *arr "Remove Completed" option never ran because torrents seeded forever, and the downloads folder looked like 292 GB while only ~75 GB was real

- **Root Cause**: Sonarr and Radarr had "Remove Completed Downloads" on, but they only remove a torrent after the client reports it finished seeding. qBittorrent had no share limit, so nothing ever finished and finished downloads piled up. `du` showed 292 GB, but 278 GB was hardlinks into the library (no extra space). The client still tracked only 9 active torrents; 61 folders were leftovers from torrents removed earlier. Two `.exe` files disguised as TV episodes were among the unlinked files.
- **Why It Happened**: Two settings in two apps have to agree (client share limit + *arr cleanup). Hardlinks make `du` on one side misleading.
- **Solution**: Set qBittorrent's share limits to ratio 0 / 0 minutes with action Stop. Edited `qBittorrent.conf` with the container stopped (no WebUI password needed); the first finished torrent was then stopped and removed by Radarr within a minute. Listed the client's real torrents from `BT_backup/*.fastresume`. Sorted the download folder by link count (`find -links 1` = only in downloads; `-links +1` = also in the library), deleted the unlinked junk with the user's OK, then the leftover folders, and verified every library file Radarr and Sonarr track still existed.
- **Preventive Rule**: When enabling *arr download cleanup, check that the client's share limit can actually finish. Before deleting anything in a hardlinked downloads tree, sort by link count and skip whatever the client still tracks; afterwards check that every file the *arr apps reference still exists.
- **Similar Situations**: Transmission/Deluge with seed-ratio goals, SABnzbd/NZBGet history cleanup, hardlinked backups (rsnapshot, Time Machine) where `du` overcounts, Docker overlay disk usage.

### LL-0260 — Jellyfin's Home Screen Sections hid six enabled rows and reshuffled the rest on every visit

- **Root Cause**: 16 sections were enabled, but `NumSectionsPerPage` was 10 with lazy loading off, so rows 11–16 never rendered. Most sections had `LowerLimit 0` and `UpperLimit 1–2`, and the plugin picks a random count in that range, so the screen changed on each visit. Several rows (Starring, Directed By, Studio, Decade) were nearly empty for a 43-movie library.
- **Why It Happened**: The plugin's defaults suit large libraries, and no one compared the enabled count with the per-page limit. Its config endpoints reject the server API key (they need a signed-in user), which hid the settings from scripted checks.
- **Solution**: Edited `plugins/configurations/Jellyfin.Plugin.HomeScreenSections.xml` with Jellyfin stopped: 11 sections in a fixed order, `LowerLimit = UpperLimit`, `NumSectionsPerPage` above the total row count, `CacheBustCounter` +1, thin rows disabled. Also hid an empty library's grey tile from My Media via each user's `MyMediaExcludes`. Checked on screen after the user signed in.
- **Preventive Rule**: For any "N of M sections" home-screen plugin, keep the page size at least the sum of enabled rows, and set fixed counts unless the user wants rotation. Size the enabled rows to the library; disable rows that will be empty.
- **Similar Situations**: Plex/Emby home hubs, Homarr/Homepage dashboards with item limits, Seerr Discover sliders, CMS widgets with random "featured" counts.

### LL-0261 — The weekly update check said "UNKNOWN" for two apps every week because their Docker Hub tag pages are flooded with nightly and PR builds

- **Root Cause**: The version lookup read only the 100 most recently updated tags (`/v2/repositories/<repo>/tags?page_size=100&ordering=last_updated`) and took the newest `X.Y.Z`. `linuxserver/prowlarr` has 15,880 tags, and its newest page is all `nightly-*`, per-arch and `-ls` builds; `amir20/dozzle` fills it with `pr-*` and `main-*`. No release tag was on the page, so the lookup returned empty, and a new major (Prowlarr 3.x) went unseen.
- **Why It Happened**: Hub returns one flat, recency-sorted list with no "releases only" filter. A repo that publishes many non-release tags pushes its real releases off page one; the code treated "nothing on page one" as "nothing found".
- **Solution**: When page one holds no release, query again with Hub's `&name=<major>.` filter (a substring match, so the strict `^X.Y.Z$` and major checks still decide). For the "newest of any major" value, probe from the installed major up to +3. A healthy first page still costs one call, and Hub being down still yields empty (reported UNKNOWN, never a guessed version). Hermetic test with a stubbed Hub plus three mutants; checked live against both repos.
- **Preventive Rule**: Never assume a registry's first page contains a release. Narrow the listing (name filter, or the registry's own release API) before giving up, and treat an empty lookup as UNKNOWN, not "up to date". Track the next major separately so a major jump is visible even when it isn't auto-applied.
- **Similar Situations**: GHCR and Quay tag listings, linuxserver.io and other images with nightly/arch tag floods, Renovate/Watchtower/Diun-style update checkers, Helm chart indexes, any "newest version" scrape of a paginated tag list.

### LL-0262 — The no-seed fix from LL-0259 worked for Radarr but not Sonarr, because Sonarr force-started its torrents

- **Root Cause**: Sonarr's qBittorrent download client had **Initial State = Force Start**, while Radarr used Start. qBittorrent doesn't apply share limits to force-started torrents, so every finished Sonarr torrent kept seeding (26 of them, 5–19 h each). Because they never stopped, Sonarr's "Remove Completed" never ran either. The per-torrent and category limits all said "use global", so the config looked correct.
- **Why It Happened**: LL-0259 proved the fix on a Radarr torrent only. One test case from one app was taken as proof for both apps that share the client.
- **Solution**: Compared the two apps' download-client fields via the API (`initialState` 1 vs 0) after the qBittorrent log showed "reached the share ratio limit" only ever for Radarr torrents. Set Sonarr to Start (API PUT, backup first, `testall` valid). The user stopped the existing forced torrents once in the WebUI; leftover download copies were cleared by link count with library counts checked before and after.
- **Preventive Rule**: When a fix touches a shared resource (a download client used by Sonarr and Radarr), verify it with a case from **every** app that uses it. In qBittorrent, check that no feeding app uses Force Start before relying on share limits.
- **Similar Situations**: Lidarr/Readarr on the same client, priority or "forced" flags bypassing queues in other tools (Kubernetes priority classes, job schedulers), any per-item override that silently skips a global policy.

### LL-0263 — A Synology third-party app (Tailscale) said "not authorized" only because the browser opened it in the same tab

- **Root Cause**: DSM third-party web UIs (`/webman/3rdparty/<pkg>/index.cgi/`) authenticate API calls with DSM's SynoToken. DSM hands that token over only when it opens the app in a **new window**. The Claude in-app browser pane opens DSM app launches in the same tab, so `api/data` returned 401 "not authorized" and the page spun forever.
- **Why It Happened**: The 401 was first blamed on the old catalog package (1.58), and a manual upgrade to 1.104.7 was done to "fix" it. The same 401 came back on the new version, which disproved that theory. The `api/auth` response (`needsSynoAuth: true`) and a test call with `X-Syno-Token` (200, `Status: NeedsLogin`) showed the real cause.
- **Solution**: The user opened DSM in Safari/Chrome, launched Tailscale from the DSM main menu (it opens a new window) and signed in there.
- **Preventive Rule**: When a DSM package UI returns 401 inside an embedded or automation browser, test the API with the SynoToken header before blaming the package version. Do interactive sign-ins for DSM third-party apps in a normal browser.
- **Similar Situations**: Any DSM 3rd-party package UI (Plex, Docker UIs, community packages), web apps that pass a CSRF/session token via `window.open`/opener, embedded browsers that collapse popups into the same tab.

### LL-0264 — `tailscale set --auto-update` silently does nothing on Synology; a weekly `tailscale update --yes` task does the job

- **Root Cause**: Tailscale's tailnet setting "Auto-update new devices" didn't apply to a NAS that installed the DSM .spk by hand (`node:tsAutoUpdate false`). Running `tailscale set --auto-update` as root via DSM Task Scheduler also left it `false`. As far as Tailscale's client-update code goes, Synology is treated as "can update manually, can't auto-update".
- **Why It Happened**: The first script's last line was a `grep` read-back, so Task Scheduler reported "Normal (0)" even though the line that mattered had failed. A second attempt used `synodsmnotify` to surface the output, but DSM 7 ignores raw-text notifications (it expects string keys), so nothing appeared.
- **Solution**: A DSM Task Scheduler task as root, weekly (Sun 04:00), running only `/var/packages/Tailscale/target/bin/tailscale update --yes`. The test run gave exit 0 and Tailscale was still running and reachable afterwards.
- **Preventive Rule**: In one-off diagnostic scripts, put the command under test **last** (or `set -e`), so the task's exit status reflects it. To read DSM Task Scheduler output, set a save folder under Task Scheduler → Settings; `synodsmnotify` is not a way to print raw text on DSM 7. Expect Tailscale on Synology to need a scheduled `tailscale update`, not auto-update.
- **Similar Situations**: Other self-updating agents on appliances (Unraid, TrueNAS apps, QNAP) where vendor packaging blocks the built-in updater; cron/CI jobs whose final `echo`/`grep` masks an earlier failure.

### LL-0265 — Synology DSM web API `set` calls reject partial updates (errors 2001 / 403)

- **Root Cause**: `SYNO.Core.FileServ.SMB set` (v3) with only `smb_min_protocol=2` returned error 2001, and `SYNO.Core.Network set` (v2) with only `server_name` returned 403. Both succeeded once **every field from the matching `get`** was sent back with the one value changed, each JSON-encoded.
- **Why It Happened**: These endpoints replace the whole config object instead of merging a partial patch. The errors don't name the missing fields.
- **Solution**: `get` → copy all keys → `JSON.stringify` each value → change the one key → `set`, then `get` again to verify. Settings with an undocumented rule schema (Firewall profile rules) were done through the Control Panel UI instead of guessing a payload, since a bad firewall rule can lock everyone out of the NAS.
- **Preventive Rule**: For DSM `SYNO.Core.*` settings APIs, always do a read-modify-write with the full object and verify with a fresh `get`. Use the UI for anything that can cause a lockout (firewall, network interfaces) when the payload schema isn't known.
- **Similar Situations**: Other appliance APIs with replace-style PUTs (UniFi, pfSense/OPNsense config endpoints, *arr `PUT /api/v3/...` which also need the full resource).

### LL-0266 — Self-signed appliance certificate blocks browser automation; fix the cert, not the check

- **Root Cause**: The Claude browser pane refused Synology DSM on https (self-signed `Synology Inc. CA`, ERR_CERT_AUTHORITY_INVALID). Plain http :5000 loaded the shell, but every DSM script came back `ERR_BLOCKED_BY_CLIENT`, leaving a blank page.
- **Why It Happened**: Automation browsers don't offer a "proceed anyway" path for untrusted certificates, and they block insecure subresources from non-localhost origins. The appliance only ever had its factory certificate.
- **Solution**: Install a publicly trusted certificate for the device's tailnet name. On Synology with the Tailscale package: a root Task Scheduler task running `/var/packages/Tailscale/target/bin/tailscale configure synology-cert` (monthly, since the certs last 90 days), then **Control Panel → Security → Certificate → Settings → assign it to "DSM Desktop Service"**. Importing the cert alone does NOT make DSM serve it. Verify with `openssl s_client -connect host:5001 -servername host | openssl x509 -noout -issuer` (expect Let's Encrypt).
- **Preventive Rule**: When a self-hosted admin UI must be driven by an agent, give it a trusted certificate (tailscale cert / ACME) before starting. Never try to bypass certificate checks. After installing a cert, always check which cert the service actually serves.
- **Similar Situations**: Proxmox, UniFi, iDRAC/iLO, routers, any appliance web UI on a self-signed cert. Note: `tailscale configure synology-cert` is hidden on non-Synology builds (`unknown subcommand` on Linux is expected).

### LL-0267 — Mesh Wi-Fi satellite between NAS and server caps LAN copies at ~10 MB/s

- **Root Cause**: NFS between the EliteDesk and a new DS425+ ran at 6.8 MB/s write and 11 MB/s read, even though both NICs reported 1000 Mb/s full duplex. One box was wired to an Orbi satellite, so all traffic crossed the satellite's wireless backhaul.
- **Why It Happened**: "Both are wired" was assumed to mean a wired path. On a mesh, a device wired to a satellite is only as fast as the satellite's backhaul.
- **Solution**: Put the NAS and the server on the same mesh unit or a shared switch, then re-test. Diagnose with (1) link speed on both ends (`/sys/class/net/*/speed`, DSM Network Interface), (2) ping RTT (wired LAN < 0.5 ms; 2–20 ms with jitter means wireless hops), (3) a 1 GB `dd ... conv=fsync` to the mount.
- **Preventive Rule**: Before planning a bulk data migration to a NAS, measure real throughput and RTT between the two hosts first. Ask where each box is physically plugged in on mesh networks. Storage and compute should share a switch.
- **Similar Situations**: Backups to a NAS in another room, Plex/Jellyfin buffering from a NAS, Time Machine over a mesh, any "gigabit but slow" complaint on Orbi/Eero/Deco.

### LL-0268 — Binding a container to a mount point itself silently drops the "drive missing" guard

- **Root Cause**: The arr/qBittorrent/Jellyfin containers had bind-mounted `/mnt/backup/media`, a subfolder on the T5. With `create_host_path: false`, they refused to start when the drive was missing, because that subfolder then didn't exist. After the move to the NAS, the bind source became `/mnt/nas/media`, which is the NFS mount point itself. A mount point always exists as an empty directory on the root disk, so the guard could never trigger. With the NAS off at boot (`nofail`), downloads would have filled the server's root disk.
- **Why It Happened**: The guard depended on a path detail (a subfolder of the mount) that nobody wrote down. Repointing the path to a mount root kept the flag but removed what made it work.
- **Solution**: Unmount, run `chattr +i` on the empty underlying mount-point directory, then remount (ext4 root; the flag sits on the hidden dir, so the mounted share is unaffected). While unmounted, writes fail with EPERM, so apps report missing folders instead of writing locally. Verify by unmounting and trying `touch` before remounting. Script: ops `nas/boot-guard.sh`. Undo: umount, `chattr -i`, mount.
- **Preventive Rule**: When repointing a bind mount to new storage, re-check what stops the container if that storage is absent. `create_host_path: false` only guards a path *below* the mount point. For a mount root, make the mount-point dir immutable, or use `RequiresMountsFor=` for services that must not start without it.
- **Similar Situations**: Any NFS/SMB/USB mount with `nofail` used by Docker, backup jobs writing to `/mnt/<disk>`, Immich/Jellyfin libraries on external drives, cron jobs that `rsync` into a mount point.

### LL-0269 — Programs on a Synology NAS can't dial out over Tailscale; let the other side connect in

- **Root Cause**: A Beszel agent on a DS425+ (Container Manager, host networking) was set to connect OUT to its hub at a tailnet HTTPS address. It started fine, but logged nothing, and the hub never saw a single connection attempt.
- **Why It Happened**: Synology's Tailscale package runs in userspace-networking mode by default. The NAS is reachable *on* the tailnet, but its own processes and containers have no tun interface, so they cannot open connections *to* tailnet addresses. The failure is silent: no error, just retries.
- **Solution**: Reverse the direction. Run the agent in listen mode (Beszel: `LISTEN: "45876"` + the hub's public `KEY`, no `HUB_URL`/`TOKEN`) and let the hub connect in over the LAN. Prove it from the hub host with `nc <nas-ip> <port>` (expect the agent banner, e.g. `SSH-2.0-beszel_…`).
- **Preventive Rule**: On a Synology, assume NAS-side software can't reach tailnet IPs. Design agents and backups so the NAS is the target, or use LAN addresses. If NAS-initiated tailnet traffic is truly required, Tailscale's `configure-host` / tun mode needs root SSH, which is a bigger change. Also: Synology's Docker does **not** create missing bind-mount source folders (`Bind mount failed`), so create them in File Station first.
- **Similar Situations**: Any agent, exporter or backup client on a Synology (Uptime Kuma push, node_exporter, restic/rclone to a tailnet server, Hyper Backup to a tailnet target), and other appliances that run Tailscale in userspace mode (some routers, containers without `/dev/net/tun`).

### LL-0270 — Piping restic into `head` leaves a stale lock that fails the next check or prune

- **Root Cause**: A quick probe ran `restic ls --json latest | head -3` (and `restic ls latest | grep -m1 …`) against a live backup repository. A few minutes later the monthly restore test's `restic check` on that repo failed, and the failure message was blank.
- **Why It Happened**: `head` and `grep -m1` close the pipe early, so restic dies from SIGPIPE before it can delete its lock file. Its non-exclusive lock stays in `locks/`. Commands that need an exclusive lock (`check`, `prune`, `forget --prune`) then refuse with "repository is already locked by PID …", and they don't wait by default. The test's error filter only looked for "error|fatal", so it showed an empty reason.
- **Solution**: Confirm no restic process is running (`pgrep -a restic`, `restic cat lock <id> --no-lock` shows the PID and time), then `restic unlock`, which only removes stale locks. Rerun the check (it passed). Also widen the failure message: match "locked" too, and fall back to the log's last lines when nothing matches.
- **Preventive Rule**: Don't cut off restic's output on a repo that real jobs use. Send it to a file or `/dev/null` first and trim afterwards (`restic ls --json latest > /tmp/x; head -3 /tmp/x`), or add `--no-lock` for read-only listing. Failure messages in scripts should never be allowed to come out blank: fall back to the raw log tail.
- **Similar Situations**: Any tool that takes a repository or database lock and gets killed mid-run (borg, kopia, git `index.lock`, apt/dpkg locks, sqlite journals), and any one-liner that pipes a locking command into `head`, `grep -m` or `timeout`.

### LL-0271 — `brctl download` does nothing on current macOS; reading a file is what pulls it down from iCloud

- **Root Cause**: Copying 18 GB of iCloud Drive into Synology Drive. 403 of 564 files were cloud-only ("dataless"). `brctl download <folder>` returned straight away, and a loop counting dataless files with `find -flags +dataless` showed no change for four minutes.
- **Why It Happened**: On this macOS (Darwin 27) `brctl download` no longer triggers anything, for a folder or a single file. The File Provider fetches a cloud-only file only when something actually opens and reads it.
- **Solution**: Read each cloud-only file once (`find "$SRC" -type f -flags +dataless -print0 | while IFS= read -r -d '' f; do cat "$f" >/dev/null; done`), count the dataless files again until there are 0, then `rsync -a`, then check with `rsync -a -n -c -i` (0 lines = identical). iCloud downloaded at about 3.7 MB/s.
- **Preventive Rule**: Before copying out of iCloud Drive (or any File Provider folder), count the dataless files and make that count 0 by reading them. Don't trust `brctl` to do it. Check the copy by content (`rsync -c`), not by file count.
- **Similar Situations**: OneDrive / Dropbox / Google Drive "online-only" files on macOS, and backups or rsyncs of `~/Library/Mobile Documents` or `~/Library/CloudStorage`. A tool reading a cloud-only file can stall or time out while it downloads.

### LL-0272 — Synology Drive on macOS: "user-disabled" in `fileproviderctl dump` is the real switch, and trailing-space names don't sync

- **Root Cause**: (1) After the Drive client connected, every read or write in `~/Library/CloudStorage/SynologyDrive-*` timed out. The dump showed `enabled: no`, which was read as "sync is off". After the user turned the extension on, it still timed out. (2) A folder whose name ended in two spaces failed to copy in (`fstatat: No such file or directory`).
- **Why It Happened**: (1) `enabled: no` sits in the domain's *indexer* section, so it's about Spotlight, not sync. The real state is a line in the provider block, `(⏹ user-disabled)`. There are two separate switches: allowing the extension in System Settings > Login Items & Extensions, and turning on the location itself (Finder sidebar "Enable", or the ⓘ next to File Providers). (2) Synology Drive, like Windows/SMB, refuses names that end in a space.
- **Solution**: (1) Run `fileproviderctl dump | grep -A15 user-disabled`. Have the user turn on the *location*, then check by writing a test file and seeing it on the server. (2) Copy that folder in under a trimmed name and verify that folder's files by checksum. Leave the source alone.
- **Preventive Rule**: When a macOS cloud folder hangs, look for `user-disabled` in the provider section and don't read the indexer's `enabled:` line as sync state. Before moving a file tree onto a NAS / Synology Drive / SMB, look for names ending in a space or dot: `find . -name '* ' -o -name '*.'`.
- **Similar Situations**: OneDrive, Dropbox and Google Drive on macOS's File Provider. Copying Mac files to SMB shares, Windows or OneDrive, which reject trailing spaces or dots and the characters `<>:"|?*`.
