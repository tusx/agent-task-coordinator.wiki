# ATC operator guide

This guide describes the maintained ATC interface. Older worker snapshots can differ. Support for a feature and authorization to use it are separate. Do not include instance credentials or private addresses.

Copy one command block at a time. Run worker commands on the worker host as the account that owns its systemd unit; run coordinator commands on the coordinator host. Commands assume the default `atc` instance unless noted. Dashboard and MCP actions do not have a general-purpose terminal equivalent; use the named interface for those steps.

## Start here: what ATC does

### Before you start

Open the dashboard on the ATC instance you run or are authorized to use. Agents can read this topic through their connected guide tool.

### Steps

1. ATC is the coordination system for assigning work, tracking runs, holding questions and reviewing results. ATC does not replace the worker harness, grant operating-system access, or make owner decisions.
2. Read only the topic you need: owner-and-access, coordinator-workflow, worker-workflow, task-structure, profile-reload, model-settings, blockers, or review. The short connection instructions are a pointer to this guide, not a substitute for the task and its latest checkpoint.
3. Use Tasks for current task records and assignments, Questions for pending decisions, and Blockers for stopped or waiting work. The Wiki does not copy live task titles, credential data, or private question content.
4. Long dashboard lists show twenty items per page. Previous and Next keep the active list filters; changing a filter starts again at the first page.

### Check it worked

Find Tasks, Questions, Blockers, Devices, Profiles and Wiki, and identify your role before using any controls.

### If it does not work

If a tab or tool is absent, check the installed version and your grant rather than guessing or using another account.

## Owner access and approval

### Before you start

Sign in as owner on your ATC dashboard. Know the exact app, device or connection you intend to approve.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. The owner manages devices, profile versions, coordinator grants, approvals and final verification. Pair in Devices, edit and activate in Profiles, answer in Questions or Blockers, and review results in Tasks. A device, profile or coordinator role does not grant unlimited authority.
2. A read-only coordinator grant may inspect permitted records and the guide. A full-access grant permits supported changes within its scope, not automatic approval of new work, secret use, or production changes.
3. Worker access is bound to the assigned run and its allowed bridge tools. Role descriptions in the Wiki do not grant any permissions. Keep credentials out of answers, logs and progress.

### Check it worked

Check the matching connection and granted scope under Coordinators, or the approved device under Devices.

### If it does not work

If the identity, callback or scope differs, decline and look up its correct configuration. Never share authentication codes.

## Coordinator workflow

### Before you start

Connect to the intended ATC server using your own grant. Have the task ID or search by its title.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Start by checking the existing task, owner approval, assignment, active runs, blockers, and overlapping files or services. Reuse the task record and existing session if it is safe.
2. Keep one person or coordinator accountable for the next decision. Separate planning, execution and independent verification. Offer the smallest decision the owner needs to make, once; report outcomes and next steps in ATC.
3. Follow the same task from start to finish: Tasks → find the existing record → confirm its assigned device/profile and last run → use Questions or Blockers if it is waiting. If coordinating via MCP, fetch the current task before each state-changing operation. Another agent’s note is not owner approval.

### Check it worked

The record should show the intended assignment, latest run and the next step. Verify changes with a fresh task read.

### If it does not work

If another worker is active, the owner has not approved the next step, or your grant is insufficient, hold the affected work and report one precise blocker.

## Worker workflow

### Before you start

Use the MCP bridge for your assigned run on the paired device. Check the authorized workspace and exact tests.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Check your assigned task, device, profile, exact scope and tests. Keep changes isolated, do not overwrite other work, and report meaningful progress rather than repeated activity.
2. Use read_atc_guide for a specific topic only when needed. Use the worker bridge to report progress and findings. Before a planned pause, report the last completed step and what stopped you; give concrete options and their impacts when available.
3. Resume only the work covered by the recorded reply and original scope. Submit completion with evidence; do not claim owner verification or broaden permissions.

### Check it worked

Confirm ATC shows the progress report, question or completion evidence attached to that run.

### If it does not work

