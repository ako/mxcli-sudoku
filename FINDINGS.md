# mxcli / MDL findings

Issues and limitations hit while building this Sudoku app end to end in MDL —
domain model, a logic solver, a number pad, a dark theme, notes, undo/redo and a
completion page — against **mxcli `2a4494a`** (branch `main`) and **Mendix 11.12.1**.

**Verification pass (2026-07-25).** Every repro below was re-run against a build
of `main` + open PRs **#26, #27, #28, #29** (merge head `6f976d95`), side by side
with the pinned build, on a scratch copy of the project. Results are recorded per
entry; the summary table is at the end. Two of my original entries turned out to
be **my own misdiagnosis** and are corrected in place — #9 and, partly, #3.

Each entry has the symptom, a minimal repro, and the workaround actually used —
with one exception: **#31 began as a code review of an unmerged PR** rather than
observed behaviour of a shipped build, and says so.
Severity is from the point of view of someone authoring an app with mxcli:

| | |
|---|---|
| **Bug** | mxcli accepts something Mendix rejects, or docs contradict behaviour |
| **Gap** | `mxcli check` passes, `mx check` fails — the pre-flight missed it |
| **Limitation** | Works as designed, but the design blocks a reasonable thing |
| **Docs** | Documentation is wrong or missing |

---

## 1. `randomInt()` is documented but does not exist

> **FIXED (docs), PR #28.** `write-microflows.md` now states "No `randomInt`. Mendix has no `randomInt` function. Use `random()`". The expression itself is still accepted by `mxcli check` and still fails at build — validating expression function names remains open.

**Bug / Docs / Gap.** `.ai-context/skills/write-microflows.md` lists
`randomInt($max)` under "Special Values". It parses, passes
`mxcli check --references`, and then fails at build:

```
[error] [CE0117] "Error(s) in expression." at Create variable activity
```

— once per use. Eight uses produced eight identical, location-free errors.

```mdl
declare $r integer = randomInt(9);      -- passes mxcli check, fails mx check
```

**Workaround:** `round(random() * 8)`. Note `random()` returns a Decimal, so the
`round()` is required for an integer target (see #2).

**Suggested fix:** drop `randomInt` from the skill docs, or implement it. Ideally
`mxcli check` would validate expression function names against the Mendix
expression grammar, which would catch this class of error before a build.

---

## 2. Decimal-returning functions assigned to integers (CE0117)

> **Open.** Not claimed by these PRs; `mxcli check` still passes `declare $n integer = secondsBetween(...)`.

**Gap.** Mendix `div`, `random()` and `secondsBetween()` all return Decimal.
Assigning to an `integer` variable is a build error, not a check error:

```mdl
declare $n integer = secondsBetween($a, $b);   -- CE0117 at mx check
declare $n integer = round(secondsBetween($a, $b));   -- fine
```

`div` is documented (MDL041). `random()` and `secondsBetween()` are not, and
`mxcli check` flags none of them. Hit twice in this build.

---

## 3. `not` before an attribute path does not parse

> **FIXED (diagnostics), PR #29 — and my original entry was partly wrong.** `not($Cell/"IsInvalid")` **parses on both builds**: the operator works, it just needs parentheses, which I never tried. The PR turns the old 3-screen token dump into: "Mendix requires parentheses around a negated expression … `if not($Cell/IsInvalid) then …` (correct)". So the real defect was the error message, and it is fixed.

**Bug.** Boolean negation of an entity path fails in the MDL grammar:

```mdl
if not $Cell/"IsInvalid" then    -- line N:15 missing THEN at '$Cell'
if $Cell/"IsInvalid" = false then  -- works
```

`not` is documented as a supported operator ("Boolean Logic" in
write-microflows.md), with `$Result = not $A;`. It appears to work only on plain
variables, not on paths. The error message points at the wrong token, which makes
this slow to diagnose.

---

## 4. `index ... on (...)` inside `create entity` does not parse

> **Open.** Still `extraneous input 'on' expecting '('`, still followed by the unrelated "unescaped apostrophe" hint.

**Bug / Docs.** `mdl-entities.md` documents entity indexes:

```mdl
create persistent entity M."Cell" ( ... )
index idx_cell_position on ("Row", "Col");
```

Result: `line N:24 extraneous input 'on' expecting '('`. No variation tried
(unquoted name, quoted name, `index ("Row")`) parsed. Indexes had to be dropped
from the model.

---

## 5. One `alter entity` accepts `default` only on its first `add`

> **FIXED, PR #28.** The multi-`add` repro now returns `✓ Syntax OK (2 statements) / Check passed!` where the pinned build reported `no viable alternative at input '9'`.

**Bug.** Multiple `add attribute` clauses in a single `alter entity` parse, but
only the first may carry a `default`:

```mdl
alter entity M."Game"
  add attribute "A": integer default 9,
  add attribute "B": integer default 9;    -- no viable alternative at input '9'
```

**Workaround:** one `alter entity` statement per attribute. This build needed 25
of them where 3 would have done.

---

## 6. `autonumber` without a default fails the build

> **PARTIALLY FIXED, PR #28.** `create entity` with a seedless autonumber is now caught at check time: `✗ autonumber attribute 'Code' has no seed — the build fails CE7247 [MDL023]`. But the `alter entity … add attribute "X": autonumber` path — the one this app actually used — still passes check, writes a seedless attribute, and fails `mx check` with CE7247.

**Gap / Docs.** Adding an autonumber and nothing else:

```mdl
alter entity M."Game" add attribute "PuzzleNo": autonumber;
```

passes `mxcli check` and fails `mx check` with
`[CE7247] "Value cannot be empty." at Attribute 'M.Game.PuzzleNo'`. The
autonumber needs a seed: `autonumber default 2831`. Not mentioned in
`mdl-entities.md`, which shows `CustomerNumber: autonumber` with no default.

---

## 7. `autocreateddate` silently renames the attribute, and is unbindable

> **FIXED, PR #28.** Now warns at check time with **MDL022**: "attribute 'StartedAt: AutoCreatedDate' is renamed to the fixed system member 'CreatedDate' on write — the declared name is discarded", plus the fix ("this is a Mendix system member and cannot be bound in a widget; use a plain attribute … and set it yourself"). Both halves of the trap are covered.

**Bug / Docs.** Two surprises in one attribute type. Declaring:

```mdl
create persistent entity M."Game" ( "StartedAt": autocreateddate );
```

produces an attribute called **`CreatedDate`** — the declared identifier is
silently discarded. `describe entity` then shows `CreatedDate: AutoCreatedDate`.

Worse, binding it in a widget fails the build:

```
[CE1613] "The selected attribute 'M.Game.CreatedDate' no longer exists."
   at Text 'sdPuzzleDate'
```

because `autocreateddate` maps onto Mendix's **system** `createdDate` member,
which is not a regular attribute a widget can bind. The error text ("no longer
exists") is actively misleading — the attribute does exist and `describe` shows it.

**Workaround:** declare an ordinary `datetime` and stamp it yourself
(`"DealtAt" = [%CurrentDateTime%]`).

---

## 8. XPath constraints reject arithmetic

> **Open (message improved).** Still a parse error; the new build appends `[see: mxcli syntax <topic>]`.

**Limitation.** A `where [...]` constraint cannot compute:

```mdl
retrieve $M from M."Move" where [... and "Seq" = $Game/"MoveSeq" + 1] limit 1;
-- line N:66 mismatched input '+' expecting ']'
```

**Workaround:** compute into a variable first, then compare against it. Fine once
known, but the failure is a parse error rather than a message about XPath.

---

## 9. `mxcli check --references` rejects same-file forward references

> **WITHDRAWN — my misdiagnosis.** A synthetic repro (caller in statement 1, callee in statement 2 of the same file) **passes on both builds**. Re-reading my session: the definitions had never been appended to the file — a guard in my own generator script misfired — so the microflows genuinely did not exist and the checker was right. The checker behaves as documented. Ordering files by dependency is still good practice, but it was not required here.

**Bug.** The docs state the reference checker "automatically skips references to
objects that are created within the same script". It does not — it appears to
resolve in file order, so a microflow that calls one defined **later in the same
file** is reported as missing:

```
- microflow not found: Sudoku.ACT_LogMove (referenced by call microflow)
```

even though `ACT_LogMove` is created by statement 8 of that same script.

**Workaround:** order definitions by dependency inside each file. Sensible
practice anyway, but it is not what the documentation promises.

---

## 10. Scripts are not re-runnable, and exec stops at the first error

> **Half fixed as of `e3f7f061e`; the remedy is still dangerous, see #24.**
> `alter entity … add attribute` is still non-idempotent and `exec` still halts
> at the first error — but it no longer leaves the project half-applied. A script
> that aborts at statement 2 now rolls statement 1 back and says so
> (`Nothing was written: statement 1 was rolled back, and the project is as it was
> before exec`), verified at byte level: **0 of 436 files changed**. The
> re-runnability complaint stands; the data-loss hazard behind it does not.

**Limitation.** `alter entity ... add attribute` fails if the attribute exists,
and there is no `add attribute if not exists` (nor `create or replace` for
entities/associations — only for microflows and pages). Because `exec` halts on
the first error, re-running a domain script that is 90% already-applied applies
**none** of the remaining 10%:

```
Error: attribute 'DateLabel' already exists on entity Sudoku.Game
```

**Workaround:** hand-split the delta into a scratch file and run that. A
`--continue-on-error` flag, or idempotent `add`, would make domain scripts
maintainable.

---

## 11. `alter page ... insert` is not idempotent either

**Limitation.** Re-running an ALTER that inserts a widget:

```
Error: failed to insert: duplicate widget name 'btnNew'
```

and if the anchor widget was removed by a later page rewrite:

```
Error: failed to insert: widget "btnReset" not found
```

There is no conditional insert and no `drop widget if exists`, so a page script
plus its ALTERs cannot be replayed without hand-editing.

### The consequence is worse than a failed statement: it truncates the script

Hit twice while adding the variant boards, and both times it cost real time
because the symptom does not point at the cause. `exec` halts at the first
error, so a non-idempotent ALTER sitting in the *middle* of a file means every
statement after it silently never runs — on the second and every subsequent
pass. `07-home.mdl` had this shape:

```
create or replace page Sudoku.Home        -- has a card calling ACT_NewMix
...
alter page Sudoku.Game_Done { insert ... }  -- fails on pass 2
create or replace microflow Sudoku.ACT_NewDiagonal
create or replace microflow Sudoku.ACT_NewMix
```

On a fresh project this applies cleanly and everything looks fine. On a re-run
the ALTER fails, and the two microflows below it are never written. What you
observe is a *page* that has silently stopped matching its script — the new
card is missing from the served Home — while the error text talks only about a
duplicate widget on an entirely different page. Nothing connects the two.

The failure is loud but the *loss* is silent: `exec` reports the error and
stops, and never says "12 statements after this point were not applied." A
count of skipped statements in the error would make this diagnosable in
seconds instead of a build-by-build bisect.

The workaround is structural and unpleasant: every non-idempotent statement has
to be manually sorted to the end of its file, with a comment explaining why
nothing may be appended after it. That is a constraint the script author has to
carry in their head, and it gets violated the moment someone appends to the
bottom of the file — which is the natural thing to do.

---

## 12. `create or replace page` silently drops ALTER-added widgets

**Limitation (worth documenting).** Recreating a page discards anything a later
ALTER had inserted. Combined with #11 this makes "page + patch" pipelines
fragile: re-running the page script drops the patch, and re-running the patch
then fails or double-inserts depending on ordering.

---

## 13. Layering scripts lets an earlier file silently revert a later one

**Limitation / workflow hazard.** With `create or replace microflow`, keeping an
old definition in file A and an override in file B means re-running A silently
reverts B's version. That produced a build where the page bound
`ACT_ApplyValue(Cell)` while the pipeline had last written `ACT_ApplyValue(Game)`:

```
[CE1613] "The selected parameter 'Sudoku.ACT_Set4.Cell' no longer exists."
```

Nothing warns about it. The fix was structural — make script numbering the
dependency order and keep exactly one definition of each element.

---

## 14. Warm-loop: a page-structure change can leave the client bundle unbuilt

**Bug.** After a `create or replace page` that changes structure,
`mxcli run --local --watch` reported a successful reload while the browser 404'd
on the page's chunk:

```
[Client] An error occurred while loading page 'Sudoku.Game_Play' ...
  Failed to fetch dynamically imported module:
  http://127.0.0.1:8080/dist/pages/Sudoku.Game_Play.js   → 404
```

`mx check` was clean; the board simply never rendered. Restarting `mxcli run`
(forcing a full client bundle) fixed it every time. Hit twice.

---

## 15. Running `mxbuild` by hand wedges a live `mxcli run --watch`

> **IMPROVED, PR #28.** The warm loop now prints the serve response verbatim instead of only the generic message, so the real cause is visible. The underlying clash (two writers on `deployment/`) is unchanged.

**Limitation.** Both processes write `deployment/`. Running `mxbuild` manually to
read a SCSS compile error left the watch loop failing every subsequent build with:

```
build failed: The project cannot be deployed, because it contains errors.
```

while `mx check` reported **0 errors** — a misleading message pointing at the
model rather than the clash. Recovery: stop the loop, delete `deployment/model`
and `deployment/web`, restart.

**Suggestion:** `mxcli run` could detect a foreign writer, or surface the real
mxbuild error rather than the generic "contains errors".

**Seen again from `mx check`, not just `mxbuild`.** Running the validator while
the loop was live produced a build failure whose only Error entry was
`"Could not check expression. Checking will resume after the next change."` —
the serve process had been knocked out of a consistent state by the other
reader. The raw output being surfaced (the PR-build improvement above) is what
made that diagnosable at all. Recovery is cheaper than the original: touch any
source file and let the next build go through. Worth knowing that `mx check` is
a foreign writer too, since it looks read-only.

---

## 16. `mxcli run --hub` registers once and never re-registers

> **FIXED, PR #27.** `runlocal.go` now runs a heartbeat that re-registers on a hub restart and restarts the tunnel if the reverse port moved, printing "Re-registered with hub after restart; preview available at …". Covered by a new unit test (`hubclient_reregister_test.go`), which passes. Not re-tested end to end, since that needs the hub restarted.

**Bug.** The chisel transport reconnects on its own — the log shows 26 failed
attempts then `Connected` — but the hub **registration** is sent only at startup
(`grep -c "Registering with hub"` → 1 for a whole session). So after the hub
restarts, the tunnel looks healthy locally while the hub lists no session and the
public URL returns nothing.

This is hard to diagnose because the local side reports success. The symptom for
a user is "the page loads but every action fails" (static assets cached, `/xas/`
unreachable).

**Suggestion:** re-send the registration on each successful reconnect.

---

## 17. `mxcli run` requires an absolute `-p` path

> **FIXED, PR #28.** Verified end to end: `mxcli run --local -p Sudoku/Sudoku.mpr` from the parent directory boots the app on the new build; the pinned build fails with "the project file path should be an absolute path".

**Limitation / message quality.** A relative path fails with MxBuild's raw error
plus a Windows-flavoured JSON sample:

```
Error: initial build failed: the project file path should be an absolute path.
{ "sampleRequestModels": [ { "projectFilePath": "C:\\Users\\..." } ] }
```

mxcli could simply resolve the path before handing it to MxBuild.

---

## 18. Widgets cannot take a dynamic inline style

**Limitation (Mendix, worked around in MDL).** `Style:` is static and
`DynamicClasses:` returns class names, so anything with a computed dimension —
a progress bar, a bar chart — needs a class per discrete step. Both are done here
by publishing a 0..20 bucket from a microflow and generating 21 CSS classes:

```scss
@for $i from 0 through 20 { .sd-pb-#{$i} { width: $i * 5%; } }
```

Workable, but worth documenting as the idiom, since it constrains the domain
model (an extra bucket attribute per animated dimension).

---

## 19. Buttons cannot pass literal arguments, and cannot hold rich content

**Limitation (Mendix).** Two separate constraints that together shape the design:

- A button can only map **object** parameters from the page context, so a
  9-key number pad needs nine wrapper microflows (`ACT_Set1`…`ACT_Set9`) over one
  real implementation.
- An `actionbutton` cannot contain child widgets, so a key showing a digit over a
  "4 LEFT" label has to be a `container` with `OnClick:` instead.

`container (OnClick: microflow M.ACT_X(Param: $currentObject))` works well and is
the more flexible primitive — worth promoting in `create-page.md`, which
currently documents `OnClick` only in passing.

---

## 20. Attributes cannot be indexed from a widget, forcing wide entities

**Limitation.** Pencil marks are nine booleans per cell (`N1`…`N9`) rather than
one packed string, purely because a widget cannot index into a string and each
mark needs its own visibility expression. That also makes the toggle microflow a
nine-branch `if` chain. A packed representation would be far cleaner server-side
but unrenderable client-side.

---

## 21. `mxcli lint` MPR008 is unusable on generated microflows

**Limitation.** MDL auto-positions activities on the Studio Pro canvas; loop-heavy
microflows overlap and produce a wall of warnings (27 for one microflow):

```
⚠ Activities '(unnamed)' (1190,80) and '(unnamed)' (1190,80) overlap ...
   Each MDL statement that creates a canvas activity needs its own @position
```

Requiring a hand-written `@position` per statement is not viable for a 200-line
generated microflow. Auto-layout on write, or suppressing the rule for
MDL-authored flows, would help.

---

## 22. Documentation says SCSS partials cannot be created

**Docs.** `migrate-design-prototype.md` states the agent "generally **cannot**
create new SCSS partials (only existing files are writable)" and that all custom
styles must go inline in `main.scss`. In practice creating
`theme/web/_sudoku.scss` and adding `@import "sudoku";` to `main.scss` worked
fine and keeps the theme far more readable. The guidance appears stale.

---

## 23. Theme compile errors surface late and generically

> **FIXED, PR #28.** Verified end to end on a scratch copy: injecting a bad SCSS rule now yields the compiler's own message in the watch loop — `Error: Expected expression.`, the offending source line with a caret, and `_sudoku.scss 768:34`. The pinned build printed only `build failed: An error occurred while compiling Theme files`.

**Limitation.** A SCSS error is reported by the watch loop only as:

```
build failed: An error occurred while compiling Theme files
```

with no file or line. Getting the real message (`Expected expression.
_sudoku.scss 180:35`) required running `mxbuild` by hand — which then caused #15.
Surfacing the compiler's own message in the watch output would remove that trap.

---

---

## 24. `CREATE OR MODIFY` is suggested for "already exists" — and silently deletes attributes

**Bug (data loss).** Re-running a create-only script produces:

```
statement 4: entity already exists in project: Sudoku.Game
             — use CREATE OR MODIFY to update it
```

Following that advice with anything less than the entity's **complete** attribute
list replaces the attribute set rather than merging it. On a partial definition:

```mdl
create or modify persistent entity Sudoku."Game" (
  "Level": Sudoku."Difficulty" default Easy,
  "ProbeReRun": integer default 7
);
```

`Sudoku.Game` went from **36 attributes to 2**, and `mx check` went from 0 errors
to **55**, all `CE1613 "... no longer exists"` across every microflow and page that
referenced a dropped attribute. On a project with data, those are dropped columns.

Present in both the pinned and the PR build. The hazard is the pairing: the error
text recommends the command, and the command is destructive unless the script
happens to be the entity's full definition. Either the message should say
"redefines the entity — list every attribute", or the command should merge.

**Workaround used in this project:** never re-run `01`/`02`; extract the delta into
a scratch file and apply that.

---

## 25. `mxcli run --local` swallows the Mendix runtime log

**Gap.** The warm loop prints its own progress — build, reload, hub connection —
but the runtime's own log never surfaces anywhere a developer can read it:

- The runtime's stdout and stderr are a pipe consumed by `mxcli`
  (`/proc/<runtime-pid>/fd/1 -> pipe:[…]`, same inode for fd/2), so redirecting
  `mxcli run` to a file captures mxcli's lines only.
- `~/.mxcli/logs/mxcli-<date>.log` is a structured record of MDL sessions
  (`session_start`, `execute`, `session_end`). Zero runtime lines.
- `run` has no `--log-file`, `--verbose` or log-level flag.
- The M2EE admin API on 8090 answers `runtime_status` (`running`) with the local
  password, but `get_log_messages` returns `{"result":-5,"message":"Action not
  found."}`.

So when a microflow throws server-side, the browser shows the generic Mendix
error dialog and there is **nothing to correlate it against** — no stack trace,
no log node, no `LOG ERROR` output from your own microflows either. Debugging
falls back to reproducing in the client and reading the `/xas/` response bodies
off a Playwright page, which is a poor substitute for a stack.

This cost real time on an "error when selecting a cell" report: the whole
server side had to be excluded by other means (driving the UI, and querying
PostgreSQL directly) before the cause turned out to be client-side.

**Ask:** tee the runtime's stdout to `<project>/.mxcli/runtime.log` — or add
`--runtime-log <path>`. The pipe is already being read; writing it through costs
almost nothing and makes the warm loop debuggable.

### Retested against PR #38 (`6d3cde89`) — tee landed, **but the app log is not on stdout**

The tee itself works exactly as asked: `run` announces
`Runtime log: <projectDir>/.mxcli/runtime.log` at boot, creates the file, appends
across restarts behind a `=== runtime start <ts> ===` marker, and `--runtime-log`
overrides the path (`-` disables). `go test ./cmd/mxcli/docker/...` passes.

What it captures is only what the JVM writes to fd 1/2 — four lines:

```
=== runtime start 2026-07-26T05:39:55Z ===
Picked up JAVA_TOOL_OPTIONS: …
[rtlauncher:container$] INFO Container start took 6182. Ready to accept admin requests.
```

The **Mendix application log is not on stdout at all.** It is delivered to log
subscribers, and the standalone runtime boots with none attached. Proof: a probe
copy of `ACT_SelectCell` with `log info|warning|error node 'ProbeNode' …`, driven
by a real click — **0 lines** in `runtime.log`. Then a forced runtime exception
(`change` on an empty object) — also **0 lines** in `runtime.log`, while the
browser showed the generic "An error occurred, please contact your system
administrator."

Attaching a subscriber by hand puts everything where it was wanted:

```bash
curl -H "X-M2EE-Authentication: $(printf 'mxcli-local-dev' | base64)" \
     -H 'Content-Type: application/json' -d '{"action":"create_log_subscriber",
       "params":{"name":"file","type":"file","autosubscribe":"INFO",
                 "filename":"…/.mxcli/runtime.log"}}' http://127.0.0.1:8090/
```

and the same click then yields the log nodes *and* the microflow stack, pinned to
the exact activity:

```
INFO    - ProbeNode: MXCLI-PROBE-INFO selection flow entered
WARNING - ProbeNode: MXCLI-PROBE-WARN selection flow entered
ERROR   - ProbeNode: MXCLI-PROBE-ERROR selection flow entered
ERROR   - Connector: … Change object 'Some(Nothing)' should not be null
            at Sudoku.ACT_SelectCell (Change : 'Change 'Nothing' (IsSelected)')
          com.mendix.modules.microflowengine.MicroflowException: …
```

**Remaining ask:** call `create_log_subscriber` once during boot, right beside the
existing `update_configuration` call in `localboot.go`, pointing at the same
`RuntimeLogPath`. One caveat: `create_log_subscriber` with no params returns a
bare `JSONException`, so the params are required. `get_log_messages` is still not
an action on this runtime, so the subscriber — not polling — is the route.

Keeping the stdout tee is still worth it: JVM-level failures (OOM, a runtime that
dies before the admin API is up) never reach a subscriber.

### Retested against PR #39 (`a2f8d823`) — the subscriber is registered but never started

`Start` now calls `create_log_subscriber` with
`{type: file, name: mxcli-run-local, autosubscribe: INFO, filename: <abs RuntimeLogPath>, max_size: 1GiB, max_rotate: 0}`, on every start so a restarted JVM
is re-attached, best-effort so a logging failure can't fail the boot.
`go test ./cmd/mxcli/docker/...` passes.

It still captures nothing. On a fresh boot, `runtime.log` holds the same four
stdout lines, and driving a click through a probe microflow carrying
`log info|warning|error node 'ProbeNode' …` adds **0 lines**.

The missing call is `start_logging`. A standalone runtime boots with logging
**not started**, so a registered subscriber sits inert. Isolated on one boot:

| step | probe lines in `runtime.log` |
|---|---|
| boot (mxcli attaches its subscriber), then click | **0** |
| `start_logging` → `{"feedback":{},"result":0}`, then click | **6** |

Nothing else changed between the two rows. After that call the file gets the log
nodes *and* a server-side failure in full — `ERROR - Connector: … Change object
'Some(Nothing)' should not be null / at Sudoku.ACT_SelectCell (Change : …)`
followed by the `MicroflowException` stack.

**Correction to the note above, which is what sent this the wrong way.** I wrote
that `start_logging` must not be called because it throws `LoggingException:
Logging has already been started.` That was wrong. Logging is *not* running on a
fresh runtime; I had probed `start_logging` bare a moment earlier in the same
session, and my second call was what threw. On a fresh JVM the first call
succeeds with `result: 0`.

So `attachFileLogSubscriber` needs one more `CallM2EE(c.opts, "start_logging",
nil)` after the subscriber is created — treating an "already been started" error
as success, since `Start` also runs on paths where the JVM is not fresh.

### FIXED, PR #41 (`5fb58dbf`) — verified end to end

`configureRuntimeLogging` now calls `create_log_subscriber` then `start_logging`.
On a clean boot `runtime.log` fills immediately, and it turns out to capture the
**whole startup sequence**, not just what follows the call — the runtime buffers
its log until logging starts, then replays:

```
=== runtime start 2026-07-26T06:57:32Z ===
[rtlauncher:container$] INFO Container start took 4536. …
06:57:38.358 INFO - Core: Mendix Runtime 11.12.1 (build 11.12.1). …
06:57:38.391 INFO - Configuration: updateConfiguration: ApplicationRootUrl=…
06:57:41.401 INFO - ConnectionBus: Database product information: PostgreSQL 16.13
```

Re-running the two probes with **no manual admin call** at any point:

| probe | result |
|---|---|
| `log info/warning/error node 'ProbeNode'` in `ACT_SelectCell`, one click | all three lines, at the right levels |
| `change` on an empty object, one click | `ERROR - Connector: … Change object 'Some(Nothing)' should not be null` + `at Sudoku.ACT_SelectCell (Change : 'Change 'Nothing' (IsSelected)')` + the `MicroflowException` stack |

The restart path holds too, which is the case the code explicitly claims. Adding
an attribute to `Sudoku.Game` forced `build … applied via restart`; the second
`=== runtime start ===` marker appeared, no "application log not attached"
warning, and a click after the restart logged all three probe lines. Finding #25
is closed: a server-side failure in the warm loop is now diagnosable from one
file.

**One cosmetic follow-up.** The "already started" tolerance matches on the
substring `already`, but that word is not in the response. A second
`start_logging` against a live runtime returns:

```json
{"result": 1,
 "cause":   "class com.mendix.logging.LoggingException occurred while executing an admin action request. See logging output for details.",
 "message": "class com.mendix.m2ee.api.internal.AdminException occurred …"}
```

`M2EEError()` prefers `cause`, so the guard misses and `Start` prints
`(runtime application log not attached: start_logging: class
com.mendix.logging.LoggingException …)` on any re-`Start` against a still-running
JVM — the DB-update retry path named in the comment. Harmless (it is best-effort,
and logging is in fact attached), but the warning is spurious and says the
opposite of the truth. Matching `logging.LoggingException`, or just not warning
when `create_log_subscriber` itself succeeded, would close it.

---

## 26. The microflow debugger works from the shell, but mxcli exposes none of it

**Gap / opportunity.** The runtime ships a full interactive debugger — breakpoints,
paused flows, variable inspection, stepping — and `mxcli run --local` never
mentions it. `grep -ri "debugger\|breakpoint" *.go` in the mxcli tree returns
nothing outside a docs aside. It is reachable today, so this is a wiring gap
rather than a missing capability. Everything below was driven against the live
Sudoku app.

**Two APIs, and that is the part that is not obvious.** The M2EE admin API on
:8090 only switches the debugger on and off:

| action | params | result |
|---|---|---|
| `get_debugger_status` | — | `{number_of_paused_microflows, client_connected, enabled}` |
| `enable_debugger` | `{"password": "…"}` | `result: 0` — bare call fails with a `JSONException` |
| `disable_debugger` | — | `result: 0` |

Breakpoints live somewhere else entirely: the runtime serves a **second endpoint
at `<app>/debugger/`** — the one Studio Pro drives. It 401s until you send

```
X-Debugger-Authentication: base64(<the password passed to enable_debugger>)
```

Raw password, `Basic`, and `Bearer` all 401; the body of a 401 is `{}`, with no
`WWW-Authenticate`, so the scheme is not discoverable by probing. I read it off
`DebuggerConstants$` and `DebuggerHandler` in
`com.mendix.mxruntime.jar` with `javap`.

**The protocol.** `POST` `{action, session_token, params}`; replies are
`{result, status, message}` with `status: 0` for success and `2` for an error.

```
start_session {breakpoints:[]}      -> {session_token, runtime_version, project_id, paused_microflows}
add_breakpoint {microflow_name, object_id, condition}
remove_breakpoint {object_id}
get_paused_microflows {}            -> paused flows, each with every variable in scope
get_object {debug_id, variable_name} / get_list / get_object_from_list
step_over | step_into | step_out {debug_id}
continue {debug_id} | continue_all {}
poll_events {} | execute {…} | stop_session {}
```

Three details cost time and are worth writing down:

1. `params` is mandatory even when empty — `get_paused_microflows` without it
   answers `Missing property: params`.
2. `add_breakpoint` takes the breakpoint's fields **flat in `params`**, not
   nested under a `breakpoint` key, despite `BREAKPOINT` existing as a constant.
   Nested gives the unhelpful `Invalid breakpoint`.
3. `object_id` is the **model GUID of the activity**, and nothing in the runtime
   will tell you what it is. A wrong one at least fails loudly:
   `Microflow object with object id '…' not found in microflow 'Sudoku.ACT_SelectCell'`.

That third point is where mxcli already holds the missing piece. The GUIDs are in
the `.mpr`, and `mxcli bson dump -t microflow -o <flow>` prints them — as
little-endian .NET GUIDs, so `uuid.UUID(bytes_le=…)`:

```
09a75aa2-64d4-425b-84a9-24e82541d2b2  ActionActivity
369e5ece-6b4f-464a-a6c7-5703bcfb26fa  ExclusiveSplit    $Game = empty
d9bbc0f9-1386-4ad0-b627-78370a595bab  ActionActivity
```

**Verified end to end.** Breakpoint on the retrieve in `Sudoku.ACT_Hint`, `Hint`
clicked in a browser, flow paused:

```
stopped at Sudoku.ACT_Hint -> RetrieveByXPath
variables : $gatewayOutput, Game, Revealed, currentDeviceType, currentSession, currentUser
get_object Game -> PuzzleNo 2934, Level Easy, FilledCount 50, EmptyCount 31, HintCount 0
step over -> now at Gateway, and 'Empty' has appeared in scope
continue_all -> the trace log resumes and the click completes
```

`scripts/mfdebug.sh` in this repo wraps the whole flow (`enable`, `session`,
`activities`, `break`, `paused`, `object`, `step`, `continue`, `disable`).

**Ask:** an `mxcli debug` command. mxcli already owns both halves — the admin
password and app URL from `run --local`, and the activity GUIDs from the model —
so it is the only tool that can offer breakpoints **by name** (`mxcli debug break
Sudoku.ACT_Hint --activity 3` or `--caption '$Game = empty'`) instead of by
GUID. That is the whole difference between this being usable and being a curiosity.

**Caveat worth surfacing in any such command:** a breakpoint pauses *whoever*
hits it, including a real user in a browser, and the request just hangs. Anything
that sets one should make `continue`/`disable` obvious, and `run --local` should
disable the debugger on shutdown so a stray breakpoint cannot outlive the session.

---

## 27. An unreachable hub takes the whole app down with it

**Bug.** `mxcli run --hub <url>` treats hub registration as fatal. With the hub
host down, the launch aborts:

```
Starting incremental web client bundler...
Registering with hub https://hub.mxcli.org...
Error: hub registration: contacting hub: Post "https://hub.mxcli.org/api/register":
       net/http: TLS handshake timeout
```

No runtime, no local app — `curl 127.0.0.1:8080` gives nothing. The tunnel is a
*convenience* on top of a local run, so losing it should cost the preview URL and
nothing else.

The odd part is that mxcli already handles this correctly once running: when the
hub died mid-session at 07:46:44, the chisel client logged
`websocket: close 1006` and retried every 30s indefinitely while the local app
kept serving. Only registration *at startup* is fatal.

**Ask:** warn and continue local-only when the initial registration fails, then
retry in the background on the schedule the client already uses. Re-print the
preview URL if it succeeds later.

**Workaround:** drop `--hub` and run `mxcli run --local …`.

> **FIXED, PR #51** (verified live). A failed registration — unreachable hub *or*
> a rejected key — now warns and continues local-only instead of aborting:
> `Warning: hub registration failed (…); continuing local-only — the app runs on
> localhost but has no public preview URL.` See #31 for the test.

---

## 28. Nanoflow logging and debugging both work — with two traps

**Docs / Gap.** Nothing in the skill docs says where a nanoflow's `log` output
goes, or that nanoflows can be debugged at all. Both work; neither behaves the
way the microflow experience suggests.

### Logging: the declared node is discarded

`log info node 'Sudoku' 'NF_ToggleNotes';` inside a nanoflow reaches **two**
places. The browser console gets it, wrapped, along with free per-execution
timing:

```
debug: [Nanoflow] [flow_ojr_92] Starting execution of nanoflow Sudoku.NF_ToggleNotes.
info:  [Nanoflow] NF_ToggleNotes
debug: [Nanoflow] [flow_ojr_92] Finished execution of nanoflow Sudoku.NF_ToggleNotes. Execution took 6.7 milliseconds.
```

And it reaches the server log — but under the node **`Client_Nanoflow`**, not
the node the script declared:

```
22:51:00.357 INFO - Client_Nanoflow: NF_ToggleNotes     <- nanoflow, node rewritten
22:50:54.441 INFO - Sudoku: ACT_Refresh                 <- microflow, node kept
```

So any log filter built around microflows silently drops every nanoflow line.
`scripts/trace.sh` here now matches `Sudoku|Client_Nanoflow`. Either the runtime
should keep the declared node, or the docs should say it does not.

Measured cost: forwarding those lines used **0 HTTP requests** during the
interaction. They ride the already-open **`ws://…/mxdevtools/` websocket** —
confirmed by reading the frames, four of which carried the probe payload:

```
WS FRAME carries NFPROBE   x4      (debug, info, warning, error)
ws frames sent during the toggle: 6
```

So a nanoflow's log reaching the server log is a **dev-tools artefact**. With
dev tools off — any production build — expect the browser console and nothing
else. Anything built on `Client_Nanoflow` lines is a development-only facility.

**Levels: `debug` is sent but dropped.** All four levels leave the client, and
the level survives for three of them; the server discards `debug`:

| in the nanoflow | browser console | server log |
|---|---|---|
| `log debug` | `debug [Nanoflow] NFPROBE-DEBUG` | **absent** |
| `log info` | `info …` | `INFO - Client_Nanoflow: NFPROBE-INFO` |
| `log warning` | `warning …` | `WARNING - Client_Nanoflow: …` |
| `log error` | `error …` | `ERROR - Client_Nanoflow: …` |

Use `info` and up in a nanoflow if you want it in `runtime.log`; `debug` is
browser-only even though the client does put it on the wire.

### Debugging: paused nanoflows are invisible to the obvious call

Nanoflow breakpoints go through the same `<app>/debugger/` endpoint and the same
`add_breakpoint` action as microflows (#26), keyed by `nanoflow_name`:

```json
{"action":"add_breakpoint","session_token":"…",
 "params":{"nanoflow_name":"Sudoku.NF_ToggleNotes","object_id":"<activity GUID>","condition":""}}
```

The id field is still `object_id` for both flow kinds. Using `objectId` — which
*is* a real constant in `DebuggerConstants$`, bound to `NANOFLOW_OBJECT_ID` —
fails with a leaked NPE: `Invalid breakpoint:Cannot invoke "String.length()"
because "name" is null`.

**The trap:** a paused nanoflow **never appears in `get_paused_microflows`**.
That action keeps returning `{"paused_microflows": []}` while the browser sits
frozen mid-flow. Paused nanoflows are delivered as *events*:

```
poll_events -> {"events":[{"type":"paused_microflow","data":{
   "debug_id":"5528e595-…","microflow_name":"Sudoku.NF_ToggleNotes",
   "object_id":"d5399b09-…","variables":{"Game":{…,"entity":"Sudoku.Game"},
                                         "Mode":{"type":"boolean","value":true}}}}]}
```

— note the event type is still `paused_microflow` even for a nanoflow. Without
knowing to poll, the only symptom is a browser that stops responding and a
console that logged `Starting execution` with no matching `Finished`.

Everything downstream then works on that `debug_id`: `get_object` expanded the
client-side `Game` (`EmptyCount 31`, `Message`, …), and `continue` released the
browser — the console closed the flow with
`Finished execution … took 13331.8 milliseconds`, i.e. exactly the pause.
`get_debugger_status.client_connected` flips to `true` once a browser attaches,
which is the only hint that nanoflow debugging is live at all.

**Second trap: a nanoflow's `debug_id` is single-use.** Stepping works, but every
step **issues a new `debug_id`** and invalidates the old one. Microflows behave
the opposite way. Same script, same `step over`, run three times:

```
nanoflow   e82ddd93 at 2ccf6e32 -> 8b586465 at 1e458f73 -> 3a6ea730 at 2467b992 -> 92008581 at 9928f9b9
microflow  dec595f0 at RetrieveByXPath -> dec595f0 at Gateway -> dec595f0 at Change
```

Reusing the id you stepped with fails on the *second* step with
`Could not find microflow/nanoflow in debug with id: …`, which reads like the
flow ended rather than like a stale handle. Any tool that caches the id across
steps — the obvious design, and what a microflow lets you get away with — breaks
after one step on a nanoflow. Re-read `poll_events` between steps.

`scripts/mfdebug.sh` covers both: `nactivities`, `nbreak`, and `events`.

### Why it mattered here

Replacing one microflow with a nanoflow (`ACT_ToggleNotes` → `NF_ToggleNotes`),
measured over four toggles each:

| | round trips | bytes | click → UI updated |
|---|---|---|---|
| microflow | 2 | ~37 KB | ~140 ms |
| nanoflow | **0** | **0** | **~73 ms** |

The 37 KB was the gallery refetching all 81 squares because the Game was
committed with `refresh` — to flip one boolean. The nanoflow deliberately does
**not** commit, and the mode still reaches the server: Mendix sends an object's
uncommitted client state along when a later microflow takes it as a parameter,
which was verified by toggling notes and then writing a pencil mark through the
server-side `ACT_ApplyValue`.

---

## 29. OpenTelemetry is all there, and `mxcli run --local` can reach none of it

**Gap.** The runtime ships everything needed for metrics and traces. Neither is
reachable through `mxcli run --local`, for two different reasons — and both are
one small change away.

### Metrics: present, registered, and switched off

The admin port already mounts the servlet at boot:

```
INFO - M2EE: Added admin request handler '/prometheus' with servlet class
       'com.mendix.metrics.prometheus.PrometheusServlet'
```

but it answers **`503 No PrometheusMeterRegistry available`**, because no
registry is configured. The settings that configure one — `Metrics.Registries`
and `Metrics.ApplicationTags`, found in `com.mendix.configuration.jar` and
`com.mendix.metrics.jar` — take effect on a **live** `update_configuration`, no
restart:

```json
{"action":"update_configuration","params":{
  "…the settings mxcli already sent…",
  "Metrics.Registries":[{"type":"prometheus","settings":{"step":"PT10S"}}]}}
```

and `/prometheus` immediately serves **71 metric families**. Registry types
available from the bundled Micrometer: `prometheus`, `otlp`, `influx`, `statsd`,
`jmx`.

The Mendix-specific ones are the interesting part — a live instrument for
exactly the optimisation work in #28:

```
connectionbus_selects_total, _inserts_total, _updates_total, _deletes_total,
connectionbus_transactions_total, handler_requests_total,
sessions_anonymous_sessions, taskqueue_*
```

One deal plus five square selections moved them by **+162 selects, +21 updates,
+7 inserts, +89 transactions** — the measurement that previously needed
`pg_stat_user_tables`.

**Why mxcli blocks it:** `runtimeConfigParams` in `localboot.go` builds a fixed
map (BasePath, RuntimePath, DTAPMode, the DB fields, MicroflowConstants,
ApplicationRootUrl) with no passthrough for anything else. And
`update_configuration` **replaces** rather than merges, so setting metrics by
hand means repeating every value mxcli sent or the runtime loses its database
connection. There is no `get_configuration` action to read them back from.

**Ask:** a `--runtime-setting Key=Value` (repeatable) on `mxcli run`, or simply
`--metrics` to register Prometheus. Either removes the need to reconstruct the
whole config.

### Traces: the agent ships with the runtime, but nothing can load it

The runtime bundles the OTel **API** only — `opentelemetry-api`, `-common`,
`-context`, `-proto`. No SDK, no exporter. The implementation is a Java agent
sitting unused in the runtime tree:

```
/root/.mxcli/runtime/<version>/runtime/agents/opentelemetry-javaagent.jar   (24 MB, v2.28.1)
```

`mxcli` spawns the JVM as `exec.Command(javaExe, "-jar", launcherJar, deployDir)`
— **no JVM arguments, and no flag to add any**. The only way in is
`JAVA_TOOL_OPTIONS` on the mxcli process, which the JVM inherits:

```bash
export JAVA_TOOL_OPTIONS="${JAVA_TOOL_OPTIONS:-} -javaagent:…/opentelemetry-javaagent.jar"
export OTEL_SERVICE_NAME=sudoku OTEL_TRACES_EXPORTER=console \
       OTEL_METRICS_EXPORTER=none OTEL_LOGS_EXPORTER=none
```

Append, never replace — this sandbox already uses `JAVA_TOOL_OPTIONS` for its
TLS proxy. With `OTEL_TRACES_EXPORTER=console` the spans land in
`.mxcli/runtime.log` via the tee from #25, so **no collector is needed** to see
whether tracing works.

It works, and Mendix instruments deeply — `tracer: com.mendix.runtime`, with
`mx.microflow.name` and `mx.microflow.depth` attributes:

```
'Microflow Sudoku.ACT_SelectCell' : 5d2155108ea0fcd9… 1f8dfee0da6ac67f SERVER
  [tracer: com.mendix.runtime:] AttributesMap{data={mx.microflow.depth=1,
  mx.microflow.name=Sudoku.ACT_SelectCell, …}}
```

### The trap: default tracing is per-activity, and that is unusable

Every microflow activity becomes a span. **One board deal produced ~110,000
spans**:

```
62566  CreateOrChangeVariable activity
22638  Loop iteration
18260  Gateway activity
 5505  Loop activity
    4  Microflow Sudoku.ACT_SolveGrid
```

The deal went from ~0.1-0.5 s to **5.8 s**. Any real collector would be buried.

The fix is an undocumented runtime setting, `OpenTelemetry._RuntimeSpanFilters`
(the leading underscore is real — from `OpenTelemetryConfig`), a list of span
**name prefixes to suppress**:

```json
"OpenTelemetry._RuntimeSpanFilters": ["CreateOrChangeVariable","Loop","Gateway","RetrieveFromCache"]
```

Same deal, same agent: **404 spans instead of ~110,000**, and 0.27-0.59 s
instead of 5.8 s. What survives is what you actually want — microflow spans,
commits, JDBC statements, HTTP requests. It applies live, like the metrics.

| | spans per deal | deal time |
|---|---|---|
| no agent | — | 0.09-0.54 s |
| agent, default | ~110,000 | 5.77 s |
| agent + filters | 404 | 0.27-0.59 s |

**Ask:** ship those filters as the default, or at least document the setting
next to the tracing docs — per-activity spans are a debugging mode, not a
production default, and the only signal that something is wrong is the app
becoming ten times slower.

`scripts/otel.sh` in this repo wraps all of it: `configure`, `metrics`, `raw`,
`agent-env`, `spans`, `trace`.

### FIXED, PR #46 (on `main` at `3e9a1027`) — verified end to end

`run` gained `--metrics`, `--trace`, `--trace-service` and a repeatable
`--runtime-setting Key=Value`. Both features are **opt-in**: a plain
`mxcli run --local` still answers `No PrometheusMeterRegistry` and attaches no
agent, which is right — tracing costs real time.

| what was asked | what landed | verified |
|---|---|---|
| a way to pass runtime settings | `--runtime-setting Key=Value`, value JSON-parsed, repeatable | filter list below |
| register Prometheus without hand-rebuilding the config | `--metrics` | `/prometheus` serves **71 families** at boot, and `run` prints `Metrics (Prometheus): http://127.0.0.1:8090/prometheus` |
| load the bundled agent | `--trace` | `opentelemetry-javaagent 2.28.1` in the runtime log |
| ship the span filters as the default | `--trace` applies them | **433 spans / 0.92 s** per deal, against ~110,000 / 5.77 s unfiltered |

Three details the PR got right that are easy to get wrong:

1. **`JAVA_TOOL_OPTIONS` is appended, not replaced.** The runtime's environment
   still carries this sandbox's TLS proxy settings *and* the agent:
   `trustStore=/root/.ccr/java-truststore.p12 … -javaagent:…/opentelemetry-javaagent.jar`.
   Overwriting would have broken outbound TLS.
2. **Your `OTEL_*` wins.** `OTEL_SERVICE_NAME` defaults to the `.mpr` name
   (`Sudoku`), but exporting `OTEL_SERVICE_NAME=my-own-name` before launching
   left it untouched — so pointing at a real OTLP collector instead of the
   console exporter still works.
3. **An explicit filter list overrides the default.** Adding
   `--runtime-setting 'OpenTelemetry._RuntimeSpanFilters=[…,"Change","ChangeList","CreateAndChange"]'`
   dropped those span families too: **221 spans** instead of 433.

`go test ./cmd/mxcli/docker/...` passes. `scripts/otel.sh` is now mostly
redundant — `configure` and `agent-env` are replaced by the flags; `metrics`,
`spans` and `trace` are still handy as readers.

### Follow-up: the console exporter cannot produce a flame chart

`--trace` defaults to `OTEL_TRACES_EXPORTER=console`, which is right for
"is tracing on?" but prints only name, ids, kind and attributes — **no
start/end timestamps and no parent span id**. Neither a call tree nor a duration
can be reconstructed from it. An OTLP endpoint carries both, and since your own
`OTEL_*` wins, pointing at one needs no new mxcli feature:

```bash
OTEL_TRACES_EXPORTER=otlp OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf \
OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318 mxcli run --local --trace …
```

`scripts/otlp-collect.py` (a dependency-free OTLP/HTTP receiver) and
`scripts/flame.py` in this repo turn that into a flame chart.

**Trace context crosses app boundaries in both directions, out of the box.**
For a multi-app solution this is the question that matters, and it needed no
configuration beyond `--trace` on each app. Tested with two runtimes, the second
started as `mxcli run --local --app-port 8081 --admin-port 8091 --serve-port 6544
--db-name sudokub --trace --trace-service SudokuB`, both exporting to one
collector, with a `rest call` in app A pointed at app B:

```
trace eba84a43…   apps: Sudoku, SudokuB
[Sudoku]  POST /*                              21.19ms  100.0%
  [Sudoku]  Call microflow Sudoku.ACT_Hint     17.98ms   84.8%
    [Sudoku]  Microflow Sudoku.ACT_Hint        13.38ms   63.1%
      [Sudoku]  CallRest activity              12.56ms   59.3%
        [Sudoku]  GET                           8.39ms   39.6%
          [SudokuB]  GET /*                     4.08ms   19.2%   <- the other app
```

- **Outgoing:** a Mendix `rest call` injects W3C `traceparent`. Confirmed
  against a header-echoing server before wiring up the second app:
  `traceparent: 00-b970ddbfc807f620c7c38c381ed0a440-bd672e1ce75254cf-03`, whose
  span id is the `GET` child of the `CallRest` activity.
- **Incoming:** the runtime *extracts* a supplied context rather than starting a
  new trace. `curl -H 'traceparent: 00-abcdef00112233445566778899aabbcc-1234567890abcdef-01'`
  produced `GET /* trace=abcdef00112233445566778899aabbcc parent=1234567890abcdef`
  — the caller's ids, adopted verbatim. (`com.mendix.modules.opentelemetry.MxRuntimeRequestGetter`
  is the class that does it.)

Two things this depends on, worth stating because both are easy to get wrong:
**one collector** — per-app console exporters cannot be correlated at all, since
console output has no timestamps or parent ids (below) — and a **distinct
`OTEL_SERVICE_NAME` per app**, which `--trace` already defaults to the `.mpr`
name, so two apps built from one project need `--trace-service` to tell them
apart. `service.name` rides on the OTLP Resource, not the span, so a collector
that ignores Resource loses which app a span came from; `scripts/otlp-collect.py`
reads it and `flame.py` prefixes each row with `[app]` when a trace crosses more
than one.

**Tracing overhead distorts the profile it is measuring**, and by enough to
mislead. The same deal, traced two ways:

| | total | `ACT_Refresh` share | the `SELECT sudoku` inside it |
|---|---|---|---|
| default span filters | **358 ms** | 10.3% | **4.3 ms** |
| filters off (per-activity) | **3,774 ms** | 57.5% | **2,026 ms** |

Unfiltered, that query looks like the app's dominant cost and is not — it is
~4 ms of work buried under ~19,700 spans of instrumentation. Anyone reading a
flame chart from an unfiltered Mendix trace will chase the wrong thing. Filters
on for timing; filters off only to see the *shape* of a small flow.

---

## 30. The pieces for an "app warehouse" are all there, in four query languages

**Opportunity.** By the end of this build, answering one question about the app
meant four different tools:

| what | where | how you query it |
|---|---|---|
| model metadata | `.mxcli/catalog.db` (SQLite, 70 tables) | `mxcli -c "SELECT … FROM CATALOG.*"` |
| app data | PostgreSQL | `psql`, or `mxcli oql` against the running app |
| traces | OTLP spans | grep a JSONL file, or a trace UI |
| metrics | `/prometheus` | curl and eyeball |
| logs | `.mxcli/runtime.log` | grep |

Each is fine alone. The useful questions cross them, and none of them can.

**Tested: DuckDB reads all of it in place**, no ETL step and no export — the
catalog and the app's PostgreSQL are both `ATTACH`ed read-only, telemetry is
`read_json_auto`. Scope is the **dev container only**: dev data, dev telemetry,
DuckDB as a separate process. Nothing needs to go into mxcli for this to work.

**The catalog is already a database, so query it directly.** `.mxcli/catalog.db`
is SQLite with 70 tables — far more than the `CATALOG.*` views expose in a
single query, and always current. Exporting it to JSON first (which is what I
did initially) is strictly worse: it drags in mxcli's human-readable chatter,
loses 65 of the tables, and goes stale.

**`REFRESH CATALOG FULL` matters.** Plain `REFRESH` leaves `activities_data`,
`refs` and `xpath_expressions_data` **empty** — 0 rows, no error. Full mode
fills them: 718 activities, 472 refs here.

And `activities_data` turns out to answer an earlier open question. Its `Id` is
the **model GUID the debugger takes** (#26) — the one I was extracting by hand
with `mxcli bson dump` and a little-endian GUID walker:

```
SELECT Id, Name, ActivityType, Sequence FROM activities_data
 WHERE MicroflowQualifiedName = 'Sudoku.ACT_Hint' ORDER BY Sequence;

d9bbc0f9-1386-4ad0-b627-78370a595bab   6  RetrieveAction   ActionActivity
```

`d9bbc0f9…` is exactly the GUID I set a breakpoint on. So the catalog gives the
GUID *plus* the action name and its position in the flow — better than the BSON
walk, which only knew `ActionActivity`. `scripts/mfdebug.sh activities` now
reads the catalog and keeps the BSON walk only as a fallback for a
catalog that has not been refreshed in FULL mode.

That also softens the correlation problem from #29: spans still carry no
activity GUID, but the catalog supplies an *ordered, named* activity list per
microflow, so a positional join is grounded in real data rather than guesswork.
`scripts/warehouse.py` builds it; two cross-source joins that were previously
impossible in one query:

*Runtime cost (traces) against model shape (catalog)* —

```
microflow        calls   avg_ms   max_ms  activities  mccabe
ACT_DealGame         2  2393.74  4325.62          76      42
ACT_Refresh          3   742.56  2054.66          45      23
ACT_Set1             1   148.91   148.91           2       1
ACT_MarkPeers        6    29.09    52.59          14       7
```

Complexity does not predict cost: `ACT_Set1` is two activities and McCabe 1, and
costs five times `ACT_MarkPeers` at fourteen activities — because it delegates.
A lint rule flagging complexity cannot see that; this join can.

*Query time (traces) x entity (catalog) x live rows (the app's own Postgres)* —

```
entity      tbl                  op       queries  total_ms
(system)    system$queuedtask    SELECT      1103   4083.58
Game        sudoku$game          INSERT         2    418.01
Cell        sudoku$cell          INSERT         2    373.10
Cell        sudoku$cell          SELECT        15     53.72
```

The task-queue poller is the single largest database consumer in this app by an
order of magnitude, and it belongs to no microflow — invisible from any
per-microflow view. Knowing `system$*` is not yours requires the catalog;
knowing it costs 4s requires the traces.

**The context argument holds, and is the strongest part.** The raw sources
behind those two tables:

```
traces        2528.5 KB   ~647,000 tokens
logs           108.3 KB    ~27,700
metrics         20.4 KB     ~5,200
catalog         19.5 KB     ~5,000
                        ~685,000 tokens total
```

Both answers together are **under 3 KB**. That is the difference between a
question being answerable and not.

**One real gap: logs cannot be joined to traces.** Runtime log lines carry no
trace id — `grep -cE '[0-9a-f]{32}'` over the whole log returns 0 — so
logs↔traces is a timestamp join, which is fuzzy exactly when it matters (under
concurrency). The agent *ships* the log-correlation instrumentation (97
log4j/logback classes in the javaagent jar), so the trace id is available in MDC;
Mendix's log pattern just does not print it. Adding `%X{trace_id}` to the runtime
log format would close it — a one-line change with more leverage than anything
on the mxcli side.

**Caveats worth stating.** DuckDB adds a CGO-free but non-trivial dependency if
this were to live inside mxcli; span volume is the real storage question (one
unfiltered deal is ~110k spans / 10 MB); and attaching the app's production
database read-only is a decision that deserves an explicit flag, not a default.

---

## 31. Hub authentication (PRs #50, #51) — all findings fixed, verified live

> **RESOLVED.** PR #50 fixed the four code-level concerns before merging; **PR #51
> then fixed every remaining item** — the shared-secret regression, the fatal
> abort, the unusable device flow, and key durability — citing this finding by
> name (`hub-auth: post-deploy fixes from sudoku finding #31`). Each was
> re-tested against the updated live hub; the results table is at the end of this
> entry. What follows is the original report, kept so the reasoning is auditable.
>
> **All four code-level concerns below were fixed before PR #50 merged**
> (`e06015ed`), each with a test. Verified against the merged build: a session
> cookie and an OAuth state are no longer interchangeable (checked both
> directions), and — now confirmed **against the live hub**, not just a unit
> test — an anonymous `GET /api/backends` returns `401 authentication required`
> where it previously returned every user's previews. The remaining items are
> operational and are corrected below.

**Note on status.** Unlike every other entry here, this began as a **code review
of an unmerged PR** rather than observed behaviour of a shipped build.
`hub.mxcli.org` had not been updated, so nothing was exercised against a live
hub; the claims that are proven were proven with throwaway unit tests against the
branch.

PR #50 adds GitHub OAuth to `mxcli tunnel-hub`: a `Backend.Owner`, an
HMAC session cookie for viewers, hub API keys minted per user, and an OAuth
device flow in `mxcli auth hub login`. The design is sound — owner is derived
server-side (`req.Owner = owner // never trusted from the body`, with `json:"-"`
keeping it off the wire), keys are stored SHA-256-hashed and returned in plain
exactly once, `Owner` leads `identity()` so two users cannot collide on a slot,
`safeReturn` closes the OAuth open-redirect, and `audit.Event` has **no field**
for a token or cookie, so a secret cannot be logged by accident. Open mode is
preserved throughout.

### The leak: `/api/backends` returns everything to an anonymous caller

`sessionLogin()` returns `""` for two different situations — **auth is off** and
**the cookie is missing or invalid** — and `List(sort, "")` means "return
everything". `/api/backends` has no gate of its own. So on a hub started with
`--require-auth`, an unauthenticated GET lists every user's previews. Proven
against the PR branch:

```
HTTP 200, 2 backend(s) returned to an anonymous caller
   owner="alice" project="AppA" subdomain="appa"
   owner="bob"   project="AppB" subdomain="appb"
```

That exposes subdomain, project, branch, owner login and ports — enough to
enumerate every live preview and try each one. The owner check on the preview
path itself is correct; it is the listing that is open.

**Fixed as merged:** `handleBackends` now branches on `Auth.enabled()` and
answers 401 when auth is on and no valid session is present, with
`TestAPI_BackendsRequiresAuthWhenEnabled` covering the HTTP path. The original
suggestion, for the record:

**Fix:** stop overloading `""`. Resolve the viewer as
`(login string, authRequired bool)` and have `handleBackends` answer 401 (or an
empty list) when auth is enabled and no valid session is present, instead of
falling through to unfiltered. Registry-level filtering *is* tested
(`List("project", "alice")`); the missing test is the HTTP path with auth on and
no cookie. The admin HTML page deserves the same check — only the API was proven.

### Operational: a stale key kills the whole run, not just the preview

> **Corrected after review feedback.** I first filed this as "the in-memory key
> store must be persisted". That was the wrong end of it: on a dev hub, where the
> hub and the apps both restart often, re-running `mxcli auth hub login` is a
> ~30-second interruption and entirely reasonable. Persistence is not the fix.

What actually bites is the *coupling* to #27. `KeyStore` is a map that dies with
the process, so every hub restart invalidates `MXCLI_HUB_KEY` — and a rejected
key is fatal to the whole local run:

```go
hubReg, err = RegisterWithHub(opts.Hub, opts.HubSecret, opts.HubKey, meta, opts.AppPort)
if err != nil {
    return fmt.Errorf("hub registration: %w", err)   // no local app either
}
```

So the developer does not get "no preview until I log in again" — they get **no
app at all**, with an error pointing at the hub rather than at
`mxcli auth hub login`. That is #27 reached by a second route: an unreachable hub
and a stale key both take the local run down with them.

Two supporting details, minor on their own:

- In a headless container the device flow **cannot be run at all** — see the next
  section. This only matters because of the fatal abort above.
- The hub's `POST /api/keys` accepts a plain GitHub token as
  `Authorization: Bearer`, but `mxcli auth hub login` is device-flow only — there
  is no `--token` flag. Adding one would make automation self-serving from a PAT
  with no persistence work at all.

**Fix #27 and this evaporates.** Make a failed registration cost the preview URL
and nothing else; then keys dying on restart is the minor annoyance it should be,
and persisting them becomes optional rather than a prerequisite for turning
`--require-auth` on.

### `auth hub login` cannot run in a Claude Code web container at all

Tested against the live authenticated hub (`authEnabled: true`,
`requireAuth: true`). `mxcli auth hub login` fails before it prints a code:

```
Error: device-code request returned HTTP 403
```

That 403 is **not from GitHub** — it is this container's egress gateway:

```
POST https://github.com/login/device/code
{"message":"This GitHub API path is not available: sessions are bound to their
 configured repositories. Use repository-scoped endpoints (repos/{owner}/{repo}/...)."}
```

A Claude Code web session may only reach *repository-scoped* GitHub API paths, so
`login/device/code` and `login/oauth/access_token` are both barred. This is
structural, not a missing human: no amount of authorizing in a browser helps,
because the container cannot start the flow. `api.github.com` answers 200 through
the same proxy, which is what makes the failure look like a GitHub problem at
first glance.

Consequences, in order of how much they hurt:

1. **`MXCLI_HUB_KEY` is not a convenience for these containers — it is the only
   route.** The key has to be minted somewhere with unrestricted GitHub egress
   (a laptop, or `curl -H "Authorization: Bearer <PAT>" -X POST
   https://hub.mxcli.org/api/keys`) and then set as an environment secret.
2. **The error message advises something impossible here.** The 401 says
   `run 'mxcli auth hub login'`, which in this environment can never succeed. It
   would help to name `MXCLI_HUB_KEY` as the alternative.
3. **A `--token` flag on `auth hub login` would fix it properly.** The hub already
   accepts a GitHub token as `Authorization: Bearer` at `POST /api/keys`; only the
   CLI insists on the device flow. `mxcli auth hub login --token $GH_TOKEN` would
   let a restricted container mint its own key from a PAT.

### Live confirmation of the fatal abort

With no key, against a `--require-auth` hub:

```
Registering with hub https://hub.mxcli.org...
Error: hub registration: hub registration failed (HTTP 401):
       missing or invalid X-Hub-Key (run 'mxcli auth hub login')

local app afterwards: HTTP 000   <- nothing running
```

The 401 itself is well worded. But the run is over: no local app, no warm loop,
no `--watch`. Combined with the section above, a Claude Code web container
pointed at an authenticated hub without a pre-set `MXCLI_HUB_KEY` gets **no app
at all**, and is told to run a command it cannot run. That is #27's fix — degrade
to local-only — doing double duty.

### The shared secret stops working the moment auth is enabled

Tested against the live hub: the legacy `X-Hub-Secret` is rejected outright.

```
POST /api/register  -H 'X-Hub-Secret: alice:s3cret'
  HTTP 401 — missing or invalid X-Hub-Key (run 'mxcli auth hub login')
```

Not "overridden by a key" — **never consulted**. `authorizeRegister` reads the
secret only inside `if !a.opts.Auth.enabled()`, so enabling GitHub auth makes that
branch unreachable:

```go
if !a.opts.Auth.enabled() {
    ... X-Hub-Secret gate ...        // open mode only
    return "", true
}
key := r.Header.Get("X-Hub-Key")     // auth on: key or nothing
```

The client dutifully sends both headers ("Both are sent when present so the hub
picks the one matching its own mode") — but the hub never looks at the secret.

**The awkward part is the middle setting.** With auth enabled there are only two
states, and neither is "secret still gates registration":

| | registration | listing |
|---|---|---|
| open mode (no client id) | shared secret | everything |
| auth + `--require-auth` | valid `X-Hub-Key` only | 401 without a session |
| auth + soft mode | **ungated — no key *and* no secret** | 401 without a session |

Soft mode reaches `return "", true` without checking anything, so it is not a
gentler gate — it is *open registration*, on a hub whose operator has just turned
authentication on. Anyone who can reach `/api/register` can claim a subdomain;
previews are merely owner-less. That is very likely not what "soft mode" sounds
like from the flag name.

**Suggestion:** honour `RegisterSecret` as a fallback when auth is enabled — a key
stamps an owner, a valid secret registers owner-less, and no credential is
refused. That keeps existing `--hub-secret` setups working through the migration
and makes soft mode an actual gate rather than an open door.

### FIXED by PR #51 — re-tested against the live hub

Every remaining item closed. Verified against `hub.mxcli.org` after it was
updated, not from the diff:

| check | before | after |
|---|---|---|
| register with the shared secret | 401 | **200**, owner-less |
| register with a key only | — | **200**, owner stamped |
| key ⇒ owner ⇒ preview gated | — | **302 → GitHub login** |
| secret ⇒ owner-less ⇒ preview open | — | no redirect, proxies through |
| anonymous `/api/backends` | 200 + every preview | **401** (still) |
| unauthenticated key mint | — | **401** |
| `/cli` browser key page | did not exist | **302 → GitHub login** |
| `auth hub status` reads `MXCLI_HUB_KEY` | — | `Source: env (MXCLI_HUB_KEY)` |
| rejected key | **whole run aborted** | **app up local-only**, warning |

The degradation is the #27 fix doing its job. With a deliberately bogus key:

```
Warning: hub registration failed (HTTP 401): missing or invalid X-Hub-Key …
         continuing local-only — the app runs on localhost but has no public preview URL.
```

`authorizeRegister` now takes the shape suggested above — a key stamps an owner,
a valid secret registers owner-less, and soft mode gates when a secret is
configured instead of being open registration. The device flow is deleted in
favour of browser issuance at `/cli` plus `--token` for headless use, which is
what makes this usable from a container that cannot reach GitHub's OAuth
endpoints. The key store is now file-backed, so keys survive a hub restart.

**Two things I got wrong while testing, recorded because the corrections matter
more than the findings did:**

1. I reported a contradiction — our preview redirecting to login while a
   secret-registered probe did not — and started hunting a bug. The cause was
   that `MXCLI_HUB_KEY` had been set in the environment between my two checks, so
   our app registered *with a key* and was correctly owner-gated. Both behaviours
   were right. Check the process environment before calling behaviour inconsistent.
2. A **302 on a preview is the feature, not a failure**: `curl` carries no
   session, so the owner check bounces it to GitHub. Only a browser signed in as
   the owner can confirm the other half, which is the one thing not verified here.

**Not verified:** viewing a gated preview *as the owner* (needs a browser
session); key durability across a hub restart (the key survived a deploy, but I
cannot tell whether it predates the restart, so the claim is unproven);
`auth hub login --token` (needs a PAT, and this container is barred from GitHub's
OAuth endpoints regardless).

**Still open, cosmetic:** `mxcli auth hub login --help` still reads "Mint and
store a hub API key via GitHub device flow" although `deviceflow.go` is deleted.

### Smaller

All four were fixed before merge; kept here for the record.

- ~~`exchangeCode` and `fetchLogin` ignore `resp.StatusCode`~~ — both now check it
  and return a real error. Originally: Not
  exploitable — an empty token yields an empty login, which *is* checked — but a
  GitHub error body decodes "successfully" into a zero value, so the failure
  surfaces as the wrong message.
- ~~`signState` reuses the session HMAC~~ — now `signTagged(secret, tag, …)` mixes
  a domain tag into the MAC (`tag ‖ 0x00 ‖ payload`) and each verifier accepts
  only its own tag, so the two token types are no longer interchangeable.
- ~~`clientIP` trusts `X-Forwarded-For`~~ — now deliberately does **not**, with the
  reasoning recorded: the hub terminates TLS itself, so `RemoteAddr` is the real
  peer and XFF is attacker-controlled. A fronted deployment would need an
  explicit allow-listed-proxy option first. A better answer than the one I gave.

- **Still open:** `POST /api/keys` has no rate limit and keys never expire, so one
  valid GitHub token can mint unbounded map entries; there is still no way to list
  or rotate keys, only to revoke the one you hold.

## 32. Upgrading a widget package on MPR v2 costs you the v2 layout

> **Partly addressed by `mxcli widget sync` — see finding 38**, which reaches
> instances mxcli did not author and preserves `mprcontents/`. It cleared 31
> CE0463 to 24 here; the duplicate-GUID corruption it originally introduced
> was fixed in `3d253189` and re-verified. The tradeoff below is unchanged:
> the complete fix still costs the v2 layout.
>
> Finding 37 records the gap underneath this one — that an installed marketplace
> module cannot be updated at all. This entry is about what happens on MPR v2
> once you update the payload by hand anyway.

Build under test: `main` `09f24ce8`. Mendix 11.12.1, project on MPR v2 (409
`mprcontents/*.mxunit`). Attempted upgrade: Data Widgets **3.5.0 → 3.11.3**
(marketplace id 116540), which moves all nine widgets from 3.3.0/3.4.0 to 3.11.3.

Neither available tool performs the update, each for a stated reason:

```
$ mxcli marketplace install 116540 -p Sudoku.mpr
Module "DataWidgets" is already installed (version 3.5.0).
Target version: 3.11.3.
In-place module updates are not applied automatically (they can discard local
edits and change persistent-entity IDs, which loses data). Update via Studio Pro.

$ mx module-import DataWidgets-3.11.3.mpk Sudoku.mpr
error 3: Project already contains a module with the name of an importing module.
```

The guard mxcli cites does not apply to this module: `DataWidgets` holds **0
entities** — its entire model contribution is the `Filter_Operators`
enumeration, which is **identical in 3.5.0 and 3.11.3** (same name, same folder,
12 values, compared by opening the package's own `project.mpr`). The JS action
file set is identical, and `themesource/` only *adds* `_pagination-bar.scss`
(which `main.scss` already `@import`s). So for this package the payload — nine
`.mpk`s, `themesource/datawidgets`, `javascriptsource/datawidgets` — *is* the
upgrade, and copying it in is safe.

Doing that leaves the model stale, exactly as expected:

```
mx check  ->  31 errors, all CE0463 "The definition of this widget has changed"
```

Per mxcli's own `diagnose-ce0463` skill this is **Case A** (package upgraded
after the widgets were authored) — not an mxcli bug, and what "Update all
widgets" exists for. The problem is what it costs on MPR v2:

| path | CE0463 | `mprcontents/` |
|---|---|---|
| payload swapped, nothing else | 31 | 409 units |
| `mx update-widgets` | **0** | **0 units — collapsed to v1** |
| `mxcli exec` re-authoring our pages | 29 | 409 units |

`mx update-widgets` fixes everything and destroys the v2 layout (the skill warns
about this; confirmed here). mxcli's own reconciliation preserves the layout but
**only reaches instances it authors**: it cleared both of our galleries
(`galBoard`, `galRecent`) and nothing else. The 29 that remain are Studio Pro's
own template widgets in Administration / Atlas_Web_Content / FeedbackModule —
`gallery1` ×7, `gallery2` ×4, `dataGrid2_*` ×11, `drop_downFilter1/2` ×7 — pages
no MDL in this project touches. They were clean at 3.4.0, so the upgrade is what
broke them.

The collapse is **one-way with the tools in the container**. `mxcli exec` against
a collapsed project does not rebuild `mprcontents/` (tested: 0 units before, 0
after). `modelsdk/mpr/reader.go:149` points at a recovery command —

> `restore mprcontents/ before opening for writing, or use mxcli mpr-pack to-v1
> to convert to a self-contained file`

— but `mpr-pack` is **not implemented**: `unknown command "mpr-pack" for
"mxcli"`. That message names a command that does not exist, and in any case
offers only v1, not the v2 direction that would help.

**Net effect.** On MPR v2 you can have the widget upgrade or the reviewable
multi-file layout, not both, unless you own Studio Pro. For a repo whose whole
premise is that the model is authored and reviewed as text, that is a real cost:
409 files become one binary blob. This is the gap
`docs/…/PROPOSAL_widget_instance_reconciliation.md` appears aimed at, and this is
a concrete case for it — the missing piece is reconciling instances mxcli did not
author, generically, in place.

**Left at 3.4.0** in this repo pending that, since nothing here needs 3.11.3.

## 33. `Client: Script error.` on every interaction — server clean, cause unreachable

Four games across two mxcli builds (`0580eadf`, `689e8ce4`) and two versions of
the microflow. Every game produces one client-side error per interaction:

```
68 errors / 68 ACT_MarkPeers      73 / 72      81 / 118*      (*overlapped a benchmark;
                                                               1:1 once isolated)
```

The relationship is exact and it is with `ACT_MarkPeers`, which runs at the end
of both `ACT_SelectCell` and `ACT_Refresh` — hence "whatever I do, a pop-up".
The interleaving is always the same:

```
03:14:12.836 ERROR - Client: Script error.
03:14:12.859 INFO  - Sudoku: ACT_SelectCell row=8 col=7
03:14:12.872 INFO  - Sudoku: ACT_MarkPeers
```

**The server side is clean.** Zero server errors in any session; every microflow
completes and moves are saved. This is a browser-side exception on top of working
logic.

What has been ruled out: the app has no external scripts (only a Google Fonts
`@import`); the play page has no custom JS (the only client logic is
`NF_ToggleNotes`); it is not a stale tab or a restart artifact (it starts while
the app is healthy); and it is not the cross-origin stylesheet (stubbing the
fonts sheet in so it *loads*, then driving 13 `ACT_MarkPeers` cycles, produced
zero errors).

It has never reproduced from the container — 51 selections and 32 digit entries
across driven sessions, no script error — only from a real browser against the
hub URL.

**Why it is stuck.** `Script error.` with no file or line is the browser
withholding detail for a cross-origin exception, so the server learns nothing.
Raising the `Client` log node to TRACE changes nothing (`set_log_level` returns
`result: 0` and the message stays bare). And the hub now gates previews behind
GitHub OAuth, whose endpoints the sandbox egress blocks, so a headless browser
here cannot load the page at all. The exception exists only in a real player's
DevTools console, which is the one place this agent cannot reach.

Worth noting as an observability gap in its own right: **a client-side error that
breaks the app for every user is, server-side, indistinguishable from noise.**

## 34. The container suspends when the session idles, taking the app with it

Not an mxcli bug, but it dominates how mxcli is used from Claude Code on the web,
and it was misdiagnosed twice before being pinned down.

The container is reclaimed when the agent session goes idle. Every process dies:
the app, the tunnel, PostgreSQL, and the OTLP collector. Measured window ≈ 8
minutes from the end of a turn. Observed timeline: app launched 03:08, turn ended
≈ 03:12, player active 03:13–03:16, container reclaimed ≈ 03:20, `SessionStart`
hook relaunched onto a *new* runtime. From the player's side the preview simply
stops; from the agent's side the traces for the period of interest are gone.

Consequences worth stating plainly:

- **A hub preview is only reachable while the agent session is active.** Nothing
  in a launch script can change this; the whole container freezes.
- Recovery therefore runs constantly, which makes the recovery path the hot path.
- A first diagnosis of "your tab is stale after a restart" was **wrong** — the
  errors in finding 33 began while the app was healthy, eight minutes before any
  restart. Timestamps settled it; the restart was a second, unrelated event.

Two hook bugs this exposed in *this* repo (both now fixed here, `a604f83`):

1. Two entries in one `SessionStart` `hooks` array run **concurrently, not
   sequentially**. `run-app.sh` raced `setup-tools.sh` and repeatedly launched
   the app on an mxcli binary being replaced underneath it — the process holds a
   deleted inode and silently serves the previous build. Nothing in any log says
   so; only `readlink /proc/<pid>/exe` reveals it (`... (deleted)`). Chain the
   commands with `&&`.
2. A relaunch that omits `--metrics`/`--trace-otlp` silently loses all
   observability for the rest of the session, and the runtime discards spans
   when nothing is listening on 4318 — so the collector must start *first*.

## 35. What tracing is good for, and how it misled me

Spans across four played games, `--metrics --trace-otlp`. The app is healthy:
`ACT_SelectCell` p50 ≈ 29 ms, a digit entry ≈ 35–70 ms, game start 1.05 s warm
(4.8 s cold — the cold/warm split is large enough to invalidate any measurement
taken on a fresh boot).

**A correction, recorded because the failure mode is general.** From the span
list I reported that the 81-cell list was "retrieved twice per interaction,
1.79 s over a game, the app's single largest cost". That was wrong. Attributing
each `Retrieve //Sudoku.Cell[Sudoku.Cell_Game = $Game]` span to its *parent*
shows the parent is `POST /*` — these are the **client's** board refetch after
each interaction, and were never inside `ACT_MarkPeers` at all. Grouping spans by
name reads like a profile and is not one; only the parent chain tells you who
paid. The real duplicate was one `SELECT` per call.

Fixing that (pass the list into `ACT_MarkPeers` instead of re-retrieving it,
commit `5895a3c`) measured, on a real game before and after:

```
ACT_MarkPeers    p50 8.55ms / 3 queries -> 3.62ms / 2 queries
ACT_Refresh      p50 15.41 / 5          -> 11.29 / 4
ACT_ApplyValue   p50 27.28 / 11         -> 22.53 / 10      (a move)
ACT_SelectCell   p50 18.98 / 8          -> 17.04 / 8       (flat, as predicted)
ACT_LogMove      p50 8.07               -> 7.61            (untouched — control)
```

Real, and about a hundredth of what was projected. `ACT_LogMove` holding still is
what makes the rest credible.

Also visible, and not app code: the Mendix **queued-task poller issues 47–64% of
all database queries** (e.g. 3843 of 5979 in one session, ≈ 2.7–3.4 q/s) with
nothing queued. It is harmless on a dev box but it dominates any query profile
taken there, so it has to be filtered out before the app's own numbers mean
anything.

## 36. `get_log_settings` throws instead of answering

Minor, but it costs a debugging step. `set_log_level` works:

```
$ curl -d '{"action":"set_log_level","params":{"nodes":[{"name":"Client","level":"TRACE"}]}}' :8090
{"feedback":{},"result":0}
```

Reading them back does not:

```
$ curl -d '{"action":"get_log_settings"}' :8090
{"result":1,"message":"class com.mendix.m2ee.api.internal.AdminException occurred
 while executing an admin action request."}
```

with `ERROR - M2EE: Please specify node, subscriber or sort option in params` in
the runtime log. The action evidently requires parameters that neither the error
nor any documentation names, so there is no way to confirm a log level actually
took effect — which matters when a level change is the experiment (finding 33).

## 37. There is no way to update an installed marketplace module

Finding 32 is the *consequence* of this one on an MPR v2 project. The gap
underneath it is simpler and broader: **mxcli can install a marketplace module
but cannot update one**, and nothing else in the container can either.

**The gap is modules only — widget-type items update cleanly.** Worth stating
up front, because the two go down different code paths and only one is broken.
`mxcli marketplace install` on a Widget overwrites the `.mpk` in `widgets/`
exactly as its `--help` promises, in place, with the v2 layout untouched:

```
$ mxcli marketplace install 219304 -p Sudoku.mpr        # Combo box 2.9.0
before: units 409  Combobox 2.5.0
Installed widget 2.9.0 into widgets/com.mendix.widget.web.Combobox.mpk
after:  units 409  Combobox 2.9.0
```

No guard, no refusal, no collapse. Everything below concerns Module-type items.

Keeping marketplace modules current is routine maintenance, not an edge case. In
this app, six of seven are behind — most by several minor versions:

| module | installed | latest |
|---|---|---|
| Administration | 4.3.2 | 4.5.0 |
| Atlas_Core | 4.1.3 | 4.3.7 |
| Atlas_Web_Content | 4.1.0 | 4.3.0 |
| DataWidgets | 3.5.0 | 3.11.3 |
| NanoflowCommons | 6.0.0 | 7.2.1 |
| WebActions | 2.11.0 | 2.11.2 |
| FeedbackModule | 4.0.2 | — |

`mxcli marketplace` covers discovery well — `search`, `info`, `versions`,
`download` all work against a `MENDIX_PAT`, and `install` is genuinely useful for
a module the project does not yet have. The moment the module is already present,
every route closes:

```
$ mxcli marketplace install 116540 -p Sudoku.mpr
Module "DataWidgets" is already installed (version 3.5.0). Target version: 3.11.3.
In-place module updates are not applied automatically … Update via Studio Pro.

$ mx module-import DataWidgets-3.11.3.mpk Sudoku.mpr
error 3: Project already contains a module with the name of an importing module.
```

mxcli's caution is reasonable in general — an in-place update can discard local
edits, and for a module with persistent entities it can change entity IDs and
lose data. But it is unconditional, so it also blocks the cases where it is
provably safe. `DataWidgets` has **0 entities**; its whole model contribution is
one enumeration that is byte-identical between the installed and target versions.
There is no way to tell mxcli that, and no `--force` to take responsibility for
it.

**The recorded version cannot even be corrected.** Having swapped the payload by
hand (finding 32), the model still says 3.5.0, and the two tools disagree about
what that field even is:

```
$ mxcli show modules            ->  DataWidgets   Marketplace v3.5.0
$ mx show-module-version Sudoku.mpr DataWidgets
Module 'DataWidgets' does not have a version.
$ mx set-module-version Sudoku.mpr DataWidgets 3.11.3
Module 'DataWidgets' does not have a version.        # no-op
```

So a hand-updated module is indistinguishable from a stale one, which makes the
manual route unsafe to repeat: nothing records that it happened.

**And the manual route only exists for widget-shaped modules at all.** Swapping
`widgets/`, `themesource/` and `javascriptsource/` works for `DataWidgets`
because those files *are* the module. For `Administration` (2 entities, 9 pages,
8 microflows) or `NanoflowCommons` (2 entities, 3 enums) the model content *is*
the module, and there is no file-level equivalent — the update has to be a model
merge. Those are exactly the modules where the entity-ID risk mxcli cites is
real, and exactly the ones with no path forward.

### Drop-and-reinstall: the one CLI route, blocked three ways

`DROP MODULE` + `marketplace install` looks like the way around "install refuses
an existing module" — the module is absent at install time, so the guard does not
fire. It works mechanically, and it is still not usable. Tested from the state in
finding 38 (Data Widgets 3.11.3, sync + re-authoring applied, 22 CE0463 left, all
in marketplace-module pages), on build `7d04b192`.

**1. Theme modules cannot be imported *by the CLI*.**

```
$ mxcli marketplace install 117183 -p Sudoku.mpr      # Atlas Web Content 4.3.0
Dropped module: Atlas_Web_Content (1 entities, 2 nanoflows, 46 pages)
mx module-import failed: exit status 112
Importing theme module is not supported
```

`mx module-import` rejects theme modules outright (its documented error 2). So
`Atlas_Web_Content` can be dropped but never restored from the CLI — and it owns
**11 of the 22** remaining errors (`gallery1` ×7, `gallery2` ×4).

**This is a tooling limit, not a platform one.** Studio Pro downloads and imports
a new version of a theme module without complaint — Atlas Core among them — and
its Import Module dialog offers exactly the choice the CLI lacks:

> **Action:** ( ) Add as a new module   (•) Replace existing module
> **Module to replace:** `Atlas_Core`
>
> IMPORTANT: If you replace a module with a new version, existing user data will
> be retained based on the names of entities, attributes, associations,
> microflows, workflows and workflow activities. If you delete a module and then
> add a newer version of it, all user data will be lost.

That warning describes this entire section. "Replace existing module" is a
first-class, data-preserving operation that reconciles **by name**; delete-then-add
— the only thing the CLI can express — is the documented data-losing path. So the
capability exists in the model layer and is simply not exposed by
`mx module-import`, whose entire interface is `MPK_PATH MPR_PATH` with no flags:
no replace mode, no override for error 2 or error 3.

**2. `mx module-import` destroys `mprcontents/`, exactly like `mx update-widgets`.**

Isolated to the import step, on an untouched copy:

```
start:        409 units
after DROP:   381 units      <- DROP MODULE preserves the v2 layout
after IMPORT:   0 units      <- module-import collapses it
```

So even where reinstalling is permitted, it costs the multi-file layout — the
same price finding 32 documents for `update-widgets`. There is no MPR v2-safe
module import.

**3. Upgrading one module cascades into other widget packages.**

`Administration` did import (4.3.2 → 4.5.0), and brought new errors with it:

```
before: 4x dataGrid21
after:  4x dataGrid21 + 3x comboBox3 + 2x comboBox2 + 1x comboBox4 + 1x comboBox1
```

Administration 4.5.0's pages are authored against a newer **Combobox** than the
`2.5.0` installed here — and Combobox is a *separate* marketplace item, not part
of Data Widgets. Updating one module therefore demands updating the widget
packages its pages depend on, each of which is its own upgrade with its own
CE0463 wave. `mxcli widget sync` absorbed part of it (11 → 7 errors), which is
the fix from finding 38 doing real work on a module mxcli never authored, but it
does not close the loop.

**And the guard's own warning applies.** Drop-and-reinstall is not an update: it
discards local edits and, for a module with persistent entities, replaces them
wholesale — new entity IDs, and data loss on a real deployment. Dropping
`Administration` here also invalidated the project's demo users
(`CE1613 "The selected entity 'Administration.Account' no longer exists"`), which
had to be dropped separately.

**Conclusion.** For a widget-shaped module such as Data Widgets, the manual
payload swap plus `mxcli widget sync` is a genuine, layout-preserving upgrade
(finding 38). For a model-shaped module there is no CLI upgrade at all: the only
mechanism the CLI can express is delete-then-add — which Mendix's own Import
Module dialog names as the path that loses all user data — and it collapses
`mprcontents/`, is refused outright for theme modules, and cascades into further
package upgrades. Studio Pro's "Replace existing module" does none of this. So
the gap is not a missing capability in the platform; it is a capability the CLI
does not expose, and drop-and-reinstall is not a workaround for it.

### What would close it

The target is not a new design. Studio Pro already implements it as **"Replace
existing module"**: match the incoming module against the installed one *by name*
— entities, attributes, associations, microflows, workflows — and keep user data
across the swap. Everything below is parity with that, not invention.

In rough order of value:

1. **`mxcli marketplace update <id>`** with replace semantics — the operation
   Studio Pro exposes, missing from the CLI. It needs a model merge keyed on
   names, not the file-level replacement `mx module-import` performs, and it must
   work for theme modules, which Studio Pro handles and `module-import` refuses
   outright.
2. **A dry-run diff of the packaged model against the installed one** — added and
   removed entities and attributes, changed microflows — before anything is
   written. Read-only, this is useful on its own: today there is no way to see
   what an update contains without importing it into a scratch project.
3. **An escape hatch for the safe cases** — a module with no persistent entities
   and no local edits is a file replacement plus a version bump. `--force`, or a
   check that proves the model contribution is unchanged.
4. **A writable version field**, so a hand-updated module can be recorded as such.

Whether mxcli can reach this through `mx` at all is an open question: `mx
module-import` has no replace mode and no flags, so parity likely means
implementing the name-keyed merge in mxcli's own model layer — which is also the
only way it would preserve `mprcontents/`, since `module-import` collapses it.

### Why this matters more here than it looks

The premise of this project is a Mendix app authored end to end through
mxcli/MDL, never opening Studio Pro. That holds for everything we write. It stops
holding for everything we *depend on*: the moment a marketplace module needs
updating — for a fix, a security patch, or a runtime upgrade — the workflow
requires the one tool it set out to avoid. An app that can be built but not
maintained through the CLI is only half-automatable, and this is the boundary.

## 38. `mxcli widget sync` — the right idea, and it currently corrupts the project

> **RESOLVED.** Fixed by `3d253189` on PR #89 (`fix(widget): sync wrote duplicate
> GUIDs and corrupted the project`), which cites this finding by name and
> diagnoses it exactly: `AugmentTemplate` gives every entry of an object-list
> property a copy of the same constructed node, and the placeholder→UUID remap
> was keyed **by value**, so all N copies received one fresh UUID. The template
> pipeline never hit it because a template has exactly one list entry.
>
> Verified on a build of `3d253189`, same fixture and same Data Widgets 3.11.3
> payload as the original report:
>
> | | old `4fda072f` | fixed `3d253189` |
> |---|---|---|
> | GUIDs on `Administration.Account_Overview` (2223 objects both) | 2160 distinct — **9 duplicated, 63 excess** | **2223 distinct, 0 duplicated** |
> | `mx update-widgets` afterwards | `Duplicate Guid …` → flattened **and** unloadable (`Root unit not found`) | **saves cleanly, 0 errors** |
> | sync result | 31 → 24 CE0463, 409 units | unchanged: 31 → 24, 409 units |
> | second pass | idempotent | idempotent |
>
> The 9 duplicated GUIDs match the commit's own arithmetic (3 added properties ×
> 3 nodes each). **The one-way door is closed**: sync is now a safe partial step,
> and `mx update-widgets` remains available afterwards as the complete fix.
>
> **Still open:** sync clears 7 of 31 and leaves 24, while reporting "Every
> stored widget instance already matches its installed package" — so the residue
> is still not a property-schema problem, and finding 32's underlying tradeoff
> (complete fix *or* the v2 layout) is unchanged. Finding 37 is also untouched.
>
> Process note: `refs/pull/89/head` served a stale tip for some time — it still
> pointed at `ba3e894d`, whose tree is byte-identical to main, hours after the
> fix landed. `git fetch origin refs/heads/<branch>` or the commit SHA gets the
> real head; a `--force` refetch of the PR ref does not.

Build under test: `main` `4fda072f` (PR #89, `claude/widget-sync-inventory`). This
is the direct answer to finding 32: `mdl/executor/widget_sync.go` says so in its
own header —

> Studio Pro has "Update all widgets"; mxbuild has `mx update-widgets`, which on
> MPR v2 destroys `mprcontents/`. This is the mxcli equivalent that does not.

The command is also honest about being incomplete: `--help` says "PARTIAL … On
the reference fixture it clears 7 of 40 CE0463 errors", and recommends `--dry-run`
plus `mx check` before relying on it. Both are accurate.

### What it gets right

Re-run of the Data Widgets 3.5.0 → 3.11.3 upgrade from finding 32, same project,
same payload:

| path | CE0463 | `mprcontents/` |
|---|---|---|
| payload swapped, nothing else | 31 | 409 |
| `mx update-widgets` | 0 | **0 — collapsed to v1** |
| `mxcli exec` re-authoring our pages (build `09f24ce8`) | 29 | 409 |
| **`mxcli widget sync`** | **24** | **409 preserved** |

The important part is not the count but the reach: `--dry-run` planned 622
property changes across 58 instances in 27 containers, and the plan covers
widgets **mxcli never authored** — `dataGrid21` on `Administration.Account_Overview`,
`gallery1` on Atlas page templates — which is exactly what finding 32 said was
missing. The 7 it clears are the drop-down filters (`drop_downFilter1` ×4,
`drop_downFilter2` ×3), consistent with PR #85's focus.

The plan output is good: per container, per widget, each property with the
declaring package and version (`+ autoSelect  declared by Gallery 3.11.3, default
"false"`), split across 574 additions, 18 drops, 30 redefinitions.

It is also idempotent — a second pass reports "Every stored widget instance
already matches its installed package. Nothing to do." **while `mx check` still
reports 24 CE0463.** So the residual cause is something other than property
schema, and sync currently has no way to see it.

### The bug: it writes duplicate GUIDs, and that is a one-way door

Applying requires `MXCLI_ENGINE=legacy` (documented in `--help`; `--dry-run`
works on both engines). The result loads and validates — `mx check` reports its
24 errors happily — but it **cannot be saved** by Mendix tooling:

```
$ mx update-widgets t5/Sudoku/Sudoku.mpr
ERROR: System.InvalidOperationException: An error occurred while saving the project:
Duplicate Guid in unit page template 'Atlas_Web_Content.Detail_Timeline'.
  Object types: …CustomWidgets.WidgetProperty, …CustomWidgets.WidgetProperty
                …CustomWidgets.WidgetValue,    …CustomWidgets.WidgetValue
                …Forms.Actions.DoNothingClientAction, …DoNothingClientAction
```

Worse, `mx update-widgets` collapses `mprcontents/` *before* it fails to save. So
the project is left both flattened **and** unloadable:

```
$ mx check t4/Sudoku/Sudoku.mpr
ERROR: Mendix.Modeler.Storage.StorageFormatException: Root unit not found.
```

Reproduced twice, on independently built copies (`t4`, `t5`). The control
isolates it to sync: the **same payload without sync**, then `mx update-widgets`,
saves fine and yields 0 errors (finding 32's table, row 2). The differentiator is
`mxcli widget sync`.

Note the duplication is *not* uniform — `Sudoku.Game_Play`, which sync also
touched, is clean afterwards (900 → 978 objects, 978 distinct GUIDs, 0
duplicated). It shows up on Atlas page templates, so it is likely tied to a
container shape mxcli's authoring path does not otherwise produce.

**Consequence.** In its current state `widget sync` is a trap: it looks like it
worked (the project loads, errors drop, the layout survives), but it silently
forfeits the only complete fix. After running it you can no longer fall back to
`mx update-widgets`, and a Studio Pro save would presumably hit the same
duplicate-GUID rejection. Since sync clears 7 of 31 and `update-widgets` clears
31 of 31, running sync trades the complete fix for a partial one — irreversibly,
and with nothing warning you.

**Recommended, in order:** (1) fix the duplicate-GUID generation — it makes every
other property of this command moot; (2) until then, have `widget sync` refuse or
loudly warn that it is a one-way door; (3) then chase the residual 24, which the
idempotency result shows are not a property-schema problem at all.

### Follow-up: a minimal reproduction of the residue, and the engine caveat is gone

Build `d15f0c58` (PR #91, `widget-sync-modelsdk-rawunits`). Two changes worth
recording, from upgrading the **Combo box** widget — a standalone Widget-type
marketplace item, and the package `Administration` 4.5.0 turned out to need.

**`MXCLI_ENGINE=legacy` is no longer required.** `widget sync` now applies on the
default modelsdk engine, which retires the caveat in this finding's original
`--help` quote. The duplicate-GUID fix holds on that path too: after syncing,
`mx update-widgets` saves cleanly, 0 duplicate-GUID errors, 0 errors overall.

**And this is the residue, reduced to its simplest form.** One widget package,
one version step, on an otherwise clean project:

```
real project, untouched                     ->  mx check: 0 errors
mxcli marketplace install 219304 (2.5.0 -> 2.9.0, in place, 409 units kept)
                                            ->  mx check: 9 CE0463, on 4 Combo box instances
mxcli widget sync                           ->  "Applied: 16 property change(s) on 4 widget(s)"
                                            ->  mx check: STILL 9 CE0463
mxcli widget sync (second pass)             ->  "Every stored widget instance already
                                                matches its installed package. Nothing to do."
mx update-widgets                           ->  0 errors  (409 units -> 0, as always)
```

So sync changed 16 properties on exactly the four failing widgets, then declared
parity — while Mendix still rejects all four. This is a far cleaner test case than
the Data Widgets upgrade that produced this finding: a single package, four
instances, no module surgery, and a definitive oracle (`update-widgets` clears it,
so the instances *are* repairable). Whatever CE0463 keys on for Combo box is
something `widget sync` neither compares nor reports.

**A note on the practical advice this changes.** Upgrading Combo box on its own
makes this project *worse*, not better: it goes from 0 errors to 9, and only the
layout-destroying path can bring it back. The four instances live in
`Administration`'s pages, not ours. So "upgrade the widget package the module
needs" is only a step forward in combination with the module upgrade — and that
combination is blocked for the reasons in finding 37.

**Not applied to this repo.** Left at Data Widgets 3.4.0, as in finding 32.

## 39. `mxcli oql` returns silently wrong answers in two ways

> **PARTLY RESOLVED** in `main` `2deb20de` ("Sudoku findings: OQL column union,
> Docker-free `mxcli test --local`, loop-scope check").
>
> **The dropped column is fixed.** The exact reproduction below — 2000 unfiltered
> `Sudoku.Cell` rows whose first row has a null `Value` — now returns the column
> on every row that has one: **1254 of 1254 given cells carry `Value`, was 0.**
>
> **`ORDER BY` on a DateTime is still ignored.** Re-tested on the same build:
> `ORDER BY DealtAt DESC` still returns `…6060841, …6087449, …6061035` while
> `ORDER BY Id DESC` returns `…6713606, …6700814, …6689618`. "Give me the most
> recent N" still silently returns an arbitrary N, so ordering by `Id` remains
> the workaround.

Build under test: `main` `085680ff`–`b90a04a2`. Both bugs were found while building a
verification harness for the `ACT_DealGame` split (`15a9a25`), and both produced *confident
wrong conclusions* before being noticed — nothing errors, nothing warns, the
query just answers differently than it should.

### A nullable column disappears when the first row is null

`--json` infers its column set from the **first row**. When that row's value is
null, the attribute is omitted from **every** row in the result, including the
ones that have a value:

```
SELECT … Row, Col, SolutionValue, Value, IsGiven FROM Sudoku.Cell
  -> 13932 rows, 8386 with IsGiven=true, of which carrying "Value": 0

SELECT … Row, Col, Value, IsGiven FROM Sudoku.Cell WHERE IsGiven = true
  -> "Value": "2"                     (first row non-null, so the column survives)
```

Ordering makes it deterministic, which is what proves the mechanism:

| query | first row | rows with a value | carrying `Value` |
|---|---|---|---|
| `ORDER BY IsGiven DESC LIMIT 300` | non-null | 300 | **300** |
| `ORDER BY IsGiven ASC LIMIT 9000` | null | 3454 | **0** |

Aliasing (`Value AS CellValue`) does not help. It is not a reserved-word clash —
`Value` alongside `SolutionValue` is fine, and the association path in the SELECT
is irrelevant; only the first row's nullness matters.

**Why this is worse than an error.** The result is well-formed JSON that reads as
"every square is empty". A harness built on it reported 40 of 40 games failing
their invariants, with plausible-looking messages, and the model was fine.

**Workaround.** Split the query so any nullable attribute is fetched under a
predicate that guarantees a non-null first row (`WHERE IsGiven = true`), and keep
never-null attributes in a separate query.

### `ORDER BY` on a DateTime attribute is ignored

`ORDER BY DealtAt DESC` does not order. Same table, same moment, two orderings:

```
ORDER BY DealtAt DESC LIMIT 5 -> 17451448556061069, …6060841, …6087449, …
ORDER BY Id     DESC LIMIT 5 -> 17451448556689513, …6689295, …6689186, …
```

The `Id` ordering returns the genuinely newest rows; the `DealtAt` ordering
returns old ones and is stable across runs, so it is not a tie-break artifact.
`DealtAt` is also silently dropped from the projection when selected (the bug
above — every game has a `DealtAt`, but it is the first *column* rather than the
first row that matters there, so the two may share a cause).

**Impact.** "Give me the most recent N" silently returns an arbitrary N. The
before/after comparison for the `ACT_DealGame` split was invalidated by exactly this: both runs
sampled the same arbitrary 12 old rows, so the "after" numbers came back
byte-identical to the "before" numbers — which is what made it noticeable.
A less lucky refactor would have been declared verified on evidence that never
looked at it.

**Workaround.** Order by `Id` for recency; Mendix ids increase monotonically.

## 40. Roughly one dealt board in twenty is not solvable by forced logic

**Not an mxcli bug — an app bug**, recorded because this project's harness
surfaced it and it contradicts a guarantee the code claims for itself.

`ACT_DealGame` ends its repair phase with a pass documented as:

> Final pass: anything still undetermined goes back, which is what guarantees the
> finished puzzle is solvable by forced steps alone.

Checked against a mirror of `ACT_SolveGrid`'s own rule (place a square only when
it has exactly one candidate, guard 60 iterations), that guarantee does not hold:
**1 of 12** freshly dealt boards on the current build, and **1 of 24** on the
previous one, cannot be finished by forced logic. Present identically before and
after the `ACT_DealGame` split (`15a9a25`), so it predates it.

The likely mechanism is visible in the code: the repair loop hands squares back
only where `ACT_SolveGrid` reports a `'0'`, and `ACT_SolveGrid` gives up after 60
guard iterations. A board the solver abandons early therefore looks "determined"
to the repair pass. The same weakness has a louder failure mode also seen here —
boards dealt with **81 givens**, every square revealed, which is what the final
pass degenerates to when the solver cracks nothing at all.

Untouched so far: it wants its own change, not a refactor riding along.

## 41. `mxcli test` needs Docker, though everything but the last step already runs locally

> **RESOLVED** by `c9639021` ("feat(test): run microflow tests without Docker
> (`mxcli test --local`)"), in `main` `2deb20de`. The commit takes the option
> this entry called the straightforward win: `--local` boots the same standalone
> runtime `mxcli run --local` uses and reads the runner's output from the
> runtime log, on its own ports (8081/8091) and its own `<project>_test`
> database.
>
> Verified here — the first microflow tests this project has ever been able to
> run, against the sub-microflows from `15a9a25`:
>
> ```
> PASS  SUB_ShuffleSolution returns a complete 81-character grid
> PASS  A solved grid needs no work from the solver
> PASS  SUB_BlankSquares leaves the grid 81 characters long
> Total: 3  Passed: 3  Failed: 0
> ```
>
> Isolation holds: the injected `MxTest` module is gone afterwards, the test
> runtime is shut down, `sudoku_test` is not the dev database, and the app
> serving on :8080 was unaffected for the whole run.
>
> **One bug in the new path.** `--local` passes `-p` to mxbuild unmodified, so a
> *relative* project path fails — and fails confusingly, dumping mxbuild's
> Windows-flavoured usage JSON:
>
> ```
> $ mxcli test sudoku.test.mdl -p Sudoku.mpr --local
> Error: local runtime: build failed: the project file path should be an absolute path.
>   "projectFilePath": "C:\\Users\\user_name\\Documents\\Mendix\\Project\\MyApp.mpr"
> ```
>
> The same relative path works everywhere else in mxcli, including `run --local`.
> Absolutising `-p` before handing it to mxbuild would fix it.
>
> The second option this entry raised — testing against an **already-running**
> app — remains open, and still needs a way to invoke a microflow on demand.
>
> **Follow-up, `1bdd46a9`: the runner was rebuilt around an HTTP endpoint, and
> the edit-test loop is now 14x faster.** Instead of one after-startup microflow
> whose results are recovered from the runtime log, `--local` now generates one
> microflow per test plus a Java action registering a token-guarded loopback
> endpoint, boots the app once, and invokes each test by name over HTTP.
>
> Measured on this project's seven tests:
>
> | | wall time | test time |
> |---|---|---|
> | cold run (`--local`) | 86s | 444ms |
> | warm re-run (`--local --watch`) | **6.1s** | 165ms |
>
> The warm run is a 3.7s incremental rebuild-and-reload plus the tests; the cold
> 86s is all build and boot. Per-test timings are also real now (161ms, 41ms,
> 77ms…) where every test previously reported `0s`, because a verdict comes back
> in the response rather than being parsed out of a log.
>
> **Failure isolation works as claimed**, which the old design could not do.
> Adding two deliberately bad tests — one wrong expectation, one that throws
> (`substring` past the end of a short grid) — fails exactly those two and still
> runs the other seven:
>
> ```
> FAIL  DELIBERATE FAILURE — wrong expected value (3ms)
>        expected $result = 'not-a-grid'
> FAIL  DELIBERATE ERROR — substring out of range (36ms)
>        exception during execution
> Total: 9  Passed: 7  Failed: 2
> ```
>
> A throw is reported distinctly rather than ending the run. Cleanup still holds
> after `--watch` is interrupted: `MxTest` is gone, the test runtime is down, and
> the app on :8080 was untouched throughout.
>
> This does not close the second option — the tests still run against a separate
> runtime on 8081, not the app you are browsing — but `--watch` removes most of
> what made that attractive, since the restart cost is now paid once per session
> rather than once per run.

Build under test: `main` `b90a04a2`. Microflow tests are the one part of the
toolchain that cannot run in this container, and the gap is narrower than it
looks — it is the *runtime start*, not the test machinery.

`mxcli test` gets impressively far with no Docker at all. On a throwaway copy,
with a one-test `.test.mdl` calling `ACT_SolveGrid`:

```
Parsing test files...                     ok
  Found 1 test(s) in 1 file(s)
Generating test runner microflow...       ok
Injecting test runner into project...     ok
  Created module: MxTest
  Created microflow: MxTest.TestRunner
  After-startup set to MxTest.TestRunner
  Created .docker/docker-compose.yml
Build complete.                           ok   <- full mxbuild, no container
Restarting runtime...
failed to connect to the docker API at unix:///var/run/docker.sock …
Error: docker up: exit status 1
```

Parsing, runner generation, model injection, the after-startup wiring **and the
entire build** all complete natively. Only "start the runtime and read its log"
is containerised. Cleanup is honest, too — the injected `MxTest` module is gone
from the project afterwards, despite the run aborting.

**Why this bites here specifically.** Docker is installed in this image
(`/usr/bin/docker`) but has no daemon, which is normal for sandboxed agent
containers — including the Claude Code web containers mxcli is being built to
work in. So microflow tests are unavailable in exactly the environment the rest
of the tool targets. The `test-microflows` skill is listed as required reading
for testing work, and none of it can be exercised.

**The pieces for a local mode already exist in mxcli.** `mxcli run --local`
starts the same Mendix runtime out of `~/.mxcli/runtime/<version>` with no
container, already tees the runtime log to `.mxcli/runtime.log` (finding 25), and
already speaks the M2EE admin API on :8090. The three things the test runner
needs from a runtime — start it, capture structured log output, restore settings
— are things `run --local` does today. A `--local` flag on `mxcli test` looks
like a wiring change rather than a new subsystem.

**One design point worth deciding deliberately.** "Support the live runtime" can
mean two different things:

1. **Use the local runtime instead of Docker** — inject the runner, start
   `run --local`, read the log, restore. Behaviourally identical to today, minus
   the container. This is the straightforward win.
2. **Run tests against an app that is already up** — much more useful in this
   workspace, where an instrumented app with the hub tunnel is already serving,
   and a restart costs ~90s and every browser session. But the current design
   hangs the runner off the **after-startup microflow**, which by definition has
   already fired. That mode needs a way to invoke a microflow on demand against a
   live runtime. The admin API does not expose one; the debugger endpoint
   (finding 26) can pause and inspect flows but not call them.

(2) is the one that would change how this workspace tests, and it needs a
mechanism that does not exist yet. (1) is available now and would already have
made this session's `ACT_DealGame` verification a set of assertions rather than
a hand-built harness reading the database — which is how finding 39's two bugs
came to matter at all.

## 42. Restarting the app breaks an open tab only on the *next page it opens*

**Not an mxcli bug in itself** — a consequence of finding 34's container
suspend, recorded because the failure it produces looks nothing like a
restart and cost two rounds of investigation to place.

The player reported an error popup on pressing RESULT after finishing a game.
The board itself had worked fine all the way to the last digit. The runtime log
named it exactly:

```
22:23:18.667 ERROR - Client: An error occurred while loading page 'Sudoku.Game_Done'.
                     This likely means that the page includes a broken widget...
22:23:18.667 ERROR - Client: An error occurred while executing an action of
                     Sudoku.Game_Play.toolResult: Importing a module script failed.
```

The first line is Mendix guessing, and the guess is wrong — no widget is
broken. The second line is the real cause: Mendix ships **each page as its own
lazily-loaded JavaScript module**, fetched the first time that page is opened.
`deployment/web/dist` had been rewritten 23 seconds earlier by the restart that
this session's `SessionStart` hook fires on resume; the click landed eleven
seconds into the runtime boot.

Reproduced by 404-ing chunk requests once a game was under way, which names the
file:

```
POPUP: "Error — An error occurred, please contact your system administrator."
chunks the tab asked for: [ 'Sudoku.Game_Done.js' ]
[Client] ... toolResult: Failed to fetch dynamically imported module:
         http://127.0.0.1:8080/dist/pages/Sudoku.Game_Done.js
```

Same first line as the log; the second differs only in browser wording
(Chromium says "Failed to fetch dynamically imported module", Firefox and
Safari say "Importing a module script failed").

What makes this worth writing down is the **shape of the failure**. Everything
already loaded keeps working — selecting cells, entering digits, undo, reset all
run from code the tab holds in memory, so the app feels healthy right through a
restart. The break lands on the first navigation to a page not yet visited. In
this app that is exactly one moment: finishing a game and pressing RESULT. The
symptom therefore points at the feature, not at the restart that caused it.

The same suspend produces a second, unrelated-looking symptom when the tab
needs the *server* rather than a module — `A connection error occurred, please
try again later.`, logged as `Client: Failed to fetch`. Both were reported as
game bugs; neither was.

No app-side fix exists — a tab cannot recover a module the server is not
serving. The workaround is to reload the page after the preview has been idle.
What would help from the tooling side is for a rebuild to keep the previous
build's page modules addressable, or for the client to surface "the app was
updated, reload" rather than a broken-widget message that sends you reading
page definitions.

## 43. RESET left the undo history in place, so UNDO resurrected erased digits

**Not an mxcli bug — an app bug**, found while investigating a popup that
turned out to be finding 42. Fixed in this session.

`ACT_ResetBoard` cleared every non-given square and nothing else. `MoveSeq`,
`MaxSeq`, `CanUndo`/`CanRedo` and every `Move` row survived, so undo afterwards
replayed a move recorded against the board as it stood *before* the reset.

Invisible unless the undone move had a non-empty `OldValue` — the first attempt
to reproduce it missed for that reason, because typing into an empty square
gives `OldValue = empty` and undo then restores empty. It needs an erase:

```
type 5 into an empty square : 51 filled
ERASE it                    : 50 filled
RESET                       : 50 filled   cell = ""
UNDO                        : 51 filled   cell = "5"   <- resurrected
```

Fixed by having reset drop the history it invalidates: delete the game's
`Move` rows, zero `MoveSeq`/`MaxSeq`, clear both `CanUndo` and `CanRedo`. Reset
becomes a fresh start rather than a step that can be walked back past. The
alternative — logging the whole clear as one undoable move — was considered and
rejected as more machinery than the behaviour is worth.

After the fix:

```
RESET     : 50 | UNDO off? true | REDO off? true
UNDO clickable after RESET: false -> filled: 50
>>> resurrected: false
>>> undo still works for new moves: 50 -> 51 -> undo -> 50 => true
```

A process note that cost real time here: the first verification run reported
the bug still present *after* the fix was applied and `mx check` passed. The
model on disk was correct and the runtime had logged `Model update detected`;
the running app was nonetheless serving the pre-fix build, because the `exec`
landed while `--watch`'s initial build was still in flight (the same race noted
during the nanoflow probe). The database gave the unambiguous answer — a game
showing `MoveSeq=1` after reset+undo proves the new code never ran. **After
`mxcli exec`, confirm a `build #N applied` line before trusting any behavioural
test**; "model updated" in the runtime log is not that confirmation.

## 44. The observability tooling exists and is not reachable from where you need it

**Not an mxcli bug — a discoverability finding**, and the evidence is that its
own author failed the test twice in one session.

Finding 30 established that DuckDB reads the model catalog, the app's
PostgreSQL, the OTLP spans, the metrics scrape and the runtime log in place, and
that a question crossing two of them is one SQL query. That was tested, written
up, and turned into working tooling in this repo:

```
scripts/warehouse.py   171 lines   build | sql | hot-microflows | hot-tables | slow-activities
scripts/flame.py       267 lines
scripts/trace.sh        28 lines
scripts/otel.sh        119 lines
```

Then, asked "what are the most expensive SQL statements", I hand-wrote a Python
JSONL parse loop — five times, once per refinement — computing medians and
percentiles by hand over a 108 MB file. `warehouse.py hot-microflows` is a canned
query for almost exactly that. Earlier in the same session, asked for a flame
chart, I wrote a generator from scratch while `scripts/flame.py` sat unopened in
the same directory.

So the failure is not that the capability is missing or that it is
under-documented. It is documented at length — in a 2,400-line findings file
nobody reads at the moment of need, and in scripts nothing points to.

**Three concrete gaps, in increasing order of how much they cost:**

1. **Nothing at the point of need mentions it.** `run-app.sh` prints
   `Tracing enabled … spans -> OTLP http://127.0.0.1:4318` and stops there. It
   names the endpoint the app writes to and never names the file that results,
   let alone how to query it. One extra line — `Query it: scripts/warehouse.py
   sql "…"` — would have closed the whole gap.

2. **It silently answered from stale data.** `MXCLI_SPANS` defaulted to
   `warehouse/spans.jsonl`, a snapshot from an earlier run, while the collector
   had since been pointed at `.mxcli/spans.jsonl`. `warehouse.py build`
   cheerfully reported `spans 2476` next to a live file holding **105,613**. No
   warning, no error — the kind of wrongness that is worse than a crash, because
   the answer looks fine. Fixed here: the default now prefers the live file and
   falls back to the snapshot only if it is absent.

3. **Nothing in the project's own AI context mentions it.** `CLAUDE.md` lists
   every MDL command and 40-odd skills; none covers querying telemetry. The
   `.ai-context/skills/` set has `verify-with-oql` and `runtime-admin-api` but
   nothing for traces.

**Worth being accurate about the payoff, because it is not "DuckDB is faster".**
Measured on this 108 MB / 104k-span file:

| | DuckDB | hand-rolled Python |
|---|---|---|
| flat SQL aggregation | 0.46 s | 0.65 s |
| recursive caller attribution | 8.85 s | **1.23 s** |
| …same, after `CREATE INDEX` | 1.61 s | 1.23 s |
| **load once, then query** | **2–25 ms** | 0.65–1.23 s *every time* |

A recursive CTE re-joins the whole span table at each depth and is *worse* than
dict-chasing until indexed. The win is not raw speed on one query; it is
(a) persisting once — 108 MB of JSONL becomes a 10.2 MB DuckDB file and queries
drop to milliseconds — and (b) joins Python cannot do at all, like runtime cost
from spans against activity counts from the catalog in 157 ms.

**The generalisable lesson:** a technique that lives only in a findings document
is not available; it is merely recorded. What makes it available is a pointer
emitted at the moment the data is produced. This entry exists because the gap
was wide enough to swallow the person who wrote the tooling.

---

## 45. Byte-idempotent `exec` and `--watch` combine into an unrecoverable stale build

**New. Worth fixing, and the fix is small.** Two behaviours that are each
correct on their own compose into a state you cannot get out of by any means the
tool offers.

The `--watch` loop can snapshot the model **mid-write**. `exec` on a large script
rewrites the `.mpr` and many `mprcontents/*.mxunit` files over several seconds;
the watcher fires on the first change and starts building from whatever is on
disk at that instant. What gets deployed is a half-applied model. This is the
already-recorded stale-build trap (#43), and on its own it is survivable — you
notice, you re-run the script, the watcher fires again, and the second build is
complete.

That escape hatch closed when `exec` became byte-idempotent. Re-running a script
whose statements are already applied now writes **nothing** — which is the whole
point of that work, and good. But it means:

```
exec 07-home.mdl        # watcher fires mid-write, build #5 is half-applied
exec 07-home.mdl        # byte-identical: no file changes, no rebuild
```

The model on disk is correct — `DESCRIBE PAGE Sudoku.Home` shows the new text —
and the running app serves the old. Nothing will re-trigger the watcher, because
from its point of view nothing has changed since the build it already did. The
only way out is killing and relaunching `mxcli run`.

Hit while regenerating the README screenshots. The tell was oddly specific: a
theme change in the same batch **had** landed (the card grid went from two
columns to three) while a page-text change in the same rebuild had not. Two
edits, one build, one applied and one not — which is what a mid-write snapshot
looks like from the outside, and is not something you would guess.

### What would fix it

Either half would be enough:

1. **Debounce the watcher behind `exec`.** The watcher should not start a build
   while an `exec` against the same project is in flight. mxcli owns both sides
   here, so this is a lock, not a heuristic.
2. **Give the watcher a way to be told.** A `--force` / `touch` that re-deploys
   the current model regardless of change detection would restore the escape
   hatch that idempotency removed, and is useful on its own.

A third, cheaper mitigation: have `exec` write to a staging path and move it into
place atomically, so the watcher can only ever observe a complete model.

**The generalisable lesson:** idempotency removed a *recovery path* nobody had
written down as a recovery path. "Just run it again" was load-bearing, and it
stopped working silently — the second `exec` still reports success, because from
its point of view there was correctly nothing to do.

---

## 46. `mxcli test` silently passes any `@expect` it cannot evaluate

**New, and the highest-severity finding in this document.** Not because it
breaks a build — because it does the opposite. It reports green.

`mxcli test` evaluates exactly one assertion shape: `$var = '<literal>'`. Every
other expression **passes unconditionally**, without a warning, an error, or any
mark distinguishing it from a real assertion. Including this one:

```
/**
 * @test a self-evident falsehood
 * @expect 1 = 2
 */
$result = CALL MICROFLOW MyModule.Anything();
/
```

```
  PASS  a self-evident falsehood (6ms)
Total: 1  Passed: 1  Failed: 0  Skipped: 0
All tests passed.
```

Found on `main` at `7bb07394` (2026-08-15), Mendix 11.13.0, `--local` runner.

### Which shapes are real

Each row is a canary constructed so it **must** fail. Run against a live board;
only the first behaved:

| Assertion shape | Canary that must fail | Result |
|---|---|---|
| `$result = '<literal>'` | `$result = 'WRONG'` | **FAIL** — real |
| `length($result) = n` | `length($result) = 999` | PASS — vacuous |
| `find(…) >= 0` | `find($result, 'Z') >= 0`, needle absent | PASS — vacuous |
| `find(…) < 0` | `find($result, '5') < 0`, needle present | PASS — vacuous |
| `find(substring(…), …)` | as above, wrapped | PASS — vacuous |
| `substring(…) = '<literal>'` | `substring($result,0,1) = 'Z'` | PASS — vacuous |
| `substring(…) = substring(…)` | two indices known to differ | PASS — vacuous |
| `$result != '<literal>'` | inequality against the true value | PASS — vacuous |
| `1 = 2` | — | PASS — vacuous |

A single expression containing both halves of a contradiction —
`find($result,'0') >= 0 and find($result,'0') < 0` — also passes.

There is one thing the vacuous tests still do: they fail if the microflow
**throws**, reported as `exception during execution`. So they are smoke tests.
They cannot distinguish a correct answer from a well-formed wrong one.

### How this was established: mutation testing

Assertions were not trusted; the implementation was deliberately broken and the
suite re-run. Pristine model restored between runs, on an isolated copy. A
no-op round-trip (re-applying an unmodified `DESCRIBE` dump) confirmed the
harness itself perturbs nothing — 22/22.

| Mutation | Suite result |
|---|---|
| `SUB_ShuffleSolution` returns 81 `'1'`s — not a valid grid | **survived** |
| `SUB_ShuffleSolutionX` returns 81 `'1'`s | **survived** |
| Diagonal rule never applied | killed 1 |
| Region map ignored, always uses 3x3 boxes | killed 1 |
| `SUB_BlankSquares` splices `'5'` where it should splice `'0'` — blanks nothing | **survived** |
| `SUB_RepairToSolvable` returns its input unrepaired | **survived** |
| Mix relabels grid B with a different alphabet than grid A | **survived** |
| Mix applies flip-H where it must apply transpose | **survived** |
| `floor()` dropped from the row/column division | killed 8, all via `exception during execution` |

The survivors were confirmed live rather than inert, because an inert mutation
would produce the same green. `SUB_BlankSquares` was instrumented to log its own
return value and logged
`535575512572555558558352557855755425425855595513524556551557554257455655355285175`
— no `'0'` anywhere — while the test *"SUB_BlankSquares actually removes
squares"* passed. For the Mix, the overlap was measured directly out of the
runtime log:

```
pristine        shared squares agreeing = 9/9   overlap intact = True
relabel mutant  shared squares agreeing = 0/9   overlap intact = False  → 22/22 PASS
flip-H mutant   shared squares agreeing = 1/9   overlap intact = False  → 22/22 PASS
```

### What it cost here

Of this project's 22 tests, **6 are real** — every one of them an
`$result = '<81-character literal>'` — and **16 assert nothing** beyond the
absence of an exception. Three of the sixteen were written specifically to catch
a Mix transform that leaves both grids individually valid while breaking their
shared block. Both mutations that do exactly that pass the suite.

The suite has reported `22/22 PASS` at every commit. Nothing about that output
distinguishes the 6 from the 16.

### The fix

**Fail closed.** An `@expect` the runner cannot evaluate must be an error, or at
minimum a `SKIP` counted separately from `PASS` — never a pass. Every documented
example in `.ai-context/skills/test-microflows.md` is a simple equality, so this
reads as unimplemented rather than broken; the defect is not the narrow support,
it is that the narrow support is silent. A one-line "unsupported expression"
error would have made this visible the first time it ran.

Two smaller things would help alongside it: report the **actual** value on
failure (currently only the expected expression is echoed, so a failing test
tells you nothing about what came back), and support at least `length`,
`substring` and `find`, which are the natural way to assert on the string-encoded
data structures that microflows are pushed toward by the absence of arrays.

**The generalisable lesson, and the reason this is worth fixing above everything
else in this document:** every other finding here cost time. This one spent
weeks quietly certifying work as verified when it was not. A test framework that
cannot evaluate an assertion has exactly one safe behaviour, and passing is not
it.

### Fixed by ako/mxcli PR 151 — verified

`0bf93824`, built and run against this project. The regex that matched one
assertion shape is replaced by a validating recursive-descent parser; anything
it cannot compile becomes an error rather than an absent assertion.

**Every canary now behaves.** All nine must-fail shapes fail, including
`@expect 1 = 2` and the contradiction. The positive controls still pass — the
baseline suite is 22/22, `find` on a needle that *is* absent still satisfies
`< 0`, and `<>`, `and`/`not`, `length`, `substring` and `find` all evaluate. So
this is real evaluation, not blanket failure.

**The actual value is reported**, which was the second ask:

```
FAIL  C2 length equality       expected length($result) = 999, actual: 81
FAIL  C4 find < 0              expected find($result, '5') < 0, actual: 0
```

**Unevaluable expressions fail closed and stay local to their own test:**

```
ERROR  E1 case
       @expect randomInt($result) = 1: randomInt() is not a Mendix expression
       function at column 1 ("randomInt")
PASS   E1 companion — a valid assertion that must still run
Total: 2  Passed: 1  Failed: 0  Errors: 1  Skipped: 0
```

`Errors` is tallied separately from `Failed`, the run exits non-zero, and a
valid test sharing the file still runs.

**Mutation score rose from 3/9 to 6/9**, and the three newly-caught mutants are
exactly the ones this defect was hiding:

| Mutation | before | after |
|---|---|---|
| `SUB_BlankSquares` splices `'5'`, blanks nothing | survived | **killed** |
| Mix relabels grid B with a different alphabet | survived | **killed** (all 3 overlap tests) |
| Mix applies flip-H instead of transpose | survived | **killed** |
| generators return 81 `'1'`s; repair returns its input | survived | survived — *see below* |
| diagonal rule removed / region map ignored / `floor()` dropped | killed | killed |

The three still surviving are **not** a shortfall in the fix. Those assertions
genuinely are true of the mutants — 81 `'1'`s really is 81 characters with no
`'0'` — so the runner is now right to pass them. Same output as before, opposite
cause: previously nothing was evaluated, now weak assertions are evaluated
correctly. The fix repairs the runner; it cannot strengthen an assertion that
never asked for much. Those tests need rewriting here, which is this project's
job, not mxcli's.

### One gap left, pre-existing rather than introduced

An assertion that is syntactically valid but only fails inside **mxbuild** still
takes down the whole run:

```
@expect $nosuchvar = 'x'      -- undefined variable
@expect $result = 3           -- String compared to a number, CE0117
```

```
Error: local runtime: build failed: The project cannot be deployed, because it
contains errors.
```

No test results at all — valid tests in the same file never run — and the cause
arrives as ~200 lines of mxbuild JSON in which `Undefined variable 'nosuchvar'`
in `MxTest.Test_test_3` sits among dozens of unrelated Atlas warnings. Confirmed
identical on pre-PR `7bb07394`, so PR 151 neither caused nor worsened it, and
the project is still restored correctly afterwards (no `MxTest` residue).

It is worth a follow-up because it is the same *shape* as this finding: the
failure is not attributed to the assertion that caused it. Two things would
close it — resolve `$vars` against the test's own bindings during the parse pass
that already exists, and map an mxbuild error located in a generated
`MxTest.Test_test_N` unit back to that test as an `ERROR` row instead of
aborting the run.

---

## 47. `mxcli test` leaves the `.mpr` modified on every run

**New. Small, and it undoes for the test path what PR 125 achieved for the
script path.** Running the test suite dirties the project file, so `git status`
reports a change after a run that changed nothing.

Found on `main` at `54a013b4`, Mendix 11.13.0, `--local` runner.

The runner injects an `MxTest` module, builds, runs, then restores the project —
and the restore is very nearly perfect. Three consecutive runs against an
untouched copy, tracking the transaction id, the `.mpr` bytes, and a hash over
every `mprcontents/*.mxunit`:

```
state = txid / mpr-hash / mprcontents-hash
initial  d764a6ef-0b78-4052-a2a9-e9f251368834  afc5bbd4  6beffdfc
run 1    40f4fdcc-4f2a-4032-8aa5-f8acec150387  62a5ab55  6beffdfc
run 2    aaaaf22e-6203-4a4f-81cc-125de0a7a844  bf15a620  6beffdfc
run 3    eb49e655-4249-4b2f-813f-a0538530c8eb  168782fb  6beffdfc
```

`mprcontents` is byte-identical throughout — every generated unit is cleaned up
exactly. The entire difference is one row in one SQLite table inside the `.mpr`:

```sql
select LastTransactionID from _Transaction;
```

A fresh GUID per run. Nothing else in any table differs.

### It is specifically the test runner

Worth stating because the obvious suspect is innocent. Each operation run
against a clean copy, comparing the transaction id and file hash before and
after:

| Operation | Result |
|---|---|
| `mxcli -c 'SHOW MICROFLOWS IN …'` | unchanged |
| `mxcli -c 'DESCRIBE MICROFLOW …'` | unchanged |
| `mxcli lint` | unchanged |
| `mxcli check … --references` | unchanged |
| `mx check` — **Mendix's own validator** | unchanged |
| `mxcli exec` of an already-applied script | unchanged |
| `mxcli test … --local` | **rewrites the id** |

That last contrast is the useful one. An idempotent `exec` now leaves the model
byte-identical, which is exactly what PR 125 set out to deliver. `mxcli test`
does not, so a project whose `.mpr` is committed shows a spurious modification
after every test run — the same "changes appear in Studio Pro's changes panel
for no reason" symptom, arriving through a different door.

### Why it is worth fixing rather than tolerating

It is one row, and it is genuinely harmless to the model. The cost is that
nothing about it *looks* harmless:

- A stop hook in this workspace flagged uncommitted changes, and establishing
  that they were meaningless took opening both `.mpr` files as SQLite databases
  and diffing every table. There is no cheaper way to tell a bookkeeping GUID
  from a real model edit, because a `.mpr` diff is opaque.
- Any CI step of the form "run the tests, then assert the tree is clean" fails,
  and fails in a way that reads as a real change.
- Committing it adds a meaningless diff to a pull request; discarding it is a
  manual step someone has to know about.

### The fix

The restore path already puts `mprcontents` back perfectly, so it only needs to
cover this row too — preserve `LastTransactionID` across the injection and write
the original back, or snapshot the `.mpr` bytes before injecting and restore
that file wholesale. Either makes a test run a genuine no-op on disk.

Worth confirming the same holds for the Docker runner; only `--local` was
measured here.

**The generalisable lesson:** a tool that modifies a project to do its work owes
the caller a restore that is byte-exact, not merely semantically equivalent.
"Semantically identical" is invisible to version control, which compares bytes —
and every consumer downstream of it, from `git status` to a reviewer's changes
panel, reports the difference as if it mattered.

### Fixed — verified on `6485db6`

Two consecutive full test runs against an untouched copy, tracking the same
three values that showed the drift:

```
         txid                                   mpr-hash  mprcontents-hash
initial  a38c2f92-a03e-4f22-b193-8ce5b33367ac   52cff7e3  3d0e08d9
run 1    a38c2f92-a03e-4f22-b193-8ce5b33367ac   52cff7e3  3d0e08d9
run 2    a38c2f92-a03e-4f22-b193-8ce5b33367ac   52cff7e3  3d0e08d9
```

A test run is now a genuine no-op on disk.

---

## 48. `@verify` is vacuous — the same defect as #46, in the annotation PR 151 did not touch

**New.** PR 151 fixed `@expect` thoroughly: it now compiles the whole
annotation, evaluates any Mendix condition, and errors rather than passing on
anything it cannot compile. `@verify` was left as it was, and it accepts
everything.

Found on `main` at `a8dc0835`, Mendix 11.13.0, `--local` runner.

Every one of these passes, on a board with 81 `Cell` rows and 1 `Game`:

| `@verify` | Should | Actual |
|---|---|---|
| `select count(*) from Sudoku.Game = 999999` | fail | **PASS** |
| `select count(*) from Sudoku.Cell = 0` | fail | **PASS** |
| `select count(*) from Sudoku.NoSuchEntity = 1` | error | **PASS** |
| `select count(*) frm Sudoku.Cell = 1` (malformed) | error | **PASS** |
| `this is not a query` | error | **PASS** |
| `select count(*) from Sudoku.Cell = 81` | pass | PASS |

No OQL, well-formed or not, true or not, against a real entity or an invented
one, can make a `@verify` fail. The controls confirm the runner is otherwise
healthy: `@throws` correctly fails when nothing throws, and `@expect` fails and
reports the observed value.

### Why this one matters more than its size suggests

`@verify` is the annotation you reach for precisely when `@expect` cannot help —
asserting on rows a microflow wrote rather than on what it returned. That is
the hard half of testing a Mendix app, because most microflows are side
effects. So the annotation covering the least testable surface is the one that
cannot fail.

It is also newly *more* dangerous than before PR 151. The documentation now
describes an `@expect` that genuinely evaluates anything, which reasonably reads
as "assertions work now", and `@verify` sits in the same table one row below.

### The fix

Same shape as #46, and the machinery already exists: run the OQL, compare, fail
on mismatch, and make an unparseable or unresolvable query an `ERROR` counted
separately from `PASS` — never a pass. `mxcli oql` already executes OQL against
the running app, so this is wiring rather than new capability.

Worth auditing `@cleanup` in the same pass. It was not tested here, but it is
the remaining annotation whose failure mode would also be silent.

### Consequence here

None, and only by luck: this project's suite never adopted `@verify`. When the
new features landed the intention *was* to use it to assert Cell and Game rows
directly and drop several helper microflows. Canary-testing it first — a
`@verify` written to be false — is what caught it. That habit is worth keeping:
**a new assertion feature should be proved able to fail before any real test
depends on it.**

### Fixed — verified on `6485db6`, and it catches more than was asked for

Every canary now behaves, and a wrong count reports what it found:

```
FAIL   W1 count certainly WRONG    expected select count(*) as n from Sudoku.Game = 999999, actual: 1
ERROR  W3 nonexistent entity       OQL error: Can't find entity by name 'Sudoku.NoSuchEntity' …
ERROR  V4 malformed OQL            the query has no FROM clause
ERROR  V5 not a query at all       no comparison found — a @verify is an OQL query followed by
                                   an expected value, e.g. `@verify select count(*) as n … = 1`
```

The unasked-for part is the best of it. A `@verify` on a test using the default
`@cleanup rollback` is now refused outright:

```
ERROR  @verify …: this test uses @cleanup rollback (the default), so its writes are
       undone before the query runs and it would assert against the pre-test state.
       Add @cleanup none to the test
```

That is a whole class of test which would have looked meaningful and asserted
nothing — the writes gone before the query reads them — caught by construction
rather than by the author noticing. It is the shape of fix worth copying: not
just "make the assertion able to fail", but "refuse the arrangements in which it
cannot say anything".

---

## 49. MDL041 false-positives on integer arithmetic, and `exec` now refuses the model's own `describe` output

**New, and a regression.** `exec` gained a good safeguard — it validates the
whole script and writes nothing if anything fails, rather than applying
statements until one breaks. That safeguard is now enforcing a lint rule that is
wrong, which turns a false positive into a hard block.

Found on `main` at `6485db6`, Mendix 11.13.0.

`DESCRIBE MICROFLOW Sudoku.ACT_SolveGrid` emits the project's own working
solver. Feeding that output straight back to `exec` — no edits — is refused:

```
✗ assigning a Decimal expression to Integer variable '$br2' — Mendix rejects
  this with CE0117. Integer division ('div') and functions like
  random()/secondsBetween() yield a Decimal.  [MDL041]
    at Sudoku.ACT_SolveGrid
2 issues: 2 errors, 0 warnings, 0 info
Refusing to execute: 2 error(s) above. Nothing was written.
```

The line it objects to is `set $br2 = round(floor($bu div 3)) * 3;`. That
microflow is in the model, and `mx check` — Mendix's own validator — reports
**0 errors** on the project containing it. So the rule is rejecting code Mendix
accepts.

### The rule loses the type as soon as `round()` stops being outermost

Each probe is the same expression in a different position:

| Expression assigned to an Integer | MDL041 |
|---|---|
| `round(floor($bu div 3))` | accepted |
| `round(floor($bu div 3)) * 3` | **error** |
| `3 * round(floor($bu div 3))` | **error** |
| `round(floor($bu div 3)) + 3` | **error** |
| `round($bu div 3) * 3` | **error** |
| `$bu * 3` | accepted |

`round()` is recognised as producing an Integer when it is the whole
right-hand side, and not when its result becomes an operand. The Decimal taint
from the inner `div` propagates through `round()` into the surrounding
arithmetic, which is precisely what `round()` is there to stop.

The workaround is to wrap the arithmetic in a second, pointless `round()` —
`round(round(floor($bu div 3)) * 3)` is accepted — which is what the error
message suggests, and which no reviewer would understand the reason for.

### Why the blast radius is larger than one rule

`describe` → edit → `exec` is the normal way to change an existing microflow,
and it is what this project's own tooling does. Any microflow containing
integer arithmetic derived from `div` can now be read out of the model but not
written back, so the round-trip is broken for exactly the code that had to work
around CE0117 in the first place — the population this rule exists to serve.

It also silently breaks anything built on that round-trip. The mutation-testing
harness in this repo re-applies `describe` output with one line changed; three
mutants came back "survived" and looked like a coverage regression, when in fact
`exec` had refused to apply them and the run had tested an unmutated model.
`run.sh` sent exec's output to `/dev/null`, so the refusal was invisible.

### The fix

Treat `round()`, `floor()` and `ceil()` as returning Integer wherever they
appear, not only at the top of an assignment, and propagate that through
arithmetic operators. A cheap partial improvement, if the inference is hard: do
not let MDL041 *block* `exec`. It is a heuristic about a Mendix error, and
Mendix disagrees with it here — a warning would have cost nothing, while an
error stops work on code that builds.

**The generalisable lesson:** making a checker authoritative — refuse-before-
write — raises the cost of every false positive from an annoyance to a blocked
workflow. The safeguard is right; it just needs the rules behind it to be at
least as accurate as the tool they are protecting you from, and this one is
demonstrably less accurate than `mx check`.

### Fixed — verified on `00443a90`

The round-trip works: `DESCRIBE MICROFLOW Sudoku.ACT_SolveGrid` fed straight
back to `exec`, unmodified, now reports `Replaced microflow`.

The fix corrected the inference rather than muting the rule, which is the part
worth checking and the part that matters. Every form it used to reject is
accepted, and the case it *should* catch still fails:

| assigned to an Integer variable | before | now |
|---|---|---|
| `round(floor($bu div 3))` | accepted | accepted |
| `round(floor($bu div 3)) * 3` | error | **accepted** |
| `3 * round(floor($bu div 3))` | error | **accepted** |
| `round(floor($bu div 3)) + 3` | error | **accepted** |
| `round($bu div 3) * 3` | error | **accepted** |
| `$bu div 3` — a real CE0117 | — | **still an error** |

Confirmed downstream too: the mutation harness in this repo re-applies
`describe` output with one line changed, and the three solver mutants that had
to be rebased onto an MDL041-clean copy now apply directly and die as expected.
That workaround is retired.

---

## 50. Status of the open items — a running tally

> **Update, `main` at `e9d2d308d6`** (2026-12-23): **four issues raised from this
> project are fixed and closed** — [#3242](https://github.com/ako/mxcli/issues/3242),
> [#3256](https://github.com/ako/mxcli/issues/3256),
> [#3259](https://github.com/ako/mxcli/issues/3259) and
> [#3272](https://github.com/ako/mxcli/issues/3272) — three re-verified end to end
> and the fourth by reading the implementation. #3256 looked unfixed until a stale
> bundled lint rule was refreshed, which is the third instance of
> [#3212](https://github.com/ako/mxcli/issues/3212) here and the first where
> staleness hid a fix instead of inventing a finding. Open:
> [#3190](https://github.com/ako/mxcli/issues/3190),
> [#3212](https://github.com/ako/mxcli/issues/3212),
> [#3257](https://github.com/ako/mxcli/issues/3257).

So a reader does not have to diff five findings to learn what is still true.
Every row is re-run against each build, not inferred.

Last retested on **`main` at `e9d2d308d6`** (2026-12-23). Previous columns kept so
a regression would be visible rather than silently overwritten — which is exactly
what caught #51, then its fix trading one failure for another in #52, and then
#57.

| Finding | `main @ d1864d9e19` | `main @ 1eb4a5936c` | `main @ 59d32965e1` +PRs | **`main @ e9d2d308d6`** |
|---|---|---|---|---|
| 46–55, 57–61, 63 and the `-dirty` version string | fixed | fixed | fixed | fixed |
| 52 — a test run briefly downs a running `run --local` | not re-measured | not re-measured | not re-measured | not re-measured |
| 54A / 54B / 54C — the page round-trip | closed | closed | closed | closed |
| 56 — written widget nodes build to CE0463 | not re-measured | not re-measured | not re-measured | not re-measured |
| `layout flows` introduces MPR008 overlaps | **still 1** — [#3190](https://github.com/ako/mxcli/issues/3190) open, skip unchanged | **still 1** — [#3190](https://github.com/ako/mxcli/issues/3190) open | **still 1** — [#3190](https://github.com/ako/mxcli/issues/3190) open | **still 1** — [#3190](https://github.com/ako/mxcli/issues/3190) open |
| 62 / 64 — `mdl 2` and `mdl 1` readiness | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| page round-trip pass 1, pages reported `Unchanged` | **2 of 5** — cosmetic (#67) | **2 of 4** — cosmetic (#67) | **2 of 4** — cosmetic (#67) | **2 of 4** — cosmetic (#67) |
| page round-trip pass 2 — the number that matters (#67) | **5 of 5** | **4 of 4** — MyFirstModule dropped (#86) | **4 of 4** | **4 of 4** |
| 65 — `fieldset`'s false `NOT SHOWN` note | fixed | fixed | fixed | fixed |
| 65 — `make sync-mods` needs `rsync` | fixed | fixed | fixed | fixed |
| 66 — PR 1497's BSON v1 → v2 migration | merged, no-op holds | merged, no-op holds | merged, no-op holds | merged, no-op holds |
| 10 — `alter entity … add attribute` not re-runnable | same | same | same | same |
| 69 — `MDL-WIDGET08` refuses a stored `pagingPosition: 'below'` | fixed | fixed | fixed | fixed |
| 68 — PR 1798's source catalog build | holds | holds | holds | holds |
| a single `describe` — `.mxunit` files opened | 0 | 0 | 0 | 0 |
| 70 — PR 1802's incremental source rebuild | holds | holds | holds | holds |
| 72 — v0.29.0's two-layer incremental catalog | holds | holds | holds | holds |
| 72 — `E015`, a new always-true-comparison warning | holds | holds | holds | holds |
| 73 — `CONV021`, change/create then commit as two activities | 0 | 0 | 0 | 0 |
| 73 — `SEC013`, security level Off ignores every grant | accepted, not a defect — security is deliberately off | accepted, not a defect — security is deliberately off | accepted, not a defect — security is deliberately off | accepted, not a defect |
| 75 — `verify`, a single regression gate | holds — exit 0 | holds — exit 0 | holds — exit 0 | holds — exit 0 |
| 77 — `MPR021`, association line crossing an entity | 0 | 0 | 0 | 0 |
| 77 — `CONV012` tightened: condition reused as a caption | 0 | 0 | 0 | 0 |
| 80 — `CONV029` names six unused Marketplace modules | 0 | 0 | 0 | 0 |
| 82 — `drop module` leaves demo users pointing at the dropped entity | **FIXED** — demo users repointed at `System.User` (#84) | **FIXED** — repointed at `System.User` (#84) | fixed (#84) | fixed (#84) |
| 82 — `ARCH004` on `Sudoku` | 1 info | 1 info | 1 info | 1 info |
| 81 — the `fix(describe)` cluster vs this project | not re-measured | not re-measured | not re-measured | not re-measured |
| 81 — `$x = call …` re-assigning a variable in scope | accepted, desugared; the sugar is write-only | accepted, desugared; the sugar is write-only | accepted, desugared; the sugar is write-only | accepted, desugared |
| 79 — `MDL108` misses a `drop` of a document still in use | fixed | fixed | fixed | fixed |
| 77 — `CONV022` / `CONV023` / `CONV024` / `MPR022` | 0 findings | 0 findings | 0 findings | 0 findings |
| 76 — `MPR020`, domain model never laid out | 0 | 0 | 0 | 0 |
| 75 — `verify` drops the lint stage's resolved count | fixed | fixed | fixed | fixed |
| 75 — `MDL108`, dropping a member a document still uses | holds | holds | holds | holds |
| 75 — `MPR019`, unindexed XPath constraint | 5 info | 5 info | 5 info | 5 info |
| lint total | **451**, unchanged | **386** after #86 and the rule refresh (#85) | **366** after the `CUSTOM002` config (#88) | **366**, unchanged |
| 71 — `check --references` misses the target of 9 of 11 statement forms | stays fixed | stays fixed | stays fixed | stays fixed |
| 84 — published OData pre-flight: non-persistent read/write, double publish, duplicate set name, unknown member | **new**, 5 of 5 refused with the documented code, 3 of 3 controls pass; MxBuild agrees | not re-measured | not re-measured | not re-measured |
| 86 — `drop module` drops valid user roles; local build crashes (NRE) | — | **new, then FIXED** — [#3211](https://github.com/ako/mxcli/issues/3211) closed, re-verified from the repro | stays fixed — re-verified from the repro (#87) | stays fixed |
| 87 — the flow check sweep: `synchronize`, `log` node, Java action, snippet cycle | — | **new**, 6 of 7 refused; the cross-script snippet cycle is missed ([#3242](https://github.com/ako/mxcli/issues/3242)) | holds; the cross-script snippet cycle still open ([#3242](https://github.com/ako/mxcli/issues/3242)) | **FIXED** — [#3242](https://github.com/ako/mxcli/issues/3242) closed, re-verified (#90) |
| 87 — Mendix 11.18 testflows (`create testflow`, `assert`, `test --testflows`) | — | **new**, pass and fail both verified end to end | **9 testflows**, in the gate (#87, #88) | **9 testflows**, 45 tests, both in the gate |
| 89 — PR 3270: `break`/`continue` outside a loop, `call nanoflow` in a microflow, retrieve from a list | — | — | **new**, 11 of 11 refused (`MDL134`/`135`/`136`), 5 of 5 controls pass | holds |
| 89 — PR 3271: one unreadable widget definition hides the rest | — | — | **new**, 20 → **43** definitions; `fieldset` went from refused to accepted. Cascade and silence both fixed; the `MDL-WIDGET25` wording filed as [#3272](https://github.com/ako/mxcli/issues/3272) | merged into `main`; the `MDL-WIDGET25` wording fixed too ([#3272](https://github.com/ako/mxcli/issues/3272)) |
| 90 — [#3256](https://github.com/ako/mxcli/issues/3256) a dead Java action is reported dead | — | — | — | **FIXED**, 5 of 5 — but only after refreshing a stale bundled rule |
| 90 — [#3259](https://github.com/ako/mxcli/issues/3259) a `by_name` edge for a microflow named as text | — | — | — | **FIXED** — edge, `QUAL004` silent, `MPR018` still warns, rename rewrites the literal |
| 90 — [#3212](https://github.com/ako/mxcli/issues/3212) stale bundled lint rules | — | — | — | **third instance**, and the first to hide a *fix* rather than invent a finding |

`7a4723039` carries 62 non-merge commits over `beebe0e03`. The gate is
**identical on every row**, and this pass went looking for why rather than
stopping at "nothing changed": the previous build was rebuilt from source and
every description this project has was diffed against it. Full write-up in #81.

Both 2026-10-23 builds measure **identically** on every row. `a059cb3c7` carried a
large cluster of describe-round-trip commits and `c289c6e25` adds one more
(`33ad8ba22`, System associations kept qualified); neither moved any number this
project can see, because the project has no construct those commits touch. A
build can be a real fix upstream and a no-op here — that is not a regression, and
it is not a reason to stop measuring.

**The page round-trip, across four builds.** The single number an app author
feels, and the reason this document kept re-running the same sweep:

| | `0a821cf` | `2a723ec7` | `5ccbd480` | `ce5b66fb0` |
|---|---|---|---|---|
| pages emitting parseable MDL | 15 of 20 | 20 of 20 | 20 of 20 | 20 of 20 |
| pages that write back | 15 | 19 | **20** | 20 |
| reported `Unchanged` — provably lossless | — | — | 9 | **11** |
| `mx check` after the replay | **5 errors** | 0 | **0** | 0 |

On `4c0e494e8` + PR 1497: **44/44** under `--require-assertions`, `lint` 0 errors (376
warnings, 89 info — 50 fewer than before the flow layout), `brain check` OK at 17 entries / 21 anchors / 19
resolved, all 50 Sudoku microflows `describe` → `check` clean, and the full
`mdlsource/` pipeline replays to **`mx check` 0 errors**. Every row above was
re-run against this build rather than carried forward, on a project with
`.mxcli/` deleted first — see the cache rule below.

### The page round-trip, which is what this build moved

The single number worth tracking across these builds, because it is the one an
app author feels — describe every page, exec it back, then ask mxbuild:

| | `0a821cf` | `2a723ec7` |
|---|---|---|
| pages that emit parseable MDL | 15 of 20 | **20 of 20** |
| pages that write back | 15 | **19** |
| `mx check` after the replay | **5 errors** | **0 errors** |

The remaining page is #61.

### PR 661 — `mxcli layout flows`, verified on 51 real flows

A new command that re-arranges microflows and nanoflows on their canvas. Run over
this project's whole `Sudoku` module — 51 flows, none of them written with
`@position`, several with nested loops and error handlers:

```
layout flows --module Sudoku --dry-run  →  30 would change, 21 already laid out, 0 skipped
layout flows --module Sudoku            →  30 laid out, 21 already laid out, 0 skipped
layout flows --module Sudoku            →   0 laid out, 51 already laid out, 0 skipped
mx check                                →  The app contains: 0 errors.
mxcli test … --require-assertions       →  Total: 44  Passed: 44
```

Every claim in its help text holds:

- **"0 skipped"** is the one that matters most. The help says a flow whose
  description does not rebuild into the same graph is skipped rather than laid
  out by guesswork — so a high skip count would mean the command declining to
  work on real code. It declined on none of 51.
- **Idempotent.** The third line above: a second run moves nothing.
- **"Only positions change."** Checked by describing all 50 microflows before and
  after and diffing with coordinates normalised away. Across 50 flows the only
  differences are 81 `@anchor(to: …)` lines — sequence-flow anchors, which the
  help explicitly lists as in scope — and **one** annotation in `ACT_SolveGrid`
  that came back as `@annotation 'text'` instead of
  `@annotation(text: 'text', position: (27160, 100))`. The text is intact; the
  explicit position is not. Worth a look, since a free-floating annotation that
  loses its position on a canvas where everything else moved may not land
  usefully. Everything else — activities, decisions, loops, error handlers,
  element IDs — is byte-identical.

The dry-run reporting is well judged too: `"51 of 70 objects and 2 flows would
move"` per flow, and `"already laid out"` rather than `"0 objects would move"`,
so the no-op case reads as a state rather than an absence.

### Applied to this project, and graded by mxcli's own linter

Taken on `c865b992` and committed. The lint tally is the measurement that
settles whether the command is worth running, and it is the one I would not have
thought to take without `mxcli lint` already carrying both rules:

| rule | before | after |
|---|---|---|
| **MPR011** — activity outside the loop that contains it | 67 | **13** |
| **MPR008** — overlapping activities | 0 | **4** |

MPR011 is the serious one — *"renders wrong in Studio Pro; mx check does not
detect this."* 54 gone. These flows were authored from MDL without `@position`,
so they had carried whatever the writer produced since the project began.

The 4 new MPR008s are a real cost and all four involve a **merge node** within
5–115px of its neighbour, at the same y, on the main path:

```
'(merge)' (2355,80)   and '(merge)' (2360,80)       ACT_DealGame
'(merge)' (5635,330)  and '(merge)' (5580,330)      ACT_Refresh
```

Reported as [ako/mxcli#684](https://github.com/ako/mxcli/issues/684), together
with the `ACT_SolveGrid` annotation that loses its explicit position and the 13
MPR011s that survive.

> **Halved on `main` at `28a3b1bf6`, and half of what I reported was not the
> layouter's fault.** `3d5c459e5 "MPR008 measures each node with its stored size"`
> drops **two of the four** — they were **linter false positives**, counted as
> overlapping only because the rule assumed a default node size. Re-running the
> same pre-layout tree through the same layout on this build:
>
> ```
> 2b73b8246:  4 MPR008      28a3b1bf6:  2 MPR008
> ```
>
> The two that survive are the genuinely tight ones — a **5px** gap between two
> merges in `ACT_DealGame` and a **75px** gap in `ACT_Refresh`. The two that went
> away are the wider pairs (115px and 55px), which the stored sizes show never
> overlapped.
>
> So the number in my issue was wrong by half, through no fault of
> `layout flows` — I trusted a lint count without asking whether the rule measured
> what it claimed. The same lesson as the cache near-misses: a measurement is only
> as good as the instrument, and **"mxcli's own linter can grade the layouter"**
> cuts both ways, since a bug in the grader reads as a bug in the thing graded.
> The remaining 2 are still worth fixing, and #684 should be corrected to say 2
> rather than 4.

**Checked that this was the layout and not the newer binary** — the pristine
project linted with the *same* build gives 517/428, so the 50-warning drop is the
layout's doing. That is the cache rule applied to a different axis: attribute a
change to the thing that changed, having held everything else still.

**The generalisable point:** a tool that both generates a thing and lints it can
grade itself. `layout flows` writes positions; `MPR008` and `MPR011` are computed
from positions. Running the linter across the layouter in CI would have caught
both the win and the regression without anyone designing a new assertion — which
is the guard the issue suggests.

### On this build in particular: the legacy engine is gone

Not merely unused — `7b7a54870 "Delete sdk/mpr — the legacy engine is gone"`
removes the tree, and `ls sdk/mpr` is a no-such-directory. `--engine` survives as
a deprecated no-op, exactly as its help text promises: *"Deprecated and ignored:
there is one model engine. Kept so scripts pinning the old one keep running."*

```
--engine legacy    → (10 modules)
--engine modelsdk  → (10 modules)
--engine bogus     → (10 modules)
```

Accepting any string is the consistent reading of "ignored", and an unrecognised
value silently doing the right thing is the correct trade for a flag whose only
job is not to break old scripts.

This project never used the legacy engine, so there was nothing here to migrate.
The evidence the removal took nothing with it is the list above — in particular
the full pipeline replay to 0 `mx check` errors and 50 of 50 microflows
round-tripping, both of which run entirely through the model layer that was
rebuilt.

One thing to know before comparing builds, **corrected**: an earlier version of
this paragraph said `main`'s history had been rewritten between `41c55d09` and
`0dd7f51a0`. That was wrong, and the mistake is worth keeping because it is a
trap anyone retesting here will walk into.

`scripts/setup-tools.sh` maintains the mxcli checkout with `git clone --depth 1`
/ `git fetch --depth 1`. In a shallow clone every fetched tip is a **graft
point** with its parents cut off, so:

```
git merge-base 41c55d098 0dd7f51a0   →  (nothing, exit 1)
git rev-list --max-parents=0 41c55d098 0dd7f51a0
                                     →  both listed: each is its own root
git log --oneline 41c55d098..origin/main
                                     →  1
```

None of that is evidence about the upstream repository. It is what a depth-1
clone always looks like, on every hop, and it says only that this clone does not
hold the ancestry — not that the ancestry does not exist.

Settled since, by unshallowing the checkout:

```
git fetch --unshallow origin main
git merge-base --is-ancestor 41c55d098 origin/main   →  YES
git merge-base            41c55d098 origin/main      →  41c55d098 itself
git rev-list --count      41c55d098..origin/main     →  376
```

`41c55d098` is a straight ancestor of `0dd7f51a0`, 376 commits back. **There was
no rewrite.** The 808-file diff is real — `diff` compares trees and needs no
ancestry — and unremarkable for 376 commits that include removing most of an
engine. The PR numbers in the two merge commits (#1039 then #484) do go
backwards, which remains odd and unexplained; one unexplained detail was never
enough to carry the claim, and leaning on it was the error.

**The practical rule is unchanged, only its reason is.** Commit ranges and
`merge-base` are not usable for comparing builds *here*, because the clone is
shallow by design. Every row in the table above was therefore established by
running the two binaries side by side rather than by reading commit messages —
which is the right method regardless, and is how PR 396's widget work was
confirmed present in the new `main` (#53 stays fixed) without needing it to be an
ancestor.

To get ranges back, deepen the checkout first: `git -C /opt/mxcli-src fetch
--unshallow origin main`. That is worth doing at the start of any retest meant to
attribute a change — it is what made it possible to bisect #57 to one commit and
read the comment that explains it.

One correction to method, recorded because it nearly became a false all-clear.
The first sweep of #54 reported all 20 pages clean. That was a harness bug: the
loop stripped the first line of `describe` output to drop a banner that was
already going to stderr, so every file started mid-page, and the counter only
matched semantic `✗` errors and not the `line N:M` syntax errors the parser
actually emits. Both mistakes pointed the same way — toward "no problem". The
numbers above come from the corrected sweep, which counts both error shapes and
strips nothing.

Two qualifications on that table. #52's figure is from two samples that
disagreed (41 and 32 disrupted seconds), so "~30s and variable" is the honest
reading rather than a worsening against `191a0c99` — a single sample is not a
trend, which is the trap the entry itself warns about. And #53 does not apply to
`main` at all: `DESCRIBE WIDGET` returns *"no describable document named
WIDGET"* there, because the command only exists on PR 396.

### The long-standing one is closed

The `#46` follow-up — an `@expect` that is syntactically valid but only fails
inside mxbuild — is **fixed on `41c55d09`**, after seven builds open. It was the
oldest item in this document.

Both cases now fail their own test, and the diagnosis names the assertion that
caused it rather than arriving as ~200 lines of mxbuild JSON:

```
ERROR  G1
       the assertion could not be built: CE0109: Undefined variable 'nosuchvar'.
       (at Decision '$nosuchvar = 'x''); CE0109: Undefined variable 'nosuchvar'.
       (at Change variable activity 'Change variable Verdict')
SKIP   G1 companion — valid, must still run
       not run: another test in this run failed to build
```

That is exactly what the entry asked for: the mxbuild error mapped back to the
generated test unit it came from. `$result = 3` on a String behaves the same
way.

One honest qualification. The valid test in the same file is reported `SKIP`,
not run — every test in a run builds into one project, so a build failure still
stops all of them. That is inherent rather than a shortfall, and saying so out
loud ("not run: another test in this run failed to build") is the right
treatment: the run is no longer silently truncated, and nothing is passed off as
having succeeded.

### The ones still open

Finding #52: a local test run takes the dev preview down for around thirty
seconds. It self-heals, and the trade it came from is a good one (#51's crash
for this outage). Not re-measured since `41c55d09` — the measurement requires
downing a running preview, and the one open here was needed; the entry's own
warning about single samples applies either way.

**Open against mxcli:** **#56** (6 CE0463 on five widget types unless
`mxcli fix widgets` is run) and **2 `layout flows` overlaps**
([#684](https://github.com/ako/mxcli/issues/684), down from 4). Everything else
is fixed or withdrawn.

**Open against this project:** nothing. **#64** — the `mdl 1` migration — is
done, and it closed #62's `commit` drift on the way. The one remaining
#10-class item is `Cell_Game`'s missing delete behaviour.

#58 was the long one — open across six builds, fixed at `28a3b1bf6`. #62's
migration is applied and proven. #63 came out of doing it and is largely
addressed by a per-code help page; it was recorded here rather than filed. #56 is resolved
by tooling rather than in the writer, and #61 is fixed. #54A, #59 and #60
closed there — all three were filed upstream as
[#662](https://github.com/ako/mxcli/issues/662),
[#663](https://github.com/ako/mxcli/issues/663) and, for #58 which is still open,
[#677](https://github.com/ako/mxcli/issues/677).

### What reporting them changed, and what it says about writing them up

#662 and #663 were both fixed within a day, and #662's fix went further than the
report asked: the "probably separate" second defect I mentioned at the bottom of
it was split into its own issue (#664) and fixed alongside. #54A was fixed twice
over — the nameless widget by making the widget authorable, the unparseable
comment by removing the limitation the comment was apologising for — rather than
by making either one parse.

That is the same pattern as #57's one-day turnaround, and the same cause: each
report carried a minimal repro, the exact observed output, and a statement of
which stage was wrong. The one still open, #58, is the one whose fix is a
judgement call about set membership rather than a defect with a single right
answer — which is probably the honest reason it is still open, not the write-up.

Findings #55 and #57 closed earlier: the `if not exists` qualifier is honoured,
and constraint associations resolve through the generalization chain. #54B closed
on `0a821cf`, and #54C stopped being destructive.

### A third near-miss on the same axis, recorded as method

I nearly filed "the widget keyword list dropped from 43 to 11" as a regression.
It was a cold-container artifact: `mxcli widget init` had not been run, and its
output lives in gitignored `.mxcli/`. Building `254c85068` and running both
binaries against the same cold project showed 11 on each.

That is the third time a cache has nearly produced a false result here — the
`d8294e7c6` control that "passed" on both builds off one shared catalog, the
shallow clone that looked like a rewritten history, and now this. All three
pointed at a **conclusion about a build** that was really a fact about the
**environment**. The standing rule that came out of it: before comparing two
builds, delete the caches (`.mxcli/`), and when a result looks like a big
regression, run the *old* binary against the *same* cold state before writing it
down. The finding that survived (#60) is a real defect, just not the one the
first measurement suggested.

### Fastest turnaround in this document

#57 was reported against `0dd7f51a0` on 2026-09-15 and is fixed in
`254c85068` on 2026-09-16 — one day, by `bdb8fabd1`, taking the first of the two
options the entry offered. Worth contrasting with the #46 follow-up, which took
seven builds. The difference was not severity: it was that #57 arrived with a
minimal repro, a bisect to the commit, and a named line of code, because the
checkout had been unshallowed. That is an argument for `fetch --unshallow` being
the first step of a retest rather than an afterthought.

### And one closed that had been open across five builds

Finding #53 — the describer and the validator reading different property lists —
is **fixed** by `668ad9ae3`, which points the validator at the `.mpk`. That was
the fix the entry asked for, and it took three of the entry's four
self-contradictions with it. What is left, #56, is a different defect that the
fix made visible rather than caused: the widget nodes mxcli *writes* are still
partial, and seven widget types build to CE0463.

### Worth noting on the credit side

Killing `mxcli run` with `kill -9` orphans its `mxbuild --serve` child, and the
next start now says so precisely:

```
Error: port 6543 (mxbuild serve) is already in use.
  A stale process is silently adopted otherwise, so edits appear to do nothing
  (looks like a stale cache — it isn't).
  Held by pid 10154: /root/.mxcli/mxbuild/…/mxbuild --serve --host=127.0.0.1 --port=6543 …
  That is a leftover from an earlier run that did not shut down cleanly.
    kill 10154
```

It names the holder, explains the cause, gives the command, and says what the
old behaviour would have looked like from the outside. "Silently adopted, so
edits appear to do nothing" is exactly the failure mode this document spent
several findings chasing from the wrong end.

---

## 51. `mxcli test --local` is broken: the build and the runtime look at different deployment trees

**New, and a hard regression — the command does not work at all.** Every local
test run on a clean project dies during runtime boot:

```
Error: local runtime: runtime admin API did not come up: runtime process exited during startup
Exception in thread "main" java.lang.IllegalArgumentException:
  Path '…/Sudoku/.mxcli/deployment-test/model/bundles' cannot be resolved
  in base path '…/Sudoku/.mxcli/deployment-test'.
```

Found on `main` at `5333fbfb`, Mendix 11.13.0. Introduced by
`2c0aa8d2 fix(test): give a local test run its own deployment tree`.

### Root cause: `DeployDir` reaches the runtime but not the build

`localAppOptions` sets `DeployDir` to `.mxcli/deployment-test`, and the runtime
boot honours it. The build step does not — it still writes to the project's
default `deployment/`. After one run:

```
deployment-test/ : data
deployment/      : build build.gradle build_core.xml data dojo-web log model
                   native run sass settings.gradle tmp variables.gradle web
```

The runtime is pointed at a tree containing only `data/`, so there is no
`model/bundles` for it to resolve, and it exits before the admin API comes up.

Copying the build's output across is enough to make the suite pass, which
isolates the cause to the directory mismatch and nothing else:

```
$ cp -r Sudoku/deployment/model Sudoku/deployment/web Sudoku/.mxcli/deployment-test/
$ mxcli test Sudoku/sudoku.test.mdl -p Sudoku/Sudoku.mpr --local --require-assertions
Total: 44  Passed: 44  Failed: 0  Skipped: 0  Time: 3.59s
```

Not contention with a running app: it fails identically with `mxcli run`
stopped. Not stale state: it reproduces after `rm -rf` of both trees. And it is
a regression — the same suite passed 44/44 on `81595f63`.

### The change does not achieve its own purpose either

The commit exists to stop a test run rebuilding the tree that a concurrent
`mxcli run --local` serves the browser bundle from — the failure where the app
answers HTTP 200 with a blank page and a 404 for `/dist/index.js`. But the build
still writes to `deployment/`, which is exactly that tree. So the hazard it
targets is untouched; only the runtime moved.

### `--skip-build` now gives advice that cannot be followed

The guard checks for `deployment-test/model`, which nothing ever creates:

```
Error: --skip-build has nothing to reuse: Sudoku/.mxcli/deployment-test does not exist yet.
  … Run the suite once without --skip-build.
```

Running the suite without `--skip-build` populates `deployment/`, never
`deployment-test/model`, so the instruction is circular. Worth noting because
the message is otherwise a good one — it explains the reasoning and names the
remedy; the remedy just cannot work while the build ignores `DeployDir`.

### The fix

Thread `DeployDir` through the build the same way it reaches the runtime, so
both halves of a local test run agree on one tree. The existing test
`localapp_options_deploydir_test.go` asserts the *option* is set and that
`--skip-build` looks under `.mxcli/deployment-test/model`; neither asserts that
a real build ever puts anything there, which is why unit tests pass while the
command does not work.

**The generalisable lesson:** a fix that redirects a consumer without
redirecting the producer moves the failure rather than removing it, and unit
tests written against the option rather than the artefact will not notice. The
cheapest guard here is an end-to-end assertion that one `mxcli test --local`
run leaves a `model/` directory where the runtime is told to look.

### Fixed — verified on `a739d2e2`

`mxcli test --local` works again on a clean project: **44/44**, and
`--skip-build` works too, so the circular advice is gone with it. The fix is
`2cff9ab7 fix(test): boot the local test run against the tree mxbuild writes`,
with `1d5c9f77` adding the end-to-end guard this entry asked for — an assertion
that the build populates the tree the runtime boots against.

The direction taken was the opposite of the one suggested here. Rather than
making the build write to the scratch tree, the runtime was pointed back at
`deployment/`. `deployment-test` is gone entirely — zero occurrences in the
binary. That resolves the crash and reintroduces the hazard the scratch tree
existed for; see #52.

---

## 52. A local test run briefly takes down a running `mxcli run --local`

**New, and the flip side of #51's fix.** Not a crash and not a data loss — a
~20-second outage of the dev preview, which self-heals. Recorded because the
codebase has now moved between two positions that each solve one half of the
problem, and it is worth having the trade-off measured rather than rediscovered.

Found on `main` at `a739d2e2`, Mendix 11.13.0.

`mxcli test --local` now builds and boots against the project's `deployment/` —
the same tree `mxcli run --local` serves the browser bundle from. Polling
`/dist/index.js` once a second across a suite run, with the app healthy
beforehand:

```
s1–13   200    healthy
s14–18  404    bundle gone — the blank-page symptom
s19–33  000    connection refused — the app is down
s34+    200    recovered on its own
```

Roughly five seconds of blank page, then fifteen of nothing, then recovery. The
suite itself passes 44/44 throughout; the damage is entirely to the other app.

### Re-measured on `191a0c99` — unchanged, and a measurement trap worth naming

Same phenomenon, same size:

```
warm run   s11–s34   404 then 000 then recovery      24 seconds
cold run   s11–s64   404 then 000 then recovery      54 seconds
```

The cold figure is the trap. The first `mxcli test --local` of a session
includes a cold mxbuild, and measuring *that* run makes the outage look like it
has tripled since the previous build. It has not — the warm number is within
noise of the ~20 seconds measured on `a739d2e2`. Anyone re-checking this should
discard the session's first run, or they will report a regression that is not
there. I nearly did.

### How this differs from the report that started it

Commit `2c0aa8d2` described something worse: "both apps went black while
answering HTTP 200", persistently, with nothing reported at either end. What is
measurable here is **transient and self-healing**, so this is a materially
smaller problem than the one the scratch tree was built for — and worth saying
plainly rather than filing it as a straight regression. A developer who reloads
the tab after twenty seconds may never notice.

It is still disruptive in two specific ways. A hub preview URL shared with
someone else goes down mid-look with no explanation. And a Playwright run
against the dev app that overlaps a test run fails on a dead server, which reads
as a test failure rather than as infrastructure.

### The option that satisfies both halves

The two goals are not in tension: the test runtime needs a *populated* tree, and
the dev app needs an *undisturbed* one. Writing the build to the scratch tree —
finishing the direction `2c0aa8d2` started, rather than reverting it — gives
both. The guard added in `1d5c9f77` is exactly what makes that safe to attempt
now, since it fails loudly if the build and the runtime ever disagree again.

Failing that, the honest cheap version is documentation: say that a local test
run disturbs a concurrent `run --local` for about twenty seconds, so nobody
spends an afternoon diagnosing a blank page that was never theirs.

**The generalisable lesson:** when a fix trades one failure for another, the
trade is worth measuring rather than assuming. This one turned out to be a good
trade — a hard crash exchanged for a transient outage — but that was not
knowable from the commit message, and the cost is now a number rather than a
worry.

---

## 53. `DESCRIBE WIDGET` and `exec` disagree about which properties a widget has

> **FIXED on PR 396 at `d9c11cdd8`** by `668ad9ae3` *"read a widget's properties
> from its .mpk, not a hand-written list"* — which is the fix this entry asked
> for. All 33 rejections are gone, across all 43 widgets. Two companion
> disagreements closed with it. See "Retested at `d9c11cdd8`" at the end. What
> remains is downstream of it and is now filed separately as **#56**.

**New.** The new `DESCRIBE WIDGET` emits an MDL example it labels *"parses as
written"*, and it does. But for two widgets the example names properties that
mxcli's **own** `exec` validator then rejects, and since `exec` refuses before
writing, one of them cannot be authored from MDL at all.

Found on `main` at `41c55d09` plus PRs 396 and 397, Mendix 11.13.0.

```
✗ page …TST_W_barcodescanner: widget `widget1` has no property `useAllFormats`  [MDL-WIDGET01]
✗ page …TST_W_image: widget `widget1` has no property `minHeight` — did you mean `height`?
```

Nine properties across two widgets:

| Widget | rejected by `MDL-WIDGET01` |
|---|---|
| barcodescanner | `useAllFormats`, `widthUnit`, `heightUnit`, `detectionLogic`, `showMask` |
| image | `minHeight`, `minHeightUnit`, `maxHeight`, `maxHeightUnit` |

### `DESCRIBE WIDGET` is the one telling the truth

All nine appear in this project's generated widget documentation, which is
produced from the same widget definitions. Both widgets are `.mpk`-backed and
present under `Sudoku/widgets/`, so this is not a built-in-versus-marketplace
split. It is not a stale catalog either — the rejections survive
`REFRESH CATALOG FULL` against a freshly deleted `.mxcli/`.

### The catch-22

For barcodescanner the two halves leave no legal spelling:

- **include** the five properties → `exec` refuses, nothing is written
- **omit** them → the page is written, and `mx check` then reports
  `CE0463 "The definition of this widget has changed. Update this widget…"`

So the widget cannot currently be placed from MDL in a state Mendix accepts.
The other fifteen complete examples exec cleanly and leave `mx check` at 0
errors.

### What is NOT a defect here, having checked

Worth separating, because a bare error count over-reports the problem badly:

- `CE0642 "Property X is required"` on Slider, Switch, Rating, Range Slider,
  Timeline, Tree node and Language selector is **correct**. The describe output
  explicitly omits those with `-- omitted: … needs a name from your project`. A
  generic example cannot invent an attribute name; this is inherent, not broken.
- `CE6089 "Feedback is only supported on native documents"` was **my harness**
  putting a native widget on a web page.
- `MDL-WIDGET22` warning that the image example would fail mxbuild with "No
  image selected" is a **good** catch — it names a real mxbuild rejection that
  the example cannot avoid without a project image.

Of 27 widgets, every example parsed; the substantive disagreement is these nine
properties.

### A smaller one alongside it: `check --references` under-reports

Checking `01-domain-model.mdl` against a built project reports five statements
that would fail on a re-run — three enumerations and two entities. `exec` then
fails on a sixth, the association:

```
Error: association 'Sudoku.Cell_Game' already exists — use 'create or modify
association ...' to update it in place, or 'drop association … ' first
```

Minor, but the point of the check is to tell you what a re-run will hit, and a
statement missing from that list is one you only discover by running it.

### PR 396 itself works

The narrowing does what it claims. Combobox lists 20 hide-rules and the example
contains only what survives them for the defaults it picked — `attributeBoolean`
absent because it chose `optionsSourceType: 'association'`, the
`customEditability*` pair absent because it chose `source: 'context'`. It is
also honest about its limits, reporting "16 of 32 editor hide-rules recognized"
rather than implying completeness.

### The fix

Point `MDL-WIDGET01` at the same property source `DESCRIBE WIDGET` reads. They
are two code paths over the same `.mpk` and only one is current, so the useful
guard is a test asserting that every property `DESCRIBE WIDGET` emits is one the
validator accepts — over the project's installed widget set, which would have
caught these nine.

### Retested on PR 396 at `bca5466e` — not fixed, and now wider

The PR moved on substantially (`2b5aa2fc` → `bca5466e`, "a widget and its body
are named by the definition", plus "the validator knows what a widget is"). The
property disagreement is unchanged, and with more examples now reaching `exec`
it is visible on four widgets rather than two:

| Widget | properties `MDL-WIDGET01` rejects |
|---|---|
| combobox | 17, including **`source`** — which `DESCRIBE WIDGET` marks *required* |
| gallery | 7 |
| barcodescanner | 5 |
| image | 4 |

Not a regression within the PR: combobox and gallery were in the
placeholder group last time and were never exec-tested, so this is wider
observation rather than wider breakage. `DESCRIBE WIDGET` is still the correct
side — every one of these appears in the project's generated widget
documentation.

Combobox is now the sharpest case. Its own describe output calls `source`
required, and its own validator says the widget has no such property.

### What the PR *did* bring, and it is worth having

Three things, all verified:

- **A widget can be named by its definition.** The example is now
  `badge widget1 ( type: 'badge' )` rather than
  `pluggablewidget 'com.mendix.widget.custom.badge.Badge' widget1 (…)`. It
  execs. That is a real ergonomic gain — the full id was the least memorable
  part of placing a widget.
- **Much richer validation.** `MDL-WIDGET08` checks enumeration values on
  nested items, `MDL-WIDGET10` warns that a property will be ignored because
  another property hides it, and `MDL-WIDGET06` is admirably honest:
  *"recognized but not yet persisted by mxcli — a non-default value will be
  dropped; set it in Studio Pro if needed"*.
- **All 27 examples still parse.**

### But the generator and the validator disagree about hide-rules too

`MDL-WIDGET10` is the narrowing PR 396 added to the *generator*, now also
implemented in the *validator* — and they do not agree. Across six widgets,
**14 of 14** hidden-property warnings name a property the example itself
emitted:

```
videoplayer example:  heightUnit: 'aspectRatio',  …  height: 500
validator:            property `height` is hidden when `heightUnit` is
                      "aspectRatio" — the value will be ignored
```

The generator chose `heightUnit: 'aspectRatio'` and then emitted the `height`
its own rule hides. `MDL-WIDGET08` compounds it from the other direction: the
example emits `'…'` as a placeholder for nested item values, and the validator
rejects `'…'` as an invalid enumeration member.

So the same output is simultaneously the tool's recommended starting point and
something the tool reports four different complaints about.

**The generalisable lesson, and it is the third time in this document:** when a
tool both *generates* a thing and *validates* it, the two paths must share a
source or they drift. #46 was a runner that could not evaluate what it accepted;
#51 was a build and a runtime pointed at different directories; this is a
describer and a validator reading different property lists. The failure is
always the same shape — the tool contradicts itself, and the user is left
holding output the same tool refuses.

### Retested on PR 396 at `64055caaf` — unchanged, and the cause is now pinned

Nine new commits since `bca5466e`, three of them aimed squarely at this entry
(`fix(check): accept a widget property's documented alias, not only its schema
key`, `fix(describe): emit a widget's property keys verbatim, not PascalCased`,
`fix(describe): emit the widget's own name, and stop losing its body silently`).
Re-ran the same four widgets. Byte-identical result:

```
barcodescanner   5 rejected     combobox   17 rejected
image            4 rejected     gallery     7 rejected
```

Not a stale build: the three commits are in the tree the binary was built from,
and the binary was minutes old.

**What the cause is.** The two sides read genuinely different files, and this
build makes that easy to demonstrate. `DESCRIBE WIDGET barcodescanner` reports
`Source: project .mpk` and lists **13** properties — which is right, all of them
are declared in `BarcodeScanner.xml` inside the installed `.mpk`. The validator's
allowed set is built from `modelsdk/widgets/definitions/barcodescanner.def.json`
in the mxcli repo, which contains exactly **one** property mapping:

```json
{ "propertyKey": "datasource", "source": "Attribute", "operation": "attribute" }
```

So the number of properties `check` will accept is not a property of the widget
at all — it is the length of a hand-maintained list in mxcli's source. Ten of
the thirteen have no entry, five of which the example emits. The same holds for
the other three widgets; the rejected properties span `boolean`, `enumeration`,
`integer` and `textTemplate`, sit in the same `propertyGroup`s as accepted ones,
and are structurally indistinguishable from their accepted neighbours in the
`.mpk` XML — `heightUnit` is accepted on Image and `minHeightUnit`, four lines
below it in the same group, is not.

That also explains why the alias fix did not move these. `MdlAliases` resolves a
*documented alternative spelling* of a mapping that already exists in the
def.json; it cannot conjure a mapping for a property the def.json never listed.

**The alias fix itself is real, and worth recording.** It closes a separate
false positive on exactly the case its commit message names — a chart's
`ValueAttribute`:

```
piechart p1 (DataSource: DATABASE Sudoku.Cell, ValueAttribute: SolutionValue, …)

previous build:  ✗ widget `p1` (piechart) has no property `ValueAttribute`  [MDL-WIDGET01]
64055caaf:       Check passed!  →  exec writes it  →  describe reads it back
```

`5b2f808b4` ("an object-list item is not a widget, so it cannot be a CE0495
duplicate") also verifies: a page carrying a `dynamictext g1` alongside an
`accordion` whose group is also named `g1` was a reference error before and
passes now — correctly, since object-list items carry no name in the model at
all (checked: neither `g1` nor `group1` appears in the page's `.mxunit`).

`a2463b858` verifies too — describe now emits `seriesValueAttribute` and
`seriesSortOrder` verbatim rather than PascalCased.

`ae2b2b89d` (`sum()` over an unresolvable argument) is not exercised by anything
in this project; no claim either way.

The suggested fix from the original entry is unchanged and is now sharper: a
test asserting that every property `DESCRIBE WIDGET` emits is one the validator
accepts, run over the installed widget set, would fail today on 33 properties
across four widgets and would keep the def.jsons honest as widgets are upgraded.

### Retested at `d9c11cdd8` — fixed, and two neighbours with it

`668ad9ae3` *"read a widget's properties from its .mpk, not a hand-written
list"* removes the disagreement at its source. Re-ran the sweep over the whole
installed widget set rather than the four known cases — **43 widgets, 43
examples, generated fresh from this build**:

| | `64055caaf` | `d9c11cdd8` |
|---|---|---|
| `MDL-WIDGET01` "has no property" | 33, on 4 widgets | **0** |
| `MDL-WIDGET10` hidden-property contradictions | 14 of 14 | **0** |
| `MDL-WIDGET08` `'…'` rejected as an enum value | present | **0** |
| examples that parse | 27 of 27 | 43 of 43 |
| examples `exec` writes | — | **42 of 43** |

The 33 rejections became 40 `MDL-WIDGET06` warnings — *"recognized but not yet
persisted by mxcli"* — which is the honest classification for them, and the
count went up only because more properties are now recognized at all.

The one example `exec` still refuses is `image`, on `MDL-WIDGET22` ("shows an
image from an image collection but names no image — mxbuild rejects the build
with *No image selected*"). This entry already called that a **good** catch: it
names a real mxbuild rejection the generic example cannot avoid without a
project image.

Two things this fix also closed, both of which this entry had recorded as
separate self-contradictions:

- **`a3e561e78`** — the example no longer emits properties its own configuration
  hides. That was the "14 of 14" figure above: every hidden-property warning
  named a property the generator itself had just written. Now zero across 43.
- **`63d161404`** — an object-list item gets a value the checker accepts. The
  accordion example emits `group item1 (headerRenderMode: 'text')` instead of
  `headerRenderMode: '…'`.

**`d8294e7c6`** (*"index the widgets inside an object-list item"*) also verifies,
and needed a control to say so. A page whose accordion group contains a
`dynamictext`:

```
mxcli-v3, catalog deleted first:  SHOW WIDGETS lists 2  (a1, c1)
mxcli-v4, catalog deleted first:  SHOW WIDGETS lists 4  (+ cs1, insideGroup)
```

The first attempt at that control read 4 on both builds — the old binary was
reading the cache the new one had just written. Deleting `.mxcli/` between runs
is what makes it a control.

---

## 54. `DESCRIBE PAGE` does not round-trip: 5 of 20 pages emit MDL that will not parse, and two things vanish silently

**New.** `describe` → `exec` is the documented way to read an existing page,
edit it, and write it back. Run over every page in this project on `main`
(`41c55d09`) + PR 396 (`64055caaf`), it fails on a quarter of them, and on two
of the pages it *appears* to succeed while deleting model content.

### A. Five pages describe to MDL that does not parse

```
Administration.Account_Edit          3 syntax errors
FeedbackModule.PopupSuccess          4
FeedbackModule.PopupSuccess_Logo     4
FeedbackModule.ShareFeedback         3
FeedbackModule.ShareFeedback_Logo    3
```

Two distinct causes, both in the emitter.

**A widget emitted with no name.** `statictext` comes back nameless, and the
grammar requires a name:

```
statictext (Content: 'Mendix AppCloud users are provisioned by …')
           ^ line 13:21 extraneous input '(' expecting the start of a statement
```

**An explanatory comment emitted in value position.** Where the describer cannot
express something, it writes the explanation as an inline `--` comment *inside a
property list*. The comment then swallows the closing comma and everything after
it on the line, and the next four lines parse as garbage:

```mdl
actionbutton actionButton2 (
  Caption: 'View your feedback',
  Action: -- open_link with a dynamic address (…) — MDL cannot author this; the button is left as-is,
  ButtonStyle: Primary,          <-- line 27:25 extraneous input ':'
  Class: 'd-block center-block'
)
```

The prose is the right instinct — it is honest about a limit. It just has to be
on its own line, or the whole statement is lost. Note that the pages affected
are all stock marketplace-module pages authored in Studio Pro, which is the
"read an app you did not write" case this command exists for. Every page I
authored *from* MDL describes back parseably.

### B. `textTemplate` properties are dropped, and `exec` then deletes them

Confirmed on two widgets, in both directions — the value is in the `.mpr`, and
`describe` does not emit it:

| widget | property | type | in `.mxunit`? | in `describe`? |
|---|---|---|---|---|
| fieldset | `legend: 'Board settings'` | textTemplate | yes | **no** |
| piechart | `seriesName: 'Digits'` | textTemplate | yes | **no** |

Every `boolean`, `enumeration`, `integer`, `datasource` and `attribute` property
on the same two widgets survives. Because the emitted statement is
`create or modify page …`, feeding it back is destructive, not merely lossy:

```
exec fieldset-with-legend.mdl     →  grep 'Board settings' mprcontents  →  1 hit
describe … > rt.mdl ; exec rt.mdl →  grep 'Board settings' mprcontents  →  0 hits
```

### C. `fieldset` loses its entire body

Same shape, larger blast radius. A fieldset containing a `template` slot with a
`dynamictext` describes as a bare widget:

```mdl
-- written, exec'd, and present in the .mxunit:
fieldset fs1 (legend: 'Board settings') {
  template slot1 { dynamictext dt1 (content: 'hello') }
}

-- what DESCRIBE PAGE returns:
fieldset fs1
```

Round-tripping that removes both the legend and the `dynamictext` from the
model. It reproduces on a clean copy of the project, and it is not the
textTemplate bug cascading — adding a `Class` so the widget has a surviving
scalar property still loses the body.

**This is narrow, and worth saying so precisely.** Of five container-bearing
widgets tested, only `fieldset` does it:

| widget | body kind | round-trips? |
|---|---|---|
| gallery (`content`) | child slot | yes — the Sudoku board survives intact |
| piechart (`playground`) | child slot | yes |
| treenode (`children`, `headercontent`) | child slot | yes |
| accordion (`groups`) | object list | yes |
| **fieldset (`content`)** | child slot | **no — body dropped** |

So `0e9232567` ("reconstruct a pluggable widget's containers instead of dropping
them") did land; fieldset is a remaining hole in it rather than the general case.

### Why this one matters more than its size suggests

Findings #45 and #24 are the same shape: an operation that looks idempotent and
is not. Here the trap is worse, because the *symptom of success* is what invites
the second step. `check` on the describe output of a fieldset page reports
`Check passed!`, `exec` reports `Replaced page …`, and the content is gone. There
is nothing in either output to notice.

**Suggested fix:** a round-trip property test — for every page in a fixture
project, `describe`, `exec` into a scratch copy, `describe` again, and assert the
two describes are equal *and* that the page's widget count did not change. The
first assertion catches A; the second catches B and C, which an
equal-describes-in-and-out test would miss entirely, since describe is blind to
what it dropped.

### Retested on `main` at `0a821cf` — B and C fixed, A unchanged, and the guard above turned out to be necessary

**B is closed.** A `textTemplate` now survives, and the round-trip is provably
lossless rather than merely plausible — mxcli says so itself:

```
describe TST_Pie > rt.mdl ; exec rt.mdl   →  Unchanged page Sudoku.TST_Pie
describe TST_Pie | grep seriesName        →  seriesName: 'Digits'
```

`95c1841f`/`839e6c28` (#575) did it, and "Unchanged page" is a genuinely useful
outcome to report — it distinguishes a lossless round-trip from one that merely
did not crash.

**C is no longer destructive, but the round-trip still fails.** The fieldset's
body and legend both come back now:

```mdl
fieldset fs1 (legend: 'Board settings') {
  content content1 { dynamictext dt1 (Content: 'hello') }
}
```

Feeding that back is refused rather than silently applied:

```
✗ page Sudoku.TST_RT: `content` is not a container of `fieldset` —
  it declares: template   [MDL-WIDGET26]
Refusing to execute: 1 error(s) above. Nothing was written.
```

The describer emits the container under its **schema key** (`content`, from
`4236a62b`/`938b389b`) and the validator still wants the **MDL keyword**
(`template`). Same family as #53 — two readers of one `.mpk` disagreeing — moved
from properties to container names. What matters is the change in failure mode:
silent deletion became a refusal with the right word in it. The remaining fix is
to make one of the two spellings canonical, or accept both.

**A is unchanged.** Same five pages, same two causes — a nameless `statictext`,
and an explanatory `--` comment in property-value position.

**And the suggested guard above earned its keep.** Running the sweep on the whole
project found the equal-describes test passing while the model broke, exactly as
predicted: 15 of 20 pages write back, all 15 re-describe **byte-identically**,
and `mx check` goes from 0 errors to 5. That is #59.

### Retested on `main` at `2a723ec7` — A is fixed, and at the source

Both causes are gone, and neither was papered over.

**The nameless `statictext`** is now a named `label`, because the widget it was
standing in for can be authored: `c7ffc0fe` *"author Studio Pro's Label widget;
describe emits it named"*.

```mdl
statictext (Content: 'Mendix AppCloud users are provisioned by …')   -- 0a821cf, unparseable
label label4 (…)                                                     -- 2a723ec7
```

**The explanatory comment in value position** is gone because the limitation it
was explaining is gone. `95eb07ea` *"author open_link with a dynamic address
($currentObject/Attr)"* means there is nothing left to apologise for:

```mdl
Action: -- open_link with a dynamic address (…) — MDL cannot author this, …   -- 0a821cf
Action: open_link $currentObject/URL,                                          -- 2a723ec7
```

`f38696f4` *"keep comment entries in a widget property list parseable"* covers
the general case for comments that do still need emitting.

That is the better of the two available fixes in both cases: the round-trip works
because the describer can now say what the model holds, not because the
unsayable part was made to parse.

**Result:** 0 of 20 pages emit unparseable MDL, against 5. With #59 fixed too,
19 of 20 round-trip to `mx check` 0 errors; the twentieth is #61.

**C is unchanged in kind** — describe still emits the fieldset container as
`content` and the validator still wants `template` (MDL-WIDGET26), so the
round-trip is refused rather than silently destructive.

### C is closed on `main` at `7196b88bf`

`9e51dd33f "describe child slots with the definition's keyword
(mendixlabs/mxcli#1400)"` settles which of the two spellings is canonical:
describe now emits the **MDL keyword** the widget definition declares, which is
what the validator has always wanted.

```mdl
fieldset fs1 (legend: 'Board settings') {
  template {                       -- was `content`, which MDL-WIDGET26 refused
    dynamictext dt1 (Content: 'hello')
  }
}
```

Round-tripped: `check` passes, `exec` reports **`Unchanged page`**, and the body
survives. So #54 is closed on all three counts — A at `0a821cf`, B at `0a821cf`,
C here — and the fieldset case that opened this entry is now lossless.

### A new, smaller thing in its place: the loss warning is a false positive here

The same describe output ends with an explicit warning, which is the right
instinct and much better than the silent drop this entry started with:

```
      -- NOT SHOWN: content — this widget stores content DESCRIBE cannot yet
      -- reproduce. Re-running this script would DROP it. Inspect the widget with
      -- `mxcli widget describe <name>` and re-add the block by hand.
```

But for `fieldset` it is wrong: `content` is not a second slot. `DESCRIBE WIDGET
fieldset` reports **one** body container — *"template · child slot · -> content"*
— so `content` is the schema key of the very slot describe just emitted as
`template`. Nothing is missing, and the round-trip proves it: `Unchanged page`,
body intact.

The cost is an author hand-editing a block that is already correct, or not
trusting a round-trip that is in fact lossless. **Suggested fix:** suppress the
warning when the unreproduced schema key is the one already emitted under its
MDL keyword — the mapping is in the same definition the fix now reads for the
keyword.

> **FIXED on `main` at `020f4572b`** by `43f3a3759 "no false NOT SHOWN note on a
> reproduced content slot"`, and it took the suggested fix: slots are now matched
> on the stored `PropertyKey` rather than the emitted keyword. The describe output
> is clean and the round-trip still reports `Unchanged`.
>
> **Checked that it was fixed rather than switched off** — the lesson #684 taught.
> The diff narrows the comparison (`doneKeys[cs.PropertyKey]`) instead of dropping
> the note, and adds a regression test for the reproduced-slot case, so a genuine
> unreproduced container is still reported.

---

## 55. `check --references` rejects `create entity if not exists` — the idempotency form mxcli's own error message recommends

> **FIXED on `main` at `0dd7f51a0`.** `01-domain-model.mdl` now checks clean —
> `create entity if not exists` and `create association if not exists` are both
> honoured. `02-domain-refinements.mdl` still reports four, but those are
> correct: that file uses bare `create persistent entity` / `create association`,
> so it is finding #10 rather than this one.

**New. Blocks a CI gate on this project.** `01-domain-model.mdl` was rewritten
to be re-runnable (see the header comment in that file, and #24 for why
`create or modify` is wrong for these entities). `exec` handles it exactly as
intended:

```
Entity Sudoku.Game already exists — skipped
Entity Sudoku.Cell already exists — skipped
Association Sudoku.Cell_Game already exists — skipped
```

`check --references` on the same file against the same project fails it:

```
Reference errors:
  statement 5: entity already exists in project: Sudoku.Game — to add or change
    a member use 'alter entity Sudoku.Game add attribute ...' …
  statement 6: entity already exists in project: Sudoku.Cell — …
✗ 2 reference error(s) found
```

The `if not exists` qualifier is ignored. `02-domain-refinements.mdl` fails the
same way on `Sudoku.Move`. Nine of the eleven `mdlsource/` scripts pass; the two
that fail are the two that were deliberately made idempotent.

Note the direction: the association on the very next line uses
`create association if not exists` and is *not* flagged, so this is specific to
`create entity if not exists`.

Present on both builds tested (`41c55d09` and `64055caaf`) — not a regression,
but newly visible here because the domain model only started using the form
recently. It is the mirror of #49: there `exec` refused what `describe` produced;
here `check` refuses what `exec` accepts. Either way the two halves of the tool
disagree, and the half that runs first is the one that is wrong.

**Workaround:** none that keeps both properties. Dropping `if not exists` makes
`check` pass and `exec` fail on the second run; keeping it makes `exec` right and
`check` unusable as a gate. Currently the file is kept correct and `check` is
run per-file with the two known failures noted.

**Suggested fix:** teach the reference checker the `if not exists` qualifier —
an existing target is the expected case for that form, not an error.

Still open at `d9c11cdd8`, along with #54 — neither is touched by PR 396's
current commits, and both were filed after the head it was last verified at.
**Closed at `0dd7f51a0`:** the qualifier is honoured, and the nine remaining
`mdlsource/` scripts plus `01` all check clean.

---

## 56. The widget nodes mxcli writes are incomplete: seven widget types build to CE0463

> **Effectively resolved on `main` at `5ccbd480`**, by a tool rather than by
> changing the writer: `mxcli fix widgets` clears CE0463 while preserving MPR v2
> storage. Retest at the end.

**New, and it is what is left of #53 once that entry's own defect was fixed.**
`check` now accepts every property `DESCRIBE WIDGET` emits, and `exec` writes 42
of 43 examples. But mxcli persists only the properties it has a write path for —
`MDL-WIDGET06` says so honestly, *"recognized but not yet persisted by mxcli"* —
and for seven widget types the node that reaches the `.mpr` is incomplete enough
that mxbuild rejects the project.

Found on `main` (`41c55d09`) + PR 396 at `d9c11cdd8`, Mendix 11.13.0.

`mx check` over a project carrying all 42 written examples:

| code | count | what it is |
|---|---|---|
| CE0642 "property is required" | 18 | **inherent** — the example omits what needs a name from your project, and says so |
| **CE0463 "definition of this widget has changed"** | **8** | **the defect** |
| CE0488 gallery has no entity | 1 | inherent — needs a data source |
| CE6089 Feedback is native-only | 1 | my harness, a native widget on a web page |

The eight CE0463s are seven distinct widgets — Accessibility helper, Barcode
Scanner, Combo box, Data grid 2 (twice, since the `datagrid` and `datagrid2`
keywords both produce it), Feedback, Maps, Pop-up menu.

### The minimal case rules out anything I wrote

This is not the example being ambitious. A barcode scanner with nothing but a
valid data source, on which `check` reports no error and **no warning at all**:

```mdl
dataview dv1 (DataSource: MICROFLOW Sudoku.ACT_NewEasy) {
  barcodescanner widget1 (Attribute: Message)
}
```

```
mxcli check   →  Check passed!
mxcli exec    →  Created page Sudoku.TSTW_bs2
mx check      →  [error] [CE0463] "The definition of this widget has changed.
                 Update this widget by right-clicking it and selecting
                 'Update widget'…" at Barcode Scanner 'widget1'
```

So it is the widget node itself, not the properties the author chose. The
BarcodeScanner `.mpk` declares thirteen properties; mxcli writes the one it has a
mapping for.

### Why this is worth its own entry rather than a footnote on #56's warning

`MDL-WIDGET06`'s wording is the right instinct and undersells the consequence.
*"A non-default value will be dropped; set it in Studio Pro if needed"* describes
losing a value you chose. What actually happens for these seven is that the
project does not build, whether or not you set any of those properties — the
"if needed" is not optional, and the repair is not a value but a Studio Pro
**Update widget** on a widget you never opened.

Also note the direction of travel, which is good: at `64055caaf` a barcode
scanner could not be written at all, so this was the *second* horn of a
catch-22. Now only one horn is left, and it is a build error with a named remedy
rather than a refusal with none.

### The fix

Persist the full property set from the `.mpk` when writing a pluggable widget,
defaulting anything the author did not name — which is what Studio Pro's "Update
widget" does, and is now possible because `668ad9ae3` already made the `.mpk`
the source of truth for reading them. Until then, `MDL-WIDGET06` would be more
useful as an error on the widgets where the omission is not survivable, since
`mxcli check` currently passes a page that cannot be built.

**Suggested guard:** the sweep behind this entry is cheap and reusable — exec
every `DESCRIBE WIDGET` example into a scratch project and run `mx check`. The
inherent CE0642/CE0488 cases are stable and can be allow-listed by code; any
CE0463 is a real regression.

### Retested on `main` at `0dd7f51a0` — narrower by one, still open

Re-ran the whole sweep. 43 widgets, 43 examples, 42 written, `mx check` over all
of them:

| | `+396 @ d9c11cdd8` | `main @ 0dd7f51a0` |
|---|---|---|
| CE0463 — the defect | 8, on 7 widget types | **7, on 6** |
| CE0642 — inherent | 18 | 19 |
| `MDL-WIDGET06` warnings | 40 | **35** |

Combo box moved out of the defect column and into the inherent one: its error is
now `CE0642 "Property 'Entity' is required"`, which a generic example cannot
satisfy — it has no project association to name. Five more properties are
persisted than before, which is what the `MDL-WIDGET06` drop measures.

The minimal case is unchanged, and still the cleanest statement of the defect:

```
barcodescanner widget1 (Attribute: Message)   -- inside a microflow-sourced dataview

mxcli check   →  Check passed!   (no error, no warning)
mx check      →  [error] [CE0463] … at Barcode Scanner 'widget1'
```

Six types remain: Accessibility helper, Barcode Scanner, Data grid 2, Feedback,
Maps, Pop-up menu.

### Retested on `main` at `0a821cf` — narrower again, and the flagship repro is clean

| | `main @ 0dd7f51a0` | `main @ 0a821cf` |
|---|---|---|
| CE0463 — the defect | 7, on 6 widget types | **6, on 5** |
| CE0642 — inherent | 19 | 20 |
| `MDL-WIDGET06` warnings | 35 | 35 |

Barcode Scanner is out, and it was the case this entry led with. The minimal
repro — a barcode scanner with nothing but a valid data source, which passed
`check` and then failed the build — now goes all the way through:

```
mxcli check   →  Check passed!
mxcli exec    →  Created page Sudoku.TSTW_bs2
mx check      →  The app contains: 0 errors.
```

Five types remain: Accessibility helper, Data grid 2, Feedback, Maps, Pop-up
menu.

### Narrowed again on `main` at `4c0e494e8` — four types

| | `0dd7f51a0` | `0a821cf` | `4c0e494e8` |
|---|---|---|---|
| CE0463 — the defect | 7, on 6 types | 6, on 5 | **4, on 4** |
| CE0488 — inherent (no entity to name) | 1 | 1 | 3 |

**Data grid 2** moved out of the defect column: its two errors are now
`CE0488 "No entity configured for the data source"`, the same inherent class as
Gallery — a generic example has no project entity to put there. Four remain:
Accessibility helper, Feedback, Maps, Pop-up menu.

(`mxcli fix widgets` still clears the CE0463s entirely; this is the count without
it.)

### Retested on `main` at `5ccbd480` — resolved, by a new tool rather than by the writer

The five remaining types are unchanged if you only run `exec` — still 6 CE0463.
What changed is that there is now a command that clears them, and it is the thing
this entry said the repair was:

> *the repair is not a value but a Studio Pro **Update widget** on a widget you
> never opened.*

`mxcli fix widgets` runs Mendix's own `mx update-widgets` and then puts the
project's storage format back, which is the part that makes it usable:

```console
$ mx check                    →  6 CE0463   (28 errors total)
$ mxcli fix widgets -p Sudoku.mpr
Updated widget definitions: 32 unit(s) changed.
  Storage: 478 .mxunit file(s), unchanged from 478 before (MPR v2 preserved).
$ mx check                    →  0 CE0463
```

The storage claim is the load-bearing one and it holds: 478 `.mxunit` files
before and after, index still 81,920 bytes. `mx update-widgets` on its own
collapses MPR v2 into the single-file v1 format — the command's own help reports
1,866 units becoming 0 and a 69 KB index becoming 39 MB on 11.12.1 — which is why
running the Mendix tool directly was never an option for a project kept in v2.

**What the six errors turned into, which is the honest part.** Total errors went
*up*, 28 → 39, because resyncing gives the widget node its full property set and
the required ones a generic example cannot fill then become visible:

```
before:  CE0463 "The definition of this widget has changed"  × 6
after:   CE0642 "Widgets container 'Content' of accessibility helper is required"
         CE0642 "Widgets container 'The area to open or close the menu.' of pop-up menu"
         CE0488 …
```

That is a straight improvement even though the count rose: one opaque staleness
error per widget became specific, actionable ones, all in the CE0642/CE0488
class this document has called inherent from the start — a generic example has no
project content to put in a required container.

**A caveat before anyone runs it here.** On the *pristine* project, which is
already `mx check` 0 errors, `fix widgets` still rewrites **26 units**. It stays
at 0 errors and 44/44 tests afterwards, and the `.mxunit` file set is unchanged,
so the churn is harmless — but it is churn, and there is no reason to take it on
a project with no CE0463. `fix design-properties` is correctly a 0-unit no-op
here.

---

## 57. A new constraint checker does not follow generalization for associations

> **FIXED on `main` at `254c85068`** by `bdb8fabd1` *"resolve constraint
> associations through the generalization chain"* — one day after it was
> reported, and it is the smaller of the two fixes this entry suggested. The
> rule still catches what it was built for; see the retest at the end.

**New, and a regression** — this rule did not exist at `d9c11cdd8`. `main` at
`0dd7f51a0` added a check that a data-source constraint only names members the
entity actually has, and it is a genuinely useful rule: it catches a bogus
association that every previous build let through. But it resolves members on the
entity alone, so **every inherited association is a false positive**.

The stock `Administration.Account_Overview` page is enough to show it — a page
shipped in the Administration module, in a project `mx check` reports zero errors
on:

```
✗ page Administration.Account_Overview: datagrid "dataGrid21": the constraint on
  Administration.Account names "System.UserRoles", which is neither an attribute
  nor an association of it — mxbuild reports this as CE1613 "The selected
  association 'System.UserRoles' no longer exists"
```

`Administration.Account extends System.User`, and `System.UserRoles` is declared
`from System.User`. So it *is* an association of it, by inheritance. And mxbuild
does not report CE1613 — the message names a build error that does not happen.

### Minimal repro, and the control that settles it

```mdl
datagrid dg1 (
  DataSource: DATABASE Administration.Account
              where [not(System.UserRoles/System.UserRole)]
) { column Name (Attribute: Name, Caption: 'Name') }
```

```
mxcli 0dd7f51a0  check   →  ✗ 1 reference error(s) found
mxcli d9c11cdd8  check   →  Check passed!
mxcli 0dd7f51a0  exec    →  Created page Sudoku.TST_Inh
mx check                 →  The app contains: 0 errors.
```

The build is the arbiter, and the build is clean.

### It is specifically associations, and specifically inherited ones

Four constraints on `Administration.Account`, same build:

| constraint | verdict | correct? |
|---|---|---|
| `Name != empty` — inherited **attribute** | passes | yes |
| `System.UserRoles/System.UserRole/Name != empty` — inherited **association** | rejected | **no** |
| `not(System.UserRoles/System.UserRole)` — inherited **association** | rejected | **no** |
| `Sudoku.Cell_Game/Sudoku.Game/Status = 'Solved'` — not on this entity at all | rejected | yes |

And on `Sudoku.Cell`, whose `Cell_Game` is its own rather than inherited, the
same shape passes. So the resolver already walks the generalization chain for
attributes; associations were left out of that walk.

### Why it matters more than one page

The false positive lands on a marketplace module almost every Mendix app has, so
the cost is not one project's one page — it is that `check` stops being usable as
a gate for anyone whose entities inherit, which is the normal case for anything
extending `System.User`, `System.Image` or `System.FileDocument`.

**Suggested fix:** resolve constraint members through the generalization chain,
the way attribute resolution already does. **Suggested guard:** a fixture entity
with a generalization and a constraint on an inherited association — the rule's
own test project may well have only flat entities.

Worth saying plainly: the rule is a good addition. It caught
`Sudoku.Cell_Game/…` on an Account, which every earlier build passed. This entry
is about the hole, not the idea.

### The change that caused it, bisected

`3aa2ee0e4` *"feat(check): resolve member names inside widgets — XPath steps and
template params"* (2026-09-05, for upstream mendixlabs/mxcli#1049). Established
by building the commit and its parent, not by reading:

```
1ebebc3ef (parent)   check inh.mdl  →  Check passed!
3aa2ee0e4            check inh.mdl  →  ✗ 1 reference error(s) found
0dd7f51a0 (main)     check inh.mdl  →  ✗ 1 reference error(s) found
```

### And the cause is a contract inverted by a second caller

The lookup the new rule leans on is `associationTargetFrom`, added one commit
earlier in `1ebebc3ef`. It matches the start entity against the association's two
ends by **exact equality**:

```go
switch fromEntityQN {
case from: return to, to != ""
case to:   return from, from != ""
}
return "", false
```

`System.UserRoles` runs `System.User` → `System.UserRole`; `Administration.Account`
is neither, so it returns `false`. That behaviour is deliberate, and the function
says so in its own doc comment:

> *A start entity that matches neither end returns false rather than guessing.
> That happens when the starting variable is a SPECIALISATION of the end, which
> this deliberately does not chase: the cost of being wrong is a false error on a
> working script, and the cost of being silent is one unchecked member.*

That reasoning is sound **for the caller it was written for**. In
`resolveMemberOnEntity`, `false` means *could not establish* and the result is
silence. `3aa2ee0e4` then called the same helper from `noteQualified`, where
`false` means *report an error*. The precise case the comment says it declines to
chase is now the case that produces a finding — the helper's stated trade is
inverted by the new call site, and the "cost of being wrong" it was protecting
against is exactly what ships.

The near-miss is instructive. `noteQualified` **does** carry a three-valued
guard, with a comment naming the right principle:

```go
// This is the same three-valued discipline the bare-member path gets from
// resolveMemberOnEntity: could-not-establish is silence, not a finding.
if cur == "" || !v.model.IsEntity(cur) { return }
```

But it tests whether the *base entity* is known, and `Administration.Account` is
known. The discipline was applied to the wrong axis: unknown-entity is handled,
unchased-generalization is not.

That is also the whole explanation of why inherited attributes are fine and
inherited associations are not. `resolveMemberOnEntity` loops on
`entity.GeneralizationRef` until it runs out of parents;
`associationTargetFrom` does one flat comparison against two names.

**So the fix is a choice between two honest options,** and the second is smaller:
either chase the generalization chain in `associationTargetFrom` (and check
whether `resolveMemberOnEntity`'s callers want the same), or have
`noteQualified` distinguish *no such association anywhere* from *association
exists but this entity is not literally an end of it*, and report only the first.

**The generalisable lesson:** a helper whose documented contract is "returns
false when it cannot establish the answer" is safe only while every caller treats
false as silence. The moment one caller treats it as evidence, the comment
promising restraint becomes the specification of a false positive. Reusing it was
right; what was missing is that a boolean cannot carry "no" and "don't know"
to two callers that need to tell them apart.

### Retested on `main` at `254c85068` — fixed, and the rule still bites

`bdb8fabd1` took the first of the two options: the chain is chased. The control
that matters is the last two rows — a fix that simply stopped reporting would
also clear the first three:

| constraint on `Administration.Account` | `0dd7f51a0` | `254c85068` | correct? |
|---|---|---|---|
| `Name != empty` — inherited attribute | passes | passes | yes |
| `System.UserRoles/System.UserRole/Name != empty` — inherited assoc | **rejected** | passes | now yes |
| `not(System.UserRoles/System.UserRole)` — inherited assoc | **rejected** | passes | now yes |
| `Sudoku.Cell_Game/Sudoku.Game/Status = 'Solved'` — not on this entity | rejected | **rejected** | yes |
| `System.UserRoles/System.NoSuchThing != empty` — bogus hop *after* a valid inherited one | — | **rejected** | yes |

The fifth row was added for this retest and is the stronger control: the walk
follows the inherited association through to `System.UserRole` and then still
catches a bad step on the far side, so the generalization chase did not turn into
"give up after the first hop". The stock `Administration.Account_Overview` page
describes and checks clean again, and the page sweep is back to the five failures
of #54 with nothing extra.

---

## 58. `check` now parses a `.test.mdl`, then rejects the module it generated itself

> **FIXED on `main` at `28a3b1bf6`** by `db8ab0ad6` *"a test file's references
> resolve the runner's MxTest module (#677)"*, with `f949968ba` declaring it under
> `--references`. Reported as
> [ako/mxcli#677](https://github.com/ako/mxcli/issues/677); open across six builds
> before that. Retest at the end.

**New, and it fails a CI gate.** `64b192a00` *"parse a .test.mdl file as the
microflow bodies it is"* fixes a real gap — on `0dd7f51a0`, `mxcli check
sudoku.test.mdl` was a wall of parse errors, because the file is a set of
microflow bodies rather than statements and nothing taught the parser that:

```
0dd7f51a0:  line 514:54 extraneous input '=' expecting the start of a statement
            line 514:62 extraneous input '.' expecting …          (and more)
```

It parses now. But the reference pass then reports, once per test:

```
254c85068:  Reference errors:
              statement 1: module not found: MxTest
              …
              statement 44: module not found: MxTest
            ✗ 44 reference error(s) found        (exit 1)
```

44 errors for 44 tests, and **the word `MxTest` appears zero times in the source
file** — `grep -c MxTest sudoku.test.mdl` → 0. So `check` synthesizes each test
into a microflow in a generated `MxTest` module, hands the result to a reference
pass that does not know that module is about to be created, and fails the file on
it. The same shape as #46, #51 and #53: one tool, two paths over the same thing,
and only one of them knows what the other did.

`MxTest` is real and is the runner's, not an invention of mine — a test run
leaves `deployment/run/bin/mxtest/actions/RegisterTestEndpoint.class` behind (in
gitignored build output, harmlessly).

### The runner is fine — it is only `check` that disagrees

Same file, same build:

```
mxcli test sudoku.test.mdl -p "$PWD/Sudoku.mpr" --local --require-assertions
  →  Total: 44  Passed: 44  Failed: 0   All tests passed.
```

So this is not a broken test file. It is `check` refusing a file that runs.

**Impact here:** `mxcli check` over the repo cannot include `sudoku.test.mdl`
without failing, which is exactly the file a test-focused gate most wants to
check. Before `64b192a00` it failed too, on parse errors, so this is not a
regression — it is a fix that moved the failure one stage later without clearing
it.

**Suggested fix:** the reference pass already skips references to objects created
within the same script ("Note: References to objects created within the script
are skipped" is printed on every run). The generated `MxTest` module belongs in
that same set — it *is* created by the script the checker just built.

**Suggested guard:** run `check` over the project's own `.test.mdl` in CI and
require exit 0. A fixture would not have caught this one, because the defect only
appears when the generated module is the thing being resolved.

### Worth recording on the credit side

`d3418fa4a` *"say what mxbuild rejected, and leave nothing behind"* verifies, and
closes the loop on #47 from the other end. After a full 44-test run against a
scratch copy:

```
cmp Sudoku.mpr <pristine copy>   →  IDENTICAL
SHOW MODULES | grep -c MxTest    →  0
```

The `.mpr` is byte-identical and the generated module is gone from the model. The
only residue is three `.class` files under the gitignored `deployment/` tree.

### And a new rule that earns its place

`e31b0eadf` adds `MDL-RETRIEVE01`, and it was worth canary-testing in both
directions rather than assuming:

```mdl
retrieve $cells from $Game/Sudoku.Cell_Game limit 1;
$n = count($cells);
```

```
0dd7f51a0:  Check passed!          <- the defect shipped
254c85068:  ✗ $cells was retrieved with LIMIT 1, which binds a single object
              rather than a one-element list, so COUNT() cannot take it —
              mxbuild rejects this with CE0097 "The selected 'cells' variable
              must be of type List."  [MDL-RETRIEVE01]
            → Drop the LIMIT to retrieve a list and keep COUNT(), or keep
              LIMIT 1 and use $cells as the object it already is.
```

And the same retrieve used as a single object passes, so the rule reads the
*use*, not the `limit`. Message, code and remedy are all there. Nothing in this
project trips it.

### Still open at `0a821cf`

Unchanged: 44 errors for 44 tests, exit 1, and `MxTest` still appears zero times
in the source. `02053281 "diagnose a test file on the text the parser was given"`
improved the diagnosis side; the generated module is still not in the set the
reference pass treats as created-by-this-script.

### Fixed at `28a3b1bf6`

The fix is the one this entry asked for: the generated module joined the set the
reference pass knows about.

```console
$ mxcli check sudoku.test.mdl -p Sudoku.mpr --references
✓ Expression types OK, no unstated member drops, no flow change exec would refuse,
  no used flow left without access

Check passed!
$ echo $?
0
```

44 errors → 0, exit 1 → 0, and the runner still passes 44/44 on the same file. So
`mxcli check` over this repo can now include the file a test-focused gate most
wants to check — which was the whole impact of the entry.

---

## 59. `DESCRIBE PAGE` drops the module qualifier on an inherited association, and `exec` then writes a dangling reference

> **FIXED on `main` at `2a723ec7`** by `618c6004` *"qualify inherited associations
> with their declaring module (#662)"*. Reported as
> [ako/mxcli#662](https://github.com/ako/mxcli/issues/662); the second loss this
> entry flagged as "probably separate" was split out as #664 and fixed too
> (`ccbfa268`). Retest at the end.

**New, and the most damaging round-trip defect in this document so far**, because
every stage before the build says it is fine.

Found on `main` at `0a821cf`, Mendix 11.13.0.

### One stock page, one cycle, three build errors

`Administration.Account_New` ships with the Administration module. The project is
**0 errors** pristine.

```
mxcli -c "DESCRIBE PAGE Administration.Account_New" > an.mdl
mxcli check an.mdl --references   →  Check passed
mxcli exec  an.mdl                →  Replaced page Administration.Account_New
mx check                          →  The app contains: 3 errors.

[CE1613] "The selected association 'Administration.UserRoles' no longer exists."     at Combo box 'comboBox1'
[CE1613] "The selected association 'Administration.User_Language' no longer exists." at Combo box 'comboBox3'
[CE1613] "The selected association 'Administration.User_TimeZone' no longer exists." at Combo box 'comboBox2'
```

Over all 20 pages the project goes from **0 errors to 5**.

### The cause is one missing qualifier

`Administration.Account extends System.User`, and the three associations are
declared on `System.User`. `DESCRIBE PAGE` emits the binding **unqualified**:

```mdl
combobox comboBox1 (Label: 'User role(s)', Attribute: UserRoles, …)
```

`exec` then resolves the bare name in the page's own module and writes
`Administration.UserRoles`, which does not exist. Confirmed by repair rather than
by reading — qualifying the three by hand in the same describe output:

```
Attribute: System.UserRoles / System.User_Language / System.User_TimeZone
  →  exec  →  mx check: 3 × CE1613 gone
```

So the qualified form is legal MDL and produces a correct model. The loss is in
the describer.

### Four stages, and only the last one notices

| stage | verdict |
|---|---|
| `DESCRIBE PAGE` | emits `Attribute: UserRoles` |
| `check --references` | **Check passed** — a bare name looks like a plain attribute |
| `exec` | **Replaced page** — resolves it in the wrong module, writes it |
| `mx check` | CE1613 |

And the obvious regression test does not see it either. describe → exec →
describe is **byte-identical on all 15 pages that write back**, because describe
re-emits the same unqualified name it wrote. This is precisely the blind spot
#54's suggested guard warned about, now demonstrated rather than predicted: an
equal-describes test passes while the model breaks.

### A second, smaller loss on the same page

Once the CE1613s are repaired, one error remains:

```
[CE0642] "Property 'Caption' is required." at Combo box 'comboBox2'
```

The pristine page satisfies CE0642, so the caption exists and describe drops it —
`comboBox1` and `comboBox3` come back with `CaptionAttribute:` and `comboBox2`
comes back with none. Distinct defect, normally masked because CE1613 fires
first.

### Why it matters

This is the same generalization blind spot as #57, moved from the checker to the
writer. #57 was a false error on a working model — noisy but safe. This is a
silent corruption of a working model, and the corruption is in a marketplace
module every Mendix app has.

**Suggested fix:** emit the declaring module's qualifier whenever a binding
resolves through the generalization chain rather than on the entity itself. The
resolver that #57's fix (`bdb8fabd1`) taught to walk the chain already knows
which module that is.

**Suggested guard:** the round-trip test from #54, with `mx check` as the
assertion instead of a describe comparison. Describe-equality cannot catch this
class and never will.

### Retested on `main` at `2a723ec7` — fixed, and the whole path with it

`618c6004` emits the declaring module's qualifier, which is the fix this entry
suggested:

```console
$ mxcli -c "DESCRIBE PAGE Administration.Account_New" | grep Attribute:.*User
              Attribute: System.UserRoles,
              Attribute: System.User_Language,
              Attribute: System.User_TimeZone,

$ mxcli exec an.mdl -p Sudoku.mpr  &&  mx check Sudoku.mpr
Replaced page Administration.Account_New
The app contains: 0 errors.
```

Zero, not one: the `CE0642` caption loss this entry flagged as "probably
separate" was split out as #664 and fixed alongside by `ccbfa268` *"keep a
ComboBox's expression caption"*. Splitting it was the right call — it was a
different mechanism with the same symptom.

Measured the way the entry asked for, on `mx check` rather than on a describe
comparison: replaying **19 of 20 pages** now leaves the project at **0 errors**,
against 5 on `0a821cf`. The twentieth is #61.

---

## 60. `DESCRIBE WIDGET` calls an installed widget "unknown", and both remedies it suggests fail

> **FIXED on `main` at `2a723ec7`** by `3baa7097` *"DESCRIBE WIDGET and widget
> list see installed widgets without widget init (#663)"*, with `ad3cc3c6` doing
> the same for the LSP. Reported as
> [ako/mxcli#663](https://github.com/ako/mxcli/issues/663). Retest at the end.

**New.** On a freshly cloned project, 32 of the 43 widgets sitting in
`Sudoku/widgets/*.mpk` are not describable:

```
mxcli -p Sudoku.mpr -c "DESCRIBE WIDGET fieldset"
Error: unknown widget "fieldset" — use an MDL keyword (barcodescanner, combobox,
datagrid, datagrid2, datefilter, dropdownfilter, dropdownsort, gallery, image,
numberfilter, textfilter) or a full widget id (com.mendix.widget…).
Run `mxcli widget list` to see all
```

`com.mendix.widget.web.fieldset.Fieldset` is installed — the `.mpk` is right
there, and `SHOW WIDGETS` lists 46 pluggable instances already on pages. The
keyword list has 11 entries, and `widget list` reports "Total: 9 definitions".

### Both suggested remedies fail

- **"use an MDL keyword"** — `fieldset` *is* the MDL keyword; page authoring
  accepts it, and `DESCRIBE PAGE` emits it.
- **"or a full widget id"** — does not parse:

```
mxcli -c "DESCRIBE WIDGET com.mendix.widget.web.fieldset.Fieldset"
Parse error: line 1:47 extraneous input '.' expecting the start of a statement
```

### The actual remedy, which nothing mentions

```
mxcli widget init -p Sudoku.mpr
  →  Generated 42 widget docs …
DESCRIBE WIDGET zzz  →  keyword list now has 44 entries
DESCRIBE WIDGET fieldset  →  Widget: Fieldset (fieldset), ID: com…Fieldset
```

`widget init` writes 33 definitions into `Sudoku/.mxcli/widgets/`, which is
**gitignored**. So a clone, a fresh CI container or a new dev machine starts in
the degraded state, and the error message points away from the one command that
fixes it.

### Not a regression — and the check that established that is the point

The keyword list is 11 on `254c85068` too, with `.mxcli/` absent. My earlier
sweeps read 43 because a previous session had run `widget init` in a
long-lived container. Measured against both binaries on the same cold project
rather than inferred:

```
mxcli-254c85068   keywords=11   fieldset-unknown=1
mxcli-0a821cf     keywords=11   fieldset-unknown=1
```

**Suggested fix:** discover the project's `.mpk` widgets on demand, or have the
error say *"run `mxcli widget init` first"* — it is the one remedy that works and
the only one not offered. **Suggested guard:** the widget sweep must delete
`.mxcli/` before it runs, or it measures the cache rather than the build.

### Retested on `main` at `2a723ec7` — fixed, on the harder of the two options

`3baa7097` took the discover-on-demand route rather than the cheap one. On a
project with `.mxcli/` **deleted**, which is the state the entry is about:

```console
$ mxcli -p Sudoku.mpr -c "DESCRIBE WIDGET fieldset"
Widget: Fieldset (fieldset)
  ID:      com.mendix.widget.web.fieldset.Fieldset
  Source:  project .mpk

$ mxcli widget list -p Sudoku.mpr | tail -1
Total: 42 definitions          (was 9)
```

The error message is rewritten too, and is now true where the old one was not —
*"no widget by that name is installed in this project's widgets/"*, followed by
all 43 keywords.

One correction to my own report while I am here. I wrote that the "full widget
id" remedy *"does not parse"*. It parses fine — it needs **quoting**, and I had
not quoted it. The new message says so explicitly, and it works:

```console
$ mxcli -c "DESCRIBE WIDGET 'com.mendix.widget.web.fieldset.Fieldset'"
Widget: Fieldset (fieldset)
```

So one of the two remedies in the old message was real and I mis-reported it as
broken. The finding stands on the other half — a widget that *is* installed being
called unknown — which is what the fix addressed.

---

## 61. An excluded page cannot be round-tripped when its data source names a document that does not exist

> **FIXED on `main` at `5ccbd480`.** Reported as
> [ako/mxcli#680](https://github.com/ako/mxcli/issues/680). The data source has
> joined the tolerated group, and with it **all 20 pages in this project now
> round-trip** — see the retest at the end of this entry.

**New.** `864440db` *"excluded page's dangling action references no longer block
exec"* allows an excluded page to keep action references to documents the project
does not have. The same allowance does not extend to **data sources**, so one
page in this project still cannot be written back.

Found on `main` at `2a723ec7`, Mendix 11.13.0.

`FeedbackModule.ShareFeedback_Logo` ships excluded — it is the
`Examples/WithCompanyLogo` variant of a marketplace module, and the nanoflows it
names are genuinely absent:

```console
$ mxcli -c "SHOW PAGES" | grep ShareFeedback_Logo
| FeedbackModule.ShareFeedback_Logo | FeedbackModule | … | true | Examples/WithCompanyLogo/Pages | …
                                                          ^ excluded

$ mxcli check d/FeedbackModule.ShareFeedback_Logo.mdl -p Sudoku.mpr --references
  page '…ShareFeedback_Logo' is excluded, so its unresolved references do not
  block (Mendix does not validate excluded documents):
  - nanoflow not found: FeedbackModule.ACT_TriggerScreenshotMode     <- tolerated
  - nanoflow not found: FeedbackModule.ACT_UploadImage               <- tolerated
  - nanoflow not found: FeedbackModule.ACT_ClearImage                <- tolerated
  - nanoflow not found: FeedbackModule.ACT_ClearForm                 <- tolerated
Reference errors:
  statement 1: page '…ShareFeedback_Logo' is excluded, but a data source or
    entity it names does not exist:
  - nanoflow not found: FeedbackModule.DS_FeedbackForm (data source)  <- blocks
```

**The output states the rule and then contradicts it two lines later.** The
tolerated group is annotated with the reason — *"Mendix does not validate
excluded documents"* — and the blocking one is on the same excluded page. The
four missing nanoflows and the one missing nanoflow are equally missing; only
the slot they sit in differs. That is the shape of a fix that covered one
reference kind.

### It is the writer, not only the checker

`--no-check` does not get past it:

```console
$ mxcli exec …ShareFeedback_Logo.mdl -p Sudoku.mpr --no-check
Error: failed to build page: failed to build widget: failed to build datasource:
       failed to resolve nanoflow: nanoflow not found: FeedbackModule.DS_FeedbackForm
```

So the builder insists on resolving a data source that the page, being excluded,
will never run.

### The build is the arbiter and it does not care

`mx check` on the pristine project — this page present and excluded, those
nanoflows absent — reports **0 errors**. mxbuild does not compile excluded
documents, which is the whole point of the exclusion.

**Impact:** small but exact. It is the only one of 20 pages that will not
round-trip on this build, and it is the last thing between `DESCRIBE PAGE` →
`exec` and a clean sweep of the whole project.

**Suggested fix:** apply `864440db`'s allowance to data sources and entities on
an excluded document, in the builder as well as the checker — a placeholder or a
left-as-stored reference rather than a hard resolve.

### Retested on `main` at `5ccbd480` — fixed, and the page round-trip is now clean end to end

The data source has moved into the tolerated group, with a detail worth quoting
because it explains what was hard about it:

```
page '…ShareFeedback_Logo' is excluded, so its unresolved references do not
block (Mendix does not validate excluded documents):
  - nanoflow not found: …DS_FeedbackForm (data source; the bindings inside it are qualified)
  - nanoflow not found: …ACT_UploadImage
Check passed!
  →  Replaced page FeedbackModule.ShareFeedback_Logo
```

A data source is not just a reference — the widget bindings underneath it are
resolved *through* it, which is presumably why it could not simply be waved
through with the actions. The parenthetical says so.

**This closes the page round-trip.** Describe every page, exec it back, ask
mxbuild:

| | `0a821cf` | `2a723ec7` | `5ccbd480` | `ce5b66fb0` |
|---|---|---|---|---|
| pages emitting parseable MDL | 15 of 20 | 20 of 20 | 20 of 20 | 20 of 20 |
| pages that write back | 15 | 19 | **20** | 20 |
| of those, reported `Unchanged` (provably lossless) | — | — | 9 | **11** |
| `mx check` after the replay | **5 errors** | 0 | **0** | 0 |

Four builds ago this sweep put five build errors into a clean project and five
pages could not be parsed at all. It is now a no-op on eleven pages and correct
on the other nine. #54 and #61 are both closed.

**The two that moved at `ce5b66fb0`** are `Administration.Account_Edit` and
`Administration.Account_New`, measured by running the same per-page sweep with
both binaries rather than inferred from the count. Both are layout-grid pages,
which matches `a1f046312 "carry layout-grid row/column appearance and alignment
through describe -> exec"`. `Unchanged` is the strongest signal this sweep can
produce — the tool stating that re-executing its own description of a page
changes nothing — and it now covers more than half of them.

---

## 62. Every `mdlsource/` script used MDL spellings that `mdl 2` will refuse — migrated

> **DONE.** All 182 deprecations cleared across the 11 `mdlsource/` scripts, and
> the migration is proven semantics-preserving: replaying the migrated source and
> the pre-migration source into two scratch copies produces **66 of 66 documents
> byte-identical**.

`5ccbd480` introduced a deprecation regime: a legacy MDL spelling is reported as
`MDL-DEPRnnn` naming the canonical form, and each message ends *"Refused from
`mdl 2`"*. `mdlsource/` is how this app is rebuilt from scratch, so on `mdl 2` it
would have stopped working. 182 warnings, 11 codes, 11 of 11 files:

| code | count | written before | canonical |
|---|---|---|---|
| MDL-DEPR001 | 55 | `create or replace …` | `create or modify …` |
| MDL-DEPR081 | 37 | `Visible: [<expr>]` / `Editable: [<expr>]` | `Visible: <expr>` |
| MDL-DEPR020 | 41 | `Action: microflow M.F`, `show_page`, … | `Action: call microflow M.F`, `show page`, … |
| MDL-DEPR007 | 29 | `…(Param: expr)` on a call | `…(Param = expr)` |
| MDL-DEPR006 | 6 | `show page M.P($Param = expr)` | `(Param = expr)` |
| MDL-DEPR124 | 3 | `ContentParams: [{1} = e]` | `ContentParams: ({1} = e)` |
| MDL-DEPR123 | 3 | `Params: { … }` | `Params: ( … )` |
| MDL-DEPR022 | 3 | `delete_behavior DELETE_AND_REFERENCES` | `on delete cascade` |
| MDL-DEPR005 | 3 | `template tplCell {` | `template {` |
| MDL-DEPR121 / 122 | 1 / 1 | `menu ( menu item 'X' page M.P; )` | `{ menu item 'X' ( OnClick: show page M.P ) }` |

### `--deprecations=error` is what made this safe to do at all

The gate is exact and cheap, so the migration could be driven to zero rather than
eyeballed:

```console
$ for f in mdlsource/*.mdl; do mxcli check "$f" -p Sudoku.mpr --deprecations=error; done
  →  deprecations=0, parse errors=0
```

**Correction: `mxcli fmt --upgrade` does the whole thing in one command, and I
missed it.** I read `fmt --help`'s opening line — *"Formatting never changes what
a script builds"* — concluded there was no migration mode, and did 182 edits by
hand as nine `perl -0pi` substitutions plus two hand fixes. The flag was there the
whole time, on this build and on `5ccbd480`, further down the same help text:

```console
$ for f in mdlsource/*.mdl; do mxcli fmt --upgrade -w "$f"; done
mdlsource/06-page-play.mdl: rewrote MDL-DEPR001 x1, MDL-DEPR005 x1, MDL-DEPR007 x17,
  MDL-DEPR020 x21, MDL-DEPR081 x34, MDL-DEPR123 x1, MDL-DEPR124 x1
…
  →  182 deprecations → 0
```

It also reports what it rewrote per file and per code, which is a better audit
trail than my substitutions left.

**The two results agree exactly.** Running the replay-vs-replay snapshot over
`fmt --upgrade`'s output and over my hand migration gives **0 of 66 documents
differing**, so the hand pass was correct — but it was unnecessary, and an
independent implementation confirming it is the only reason I can say the first
part with confidence.

The one place the outputs differ textually is 23 `MDL-V1-QUOTEDEXPR` rewrites that
`fmt --upgrade` also applies, unquoting expression strings
(`dynamicclasses: 'if … then ''x'' else '''''` → `dynamicclasses: if … then 'x'
else ''`). Semantically neutral — it is inside the 0-of-66 — and it leaves the
scripts closer to `mdl 1`, which `--header` would opt into.

**The lesson is about how I read help text**, and it is the same shape as the
cache near-misses recorded above: I took the first paragraph as the whole
contract. `fmt --help` has a dedicated `Upgrading (--upgrade):` section; reading
to the end of the flags list would have saved the entire manual pass.

### The trap this entry warned about did not bite, and a different one did

**`create or replace` → `create or modify` was safe here**, checked rather than
assumed. #24 is about `create or modify` on an **entity** deleting members the
statement omits, and `01-domain-model.mdl`'s header exists for that reason. But
of the 55 occurrences, **none is an entity** — 49 microflows, 4 pages, 1 nanoflow,
1 navigation, where replace and modify genuinely are the same thing:

```console
$ grep -hoE '^create or replace [a-z]+' mdlsource/*.mdl | sort | uniq -c
     49 create or replace microflow      1 create or replace nanoflow
      4 create or replace page           1 create or replace navigation
```

**The one that did bite was MDL-DEPR081, and "same meaning" is not quite true for
it.** The old bracket form carried an implicit binding: inside
`Visible: ["Value" != empty]`, a bare attribute name resolves **against the
context object**. Dropping the brackets mechanically, as the message says to,
silently changes what the expression means:

```mdl
visible: ["Value" != empty]     -- before → describes as  Visible: $currentObject/Value != empty
visible: "Value" != empty       -- naive migration → describes as  Visible: Value != empty
visible: ["N1"]                 -- before → describes as  Visible: $currentObject/N1
visible: "N1"                   -- naive migration → describes as  Visible: [N1]
```

The correct migration writes the binding out, which is exactly how
`DESCRIBE PAGE` renders it: `visible: $currentObject/Value != empty`. 37 of the
182 edits were this, and a naive pass would have changed the behaviour of every
notes-mode cell on the board.

That is a defect in the deprecation message rather than in this project, and it
has its own entry: **#63**. Recorded here, not filed upstream.

### How the migration was proven rather than asserted

The gate that matters is not "it still builds" but "it builds *the same thing*".
Describe every Sudoku document — 66 of them, across entities, associations,
enumerations, microflows, nanoflows, pages and navigation — then:

1. replay the **pre-migration** source into a scratch copy, snapshot it
2. replay the **migrated** source into another scratch copy, snapshot it
3. diff the two snapshots

```
documents differing: 0 of 66
```

Both replays also land on `mx check` **0 errors** and **44/44** tests.

Comparing against the *committed model* instead would have been the wrong test and
would have buried the signal: 21 documents differ there, for two reasons that have
nothing to do with this change — `layout flows` positions, which a source replay
resets, and a pre-existing drift where the model holds
`commit … without events` while the source has always said plain `commit … refresh`.
The first naive DEPR081 pass was caught precisely because the replay-vs-replay
diff isolates the migration from both.

### Two pre-existing things this surfaced, both out of scope

- **`commit` drift.** The model has `commit $Cell without events refresh` in
  14 places where `mdlsource/` says `commit $Cell refresh`. Presumably an older
  mxcli defaulted commits to without-events. A replay silently switches them on.
- **`Cell_Game` has no delete behaviour.** `01-domain-model.mdl` asks for
  cascade, but the stored association describes with none — because the statement
  is `create association if not exists` and the association predates the clause,
  so it has never been applied. Verified separately that
  `delete_behavior DELETE_AND_REFERENCES` and `on delete cascade` do produce
  identical storage, so the migration itself is faithful.

Both are #10-class (the scripts are not fully idempotent) and belong in their own
change.

### Correction: a source replay does *not* reset the flow layout

An earlier version of this section claimed it did — *"after a full replay, `lint`
returns to 67 `MPR011` from 13"* — and recommended re-running `layout flows`
after any rebuild. **That was wrong, and it was not a measurement.** 67 is the
**pre-layout** project's count; I measured that tree and then wrote it up as what
a replay returns you to, which is not the same thing and which I never ran.

What actually happens, measured on three builds (`5ccbd480`, `dfccef55c`,
`2b73b8246`), replaying the full `mdlsource/` over the laid-out project:

```
committed project   →  4 MPR008, 13 MPR011
after a full replay →  4 MPR008, 13 MPR011
```

And at the level that matters rather than the summary count — describing all 50
microflows **with positions included**, before and after a replay — no position is
lost. 16 of 50 describes differ, and essentially all of it is the
`commit … without events` drift recorded above. The only `@position` differences
are **five additions** in `ACT_SelectCell`, where the replay wrote explicit
coordinates the stored flow had left implicit.

The reason is `create or modify` on a flow: the 12 `fix(flow-modify)` commits in
`dfccef55c..2b73b8246` are about it splicing a stored flow in place rather than
rewriting it — *"build a declared flow at most once, and not for an unchanged
body"*, *"no folder clause leaves a stored flow where it is"*. Positions survive
because an unchanged flow is not rebuilt. `create or replace` behaves the same
way, being an alias (DEPR001), so the migration did not cause this either —
checked by replaying both the migrated and the unmigrated source and getting 4/13
from both.

**So a from-scratch rebuild does not need a `layout flows` pass**, and the claim
that it did was mine rather than the tool's.

---

## 63. `MDL-DEPR081`'s message names a replacement that changes the expression — the tool gets it right, the text does not

> **Re-scoped on `main` at `dfccef55c`, and narrowed a lot.** The first version of
> this entry said the defect was caught by nothing. Wrong: `mxcli fmt --upgrade`
> performs this deprecation **correctly**, emitting the context-qualified form. What
> is defective is the message text. It only bites someone migrating by hand from
> that text — which is exactly what I did, because I had not found
> `fmt --upgrade` (see #62's correction). Recorded, not filed.
>
> **Largely addressed on `main` at `2b73b8246`.** `27be848e2` adds a generated
> migration reference and `mxcli help <code>`, and the one-line warning now ends
> `(mxcli help MDL-DEPR081)`. That page states the right answer outright —
> *"Rewrite: yes: brackets into the expression they store: `Visible: [Active]`
> becomes `Visible: $currentObject/Active`"* — plus a note on why, and old/new
> examples. The inline sentence still says "same meaning" and still shows the bare
> form, so the misleading half survives; but it now carries a pointer to the
> correct answer, which is what I would have followed.

**Recorded rather than filed** — the one deprecation of the eleven in #62 whose
*stated* replacement is wrong.

Found on `main` at `5ccbd480`, worded the same at `dfccef55c`.

Every `MDL-DEPRnnn` message ends *"— same meaning. Refused from `mdl 2`"*, and for
ten of the eleven codes this project hit, it is true: the substitution is
mechanical and the model comes out identical. `MDL-DEPR081` is the exception.

```
`Visible: [<expression>] / Editable: [<expression>]` (visible) is deprecated;
write `Visible: <expression> / Editable: <expression>` — same meaning.
```

Follow that literally and the expression changes meaning, because the bracket form
carries an implicit binding the bare form does not: inside the brackets, a bare
attribute name resolves **against the widget's context object**.

| written | what the model ends up holding |
|---|---|
| `visible: ["N1"]` | `Visible: $currentObject/N1` — an attribute of the row |
| `visible: "N1"` | `Visible: [N1]` — not an attribute reference at all |
| `visible: ["Value" != empty]` | `Visible: $currentObject/Value != empty` |
| `visible: "Value" != empty` | `Visible: Value != empty` — unbound |

Nothing complains **if you follow the message by hand**.
`check --deprecations=error` goes to zero, the script execs, `mx check` reports 0
errors, and the 44 microflow tests pass — they exercise the engine, not page
visibility. The only signal is the model itself.

**But the supported path is safe**, which is the correction this entry needed.
`mxcli fmt --upgrade` rewrites `visible: ["N1"]` to `visible: $currentObject/N1`
— the right answer, and byte-for-byte what the hand migration eventually arrived
at. So the tool knows the canonical form; only the message fails to state it.

### Why it still deserves an entry

A deprecation message is documentation people act on directly, and this one tells
you to make an edit that silently rebinds an expression. The blast radius here
would have been every notes-mode cell on the board.

What caught it was the replay-vs-replay diff in #62: describing 66 documents after
replaying the old source and the new source, and requiring zero differences. That
test exists because #54's guard asked for it.

Two corrections to the original framing, both against my own write-up. This is
**not** another instance of "a tool confidently wrong in a way no gate catches" —
`fmt --upgrade` is the gate and it is right. And I only met the trap because I had
missed that flag, so the entry is really evidence for reading the whole help text
(#62) as much as for the message being wrong. A reader who uses the documented
upgrade path never encounters this.

**The correct replacement**, which the message should name, is the form
`DESCRIBE PAGE` already emits:

```mdl
visible: $currentObject/N1
visible: $currentObject/Value != empty
```

**Suggested fix:** have the message name the form `fmt --upgrade` already
produces — `Visible: $currentObject/<member>` when the bracketed expression names
a bare member — or drop "same meaning" from this one code and say what changes.
The implementation is already correct; only the sentence needs to match it.
Pointing the message at `fmt --upgrade` would serve as well.

---

## 64. `mdlsource/` was clean against `mdl 2` but not ready for `mdl 1` — migrated

> **DONE.** `fmt --upgrade --header` cleared all 158 `MDL-V1-*` warnings across
> the 11 scripts and added the `mdl 1;` header to each. Source-only; no model file
> changed. And it closed #62's `commit` drift as a side effect — see below.

Finding #62 migrated `mdlsource/` off every deprecated spelling, and that holds:
`check --deprecations=error` reports **0**. But that flag does not cover a second,
separate set of codes — `MDL-V1-*`, which are not deprecations but **semantic
changes `mdl 1` introduces**. Plain `check` reported **158**, across 11 of 11
files:

| code | count | what changes under `mdl 1` |
|---|---|---|
| MDL-V1-SLASH | 123 | a `/` after a statement terminates it under `mdl 0`; under `mdl 1` it is an error — `;` is the only terminator |
| MDL-V1-QUOTEDEXPR | 23 | a quoted expression string is read as an expression |
| MDL-V1-SEMI | 4 | a statement without a terminating `;` is accepted under `mdl 0`, an error under `mdl 1` |
| MDL-V1-LIMIT1 | 5 | `retrieve … limit 1` semantics |

Every script ended its statements with `/`, the SQL\*Plus style they were written
in, which is most of the count.

### Why this was easy to miss, and why that matters

#62's gate was `check --deprecations=error` — the right gate for what #62 was
about, and it reports zero here. The `MDL-V1-*` codes come out of plain `check` as
warnings and are counted by neither that flag nor `syntax --deprecated`. So a
project can be fully migrated against `mdl 2` and still not parse under `mdl 1`,
with no single command that says so.

**The lesson, and it is one this document keeps relearning:** a gate answers the
question it was built for and no other. `--deprecations=error` reporting zero was
true and told me nothing about `mdl 1`. Same shape as trusting a lint count
without checking what the rule measured (#684), and as reading the first paragraph
of `fmt --help` (#62).

### The migration, and the thing it fixed that I had not asked for

```console
$ for f in mdlsource/*.mdl; do mxcli fmt --upgrade --header -w "$f" -p Sudoku.mpr; done
mdlsource/02-domain-refinements.mdl: rewrote for the header MDL-V1-SLASH x43
mdlsource/02-domain-refinements.mdl: added the language header
mdlsource/03-microflows-engine.mdl: rewrote for the header MDL-V1-LIMIT1 x1, MDL-V1-SLASH x14
mdlsource/03-microflows-engine.mdl: stated `without events` on 13 bare commit(s),
  as the project's stored flows have them (MDL067)
…
  →  158 MDL-V1-* → 0,  0 deprecations,  0 parse errors,  11 of 11 headers added
```

That third line is the interesting one. **It closed the `commit` drift #62
recorded as out of scope** — the model held `commit … without events` in 30 places
where the source said a plain `commit`, so a replay silently switched events on.
`fmt --upgrade` read the project, noticed, and stated the stored behaviour
explicitly. Measured across the three snapshots:

| | `without events` commits |
|---|---|
| the committed model | **30** |
| pre-migration source, replayed | **0** ← the drift |
| migrated source, replayed | **30** |

And every flow's commit lines now match the committed model exactly — 0 of 50
differ. So `mdlsource/` describes the app more accurately after the migration than
before it, which is more than a syntax change.

### How it was verified

Same gates as #62, plus a third snapshot because this migration *does* change what
a replay produces:

1. replay the **pre-migration** source into a scratch copy, snapshot 66 documents
2. replay the **migrated** source into another, snapshot
3. snapshot the **committed model**, which never gets replayed

The two replays differ in **16 of 66** documents, and **every differing line is a
`commit` statement** — nothing else moved. Against the committed model both
replays differ in the same 55 documents, which is doc-comment whitespace a replay
always introduces and is identical either way.

```
mx check after the migrated replay  →  0 errors
tests                               →  44/44
layout                              →  2 MPR008, 13 MPR011 (unchanged)
model files changed by the migration →  0
```

**One pre-existing item still out of scope:** `Cell_Game` has no delete behaviour,
because `01-domain-model.mdl` asks for cascade through a
`create association if not exists` that has never re-run. #10-class, and untouched
by this.


## 65. PR 1158 verified as a no-op on an 11.13 project, and `make sync-mods` cannot build without `rsync`

> **Status at `020f4572b`:** PR 1158 is **merged**. The `fieldset` false
> `NOT SHOWN` note is **fixed** (`43f3a3759`). The `sync-mods` build break is
> **still open** — see the two update boxes below.

**Two results from testing [PR 1158](https://github.com/ako/mxcli/pull/1158)**,
*"write flows in the shape the project's Mendix version stores"*. Its purpose is a
9.x/10.x bug — those projects could not have a microflow created at all, because
the flow writers always emitted the newest shape:

```
Error: failed to create microflow: … this Mendix 9.24.2 project cannot store
Microflows$Microflow.StableId (Mendix 10.2.0+); Microflows$SequenceFlow.CaseValues (10.15.0+)
```

This project is on **11.13.0**, so it cannot exercise the fix. What it *can*
answer is whether gating the writers on `major.minor` regressed the newest
version — and the answer is no.

### The no-op, established against the right control

Replaying all 11 `mdlsource/` scripts into two fresh copies, one per build, then
describing all 55 flows and pages with a single binary:

```
documents differing: 0 of 55
```

At byte level 3 of 436 `.mxunit` files differ — but **the same 3 differ when main
is compared against itself**, replayed twice into fresh copies, and it is the same
three units (`Game_Mix`, `Game_Done`, `Game_Play` pages). So that is run-to-run
noise in page writing, not the PR. Without that control the honest reading would
have been "3 units changed", which is how a no-op gets reported as a regression.

Full battery on `main` + PR 1158: 20 of 20 pages write back with 11 `Unchanged`,
50 of 50 microflows round-trip, `mx check` 0 errors after a full replay, 44/44
tests, `lint` 0 errors, layout steady at 2 MPR008 / 13 MPR011.

**What this project cannot tell you:** whether the fix works. Testing that needs a
9.24 or 10.x project, which means downloading another MxBuild. The PR's own
`flow_version_keys_test.go` and `flow_version_shape_test.go` pass, and they cannot
be used as a canary against `main` — they reference `flowVersion`, which the PR
introduces, so they do not compile without it. That is normal for a new feature's
tests; it just means "the tests fail before and pass after" is not available here.

### `make sync-mods` has no `rsync` fallback, and the build dies without it

Building either binary failed first:

```console
$ go build ./cmd/mxcli
cmd/mxcli/skills_content.go:46:12: pattern all:mods: cannot embed directory mods:
  contains no embeddable files

$ make sync-mods
make: rsync: No such file or directory
make: *** [Makefile:79: sync-mods] Error 127
```

`cmd/mxcli/mods` is a new `go:embed` directory populated by `sync-mods`, and that
target is the only one of the sync family with no fallback. Its siblings all have
one:

```make
sync-skills:
	@rsync -a --delete … 2>/dev/null 		|| { rm -rf cmd/mxcli/skills && mkdir -p … && cp -R … ; }
sync-mods:
	@rsync -a --delete --exclude=… mods/ cmd/mxcli/mods/      # no `||` branch
```

So on a machine without `rsync` — which this container is, and which the project's
own `scripts/setup-tools.sh` has never needed — `make build` cannot produce a
binary at all. Worked around with the equivalent `cp -R` plus the excludes.

**Suggested fix:** give `sync-mods` the same `|| { … cp -R … }` fallback the
other four targets already have. One line, and it restores the property that
`make build` needs only Go.

> **Still open at `4c0e494e8`**, reported as
> [ako/mxcli#1214](https://github.com/ako/mxcli/issues/1214). `make sync-mods`
> fails identically and the `Makefile` is unchanged. **Correction to this entry:**
> I first wrote that `sync-mods` was the only one of the five without a fallback.
> It is **three** of five — `sync-mods`, `sync-commands` and `sync-lint-rules`.
> `sync-mods` is simply the first `sync-all` reaches. Measured by clearing all
> five embed directories and running `make sync-all`: `skills` and `skillpacks`
> populate through their fallbacks (100 and 52 files), then it dies, leaving the
> other three empty and `go build` failing on `all:mods`. So a fresh clone cannot
> build without `rsync`.

### PR 1158 is merged

`678c8d076` is in `main` as of this range, so the no-op result above now
describes shipped behaviour rather than a pull request.

---

## 66. PR 1497 moves off the v1 BSON driver, and writes a byte-identical model

**Tested** [PR 1497](https://github.com/ako/mxcli/pull/1497) — four commits, two
of them *"move off the deprecated v1 BSON driver entirely"* and *"move ALTER
NAVIGATION's new files off the v1 BSON driver"*. Everything mxcli reads and writes
in a `.mpr` goes through that layer, so this is the highest-blast-radius change
this document has tested.

Verified on `main` at `4c0e494e8` + PR 1497, Mendix 11.13.0.

### The result: no-op, against the control that makes that claim mean something

Replaying all 11 `mdlsource/` scripts into two fresh copies, one per build, then
describing all 58 entities, flows and pages with a single binary:

```
documents differing: 0 of 58
```

At byte level **3 of 436** `.mxunit` files differ — and the same 3 differ when
`main` is compared against **itself**, replayed twice into fresh copies. Same
three units (`Game_Mix`, `Game_Done`, `Game_Play` pages), both times. So that is
run-to-run noise in page writing, not the driver swap.

This is the second change in a row where the noise baseline was the difference
between "no-op" and "3 units changed" (see #65 for PR 1158). It is worth stating
as a standing rule for this project: **a byte-level model comparison means
nothing without replaying the same build twice first.** Three units of churn is
this project's floor.

### The other half of the PR is a test fix, not shipped code

`36f8cc426 "resolve a microflow's module through the container hierarchy"` repairs
mxcli's **own** CI round-trip test, which had been resolving a microflow's module
from a flat `ListModules` map — wrong, because a microflow's `ContainerID` is its
*folder* when it sits in one. The commit message is candid that the test's vacuity
guard caught it rather than a hint, and that the guard was right.

That matters here only indirectly: this project's flows do sit in folders (the
`TST_*` helpers are in `Test`), so the `FindModuleID` walk it restores is the one
this project depends on. The shipped runner is unaffected — **44/44 on both
builds**.

### Full battery on `main` + PR 1497

20 of 20 pages write back with 11 `Unchanged`, `mx check` 0 errors; 50 of 50
microflows round-trip; `mdlsource/` at 0 deprecations, 0 `MDL-V1-*`, 0 parse
errors; full replay to `mx check` 0 errors; 44/44 tests; `lint` 0 errors;
`brain check` OK; layout steady at 2 MPR008 / 13 MPR011.

### Worth recording: navigation round-trips, and says what it cannot carry

`main` added `ALTER NAVIGATION` menu items (#1495). This project's one profile
round-trips to `Unchanged`, and the describe output names the one thing it cannot
express rather than dropping it silently:

```mdl
menu item 'Play Sudoku' ( OnClick: show page Sudoku.Home with (DisabledDuringExecution: false) )
-- menu item 'Play Sudoku': a page title override ('') has no MDL form; a rewrite
--   keeps it while the item's action is unchanged
```

"A rewrite keeps it while the item's action is unchanged" is the useful half —
it tells you the condition under which the un-expressible thing survives, which
is more than a warning that something is missing.

---

## 67. The page round-trip converges: all 20 pages are lossless, and "11 of 20" never meant what this document said it did

> **Not a defect — a correction to the headline metric this document has tracked
> since #54.** `describe` is lossless for all 20 pages on every build measured.
> The 9 that report `Replaced page` are being normalised in storage, not
> degraded, and the second pass proves it.

**What the number actually measures.** Every build since `5ccbd480` has been
scored on one line: *pages reported `Unchanged`*. It has read `11 of 20` for
four builds running, and this document has carried it as "9 pages still don't
round-trip". That reading is wrong.

Replaying each page's own description into a fresh copy of the committed
project, repeatedly:

| pass | `a059cb3c7` | `c289c6e25` |
|---|---|---|
| 1 — from the committed model | `Unchanged` 11, `Replaced` 9, failed 0 | 11 / 9 / 0 |
| 2 — from pass 1's output | **`Unchanged` 20**, `Replaced` 0, failed 0 | **20 / 0 / 0** |
| 3 | 20 / 0 / 0 | 20 / 0 / 0 |

`mx check` after the passes: `The app contains: 0 errors.`

**The proof that nothing is lost.** Describing all 20 pages from the committed
model and again after three replay passes, and diffing:

```
pages whose description changed: 0 of 20
```

So `describe` → `exec` → `describe` is a fixed point on the first try for all
twenty. The 9 pass-1 rewrites change stored bytes without changing a single
character of what mxcli can say about the page. They are the committed model's
spelling being normalised to the writer's — a one-time cost on a model that
Studio Pro wrote, not description loss.

**Why this was missed for four builds.** The metric answers "did `exec` decide
it had nothing to write?", and that question folds together two different
things: *the description is faithful* and *the stored form already matches what
the writer emits*. Only the first matters to an app author. Measuring one pass
cannot separate them; measuring two does, and the second pass costs one more
loop over the same 20 pages.

This is the same lesson as #62 and #65, which is why it is worth stating a third
time: **a gate answers the question it was built for and no other.** Here the
gate was sound and the reading of it was not, which is the harder version to
catch — nothing ever failed.

**What to track instead.** Both numbers, because they fail independently:

- *pass-1 `Unchanged`* — how close the committed model is to the writer's
  normal form. Cosmetic; it moves when the writer's formatting changes.
- *pass-2 `Unchanged`* — whether the description is lossless. **This is the one
  that matters**, and it has been 20 of 20 on every build where it was measured.

**Method note.** This was nearly filed as "14 of 20, improved" on `c289c6e25`.
The scratch copy used for that sweep had already had four pages replayed into it
by an earlier run in the same directory, so three of its "`Unchanged`" results
were second-pass. A fresh copy per build and per pass brought both builds back
to an identical 11. Re-using a scratch project across measurements silently
mixes passes; copy it fresh or the number drifts upward on its own.

---

## 68. PR 1798: a source catalog build read each unit file 33 times; now it reads each once

> **Verified on this project, independently measured.** 32× fewer file opens,
> 1.7× faster, and all 84 catalog tables byte-identical. No effect on any other
> tracked number.

[PR 1798](https://github.com/ako/mxcli/pull/1798) (`3259bba5b`, base `9a8cf0b`)
fixes a quadratic read pattern in `refresh catalog full source`: every microflow
describe found its own microflow, and each microflow it called, by listing every
microflow in the project from disk.

**Measured here with `strace -e trace=openat`, not taken from the PR body.**
Fresh copy of the project per run, 436 `.mxunit` files:

| | base (`9a8cf0b`) | + PR 1798 |
|---|---|---|
| `.mxunit` opens for one `refresh catalog full source force` | **14,211** | **441** |
| opens per unit | 32.6 | 1.01 |
| wall time | 8.3 s | 4.8 s |

441 opens for 436 units is essentially one read per unit, which is what the PR
claims and what its own test asserts.

**The correctness half.** Dumping all 84 `CATALOG.*` tables from both builds and
diffing:

```
tables differing: 0 of 84          (7,957 rows compared)
```

A first diff showed 33 of 84 tables differing, which looked alarming for about a
minute. Every one of those diffs was the catalog's own build-timestamp column —
the two runs happened eight seconds apart. Normalising the timestamp brought it
to zero. Row counts had been identical all along (`CATALOG.SOURCE` 184,
`CATALOG.REFS` 1,001, `CATALOG.STRINGS` 1,830, `CATALOG.ACTIVITIES` 1,661), which
was the clue that nothing substantive had moved: **a diff that fires on every
table at once is usually measuring the measurement.**

The rest of the battery is identical to the base build, row for row. This PR
changes performance and nothing else.

**Scale note.** This project is small enough that the fix saves 3.5 seconds. The
PR reports 330 s → 31 s on a 4,753-unit app, and 90+ minutes on Windows where
Defender scans every open. The ratio measured here (32.6 reads per unit) is the
part that generalises; the wall time is not.

---

## 69. `describe` emits a gallery `pagingPosition` that `exec` refuses, and 3 of 20 pages stop round-tripping

> **A correct new diagnostic, a real break, and a genuine latent bug in this
> project — all at once.** Fixed here; worth knowing before the rule lands for
> anyone else with an older model.

**What happened.** On `main` at `9a8cf0b`, three pages refuse to replay their own
description:

```
✗ page Sudoku.Game_Play: widget `galBoard` (gallery) property `pagingPosition`
  has invalid value `below` — valid values are bottom, top, both;
  the widget compares its keys exactly and would ignore it   [MDL-WIDGET08]
Refusing to execute: 1 error(s) above. Nothing was written.
```

`Game_Play`, `Game_Mix` and `Game_Done` — the three hand-authored Sudoku pages.
This is the first hard round-trip failure in this series since `0a821cf`; the
previous build had 0 failed on both passes.

**Which side is wrong.** Neither the describe nor the rule, as it turns out:

1. `mdlsource/` **never sets `pagingPosition`** — `grep` across all 11 scripts
   finds nothing. This project never asked for `below`.
2. Replaying `mdlsource/` into a fresh copy produces galleries with **no
   `pagingPosition` at all**, and those pages round-trip cleanly
   (`Unchanged page`). So the current writer does not produce `below` either.
3. The Gallery widget's own definition declares `bottom | top | both`, default
   `bottom` (`CATALOG.WIDGET_DEFINITION_PROPERTIES`).
4. Mendix's own validator does not care: `mx check` reports
   `The app contains: 0 errors.` both before and after.

So `below` is **stale residue written into the committed `.mpr` by an older
mxcli**, sitting in the model for months, silently ignored by the Gallery widget
at runtime, invisible to `mx check`, and surfaced only now by a rule that is
right to reject it.

**Why it still counts as a break.** However good the diagnostic, the effect is
that mxcli refuses to replay a page it describes. The page cannot be fixed by the
describe → edit → replay loop unless you know to hand-edit the bad value, because
every replay of the unedited description is refused. A warning that wrote the page
anyway, or a describe that normalised the dead value, would both have left the
loop intact.

**The remedy, and that it works.** Describing the page, changing the one value,
and replaying it is accepted and restores the round trip permanently:

```
describe → s/pagingPosition: 'below'/'bottom'/ → exec   Replaced page
describe → exec                                         Unchanged page
```

Applied to this project with `alter page … { set ("pagingPosition": 'bottom') on … }`
for all three galleries. Because `bottom` is the widget's default, `describe` now
omits the property entirely — the same output a clean source replay gives, so the
fix converges with `mdlsource/` rather than papering over it.

After the fix, on `9a8cf0b` + PR 1798:

| | before | after |
|---|---|---|
| page round-trip pass 1 | 15 `Unchanged`, 2 replaced, **3 refused** | 16 `Unchanged`, 4 replaced, **0 refused** |
| page round-trip pass 2 | 17 of 17, 3 refused | **20 of 20** |
| `mx check` | 0 errors | 0 errors |
| tests | 44 of 44 | 44 of 44 |

Pass 1 also improved from the 11 of 20 that held for four builds to 16 of 20 —
the writer's normal form moved closer to what is stored. Per #67 that number is
cosmetic; pass 2 is the one that matters, and it is back to 20 of 20.

**Two smaller things found on the way.**

- **`MDL-DEPR101` is new**: `set Key = value` in `alter page` is deprecated in
  favour of `set (Key: value)`. The message names the replacement, the scope
  (`alter page`, `alter snippet`, `alter layout`), and the one form it does not
  apply to (`set layout = M.L`). This is the quality #63 asked for. Note this
  project's own `CLAUDE.md` and `.ai-context/skills/alter-page.md` still document
  the deprecated spelling.
- **`alter page … set` needs braces** — `alter page X { set … }`, not
  `alter page X set …`. The parse error says `missing '{' at 'set'`, which is
  precise, but the skill docs' table of operations shows the ops without the
  surrounding block.

---

## 70. PR 1802: a source rebuild now re-describes only what changed, and agrees with a full rebuild on every edit I could think of

> **Verified across eight kinds of edit.** Every row of the incremental catalog
> matches a forced full rebuild of the same state. The reuse is real: 139 of 182
> documents carried over after an entity change, 179 of 182 after a flow edit.

[PR 1802](https://github.com/ako/mxcli/pull/1802) (`3e6025894`, base
`e3f7f061e`) makes `refresh catalog` reuse the rows a previous source build
described, instead of describing all 182 documents again on every save.

**The reuse works.** Seeding a source index, making one edit, then running a
plain `refresh catalog`:

| edit | reported |
|---|---|
| nothing | no rebuild at all |
| insert an activity into `ACT_Hint` | 179 reused, 3 described |
| `alter entity Game add attribute` | 139 reused, 43 described |
| change `Home`'s title | 178 reused, 4 described |
| rename `ACT_NewEasy` | 173 reused, 9 described |
| move `ACT_Hint` to a folder | *(no reuse — describes all 182)* |
| drop `ACT_LogMove` | 179 reused, 2 described |
| add an enumeration value | rebuilt, value present |

The folder move describing everything is the documented structural case, not a
miss.

**The correctness test.** For each edit: seed the index, edit, run a plain
(incremental) refresh, dump all 84 `CATALOG.*` tables; then force a full rebuild
of the *same state* and dump again; compare.

```
tables differing by content: 0 of 84     — on all eight edits
```

**One caveat on the PR's wording.** The PR says the incremental `catalog.source`
is "byte-identical" to a forced full rebuild. Its *content* is — every row
matches — but the **row order differs** on five of the eight edits, because
re-described rows land in a different position than a full rebuild puts them.
`SELECT *` without `ORDER BY` has no promised order, so this is a wording
quibble rather than a defect; it is worth knowing only because anyone verifying
this PR by diffing raw query output will see five tables "differ" and have to
work out why, as I did.

**What this test cannot see.** Comparing incremental against full only catches
staleness the incremental path introduces. If `describe` itself were stale, both
sides would be wrong together and the diff would still be empty. So I also
checked the riskiest case positively: after renaming `ACT_NewEasy`, the
incremental catalog shows the **new** name in both pages that call it
(`Game_Play`, `Home`). The one surviving mention of the old name is a string
literal inside a log activity, which a rename correctly does not rewrite, and it
is identical in the full rebuild.

**A case this project cannot test.** The PR's headline dependency example is a
page that prints its data-source microflow's return entity. No page here uses a
microflow data source — all four use `$Game` or a database source — so that
specific path is unverified by this project. The entity-attribute and rename
cases exercise the same machinery from a different angle.

**Scale.** 2.6 s → 2.2 s here, which is nearly nothing; the project has 182
documents. The ratio that generalises is 139 of 182 reused, against the PR's
3,525 of 3,718 on a 4,753-unit app.

**Also in this build, from `main`.** #1801 (the v2 header index) cut what a
single interactive command opens:

| | `9a8cf0b` | `+PR 1798` | `e3f7f061e` | `+PR 1802` |
|---|---|---|---|---|
| `.mxunit` opens, one `describe page` | 116 | 116 | **31** | 31 |
| `.mxunit` opens, `refresh catalog full source force` | 14,211 | 441 | 441 | 441 |

PR 1798 is merged into `main`; its 32× reduction holds.

---

## 71. `check --references` validates the target of 2 of 11 statement forms

> **A pre-flight gap, not a safety hole** — `exec` refuses every one of these,
> and now rolls back cleanly (see #10). The cost is that the documented
> pre-flight gate passes a script that cannot run.

Found while building the #70 harness: a test script named
`Sudoku.ENUM_Difficulty`, an enumeration that does not exist in this project.
`check --references` said `✓ All references valid` / `Check passed!`, and
`exec` then refused with `enumeration not found`.

Sweeping every statement form that names an existing document, against a target
that does not exist:

| statement | `check --references` | `exec` |
|---|---|---|
| `alter entity` | **CAUGHT** — and names the alternatives: *"Sudoku has Cell, Game, Move"* | refused |
| `alter page` | **CAUGHT** — likewise | refused |
| `alter enumeration` | missed | refused |
| `alter microflow` | missed | refused |
| `drop microflow` | missed | refused |
| `drop page` | missed | refused |
| `drop entity` | missed | refused |
| `drop enumeration` | missed | refused |
| `drop association` | missed | refused |
| `rename microflow` | missed | refused |
| `move microflow` | missed | refused |

Nothing is ever written: `exec` refuses all eleven. The two that `check` does
catch produce an unusually good message, which is what makes the other nine
conspicuous.

**Why it still matters.** This project's own `CLAUDE.md` instructs
*"Always validate before presenting to user: `mxcli check script.mdl -p
Sudoku.mpr --references`"*, and the command's own banner is
`Validating references against: Sudoku.mpr`. For nine of eleven statement forms
that promise is not kept, and the error surfaces one step later than the
workflow is built around.

**Harness note, because I got this wrong twice before reporting it.** My first
sweep claimed `alter entity` and `alter page` were *applied* rather than
refused, and that `alter microflow` was missed. Both were artefacts:

- I detected failure by grepping `^Error:`, but these two refuse with
  `Reference error:` / `Refusing to execute`, so a correct refusal read as
  silent success — a harness that pointed at a **worse** bug than exists.
- My `alter microflow` script had a parse error (`drop $X` without `;`), so it
  never reached reference checking at all; an invalid test reported as a result.

Both were caught by re-running the odd-looking rows individually instead of
trusting the table. The fix was to detect parse errors separately and fail the
test loudly, rather than letting a broken script score as a finding — the same
lesson as the `tail -n +2` harness in #51, in the opposite direction.

---

## 72. v0.29.0: a describe now opens one unit file, the catalog rebuild has a second layer, and `E015` catches an always-true comparison

> **40 non-merge commits, no regressions.** A single `describe` went from 116
> unit-file opens to **1**. The incremental catalog gained a unit-level layer on
> top of #70's document-level one, and still agrees with a forced full rebuild
> across all eight edit kinds. One new warning rule, verified in both directions.

`5897690cd` merges `mendixlabs:main` into `ako/main` and tags v0.29.0. The hook
reported `already installed — skipping build`, which made it look like nothing
had changed; `origin/main` was indeed unmoved since the previous pass, but the
previous pass had only run the #71 reference sweep against this build, never the
full battery. The 40 commits behind that merge had never been measured here.

**Reading the build right.** The comparison that matters is against the last
build given a *full battery* (`e3f7f061e`), not against the last binary built.
Those are not the same commit, and conflating them would have skipped this
entire batch.

### A single `describe` now opens one file

`ef49cdfcc fix(mpr): serve unchanged v2 units from one store file (#1804)`,
measured with `strace -e trace=openat`:

| | `9a8cf0b` | `e3f7f061e` | `5897690cd` |
|---|---|---|---|
| `.mxunit` opens, one `describe page` | 116 | 31 (#1801) | **1** |
| `.mxunit` opens, `refresh catalog full source force` | 14,211 | 441 | 441 |

116× fewer opens for the single most common interactive command, in two steps a
day apart.

### The incremental rebuild now has two layers

PR 1802 (#70) **merged**, and #1804 added a unit-level filter above it. The two
report separately:

```
✓ source: 4 reused, 40 described: 40
✓ incremental: 42 units rebuilt, 411 carried over: 42
```

The `4 reused` looks alarming beside PR 1802's `139 reused` on the same edit,
and it is not a regression: the denominators differ. The unit layer carries over
411 of 453 units first, so only 44 documents reach the describe stage at all.
Net work went **down** — 40 described against PR 1802's 43 — and the rebuild is
faster (1.84 s against 2.46 s).

### Re-verified across the same eight edits

The same matrix as #70 — no-op, flow body, entity attribute, page property,
rename, folder move, drop, enumeration value — comparing the incremental catalog
against a forced full rebuild of the same state, all 84 tables:

**Five tables differ on every edit that rebuilds**, and all five are
semantically identical:

| table | why it differs |
|---|---|
| `USER_ROLES`, `ROLE_MAPPINGS`, `PERMISSIONS`, `REFS` | the surrogate autoincrement `Id` only — incremental re-inserts, so roles come back as 3,4 where a full build has 1,2. Row counts match and every other column matches. These tables join by **name**, not by `Id`, so nothing dangles. |
| `GRAPH_MODULE_COUPLING` | item order *inside* the comma-joined `RefKinds` string: `member,datasource` against `datasource,member`. Same set, same `Edges` count. |

With the `Id` column blanked, four are byte-identical. With the `RefKinds` items
sorted, the fifth is too. **No stale row on any edit.**

**A small real defect in that last one.** `RefKinds` is a set rendered as a
string without sorting, so the same model yields different text depending on how
the catalog was built. Two forced-full builds of the same state agree with each
other, so this is specifically an incremental-vs-full difference, not run-to-run
noise. It costs nothing at runtime and would be fixed by sorting the items; it
matters only to someone diffing `GRAPH_*` output across builds, which is exactly
what this document does. Not filed on its own — too small — but it is the reason
a naive diff of this table reports a change that is not one.

### `E015`: a String function compared with `empty`

New in `efc539ec7` / `07a869ac7`. `trim()`, `toLowerCase()`, `toUpperCase()`,
`substring()`, `replaceAll()` and `toString()` never return `empty` — for empty
input they return `''` — so `trim($x) != empty` is **always true** and the
decision never takes the branch the author meant.

Verified in three directions on this project:

| probe | `5897690cd` | `e3f7f061e` |
|---|---|---|
| `if trim($Game/DateLabel) != empty` | **warns** | silent (rule did not exist) |
| `if trim($Game/DateLabel) != ''` | silent — correct form | silent |
| `FeedbackModule.VAL_Feedback`, real Studio Pro code | **silent** | silent |

The message is specific and carries the fix:

```
⚠ trim() never returns empty — for an empty input it returns '' — so this
  comparison is always true.                                          [E015]
    at Sudoku.PROBE_E015
    → Compare with '' instead: trim(...) != ''
```

The third row is the interesting one. This project's `FeedbackModule` contains
the exact guard idiom the rule's own history says the first version of E015
flagged falsely:

```
if trim($Feedback/Subject) != empty and trim($Feedback/Subject) != '' then
```

The dead `empty` half is redundant, but the `''` comparison decides the branch,
so the code is correct and a warning would be noise. `07a869ac7` teaches E015 to
skip it — but only when the `''` guard is on the *same* call, which is the right
line to draw. Confirmed silent on this project's real Studio Pro-authored flow,
not just on a synthetic case.

### Everything else held

Battery identical to `e3f7f061e`: 20 of 20 page round-trip on pass 2, 50 of 50
microflows, `mx check` 0 errors, lint 465 issues / 0 errors, `brain check` OK,
44 of 44 tests. The batch also contains executor write-floor gates and a new
`check` refusal for a list use of an association retrieve; neither fires on this
project, which is on 11.13.0 and has no such retrieve. Recorded as untested here
rather than as passing.

---

## 73. The nightly, 544 commits on: #1821 fixed, a describe opens no files at all, and two new rules that are right about this project

> **The largest hop measured here — three releases — with no regressions.** All
> eleven forms of #1821 now caught, with no false positives. A single `describe`
> opens **0** unit files. Two new lint rules add 21 warnings, and every one of
> them is a true positive on real code.

Build under test: the **`nightly` tag**, `3eadb56d6` (2026-11-17). Main HEAD was
one day further on (`c4666c2f0`), which the hook had built; the nightly is what
was asked for, so the nightly is what was measured.

**A trap worth recording first.** `git fetch --tags origin` left the `nightly`
tag pointing at `1d0fc4f41` from 2026-10-29 — *older* than the build already
measured here. Git does not move an existing tag ref on a plain fetch, and
nothing warns you. Only `git fetch --tags --force` moved it to the real tip:

```
before --force:  1d0fc4f41  2026-10-29
after  --force:  3eadb56d6  2026-11-17
```

Reading the stale tag would have "verified the nightly" against a three-week-old
commit and reported it as current. The same class of mistake as the shallow-clone
graft in #51's aftermath: **a ref that resolves is not the same as a ref that is
current.**

### Nothing regressed across 544 commits

| | `5897690cd` | nightly `3eadb56d6` |
|---|---|---|
| page round-trip pass 1 | 16 of 20 | **17 of 20** |
| page round-trip pass 2 (#67) | 20 of 20 | 20 of 20 |
| microflow round-trip | 50 of 50 | 50 of 50 |
| gates (`mdl 2` / `mdl 1` / parse) | 0 | 0 |
| `mx check` | 0 errors | 0 errors |
| lint | 465, 0 errors | 486, 0 errors |
| `brain check` | OK | OK |
| tests | 44 of 44 | 44 of 44 |

The pass-1 gain is `Administration.Account_Overview` joining the lossless set;
nothing left it. Per #67 that number is cosmetic, but it moves in the right
direction and pass 2 stayed at 20 of 20.

### #1821 is fixed, and fixed the way the issue asked

Filed on 2026-10-30: `check --references` validated the statement's own target
document for only `alter entity` and `alter page`. On the nightly, all eleven
forms are caught:

| statement | at filing | nightly |
|---|---|---|
| `alter entity`, `alter page` | caught | caught |
| `alter enumeration`, `alter microflow` | missed | **caught** |
| `drop microflow` / `page` / `entity` / `enumeration` / `association` | missed | **caught** |
| `rename microflow`, `move microflow` | missed | **caught** |

It also adopted the message style the issue held up as the model — the
construct that referenced it, plus what the module actually has, now with
sensible truncation:

```
statement 1: microflow not found: Sudoku.NoSuch (referenced by drop microflow)
  — Sudoku has ACT_ApplyValue, ACT_ClearValue, ACT_DealGame, ACT_DealMix,
    ACT_Hint, ACT_LogMove, ACT_MarkPeers, ACT_NewDiagonal and 42 more
```

**Controlled for over-catching**, because a gate that suddenly catches
everything is the suspicious kind of fix. A valid `drop`, `rename`, `move` and
`alter enumeration` against documents that *do* exist all still pass, and the
project's own 11 `mdlsource/` scripts report only the four re-run collisions of
#10 — the same four as always, no new noise.

### Performance improved again

| | `9a8cf0b` | `5897690cd` | nightly |
|---|---|---|---|
| `.mxunit` opens, one `describe page` | 116 | 1 | **0** |
| `.mxunit` opens, full source build | 14,211 | 441 | **436** (= 436 units, 1.00 each) |
| full source build | — | 4.4 s | **3.2 s** |
| incremental rebuild after one edit | — | 1.55 s | **0.82 s** |

A describe now opens no unit file at all — it is served entirely from the index —
and the full build has reached exactly one read per unit, which is the floor.
The incremental rebuild halved again, and still reports the same two layers
(`source: 4 reused, 40 described`, `incremental: 42 units rebuilt, 412 carried
over`).

### Two new lint rules, both right about this project

All 21 new warnings come from two rules, and neither is noise:

**`CONV021` (CreateChangeThenCommit) — 20 occurrences.** A create or change
activity immediately followed by a commit of the same object, where one activity
with `Commit` set does both. Spot-checked against the stored model rather than
trusting the count — `ACT_ApplyValue` really is adjacent:

```
36:  change $Cell (Value = $Digit, N1 = false, …) refresh;
37:  commit $Cell without events refresh;
```

The remedy it prints is exact MDL: `change $Cell (…) commit without events
refresh;`. Twenty sites across 13 flows are shaped this way. Not acted on in
that pass — a refactor is not a verification — and **fixed in #74** once asked.

**`SEC013` (SecurityLevelIgnoresRules) — 1 occurrence.** The project's security
level is `Off`, so everything it defines is inert:

> Security level is Off, so the runtime ignores the project's 5 pages granted to
> roles, 51 microflows or nanoflows granted to roles, 2 demo users: every user
> can open every page and read every row, and no demo user is created

Verified against `SHOW PROJECT SECURITY`: `Security Level: Off`,
`Demo Users Enabled: true`. The rule is accurate: the project has accumulated 5
page grants, 51 flow grants and 2 demo users across this whole document, and at
level `Off` none of them do anything.

**Resolved as accepted, 2026-11-18.** Asked about it, the owner's answer was
that this is a Sudoku game with no data worth protecting, so security stays off
deliberately. That is the right call for this project: `Off` is the development
default, the app is a single-player puzzle with no accounts of its own, and the
grants are inherited from the Marketplace modules rather than written here.

So `SEC013` is a **true positive that is not a defect** — the rule found exactly
what it looks for, and the answer is "yes, on purpose". Recorded here so later
passes do not re-raise it: the expected state of this project is security `Off`
with 1 `SEC013` warning standing, and that warning changing or disappearing is
the thing worth noticing, not its presence.

Worth separating the two halves of its message, though, because only one half is
accepted. "Every user can open every page and read every row" is intended here.
"No demo user is created" is a side effect nobody chose — `Demo Users Enabled`
is `true` and two demo users are configured, so that part of the model is dead
weight rather than a decision. Not worth changing for a game, but it is why the
warning is not purely noise.

### Not reached

The batch contains far more than one project can exercise. Business-event
contract refusals, Kafka/CDC proposals, new `CE0023` / `CE0295` / `CE0002`
refusals and the K2 migration skills are all untouched here — this project has
no business events, no mappings and no OData. Recorded as untested rather than
as passing.

---

## 74. Folding `CONV021`'s 20 create/change-then-commit pairs: 20 → 0, and what the splice refused

> **Done: `CONV021` 20 → 0, `mx check` 0 errors, 44 of 44 tests, flow layout
> untouched.** Two of the twenty needed more than the obvious edit, and the
> interesting part is which two and why.

`CONV021` flags a create or change activity immediately followed by a commit of
the same object, where one activity with `Commit` set does both. 20 sites across
13 flows, all in `mdlsource/03-microflows-engine.mdl`,
`04-microflows-moves.mdl` and `09-test-helpers.mdl`.

**The mechanical part.** The grammar allows the modifier on the activity itself:

```
CHANGE $Obj (Attr = value) [COMMIT [WITHOUT EVENTS]] [REFRESH];
$Obj = CREATE Module.Entity (Attr = value) [COMMIT [WITHOUT EVENTS]] [REFRESH];
```

So each pair folds by moving `commit without events [refresh]` onto the
preceding statement and deleting the commit line. Written as a script rather
than 20 hand edits, because the statements span up to ten lines each and the
edit is positional.

**The script was wrong twice before it was right**, and both mistakes are the
kind that would have shipped quietly:

| attempt | folds | what was wrong |
|---|---|---|
| 1 | **17** | A comment line between a statement and its start broke the "find the statement's first line" walk, so three multi-line sites were skipped. Under-folding is visible — 17 ≠ 20 — so it self-reported. |
| 2 | **23** | Relaxing the boundary check let the walk step *past* `end if;` and fold onto a conditional's terminator, producing the nonsense `end if commit without events;` for three sites whose change sits **inside** an `if`. Over-folding would have corrupted three flows. |
| 3 | **20** | Added a contiguity test: every line between the statement's start and the commit must be a continuation (none ending a statement, none a block keyword), and the parentheses must balance across the span, with quoted text blanked first so apostrophes in `'Pick a square, then tap a number.'` do not count. |

The count was the control throughout: `CONV021` said 20, I had derived 20 by
hand from the source, and only attempt 3 produced 20 **and** the same 20. A
script that agrees with the tool on the total but not on the set would have
looked finished.

### The two sites that were not mechanical

**1. `ACT_DealMix` — the splice refused the change.** One folded create sits
inside an `if` inside a `while`, and `create or modify microflow` would not
write it:

```
✗ exec would refuse this statement: … the While at (2525, 1025) changes inside
  its body: a decision in it (the If at (750, 80)) is changed or taken out;
  inside a loop body the splice inserts, drops and replaces plain activities
  only — not a decision, a loop, a return, break or continue …   [MDL-V1-REBUILD]
```

The message names three remedies and ranks them, which is the useful part: a
full rebuild would reset positions, curves and element IDs; dropping and
recreating rewrites the flow on every run; and the surgical option is
`replace body of while`, which keeps the loop's element ID, position, iterator
and condition and rebuilds only its body. Took the surgical one, extracting the
59-line body straight out of the edited source rather than retyping it. Worth
noting the refusal is right: this is exactly the "a gate answers the question it
was built for" pattern from #67, except here the gate protected the flow's
layout from an edit that looked trivial.

**2. `ACT_SelectCell` — I had classified it as not foldable, and the linter was
right.** Reading the source, the commit's previous *statement* is a `set`:

```
change $Game ("SelRow" = …, "SelEditable" = $Cell/"IsEditable");
set $Game/Sudoku."Game_SelectedCell" = $Cell;
commit $Game without events refresh;
```

So a text-adjacency rule says "not a change, skip it". But `set $Obj/Assoc = $X`
**is** a Change object activity on `$Game`, so in the flow the commit's previous
activity is a change of the same object and `CONV021` fires correctly. The fix
folds all three into one activity by moving the association into the change:

```
change $Game (…, Sudoku."Game_SelectedCell" = $Cell) commit without events refresh;
```

**The lesson, and it is the same one as #67 in a new costume:** my classifier
read the *source text*; the linter reads the *flow*. Those disagree wherever MDL
sugar compiles to an activity — a `set` on an association here. The rule found
one I would have left behind, which is the best argument for the rule.

### Result

| | before | after |
|---|---|---|
| `CONV021` | 20 | **0** |
| `CONV010` — non-UI activity in an `ACT_` flow | 335 | 316 (−19) |
| `CONV009` — flow over 15 activities | 15 | 14 (−1) |
| lint total | 486 | **446**, 0 errors |
| `mx check` | 0 errors | 0 errors |
| tests | 44 of 44 | 44 of 44 |
| page round-trip pass 2 | 20 of 20 | 20 of 20 |
| `MPR008` / `MPR011` | 2 / 13 | **2 / 13** — layout untouched |

The lint total fell by 40, twice what was changed, so it was worth accounting
for the other 20 before believing it: removing 21 commit activities removes 19
`CONV010` instances (a commit is not a UI action, and these are `ACT_` flows)
and drops one flow under `CONV009`'s 15-activity threshold. Both are honest
consequences of deleting activities, not suppression — checked by diffing
rule-code counts rather than reading the total.

Flow layout is byte-identical in its lint signature (2 `MPR008`, 13 `MPR011`,
the same counts as before and still the two false-ish overlaps of
[#684](https://github.com/ako/mxcli/issues/684)), which is what the splice and
the `replace body of while` promised. The running app picked the change up as
build #3 via reload and still serves 200.

**The migration script is not in the repo.** `mdlsource/` now holds the folded
form, so a replay from scratch produces the right model and needs nothing extra.
The `replace body of while` script was only needed to move an *already built*
model across, and anyone replaying `03-microflows-engine.mdl` onto a pre-fold
`.mpr` will meet the same `MDL-V1-REBUILD` refusal and the same three remedies
printed with it.

---

## 75. `verify` is this document's battery as one command — and it drops the one number that says you improved something

> **The new `verify` command does what 75 findings of hand-rolled sweeping were
> for, and it works.** Silent on 451 pre-existing findings, catches exactly the
> one a change introduces, refuses to write when `check` fails, and records
> accepted errors on purpose. One defect: the lint stage's "fixed" count is
> computed, printed, and then dropped from both the stage summary and the JSON.

Build under test: `main` at `8bf601162`, 127 non-merge commits over `8da40b5a1`.
Every correctness row of the battery held — 20 of 20 page round-trip on pass 2,
50 of 50 microflows, gates 0, `mx check` 0 errors, 44 of 44 tests, layout
2 `MPR008` / 13 `MPR011`. Lint went 446 → 451, all five from one new info rule.

### `verify`: one gate, reporting only what got worse

```
check     mxcli check on the scripts given as arguments
exec      apply the scripts; only with --apply, and only if check passed
lint      mxcli lint on the project, against its baseline
mxcheck   mx check on a copy of the project, against its baseline
```

This is, almost line for line, the sequence this document has been running by
hand since #51 — and the baseline-difference framing is the thing that was
always missing. A project with 451 standing lint findings cannot use a raw lint
count as a gate; only the delta means anything.

Tested against this project's 451 findings:

| what was run | result |
|---|---|
| no baseline recorded | reports all 451 as new, **and says so**: "no lint baseline …: every finding is reported as new; record one with `--update-baseline`" |
| `--update-baseline` | `Recorded 451 finding(s) from 64 rule(s)`, exit 0 |
| re-run, no change | **`0 new, 451 pre-existing`** — the claim, delivered |
| `--apply` a script adding an empty microflow | **`1 new`**, 451 known; names it: `[warning] MPR002 ACT_VerifyProbe: Microflow 'ACT_VerifyProbe' has no activities` |
| the same with `--fail-on warning` | `Result: FAILED (exit 18)` — and the real process exit **is** 18, matching the documented `16+2` bit scheme |
| `--apply` a script with an unresolvable reference | `check FAILED`, then `exec`/`lint`/`mxcheck` all `SKIPPED — check failed; nothing was written`, exit 17; **437 `.mxunit` files before and after**, so nothing was written in fact, not just in the message |
| `--update-baseline` while 9 real `mx check` errors stand | **refuses**, exit 2, listing the errors it would have accepted with full element paths, and ends "Fix them, or record them on purpose with `--accept-errors`" |
| `--accept-errors` | records them: "accepted 9 error(s): they will not fail the gate again" |

Two details worth singling out. The refusal to silently bless 9 errors into a
baseline is the right default and the message does the whole job — it names what
it would have accepted rather than just refusing. And the `check`-fails path was
checked on disk, not taken on trust: the unit count is identical either side, so
"nothing was written" is true.

**A harness note on myself.** My first exit-code reading said 0 where the tool
printed 18, which looked like a tool bug for about a minute. It was
`echo "exit=$?"` after a pipe, reading `head`'s status, not mxcli's. Re-run
without the pipe and the exit codes are exactly as documented. The lesson is the
one from #71: **when a measurement disagrees with the tool's own words, suspect
the measurement first.**

### The defect: the lint stage's resolved count never arrives

Remove a finding the baseline holds, and the lint baseline comparison notices:

```
$ mxcli lint -p Sudoku.mpr --baseline verify-baseline/lint.json
0 new, 451 already known, 1 fixed
```

`verify` runs that same comparison and prints that same line. But its own stage
summary and its JSON both lose the `1 fixed`:

```
Lint baseline verify-baseline/lint.json: 0 new, 451 already known, 1 fixed   <- passthrough
  lint     PASSED   0 new, 451 pre-existing (358 warnings, 93 info)          <- no mention
```
```json
{ "name": "lint", "status": "passed", "new": [], "resolved": 0, "preExisting": 451 }
```

**`mxcheck` is the control, and it proves the field is meant to be filled.**
Dropping an attribute seven documents still use put 9 `CE1613` errors in a
baseline; restoring the attribute gave:

```
  mxcheck  PASSED   0 new, 0 pre-existing, 9 resolved
```
```json
{ "name": "mxcheck", "resolved": 9, "preExisting": 0 }
```

So `resolved` is wired for `mxcheck` and not for `lint`, while the lint number
exists one line above in the same output. Reproducible across runs.

Why it matters rather than being cosmetic: `verify --format json` is what the
help points a pipeline at, and a consumer reading it cannot tell that a change
*fixed* a baseline finding. That is the signal that says the baseline is now
stale and should be re-recorded, and it is the only positive number the gate
produces — everything else it reports is damage. Low severity, no wrong gate
decision results from it, but it is a real gap between what the tool computes
and what it hands over.

**Filed as [#2506](https://github.com/ako/mxcli/issues/2506).** Checked against
the existing `verify` work first: this is not [#2458](https://github.com/ako/mxcli/issues/2458),
which fixed what `fixed` *means* for a lint baseline (recording which rules ran,
so a rule that did not run is not counted as fixed) — here the computation is
right and only the propagation is missing. Related to #2479 and the gate's
umbrella issue #2333 as the same reporting surface.

### `MDL108`: dropping a member a document still uses

New, and it does the whole job in one message:

```
✗ `alter entity Sudoku.Game drop attribute "Message"` leaves microflow
  Sudoku.ACT_DealGame, microflow Sudoku.ACT_DealMix, microflow Sudoku.ACT_Refresh,
  microflow Sudoku.TST_FixedGame, microflow Sudoku.TST_RefreshCounters,
  page Sudoku.Game_Mix and 1 more still using it — mxbuild reports CE1613 … on
  each (CE0117 where it is in an expression, CE0161 in an XPath), and exec applies
  the drop and only warns                                            [MDL108]
```

Verified true: forcing it through with `--no-check` applied the drop with only a
generic warning, and `mx check` then reported **9 errors**. So the rule's claim
about what it is protecting against is exactly right, down to the
"exec applies the drop and only warns" part. This is the strongest single
addition in this batch for anyone refactoring a domain model.

### `MPR019`: unindexed XPath constraint — 5 info, and honest about itself

All five of this build's new lint findings are one rule: an attribute an XPath
constraint filters on with no index leading with it. Accurate on this project —
`Cell.Row`, `Cell.Col`, `Cell.Value`, `Game.Status` are each filtered without a
leading index. And the rule rates itself correctly:

> On a small reference table the scan is cheaper than the index; **this is a
> candidate, not a defect.**

For an 81-cell board that is exactly right, which is why these land as `info`
and why no action is taken. A rule that knows the limits of its own advice is
rarer than it should be; noting it here as the counter-example to #63, where the
message named a replacement that changed the meaning.

### Adopted: `verify` is now this project's gate

Three findings' worth of hand-rolled sweeping retired in favour of the tool.

- **`Sudoku/verify-baseline/` is recorded and committed** — 451 findings from 64
  rules, and 0 `mx check` errors. The baseline now holds this project's accepted
  state *mechanically* rather than in prose, which closes a loop opened two
  findings ago: `SEC013` (security `Off` on purpose, #73) is in it, so it stops
  being re-raised on every pass. A deliberate change re-records with
  `--update-baseline`, which refuses to absorb new `mx check` errors unless
  `--accept-errors` says so, so a baseline cannot quietly bless a broken model.
- **`scripts/verify.sh`** is the committed gate. Stage 1 is `mxcli verify` at
  `--fail-on warning` — deliberate, because the baseline already absorbs every
  standing warning, so any warning it reports is one the change introduced.
  Stage 2 is what `verify` does not cover and this document does: the page round
  trip over **two** passes (#67), the microflow round trip, the 44 unit tests and
  `brain check`. Full run ~1m47s; `--quick` is stage 1 only, in seconds.
- **`Sudoku/CLAUDE.md`** documents it, and the "always validate" line now points
  at the gate as well as at `check` — `check` proves a script parses and
  resolves, the gate proves the change did not break the project.

It reproduces the hand-rolled numbers exactly: pass 1 17 of 20, pass 2 **20 of
20**, microflows 50 of 50, tests 44 of 44, brain OK, lint `0 new, 451
pre-existing`.

**Proven in both directions, because a gate that cannot fail is worthless:**

| probe | result |
|---|---|
| a new empty microflow (one new `MPR002`) | **exit 18**, names it, stops before stage 2 |
| a script naming a microflow that does not exist | **exit 17** (`16+1`, check) |
| both at once | **exit 19** (`16+1+2`) — the bits compose, which I only learned by predicting 17 and getting 19 |
| probe reverted | exit 0, `0 new, 451 pre-existing` |

That 19 is worth recording as a small lesson in reading one's own expectations:
I called it a mismatch for a moment before noticing the first probe was still in
the project, so check *and* lint were failing together and the exit code said so
precisely.

**Probe hygiene.** The add/drop cycle left `Sudoku.mpr` modified with zero
`mprcontents` changes — metadata churn only, same byte size — so it was restored
to `HEAD` rather than committed, and `ACT_Probe` is absent and `mx check` clean
afterwards. Worth checking rather than assuming: a stray probe flow committed
into the model would have been a silly thing to find three passes later.

**One stale line left alone.** `Sudoku/CLAUDE.md`'s "Important: mxcli Location"
still says to call `./mxcli` from the project root, and there is no such binary
in this environment — `mxcli` is on `PATH`, which is what `scripts/run-app.sh`
and the new gate both use. Pre-existing and outside what was asked, so noted
here rather than silently rewritten.

### Not reached

The batch is heavily `report` (10 `feat` + 7 `fix`, plus security, tests and
architecture sub-reports) and `odata`/`sql`. `report` was not exercised beyond
the battery, and this project has no OData, no REST and no SQL connections.
Recorded as untested rather than as passing.

---

## 76. The gate's first real pass: #2506 fixed in two days, and a defect in my own gate

> **`04785b2ae`, 70 non-merge commits, everything clean — and the first pass run
> through `scripts/verify.sh` instead of a hand-rolled sweep.** Both issues this
> project filed upstream are now closed and verified fixed. The one defect found
> this pass was in the gate I committed last time.

```
$ scripts/verify.sh
== stage 1: mxcli verify (check / lint / mx check against the baseline)
  lint     PASSED   0 new, 451 pre-existing (358 warnings, 93 info)
  mxcheck  PASSED   0 new, 0 pre-existing
== stage 2: round trips, tests, brain
   pages          pass1 17/20 unchanged, 3 rewritten, 0 refused
                  pass2 20/20 unchanged, 0 rewritten, 0 refused
   microflows     50/50 round-trip
   tests          Total: 44  Passed: 44  Failed: 0  Skipped: 0
   brain          OK
== verify: clean
```

One command, 85 seconds, and the only thing I had to read was the last line.
That is what 75 findings of hand-rolled sweeping was for.

### [#2506](https://github.com/ako/mxcli/issues/2506) fixed, two days after filing

The lint stage now carries its resolved count into both surfaces it was missing
from:

| | at filing (`8bf601162`) | now (`04785b2ae`) |
|---|---|---|
| `lint --baseline` | `0 new, 451 already known, 1 fixed` | same |
| `verify` text, lint stage | `0 new, 451 pre-existing` | `0 new, 451 pre-existing, **1 resolved**` |
| `verify --format json` | `"resolved": 0` | `"resolved": 1` |

Re-measured with the same probe as the issue — add a flow that trips one rule,
record it into a baseline, remove it again. Issue closed as completed.

[#1821](https://github.com/ako/mxcli/issues/1821) also shows closed. So **both
upstream issues this project filed are now closed and independently re-verified
here**, not just marked done.

### `MPR020`, and the baseline noticing a rule it had never seen

New rule: `MPR020 (DomainModelNotLaidOut)` — "linked entities still on mxcli's
default placement grid: the domain model was created by a script and never laid
out with `mxcli layout`". **0 findings here**, because this project's entities
carry explicit positions from `mdlsource/`.

The interesting part is what the gate said on the first run after it appeared:

```
Note: MPR020 ran and are not in the baseline's recorded rules;
      all their findings are reported as new.
```

That is [#2458](https://github.com/ako/mxcli/issues/2458)'s fix doing its job
from the other direction. A baseline that stored findings alone could not tell
"this rule found nothing" from "this rule never ran", and #2458 made it record
the rule set. Here a brand-new rule appears, the baseline knows it was not among
the rules it recorded, and it says so instead of quietly folding an unknown
rule's silence into a pass. Had `MPR020` found something, that note is what
would have stopped it being mistaken for pre-existing.

Re-recorded the baseline to take it in. The diff is exactly what it should be:

```
 Sudoku/verify-baseline/lint.json | 1 +
+    "MPR020",
```

451 findings before and after, 64 → 65 recorded rules. A baseline update that
changes one line is one you can review; this is the argument for committing the
baseline rather than regenerating it.

### The defect was mine

Stage 2 printed 23 of these before the page numbers:

```
cp: cannot stat '…/Sudoku/deployment/run/bin/system/proxies/WorkflowRecord.class':
    No such file or directory
```

`scripts/verify.sh` copied the whole `Sudoku/` directory to a scratch tree for
the round trip, and that includes `deployment/` — 23 MB of build output that the
*running* `mxcli run` rewrites underneath the copy, so files vanish between
`cp`'s scan and its read. Harmless to the result (the page numbers were right)
and bad in a gate: 23 lines of alarming output above the answer, on every run,
training the reader to skip the noise. A gate nobody reads is a gate that is not
running.

Fixed by excluding `deployment/` and `.mxcli/` from the scratch copy, which also
took the full run from 1m48s to **1m25s**. The fix had to use `tar` rather than
`rsync`, because `rsync` is not installed in this container — which is
[#1214](https://github.com/ako/mxcli/issues/1214), this document's own finding
#65, coming back around to bite the fix for a different problem. The exclusion
is commented in the script with that reason, so the next person does not
"simplify" it back to `rsync -a --exclude`.

**Worth stating plainly: I shipped this gate last pass and called it clean.** It
was clean in the sense that mattered — it measured the right things and failed
when it should — and it was noisy in a way I did not notice because I was reading
my own output for the numbers I expected. The first pass where I used it as a
user rather than as its author is the pass where the noise became obvious.

### Not reached

70 commits weighted toward `fix(check)`, `fix(catalog)`, `fix(pages)`,
`feat(navigation)` and proposals. Nothing in them moved a number this project
measures, and the navigation work is untested here: this project has one
`Responsive` profile with a single menu item, which exercises almost none of it.
Recorded as untested rather than as passing.

---

## 77. The gate's first real catch: `MPR021` fails the build, and `layout` says it cannot fix it

> **271 non-merge commits across v0.34.0 and v0.35.0, and the gate earned its
> keep.** It failed with exit 18 on one new warning and refused to run stage 2.
> The warning was right, the tool's own suggested remedy was honest about not
> being able to fix it, and the fix was a one-line placement by hand.

```
$ scripts/verify.sh
  lint     FAILED   23 new (22 below the failure threshold: 22 info), 451 pre-existing
      [warning] MPR021 Move_Game: The association line 'Move_Game' on the Sudoku
                domain model diagram runs through Cell, which it does not connect.
Result: FAILED (exit 18)
verify: the gate failed (exit 18) — stopping before stage 2
```

Thirteen seconds to a clear verdict on a 271-commit hop. Every previous pass in
this document reached that conclusion by reading five or six command outputs and
comparing them against remembered numbers.

### What the 23 new findings were

| rule | severity | count | status |
|---|---|---|---|
| `MPR021` (AssociationCrossesEntity) | **warning** | 1 | new rule — true positive, **fixed** |
| `CONV012` (ExclusiveSplitCaption) | info | 22 | **existing** rule, tightened — accurate, not yet acted on |

Worth separating those two, because the note above the result only covered half:

```
Note: CONV022, CONV023, CONV024, MPR021, MPR022 ran and are not in the
      baseline's recorded rules; all their findings are reported as new.
```

`CONV012` is **not** in that list — it was already among the baseline's 65
recorded rules with **0 findings**, and now reports 22. So its logic was widened
in this batch, from "caption is empty" to also "caption is the whole condition
repeated". A rule going 0 → 22 without appearing in the new-rules note is the
case the note cannot flag, and the only way to tell the two apart is to check the
baseline's recorded rules against its findings, which is what I did rather than
assume all 23 came from the five named rules.

### `MPR021`, and a remedy that admits its limits

```
→ Run 'mxcli layout --module Sudoku': it keeps cross-module lines clear and
  orders each column for the fewest crossings. A line between entities several
  columns apart can still need an entity moved by hand.
```

That last sentence turned out to be exactly this project's case. `Game`, `Cell`
and `Move` all sat at `y=100`; `Move` references both `Game` and `Cell`, so
layout puts them in columns 0, 1, 2 of one row and the `Move_Game` line must
cross the `Cell` box. `mxcli layout --dry-run` says so itself:

```
Sudoku: crossings 1 -> 1 (lines crossing lines 0 -> 0, lines through a box 1 -> 1)
```

**It would have moved all three entities and fixed nothing** — and it says that
before you run it. A suggestion that names its own failure case, and a `--dry-run`
that proves it in one line, is the counter-example to #63, where a message named
a replacement that silently changed meaning.

Fixed by taking `Cell` off that row: `alter entity Sudoku."Cell" set position
(400, 340)`. Probed for the minimum that works — `y=300` still reports
`MPR021=1`, because the box itself intersects the line; `y=340` clears it. Both
`mdlsource/01-domain-model.mdl` (so a build from scratch is right) and the stored
model (because `create entity if not exists` only places an entity it creates)
carry it, with the reason in a comment so the next person does not "tidy" the
three entities back into one row.

### `CONV022`'s zero vouches for #74

`CONV022 (CommitSkipsBeforeCommit)` flags `commit without events` on an entity
that has a before-commit handler, which then does not run. This project now has
**21** `commit without events` statements, and #74 created several of them by
folding `change`+`commit` pairs into one activity with `commit without events`.
If any entity had a before-commit handler, that refactor would have silently
disabled it.

`CONV022` reports 0, and the reason is checkable rather than lucky:
`CATALOG.ENTITY_EVENT_HANDLERS` has **0 rows**. So there was never an event
handler to skip, and last month's fold is sound for a reason, not by chance. A
new rule retroactively clearing an old refactor is the nicest thing a linter has
done for this project.

`CONV023` (partial commit on error), `CONV024` (commit before validation) and
`MPR022` (agent/MCP documents naming a document the project lacks) also report 0.

### The 22 `CONV012` findings are real, and left alone on purpose

```
ℹ Exclusive split in 'Sudoku.ACT_ApplyValue' is captioned with its whole condition
  ($Game/NotesMode and $Cell/Value = empty). Studio Pro draws the caption inside
  the diamond, where a long condition wraps mid-token.
  → Caption the decision with a short phrase, e.g. 'Order valid?'
```

Accurate: 22 decisions across the engine flows use the condition as the caption.
The remedy needs a human-meaningful phrase per decision — `'Notes mode?'`,
`'Square empty?'` — which is judgment, not a transformation, so it is not
something to script. The rule rates them `info`, the gate passes with them
(`22 below the failure threshold`), and **the baseline was deliberately not
re-recorded**, so they keep being reported rather than quietly absorbed.

That leaves the gate reporting 22 new findings on every run, which is the noise
problem #76 was about — so this is a decision with a short shelf life, not a
resting state. Either the captions get written or the findings get accepted into
the baseline on purpose; what should not happen is a third pass where the 22 are
still scrolling past unread.

### Everything else held

Pages 17/20 pass 1 and **20/20 pass 2**, microflows 50/50, `mx check` 0 errors,
tests 44/44, `brain check` OK. The branch was fast-forwarded onto `main` first:
PR #22 merged on 2 December, so per this repo's convention follow-up work
restarts from the default branch rather than stacking on merged history — and
with 0 commits ahead, that was a fast-forward, not a rebase.

### Not reached

271 commits is far more than one small project can exercise: `feat(cdc)`,
the OData and business-event work, and most of the 29 `check` additions have no
construct here to fire on. Recorded as untested rather than as passing.

---

## 78. Writing the 22 decision captions: eight loop bodies, and one `MPR008` overlap gone

> **`CONV012` 22 → 0.** Each caption is a short question naming the decision, not
> a restatement of its condition. Getting them into the stored model took eight
> `replace body of <loop>` statements, because a caption on a decision inside a
> loop is exactly what `create or modify microflow` will not splice.

The captions, read out of the surrounding code rather than paraphrased from the
condition:

| flow | condition | caption |
|---|---|---|
| `ACT_ApplyValue` | `$Game/NotesMode and $Cell/Value = empty` | `Pencil a note?` |
| `ACT_LogMove` | `$Game = empty or $Cell = empty` | `Nothing to log?` |
| `ACT_DealGame` | `$c < 8 and substring($regions …) != substring(…$i + 1…)` | `Region edge right?` |
| `ACT_DealGame` | `$r < 8 and substring($regions …) != substring(…$i + 9…)` | `Region edge below?` |
| `ACT_DealGame` | `$c = 2 or $c = 5` | `Box edge right?` |
| `ACT_DealGame` | `$r = 2 or $r = 5` | `Box edge below?` |
| `ACT_DealGame` | `$isDiagonal and ($r = $c or $r + $c = 8)` | `On a diagonal?` |
| `ACT_DealMix` | `substring($puzA …) != '0' or substring($puzB …) != '0'` | `Given in either grid?` |
| `ACT_DealMix` | `$inA = false and $inB = false` | `Outside both grids?` |
| `ACT_DealMix` | `($inA and ($c = 2…)) or ($inB and ($c = 8…))` | `Box edge right?` |
| `ACT_DealMix` | `($inA and ($r = 2…)) or ($inB and ($r = 8…))` | `Box edge below?` |
| `ACT_DealMix` | `$inA and $inB` | `Shared square?` |
| `ACT_MarkPeers` | `$sel > 0 and $C/Value = $sel` | `Same digit as selection?` |
| `ACT_Refresh` | `$correct = $playable and $playable > 0` | `Board solved?` |
| `ACT_SolveGrid` | `parseInteger(substring($Regions, $i, 1)) = $rk` | `Cell in this region?` |
| `ACT_SolveGrid` ×2 | `$u >= 9 and $u < 18` | `Column unit?` |
| `ACT_SolveGrid` ×2 | `$u >= 18 and $u < 27` | `Box unit?` |
| `SUB_ValidateGrid` | `$verdict = 'OK' and find($Grid, '0') >= 0` | `Grid incomplete?` |
| `SUB_ValidateGrid` | `$verdict = 'OK' and length($seen) != 9` | `Unit not nine squares?` |
| `TST_GenMixValid` | `substring($a …) != substring($b …)` | `Overlap mismatch?` |

`ACT_SolveGrid`'s pair is the clearest case for the rule: `$u` is a unit index,
0–8 rows, 9–17 columns, 18–26 boxes. `$u >= 9 and $u < 18` tells a reader
nothing; `Column unit?` tells them everything, and the condition is still one
click away. That is the whole value of the rule, and it is invisible until you
read the code around the decision — which is why this was never scriptable from
the condition text.

### Eight loop bodies, because a caption is a change to a decision

Three flows took the captions by ordinary splice (`ACT_ApplyValue`,
`ACT_LogMove`, `ACT_Refresh` — all top-level decisions). The other six refused:

```
✗ exec would refuse this statement: create or modify microflow Sudoku.ACT_DealGame:
  … the While at (2367, 1150) changes inside its body: a decision in it (the If at
  (1490, 80)) is changed or taken out; inside a loop body the splice inserts, drops
  and replaces plain activities only — not a decision …        [MDL-V1-REBUILD]
```

Same wall as #74, six times over. Rather than hand-write six extractions, I
computed which loops actually needed rebuilding by walking the source and
recording the **outermost** enclosing loop of every caption added — one replace
of an outer body covers every nested decision inside it:

| flow | loops to rebuild |
|---|---|
| `ACT_DealGame` | `while $i < 81` **@2** |
| `ACT_DealMix` | `while $i < 9`, `while $i < 225` |
| `ACT_MarkPeers` | `loop $C in $Cells` |
| `ACT_SolveGrid` | `while $rk < 9`, `while $progress and $guard < 60` |
| `SUB_ValidateGrid` | `while $u < 9 and $verdict = 'OK'` |
| `TST_GenMixValid` | `while $i < 3 and $verdict = 'OK'` |

Two things that analysis caught which reading the error messages would not:

- **`ACT_DealGame` has two loops with the identical header `while $i < 81`.** My
  extractor refused with `AMBIGUOUS: 2 loops match` instead of taking the first,
  and the captions turned out to be in the **second** (the cell-styling pass, not
  the digit-placing one), so the target carries `@2`. A generator that silently
  picked occurrence 1 would have rebuilt the wrong loop with the wrong body —
  and it would have checked clean.
- **The refusals named inner loops, not the ones to replace.** `TST_GenMixValid`'s
  message pointed at `while $j < 3 and $verdict = 'OK'`; the caption's outermost
  enclosing loop is `while $i < 3 …`. Following the message literally would have
  left the outer loop's copy of the decision untouched and needed a second round.

All eight passed `check` before anything was written, the whole sequence was
rehearsed on a scratch copy first, and only then applied.

### Result

| | before | after |
|---|---|---|
| `CONV012` | 22 | **0** |
| `MPR008` — overlapping activities | 2 | **1** |
| lint total | 473 | **450**, 0 errors |
| `mx check` | 0 errors | 0 errors |
| tests | 44 of 44 | 44 of 44 |
| page round trip pass 2 | 20 of 20 | 20 of 20 |
| microflow round trip | 50 of 50 | 50 of 50 |

**One of [#684](https://github.com/ako/mxcli/issues/684)'s two `MPR008` overlaps
is gone**, unasked: rebuilding those loop bodies re-laid out the activities
inside them and resolved one. The gate reported it as the thing gates almost
never report:

```
lint     PASSED   0 new, 450 pre-existing (357 warnings, 93 info), 1 resolved
```

That `1 resolved` is [#2506](https://github.com/ako/mxcli/issues/2506)'s fix
doing its job on a real improvement rather than on the probe I filed it with.
Nice to see the loop close: found by accident while testing the gate, filed,
fixed upstream in two days, and now reporting actual progress on this project.

Baseline re-recorded at **450 findings from 70 rules** — the 22 are gone because
they were *fixed*, not accepted, and the five new rules of #77 are now recorded
so the "ran and are not in the baseline's recorded rules" note is quiet again.

---

## 79. `MDL108` covers a dropped domain-model member, not a dropped document — filed as #2915

> **Found while weighing whether to rebuild six flows by dropping them.** A
> script that drops a microflow seven documents call reports `Check passed!`, and
> `mx check` then reports **24 errors**. The attribute case is the control: it is
> caught, with a message naming every user.

`MDL108` arrived in #75 and is one of the strongest checks this project has met —
dropping `Game.Message` names all seven documents still using it and the exact
mxbuild errors to expect. Its coverage, though, is narrower than the symmetrical
cases. Each row below drops something other documents still use, on a fresh copy:

Re-measured on `45db12f9e` before filing, and the line falls between
**documents** and **domain-model members**, not where I first put it:

| dropped | `check --references` | `mx check` after |
|---|---|---|
| **microflow** `ACT_DealGame` (6 callers) | **`Check passed!`** | **24 errors** |
| **page** `Game_Play` | **`Check passed!`** | **10 errors** |
| **enumeration** `Variant` | **`Check passed!`** | **15 errors** |
| **nanoflow** `NF_ToggleNotes` (2 callers) | **`Check passed!`** | **2 errors** |
| attribute `Game.Message` (7 users) | `MDL108` ✔ | 9 |
| association `Move_Game` | caught ✔ | 5 |
| entity `Cell` | caught ✔ | 135 |

So `MDL108` does exactly what its own description says — "an attribute, entity or
association" — and the gap is that no equivalent exists for a document. My first
note had `association` untested and guessed the split wrongly as
"attribute vs everything else".

Two details the verbatim output gave up, both sharper than the bare table:

- **The check's own summary line sits right beside the gap.** It prints
  `✓ … no unstated member drops, no drop of a member still in use, …`. That is
  true, and strictly about *members* — but a reader who has just written
  `drop microflow` reads it as covering their statement.
- **`exec` warns about grants, not about the references it breaks.** For a
  microflow or page it names the grants it removed and how to re-grant them, and
  says nothing about the six callers now dangling. The attribute case does the
  opposite and does it well, naming every user and the exact mxbuild codes. So
  "exec warns" — which is what I wrote first — is true but not reassuring: the
  warning is about something else.

**Filed as [#2915](https://github.com/ako/mxcli/issues/2915).** Checked against
[#2468](https://github.com/ako/mxcli/issues/2468) first, which is a false
negative *inside* `MDL108`'s attribute scope (an attribute reached through a
snippet parameter is missing from the catalog); here the references are in the
catalog — `LIST CALLERS OF` finds all six — and the statement form simply is not
checked. Same shape as [#1821](https://github.com/ako/mxcli/issues/1821), which
was fixed by extending the check to the symmetrical forms.

**A harness note, because it nearly produced a fabricated issue.** The first
re-run put a label with a space into a path variable, so `tar` and `cd` took it
as two arguments, every row ran against an empty directory — and every row still
printed `check=missed`. Five rows of "confirmed" from a test that measured
nothing. The tell was the `mx check` column coming back blank. The table above
is from a harness that asserts the project exists, that `exec` actually wrote
something, and that `mx check` returned a verdict, before it records a row.
Third time this document has caught a harness agreeing with its author
(#51, #71, #78's ambiguous loop) — the pattern is now reliable enough to plan
for: **a sweep that confirms a hypothesis on every row has not been validated
until something in it has failed.**

---

## 80. v0.38.0: ten new rules, and `CONV029` independently names the spec's "do not copy" list

> **199 non-merge commits across three releases, gate clean.** Six new findings,
> all from one rule, and all six name dependencies the specification written the
> previous day had already marked as droppable — arrived at from the other
> direction.

`scripts/verify.sh` on `beebe0e03`: lint `6 new (6 info), 450 pre-existing`,
`mx check` 0 errors, pages 17/20 pass 1 and **20/20 pass 2**, microflows 50/50,
tests 44/44, `brain check` OK, exit 0.

### Ten new rules, six findings

The gate's note named "ARCH004, ARCH005, CONV026, CONV027, CONV028, CONV029,
PERF002, PERF003 and 1 more" — comparing the baseline's recorded rules against
the current set gives **ten**: the eight named plus `CONV025` and `PERF004`.
Worth doing that diff rather than trusting the abbreviation; "and 1 more" was two.

| rule | what it looks for | findings here |
|---|---|---|
| `CONV029` UnusedMarketplaceModule | a Marketplace module nothing references | **6** |
| `ARCH004` MultiContextModule | a module whose documents form several clusters | 0 |
| `ARCH005` MarketplaceInternalUse | app code reaching into a module's internals | 0 |
| `CONV026` ValidationStopsAtFirstFailure | validation that returns on the first bad field | 0 |
| `CONV027` LiteralEndpoint | a REST URL written as a literal | 0 |
| `CONV028` DuplicatePageDataSource | two widgets loading the same data on one page | 0 |
| `PERF002` QueryPerIteration | a retrieve or connector call inside a loop (N+1) | 0 |
| `PERF003` InMemoryAggregation | aggregating in the flow instead of the database | 0 |
| `PERF004` NestedLoopJoin | two lists matched with nested loops (N×M) | 0 |
| `CONV025` ScatteredCommits | one entry point committing an entity in several flows | off by default |

The zeros are worth a sentence, because three of them are the rules most likely
to fire on an engine like this one. `PERF002`, `PERF003` and `PERF004` all look
for database work inside loops — and this app's loops are string arithmetic over
an 81-character grid, not retrieves. The grid engine never touches the database
inside a loop; it materialises `Cell` rows once, after the string work is done
(§ specification 5–6). That the performance rules stay silent on a project whose
flows are *full* of nested loops is a good sign for the rules, not just for the
project.

`CONV028` staying silent also confirms the board pages are not double-loading:
each is one data view over the `Game` with one gallery over its cells.

### `CONV029` and the specification agree, from opposite directions

All six findings are the same rule naming six modules:

```
Marketplace module Administration is installed but nothing in the app uses it:
  none of its 21 documents is referenced from the app's modules, navigation, settings …
```

— and the same for `Atlas_Web_Content` (89 documents), `DataWidgets` (5),
`FeedbackModule` (51), `NanoflowCommons` (50) and `WebActions` (9).

Those are **exactly** the six the specification's "do not copy" section had
reached by a different route the day before: reading what the four pages and
fifty flows actually reference. One was derived from the app's own structure, the
other computed from the reference graph, and they landed on the same six. That is
the most useful kind of confirmation — two independent methods, one answer.

The specification has been sharpened with what this pass measured precisely:
**`Atlas_Core` plus one widget package is the whole requirement.** Of the 33
widget packages the template ships, the four `Sudoku` pages place exactly one
pluggable widget — `com.mendix.widget.web.gallery.Gallery` — and `Home` places
none. Every other widget in the project (Combobox, Data Grid 2 and its filters,
Charts, Maps, sliders, Badge) appears only on `Administration`'s pages.

**One trap that `CONV029` cannot warn about, now recorded in the spec.** The
finding says the `DataWidgets` *module* is unused, and it is right: that module
holds only the `Filter_Operators` enumeration. But the **Gallery widget package
is not part of the module** — it lives at
`widgets/com.mendix.widget.web.Gallery.mpk`. Removing the module is safe;
removing "DataWidgets and its widgets" in one sweep would take the Gallery with
it and break all three board pages. The rule is accurate at the level it works
at, and acting on it needs one more fact than it carries. Checked before
believing the finding, because "the boards use a gallery and the gallery is a
DataWidgets widget" looked at first like a false positive.

### Not acted on

The six are accurate and point at real cleanup — about 225 documents of unused
Marketplace module — but removing Marketplace modules is a change to the app, not
a verification of a build, and nobody asked for it. **The baseline was
deliberately not re-recorded**, so they stay visible rather than being absorbed;
the gate passes with them because they are `info`.

### Not reached

199 commits weighted toward `fix(check)` (21) and `fix` (36). The REST, OData and
business-event checks have nothing to fire on here, and `CONV025` is off by
default. Recorded as untested rather than as passing.

---

## 81. Five describe fixes, zero bytes changed — and a new MDL sugar that only works on the write path

> **62 commits, gate identical on every row.** Rather than record another
> "no movement", this pass rebuilt the previous build and diffed **all 73
> descriptions** this project has: 20 pages, 50 microflows, 3 entities. Not one
> byte moved. Separately, a new MDL form that the previous build refused now
> works — and `describe` hands back something other than what you wrote.

### Proving a non-result instead of asserting one

The batch's most interesting cluster is five `fix(describe)` commits, and
`describe` is what this document's headline metric is built on. The gate said
pass 1 was still 17 of 20 and pass 2 still 20 of 20, which is consistent with
"nothing changed" — and equally consistent with two changes cancelling out.

The scratchpad was empty (fresh container), so there was no previous binary to
compare against. Building `beebe0e03` from source took about two minutes, which
is cheap next to guessing:

| compared | differing |
|---|---|
| 20 pages | **0** |
| 50 microflows | **0** |
| 3 entities | **0** |

**Zero of 73.** The five describe fixes changed nothing this project can see.

### Why, which is the part worth keeping

A construct audit explains the zero rather than leaving it a coincidence. Each
`fix(describe)` and `fix(check)` in this batch targets something, and this
project has almost none of it:

| the fix targets | present here |
|---|---|
| `on error continue` inside an error handler | **0** |
| `CASE` / enum split outcome sides | **0** |
| a background image's setting and content widgets | **0** |
| `TabIndex` on built-in widgets | **0** |
| `returns Void` for a code action | **0** (no Java/JS actions in `Sudoku`) |
| a list variable in a retrieve's XPath | **0** (no XPath retrieves) |
| the classic layout table (`Forms$Table`) | **0** |
| widget texts in the default language, **with tooltip params** | `contentparams` ×36, **tooltips 0** |

So exactly one targeted construct exists here — `contentparams`, 36 uses — and
the fix that touches it is about tooltip parameters and non-default languages.
This project is single-language `en_US` with no tooltips, which is why that one
lands as a no-op too. A zero with a reason behind it is worth more than a zero.

### `$x = call …` now re-assigns a variable in scope

`036c293a91 feat(microflows): a call re-assigns an existing variable in scope
(#1257)`. Probed both builds with the same script — a `declare`, then two calls
writing back into the same variable:

```mdl
declare $grid String = '';
$grid = call microflow Sudoku.SUB_ShuffleSolution();
$grid = call microflow Sudoku.ACT_SolveGrid(Grid = $grid, Diagonal = false, Regions = '');
```

**Previous build — refused**, and the refusal was right about the platform:

```
✗ '$grid' is created twice in this microflow — first by declare, then by call
  microflow. A microflow's variable names are unique flow-wide (branches and loop
  bodies do not open a scope), so mxbuild rejects this with CE0111 "Duplicate
  variable name".                                                      [MDL063]
```

**New build — accepted**, and `mx check` reports 0 errors. It works by
**desugaring**: each call keeps its own output variable and gains a `set`.

```
declare $grid String = '';
$grid2 = call microflow Sudoku.SUB_ShuffleSolution();
set $grid = $grid2;
$grid3 = call microflow Sudoku.ACT_SolveGrid(Grid = $grid, …);
set $grid = $grid3;
```

That is a faithful implementation of what Mendix allows, and the described form
round-trips (`Unchanged microflow`).

**But the sugar is write-only.** A script using it does not round-trip to
*itself*: `describe` prints `$grid2 = call …; set $grid = $grid2;` where the
source said `$grid = call …`. The model is correct and converges, so this is not
a defect — but it is the asymmetry this document keeps meeting from new angles: a
convenience on the write path that the read path does not mirror. Anyone keeping
`mdlsource` as the source of truth and checking it against `describe` should know
the two will differ by construction wherever this form is used. **This project
does not use it**, and on that evidence should not adopt it without deciding
which form `mdlsource` holds.

Probed in a scratch copy throughout; the real project never saw `PROBE_Reassign`
(confirmed: 0 in the model, clean `git status`).

### Unchanged

`CONV029`'s six unused-Marketplace-module findings still stand, still `info`,
baseline still deliberately not re-recorded (#80). Pages 17/20 pass 1 and 20/20
pass 2, microflows 50/50, `mx check` 0 errors, tests 44/44, `brain check` OK.

### Not reached

Of the six `fix(check)` commits, the OQL alias, excluded-code-action, workflow
timer-boundary and duplicate-name fixes have nothing to fire on here. The two
`fix(alter microflow)` commits concern placed fragments, which this project does
not use. `feat(microflows): generate jump to options` is new capability, untested.
Recorded as untested rather than as passing.

---

## 82. Removing the six unused Marketplace modules: 225 documents gone, and `drop module` leaves the demo users behind

> **`CONV029` 6 → 0.** Six modules, ~225 documents, 653 paths deleted, app still
> serving. One real defect found on the way: `drop module` tidies the user-role
> mappings but not the demo users, so the project passes `mx check` and then
> refuses to build.

Acting on #80. Dropped `Administration`, `Atlas_Web_Content`, `DataWidgets`,
`FeedbackModule`, `NanoflowCommons` and `WebActions`, keeping `Atlas_Core` (every
page's layout, the navigation's app icon) and the Gallery widget package.

### What `drop module` does well

```
Removed Administration.Administrator from 1 user role(s)
Removed Administration.User from 1 user role(s)
Dropped module: Administration (2 entities, 1 associations, 8 microflows, 9 pages, 1 snippets)
Removed themesource/administration/ (module theme source; commit the deletion with the model)
Removed javasource/administration/ (module Java source; commit the deletion with the model)
```

It unpicks the **user-role → module-role mappings** by itself, which was the
dependency I had mapped beforehand and expected to have to repair by hand
(`Administrator` ← `Administration.Administrator`; `User` ←
`Administration.User`, `FeedbackModule.User`). It also removes each module's
`themesource/`, `javasource/` and `javascriptsource/` trees and *says* to commit
the deletions with the model. That is the right division of labour and it is
stated rather than left to be discovered.

**It does not touch `widgets/`** — 33 packages before and after. The Gallery
survives, which is what §2 of the specification warned about: the DataWidgets
*module* is unused, but the Gallery widget package is not part of it. Verified
after the fact: definition resolvable, three instances, `galBoard` present.

### The defect: demo users are left dangling

After the drop:

```
[error] [CE1613] "The selected entity 'Administration.Account' no longer exists."
        at Demo user 'demo_administrator'
[error] [CE1613] … at Demo user 'demo_user'
```

Both demo users carried an **Entity** property pointing at
`Administration.Account`, the user entity that module supplies. `drop module`
cleaned up the role *mappings* and left the demo users' *entity reference*
pointing at nothing.

**Correction to an earlier draft of this entry.** It said `mx check` was clean
and only the runtime build failed. That was wrong, and the mistake was mine:
`mx check` **is** mxbuild, and it reported `The app contains: 2 errors.`
immediately. What actually failed silently was nothing — I had conflated the
running app's build #3 failure (Java actions compiling against half-deleted
sources, mid-removal) with `mx check`'s verdict. Caught while building the repro
for the issue, which is the right time to catch it.

So the accurate sequence is a **pre-flight gap**, the same shape as #2915:

| step | says |
|---|---|
| `mxcli check … --references` | **`Check passed`** ← the gap |
| `mxcli exec` | succeeds, reports the role-mapping and source-tree cleanup |
| `mx check` | **`The app contains: 2 errors.`** ← catches it |

`check --references` is the documented pre-flight, so a script that drops a
module passes it and then fails the build.

That is the same family as [#2915](https://github.com/ako/mxcli/issues/2915) —
something that references a dropped thing is left dangling and only mxbuild
notices — but a different target: there it was a document naming a dropped
document, here it is **app security naming a dropped entity**, and the drop that
causes it is `drop module`, which otherwise cleans up thoroughly. **Not filed
yet.**

Fixed here by dropping both demo users and switching the feature off, which is
the honest resolution rather than a workaround: security is `Off` (#73), so no
demo user was ever created and both were dead weight — the exact "nobody chose
this" residue #73 recorded and left alone. The cleanup has now collected it.

Two deprecations surfaced writing that three-line script, each only after the
previous was fixed: `alter project security …` → `alter app security …`
(`MDL-DEPR554`), then `alter app security demo users off` → `alter app security
( EnableDemoUsers: false )` (`MDL-DEPR133`). Both messages named the replacement
exactly; it just takes two rounds to find the bottom.

### Result

| | before | after |
|---|---|---|
| modules | 10 | **4** — `Atlas_Core`, `Sudoku`, `System`, `MyFirstModule` |
| pages in the model | 20 | **5** |
| `CONV029` | 6 | **0** |
| lint total | 456 | **451**, 0 errors |
| `mx check` | 0 errors | 0 errors |
| tests | 44 of 44 | 44 of 44 |
| page round trip pass 2 | 20 of 20 | **5 of 5** |
| microflow round trip | 50 of 50 | 50 of 50 |
| widget packages | 33 | 33 |

**The dropped modules contributed almost nothing to lint** — 456 → 451 is the six
`CONV029` findings minus one new arrival, not ~225 documents' worth. Stock
Marketplace code is clean against these rules; the 450 standing findings were
always this project's own. Worth knowing before anyone expects a cleanup like
this to move the lint number.

The page round trip is now **5 of 5 on pass 2** rather than 20 of 20, because 15
of those 20 pages belonged to the dropped modules. The metric did not improve —
the denominator shrank. Recorded plainly so a later reader does not mistake it
for progress.

### `ARCH004` surfaced once the noise was gone

The one new finding:

> Module `Sudoku` may hold more than one context: at least a fifth of its
> clustered documents fall in each of 2 clusters of the reference graph.

It was silent before and fires now because the clustering is computed over the
app's modules — with ~225 documents of unrelated Marketplace code gone, the
`Sudoku` module's own two clusters became proportionally visible. And it is
**right**: the grid engine (string arithmetic over an 81-character board) and the
move/UI layer (per-`Cell` work driving the pages) really are two groupings — the
specification's own build order separates them for exactly that reason.

Left as-is at `info`. The two clusters are deliberate layering inside one game,
not a modelling error; the rule offers `mxcli brain capture … --accepts
"ARCH004:<reason>"` for recording that judgement, which is the right move if it
ever becomes noise.

### Process notes

Rehearsed three times on scratch copies before touching the project — the first
rehearsal is what caught the demo-user break, the second validated the fix, the
third confirmed the whole sequence end to end. The app's build **#3 failed**
mid-removal (Java actions compiling against half-deleted sources) and **#4
restarted clean**; checked rather than assumed, because a failed build left
behind would have looked like the removal broke the app.

Baseline re-recorded at **451 findings from 79 rules**.

---

## 83. Two issues worth filing, and two that closed themselves

Taking stock after the module removal, against `7a47230391`.

### Verified fixed since they were filed

- **[#2915](https://github.com/ako/mxcli/issues/2915)** — closed as completed,
  and **genuinely fixed**. Re-measured all five forms: `drop microflow`,
  `drop page`, `drop enumeration`, `drop nanoflow` and the `alter entity drop
  attribute` control are now **all caught** by `check --references`. It was 1 of
  5 when filed.
- **[#1821](https://github.com/ako/mxcli/issues/1821)**, **[#1214](https://github.com/ako/mxcli/issues/1214)**,
  **[#2506](https://github.com/ako/mxcli/issues/2506)** — all closed and
  previously re-verified here.

### Filed (1): `drop module` leaves the demo users dangling — [#3186](https://github.com/ako/mxcli/issues/3186)

Finding #82, reproduced during the module removal. `drop module` unpicks the
user-role → module-role mappings and the module's source trees, but not the
**demo users' `Entity` property**. After dropping `Administration`:

```
$ mxcli check drop.mdl -p Sudoku.mpr --references
Check passed                                        <- the gap

$ mxcli exec drop.mdl -p Sudoku.mpr
Removed Administration.Administrator from 1 user role(s)
Dropped module: Administration (2 entities, 1 associations, 8 microflows, 9 pages, 1 snippets)

$ mx check Sudoku.mpr
[error] [CE1613] "The selected entity 'Administration.Account' no longer exists."
        at Demo user 'demo_administrator'
The app contains: 2 errors.
```

A pre-flight gap, not a silently broken model — `mx check` catches it, and an
earlier draft of #82 wrongly said it did not. Nearest relatives are
[#2015](https://github.com/ako/mxcli/issues/2015) (`drop user role` leaving
`AdminUserRole` dangling — same family, different drop and target, closed) and
#2915 (a document naming a dropped document). This one is **app security naming a
dropped entity**, from the drop that otherwise cleans up most thoroughly.

### Filed (2): a flow `layout flows` refuses forever — [#3190](https://github.com/ako/mxcli/issues/3190)

[#684](https://github.com/ako/mxcli/issues/684) is closed as completed, and this
project still reports **one** `MPR008`:

```
⚠ Activities '(merge)' (2815,1730) and '(unnamed)' (2740,1730) overlap in
  microflow 'Sudoku.ACT_Refresh'.                                    [MPR008]
```

Re-running `mxcli layout flows --module Sudoku` does not clear it, and says why:

```
Sudoku.ACT_Refresh: skipped — its ExclusiveMerge has 0 outgoing flows after a
  rebuild where it has 1, so it does not round-trip through MDL
```

So `layout flows` **refuses this flow permanently**, and the overlap it would fix
is therefore unfixable by any mxcli tool. That is the residue #684's closure left
behind, and the cause is one step upstream of layout: a merge node that would not
survive a rebuild.

**The distinction that makes this precise, and that cost a measurement to find.**
The flow round-trips fine through the **splice** path and not through the
**rebuild** path:

| path | result |
|---|---|
| `describe` → `exec` (splice) | **`Unchanged microflow`** |
| `describe` before vs after that replay | **identical** |
| `mx check` after | **0 errors** |
| rebuild, per `layout flows`' own analysis | **ExclusiveMerge loses its 1 outgoing flow** |

So "does it round-trip?" has two answers depending on which writer you ask, and
mxcli is the one telling you they differ. A minimal repro resisted a first
attempt — a plain `if`/`else` inside a `while` lays out fine — so the report
should point at the real flow in the public `ako/mxcli-sudoku`, which is more
useful than a reduction that does not reproduce.

**This also marks a weakness in this document's own gate.** `scripts/verify.sh`
reports "microflows 50/50 round-trip", and that check is `describe` → `check`,
which passes here. It does not exercise the rebuild path, which is where this
flow fails. The 50/50 is true for what it measures and should not be read as
"every flow survives any writer" — the same lesson as #67, where the page metric
meant less than it looked like.

### Not worth filing

- **#81's write-only sugar** (`$x = call …` describing back as `$x2 = call …;
  set $x = $x2;`). The model is correct and converges; it is an asymmetry to know
  about, not a defect.
- `ARCH004`, `MPR019`, `MPR011`, `CONV010`, `CONV009`, `SEC013` — accurate,
  `info`-or-accepted, and deliberate here.

---

## 84. `main @ d1864d9e19`: #3186 fixed better than asked, and a new OData pre-flight check that MxBuild agrees with

Two builds since finding 83's pass: `b415d6935d` (gated green while PR #23 was
being raised, not written up) and `main` at **`d1864d9e19`** (2026-12-20), the
build under test here.

### The delta is three Go files

`git show` on the build clone's `HEAD` printed 12,499 files and 1.8M insertions,
and `git merge-base --is-ancestor` said the previous build was *not* an ancestor.
Both readings are artefacts of the `--depth 1` clone: with no parent recorded,
the commit reads as a root and `git show` diffs it against the empty tree. The
honest delta is `git diff <old> <new>`, which works on any two present objects
whatever the history depth:

```console
$ git diff --stat b415d6935d d1864d9e19 -- '*.go' 'mdl/'
 mdl/executor/check_gap_sweep7_odata_test.go |  60 ++++++++++++++++
 mdl/executor/validate.go                    |   6 ++
 mdl/executor/validate_odata_publish_gaps.go | 103 ++++++++++++++++++++++++++++
 3 files changed, 169 insertions(+)
```

Six paths in all — the three above plus `CHANGELOG.md`, one `mdl-examples/`
file and one `.claude/` file. One new pre-flight validator for published OData
services, and nothing else.

*(Same trap as the `main`-history-rewrite claim in finding 38 and the stale
`nightly` tag in finding 68: in a shallow clone, every question about
**ancestry** is unanswerable until `fetch --unshallow`, while every question
about **content** is exact. Reach for `diff`, not `log`, `show` or
`merge-base`.)*

### The gate: clean

| stage | result |
|---|---|
| `check` | skipped (no scripts given) |
| `lint` | **0 new**, 451 pre-existing (357 warnings, 94 info) |
| `mxcheck` | **0 new, 0 pre-existing** |
| page round trip | pass 1 2/5 unchanged, 3 rewritten · **pass 2 5/5 unchanged, 0 refused** |
| microflow round trip | **50/50** |
| tests | **44/44** |
| `brain check` | OK |

Exit 0. Identical to `b415d6935d` on every row, which is what a one-validator
delta should look like.

### #3186 is fixed — and repoints rather than drops

[#3186](https://github.com/ako/mxcli/issues/3186) (finding 82's defect: `drop
module` unpicks the user-role mappings but leaves every demo user naming the
dropped module's account entity, one `CE1613` each) closed as completed. Re-run
from the exact repro state in the issue — `git archive 48b1f14`, so the project
still has `Administration` and its two demo users:

```console
$ mxcli exec drop.mdl -p Sudoku.mpr
Removed Administration.Administrator from 1 user role(s)
Removed Administration.User from 1 user role(s)
Repointed demo user 'demo_administrator' from Administration.Account to System.User
Repointed demo user 'demo_user' from Administration.Account to System.User
Dropped module: Administration (2 entities, 1 associations, 8 microflows, 9 pages, 1 snippets)
```

`mxcli verify` on the result: **`mxcheck PASSED — 0 new, 0 pre-existing`**. The
two `CE1613` errors are gone.

This is better than either option the issue asked for. I proposed dropping the
demo users or refusing the script; the fix **repoints them at `System.User`**,
the account entity that is always present, in the same output style as the role
lines directly above it. Both demo users survive and keep their roles:

```console
$ mxcli -p Sudoku.mpr -c "SHOW DEMO USERS"
| demo_administrator | Administrator |
| demo_user          | User          |

(2 demo users)
```

Worth noting for its own sake: my issue's "Expected" section listed two
remedies and ranked them, and the fix took neither. A repair that keeps the
user's data working beats both a deletion and a refusal — the demo users were
never the thing that was wrong.

`check --references` still passes the script, which is now the correct
behaviour: there is nothing left to warn about.

### The new OData check, measured against a real MPR

The validator's own comment says each case was measured on **MxBuild 11.16.1**,
one project per case. This project is on **11.13.0**, and its unit test
(`wfgCheck`) builds a synthetic in-memory script, so neither establishes that
the check fires correctly against a real `.mpr` on this Mendix version. The
Sudoku app publishes no OData at all, so I added a non-persistent entity, a list
microflow and two keyed entities to a scratch copy and ran the documented matrix
through `check --references`:

| case | verdict | code |
|---|---|---|
| non-persistent entity, `ReadMode: source` | **refused** | `CE6603` |
| non-persistent entity, `InsertMode: source` | **refused** | `CE6589` |
| one entity published twice | **refused** | `CE0304` |
| two entities sharing one exposed set name | **refused** | `CE7036` |
| an exposed member the entity does not have | **refused** | `CE1613` |
| keyed persistent entity, inherited + own attribute | passed | — |
| non-persistent entity, `ReadMode: microflow` | passed | — |
| an association exposed from one end, both entities published | passed | — |

Five of five refused with exactly the documented code, three of three controls
clean. No false positives.

Two things the matrix established that the unit test cannot:

**`exec` refuses too, and writes nothing.** The gap is closed at both gates, not
just at `check`:

```console
$ mxcli exec bad-nonpersist.mdl -p Sudoku.mpr
Refusing to execute: 1 unresolved reference(s) above. Nothing was written.
  Fix them, or re-run with --no-check to apply the script anyway.
```

**MxBuild 11.13.0 agrees.** Forced through with `--no-check`, the mxcheck stage
reports the same code the pre-flight predicted, so this closes a real gap on
this version and not only on the 11.16.1 it was measured against:

```console
mxcheck  FAILED   1 new, 0 pre-existing
    [error] CE6603 Sudoku.Published OData service 'Api' / Published entity 'Draft':
            Action 'Read from database' is not supported, because the entity is non-persistable.
Result: FAILED (exit 20)
```

Exit 20 = 16 + 4, the documented `mxcheck` bit from finding 75. Pre-flight and
build in agreement, in both directions.

### A pre-existing check caught my own bad test

My first attempt at the persistent control published `Sudoku.Cell` with `Row` as
the key, and it was refused — by a rule that is not part of this change:

```
✗ publish entity Sudoku.Cell in odata service Sudoku.Api: KEY Row has no unique
  validation rule, which Mendix requires of a single key attribute on a persistent
  entity (CE6624 …)                                              [MDL-ODATA09]
  → Declare the attribute unique — `Row: String(200) unique` in the entity, or
    `alter entity Sudoku.Cell modify attribute Row unique` for a stored one.
    Not null or an index does not count.
```

Correct, and the remedy line names both the create-time and the alter-time
spelling. The same run caught a second mistake of mine, a `CE1613` for an
attribute I had guessed rather than looked up (`Move.MoveIndex`; the real one is
`Seq`). Two invalid test cases rejected before they could be mistaken for tool
defects — the failure mode finding 79 describes, caught this time by the tool
rather than by me.

### #3190 is unchanged

[#3190](https://github.com/ako/mxcli/issues/3190) (`layout flows` skips
`ACT_Refresh`, so its one `MPR008` overlap can never be cleared) still
reproduces word for word, as expected — nothing in this delta touches flow
geometry:

```console
Sudoku.ACT_Refresh: skipped — its ExclusiveMerge has 0 outgoing flows after a rebuild
  where it has 1, so it does not round-trip through MDL
0 flows laid out, 50 already laid out, 1 skipped.
```

`MPR008` still at 1 afterwards. The only open issue filed from this project.

### Verdict

A better mxcli than the previous build, by a narrow and well-chosen margin:
nothing broke, the one change is a pre-flight check that refuses six build
errors `check` used to let through, and the fix for #3186 repairs the model
instead of refusing the script.

---

## 85. Upgrading to Mendix 11.18.0 — and walking straight into the false success the skill warns about

Done on mxcli `d1864d9e19`. The project is now on **11.18.0**, converted by
`mx convert`, gate clean, app running.

The route there is worth recording in full, because I got it wrong first in
exactly the way mxcli's own skill predicts, and **every gate I had passed**.

### The skill I did not read

mxcli ships a skill pack called **`upgrade-mendix-version`**
(`cmd/mxcli/skills/upgrade-mendix-version/SKILL.md`, 221 lines). I never looked:
I searched `mxcli --help`, grepped the Go source for a writer of
`_ProductVersion`, found none, and concluded there was no upgrade path. The
command list and the source were both true and both beside the point — the
knowledge was in a skill, and the build log prints `skill index: … 92 already
current` on every run.

Its opening table names what I then did:

| what you do | what you see | what is true |
|---|---|---|
| `mxbuild --loose-version-check` | `BUILD SUCCEEDED` | the project is still on the old version |
| `UPDATE _MetaData SET _ProductVersion` | the project reports the new version, and mxcli agrees | every unit is read against the wrong schema |

I hit the first and correctly rejected it. Then I did the second.

### The wrong route, and why it looked right

Stamp `_MetaData` to the target version, then run `mxcli fix property-sets` to
fill the units. It is not a stupid idea — `property-sets` really does normalise
units against the project's Mendix version, and the measurements were real:

| project version | units needing completion |
|---|---|
| 11.13.0 (as it was) | 0 of 126 |
| 11.18.0 (after stamping) | 17 of 126, **526 keys added** |

That gap is genuine. And everything downstream went green: strict MxBuild 11.18
build, `mx check` 0 findings, lint 451 with 0 new, pages 5/5 on pass 2,
microflows 50/50, tests 44/44, `brain` OK, app booting on the 11.18 runtime and
playing with no JavaScript errors. **Seven independent checks, all passing, on a
project that had not been converted.**

Worse, I destroyed the one signal that would have caught it. The skill's whole
decision procedure is to compare `_SchemaHash` against a reference from the
target version — same means "label", different means "a converter must run". I
**wrote the reference value in by hand** as part of the stamp. After that, my
hash matched the reference by construction. The check could only ever agree with
me.

### What `mx convert` does that the stamp did not

`mx convert` sits beside `mxbuild` in the toolset and takes the app **directory**:

```console
$ mx convert --in-place <app-dir>
The mpr file version is '11.13.0'.
Converting the mpr file.
The project contains 0 errors, 10 warnings and 2 deprecations.
mx convert finished.
```

Run against the pre-upgrade commit, it lands on the same `_SchemaHash` my stamp
had asserted — so the stamp's *value* was right. The difference is in the units,
and `fix property-sets --dry-run` states it in one line each:

| | units needing completion | **mixed property names** |
|---|---|---|
| my stamped + `property-sets` project | 0 | **11** |
| `mx convert`'s output | 0 | **0** |

Those 11 are not cosmetic. `fix property-sets`' own help says what they cost:

> Mendix's merge and diff engine compares two revisions of an element by its
> property NAMES and throws when they differ. … every diff, merge and the
> Version Control panel fail

`property-sets` had reported them honestly both times — *"no value measured on
Mendix 11.18.0 fills them"*, and it declines to invent a value it has not
measured, which is the right call for a tool that is guessing. `mx convert` is
not guessing: it is Mendix's own converter, it knows what 11.18 writes, and it
filled all eleven. A byte comparison says the same thing more loudly — 98 of 126
units differ between the two results.

So the stamp route produced a project that **builds, checks, tests and runs**,
and that would have failed the first time anyone tried to merge a branch of it.
That is a far worse failure than a red gate, because nothing points at it.

### The upgrade, as actually shipped

```console
$ mxcli setup mxbuild --version 11.18.0      # and mxruntime
$ cp -a Sudoku /tmp/probe && mx convert --in-place /tmp/probe   # a copy first
$ mprhash /tmp/probe/Sudoku.mpr              # equals the reference → converted
$ mx convert --in-place Sudoku
```

Converting a copy and checking its hash *before* touching the real project is
the step that makes this safe rather than lucky — and it only works if the
reference comes from somewhere other than your own hand.

| check | 11.13.0 | **11.18.0 (converted)** |
|---|---|---|
| lint | 451 (357 warnings, 94 info) | **451, 0 new, 0 fixed** |
| `mx check` | 0 | **0** |
| page round trip, pass 1 | 2/5 | **3/5** — one more page normalised |
| page round trip, pass 2 | 5/5 | **5/5** |
| microflow round trip | 50/50 | **50/50** |
| MDL tests | 44/44 | **44/44** |
| `brain check` | OK | **OK** |
| mixed property names | 11 | **0** |
| MPR v2 storage | intact | **intact** — `mprcontents/` present, `.mpr` 32 KB |

The app boots on the 11.18.0 runtime, registers with the hub and plays: 81
cells, a dealt board, no JavaScript errors.

### Two deprecations, visible only with `-d`

The skill says to run `mx check -d`, because deprecations are hidden without it.
Ours:

```
[deprecation] [CW0700] The old string behavior is deprecated and will be removed
              in Mendix 12. … at Runtime settings
[deprecation] [CW2512] Java versions below 25 are deprecated for deployment.
```

`CW0700` is the one the skill calls out as a Mendix 12 blocker, cleared with
`alter settings webui (EnableNewStringBehavior: true);`. It changes null
handling, so it is a behaviour change rather than a tidy-up, and it was left
open deliberately rather than folded into an upgrade commit.

**Cleared since, in its own commit.** Every `''` comparison in this app is on a
local string variable declared or assigned `''` — never on a nullable attribute
— so the semantics it changes are not ones this model depends on. Applied, the
44 microflow tests still pass, the gate is clean, and the solved-game screenshot
renders its string-typed labels (`DateLabel`, `Message`, `ElapsedLabel`) exactly
as before rather than blank, which is the failure mode worth checking for. One
deprecation remains, `CW2512` (Java below 25), which is the environment's rather
than the model's.

### What this is really a finding about

Not about mxcli, which was right at every step: `property-sets` reported the 11
names it could not fill instead of guessing, `verify` refused to compare an
mxcheck baseline across Mendix versions (exit 2, "could not run"), and the skill
had the whole procedure written down including the exact trap. The finding is
that **a green gate is evidence about what the gate measures and nothing else**,
and that when a tool ships knowledge in a form you did not think to look at, the
absence of a command proves nothing. Finding 83's lesson — that my own bad test
cases are the likeliest explanation for a surprising result — has a sibling
here: my own bad *procedure* is the likeliest explanation for a suspiciously
easy success.

---

## 86. Removing `MyFirstModule`: `drop module` drops valid user roles, and the gate passed on a build it had not run

The 10 `A11Y001` warnings finding 85's lint refresh added were all on
`MyFirstModule.Home_Web` — the default starter page `mxcli new` leaves behind,
which the Marketplace cleanup of finding 82 did not touch. Removing the module
clears them. It also found a defect that is the sharpest one this project has
produced, because the broken model passes `mx check`.

### The cascade

`MyFirstModule` is genuinely unreferenced — `mxcli refs` reports nothing points
at it, navigation's home page is `Sudoku.Home`, and `check --references` passes
the drop script. Running it:

```console
$ mxcli exec drop.mdl -p Sudoku.mpr
Dropped invalid user role: Administrator
Dropped invalid user role: User
Dropped module: MyFirstModule (1 microflows, 1 pages)
```

The project's two user roles are gone — and they were not invalid. Before the
drop:

```
Administrator  ModuleRoles: (System.Administrator, MyFirstModule.User), ManageAllRoles
User           ModuleRoles: (System.User, MyFirstModule.User)
```

Each keeps a `System` role after `MyFirstModule.User` is removed. `drop module`
dropped them anyway, which took the **admin user role's target** with it:
`describe app security` still reported `Admin User Role: Administrator` with
`User Roles: 0`.

**Unmapping first does not help.** Running
`alter user role … drop module roles (MyFirstModule.User)` *before* the drop, so
each role held only its `System` role, still produced both
`Dropped invalid user role:` lines. So a project module role is what counts as
valid, and `System` roles do not.

### What the broken model does

| check | verdict |
|---|---|
| `mxcli check --references` on the drop script | **passes** |
| `mxcli lint` | **0 new** |
| `mx check` / the `mxcheck` stage | **0 errors, 0 new** |
| `mxbuild --target=deploy` | **BUILD SUCCEEDED** |
| `mxcli run --local` / `test --local` (the `--serve` path) | **crashes** |

The crash is unhandled, with no model diagnostic at all:

```
ERROR: System.NullReferenceException: Object reference not set to an instance of an object.
   at Mendix.Modeler.Deployment.CoreMetadataWriter.WriteMetadataProperties(IProject project,
      JsonWriter writer, Boolean isLocalDeployment) in …CoreMetadataWriter.cs:line 51
   at Mendix.Modeler.Deployment.MetadataFileGenerator.GenerateMetadataFile(…)
```

That `isLocalDeployment` parameter is why `--target=deploy` survives and the
local path does not: only the local branch writes the property that is null.

**mxcli already knows this failure.** Its own `manage-security` skill documents
it, one level up:

> Its user role. `drop user role` **refuses** the administrator's role (a
> dangling one passes mx check and crashes every build), so move it before
> dropping the template role.

So the guard exists on `drop user role`. `drop module`'s cascade reaches the
same end state without passing through it.

### The removal that works

Give both user roles a module role from a module that is staying, and the
cascade has nothing to call invalid. `Sudoku.User` already existed:

```console
Added module roles Sudoku.User to user role Administrator
Added module roles Sudoku.User to user role User
Removed MyFirstModule.User from 2 user role(s)
Dropped module: MyFirstModule (1 microflows, 1 pages)
```

Both roles survive **with their original identities**, which matters: recreating
them afterwards by name also builds under `--target=deploy`, and still crashed
the local build. A role recreated by name is a different role.

Result: gate clean, 16 lint findings resolved, `mx check` 0, app boots and plays.

### The gate lied once, and it is worth knowing why

Between the broken drop and the fix, one `scripts/verify.sh` run reported
`tests 44/44` and `== verify: clean` on a model whose build was broken. The test
stage had reused a warm `deployment/`; the build it reported on was the previous
one. Deleting `deployment/` and re-running turned the same model red.

This is the finding-85 shape again, one layer down. There, seven checks passed
on an unconverted project; here, a green test line attested to a build that was
never run. **A check that can reuse a previous result is not measuring the
current state unless it is made to.** The property-sets stage added in finding 85
is immune — it reads the model — but the test and round-trip stages are not, and
a cold `deployment/` is the only thing that makes them honest.

### Worth filing

`drop module` should refuse, or repair, rather than cascade — the same shape as
[#3186](https://github.com/ako/mxcli/issues/3186), where `drop module` left demo
users pointing at a dropped entity and the fix was to repoint them. Here it
should keep a user role that still holds any module role, and in any case never
drop the role app security names as the administrator's, which `drop user role`
already refuses to do.

---

## 87. `main @ 1eb4a5936c`: #3211 fixed, testflows work end to end, and one residue in the brand-new flow sweep

Build under test: **`main` at `1eb4a5936c`** (2026-12-21). The span since finding
84's `d1864d9e19` is much larger than the last few — **172 files, ~6,000
insertions**, against the six-path delta of the previous pass.

### The gate: clean

| stage | result |
|---|---|
| `lint` | **0 new**, 386 pre-existing (291 warnings, 95 info) |
| `mxcheck` | **0 new, 0 pre-existing** |
| page round trip | pass 1 2/4 · **pass 2 4/4** |
| microflow round trip | **50/50** |
| tests | **44/44** |
| `brain check` | OK |
| property sets | **0 incomplete, 0 mixed** |

Exit 0. Notable because this release changes how app-module elements are stored
on 11.18 (export level `API` rather than `Hidden`, ako/mxcli#3222) — a storage
change across every element of the `Sudoku` module, and the round trips did not
move.

### #3211 is fixed

[#3211](https://github.com/ako/mxcli/issues/3211) — finding 86's defect, where
`drop module` deleted user roles that still held valid module roles, took the
administrator's role with them, and left a model that passed `mx check` and
crashed every local build — closed as completed, triaged `class:urgent`.

Re-run from the exact pre-removal commit (`git archive 7d7eb27`), with **no
workaround**, where the old build printed `Dropped invalid user role:` twice:

```console
$ mxcli exec drop.mdl -p Sudoku.mpr
Removed MyFirstModule.User from 2 user role(s)
Dropped module: MyFirstModule (1 microflows, 1 pages)
```

Both roles survive, `Admin User Role: Administrator` resolves against
`User Roles: 2`, the deploy build succeeds, and `test --local` — the build that
used to die with the `NullReferenceException` — reports **44/44**.

The fix also went further than the report asked: under Prototype or Production
security a user role left holding only `System` roles is `CE0157`, so the
statement now warns which roles need a module role and how to add one. The
workaround committed in finding 86 (mapping both roles to `Sudoku.User` before
the drop) is no longer needed, and is kept because it is what that warning would
ask for anyway.

`drop module` also now takes the module out of the theme module order
(ako/mxcli#3215). Checked here: no stale `myfirstmodule` entry survived
yesterday's drop, and nothing in the stored units mentions it.

### The new flow checks: 13 of 14, and one that does not hold

Four more build errors `check` used to let through (ako/mxcli#1258). Run against
a real `.mpr` rather than the synthetic fixtures, with the documented controls:

| case | verdict | codes |
|---|---|---|
| `synchronize` an Integer / a String | **refused** | `CE6789`, `MDL118` |
| `log` node an Integer / a Decimal | **refused** | `CE0117`, `MDL132` |
| Java object parameter given a list | **refused** | `CE0117`, `MDL130` |
| Java list parameter given an object | **refused** | `CE0117`, `MDL130` |
| a snippet that calls itself | **refused** | `CE0534`, `MDL133` |
| **two snippets that call each other** | **passes** | **—** |
| `synchronize` an object / a list | passed | — |
| `log` node a String / `toString($N)` | passed | — |
| Java object↔object, list↔list | passed | — |

Six of seven reported cases refused with exactly the documented code, all six
controls clean.

**The mutual cycle depends on where the loop closes.** Written as one script —
create B, create A calling B, alter B to call A — it is caught:

```console
$ mxcli check cycle-onescript.mdl -p Sudoku.mpr --references
CE0534, MDL133
```

Written the way anyone would actually hit it — the two snippets already in the
project, and a script that adds the call closing the loop — it is not:

```console
$ mxcli check bad-snip-cycle.mdl -p Sudoku.mpr --references
Check passed!

$ mxcli exec bad-snip-cycle.mdl -p Sudoku.mpr
Altered snippet Sudoku.SnipB

$ mx check Sudoku.mpr
[error] [CE0534] "A cycle was found: Sudoku.SnipA > Sudoku.SnipB > Sudoku.SnipA." at Snippet call 'sb'
[error] [CE0534] "A cycle was found: Sudoku.SnipB > Sudoku.SnipA > Sudoku.SnipB." at Snippet call 'sa'
The app contains: 2 errors.
```

So `MDL133` walks the script's own snippets and not the project's. The
self-call case passes because the loop is one statement long and closes inside
the script either way. This is the same shape as finding 71 (`check --references`
missing the *target* of a statement) and finding 79 (`MDL108` seeing a member
but not a document): the rule is right, its reach stops at the script boundary.
Filed as [#3242](https://github.com/ako/mxcli/issues/3242).

### Testflows: the first 11.18-only feature this project could use

Finding 65 recorded a fix this project could not exercise, "because it is on
11.13.0". That stopped being true yesterday. Mendix 11.18 adds native testflows,
and this release both writes them in MDL and runs them.

Written as MDL and applied clean (`check` passed, `mx check` 0 errors):

```console
$ mxcli test --testflows --list -p Sudoku.mpr
Sudoku.TF_DealValid
1 testflow(s)

$ mxcli test --testflows -p Sudoku.mpr
Running 1 testflow(s) through /dev/tests_run...
  PASS  Sudoku.TF_DealValid (626ms)
Total: 1  Passed: 1  Failed: 0  Skipped: 0  Time: 626ms
```

A test runner that cannot fail is worth nothing, so the negative control
matters more than the pass. A deliberately wrong assertion:

```console
  PASS  Sudoku.TF_DealValid (557ms)
  FAIL  Sudoku.TF_MustFail (240ms)
         negative control: verdict was OK
Total: 2  Passed: 1  Failed: 1
Some tests failed.      (exit 1)
```

The `FailureMessage` template is rendered with its `{1}` filled, and the run
exits non-zero. Both halves work.

Worth knowing: `assert` is refused outside a testflow (`MDL-ASSERT01`, where
mxbuild reports `CE0009`), the testflow takes no parameters and returns nothing,
and the call form is `call microflow Module.Name(...)` — my first attempt
dropped the `microflow` keyword and was a syntax error, which `mxcli syntax
testflow` answered in one command.

This project keeps its 44 `.test.mdl` tests as the gate. Testflows are the
Mendix-native form and run through the runtime's own `/dev/tests_run`, so they
are worth considering as the record a Studio Pro user would recognise — a
decision for its own commit, not this one.

---

## 88. The jigsaw deal had no test because the model forgot its own regions — and a lint rule that had stopped speaking

Three cleanups that came out of adding the testflows in finding 87, on
`main @ 200e3cf11c`.

### A test that could not be written, and why that was the finding

Writing `TF_DealJigsawValid` produced a failure — `dealt jigsaw board is
invalid: unit 1` — and the failure was mine, not the app's. `TST_DealValid`
called `SUB_ValidateGrid` with `Regions = ''`, which means *the nine classic
3x3 boxes*, so a Jigsaw board was judged under the wrong rule set and failed on
its first irregular region. That is why `sudoku.test.mdl` had only ever passed
`Classic` and `Diagonal` to it.

The interesting part is **why the helper hardcoded `''`**: it had nothing else
to pass. `ACT_DealGame` generates the nine irregular regions, uses them to
repair the puzzle to solvability, writes their *edges* into each `Cell`'s
`CellClass` so the page can draw the borders — and then drops the map. Nothing
stored which regions a board was dealt under.

So the gap was not a missing test. It was that **a stored Jigsaw game could be
drawn but not re-checked**: `Variant` says a board is a Jigsaw, and nothing
said which nine regions it is. No test could have been written against the
model as it stood, and a region index written to the wrong `Cell` would have
gone unnoticed by every check this project has.

Three ways out were available, and the choice is worth recording:

| option | why not / why |
|---|---|
| Derive the map from `CellClass` | It stores region *edges* (`sd-br`, `sd-bb`), not region ids. Recovering the map means a flood fill in MDL — a second implementation of the region logic, and its own source of wrong answers |
| Validate rows and columns only for Jigsaw | `SUB_ValidateGrid` always checks boxes when `Regions` is `''`; skipping them needs a third mode, and the result would assert less than the other variants do |
| **Persist the map** | One `string(81)` on `Game`, assigned from the value the deal already computes |

`Game.RegionMap` it is: `''` for every variant but Jigsaw, which is exactly
what `SUB_ValidateGrid` already reads as "the 3x3 boxes", so Classic and
Diagonal are unaffected and the helper's call site needed one word changed.

**It is honest to say this is state the runtime does not need.** Play-time
conflict detection compares a square's `Value` with its own `SolutionValue`,
never with its peers, so nothing at play time consults regions. What it buys is
that the board is self-describing after the deal — which is what made the test
possible, and what would make any later audit of a stored game possible.

Covered on both surfaces now: `TF_DealJigsawValid` and a 45th `.test.mdl`
assertion. Both pass, and the proof they are not passing vacuously is that the
same assertion **failed** before `RegionMap` existed.

### `CUSTOM002` had stopped saying anything

The project's prefix rule shipped with a line-of-business app's prefixes
(`ACT_`, `SUB_`, `DS_`, `VAL_`, `SCH_`, `IVK_`, `OCH_`) and reported **23
findings**, every one of them deliberate naming: 13 `TST_` test helpers, 9
`TF_` testflows, 1 `NF_` nanoflow. A rule whose every finding is accepted is a
rule nobody reads.

The fix is the one the rule's own header asks for — set the option in
`.claude/lint-config.yaml` rather than editing the rule file, because *"an
edited copy of this file is kept, and no longer receives mxcli's updates to the
rule"*. Editing it would have frozen it exactly the way the stale rules below
were frozen.

23 findings to 0, and the rule still fires: a microflow named
`BadlyNamedFlow` is reported, now listing all ten prefixes. That negative
control is the whole point — a config change that takes a count to zero has
silenced a rule unless you can show it still speaks.

### `verify` declined a third time

Re-running the gate after the config change:

```console
  lint     ERROR    the lint configuration differs from the one the baseline was
                    recorded under. Re-record with --update-baseline if the change
                    is intended
Result: could not run (exit 2)
```

That is the third distinct thing `verify` has refused to compare across rather
than comparing anyway: a Mendix version change (finding 85), new `mx check`
errors without `--accept-errors` (finding 75), and now a lint configuration
change. Exit 2, "could not run", not a failure verdict. Each time it has been
right, and each time it cost one command to resolve.

### The bundled rules were a day stale

The eight testflows drew 8 `QUAL004` "unreferenced" findings, which the current
rule does not report for a testflow — the test runner starts it, as the 11.18
catalog release note says. The project's bundled copy was **one day old** and
did not know that. `mxcli init --sync-skills` refreshed three rules
(`orphaned_elements.star`, `mccabe_complexity.star`, `example_microflow.star`)
and the findings vanished.

Nothing had said the rules were behind. This is the second instance in two
days of the problem [#3212](https://github.com/ako/mxcli/issues/3212) describes,
and the more pointed one: the first was a project that had never synced, this
was a project synced the previous day, where a new feature's own lint exemption
was already missing. Added to the issue.

### Numbers

| | before | after |
|---|---|---|
| `.test.mdl` assertions | 44 | **45** |
| testflows | 8 | **9** |
| lint baseline | 388 | **366** |
| `CUSTOM002` | 23 | **0**, rule still fires |
| validates a dealt Jigsaw board | nothing | two surfaces |

Gate clean, app boots and plays.

---

## 89. `main @ 59d32965e1` + PR 3270 + PR 3271: eleven new refusals, and a widget bug that silently hid half the palette

Built from `main` at **`59d32965e1`** with **[#3270](https://github.com/ako/mxcli/pull/3270)** and
**[#3271](https://github.com/ako/mxcli/pull/3271)** merged on top.

**Both PRs conflict with `main` today**, on documentation only — `CHANGELOG.md`
in both, and `mdl-examples/check-gap/README.md` in 3270. No code conflicts;
resolved by keeping both sides. Worth knowing before either is merged.

### The gate: clean

lint **0 new, 366 pre-existing**; `mxcheck` 0 new, 0 pre-existing; pages 4/4 on
pass 2; microflows 50/50; tests 45/45; testflows 9/9; `brain` OK; property sets
0 incomplete, 0 mixed. Exit 0.

### #3270 — four flow-structure rules, 11 of 11

The sweep-9 structure batch: `break`/`continue` outside a loop (`MDL134`),
`call nanoflow` in a microflow (`MDL135`), and an association retrieve starting
from a *list* (`MDL136`). Run against a real `.mpr` with the project's own
entities and nanoflow, rather than the unit fixtures:

| case | verdict | rules |
|---|---|---|
| `break` in a microflow / in an `if` outside a loop / in a nanoflow | **refused** | `CE0025`, `MDL134` |
| `continue` in a microflow / in a nanoflow `if` | **refused** | `CE0048`, `MDL134` |
| `call nanoflow` in a microflow, bare and inside a loop | **refused** | `CE0009`, `MDL135` |
| association retrieve from a list parameter / a database list / a created list / in a nanoflow | **refused** | `CE0019`, `MDL136` |
| `break` inside an `if` inside a loop | passed | — |
| `continue` inside a `while` | passed | — |
| `call nanoflow` inside a nanoflow | passed | — |
| association retrieve from an object parameter / from a `first` retrieve | passed | — |

**11 of 11 reported cases refused, 5 of 5 controls clean.**

My first run had the nanoflow control failing, and it was my script: the
project's `NF_ToggleNotes` takes a `$Game` parameter and I called it with `()`.
The refusal was `CE0115` — a pre-existing check, not the new rule — and its
message said exactly what to write:

```
call nanoflow Sudoku.NF_ToggleNotes has no argument for parameter 'Game' — every
parameter needs one; mxbuild reports CE0115 … Write `call nanoflow Sudoku.NF_ToggleNotes(Game = …)`
```

Re-run with the argument, the control passes and `MDL135` stays silent for
nanoflow-to-nanoflow. Fourth time in this engagement that a surprising result
was my own test (findings 83, 85, 87); the tool caught it each time.

### #3271 — the widget bug was worse than "a definition is rejected"

The report is that with the Marketplace Document Viewer installed, most
pluggable widgets are reported as "not a widget in this project". The cause is
a loader that *stops* at the definition it cannot read, so everything after it
is never loaded.

Measured on a copy of this project with Document Viewer (240853) installed, the
same project read by two binaries:

| | `mxcli widget list` |
|---|---|
| `main @ 59d32965e1` | **Total: 20 definitions** |
| `main` + #3271 | **Total: 43 definitions** |

**23 definitions silently absent**, including `fieldset`, `maps`, `linechart`,
`piechart`, `timeseries`, `heatmap`, `htmlelement`, `languageselector`,
`popupmenu`, `slider`, `starrating`, `switch`, `tooltip`, `treenode` and
`videoplayer` — and `documentviewer` itself.

Nothing warns. `lint` reports **0** `MDL-WIDGET25` findings on either binary,
because the rule fires on a page that *uses* a missing widget, not on the
absence. The palette just gets quietly shorter.

The failure arrives when you write a page. A three-line page using `fieldset`,
a widget this project has had installed all along:

```console
$ mxcli check usefieldset.mdl -p Sudoku.mpr --references      # main
✗ page Sudoku.TestFieldsetPage: `fieldset` is not a widget in this project  [MDL-WIDGET25]

$ mxcli check usefieldset.mdl -p Sudoku.mpr --references      # main + #3271
Check passed!
```

That is the shape worth recording: **one unreadable definition file took out 23
unrelated widgets**, and the only symptom was a correct-looking refusal of a
valid script, naming a widget that is installed and whose `.mpk` is sitting in
`widgets/`. An agent told "`fieldset` is not a widget in this project" has no
reason to suspect the Document Viewer.

This project does not have Document Viewer installed, so it was never affected
— but it would have been the moment anyone added it, and the 23 it hides
include widgets these pages already use.

### What #3271 fixes, and the one thing it does not — [#3272](https://github.com/ako/mxcli/issues/3272)

Both halves of the old failure are closed by the PR. Its change 2 skips a
definition it cannot read instead of stopping, and the skip is announced:

```console
$ mxcli widget list -p Sudoku.mpr          # with a deliberately broken def.json
warning: loading user widget definitions: project widgets: failed to parse
  .mxcli/widgets/zzz-broken.def.json: invalid character 'n' looking for beginning of object key string
...
Total: 43 definitions
```

So the cascade and the silence are both gone, and there was no issue left to
file about the blast radius itself — [#3263](https://github.com/ako/mxcli/issues/3263)
already covers the bug and the PR already covers the cure. The measurement went
on the PR as verification instead.

What survives is the **wording**, and reading the source made the case sharper
than the symptom did. `mdl/executor/validate_widget_kind.go` has two branches
and they disagree. The explicit-id branch checks whether the package is
installed before reporting:

```go
if _, known := registry.GetByWidgetID(id); !known && !packageInstalledFor(registry, id) {
```

The bare-type branch has no such guard, so
`pluggablewidget 'com.mendix.widget.web.fieldset.FieldSet'` stays quiet while
`fieldset` — the same widget, written the way anyone writes it — is reported as
not being a widget in the project. The distinction mxcli needs is already made
one branch away.

**And the remedy the message suggests was itself broken by the same bug.**
`MDL-WIDGET25` says to run `mxcli widget init`; on the affected project, that
reported something plainly false:

```console
$ mxcli widget init -p Sudoku.mpr          # main
No .mpk files found in widgets/ directory.

$ ls widgets/ | wc -l
34
```

On `main` + #3271 the same command prints `Generated 43 widget docs`. So the
trigger is fixed — but a definition can still be refused (#3271's own "Not
covered" names the association-without-datasource case), and when it is, the
error still says the widget is not in the project while a warning from a
different command says a definition was refused, with nothing joining them.

Filed as [#3272](https://github.com/ako/mxcli/issues/3272), scoped to that: let
the registry remember what it refused, so the message can name the cause rather
than the symptom.

*Worth noting how close this came to being a duplicate.* The instinct after
measuring a 23-widget blast radius was to file it. Reading the PR body first —
change 2, which the summary line does not mention — showed it was already
fixed, and the only durable finding was one I had not looked at yet.

### Verdict

Both PRs do what they say. #3270 adds eleven refusals with no false positives
across five controls; #3271 fixes a bug whose blast radius is much larger than
its one-line cause, and the before/after is 20 definitions against 43 on the
same project. One diagnostic gap outlives it, filed as
[#3272](https://github.com/ako/mxcli/issues/3272).

---

## 90. `main @ e9d2d308d6`: four of this project's issues fixed — and a stale rule that hid one of the fixes

Build under test: **`main` at `e9d2d308d6`** (2026-12-23), the span since finding
89's `59d32965e1`. PRs 3270 and 3271 both merged in it. **66 Go files changed,
~3,900 insertions.**

### The gate: clean

lint **0 new, 366 pre-existing**; `mxcheck` 0 new, 0 pre-existing; pages 4/4 on
pass 2; microflows 50/50; tests 45/45; testflows 9/9; `brain` OK; property sets
0/0. Exit 0.

### Four issues from this project closed

| issue | what it was | verified |
|---|---|---|
| [#3242](https://github.com/ako/mxcli/issues/3242) | `MDL133` missed a snippet cycle closing against a stored snippet | **end to end** |
| [#3256](https://github.com/ako/mxcli/issues/3256) | a Java action nothing calls was never reported dead | **end to end** |
| [#3259](https://github.com/ako/mxcli/issues/3259) | a microflow named by a string literal got no `by_name` edge | **end to end** |
| [#3272](https://github.com/ako/mxcli/issues/3272) | `MDL-WIDGET25` blamed the widget for a refused definition | **by code reading** — see below |

**#3242.** The cross-script cycle — two snippets already in the project, a
script that closes the loop — is now refused, naming both snippets, matching
the two `CE0534`s `mx check` used to report after the fact:

```console
✗ snippet Sudoku.SnipA calls itself through other snippets — a snippet cannot contain itself;
  mxbuild reports CE0534                                                            [MDL133]
✗ snippet Sudoku.SnipB calls itself through other snippets …                        [MDL133]
```

**#3256.** `graph-report`'s dead documents now counts **5 `JAVA_ACTION`** —
exactly the five uncalled ones — alongside the microflows and entities, and
`QUAL004` reports each:

```
ℹ Java action 'JA_ArchiveOrder' is not called from anywhere in the model.   [QUAL004]
```

The wording is careful in a way worth noting: *"in the model"*. A Java action
called only from other Java is still invisible (that is
[#1819](https://github.com/ako/mxcli/issues/1819)), and the message does not
claim otherwise.

**#3259.** All three halves, exactly as proposed:

```console
$ mxcli refs Shop.SUB_V3259Target
| SourceType | SourceName             | RefKind |
| MICROFLOW  | Shop.SUB_V3259Dispatch | by_name |

$ mxcli lint … | grep QUAL004 | grep SUB_V3259Target     → 0 findings
$ mxcli lint … | grep MPR018  | grep SUB_V3259Target     → 1 finding  (still warns)
```

And the rename, which was the part that silently broke an app:

```console
$ mxcli rename -p JavaHeavy.mpr microflow Shop.SUB_V3259Target SUB_V3259Renamed
Renamed microflow: Shop.SUB_V3259Target → Shop.SUB_V3259Renamed
Updated 1 string literal(s) naming it in 1 document(s)
```

A **separate count line** for literals rather than folding them into "Updated N
reference(s)" — the distinction the issue asked for, since rewriting a literal
is a riskier act than rewriting a real reference.

**#3272** is implemented the way the issue's preferred route described — the
registry now remembers what it refused, and there is a third branch for it:

```go
Message: "%s: `%s` has a widget definition, but mxcli refused to load it: %v"   // refused.Err
Suggestion: "the widget is not missing; its definition is unusable. Run `mxcli widget init
  --force` to regenerate %s from the installed package, or fix it by hand. …"   // refused.File
```

It names the file, says plainly that the widget is not missing, and tells the
reader what to do if the regenerated definition is refused too. The old "is not
a widget in this project" stays for the case where that is true.

**I could not trigger it live, and the reason is itself reassuring.** Breaking
`documentviewer.def.json` on the project where Document Viewer is installed
changes nothing: the registry falls back to the installed `.mpk`, the widget
resolves, and a page using it gets `MDL-WIDGET56` about a required property —
a message that could only come from a definition that loaded. The overlay in
`.mxcli/widgets/` is a cache, and the package is authoritative. Removing the
whole directory leaves the widget count at 46. So the refused-definition branch
needs a package whose *own* generated definition is unusable, which is what the
Document Viewer bug was before #3271 fixed it.

### The stale rule hid the fix

`#3256` looked **unfixed** on first measurement: `graph-report` listed the five
dead Java actions, and `QUAL004` reported none. The project's bundled copy of
`orphaned_elements.star` was behind — 0 mentions of `java` against 11 in the
binary, 31 lines different. After `mxcli init --sync-skills` refreshed that one
file, all five appeared.

This is the third instance of
[#3212](https://github.com/ako/mxcli/issues/3212) in this project, and the
worst-shaped one. The first two were stale rules producing **false positives** —
annoying, and self-announcing, because a finding you disagree with gets
investigated. This was a stale rule producing a **false negative about a fix**:
the tool had done the work, the project could not see it, and the natural
conclusion was that the fix had not landed or did not work.

A false positive argues with you. A false negative agrees with you, and the
only reason it was caught here is that a changelog entry said the opposite of
what the project was showing.

---

## Verification summary

Build under test: `main` (`2a4494ac`) + PRs #26, #27, #28, #29 → `6f976d95`.
`go test ./mdl/visitor/... ./mdl/executor/... ./cmd/mxcli/docker/...` passes.
Finding 25 was retested later against `main` at `6d3cde89` (PR #38),
`a2f8d823` (PR #39) and `5fb58dbf` (PR #41, where it closed).

| # | Finding | Status |
|---|---|---|
| 1 | `randomInt()` documented but absent | Docs fixed; check still accepts it |
| 3 | `not` before a path | Fixed (message) — original entry partly wrong |
| 5 | multi-`add` with defaults | **Fixed** |
| 6 | autonumber seed | Partial — `create` caught, `alter … add` not |
| 7 | `autocreateddate` rename / unbindable | **Fixed** (MDL022) |
| 9 | same-file forward references | **Withdrawn — my misdiagnosis** |
| 15 | mxbuild clash reported generically | Improved (raw output surfaced) |
| 16 | hub registered once only | **Fixed** (heartbeat re-register) |
| 17 | relative `-p` on `run` | **Fixed** |
| 23 | theme errors generic | **Fixed** |
| 2, 4, 8, 10–14, 18–22 | — | Open / not claimed |
| 24 | `CREATE OR MODIFY` deletes attributes | **New** |
| 25 | runtime log unreachable from `run --local` | **Fixed** (#38, #39, #41) — verified end to end |
| 26 | microflow debugger not exposed by mxcli | **New** — protocol mapped, driven end to end |
| 27 | unreachable hub aborts the whole run | **Fixed** (#51) — degrades to local-only |
| 28 | nanoflow log node rewritten; paused nanoflows only in `poll_events` | **New** |
| 29 | OTel metrics/traces unreachable from `run --local`; per-activity spans unusable | **Fixed** (#46) — `--metrics` / `--trace` / `--runtime-setting` |
| 30 | model, data, traces, metrics and logs need four query languages | **New** — DuckDB joins them; logs lack a trace id |
| 31 | hub auth: anonymous `/api/backends` listed every preview; secret retired; run aborted on a bad key | **All fixed** (#50 + #51), each re-tested against the live hub |

The app's own pipeline (`03`–`08`) checks clean through the PR build, so nothing
regressed for real-world scripts; `01`/`02` still report "already exists", which is
finding #10 rather than a regression.

**Not adopted as the pinned toolchain.** `scripts/setup-tools.sh` still builds from
`main`, because these PRs are unmerged — pinning to a local merge commit would not be
reproducible for anyone else. Worth re-pinning once they land.

---

## What went right

Worth recording alongside the problems:

- `mxcli check --references` caught genuine mistakes early and often — CE0111
  duplicate variables, undeclared return variables, missing entities.
- `create or replace` on microflows and pages makes iteration fast; most of this
  app was rebuilt many times without touching Studio Pro.
- `describe entity` was the fastest way to confirm what mxcli had actually
  written (e.g. finding the `CreatedDate` rename). `describe page` earns the same
  credit for *reading* — it is legible and complete enough to review a page from
  — but the claim that it round-trips did not survive being tested, and the
  qualified version is #54: 15 of 20 pages come back parseable, and two widget
  cases come back quietly incomplete.
- The `.ai-context/skills/` docs are unusually good; every issue above is an
  exception against a large body of accurate guidance.
- The MDL error messages that *do* carry a line and column (parse errors) are
  precise and quick to act on.
