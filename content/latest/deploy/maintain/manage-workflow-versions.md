---
title: 'Manage old workflow versions'
date: '2026-12-09T10:00:00-03:00'
categories: ["how-to"]
description: Find the runs that hold an old workflow version open, finish or kill them, remove a stuck version, and switch an install over from the shared Restate URI to versioned deployments.
weight: 300
aliases:
  - /deploy/maintain/manage-workflow-versions
---

Each release of the workflow engine is its own Restate deployment, and a run finishes on the code that started it.
After an upgrade, old version pods keep serving its runs.
Once nothing is pinned to the old version, its pods delete its deployment and exit.

Use this guide when:

- The `WorkflowVersionHeldOpen` alert fires, or the [version metrics](#1-find-the-versions-that-are-still-open) show an old version that is still registered long after an upgrade.
- An old version pods [times out](#remove-a-stuck-version) with runs still pinned to them.
- You [switch over from the StatefulSet](#switch-over-from-the-statefulset) (workflow chart 1.4.1 or earlier) to chart 1.4.2).

## Why a version stays open

Versions stay open for the following reasons:

- A run is pinned to the version that started it until it finishes.
- A run that waits on a user task, timer, message or call activity keeps its version registered, and its pods running, for as long as it waits (even days).
- The old pods wait for at most `shutdown.upgradeDrainTimeout`, which the chart sets just under the pod's `terminationGracePeriodSeconds` (default 24 hours).

If the runs are still pinned, the pods exit and leave the deployment registered with no pods behind it.
When one of those runs wakes, Restate can't reach its version and retries it until it is paused.

## Prerequisites

Reach the Restate admin API (port 9070). In Kubernetes:

```bash
kubectl port-forward svc/restate 9070:9070
```

The commands in this guide use `ADMIN=http://localhost:9070`.

## 1. Find the versions that are still open

The engine reports every version Restate still has registered, on each engine pod's `/metrics`:

```promql
max by (version) (workflow_version_pinned_runs)
max by (version) (workflow_version_superseded_seconds) / 3600
```

The first query returns the number of unfinished runs pinned to each version.
The second returns how many hours ago a newer version took over. The latest version reports `0`.
The `version` label is the version's Service, `{FULLNAME}-{VERSION}`, and `deployment_id` is its Restate deployment.

Without Prometheus, list the registered deployments directly:

```bash
curl -s $ADMIN/deployments | jq -r '.deployments[] | select(any(.services[]; .name == "com.rhize.workflow.instance")) | "\(.id) \(.uri) \(.created_at)"'
curl -s $ADMIN/services/com.rhize.workflow.instance | jq -r .deployment_id
```

The second command prints the latest deployment ID. Every other deployment listed is an old version.

## 2. Find the runs that hold it open

List the unfinished runs pinned to the old version deployment:

```bash
curl -s -X POST $ADMIN/query -H 'content-type: application/json' -H 'accept: application/json' -d '{"query": "SELECT id, target, status, created_at, modified_at FROM sys_invocation WHERE pinned_deployment_id = '\''<DEPLOYMENT_ID>'\'' AND status <> '\''completed'\'' ORDER BY created_at"}'
```

- `com.rhize.workflow.instance/<instance>/Run` is the run itself. A `com.rhize.workflow/CreateAndRun` row is the call that started it and is still waiting for its result, as for a message start that acknowledges on completion. Treat the two as a pair.
- `suspended` runs are waiting. `running` or `backing-off` runs are being executed or retried.
- To see what a run waits on, read its `paused:<element>` state:

  ```bash
  curl -s -X POST $ADMIN/query -H 'content-type: application/json' -H 'accept: application/json' -d '{"query": "SELECT service_key, key, value_utf8 FROM state WHERE service_name = '\''com.rhize.workflow.instance'\'' AND key LIKE '\''paused:%'\''"}'
  ```

When an old pod times out, it also logs `Run still pinned to this version` for each run, with its ID, target, status and creation time.

## 3. Finish or kill the runs

While the old version's pods are still running, finish each run where you can, so it completes on its own code:

- **Finish it:** ask its users to complete the user task (`completeTask`), or let the timer or message arrive.
- **Cancel it:** `cancelTask` ends a run parked on a user task or breakpoint.

Kill a run that should be abandoned.
Killing discards it without running any more of its code, so record its input first if it should be started again later:

```bash
curl -X PATCH $ADMIN/invocations/<INVOCATION_ID>/kill
```

Kill its waiting `CreateAndRun` too, if it has one.

{{< callout type="caution" >}}
Use `kill`, not `cancel`, for a run whose version has no pods left. Cancelling runs the handler, which needs the version's code.
{{< /callout >}}

Don't rely on `pause` here. Pausing a suspended invocation is accepted but has no effect, and the run resumes as soon as it is woken.
`restart-as-new` doesn't help either, because it only accepts finished invocations.
To run the work again, start a new run with `CreateAndRun`.

Once nothing is pinned to the version, its pods delete its deployment and exit on their own.
If its pods have already gone, [remove the version](#remove-a-stuck-version).

## Remove a stuck version

A version is stuck when its deployment is still registered but its pods have gone, usually because they timed out with runs still pinned.
`workflow_version_superseded_seconds` keeps rising for it, and its Service has no endpoints.

1. [Find the runs](#2-find-the-runs-that-hold-it-open) still pinned to it, and [kill each one](#3-finish-or-kill-the-runs). Its pods have gone, so it can't finish them.
1. Check that nothing is pinned to it anymore, then delete the deployment:

   ```bash
   curl -X DELETE "$ADMIN/deployments/<DEPLOYMENT_ID>?force=true"
   ```

   Restate only deletes a deployment with `force`, which doesn't check for pinned runs. Deleting a deployment with runs still pinned cuts them off: they fail on every retry until they are killed.
1. The version's Service is removed by the chart's cleanup Job at the next upgrade. To remove it now:

   ```bash
   kubectl delete service <fullname>-<version>
   ```

{{< callout type="warning" >}}
Don't start a pod of the old version to finish its runs.
On start, the pod registers its URI again. Finding its deployment registered but not the latest, it treats the start as a rollback and makes itself the latest, so new runs would start on the old code.
{{< /callout >}}

If runs are expected to wait longer than the grace period, such as user tasks left for days, raise `terminationGracePeriodSeconds` before the upgrade instead.

## Switch over from the StatefulSet

Chart 1.4.1 and earlier run the engine as a StatefulSet whose pods all register one shared URI, `http://workflow:8081`, with force.
Restate keeps one deployment for it and swaps the code behind it, so a run that started on the old code continues on the new code.
A run whose journal the old code wrote fails on the new code with a journal mismatch (`[570 Journal mismatch]`) and retries until it is paused.

The upgrade to chart 1.4.2 is the last one through the shared URI.
The release notes say when a release changes the journal shape. If it doesn't, skip to [step 4](#4-retire-the-shared-deployment).

{{< callout type="caution" >}}
**Token engine runs must be finished on a release that still has the token engine.**
The refactored engine no longer registers `WorkflowInstance`, `WorkflowToken`, `PARALLEL_GATEWAY`, `USER_TASK`, `CALL_ACTIVITY` or the `bpmn` handlers `CreateAndRun`, `ResumeBpmn` and `CompleteTask`.
Upgrade through 4.5 or 4.6.0 with `com.rhize.workflow` as the default engine first, and let the token runs finish there.
{{< /callout >}}

### 1. Find the waiting runs

List the workflow invocations that have not finished:

```bash
curl -s -X POST $ADMIN/query -H 'content-type: application/json' -H 'accept: application/json' -d '{"query": "SELECT id, target, status, created_at, modified_at FROM sys_invocation WHERE status <> '\''completed'\'' AND (target_service_name IN ('\''com.rhize.workflow.instance'\'', '\''com.rhize.workflow'\'', '\''WorkflowInstance'\'', '\''WorkflowToken'\'', '\''PARALLEL_GATEWAY'\'', '\''USER_TASK'\'', '\''CALL_ACTIVITY'\'') OR (target_service_name = '\''bpmn'\'' AND target_handler_name IN ('\''CreateAndRun'\'', '\''ResumeBpmn'\'', '\''CompleteTask'\''))) ORDER BY created_at"}'
```

Running runs drain on their own: on `SIGTERM`, each pod keeps serving until the runs it is executing have completed or suspended, for at most `shutdown.drainTimeout` (default 90s).
Waiting runs stay suspended in Restate and need the following steps.

### 2. Reduce the list before upgrading

Finish, cancel or kill each waiting run while the old code is still deployed, as in [Finish or kill the runs](#3-finish-or-kill-the-runs).
If the list is empty, upgrade as usual.

### 3. Handle runs that wake on the new code

A waiting run left in place replays its old journal on the new code when it is woken, fails with a journal mismatch and goes to `backing-off`.
Find these runs with the query from [step 1](#1-find-the-waiting-runs) (`status = 'backing-off'`, `last_failure` containing `Journal mismatch`), then pause each one:

```bash
curl -X PATCH $ADMIN/invocations/<INVOCATION_ID>/pause
```

If nobody pauses them, Restate's default retry policy (70 attempts, backing off to one per minute) pauses them after roughly an hour.
For each paused run, choose one of the following.

- **Kill it.** Kill the run, and its waiting `CreateAndRun` if it has one:

   ```bash
   curl -X PATCH $ADMIN/invocations/<INVOCATION_ID>/kill
   ```
   
   Use `kill`, not `cancel`: cancelling runs the handler, which replays the old journal again.

- **Finish it on the old code.** Use this only when the run must complete. It runs a temporary copy of the previous release beside the upgraded one.

   1. Run one pod of the previous workflow image with its own Service (for example `workflow-prev`), so Restate can reach it at its own URI.
   1. Register it, and note the deployment ID (`dp_…`) in the response:
   
      ```bash
      curl -X POST $ADMIN/deployments -H 'content-type: application/json' -d '{"uri": "http://workflow-prev:8081"}'
      ```
   
   1. Straight away, make the new release's deployment the latest again, because registering the temporary one made it the target for new invocations. Find the new release's URI in `GET $ADMIN/deployments`, then:
   
      ```bash
      curl -X POST $ADMIN/deployments -H 'content-type: application/json' -d '{"uri": "<NEW_RELEASE_URI>", "force": true}'
      ```
   
      Check that `deployment_id` in `GET $ADMIN/services/com.rhize.workflow.instance` is the new release's deployment again.
   1. Resume each paused run, and its `CreateAndRun` if any, on the temporary deployment:
   
      ```bash
      curl -X PATCH "$ADMIN/invocations/<INVOCATION_ID>/resume?deployment=<TEMPORARY_DEPLOYMENT_ID>"
      ```
   
   1. When the runs have completed, remove the temporary deployment, pod and Service:
   
      ```bash
      curl -X DELETE "$ADMIN/deployments/<TEMPORARY_DEPLOYMENT_ID>?force=true"
      ```

### 4. Retire the shared deployment

After the rollout, the shared deployment stays registered, and the `workflow` Service still selects the new pods, so runs pinned to it resume on the new code.

1. Find its ID:

   ```bash
   curl -s $ADMIN/deployments | jq -r '.deployments[] | select(.uri == "http://workflow:8081/" or .uri == "http://workflow:8081") | .id'
   ```

1. When no unfinished run is [pinned to it](#2-find-the-runs-that-hold-it-open), delete it, so that nothing reaches the new pods through the shared URI anymore:

   ```bash
   curl -X DELETE "$ADMIN/deployments/<DEPLOYMENT_ID>?force=true"
   ```

The `workflow` Service stays for other clients, but it is no longer registered with Restate.
Until it is deleted, the shared deployment shows in the version metrics with `version="workflow"`.

## Notes

- A pod that is draining keeps `/healthz` returning OK on purpose. Kubernetes already takes a terminating pod out of the ready endpoints, and with one replica it keeps sending connections to the terminating pod only while that pod is still serving. A running workflow's calls to task services need this.
- A run that is in `backing-off` when the drain starts keeps a request in flight on each retry, so it can hold the drain until the timeout.
