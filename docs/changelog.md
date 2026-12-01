---
title: Changelog
description: Changes to the headless Kata adapter.
last_edited: 2026-12-01
---

# Changelog

## Unreleased

## 0.6.1
<small>2026-12-01</small>

- Deliver a wake to a session claimed the moment it starts. The worker waits until
  hc reports the session's foreground program, rather than holding the run as
  `occupant_changed` after its first turn. Runs already held this way stay held.

## 0.6.0
<small>2026-12-01</small>

- Read `options.profile`, the key tern-kata's Job card writes, as the agent
  profile at job and step scope, so a job made in tern-kata runs its chosen
  profile here. `options.agent` wins where both are set.

- Preserve lost terminals for inspection after a saved startup or timeout stop,
  rather than removing their evidence and freeing capacity as a confirmed failure.

- Wake a claimed idle or finished-turn session with `options.persistent_agent`,
  preserving the session and holding uncertain deliveries for operator inspection.
  Wake cancellation retains the session; logs distinguish undelivered work and holds.
  A borrowed session that finishes during a wake holds the run immediately.

- Keep busy workers responsive by reusing capacity reads within each tick,
  dropping completed request IDs from memory, and retaining only active runs
  in capacity snapshots. Capacity refreshes before new preparations and on
  every tick.
- Resolve blocked workflow dependency chains in one traversal, avoid copying
  state for running workflows, and reduce note and result encoding allocations.
- Reject receipt and result files replaced with symlinks or non-regular files
  without following the replacement or blocking on a pipe.
- Correct the session-capture guide to describe reporting to compatible Kata
  installations.

- Explain invalid schedules in doctor while keeping frozen reporting reasons
  unchanged and escaping terminal control characters. Recognize structured unsupported evidence, avoid suppressing
  similarly named real failures, and cancel host-side reads with doctor.
- Reject malformed Kata JSON envelopes, including null and trailing responses,
  rather than treating them as successful empty discovery. Legacy objects and
  additive fields remain compatible.

- Report recorded prompt sessions to compatible Kata installations, preserving
  incomplete launch evidence and frozen retry behavior.
- Record agent session identities on prompt attempts when available, and show
  them in run logs, while prompt launches unset inherited session variables.
  Optional `[sessions.env]` mappings support other agents using unique private
  variable names; reserved launch and session variables are rejected. Reports
  retain their required text at the size limit, and logs identify output removed
  by normal prompt cleanup.

- Report the latest command attempt's recorded receipt timestamps when
  `cron_run_summary_v2` is advertised. Keep retry and cleanup time separate;
  prompt attempts and already frozen reports gain no timing. Invalid receipt
  pairs omit both timestamps, preserving the remaining evidence and legacy
  projection behavior.

## 0.5.0
<small>2026-11-05</small>

- Keep daily failure alerts replayable when the Kata client's default priority
  changes. Carriers use an explicit unset priority and require matching immutable
  creation evidence and an open, unchanged issue before notification. Numeric-only
  older CLIs retain their prior create defaults and conflict behavior; install a
  Kata CLI supporting `create --priority none` to enable the default-drift repair.
- Enrich advertised summary v2 reports with structured reasons and latest step
  outcomes. Preserve frozen evidence and save a legacy projection before retry
  after an exact unsupported-feature refusal.
- Honor advertised Kata run and cancel requests through durable journals.
  Preserve terminal evidence and identity guards when cancelling; free capacity
  only after a confirmed stop, retaining known cleanup results after restart.

- Advertise runtime presence and adapter version to supporting daemons, with
  one bounded heartbeat attempt per minute per project.

## 0.4.0
<small>2026-11-04</small>

- Keep jobs moving when an optional command note or an otherwise valid agent
  result note is malformed. Normalize notes within the existing 280-byte limit,
  preserve the known outcome and pass the normalized note to dependent steps.
  Existing `invalid_note` holds still require investigation and release.

- Keep jobs moving after a startup dialog or a confirmed timeout stop: new
  prompt attempts without startup evidence begin stopping after two minutes;
  proven stops fail the whole run and release capacity and overlap. Unknown
  or ambiguous outcomes still hold for inspection. Older attempts retain
  their normal deadline.
- Preserve the startup/timeout prompt screen in run logs after cleanup, and
  report `reason: agent_not_started` or `reason: timeout` with replay-safe
  delivery through transient Kata errors.
- Request the project actor's attention when a run settles failed or unknown.
  Existing-policy jobs use a daily per-job carrier issue, keeping their
  configured issue untouched. Alerts preserve intent across restarts and never
  resend uncertain notifications.
- Dropped scheduled occurrences now appear in Kata as grouped cancelled runs
  with a reason, count and time range. Doctor lists pending and refused drops.
- Forbid jobs with positive grace drop expired occurrences before their gate
  clears. Saved drop decisions recover with their checkpoints after a crash,
  so cancelled work cannot launch later.
- Keep valid projects running when another project entry is invalid or duplicated.
  Quarantine bad entries and report each in startup output and doctor. Doctor
  exits 1 for a quarantined entry, instead of rejecting the file with exit 2.
  Global settings and unknown keys outside project entries remain strict.
- Choose models per job or prompt step with `options.model` on profiles declaring
  optional `model_flag`. Model names pass through unchanged; prepared runs retain
  their frozen argv. Profiles declaring `model_flag` with argv ending in `--`
  are rejected at configuration load. Non-string models report
  `model must be a string`; a model on a flagless profile reports
  `model unsupported by profile: <p>`.