If the bridge cannot accept a report, do not claim success. Preserve evidence locally within scope and tell the assigned coordinator when available.

## Tasks, subtasks and parallel work

### Before you start

Use the dashboard or an authorized write coordinator on your instance. Check existing tasks and active work first.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Open Tasks → New task for a goal or standalone job. Open its record to add a subtask, with separate scope and acceptance tests. Pick a compatible active profile, keep workspaces separate and check concurrency before starting another run.
2. Do not assume multiple independent worker runs can be attached to the same task record. Use separately assigned subtasks for parallel work when supported. Harness-internal subagents are not independent ATC workers.
3. Shared coordinator assignment and same-task workstreams are being tracked separately. Until the deployed tool list shows those controls, use only the available handoff and communication mechanisms.

### Check it worked

Check that parent and children show separate scopes and compatible assignments and that no other run was started unintentionally.

### If it does not work

If a parent, device or profile is missing or the work overlaps, stop before assigning and resolve the prerequisite.

## Set up ATC or a separate worker

### Before you start

Use a normal Linux user on the machine you are setting up. A worker joins an existing ATC server. The public repository contains the worker, not the coordinator.

### Check prerequisites

On either machine, check Git and user systemd:

```sh
command -v git
systemctl --user show-environment >/dev/null
```

On the worker, check Go (the current source build requires Go 1.27.5 or newer):

```sh
go version
```

Check only the harness you will use:

**Codex**

```sh
command -v codex
```

**Claude Code**

```sh
command -v claude
```

On a coordinator host, check that Podman is rootless. Expect `true`:

```sh
podman info --format '{{.Host.Security.Rootless}}'  # coordinator only; expect true
```

### Install a worker

1. Clone the public worker source, or open your existing checkout:
   ```sh
   git clone https://github.com/tusx/agent-task-coordinator.git
   cd agent-task-coordinator
   git log -1 --format='%h %s'
   ```

2. Select the reviewed revision from your administrator. There is no stable public server-and-worker release yet:
   ```sh
   printf 'Reviewed commit or tag: '
   IFS= read -r atc_ref
   test -n "$atc_ref" && git switch --detach -- "$atc_ref"
   ```

3. In the owner's dashboard, open **Devices → Pair device**. In the worker terminal, install the device. Enter the URL and one-time pairing code only when prompted:
   ```sh
   ./scripts/setup.sh device
   systemctl --user is-active atc-device.service
   ```

4. Approve the matching device in **Devices**, then activate only the intended profile.

### Install a coordinator instead

Clone the trusted **full** ATC repository provided by your administrator. Select its reviewed revision as above:

```sh
printf 'Trusted full ATC repository URL: '
IFS= read -r atc_repo
test -n "$atc_repo" && git clone -- "$atc_repo" atc && cd atc
```

Confirm the full checkout has the coordinator source and install only the coordinator:

```sh
test -d coordinator && ./scripts/setup.sh containers
systemctl --user is-active atc-coordinator.service
```

If owner enrollment was deferred, first configure the intended HTTPS origin for remote use, then complete enrollment locally:

```sh
./scripts/finish-setup.sh
```

### Check it worked

Open the intended coordinator dashboard. A paired worker appears online under **Devices**, with the selected profile confirmed. Pairing alone does not start work.

### If it doesn't work

Stop if the checkout, device, or profile does not match what your administrator approved. Do not re-pair an existing worker or change its keys as a troubleshooting shortcut.

## Update ATC software or reload a profile

### Before you start

Work from the existing checkout on the machine you intend to update. Review a compatible stable release. Make a verified backup before updating a coordinator. Do not update or restart a machine with active work; for the coordinator, also check that its queue is empty.

### Check the checkout

From the checkout, inspect the local changes and installed source version:

```sh
git status --short
git log -1 --format='%h %s'
cat VERSION
git tag --points-at HEAD
```

If the working tree is dirty or no compatible stable release is available, stop. Don't force Git or replace the checkout with an unreviewed branch.

### Update the worker software

On the idle worker, in its checkout:

```sh
./scripts/update.sh device
```

Check that the worker unit is active and the binary reports the intended version:

```sh
systemctl --user is-active atc-device.service
"$HOME/.local/bin/atc-device" version
```

### Update the coordinator software instead

From its full checkout, with a verified backup and an idle ATC instance:

```sh
./scripts/update.sh containers
```

Check the coordinator service and local health endpoint:

```sh
systemctl --user is-active atc-coordinator.service
curl -fsS "http://127.0.0.1:$(cat "$HOME/.config/atc/port")/health"
```

### Check it worked

The updater may first fast-forward the checkout and stop. Read the release notes before repeating the same role command. Reopen the dashboard and verify the worker reconnects after an upgrade.

### Reload only a profile

A profile reload is not a software update and does not need a GitHub release. Go to **Devices → How to apply this profile** or read [Profile activation and reload](#profile-activation-and-reload).

## Profile activation and reload

### Before you start

In ATC, open **Devices**, find the worker, and note the exact profile and version. Wait for it to be idle before applying a manual change.

### Manual activation required

On the paired worker, open a terminal as the normal account that runs its ATC worker service. Paste:

```sh
"$HOME/.local/bin/atc-device" fetch
```

At the prompt, enter `y` for the matching profile and version, and `n` for any others. If a fresh owner authenticator code is required, enter it only at the local prompt.

### Other profile states

- **Waiting for profile approval:** open **Profiles**, select the pending version, and click **Approve idle reload** if offered.
- **Pending profile reload:** leave the device online and wait for it to become idle. No restart is needed.
- **Assisted first install:** in **Devices**, choose **Approve Codex profile** or **Approve Claude profile** only if shown for the matching device. Follow the device prompt.

### Only if your installation explicitly requires a worker restart

A normal fetch does not require restarting anything. If the device has a custom instance name, identify its unit first:

```sh
systemctl --user list-unit-files 'atc*-device.service' --no-legend
```

For the default `atc-device.service`, and only when the worker is idle, restart and check just that user unit:

```sh
systemctl --user restart atc-device.service
systemctl --user is-active atc-device.service
```

### Check it worked

Refresh **Devices**. **Latest profile applied** means that exact version was confirmed by the device. It does not independently verify a model or tier used on a subsequent run.

### If it doesn't work

Check that you used the right device, account, and version. Do not reboot or re-pair the device to clear a pending profile.

## Blockers and Work Questions

### Before you start

Open Blockers or Questions on your instance, or use the authorized coordinator read tools. Identify the exact task and pending decision.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Before a deliberate pause, the worker reports the last completed step, the reason it cannot proceed, and any real options. Include project and maintenance impacts when known; never invent them or include credentials or raw logs.
2. Open Blockers, read the last step and reported cause, then choose one offered remedy or enter your own reply. Submit once; ATC checks the exact original session. If no question was filed, check the device, profile or last run instead. Use Questions for separate plan approvals and nonordinary decisions.
3. A lost connection or crash can prevent a worker from filing a report. A stopped or disconnected worker is not proof that the work finished.

### Check it worked

The answered card leaves the owner action list or records the reply; confirm the original run queues as intended. A new genuine stop can return.

### If it does not work

If the question changed or the run is no longer compatible, re-read the record. Do not submit twice or bypass the approval flow.

## Models, task mode, and approvals

### Before you start

Open the applicable device and profile in ATC. Check supported options and your edit grant before making changes.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Open **Profiles → View** to inspect the saved defaults and device status. No authenticator code is needed to view this summary. To make changes, choose **Edit** and complete the existing authenticator prompt. Set the model, tier and effort, check the device supports them, then save and activate the new version. An explicit task override wins unless a rule locks the setting. Running jobs retain their settings.
2. Harness default uses the normal workflow. Plan first asks for a plan before implementation. Approval policy controls permission prompts, not what permissions the worker has.
3. Use Profiles or the coordinator’s list_profiles tool for the live device’s available models. Entries depend on the profile and harness; this guide is not a current model catalogue.
4. ATC records requested and reported model settings separately. Missing evidence should be identified as missing, not represented as verification.

When no model or service tier is pinned by the resolved task and profile settings, the harness chooses its default. Workers should not stop just to ask which model to use. ATC records the actual model only when the harness reports it. If a setting is not reported, ATC records that fact and ordinary work continues. A confirmed mismatch for a pinned setting, a provider rejection, or an explicitly strict verification profile is handled separately. A new profile version can require a fresh run instead of resuming an older session.

### Check it worked

The target device confirms the new profile. For a test run, compare requested and reported settings; unknown evidence remains unknown.

### If it does not work

If mismatched or unreported where strict verification is required, hold the task and decide on an approved model or supported tier before proceeding.

## Devices, harnesses, profiles and their limits

### Before you start

Locate the paired worker host and the owner’s Devices view. Have the intended approved profile and harness installed on that device.

### Steps

1. The device is the paired machine. The harness is the worker program, such as Codex or Claude Code. A profile is the versioned execution configuration allowed on that device; it is separate from a coordinator’s access to ATC.
2. In Devices, check online status and the confirmed profile version; in Profiles, check available model IDs and speeds. If a profile is not loaded, resolve activation first. If model or tier evidence is missing, do not assume it was applied.
3. A run is bounded by device capacity, profile and task options, sandbox and network access, and approvals. A request does not grant secrets, wider files, a different model or another device. If an option is unsupported in the harness, stop or obtain an approved alternative.

**Worker-side checks** (read-only; use the account that owns the default worker service):

```sh
systemctl --user show atc-device.service -p LoadState -p ActiveState -p Result -p FragmentPath
"$HOME/.local/bin/atc-device" version
journalctl --user -u atc-device.service -n 30 --no-pager
```

Read the logs locally. Never share credentials, pairing codes, or private task data from logs.

### Check it worked

The device is online, compatible and confirms the expected profile; current run counts remain within assigned limits.

### If it does not work

Resolve offline connectivity, pending activation or a missing harness before retrying. Do not change permissions or turn off safeguards to get a run started.

## Coordinator MCP reference

### Before you start

Use your own authorized coordinator grant and inspect its live tools list before applying reference instructions.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Use the tool catalogue for your grant, not this guide as authorization. To read one workflow and its limits, ask read_atc_guide for tool- plus the dashed tool name, such as tool-list-blockers.
2. A write grant authorizes only actions and tasks within scope. Owner-only actions, approval decisions, and task/session identity still apply.

### Check it worked

The cited tool is present for your grant and returns the expected result on the exact task.

### If it does not work

If a tool is unavailable or authorization is refused, check role and scope; do not substitute a broader action.

## Worker bridge reference

### Before you start

Use the worker bridge attached to your assigned run, not a coordinator account or unrelated terminal.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Workers use a run-scoped bridge to report, ask, and hand back results. It cannot change owner settings, approve work, assign other workers, or view unrelated private tasks.
2. Read one tool guide using worker-tool- and the dashed name, such as worker-tool-ask-questions.

### Check it worked

ATC acknowledges the report or shows the resulting question on the same run.

### If it does not work

If the bridge is unavailable, preserve scope and notify the coordinator. Do not open an unrelated run to work around it.

## Completion and review

### Before you start

Open the completed task on the intended ATC instance and collect the worker’s result and agreed acceptance tests.

**Where to do this:** use the dashboard or an authorized MCP client as described below. Do not try to replace role checks or approvals with terminal commands.

### Steps

1. Open the task after the worker reports complete. Check the artifacts and run the promised tests independently. Report exactly what passed and what remains uncertain. Record Complete unverified if final verification is still pending; use Verified complete only with explicit owner confirmation.
2. Do not mark interrupted, parked or untested work verified. Follow the task approval, device and profile boundaries.

### Check it worked

Record what you independently checked and confirm the resulting status matches what the owner approved.

### If it does not work

If evidence is incomplete or results differ, leave the task unverified and state exactly what remains, without declaring completion.
