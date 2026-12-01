# 🚀 Entra ID Guest User Lifecycle Management (Azure Logic Apps)

Automate the lifecycle of Entra ID guest users - without expensive licenses. This solution uses two Azure Logic Apps to:
- 💤 Detect and disable inactive guest users, tagging them as eligible for removal
- 🧹 Delete tagged guest users after a configurable grace period

Includes report-only mode, dynamic group examples, and template-driven deployment for fast, consistent rollout.

---

## ✨ Highlights

- 💸 No premium identity governance license required
- 🧪 Report-only (dry-run) support
- 👥 Works with dynamic security groups
- 🆔 Uses Managed Identity + Microsoft Graph API
- 📊 Clear, auditable JSON reports per run
- ⚙️ Tunable thresholds and batch size

---

## 📁 Repository Layout

```
workflows/                                 Workflow definitions - source of truth for behaviour
  mark-guests-eligible-for-removal.json
  delete-guests-after-grace-period.json
infra/
  main.bicep                               Both Logic Apps, definitions embedded from workflows/
  main.json                                main.bicep compiled to ARM, for Deploy to Azure / the Portal
  modules/logic-app-workflow.bicep         One workflow + system-assigned managed identity
  main.parameters.json                     Sample parameter file
  deploy.sh / deploy.ps1                   Deploy + grant Graph app roles, idempotent
docs/deployment.md                         Deployment guide, first-run guidance, troubleshooting
docs/migration-v1-to-v2.md                 Upgrade notes for existing v1 installations
scripts/validate-workflows.py              Static validation of the workflow definitions
scripts/learn-search.py                    Query official Microsoft Learn docs from the CLI
```

---

## 🧩 Architecture