- Doctor warns when an owned prompt step on a model-capable profile has no
  explicit model in options or profile argv. Warnings do not block runs.
- Previously ignored job and step model options now affect execution or produce
  unsupported reports. Inventory them with raw definitions or the staged
  new binary's doctor before starting the upgraded worker. Roll back binary and
  config together because v0.3.0 rejects the new profile key.
- `herdr-kata service install` starts the worker at login with the current
  PATH, config and state. `service uninstall` removes autostart and leaves
  the worker running; doctor shows whether the service file is installed.
- Respect the daemon's advertised replica execution policy before readiness,
  unsupported reporting or execution. Doctor explains exclusions. Defer new
  work until initial discovery succeeds, retaining legacy behavior for older
  daemon responses.

- Fleet pause: keep new work and prepared journals waiting while the daemon's
  project pause is set, including after restart. Admitted runs continue.

## 0.3.0
<small>2026-11-03</small>

- Inventory previously unsupported jobs before enabling project defaults: they
  may launch missed occurrences through their existing catchup policy.
- Exclude `notify` and other-adapter jobs from doctor's unsupported-definition
  list. Manual `notify` requests are rejected with `job action is not execute`;
  foreign executor pins still have their own diagnostic line.

- Store frozen unsupported observation bodies as readable JSON, retaining support
  for earlier base64 records and byte-identical retries.

- Continue delivering and listing valid unsupported reports when another outbox
  record is invalid or unreadable; retain and identify the bad file.

- Preserve spaces and tabs in unsupported-run reasons while replacing embedded
  line breaks, so reported profile and checkout keys match the definition.

- Run enabled portable jobs with project `default_checkout` and `default_agent`,
  without per-job adapter fields. Explicit choices still win and prepared runs
  retain their frozen checkout and argv. Checkout mappings require selection
  by a job key or project default.
- A job without `options.agent` moves from implicit profile `default` to the
  project's `default_agent` when configured. Explicit `"default"` stays selected;
  present non-string agents now report `agent must be a string`.
- Interpret job `options.executor` as a local ownership pin. Other executors
  skip the job and reject its manual requests; malformed pins are unsupported.
- Record owned unsupported definitions once per distinct cause as failed Kata
  runs starting `reason: unsupported`. Include missing mappings, unavailable
  executables, invalid triggers and `once_in_past`. Persist replay-safe delivery
  separately from execution journals and expose pending/refused reports in doctor.
- Show foreign pins, existing-issue readiness gates and held capacity in doctor.
  Sample recent run evidence per owned job to warn about other executor labels.
  Document the single-runtime operating condition and mixed-version limits.
- Exercise scheduled defaults, unsupported reporting and pin filtering across
  ticks and restarts in isolated live runtimes, including the installed core.

## 0.2.0
<small>2026-11-02</small>

- Breaking: herdr-kata is now a headless worker on herdr-core (`hc`), not a
  Herdr plugin. Uninstall the v1 plugin, build `bin/herdr-kata`, and start
  with fresh configuration and state ([Install](install.md)).
- Read the project-wide `kata ready` list only when an enabled job uses an
  existing issue or an `issue-scheduled` trigger. Projects with only per-run
  jobs no longer stall a tick when that large read times out.
- Support job-level `options.run_parent`: each per-run issue is created as a
  child of that issue UID. Steps also receive `KATA_PROJECT`.
- Preserve committed progress and the original interval anchor across job edits
  and re-enables. Recompute unprepared work under the new definition's catch-up
  policy instead of resetting progress to the current time.
- Reject requests backed by unreadable run journals and release requests whose
  target cannot be found or read. Transient release lookup failures still wait
  for a later tick.
- Keep manual requests pending through capacity, overlap and transient read
  failures. Report the known blocker when the CLI wait ends. Known pending
  requests retry on regular ticks rather than triggering repeated fast ticks.
- Keep on-time `skip` work through brief Kata outages, bounded by grace plus
  2 minutes. A run published before a preparation error still acknowledges its
  request and recovers normally.
- Reject permanently unavailable manual run requests with a local reason and exit 3.
  Malformed request files and unreadable journals no longer block healthy work.
- Keep on-time `skip` occurrences between live ticks, accept embedded cron
  time zones, and report invalid triggers. Scheduled issue dates before a
  job's creation no longer fire.
- Distinguish invalid workflows and prompt validation from transient
  attempt-directory errors. Preserve observed hold reasons after notification
  refusal, and identify missing terminals at expiry as lost agents.
- Keep notification intent when Kata reports that a mutation may have
  committed. Set deadlines conditionally and read back an ambiguous result.
  Failure and hold observations put their reason code alone on the first line.
- Keep accepted agent summaries in Kata's final run evidence, including
  after a worker restart. Publish complete run journals atomically so an
  interrupted preparation does not block unrelated work.
- Keep command outcomes unknown when a receipt omits its exit code or records
  a value outside 0–255; malformed receipts cannot authorize a retry.
- Run and recover execute jobs through hc with durable admission, launch and
  settlement. Queue manual runs, read output and release held work through the
  headless CLI. Doctor checks Kata access from the core's execution environment.
- Configure the v2 headless adapter with strict TOML and explicit hc sessions,
  Kata daemon routing, project limits and plain argv profiles. The old Herdr
  plugin configuration, state and UI are replaced. Start with fresh v2
  configuration and state directories.
