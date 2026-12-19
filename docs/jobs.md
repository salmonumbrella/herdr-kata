---
type: Guide
title: Jobs
description: Supported Kata definitions and execution behavior.
generated: { by: human:salmonumbrella, at: "2026-12-01T12:14:47Z" }
---

# Jobs

Create and edit portable definitions with Kata's job and workflow commands
or its Jobs tab. Enroll each project in `[[projects]]` once and configure
its defaults. Then the [minimal job](../README.md#create-a-job) runs with no
`checkout_key` or adapter options. Set `enabled: true`: the wire default is
false, although the TUI defaults to yes.

The worker owns enabled, non-deleted `execute` jobs in configured projects
whose `options.adapter` is absent or `herdr-kata` and whose executor pin is
absent or matches this worker. Ownership is filtered before readiness reads.
It records independent run observations; Kata's recorded run status does
not schedule execution.

Supported triggers are `cron`, `interval`, `once`, `manual` and
`issue-scheduled`. Time zones and daylight-saving transitions follow cron
semantics. Intervals are anchored to the job's creation time. Initial
installation does not backfill earlier occurrences. Catchup scans at most
7 days and retains at most 100 occurrences; `all`, `latest` and `skip` with
`grace_seconds` control selection. Changed definition events discard the pending
queue computed from the old definition. Prepared runs retain their frozen definitions.
For `skip`, an occurrence must be later than the later of the preceding
checkpoint and worker process start, minus grace. It must also be at most
grace plus 2 minutes old. This keeps on-time work through a brief Kata read
outage while bounding recovery after a longer outage or restart.
Edits and re-enables preserve committed progress and the original interval
anchor, then follow the job's catch-up policy, as Kata's native scheduler does.

## Dropped occurrences

Dropped scheduled occurrences appear in Kata as grouped `cancelled` runs. Each
job produces at most one drop observation per tick, including schedules faster
than the worker's 30-second tick. Its first message line is `reason: <code>`;
the next line gives the counted occurrences and their first and last instants.
The occurrence key is the oldest dropped instant. These observations have no
issue UID and send no notifications.

| Reason | Meaning |
| --- | --- |
| `overlap_skipped` | This job's own prepared, running or held run occupied its forbid gate when the occurrence expired or catchup discarded it. |
| `catchup_missed` | Catchup selection, skip grace, or the 7-day/100-occurrence bounds discarded the occurrence. |
| `paused_passed_over` | Reserved for future pause support; this worker does not produce it. |

Counts cover enumerated instants and discarded pending entries. A scan clipped
to seven days says that earlier occurrences are not counted. Already-prepared
occurrences and pending work superseded by a changed definition are not drops.
A disabled job preserves its checkpoint and follows catchup on re-enable.

With `overlap: forbid` and positive `grace_seconds`, an occurrence waiting on
its own job's run is dropped once its age exceeds grace. At the grace boundary
it can still run. Zero or absent grace retains the existing waiting behavior.
Other jobs' capacity limits alone do not expire occurrences. Expiry decisions
become durable before release or normal settlement removes the gate; a failed
decision defers that gate removal until a later tick can save it.
Manual requests and issue-scheduled dates retain their existing waiting rules.
See [drop delivery and recovery](operations.md#dropped-report-delivery).

An `issue-scheduled` job uses an existing issue's current raw schedule value
as its occurrence identity and requires the issue in `kata ready --limit 0`.
The worker reads that list only when an enabled job needs it: an
`issue-scheduled` trigger or an `existing` issue policy.
Clearing or changing the date changes unprepared work. `overlap: forbid`
blocks another occurrence while a prepared, running or held run exists;
scheduled occurrences wait until the gate clears or their positive grace expires.
`herdr-kata run <full-job-uid> [--input <text>]` posts a local manual request;
each invocation has its own request identity.
The command waits up to 15 seconds for the worker to prepare or reject it.
Permanent rejections print a one-line reason and exit 3: unknown, disabled,
deleted or unsupported jobs, and existing issues that are not ready. An unknown
UID is rejected only after every project's definitions were read successfully.
Overlap gates, capacity limits and transient Kata read failures leave the
request pending. At the end of the bounded wait, the command prints
`pending: <reason>` when the blocker is known and exits 1. The request remains
queued. Keep its printed request ID; submitting again creates another request.
Malformed request files move to `.rejected`; unreadable run journals are logged
and skipped so other work can continue. Their dedup barriers remain intact.

## Actions and issues

An execute action supplies either a prompt or `workflow_uid`. Workflows run
serially in dependency order, preserving definition order for ties. They
support prompt and command steps, `after` and `retries`. Only certain failed
attempts are retried. An unknown execution holds the run for an operator.
Failed steps skip their dependents while independent branches can continue.
Blocked dependencies are resolved in one graph traversal, including workflows
whose steps are listed out of dependency order. Decision checks do not alter
the recorded step states.

Command steps require the project's `commands = true`. A command succeeds
only with an ordinary process exit and a matching durable receipt. A
termination signal forbids a receipt, including when a child traps it and
exits zero. `steps[].options.skip_exit` accepts 1–255: that exit closes the
gate and skips downstream steps without failing the run. Output is kept in
the attempt's `output.log`, with the first 1 MiB and last 256 KiB retained.

Receipt and agent-result readers validate the opened file, reject final-path
symlinks and non-regular files, and never wait for a pipe writer. Replacing
the path during a read cannot redirect it through a symlink.

Commands may write an optional note to `KATA_CRON_NOTE_FILE`. The settled note
is one line of valid UTF-8, at most 280 bytes. A missing file means an empty
note. For a complete file, one trailing LF and then one trailing CR are
removed; remaining CRLF, CR and LF become spaces. Consecutive invalid UTF-8
bytes become one replacement character. Text exceeding 280 bytes is cut at a
UTF-8 boundary with ` [truncated]` included in that limit. The reader consumes
at most 283 source bytes; a clipped prefix carries the same marker even if
newline normalization makes it shorter. An unreadable or non-regular file,
including a symlink, yields `[unreadable note]`.

Note formatting never changes the receipt's exit decision: a successful gate
still dispatches its dependents, which receive the normalized note through
`{{previous}}`. A `skip_exit` still produces `gate_closed`. Otherwise valid
agent result files use the same normalization, without command-file trailing
newline removal. The `herdr-kata report` command remains strict and rejects
notes outside the one-line, 280-byte contract.

Checkout resolution uses a supplied job `checkout_key`, then the project's
`default_checkout` when the key is absent. A mapping requires a selected job key
or project default. A supplied unknown key never falls
back. With neither, the reason is `checkout not configured: set checkout_key
or the project's default_checkout`.

A prompt step resolves its profile from step `options.agent`, job
`options.agent`, project `default_agent`, then `default`. Empty strings count
as absent. A selected unknown profile never falls back. Explicit `"default"`
at job or step scope overrides a project default. A present non-string agent
is unsupported with `agent must be a string`. `options.profile`, the key
tern-kata's Job card writes, names the profile the same way at either scope,
so one job runs under both workers; `agent` wins where a scope sets both. Resolution freezes the checkout
path and argv when work is prepared; config edits do not change prepared runs.

### Wake an existing session

A prompt job can set `options.persistent_agent` to a name of 1–64 ASCII
letters, digits, dots, underscores or hyphens. Claim one live status-reporting
session with `hc label <t> herdr-kata.agent=<name>`; release the claim with
`hc label <t> herdr-kata.agent=`. The worker waits for exactly one claimed,
reported terminal that is idle or has finished its turn and shows its foreground
program, and sends the prompt once. The session reports the result for that run
and leaves the existing issue open. A missing or busy session, or one whose
foreground program never appears, fails with `reason: not_delivered` at the
deadline. Uncertain sends hold for inspection and are never repeated. The worker
never stops or removes the borrowed terminal. Only one active run may use a given target across
projects; paused projects and unreadable job lists cannot send queued wakes.
Two jobs naming the same target take turns; a tick arriving while another job
holds the target stays pending until it is free.

The option belongs on the job, requires a single prompt action, `overlap:
forbid`, catchup other than `all`, an `existing` issue and a checkout (which
freezing resolves for every job). An existing issue avoids leaving hundreds of
per-run issues open as ticks accumulate. The option cannot be combined with
`agent`, `profile` or `model`. `agent_mode` retains its usual rules. Target jobs do not
resolve a profile or warn about a default model.
`herdr-kata logs` shows queued, delivered, acknowledged, completed, not
delivered or a hold reason. On a wake run, it also shows the borrowed
terminal's last screen like any other run. A completed turn must supply its
matching result within 10 seconds; otherwise the run holds `no_result`.

### Models

A prompt step uses step `options.model`, then job `options.model`. Empty strings
count as absent; an empty step model cannot clear a job model. Workflow-level
models are ignored. A present non-string model at either scope is unsupported,
even if a valid step overrides it. Command steps ignore job and step models,
including malformed values.

The resolved profile must declare `model_flag` for a non-empty model. The
worker appends the flag and the unchanged model as two argv elements before
the prompt line. It does not validate model names, split values, or interpret
shell text. The agent CLI reports invalid names. Do not put secrets in model
options. Models and flags are frozen in the prepared argv; later edits do not
change prepared runs. A model on a profile without `model_flag` is unsupported.

Doctor prints one warning per owned prompt step with no explicit model in
options or profile argv on a model-capable profile:

```text
warning: job <uid> step <key>: profile <profile> has no explicit model in job options or profile argv; set options.model
```

An exact flag followed by a non-empty value, or `flag=value` with a non-empty
value, counts as explicit profile selection. Dangling flags, empty values and
similar prefixes do not. Native configuration and wrappers are opaque.
Malformed model options suppress the warning; unrelated unsupported reasons
do not. This diagnostic neither blocks runs nor writes to Kata.

### Other job options

Job `options.executor` is an optional non-empty string equal to the worker's
stable `executor` label. A different pin excludes the job from this worker;
a manual request is rejected with `job is pinned to executor <x>`, and doctor
prints `pinned elsewhere <uid>: options.executor=<x>`. A malformed pin remains
owned and unsupported with `options.executor must be a non-empty string`.
Pins provide local filtering; see the [runtime operating condition](operations.md#runtime-ownership).

`options.input` supplies input; manual `--input` overrides it,
including an explicit empty string. Prompt text and workflow `about` expand
`{{input}}` and `{{previous}}` once. Inserted text is not expanded again.
`previous` is the preceding settled attempt's note. Each launched step's environment
carries `KATA_PROJECT` (the job's project) and `KATA_CRON_RUN`,
`KATA_CRON_RUN_DIR`, `KATA_CRON_STEP` and `KATA_CRON_ATTEMPT`. A wake's report command supplies its run, step and attempt explicitly. Unknown placeholders or
a prompt over 256 KiB hold `invalid_prompt`.

`per-run` creates one issue with a stable keyed `--force-new` request,
optionally setting `deadline_offset_seconds` from the frozen start time.
Job-level `options.run_parent`, a full issue UID, creates each per-run issue
as a child of that issue (`kata create --parent`). It requires a `per-run`
issue; a short ref, an `existing` issue policy or a workflow or step option
is unsupported.
The issue UID is saved before admission observation bytes are frozen.
A prepared run without a saved issue UID after 6 days holds
`admission_expired`. `existing` attaches the configured issue and does not
mutate it. [Failure alerts](operations.md#failure-alerts) use a separate daily
carrier for existing-policy jobs. Agents own issue closure. A successful run may
leave its issue open; the adapter never closes issues on the agent's behalf.

## Startup and timeouts

Each new prompt attempt has a fixed two-minute startup decision window from
its saved launch time. The worker latches startup when hc reports `working`
or a completed turn, or a valid matching result appears. A current activity
snapshot wins at the cutoff; activity observed during launch or recovery
also survives worker restart. Later blocked spells retain their notification
behavior. Custom agents without hc status reporting must produce a valid
result within this window. The worker never answers dialogs or trusts hooks.

Without startup evidence, the next tick begins a guarded stop with reason
`agent_not_started`. The frozen run deadline takes priority when it is
already due, using reason `timeout`. Prompt stops interrupt first, then
allow ten seconds from durable stop intent before killing a still-live
terminal. Commands kill immediately at their deadline. Normal ticks are
30 seconds, so the cutoff, interrupt grace and cleanup can span several
ticks. Unavailable terminal evidence or output capture can delay progress.

The worker confirms the same terminal finished with an `exited`, `killed` or
`signal` reason and no completion artifact exists before settling the run
failed. An unstoppable or lost terminal,
changed occupant or result/receipt racing the stop remains held for inspection.
A known stop ends the whole run without step retries or later steps and frees
its capacity and overlap gate. Startup/timeout prompt screens remain in
`herdr-kata logs`; see [Operations](operations.md#held-runs).

Older attempt journals without the nullable startup marker are grandfathered
out of the new startup cutoff and retain their normal run deadline. Already
held runs still require investigated release. No configuration key changes.

## Unsupported definitions

An owned definition that cannot run produces a failed Kata run with this
two-line message, even for a manual-trigger job without a run request:

```text
reason: unsupported
profile not configured: missing
```

Fix the job or worker configuration; `herdr-kata doctor` shows the same
reasons. Multiple reasons join with `, ` on line two, truncated to keep the
message within 4,096 UTF-8 bytes. Embedded CR/LF characters become spaces;
other spaces and tabs are preserved so configured keys remain recognizable. No terminal or issue is created and no job
checkpoint advances. The worker records each distinct combination of job
definition event, workflow definition event and ordered reasons once for the
life of its state directory. A changed cause gets a new report; returning
to a completed cause does not. Missing or deleted workflows contribute no
workflow reference to the observation.

Delivery uses a separate durable outbox. It retries identical evidence after
uncertain results, including across a worker restart. An intent already
created is still delivered after a job is repaired, disabled, deleted or
repinned; those changes prevent new intents. Doctor shows pending/refused
reports and their errors. Manual unsupported-run requests retain their local
rejection path and create no additional report intent.

The worker writes to its configured daemon. With federation, the report
reaches the hub on the next push and other machines on their next pull,
usually about a minute. A quarantined spoke push hides every report from
those replicas; check `kata federation status`.

Doctor lists these owned-definition reasons:

| Feature | Reason | Use instead |
| --- | --- | --- |
| on_fail loops or findings | `loops_unsupported` | A separate workflow |
| on_failure park | `park_unsupported` | A failed step fails the run |
| secret_refs | `secrets_unsupported` | Operator-managed native agent authentication |
| agent_mode other than fresh | `agent_mode_unsupported` | Fresh attempts |
| scheduled_offset_seconds | `scheduled_offset_unsupported` | Native scheduling |
| Agent value is not a string | `agent must be a string` | A profile name |
| Profile value is not a string | `profile must be a string` | A profile name |
| Model value is not a string | `model must be a string` | A model name string |
| Model on a profile without model support | `model unsupported by profile: <p>` | A profile declaring `model_flag` |
| Malformed executor pin | `options.executor must be a non-empty string` | A stable executor label or no pin |
| Invalid persistent agent name | `persistent_agent must be a name of 1–64 letters, digits, dots, underscores or hyphens` | A valid name |
| Persistent agent on a workflow or non-prompt | `persistent_agent requires a prompt action` | A single prompt |
| Persistent agent without forbid | `persistent_agent requires overlap: forbid` | Set overlap to forbid |
| Persistent agent with catchup all | `persistent_agent does not support catchup: all` | Latest or skip |
| Persistent agent without an existing issue | `persistent_agent requires an existing issue` | An existing issue |
| Persistent agent with agent | `persistent_agent cannot be combined with agent` | Remove agent |
| Persistent agent with profile | `persistent_agent cannot be combined with profile` | Remove profile |
| Persistent agent with model | `persistent_agent cannot be combined with model` | Remove model |
| Persistent agent on a workflow or step | `persistent_agent belongs on the job` | Put it on the job |
| Once time at or before job creation | `once_in_past` | A future instant |

Missing profiles, checkouts or workflows and disabled commands also appear
in doctor. Triggers that cannot compile appear as `invalid_trigger`.
There is no resume, remote execution, issue-request executor,
token accounting, quota classification or custom issue metadata. See
[operations](operations.md) for held runs.

## Why didn't my job run?

Unsupported reporting covers owned definition defects, not every scheduling
or transport problem. These cases do not create a new unsupported run:

| Case | Where to look |
| --- | --- |
| Project not enrolled, different project UID, or definition not replicated to this daemon | Project config and federation state |
| Disabled or deleted job, another adapter, `notify` action, or pin for another executor | Job definition; doctor shows foreign pins |
| Worker or core stopped, invalid startup config, daemon access or compatibility failure | Worker logs and doctor |
| Unreadable project jobs, workflows or required readiness | The tick skips the project; worker logs |
| Manual trigger without a request, future occurrence, no matching cron date, or no eligible issue schedule | Trigger and issue planning dates |
| Existing issue is not ready, including closed, blocked or deferred issues | Doctor: `gated <uid>: existing issue <issue> not ready` |
| Capacity exhausted or `overlap: forbid` with prepared, running or held work | Doctor: `project <p>: held runs hold capacity: <run uids>`; release investigated holds |
| Occurrence before installation/creation, outside catchup bounds, displaced by `latest`, beyond `skip` grace, or dropped with an old definition | Catchup policy and checkpoints |
| Local journal, checkpoint, admission or launch error | Worker logs; existing run holds where available |
| Spoke/hub/client transport delays or quarantine | `kata federation status` on the relevant replica |

A not-ready existing issue alone is a gate. An independently unsupported
definition still reports its defect after successful project reads. A
command's `skip_exit` is a successful skip, not an unsupported failure.

## Why didn't my job run?

A replica may exclude the job through its advertised execution policy.
`herdr-kata doctor` prints the policy and each exclusion reason. See
[Fleet capabilities](operations.md#fleet-capabilities) for refresh behavior
and the admission race.

A project pause holds local run requests pending. Prepared journals wait for
an unpaused job-list read before admission; admitted runs keep advancing, except
queued wakes wait for an unpaused read before sending.
