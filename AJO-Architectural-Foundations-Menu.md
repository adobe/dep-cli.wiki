# AJO Architectural Foundations Menu

```text
AJO Arch Foundations Menu
  1) Create profile base
  2) Load profile data
  3) Check profile health
  4) Create relational base
  5) Load relational data
  6) Deploy relational base & data
  c) Clean sandbox
  b) Go back to "Main Menu"
```

| # | Option | Description | Dependencies |
| --- | --- | --- | --- |
| 1 | Create profile base | Deploys identity namespaces, XDM field groups, schemas, datasets, HTTP API connections and dataflows, merge policies, and audiences | — |
| 2 | Load profile data | Creates HTTP API connections and dataflows, then streams Depeche Mode, Stranger Things, and Decisioning profile data | `Create profile base` must have completed; wait at least 60 minutes before running |
| 3 | Check profile health | Validates that all profile data is present in the Profile store using per-identity lookups and dataset diagnostics | `Load profile data` must have completed; wait at least 15 minutes before running |
| 4 | Create relational base | Creates the customerID identity namespace, relational XDM schemas, primary key / foreign key / version descriptors, and datasets enabled for AJO orchestrated campaigns | — |
| 5 | Load relational data | Activates relational datasets, uploads 11 CSV files to the Data Landing Zone (DLZ), and creates 11 dataflows using a one-time run | `Create relational base` must have completed; wait at least 15 minutes before running |
| 6 | Deploy relational base & data | End-to-end relational deploy combining Steps 4 and 5 in a single ~20-minute operation with the 15-minute propagation wait handled automatically | — |

> **Shortcut:** Step 6 combines Steps 4 and 5 into a single ~20-minute operation. Use it instead of running Steps 4 and 5 separately.

---

## End-to-End Deployment Timeline

The profile track (Steps 1→2→3) sets the critical path at approximately **2 hours 33 minutes**. The relational track (Steps 4→5 or Step 6) requires a 2-hour sandbox wait and completes around the 2h 20min mark. Steps 1 and 4 can be started in parallel.

**Profile track:**

| Phase | Duration |
| --- | --- |
| Sandbox ready wait (minimum) | ~60 min |
| Step 1: Create profile base | ~5 min |
| Propagation wait | 60 min |
| Step 2: Load profile data | ~10 min |
| Propagation wait | 15 min |
| Step 3: Check profile health | ~1–3 min |

**Relational track:**

| Phase | Duration |
| --- | --- |
| Sandbox ready wait (minimum) | ~120 min |
| Steps 4+5 (or Step 6) | ~20 min |

> All wait times are minimums.

---

## Prerequisites

### Environment File

Beyond the standard DEP CLI setup, the AJO Arch Foundations menu requires additional API scopes:

| Field | Description |
| --- | --- |
| `SCOPES` | Must include both Experience Platform API **and** Adobe Journey Optimizer APIs *(e.g., cjm.suppression_service.client.delete, cjm.suppression_service.client.all, openid, session, AdobeID, read_organizations, additional_info.projectedProductContext)* |

See the [README](https://github.com/OneAdobe/dep-cli#environment-setup) for the full environment file setup instructions.

---

## Step 1: Create Profile Base

> **Before running this step**, ensure the sandbox has been in a "Ready" state for at least 60 minutes.

Takes approximately **5 minutes**. Creates:

- **Identity namespaces:** customerID, planID, productID
- **Standard XDM:** Field groups, identity/relationship/reference/friendly name descriptors, schemas (enabled for profile)
- **Catalog:** Standard XDM datasets (enabled for profile)
- **Flow Service:** HTTP API Account and Dataflows
- **Profile Service:** Merge Policies, Audiences, Daily Segment Job

> **After this step completes, wait at least 60 minutes before running Step 2.** The CLI will prompt you to confirm this wait before Step 2 starts.

---

## Step 2: Load Profile Data

> Wait at least **60 minutes** after completing Step 1 before running this step. The CLI will prompt you to confirm before proceeding.

Takes approximately **10 minutes**. Creates a fresh HTTP API base connection and dataflows, waits for flow initialization, then streams:

- **Depeche Mode** (single profile) — traits and experience events
- **Stranger Things** profiles — traits only
- **Decisioning** profiles — traits only

> This step is **idempotent** — re-running it will overwrite existing trait records and skip duplicate events.

**Common Errors:** If an error occurs you can re-execute the step. It will restream trait data and skip duplicate events.

---

## Step 3: Check Profile Health

> Wait at least **15 minutes** after completing Step 2 before running this step.

Nothing is created. The health check runs per-identity profile lookups and dataset diagnostics against the Profile store, returning a PASS or FAIL result for each identity.

### Common Errors

| Error | Description | Corrective Action |
| --- | --- | --- |
| `✗ Profile health check failed` / `events: FAIL` | Some profile fragments have not finished propagating or were not loaded successfully. | **Option 1:** Wait another 15 minutes and re-run Check profile health. **Option 2:** Re-run Load profile data, wait 15 minutes, then re-run Check profile health. |

---

## Step 4: Create Relational Base

> **Before running this step**, ensure the sandbox has Orchestrated Campaigns available. After a sandbox reaches "Ready" state, wait up to **2 hours** before starting relational deployment.

Takes approximately **2 minutes** (includes a 60-second propagation wait for schema indexing). Creates:

- **Identity namespaces:** customerID
- **Relational XDM:** Schemas, descriptors (primary keys, foreign keys, version)
- **Catalog:** Relational XDM datasets (enabled for orchestrated campaigns)

---

## Step 5: Load Relational Data

> Wait at least **15 minutes** after completing Step 4 before running this step.

Takes approximately **10 minutes**. Performs the following:

- Gets DLZ credentials and uploads 11 CSV files to Azure Blob Storage
- Looks up 11 datasets from AEP Catalog
- Clears any existing dataflows for those datasets
- Creates 11 source connections, 11 target connections, 11 mapping sets, and 11 dataflows (one-time execution)

**Common Errors:** Each API call retries up to 3 times. If all retries fail, cleanup deletes all created source connections, target connections, and dataflows so you can re-attempt. Note: mapping sets cannot be deleted via API and may remain, but this does not affect re-deployment.

---

## Step 6: Deploy Relational Base & Data

> **Before running this step**, ensure the sandbox has been in a "Ready" state for at least **2 hours**. The CLI will prompt you to confirm, then ask: `"This process takes ~20 minutes to complete. Continue?"`

Combines Steps 4 and 5 into a single end-to-end operation with the required 15-minute propagation wait handled automatically.

Takes approximately **20 minutes** and runs in two phases:

**Phase 1 — Schema Deployment (~3 min)**
- Identity namespaces: customerID
- 11 relational schemas with descriptors (primary keys, foreign keys, version)
- 11 datasets enabled for AJO orchestrated campaigns

> **15-minute propagation wait** — the deployment pauses here to allow schemas to fully index before data loading begins.

**Phase 2 — Data Loading (~10 min)**
- Uploads data files to the Data Landing Zone (DLZ)
- Looks up 11 datasets from AEP Catalog
- Clears any existing dataflows for those datasets
- Creates 11 source connections, 11 target connections, 11 mapping sets, and 11 dataflows