Two independent Consumption Logic Apps, each with its own system-assigned managed
identity, each fed by its own dynamic security group. They are deliberately
separate: the Mark app can disable but never delete, the Delete app deletes but
never marks, and the handoff between them is a pair of extension attributes on
the user object rather than shared state. That separation lives in the workflow
definitions: the Mark identity needs `User.ReadWrite.All` to write the extension
attributes, and that role would also allow `DELETE /users`. Restrict who can
edit the Logic Apps (see [Permissions](#-permissions-per-managed-identity)).

```
                 Entra ID tenant
                       |
   +-------------------+--------------------+
   |                                        |
GRP_SEC_GuestUserLCM_AllGuests      GRP_SEC_GuestUserLCM_EligibleForRemoval
 (guests, enabled, not excluded)     (extensionAttribute14 set, disabled)
   |                                        |
   v                                        v
Logic App 1: Mark                     Logic App 2: Delete
 Sunday 01:00 UTC                      Sunday 03:00 UTC
 reads  signInActivity                 reads  extensionAttribute14 + 15
        createdDateTime                       accountEnabled
        extensionAttribute13 (expiry)
        extensionAttribute15 (exclusion)
 writes extensionAttribute14 = MarkedEligibleforRemoval
        extensionAttribute15 = <UTC timestamp>
        accountEnabled = false                DELETE /users/{id}
   |                                        |
   +--------> JSON run report <-------------+
```

### Logic App 1: Mark Guests Eligible for Removal

Schedule: weekly, Sunday 01:00 UTC. Evaluates every member of the All Guests group
and marks a guest when **any one** of three conditions holds.

| `reasonCode` | `reason` in the report | Condition |
| --- | --- | --- |
| `inactivity` | Inactive - Last sign-in before threshold | Has sign-in activity, and the last **successful** sign-in (`lastSuccessfulSignInDateTime`, interactive or non-interactive, falling back to `lastSignInDateTime`) is older than `InactivityThresholdDays` |
| `never-signed-in` | Never logged in | No sign-in activity, `createdDateTime` present, and older than **both** `InactivityThresholdDays` **and** `NewAccountGraceDays` |
| `expiry` | Approved access period expired | `extensionAttribute13` parses as `yyyy-MM-dd` and is before today |

The three conditions are mutually exclusive by construction, so a guest is marked
at most once per run and carries exactly one `reasonCode`.

On a match, and only when `ReportOnly = false`:

- `extensionAttribute14 = "MarkedEligibleforRemoval"`
- `extensionAttribute15 = <current UTC timestamp>`
- `accountEnabled = false`

Guests whose `extensionAttribute15` is `ExcludeFromLCM` are skipped outright: never
marked, never disabled, regardless of group membership. See
[How exclusion actually works](#-how-exclusion-actually-works).

### Logic App 2: Delete Guests After Grace Period

Schedule: weekly, Sunday 03:00 UTC. Evaluates every member of the Eligible For Removal
group and deletes a guest when **all** of the following hold:

- `extensionAttribute14 = "MarkedEligibleforRemoval"`
- `extensionAttribute15` is older than `DeletionThresholdDays`
- `accountEnabled = false`

Deletion happens only when `ReportOnly = false`. The two hour gap between the
schedules lets the disable plus tag propagate into the Eligible For Removal group
before the Delete app enumerates it.

---

## 🔗 Extension Attribute Contract

Three `onPremisesExtensionAttributes` fields carry the whole lifecycle. This is the
contract; nothing else is shared between the two Logic Apps.

| Attribute | Written by | Read by | Meaning |
| --- | --- | --- | --- |
| `extensionAttribute13` | **VouchGate** (never by this solution) | Mark app | Approved access end date. A parseable `yyyy-MM-dd` in the past marks the guest with `reasonCode: expiry`. |
| `extensionAttribute14` | Mark app | Delete app, Eligible For Removal group rule | Lifecycle flag, always the literal `MarkedEligibleforRemoval`. |
| `extensionAttribute15` | Mark app (timestamp), an administrator (exclusion flag) | Delete app, All Guests group rule | Dual purpose: the UTC timestamp of when the guest was marked, **or** the sentinel `ExcludeFromLCM` that excludes the guest permanently. |

Details that matter in practice:

- **`extensionAttribute13` is read only here.** This solution never writes it. Empty, null, whitespace and unparseable values all mean "no expiry set" and never mark. Only a well formed `yyyy-MM-dd` prefix with an in range month and day is compared against today, so a malformed value can never cause a guest to be disabled.
- **`extensionAttribute14` is the same literal for all three mark reasons.** The Delete app gates on exact equality with `MarkedEligibleforRemoval`, so a reason specific value would break the handoff. The reason lives in the report, not in the attribute.
- **`extensionAttribute15` carries two meanings in one field.** Newly marked guests are disabled and therefore fall out of the All Guests group, which requires `accountEnabled = true`. Keep this field dedicated to this solution: if it holds anything other than `ExcludeFromLCM`, marking overwrites it with a timestamp.

`extensionAttribute14` and `extensionAttribute15` must be free for this solution's
use in your tenant. `extensionAttribute13` must be free or owned by VouchGate.

---

## 🤝 Works together with VouchGate

[**VouchGate**](https://github.com/daniel-fraubaum/VouchGate) handles the other end
of the same guest lifecycle. The two projects are independent, deploy separately,
and are useful on their own, but they are designed to pair:

| | VouchGate | This project (LCM) |
| --- | --- | --- |
| Concern | **Controlled entry** | **Controlled exit** |
| Question it answers | Who may become a guest, sponsored by whom, and until when? | Which guests have outlived their access, and what happens to them? |
| Writes | `extensionAttribute13` (approved access end date) | `extensionAttribute14`, `extensionAttribute15`, `accountEnabled` |
| Reads | its own approval state | `extensionAttribute13`, `signInActivity`, `createdDateTime` |

The join between them is a single field. VouchGate records **when an approved
access period ends** in `extensionAttribute13`; the Mark app reads it and, once
that date is in the past, marks the guest with `reasonCode: expiry`. Access that
was granted deliberately therefore expires deliberately, instead of waiting for
the inactivity threshold to catch up.

Two boundaries worth being explicit about:

- **VouchGate never sets the exclusion flag.** `extensionAttribute15 = "ExcludeFromLCM"` is an administrative decision, applied by a human out of band. Nothing in VouchGate writes it, so an approval flowing through VouchGate can never accidentally make a guest permanently immune to the lifecycle.
- **This project never writes `extensionAttribute13`.** It only reads it. An expired guest keeps its original expiry date in the report as `accessExpiredOn`, which stays auditable against whatever VouchGate recorded.

Running LCM without VouchGate is fine: leave `extensionAttribute13` unset and the
`expiry` reason simply never fires, leaving inactivity and never-signed-in.

---

## ✅ Prerequisites

> ### ⚠️ Reading `signInActivity` has two hard requirements
>
> The Mark Logic App decides who is inactive from the `signInActivity` property on
> the user object. Reading it requires **both** of the following - miss either one
> and Microsoft Graph simply omits the property, so no guest is ever identified as
> inactive:
>
> 1. The **`AuditLog.Read.All` application permission**, granted to each Logic App’s
>    managed identity.
> 2. A **Microsoft Entra ID P1 or P2 license** in the tenant.
>
> Sources: [List users - sign-in activity example](https://learn.microsoft.com/graph/api/user-list?view=graph-rest-1.0#examples) ·
> [How to detect and investigate inactive user accounts](https://learn.microsoft.com/entra/identity/monitoring-health/howto-manage-inactive-user-accounts)

- ☁️ Azure subscription with permissions to deploy Logic Apps (Contributor)
- 🧭 Entra ID tenant with guest users, licensed **Microsoft Entra ID P1 or P2**
- 🧱 Two free extension attributes (e.g., `extensionAttribute14`, `extensionAttribute15`)
- 🔐 Microsoft Graph API app roles on each Logic App’s System-assigned Managed Identity, separate per app - see [Permissions per managed identity](#-permissions-per-managed-identity). The deploy scripts assign them.
- 🛡️ **Privileged Role Administrator** or **Global Administrator** to grant those app roles
- 🆔 Ability to enable System-assigned Managed Identity
- 🧰 Azure CLI, plus `jq` if you use the Bash deploy script

📘 Full walkthrough, including the mandatory first run in report-only mode:
**[docs/deployment.md](docs/deployment.md)**

📋 Extension attributes: see [Extension Attribute Contract](#-extension-attribute-contract).

### 🔐 Permissions per managed identity

Each identity gets only what its own job needs:

| App role | Mark | Delete | Why |
| --- | :---: | :---: | --- |
| `AuditLog.Read.All` | ✅ | | Gates `signInActivity`; without it Graph omits the property |
| `GroupMember.Read.All` | ✅ | ✅ | Enumerate `/groups/{id}/members` |
| `User.ReadWrite.All` | ✅ | ✅ | Mark: `PATCH /users/{id}` for `accountEnabled` and `extensionAttribute14` / `15`. Delete: read the attributes and `DELETE /users/{id}` |

**Mark could technically delete.** A narrower split was tested against a live
tenant and does not work: `User.ReadUpdate.All` plus
`User.EnableDisableAccount.All` can set `accountEnabled` and ordinary profile
properties, but `PATCH` of `onPremisesExtensionAttributes` is rejected with
`403`. The only other permission that allows it, `Directory.ReadWrite.All`,
cannot delete users but can write almost anything else in the directory, and
Microsoft advises against directory permissions. So the Mark identity holds
`User.ReadWrite.All`, which also allows `DELETE /users`, and "Mark never
deletes" is a property of the workflow definition. Treat write access to the
Logic Apps (Logic App Contributor, Contributor, Owner on the resource group) as
equivalent to the right to delete guests.

What the split does buy: the Delete identity no longer holds `AuditLog.Read.All`.
Installations from v1 or an earlier v2 build carry roles beyond these lists; the
deploy scripts warn about them and remove them with
`./infra/deploy.sh --resource-group RG --skip-infra --prune-roles`.

Sources: [Update user - permissions](https://learn.microsoft.com/graph/api/user-update?view=graph-rest-1.0#permissions) ·
[Delete user - permissions](https://learn.microsoft.com/graph/api/user-delete?view=graph-rest-1.0#permissions) ·
[Directory.ReadWrite.All](https://learn.microsoft.com/graph/permissions-reference#directoryreadwriteall)

### 🚫 How exclusion actually works

There is **no exclusion parameter on the Logic Apps.** Exclusion is enforced entirely
by the *dynamic membership rule* of the guest source group:

```kusto
(user.userType -eq "Guest") and (user.extensionAttribute15 -ne "ExcludeFromLCM") and (user.accountEnabled -eq true)
```

A guest with `extensionAttribute15 = "ExcludeFromLCM"` is never a member of
`GRP_SEC_GuestUserLCM_AllGuests`, so the Mark workflow normally never enumerates
it. Changing the sentinel value means editing that membership rule; nothing in
`infra/` or `workflows/` reads it as a parameter.

**Second line of defence, in the workflow itself.** Because dynamic membership
re-evaluation is not instantaneous, the Mark workflow *also* checks
`extensionAttribute15` on every guest it evaluates and skips any whose value is
`ExcludeFromLCM` (compared case-insensitively) - never marking, never disabling,
regardless of how it ended up in the group. Skipped guests are listed in the
report's `excluded[]` section.

**The two uses of `extensionAttribute15` share one field. How each case resolves:**

| Situation | Outcome |
| --- | --- |
| Guest excluded *before* ever being marked | Safe. Not in the group → never evaluated → the flag survives. |
| Guest excluded *after* it was already marked | The mark timestamp is replaced by `"ExcludeFromLCM"`. The Delete workflow compares that value against a threshold date, and `"ExcludeFromLCM"` sorts after any ISO date, so the guest is **not** deleted. Exclusion wins - the safe direction. |
| Guest is excluded but still in the group (rule not yet re-evaluated, or membership cached) | **Safe since v2.0.0.** The in-workflow guard skips it and records it under `excluded[]`, so the exclusion flag is no longer overwritten by the mark timestamp. Before v2.0.0 this destroyed the exclusion permanently. |

⚠️ The guard protects the flag, not the field: if you use `extensionAttribute15`
for anything *other* than the exclusion sentinel, the Mark workflow will still
overwrite that value with a timestamp when it marks a guest. Keep the field
dedicated to this solution.

---

## 👥 Dynamic Group Setup

Create two dynamic security groups in Entra ID to scope and monitor the lifecycle:

1) All Guests
- 🏷️ Name: `GRP_SEC_GuestUserLCM_AllGuests`
- 🧠 Rule (dynamic membership):
```kusto
(user.userType -eq "Guest") and (user.extensionAttribute15 -ne "ExcludeFromLCM") and (user.accountEnabled -eq true)
```

2) Eligible For Removal
- 🏷️ Name: `GRP_SEC_GuestUserLCM_EligibleForRemoval`
- 🧠 Rule (dynamic membership):
```kusto
(user.extensionAttribute14 -eq "MarkedEligibleforRemoval") and (user.accountEnabled -eq false)
```

💡 Tip: Permanently exclude VIPs or critical guests by setting `extensionAttribute15 = "ExcludeFromLCM"`.

---

## 🚀 Deploy Quickstart

Both Logic Apps deploy together from `infra/`. The scripts create the resource
group, deploy the Bicep, and grant the Microsoft Graph app roles to both managed
identities. They are idempotent, so re-run them freely.

**Linux, macOS, Azure Cloud Shell**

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

**Windows PowerShell / pwsh**

```powershell
./infra/deploy.ps1 `
  -ResourceGroup rg-entraid-guest-lcm `
  -Location westeurope `
  -AllGuestsGroupId "<objectId of GRP_SEC_GuestUserLCM_AllGuests>" `
  -EligibleGroupId  "<objectId of GRP_SEC_GuestUserLCM_EligibleForRemoval>"
```

**Azure Portal, no local tooling**

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fdaniel-fraubaum%2FEntraID-Guest-User-LifeCycle-Management%2Fmain%2Finfra%2Fmain.json)

> ### ⚠️ The button is only step 1 of 2
>
> The template creates both Logic Apps and their managed identities, but it
> **cannot grant the Microsoft Graph app roles**. Those are Entra ID assignments,
> not Azure resources. Both workflows therefore arrive **Disabled** and stay
> useless until you run step 2, as Privileged Role Administrator or Global
> Administrator, for example in Azure Cloud Shell (Bash):
>
> ```bash
> git clone https://github.com/daniel-fraubaum/EntraID-Guest-User-LifeCycle-Management.git
> cd EntraID-Guest-User-LifeCycle-Management
> ./infra/deploy.sh --resource-group <your-resource-group> --skip-infra --enable
> ```
>
> Do not enable the workflows by hand before this. A run without roles caches a
> role-less token for up to ~24 hours.

<details>
<summary>🔐 Without cloning: grant the roles with plain Azure CLI</summary>

Paste into Azure Cloud Shell (Bash). Adjust `RG` and the two workflow names if you
changed them in the template. Idempotent: roles that already exist are skipped.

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

</details>

The button deploys [`infra/main.json`](infra/main.json) (or paste that file into
*Deploy a custom template → Build your own template in the editor*). Fill in the
two group object IDs. A template cannot grant Graph app roles, so the workflows
arrive **Disabled** (`workflowState` defaults to `Disabled`): enabled before the
roles exist, their first run would cache a managed identity token without roles
for up to ~24 hours. Then assign the roles and enable both, for example from
Azure Cloud Shell:

```bash
./infra/deploy.sh --resource-group rg-entraid-guest-lcm --skip-infra --enable
```

Useful partial runs:

| Goal | Command |
| --- | --- |
| Re-assign Graph roles only | `./infra/deploy.sh --resource-group RG --skip-infra` |
| Remove roles beyond the per-identity lists | `./infra/deploy.sh --resource-group RG --skip-infra --prune-roles` |
| Infrastructure only, roles later | `./infra/deploy.sh --resource-group RG ... --skip-permissions`, then `--skip-infra --enable` |
| Go live with one app only | `./infra/deploy.sh --resource-group RG --skip-infra --report-only false --workflow mark` |
| Flip the dry-run switch on both | `./infra/deploy.sh --resource-group RG --skip-infra --report-only false` |

On a **fresh install** the scripts deploy both workflows Disabled, assign the
Graph app roles, wait two minutes and only then enable them. A Recurrence trigger
fires once the moment a workflow is first enabled (or created Enabled); if that run happens
before the roles exist, the managed identity caches a token without them for up
to ~24 hours and every run fails with `403`. Enabling therefore starts one
report-only run of each app right away, which is expected.

On a **redeploy** without `--report-only`, the scripts keep the `ReportOnly` value
each workflow has now, so updating a live Mark app does not quietly switch it
back to report-only. The script prints the values it keeps. Pass `--report-only`
to set both explicitly, or use `--skip-infra --report-only ... --workflow ...`
for one app. Upgrading from v1 is the exception: v1 workflows always start in
report-only mode.

Change `ReportOnly` with the script, not in the Logic App designer. The
designer's **Parameters** pane edits the definition's default value, which the
deployed value (the `parameters` block after the definition in code view)
overrides.

The two minutes cover directory replication, not Azure's managed identity token
cache, which Microsoft documents at around 24 hours. A run shortly after the roles
were assigned can therefore still get `403 Authorization_RequestDenied` for some
or all guests, typically under `phase: read-guest-attributes` in `errors[]`. That
run is marked **Failed** (see [Error handling](#-error-handling-a-run-that-did-not-fully-work-fails)).
Wait, then run again in report-only mode until `errors[]` is empty.

📘 Full walkthrough: **[docs/deployment.md](docs/deployment.md)**

---

## 🧪 Start with ReportOnly, always

**Both Logic Apps ship with `ReportOnly = true` and you should leave it that way
for the first runs.** Deleting a guest is irreversible once the Entra ID deleted
users retention window passes, and a misjudged threshold or an unexpected
`extensionAttribute13` backfill can select far more guests than you expect.

In report-only mode both apps evaluate every guest and report exactly what they
*would* do, without touching a single account.

1. **Deploy.** `ReportOnly = true` is the default, so nothing else is needed.
2. **Trigger a run by hand** rather than waiting for Sunday:

   ```bash
   SUBSCRIPTION_ID=$(az account show --query id -o tsv)
   az rest --method POST --url \
     "https://management.azure.com/subscriptions/${SUBSCRIPTION_ID}/resourceGroups/rg-entraid-guest-lcm/providers/Microsoft.Logic/workflows/Logic-EntraIDGuestLCM-MarkGuestsEligibleforRemoval/triggers/Recurrence/run?api-version=2016-06-01"
   ```

3. **Read the report.** Portal, Logic App, Run history, newest run, then the
   `Generate_JSON_Report` action (Mark) or `Generate_Final_Report` (Delete). Check:
   - `reportMetadata.mode` is `Report Only`, proving nothing changed
   - `reportMetadata.totalMembersFound` is not zero, which would mean the group is empty or unreadable
   - the mix of `affectedUsers[].reasonCode` values looks plausible for your tenant
   - the run itself shows **Succeeded**; a Failed run lists the reasons in `reportMetadata.failureReasons`
   - `summary.warnings`, `throttledUnprocessed[]` and `errors[]` are empty
   - spot check a handful of UPNs by hand against the Entra ID sign-in logs
4. **Repeat for the Delete app**, whose report should list only guests that the
   Mark app tagged at least `DeletionThresholdDays` ago.
5. **Go live**, one app at a time. Mark first:

   ```bash
   ./infra/deploy.sh --resource-group rg-entraid-guest-lcm --skip-infra --report-only false --workflow mark
   ```

   Leave the Delete app in report-only for a full extra cycle, then:

   ```bash
   ./infra/deploy.sh --resource-group rg-entraid-guest-lcm --skip-infra --report-only false --workflow delete
   ```

---

## ⚙️ Parameters

Set on `infra/main.bicep`; each is passed through to the matching Logic App
parameter. Defaults are safe: report-only, weekly, conservative thresholds.

| Bicep parameter | Logic App parameter | Default | Applies to | Meaning |
| --- | --- | --- | --- | --- |
| `allGuestsGroupId` | `guestSourceGroupId` | *required* | Mark | Object ID of `GRP_SEC_GuestUserLCM_AllGuests` |
| `eligibleForRemovalGroupId` | `guestSourceGroupId` | *required* | Delete | Object ID of `GRP_SEC_GuestUserLCM_EligibleForRemoval` |
| `inactivityThresholdDays` | `InactivityThresholdDays` | `180` | Mark | Days since last sign-in before a guest is marked |
| `newAccountGraceDays` | `NewAccountGraceDays` | `30` | Mark | Minimum account age before a never-signed-in guest may be marked |
| `deletionThresholdDays` | `DeletionThresholdDays` | `30` | Delete | Days after marking before deletion |
| `reportOnly` | `ReportOnly` | `true` | Both | Dry run. Nothing is disabled or deleted while true |
| `markReportOnly` / `deleteReportOnly` | `ReportOnly` | empty | Mark / Delete | Optional per-workflow override (`true` / `false`), empty means `reportOnly`. The deploy scripts set these on a redeploy so each workflow keeps its current value |
| `batchSize` | `BatchSize` | `20` | Both | Users per Microsoft Graph `$batch` request, 1-100 |
| `location` | n/a | resource group location | Both | Azure region |
| `markWorkflowName` | n/a | `Logic-EntraIDGuestLCM-MarkGuestsEligibleforRemoval` | Mark | Logic App resource name |
| `deleteWorkflowName` | n/a | `Logic-EntraIDGuestLCM-DeleteGuestUsersAfterGracePeriod` | Delete | Logic App resource name |
| `workflowState` | n/a | `Disabled` | Both | Whether the weekly schedule is armed. Disabled by default so a portal deployment cannot run before the Graph roles exist. The deploy scripts set it: `Disabled` then enable on a fresh install, the current state on a redeploy |
| `tags` | n/a | `{}` | Both | Tags applied to both Logic Apps |

Two notes on semantics:

- **`newAccountGraceDays` is an additional guard, not a replacement.** A
  never-signed-in guest must be older than `inactivityThresholdDays` **and** older
  than `newAccountGraceDays`. With the defaults the 180 day threshold binds, so
  behaviour matches v1. The grace period only becomes the binding constraint when
  it is the larger of the two, which is exactly the case it exists for: guests
  invited by email may legitimately have no sign-in for weeks before first
  redemption. If you lower `inactivityThresholdDays` to, say, 14 days, raise
  `newAccountGraceDays` to keep fresh invitations safe.
- **There is no exclusion parameter.** Exclusion is enforced by the dynamic group
  membership rule plus an in-workflow guard, not by configuration. See
  [How exclusion actually works](#-how-exclusion-actually-works).

---

## ⚙️ Logic App 1 - Mark Guests Eligible for Removal

Find inactive guest users and mark them for removal.

- ⏱️ Suggested schedule: Weekly, Sunday 01:00 UTC
- 🔎 Evaluation:
  - Check all members of `GRP_SEC_GuestUserLCM_AllGuests`
  - Fetch sign-in activity and extension attributes via Microsoft Graph
  - Mark user on the first matching condition:

| `reasonCode` | `reason` | Condition |
| --- | --- | --- |
| `inactivity` | Inactive - Last sign-in before threshold | Has sign-in activity, and last successful sign-in (interactive or non-interactive) older than `InactivityThresholdDays` |
| `never-signed-in` | Never logged in | No sign-in activity, `createdDateTime` present, and older than **both** `InactivityThresholdDays` **and** `NewAccountGraceDays` |
| `expiry` | Approved access period expired | `extensionAttribute13` parses as `yyyy-MM-dd` and is before today |

- 🏷️ Actions (identical for all three reasons):
  - `extensionAttribute14 = "MarkedEligibleforRemoval"`
  - `extensionAttribute15 = <current UTC datetime>`
  - Disable account when `ReportOnly = false`
- 📤 Output: JSON report - see [Reports](#-reports)

Parameters
- `guestSourceGroupId`: Object ID of `GRP_SEC_GuestUserLCM_AllGuests`
- `InactivityThresholdDays`: Days since last sign-in (default: `180`)
- `NewAccountGraceDays`: Minimum account age before a never-signed-in guest may be marked (default: `30`)
- `ReportOnly`: `true` (only report) or `false` (disable + mark)
- `BatchSize`: Users per run (default: `20`)

ℹ️ **`NewAccountGraceDays` is an additional guard, not a replacement.** A
never-signed-in guest must be older than both thresholds, so with the defaults
(`180` / `30`) the 180-day threshold is the binding one and behaviour is unchanged.
The grace period only starts to matter when you lower `InactivityThresholdDays`
below it - which is exactly the case it exists to protect, since guests invited by
email may legitimately have no sign-in for weeks before first redemption.

ℹ️ **Expiry marking treats anything unparseable as “no expiry set.”** Null, empty,
whitespace, `01/02/2026`, `2026-13-01`, `not-a-date` and truncated values are all
ignored rather than marked. Only a well-formed `yyyy-MM-dd` prefix with an
in-range month and day is compared against today, so a malformed value can never
cause a guest to be disabled.

Deployment - both Logic Apps are deployed together from `infra/`:
```bash
./infra/deploy.sh --resource-group rg-entraid-guest-lcm \
  --all-guests-group-id <guid> --eligible-group-id <guid>
```
This creates the resource group, deploys `infra/main.bicep` (both workflows with
system-assigned managed identities), and grants the Graph app roles to both.
`ReportOnly` defaults to `true`. See **[docs/deployment.md](docs/deployment.md)**
for the PowerShell equivalent, partial runs, and how to go live.

🧪 Test & Verify
- ▶️ Manually run the Logic App once
- 👀 Check:
  - `GRP_SEC_GuestUserLCM_AllGuests` contains active guests to evaluate
  - `GRP_SEC_GuestUserLCM_EligibleForRemoval` starts filling with disabled, marked users
  - The `Generate_JSON_Report` action holds the report - see [Reports](#-reports)

---

## 🧹 Logic App 2 - Delete Guests After Grace Period

Delete previously marked guest users after a grace period.

- ⏱️ Suggested schedule: Weekly, Sunday 03:00 UTC
- 🔎 Evaluation:
  - Check all members of `GRP_SEC_GuestUserLCM_EligibleForRemoval`
  - Read user attributes via Microsoft Graph
  - Delete user if:
    - `extensionAttribute14 = "MarkedEligibleforRemoval"`
    - `extensionAttribute15` older than `DeletionThresholdDays`
    - `accountEnabled = false`
- 🗑️ Action:
  - Delete user when `ReportOnly = false`
- 📤 Output:
  - JSON report with:
    - `totalEvaluated`
    - `totalDeleted`
    - `totalFailed`
    - `details[]` (UPN, objectId, reason)

Parameters
- `guestSourceGroupId`: Object ID of `GRP_SEC_GuestUserLCM_EligibleForRemoval`
- `DeletionThresholdDays`: Days since marking before deletion (default: `30`)
- `ReportOnly`: `true` (only report) or `false` (delete users)
- `BatchSize`: Users per run (default: `20`)

Deployment - deployed by the same `infra/deploy.sh` run as Logic App 1; no
separate steps. See **[docs/deployment.md](docs/deployment.md)**.

🧪 Test & Verify
- ▶️ Manually run the Logic App once
- 👀 Check:
  - `GRP_SEC_GuestUserLCM_EligibleForRemoval` shrinks as users are deleted
  - Entra ID → Users → Deleted users shows newly deleted accounts
  - The `Generate_Final_Report` action holds the report - see [Reports](#-reports)

---

## 🚨 Error handling: a run that did not fully work fails

Nobody reads the run history of a Logic App that reports green, so both workflows
are built to fail loudly. A run ends as **Failed** whenever any guest could not be
fully evaluated or acted on, not only when a request breaks the workflow:

| Condition | Mark | Delete |
| --- | :---: | :---: |
| Reading the source group failed or paging did not finish | ✅ | ✅ |
| Fewer guests were evaluated than the group has members (any cause, including a whole `$batch` request failing) | ✅ | ✅ |
| Any entry in `errors[]` (for example `403`, `404`) | ✅ | ✅ |
| Any entry in `throttledUnprocessed[]` | ✅ | ✅ |
| `$batch` call itself rate limited or failed | ✅ | ✅ |
| Live mode: fewer disables / deletes succeeded than were due | ✅ | ✅ |
| Any entry in `failedDeletes` | | ✅ |
| One of the core actions ended Failed or TimedOut, or the report could not be written | ✅ | ✅ |

The report is always written first, so a failed run still carries the full JSON
report. The run error (`LifecycleRunFailed`) lists every reason, and so does
`reportMetadata.failureReasons`; `reportMetadata.finalStatus` is `Failed` and
`summary.runFailed` is `true`. When a hard error stops processing early (a failed
group read, a failed or rate-limited `$batch` call), the remaining guests are not
touched in that run.

A failed run is safe to repeat: the next run re-evaluates every guest. To get
notified, put an Azure Monitor alert on the metric **Runs Failed** of both Logic
Apps.

---

## 📊 Reports

Each Logic App emits a JSON object in its run output for easy auditing. Read it in
the Portal under **Run history → the run → `Generate_JSON_Report`** (Mark) or
**`Generate_Final_Report`** (Delete). See
[docs/deployment.md](docs/deployment.md#2-read-the-report) for the CLI route.

### Mark app - `Generate_JSON_Report`

Every entry in `affectedUsers[]` carries a machine-readable `reasonCode`
(`inactivity` | `never-signed-in` | `expiry`) alongside the human-readable
`reason`, so a `ReportOnly` run distinguishes *why* each guest was selected.
The remaining fields vary by reason - each carries the dates relevant to its own
condition.

```json
{
  "reportMetadata": {
    "runId": "08585xxxxxxxxxxxxxxx",
    "runDate": "2026-07-30 01:00:04",
    "runDateISO": "2026-07-30T01:00:04.7654321Z",
    "mode": "Report Only",
    "thresholdDays": 180,
    "thresholdDate": "2026-01-31T01:00:04Z",
    "newAccountGraceDays": 30,
    "newAccountGraceDate": "2026-06-30T01:00:04Z",
    "batchSize": 20,
    "totalMembersFound": 120,
    "usersAffected": 18,
    "successfulDisables": 0,
    "throttledUnprocessedCount": 2,
    "itemErrorCount": 1,
    "excludedCount": 3,
    "guestSourceGroupId": "11111111-1111-1111-1111-111111111111",
    "finalStatus": "Failed",
    "failureReasons": [
      "Only 118 of 120 group members could be evaluated.",
      "1 request(s) failed with a non-retryable error. See errors.",
      "2 request(s) were still throttled after 5 attempts. See throttledUnprocessed."
    ]
  },
  "summary": {
    "totalAffectedUsers": 18,
    "accountsDisabled": 0,
    "reportOnlyMode": true,
    "throttledUnprocessedCount": 2,
    "errorCount": 1,
    "excludedCount": 3,
    "warnings": [
      "2 request(s) were still throttled after 5 attempts and were NOT processed this run. See throttledUnprocessed.",
      "1 request(s) failed with a non-retryable error. See errors."
    ],
    "message": "18 users marked for removal",
    "runFailed": true
  },
  "affectedUsers": [
    {
      "userId": "22222222-2222-2222-2222-222222222222",
      "displayName": "Guest One",
      "userPrincipalName": "guest1_contoso.com#EXT#@tenant.onmicrosoft.com",
      "mail": "guest1@contoso.com",
      "lastSignIn": "2025-06-01T09:12:33Z",
      "daysSinceLastSignIn": 424,
      "reason": "Inactive - Last sign-in before threshold",
      "reasonCode": "inactivity",
      "actionTaken": "REPORT ONLY",
      "timestamp": "2026-07-30T01:00:11Z"
    },
    {
      "userId": "33333333-3333-3333-3333-333333333333",
      "displayName": "Guest Two",
      "userPrincipalName": "guest2_contoso.com#EXT#@tenant.onmicrosoft.com",
      "mail": "guest2@contoso.com",
      "createdDateTime": "2025-02-10T08:00:00Z",
      "daysSinceCreation": 535,
      "reason": "Never logged in",
      "reasonCode": "never-signed-in",
      "actionTaken": "REPORT ONLY",
      "timestamp": "2026-07-30T01:00:11Z"
    },
    {
      "userId": "44444444-4444-4444-4444-444444444444",
      "displayName": "Guest Three",
      "userPrincipalName": "guest3_contoso.com#EXT#@tenant.onmicrosoft.com",
      "mail": "guest3@contoso.com",
      "accessExpiredOn": "2026-05-31",
      "daysSinceExpiry": 60,
      "reason": "Approved access period expired",
      "reasonCode": "expiry",
      "actionTaken": "REPORT ONLY",
      "timestamp": "2026-07-30T01:00:11Z"
    }
  ],
  "throttledUnprocessed": [
    {
      "requestId": "66666666-6666-6666-6666-666666666666",
      "phase": "read-guest-attributes",
      "attempts": 5,
      "reason": "Still throttled or unavailable after the final retry attempt"
    },
    {
      "requestId": "disable-77777777-7777-7777-7777-777777777777",
      "phase": "disable-guest",
      "attempts": 5,
      "reason": "Still throttled or unavailable after the final retry attempt"
    }
  ],
  "errors": [
    {
      "requestId": "88888888-8888-8888-8888-888888888888",
      "status": 404,
      "errorCode": "Request_ResourceNotFound",
      "errorMessage": "Resource '8888...' does not exist or one of its queried reference-property objects are not present.",
      "phase": "read-guest-attributes",
      "attempt": 1
    }
  ],
  "excluded": [
    {
      "userId": "99999999-9999-9999-9999-999999999999",
      "displayName": "VIP Guest",
      "userPrincipalName": "vip_partner.com#EXT#@tenant.onmicrosoft.com",
      "reason": "extensionAttribute15 is set to ExcludeFromLCM",
      "timestamp": "2026-07-30T01:00:08Z"
    }
  ],
  "configuration": {
    "audience": "https://graph.microsoft.com",
    "reportOnly": true,
    "threshold": 180,
    "newAccountGraceDays": 30,
    "batchSize": 20
  }
}
```

The three new sections are always present, empty when nothing applies:

| Section | Meaning | Action needed |
| --- | --- | --- |
| `throttledUnprocessed[]` | Requests that were still `429`/`5xx` after the final retry attempt. **These guests were not evaluated or not disabled this run.** The run is marked Failed. | Usually none beyond a look - the next scheduled run picks them up. A persistently large count means `BatchSize` is too high for your tenant's throttling limits. |
| `errors[]` | Per-item `4xx` other than `429`: permanent failures, not retried. `403` means a missing Graph app role, or a managed identity token from before the roles were assigned; `404` usually means the guest was deleted between enumeration and evaluation. The run is marked Failed. | Investigate `403`s. `404`s are typically benign. |
| `excluded[]` | Guests skipped because `extensionAttribute15` is `ExcludeFromLCM`. Never marked, never disabled. | None - this is the guard working. |

`requestId` is the batch request id: the bare user object id for the read phase,
and `disable-<userId>` for the disable phase. `phase` disambiguates
(`read-guest-attributes` or `disable-guest`).

Per-reason fields in `affectedUsers[]`:

| `reasonCode` | Extra fields |
| --- | --- |
| `inactivity` | `lastSignIn`, `daysSinceLastSignIn` |
| `never-signed-in` | `createdDateTime`, `daysSinceCreation` |
| `expiry` | `accessExpiredOn` (the raw `extensionAttribute13` value), `daysSinceExpiry` |

Common to all: `userId`, `displayName`, `userPrincipalName`, `mail`, `reason`,
`reasonCode`, `actionTaken`, `timestamp`.

`actionTaken` is the outcome for that guest, reconciled with `errors[]` and
`throttledUnprocessed[]` before the report is written:

| `actionTaken` | Meaning |
| --- | --- |
| `REPORT ONLY` | `ReportOnly = true`; nothing was changed |
| `DISABLED` | Disabled and tagged |
| `DISABLE FAILED` | The `PATCH` failed with a non-retryable error; details in `errors[]` (a `403` means a missing Graph app role) |
| `DISABLE THROTTLED` | Still throttled after 5 attempts; not disabled this run, see `throttledUnprocessed[]` |

### Delete app - `Generate_Final_Report`

The Delete app reports on the guests it evaluated for deletion. It does not
distinguish mark reasons - by the time a guest reaches it, all three reasons look
identical (`extensionAttribute14 = "MarkedEligibleforRemoval"`).

```json
{
  "reportMetadata": {
    "runId": "08585xxxxxxxxxxxxxxx",
    "runDate": "2026-07-30 03:00:02",
    "runDateISO": "2026-07-30T03:00:02.1234567Z",
    "mode": "Report Only",
    "deletionThresholdDays": 30,
    "deletionThresholdDate": "2026-06-30T03:00:02Z",
    "batchSize": 20,
    "totalProcessedUsers": 42,
    "usersDeleted": 12,
    "successfulDeletes": 0,
    "throttledUnprocessedCount": 0,
    "itemErrorCount": 0,
    "guestSourceGroupId": "55555555-5555-5555-5555-555555555555",
    "failedDeletes": [],
    "totalMembersFound": 42,
    "finalStatus": "Success",
    "failureReasons": []
  },
  "summary": {
    "totalMarkedUsersFound": 12,
    "accountsDeleted": 0,
    "reportOnlyMode": true,
    "failedDeletesCount": 0,
    "throttledUnprocessedCount": 0,
    "errorCount": 0,
    "warnings": [],
    "message": "12 users processed for deletion",
    "runFailed": false
  },
  "deletedUsers": [
    {
      "userId": "22222222-2222-2222-2222-222222222222",
      "displayName": "Guest One",
      "userPrincipalName": "guest1_contoso.com#EXT#@tenant.onmicrosoft.com",
      "mail": "guest1@contoso.com",
      "markedDate": "2026-05-15T01:00:11Z",
      "daysSinceMarked": 76,
      "actionTaken": "REPORT ONLY",
      "timestamp": "2026-07-30T03:00:09Z"
    }
  ],
  "failedDeletes": [],
  "throttledUnprocessed": [],
  "errors": [],
  "configuration": {
    "audience": "https://graph.microsoft.com",
    "reportOnly": true,
    "deletionThresholdDays": 30,
    "batchSize": 20,
    "guestSourceGroupId": "55555555-5555-5555-5555-555555555555"
  }
}
```

`throttledUnprocessed[]` and `errors[]` carry the same shape as in the Mark
report, with `phase` values `read-guest-attributes` and `delete-guest`.
`deletedUsers[].actionTaken` is `REPORT ONLY`, `DELETED`, `DELETE FAILED` (see
`errors[]`) or `DELETE THROTTLED` (see `throttledUnprocessed[]`). Note that
`failedDeletes[]` predates the throttling fix and is now effectively unreachable:
per-item `4xx`/`5xx` are routed to `errors[]` and `throttledUnprocessed[]` before
the delete counter sees them.

---

## 🚦 Throttling and Retries

Microsoft Graph JSON batching returns **`200` for the batch as a whole** while
each response *inside* it carries its own status code. A `429` on an individual
item therefore does not surface as a failed HTTP call - which is how throttled
guests used to be dropped without a trace
([#2](https://github.com/daniel-fraubaum/EntraID-Guest-User-LifeCycle-Management/issues/2)).

Every `$batch` call is now wrapped in a retry loop:

| Per-item status | Treatment |
| --- | --- |
| `2xx` / `3xx` | Success - processed as normal |
| `429` | Retried, honouring `Retry-After` |
| `5xx` | Retried on the same path as `429` |
| `4xx` except `429` | **Not** retried - recorded in `errors[]` |

- Only the affected items are resent; successful items are never re-sent.
- The wait is the **highest** `Retry-After` among the throttled items, falling back to **30 s** when the header is absent and capped at **300 s** so one pathological value cannot exhaust the loop timeout.
- Up to **5 attempts**. Whatever is still failing afterwards lands in `throttledUnprocessed[]` with a warning in `summary.warnings` - **the run does not fail**, so the remaining work is visible and the next scheduled run retries it.

💡 A consistently non-empty `throttledUnprocessed[]` means `BatchSize` is too
aggressive for your tenant. Lower it and redeploy.

---

## ⏱️ Scheduling Guidance

- ⛓️ Stagger runs to allow propagation:
  - Mark app: Sunday 01:00 UTC
  - Delete app: Sunday 03:00 UTC
- 🌍 The Recurrence triggers set no `timeZone`, so the times are UTC.
- 🕒 Adjust to your maintenance windows and dynamic group evaluation delays.

---

## 🛡️ Safety Tips

- 🧪 Start with `ReportOnly = true` for both Logic Apps to validate logic and outputs.
- 🙅 Exclude VIP/service-linked guests by setting `extensionAttribute15 = "ExcludeFromLCM"`, then **confirm they have left the “All Guests” group** before the next Mark run - see [How exclusion actually works](#-how-exclusion-actually-works).
- 📅 Check `affectedUsers[].reasonCode` in the first report: a spike in `expiry` usually means `extensionAttribute13` was backfilled with old dates.
- 📉 Watch for Graph API throttling; tune `BatchSize` as needed.
- 📝 Consider exporting reports to Storage/Log Analytics for auditing.

---

## 🧰 Troubleshooting

- ❓ No users are marked:
  - Verify dynamic group membership and `accountEnabled = true`
  - Ensure Graph permissions are granted and admin-consented for the Managed Identity
  - Confirm sign-in activity data exists and `Threshold` is reasonable
- 🗂️ Users not deleted:
  - Check `extensionAttribute14/15` values on the user
  - Validate `DeletionThresholdDays` logic (compare with `extensionAttribute15` timestamp)
  - Ensure `accountEnabled = false`
- 🔑 Permission errors:
  - Re-assign the Graph app roles: `./infra/deploy.sh --resource-group <rg> --skip-infra`
  - Verify Graph App Role assignments are “Granted” on **both** managed identities
  - `403` although the roles are assigned: the managed identity is using a cached token from before the assignment. Those are kept for up to ~24 hours and cannot be refreshed. Wait, or delete the two workflows and redeploy, which creates new identities in the right order
  - Only **some** guests fail with `403 Authorization_RequestDenied` right after deployment: the same cache, with tokens issued before and after the assignment in use side by side. Wait and run again in report-only mode
  - Confirm the tenant has a Microsoft Entra ID P1/P2 license - without it `signInActivity` is never returned

📘 Full troubleshooting table: **[docs/deployment.md](docs/deployment.md#troubleshooting)**

---

## 🔒 Security & Compliance

- 🗑️ Deleting users is irreversible after the Deleted Users retention period - validate with `ReportOnly` first.
- 📜 Review your organization’s data retention and guest user policies before enabling deletion.
- 🔏 Restrict who can modify the Logic Apps and their Managed Identities.

---

## ⬆️ Upgrading from v1

Already running the v1 Logic Apps? Read
**[docs/migration-v1-to-v2.md](docs/migration-v1-to-v2.md)** before redeploying.

Short version:

- Redeploying with `infra/deploy.sh` **updates your existing Logic Apps in place.** The managed identity object IDs are preserved, so the Graph app roles you already granted stay valid, and run history is kept.
- Everything previously hardcoded in the workflow JSON is now a deployment parameter. The one rename is `Threshold` to `InactivityThresholdDays`.
- `ReportOnly` is reset to `true` when you redeploy over **v1** workflows, unless you pass `--report-only false`. That is deliberate: validate the new marking conditions before letting them act. (Redeploys over v2 workflows keep their current value.)
- The Graph app roles are now listed per identity. Your existing identities keep the extra v1 roles (`User.EnableDisableAccount.All` on Mark, `User.DeleteRestore.All` on Delete) until you run `./infra/deploy.sh --resource-group RG --skip-infra --prune-roles`.
- ⚠️ **v1 misclassified every successful disable as an error.** Graph returns `204` for `PATCH /users/{id}` and v1 checked for `200`, so v1 runs with `ReportOnly = false` reported `accountsDisabled: 0`, terminated as Failed with an empty error message, produced no report, and stopped after the first batch. **Accounts were still disabled correctly** - only the classification was wrong. Details and what to do about your v1 history are in the migration note.
- ⚠️ **Because v1 stopped after the first batch, you probably have a backlog.** The first v2 run processes **the entire backlog in one execution**, so the totals will likely be many times your familiar weekly numbers. That is the v1 bug being corrected, not a v2 error. Run with `ReportOnly = true`, review the totals, and only then enable enforcement. Adjusting `DeletionThresholdDays` is **not** the lever; reviewing the report is.

---

## 🤝 Contributing

Issues and PRs are welcome. Please describe your environment, steps to reproduce, and include relevant run outputs when filing an issue.

⚠️ **Before changing a workflow definition:** both workflows sit at the Logic Apps
**nesting depth limit of 8**, with no headroom on the per-user evaluation path. New
conditions must be merged into an existing condition's `expression` or added as a
sibling action, never wrapped in another nested `If`, which would produce depth 9
and be rejected at deployment time. Validate with:

```bash
python3 scripts/validate-workflows.py
```

See **[CONTRIBUTING.md](CONTRIBUTING.md#-both-workflows-sit-at-the-nesting-depth-limit)**
for the worked example and the full list of rules the validator enforces.

---

## ⚠️ Disclaimer

Use at your own risk. Test thoroughly in a non-production tenant before rolling out to production.
