# Deployment Guide

Reproducible deployment of the two Consumption Logic Apps that make up the Entra
ID guest lifecycle: **Mark** (find inactive guests, tag + disable them) and
**Delete** (remove tagged guests after a grace period).

```
workflows/                                  Workflow definitions - source of truth for behaviour
  mark-guests-eligible-for-removal.json
  delete-guests-after-grace-period.json
infra/
  main.bicep                                Both Logic Apps, definitions embedded from workflows/
  main.json                                 main.bicep compiled to ARM, for Deploy to Azure / the Portal
  modules/logic-app-workflow.bicep          One workflow + system-assigned managed identity
  main.parameters.json                      Sample parameter file
  deploy.sh                                 Linux / macOS / Azure Cloud Shell
  deploy.ps1                                Windows PowerShell / pwsh
```

The Bicep template creates the workflows and their managed identities. It cannot
grant Microsoft Graph app roles - those are directory objects, not ARM
resources - so the deploy scripts do that as a second step.

---

## Prerequisites

### Licensing - required, not optional

> **Reading `signInActivity` requires a Microsoft Entra ID P1 or P2 license in
> the tenant.** The Mark workflow decides who is inactive from
> `signInActivity.lastSuccessfulSignInDateTime` / `lastSignInDateTime`. Without
> a premium license, Microsoft Graph does not return the property and the
> workflow cannot identify inactive guests.
>
> Source: [How to detect and investigate inactive user accounts](https://learn.microsoft.com/entra/identity/monitoring-health/howto-manage-inactive-user-accounts)

### Microsoft Graph application permissions

Each managed identity gets its own set of **application** permissions (app roles)
on Microsoft Graph. `deploy.sh` / `deploy.ps1` assign them.

| App role | Mark | Delete | Why it is needed |
| --- | :---: | :---: | --- |
| `AuditLog.Read.All` | ✅ | | Gates the `signInActivity` property. Without it, Graph omits it and the solution cannot detect inactivity |
| `GroupMember.Read.All` | ✅ | ✅ | Enumerate `/groups/{id}/members` to get the users to evaluate |
| `User.ReadWrite.All` | ✅ | ✅ | Mark: `PATCH /users/{id}` for `accountEnabled` and `extensionAttribute14` / `15`. Delete: read the attributes and `DELETE /users/{id}`, for which it is the only application permission |

**The Mark identity could technically delete users.** Writing
`onPremisesExtensionAttributes` needs `User.ReadWrite.All`: under
`User.ReadUpdate.All` the `PATCH` is rejected with `403` (verified against a live
tenant), and the only alternative, `Directory.ReadWrite.All`, is broader
everywhere except user deletion. Since `User.ReadWrite.All` also allows
`DELETE /users`, the rule that Mark never deletes is enforced by its workflow
definition. Restrict who can edit the Logic Apps accordingly. Sources:
[Update user](https://learn.microsoft.com/graph/api/user-update?view=graph-rest-1.0#permissions),
[Delete user](https://learn.microsoft.com/graph/api/user-delete?view=graph-rest-1.0#permissions).

Override the lists with `--mark-roles` / `--delete-roles` (`-MarkRoles` /
`-DeleteRoles`), or `--roles` / `-Roles` for one list on both. Roles an identity
holds beyond its list are reported as a warning; `--prune-roles` / `-PruneRoles`
removes them. Run that once on older installations, e.g. to drop
`AuditLog.Read.All` from the Delete identity or the v1 roles
`User.EnableDisableAccount.All` / `User.DeleteRestore.All`.

### Tooling and rights

- **Azure CLI**, logged in (`az login`) against the target subscription.
- **jq** - used by `deploy.sh` (preinstalled in Azure Cloud Shell). Not needed by `deploy.ps1`.
- **Bicep** - bundled with recent Azure CLI; `az bicep install` if missing.
- Azure RBAC: **Contributor** on the target subscription or resource group.
- Entra ID: **Privileged Role Administrator** or **Global Administrator** - granting
  Graph app roles to a managed identity requires it. A Contributor alone will get
  through the Bicep deployment and then fail on role assignment.

### Directory objects

Two dynamic security groups (see the README for the membership rules) and their
object IDs:

| Group | Feeds | Membership rule summary |
| --- | --- | --- |
| `GRP_SEC_GuestUserLCM_AllGuests` | Mark workflow | Guests, enabled, not excluded via `extensionAttribute15` |
| `GRP_SEC_GuestUserLCM_EligibleForRemoval` | Delete workflow | `extensionAttribute14 = MarkedEligibleforRemoval` and disabled |

Extension attributes used:

| Attribute | Direction | Meaning |
| --- | --- | --- |
| `extensionAttribute13` | **read only** | Approved access end date, written by VouchGate. A parseable `yyyy-MM-dd` in the past marks the guest with `reasonCode: expiry`. Empty, null and unparseable values are treated as "no expiry set" and never mark. |
| `extensionAttribute14` | written by Mark, read by Delete | Lifecycle flag, always the literal `MarkedEligibleforRemoval` regardless of which of the three reasons fired - the Delete workflow gates on exact equality, so a reason-specific value would break the handoff. |
| `extensionAttribute15` | written by Mark, read by Delete and by the group rule | Mark timestamp **and** exclusion sentinel. See [Exclusion](#exclusion-enforced-by-the-group-not-the-workflow). |

`extensionAttribute14` and `extensionAttribute15` must be free for this solution's
use in your tenant. `extensionAttribute13` must be free *or* owned by VouchGate -
this solution only reads it.

---

## Quickstart

Both scripts are idempotent - re-run them freely. Both default to
`ReportOnly = true`, so a first deployment cannot disable or delete anything.

### Linux, macOS, Azure Cloud Shell

```bash
git clone https://github.com/daniel-fraubaum/EntraID-Guest-User-LifeCycle-Management.git
cd EntraID-Guest-User-LifeCycle-Management

az login
az account set --subscription "<subscription-id>"

./infra/deploy.sh \
  --resource-group rg-entraid-guest-lcm \
  --location westeurope \
  --all-guests-group-id "<objectId of GRP_SEC_GuestUserLCM_AllGuests>" \
  --eligible-group-id  "<objectId of GRP_SEC_GuestUserLCM_EligibleForRemoval>"
```

### Windows PowerShell / pwsh

```powershell
git clone https://github.com/daniel-fraubaum/EntraID-Guest-User-LifeCycle-Management.git
cd EntraID-Guest-User-LifeCycle-Management

az login
az account set --subscription "<subscription-id>"

./infra/deploy.ps1 `
  -ResourceGroup rg-entraid-guest-lcm `
  -Location westeurope `
  -AllGuestsGroupId "<objectId of GRP_SEC_GuestUserLCM_AllGuests>" `
  -EligibleGroupId  "<objectId of GRP_SEC_GuestUserLCM_EligibleForRemoval>"
```

Either script prints both workflow names and both managed identity object IDs
when it finishes.

### Azure Portal (Deploy to Azure)

For deployments without local tooling, the compiled template
[`infra/main.json`](../infra/main.json) works like the v1 ARM templates did:

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdaniel-fraubaum%2FEntraID-Guest-User-LifeCycle-Management%2Fmain%2Finfra%2Fmain.json)

or **Deploy a custom template → Build your own template in the editor**, paste
the file, fill in the group object IDs and deploy. Both workflows are created in
one deployment, each with its system-assigned managed identity, and **Disabled**:
`workflowState` defaults to `Disabled` because a template cannot grant Graph app
roles, and a run before the roles exist would cache a role-less token (see
[Why a fresh install starts Disabled](#why-a-fresh-install-starts-disabled)).

Then grant the roles and enable the workflows, from any shell with `az` and `jq`,
for example Azure Cloud Shell after cloning the repository:

```bash
./infra/deploy.sh --resource-group rg-entraid-guest-lcm --skip-infra --enable
```

#### Without cloning: plain Azure CLI

If you would rather not clone the repository, paste this into Azure Cloud Shell
(Bash). It does the same as `--skip-infra --enable`: grants each identity its
own roles (see [Microsoft Graph application permissions](#microsoft-graph-application-permissions)),
skips roles that already exist, waits two minutes and only then enables both
workflows. Adjust `RG` and the two workflow names if you changed them in the
template. Run it as Privileged Role Administrator or Global Administrator.

```bash
RG="rg-entraid-guest-lcm"
MARK="Logic-EntraIDGuestLCM-MarkGuestsEligibleforRemoval"
DELETE="Logic-EntraIDGuestLCM-DeleteGuestUsersAfterGracePeriod"
GRAPH_APP_ID="00000003-0000-0000-c000-000000000000"

GRAPH_SP_ID=$(az ad sp show --id "$GRAPH_APP_ID" --query id -o tsv)

grant() {
  local WORKFLOW="$1"; shift
  local MI_ID
  MI_ID=$(az resource show -g "$RG" -n "$WORKFLOW" --resource-type Microsoft.Logic/workflows --query identity.principalId -o tsv)
  echo "$WORKFLOW -> $MI_ID"
  for ROLE in "$@"; do
    ROLE_ID=$(az ad sp show --id "$GRAPH_APP_ID" --query "appRoles[?value=='$ROLE' && contains(allowedMemberTypes, 'Application')].id | [0]" -o tsv)
    EXISTS=$(az rest --method GET --url "https://graph.microsoft.com/v1.0/servicePrincipals/$MI_ID/appRoleAssignments" --query "length(value[?appRoleId=='$ROLE_ID'])" -o tsv)
    if [ "$EXISTS" != "0" ]; then echo "  $ROLE already assigned"; continue; fi
    az rest --method POST \
      --url "https://graph.microsoft.com/v1.0/servicePrincipals/$MI_ID/appRoleAssignments" \
      --headers "Content-Type=application/json" \
      --body "{\"principalId\":\"$MI_ID\",\"resourceId\":\"$GRAPH_SP_ID\",\"appRoleId\":\"$ROLE_ID\"}" \
      --output none && echo "  $ROLE granted"
  done
}

grant "$MARK"   AuditLog.Read.All GroupMember.Read.All User.ReadWrite.All
grant "$DELETE" GroupMember.Read.All User.ReadWrite.All

echo "Waiting 2 minutes so the first token already carries the roles..."
sleep 120

for WORKFLOW in "$MARK" "$DELETE"; do
  WF_ID=$(az resource show -g "$RG" -n "$WORKFLOW" --resource-type Microsoft.Logic/workflows --query id -o tsv)
  az rest --method POST --url "https://management.azure.com$WF_ID/enable?api-version=2019-05-01" --output none && echo "$WORKFLOW enabled"
done
```

`infra/main.json` is generated from `main.bicep`; do not edit it by hand. After
changing a workflow or the Bicep, rebuild it with
`az bicep build --file infra/main.bicep --outfile infra/main.json`;
`scripts/validate-workflows.py` fails while it is out of date.

### What the scripts do

1. Create the resource group if it does not exist.
2. Deploy `infra/main.bicep` - both workflows, each with a system-assigned managed identity. On a **fresh install** (no workflow in the resource group yet) they are deployed `Disabled`.
3. Read both managed identity object IDs from the deployment outputs.
4. Wait for those identities to appear in the directory, then assign each identity its Graph app roles, skipping any already present, and warn about (or with `--prune-roles` remove) roles beyond its list.
5. On a fresh install: wait 120 seconds, then enable both workflows.

Directory writes replicate asynchronously, so every lookup and the role
assignment itself retries **up to 5 times with 15 seconds between attempts**,
and the last error line of a failed attempt is shown in the warning. No call is
ever made with an empty id: if a lookup returns nothing, it is retried and then
aborts with an explicit error rather than sending a malformed request.

### Why a fresh install starts Disabled

A Recurrence trigger fires **once, immediately**, when a workflow is enabled for
the first time, or created Enabled. Re-enabling a workflow that was disabled, a
later redeploy and a `--report-only` update do not fire it (all verified in a
test tenant). If that first run happened before the Graph app roles were assigned,
the managed identity would obtain a token without them. Managed identity tokens
are cached for up to ~24 hours and cannot be refreshed on demand
([Microsoft Learn](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations#limitation-of-using-managed-identities-for-authorization)),
so the workflows would keep failing with `403` long after the roles exist.

The wait before enabling covers directory replication, not that cache. Even with
the roles assigned first, a run in the first hours can still see `403
Authorization_RequestDenied` for some or all guests in `errors[]`. Such a run is
marked Failed (see [Run status](#run-status-failed-means-not-everything-worked)).
Wait, then run again in report-only mode until `errors[]` is empty.

Deploying Disabled, assigning the roles, waiting, and enabling last avoids that.
The first enable still fires one run of each workflow right away. With the default
`ReportOnly = true` that run only reports; the scripts warn if you deploy a fresh
install with `--report-only false`. If you pass `workflowState=Disabled` in a
parameters file, the workflows stay Disabled. With `--skip-permissions` they stay
Disabled too; enable them after assigning the roles with
`./infra/deploy.sh --resource-group RG --skip-infra --enable`.

### Partial runs

| Goal | Command |
| --- | --- |
| Everything (default) | `./infra/deploy.sh --resource-group RG --all-guests-group-id … --eligible-group-id …` |
| Infrastructure only, grant roles later | `./infra/deploy.sh --resource-group RG … --skip-permissions`, later `--skip-infra --enable` |
| Re-assign Graph roles only | `./infra/deploy.sh --resource-group RG --skip-infra` |
| Remove roles beyond the per-identity lists | `./infra/deploy.sh --resource-group RG --skip-infra --prune-roles` |
| Flip the dry-run switch on one workflow | `./infra/deploy.sh --resource-group RG --skip-infra --report-only false --workflow mark` |
| Flip the dry-run switch on both | `./infra/deploy.sh --resource-group RG --skip-infra --report-only false` |

PowerShell uses the same switches: `-SkipInfra`, `-SkipPermissions`,
`-PruneRoles`, `-Enable`, `-ReportOnly`, `-Workflow mark|delete|both`.

With `--skip-infra`, the scripts discover the existing workflows in the resource
group instead of reading deployment outputs, so no group IDs are needed.

`--report-only` combined with `--skip-infra` updates **only** the `ReportOnly`
parameter, on both workflows or on the one named by `--workflow`: the script
reads the workflow, replaces that one parameter value, and writes it back with
the definition round-tripped unchanged and the managed identity preserved. This
does not fire the trigger. Without `--skip-infra`, `--report-only` is passed to
the Bicep deployment instead and always applies to both workflows.

A full redeploy **without** `--report-only` keeps the current `ReportOnly` of
each v2 workflow: the script reads it and passes it as `markReportOnly` /
`deleteReportOnly`, and prints what it kept. Without that, the template default
(`true`) would switch a live workflow back to report-only on every update. A
`reportOnly` in `--parameters-file` counts as explicit and wins (the sample
`main.parameters.json` sets `true`, so remove it from your copy if you want the
current values kept). Workflows still on v1 are not kept: an upgrade from v1
starts in report-only mode on purpose.

Do not change `ReportOnly` in the Logic App designer. Its **Parameters** pane
edits the definition's default value, and the deployed value in the
`parameters` block after the definition overrides it. The script changes the
deployed value.

---

## First run: keep ReportOnly = true

**Do not skip this.** Deleting a guest is irreversible once the Entra ID deleted-users
retention window passes. Both workflows ship with `ReportOnly = true`, which
makes them evaluate every guest and report what they *would* do without touching
a single account.

Run each workflow at least once in report-only mode, read the report, confirm the
population and the thresholds look right, and only then go live.

### 1. Trigger a run manually

Both workflows have a single trigger named `Recurrence` and would otherwise only
fire on their weekly schedule. Trigger one now:

```bash
SUBSCRIPTION_ID=$(az account show --query id -o tsv)
RESOURCE_GROUP=rg-entraid-guest-lcm
WORKFLOW=Logic-EntraIDGuestLCM-MarkGuestsEligibleforRemoval

az rest --method POST --url \
  "https://management.azure.com/subscriptions/${SUBSCRIPTION_ID}/resourceGroups/${RESOURCE_GROUP}/providers/Microsoft.Logic/workflows/${WORKFLOW}/triggers/Recurrence/run?api-version=2016-06-01"
```

> The `logic` Azure CLI extension covers workflow CRUD (`az logic workflow
> create|show|list|update|delete`) but exposes no verb for firing a trigger, so
> the `az rest` call above is the Azure CLI path. In PowerShell you can instead
> use `Start-AzLogicApp -ResourceGroupName <rg> -Name <workflow> -TriggerName Recurrence`
> from the `Az.LogicApp` module, or the Portal's **Run trigger** button.

### 2. Read the report

Each run ends with a Compose action holding the full JSON report:

| Workflow | Report action |
| --- | --- |
| Mark | `Generate_JSON_Report` |
| Delete | `Generate_Final_Report` |

**Portal:** Logic App → **Run history** → newest run → the report action → **Outputs**.

**CLI** - newest run's status, then that action's output:

```bash
BASE="https://management.azure.com/subscriptions/${SUBSCRIPTION_ID}/resourceGroups/${RESOURCE_GROUP}/providers/Microsoft.Logic/workflows/${WORKFLOW}"

RUN=$(az rest --method GET --url "${BASE}/runs?api-version=2016-06-01&\$top=1" \
        --query 'value[0].name' -o tsv)

az rest --method GET \
  --url "${BASE}/runs/${RUN}/actions/Generate_JSON_Report?api-version=2016-06-01" \
  --query 'properties.outputsLink.uri' -o tsv | xargs curl -s | jq .
```

What to check in the report before going live:

- The run status is **Succeeded**. A Failed run still has the report; `reportMetadata.failureReasons` says why.
- `reportMetadata.mode` is `Report Only` - proof nothing was changed.
- `reportMetadata.totalMembersFound` is non-zero. Zero means the dynamic group is empty or unreadable, not that every guest is active.
- `summary.totalAffectedUsers` is plausible for your tenant. A surprisingly high number usually means the threshold is too aggressive or `signInActivity` is missing (see troubleshooting).
- **`affectedUsers[].reasonCode`** - every entry carries one of `inactivity`,
  `never-signed-in` or `expiry`. Check the mix:
  - a large `expiry` count usually means `extensionAttribute13` was backfilled with historical dates;
  - a large `never-signed-in` count with recent `createdDateTime` values means `newAccountGraceDays` is too low for your invitation flow;
  - everything landing in `inactivity` with `lastSignIn: null` means `signInActivity` is not being returned at all - check licensing and `AuditLog.Read.All`.
- `affectedUsers[]` - spot-check a few UPNs by hand against the Entra ID sign-in logs.

The three reasons are mutually exclusive by construction, so a guest appears at
most once per run and produces at most one disable request.

Also check the three bookkeeping sections - they are always present and empty when
nothing applies:

- **`summary.warnings[]`** - read this first. Non-empty means some work did not complete.
- **`throttledUnprocessed[]`** - requests still `429`/`5xx` after 5 attempts. Those guests were **not** evaluated or **not** disabled this run. The next scheduled run retries them; a consistently non-empty list means `batchSize` is too aggressive for your tenant.
- **`errors[]`** - per-item `4xx` other than `429`. A `403` here means a missing Graph app role; a `404` usually means the guest was deleted between enumeration and evaluation and is benign.
- **`excluded[]`** (Mark only) - guests skipped because `extensionAttribute15` is `ExcludeFromLCM`. Seeing entries here is the guard working, not a problem.

### 3. Go live

Once the report looks right, go live with the Mark workflow first:

```bash
./infra/deploy.sh --resource-group rg-entraid-guest-lcm --skip-infra --report-only false --workflow mark
```

Leave Delete in report-only for a full cycle, check its report, then:

```bash
./infra/deploy.sh --resource-group rg-entraid-guest-lcm --skip-infra --report-only false --workflow delete
```

Stagger the two workflows: Mark runs Sunday 01:00 UTC, Delete Sunday 03:00 UTC
(the triggers set no `timeZone`). The gap lets the disable + tag propagate into
the `EligibleForRemoval` dynamic group before the Delete workflow enumerates it.

---

## Parameter reference

Set on `infra/main.bicep`; each is passed through to the corresponding workflow parameter.

| Bicep parameter | Workflow parameter | Default | Applies to | Meaning |
| --- | --- | --- | --- | --- |
| `allGuestsGroupId` | `guestSourceGroupId` | - | Mark | Object ID of the All Guests group |
| `eligibleForRemovalGroupId` | `guestSourceGroupId` | - | Delete | Object ID of the Eligible For Removal group |
| `inactivityThresholdDays` | `InactivityThresholdDays` | `180` | Mark | Days since last sign-in before a guest is marked |
| `deletionThresholdDays` | `DeletionThresholdDays` | `30` | Delete | Days after marking before deletion |
| `newAccountGraceDays` | `NewAccountGraceDays` | `30` | Mark | Minimum account age before a never-signed-in guest may be marked. **Additional** to `inactivityThresholdDays`, not a replacement |
| `reportOnly` | `ReportOnly` | `true` | Both | Dry run. Nothing is disabled or deleted while true |
| `markReportOnly` / `deleteReportOnly` | `ReportOnly` | empty | Mark / Delete | Optional per-workflow override (`'true'` / `'false'`); empty means `reportOnly`. Set by the scripts on a redeploy to keep each workflow's current value |
| `batchSize` | `BatchSize` | `20` | Both | Users per Graph `$batch` request (1-100) |
| `workflowState` | - | `Disabled` | Both | Whether the weekly schedule is armed. Disabled by default for portal deployments; the scripts pass `Disabled` on a fresh install (then enable after the roles) and the current state on a redeploy. A value in `--parameters-file` wins |

Every declared workflow parameter is now read by the definitions - there are no
inert parameters. Two notes on semantics:

- **`newAccountGraceDays` is a guard, not a switch.** A never-signed-in guest must
  be older than `inactivityThresholdDays` **and** older than `newAccountGraceDays`.
  With the defaults (`180` / `30`) the 180-day threshold binds and behaviour is
  identical to before this parameter was wired. The grace period only becomes the
  binding constraint when it exceeds `inactivityThresholdDays` - which is the case
  it exists for, since email-invited guests may have no sign-in for weeks before
  first redemption. If you lower `inactivityThresholdDays` to, say, 14 days, raise
  `newAccountGraceDays` to keep fresh invitations safe.
- **There is no exclusion parameter.** See the next section.

## Exclusion: enforced by the group, not the workflow

Neither workflow contains exclusion logic. A guest is excluded by the *dynamic
membership rule* of the source group:

```kusto
(user.userType -eq "Guest") and (user.extensionAttribute15 -ne "ExcludeFromLCM") and (user.accountEnabled -eq true)
```

An excluded guest is not a member of `GRP_SEC_GuestUserLCM_AllGuests`, so the Mark
workflow never enumerates it and never evaluates it. The workflow processes
whatever the group hands it. Changing the sentinel value `"ExcludeFromLCM"` means
editing that membership rule - nothing in `infra/` or `workflows/` reads it, which
is why it is not exposed as a parameter.

### `extensionAttribute15` carries two meanings

The same field is both the exclusion sentinel and the mark timestamp. That is
workable but it can collide:

| Situation | Outcome |
| --- | --- |
| Excluded *before* ever being marked | Safe. Never in the group → never evaluated → the flag survives. |
| Excluded *after* being marked | The mark timestamp is replaced by `"ExcludeFromLCM"`. The Delete workflow compares that value against a threshold date, and `"ExcludeFromLCM"` sorts after any ISO date, so the guest is **not** deleted. Exclusion wins - the safe direction. |
| Excluded but still in the group, because dynamic membership has not re-evaluated | **Safe since v2.0.0.** See the guard below. |

### Second line of defence: the in-workflow guard

Dynamic group membership is not instantaneous, so the Mark workflow does not rely
on the group alone. It checks `extensionAttribute15` on every guest it evaluates
and skips any whose value is `ExcludeFromLCM` - never marking, never disabling -
regardless of how that guest ended up in the group. The comparison is
case-insensitive and whitespace-trimmed, so `excludefromlcm` and
`" ExcludeFromLCM "` are both honoured; the dynamic membership rule itself is a
case-sensitive exact match, so the guard is deliberately the more permissive of
the two.

Skipped guests appear in the report's `excluded[]` section with their UPN, so the
guard is auditable rather than invisible. Before v2.0.0 a guest caught in
re-evaluation lag had its exclusion flag permanently overwritten by the mark
timestamp; that can no longer happen.

The guard protects the *sentinel value*, not the field. If `extensionAttribute15`
holds anything other than `ExcludeFromLCM`, marking still overwrites it with a
timestamp. Keep the field dedicated to this solution - and if you need an
exclusion the workflow can never touch, point the membership rule at a different
unused `extensionAttribute` instead. That is a change to the rule and the
prerequisites, not to the workflows.

### Run status: Failed means not everything worked

Both workflows end as **Failed** whenever a guest could not be fully evaluated or
acted on: any entry in `errors[]` or `throttledUnprocessed[]`, fewer evaluated
guests than group members, a failed or rate-limited `$batch` call, a failed group
read, fewer successful disables or deletes than were due in live mode, entries in
`failedDeletes` (Delete), or a core action ending Failed or TimedOut. The report
action runs first, so the JSON report is always there; the run error
`LifecycleRunFailed` and `reportMetadata.failureReasons` list every reason, and
`reportMetadata.finalStatus` is `Failed`. A hard error (failed group read, failed
or rate-limited `$batch` call) stops processing for the rest of that run.

Put an Azure Monitor alert on the **Runs Failed** metric of both Logic Apps, so
a failure reaches someone instead of waiting in the run history.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Run fails `403 Forbidden` on the first Graph call, roles not assigned | App roles missing on that identity | `./infra/deploy.sh --resource-group RG --skip-infra`, then re-trigger |
| Run fails `403 Forbidden`, although the roles **are** assigned, sometimes alternating with successful runs | The identity obtained a token before the roles existed, e.g. a run fired by creating or enabling the workflow. Managed identity tokens are cached for up to ~24 hours and cannot be refreshed | Wait up to 24 hours, or delete both workflows and redeploy: a fresh install creates new identities, assigns the roles and only then enables the workflows |
| A run starts right after the first deployment or enable | A Recurrence trigger fires once when a workflow is enabled for the first time (or created Enabled) | Expected. On a fresh install the scripts enable the workflows only after the roles are assigned |
| `Failed to assign <role>` at the end of deployment | See the warning above it. A `403` means your account lacks Privileged Role Administrator / Global Administrator | Have an eligible admin re-run with `--skip-infra` |
| Warning `… also holds <role>, which is not in its role list` | Installed before the per-identity role split, or a role granted by hand | `./infra/deploy.sh --resource-group RG --skip-infra --prune-roles` |
| `Managed identity … is not visible in the directory yet` | Identity has not replicated within 5 × 15 s | Wait a few minutes, re-run with `--skip-infra` |
| Report shows every guest as never-signed-in | `signInActivity` is absent - missing P1/P2 license or `AuditLog.Read.All` | Verify tenant licensing, then confirm the role assignment on **both** identities |
| `totalMembersFound: 0` | Group ID wrong, group empty, or `GroupMember.Read.All` missing | Check the object ID; confirm membership in the Portal; re-run role assignment |
| `ReportOnly` changed in the designer has no effect, or is `true` again after an update | The designer's Parameters pane sets the definition default, which the deployed value overrides; before 2.0.2 a full redeploy also reset it to `true` | `./infra/deploy.sh --resource-group RG --skip-infra --report-only false --workflow mark` |
| Users marked but never deleted | Delete workflow still in report-only, grace period not elapsed, or the user is not in the Eligible group | Check `ReportOnly`, `extensionAttribute15` age vs `deletionThresholdDays`, and that `accountEnabled = false` |
| Guests marked `reasonCode: expiry` unexpectedly | `extensionAttribute13` holds historical dates, e.g. from a backfill | Inspect the `accessExpiredOn` values in the report; clear or correct the attribute before leaving report-only |
| A guest with an expiry date in the past is **not** marked | Value is not a parseable `yyyy-MM-dd`, or the guest already matched `inactivity` / `never-signed-in` in the same run | Check the exact attribute value; the three reasons are exclusive, so a guest already marked for another reason will not also appear as `expiry` |
| An excluded guest got marked anyway | Dynamic group membership had not re-evaluated, so the guest was still a member and the mark overwrote `"ExcludeFromLCM"` | Restore the flag, confirm the guest leaves the group, and see [Exclusion](#exclusion-enforced-by-the-group-not-the-workflow) |
| Run fails with a rate-limit message | Graph throttling on the `$batch` **call itself** (transport-level `429`), which is separate from per-item throttling | Lower `batchSize` and redeploy |
| `throttledUnprocessed[]` is non-empty | Per-item `429`/`5xx` still failing after 5 retry attempts | Often no action: the next scheduled run retries. If it persists, lower `batchSize` |
| Run takes far longer than usual | The retry loop is honouring `Retry-After` waits (up to 300 s per attempt, 5 attempts per batch) | Expected under throttling. Lower `batchSize` to reduce it |
| `errors[]` contains `403` entries | A Graph app role is missing on that workflow's managed identity | `./infra/deploy.sh --resource-group RG --skip-infra` |
| Only **some** guests fail with `403 Authorization_RequestDenied` right after deployment, run marked Failed | Roles are assigned, but some managed identity tokens were issued before the assignment and are still cached (up to ~24 hours) | Check the assignments with `az rest --method GET --url "https://graph.microsoft.com/v1.0/servicePrincipals/<principalId>/appRoleAssignments"`, then wait and run again in report-only mode |
| Run marked Failed although the report looks fine | `reportMetadata.failureReasons` lists why, for example a few `404`s in `errors[]` | Read the reasons. `404`s for guests deleted mid-run are benign and clear on the next run |
| `errors[]` contains `404` entries | Guest was deleted between enumeration and evaluation | Benign; no action |
| An excluded guest appears in `excluded[]` | The in-workflow guard caught a guest that was still in the source group | Expected during dynamic-membership lag; the guard prevented the mark |
| Deployment fails: `expected value of type … 36` | A group ID is empty or not a GUID | Pass real object IDs - `main.bicep` rejects malformed ones rather than deploying a broken workflow |
| `deploy.sh: jq not found` | jq missing | Install jq, or use `deploy.ps1`, or run in Azure Cloud Shell |
| Delete run reports failures with status 404 | User already deleted, e.g. by a concurrent run | Harmless. Since v2.0.0 these land in `errors[]` rather than `failedDeletes[]`, and no longer fail the run |

---

## Sources

- [List users - sign-in activity example, permissions and paging limits](https://learn.microsoft.com/graph/api/user-list?view=graph-rest-1.0#examples)
- [How to detect and investigate inactive user accounts - P1/P2 requirement](https://learn.microsoft.com/entra/identity/monitoring-health/howto-manage-inactive-user-accounts)
- [Access Microsoft Graph from a secured app as the app - granting app roles to a managed identity](https://learn.microsoft.com/entra/identity-platform/multi-service-web-app-access-microsoft-graph-as-app#grant-access-to-microsoft-graph)
- [Microsoft.Logic/workflows/triggers](https://learn.microsoft.com/azure/templates/microsoft.logic/workflows/triggers)
