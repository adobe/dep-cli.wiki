## Options

| # | Option | Description | Dependencies |
| --- | --- | --- | --- |
| 1 | Create profile base | Deploys identity namespaces, XDM field groups, schemas, datasets, HTTP API connections and dataflows, merge policies, and audiences | — |
| 2 | Load profile data | Creates HTTP API connections and dataflows, then streams Depeche Mode, Stranger Things, and Decisioning profile data | `Create profile base` must have completed; wait at least 60 minutes before running |
| 3 | Check profile health | Validates that all profile data is present in the Profile store using per-identity lookups and dataset diagnostics | `Load profile data` must have completed; wait at least 15 minutes before running |
| 4 | Create relational base | Creates the customerID identity namespace, relational XDM schemas, primary key / foreign key / version descriptors, and datasets enabled for AJO orchestrated campaigns | — |
| 5 | Load relational data | Activates relational datasets, uploads 11 CSV files to the Data Landing Zone (DLZ), and creates 11 dataflows using a one-time run | `Create relational base` must have completed; wait at least 15 minutes before running |
| 6 | Deploy relational base & data | End-to-end relational deploy combining Steps 4 and 5 in a single ~20-minute operation with the 15-minute propagation wait handled automatically | — |

> [!TIP]
> Step 6 combines Steps 4 and 5 into a single ~20-minute operation. Use it instead of running Steps 4 and 5 separately.

![AJO Arch Foundations Menu](images/ajo-arch-foundations-menu.png)
*Example terminal output*

**Jump to:** [Prerequisites](#prerequisites) · [Step 1](#step-1-create-profile-base) · [Step 2](#step-2-load-profile-data) · [Step 3](#step-3-check-profile-health) · [Step 4](#step-4-create-relational-base) · [Step 5](#step-5-load-relational-data) · [Step 6](#step-6-deploy-relational-base--data)

---

## End-to-End Deployment Timeline

<svg width="100%" viewBox="0 0 900 460" xmlns="http://www.w3.org/2000/svg" style="font-family:Arial,sans-serif;display:block"><defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="#888" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs><rect x="168" y="10" width="10" height="10" rx="2" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="182" y="15" font-size="10" fill="#444" dominant-baseline="central">Profile track</text><rect x="268" y="10" width="10" height="10" rx="2" fill="#9FE1CB" stroke="#0F6E56" stroke-width="0.5"/><text x="282" y="15" font-size="10" fill="#444" dominant-baseline="central">Relational track</text><rect x="385" y="10" width="10" height="10" rx="2" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="399" y="15" font-size="10" fill="#444" dominant-baseline="central">Wait / propagation</text><line x1="288" y1="26" x2="288" y2="382" stroke="#ccc" stroke-width="0.5" stroke-dasharray="3 4"/><line x1="408" y1="26" x2="408" y2="382" stroke="#ccc" stroke-width="0.5" stroke-dasharray="3 4"/><text x="160" y="56" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Sandbox wait (profile)</text><text x="160" y="98" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Step 1: Create profile base</text><text x="160" y="140" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Propagation wait</text><text x="160" y="182" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Step 2: Load profile data</text><text x="160" y="224" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Propagation wait</text><text x="160" y="266" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Step 3: Check health</text><text x="160" y="308" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Sandbox wait (relational)</text><text x="160" y="350" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Steps 4+5*</text><rect x="168" y="42" width="120" height="28" rx="5" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="228" y="56" text-anchor="middle" font-size="10" fill="#444441" dominant-baseline="central">~60 min</text><rect x="288" y="84" width="65" height="28" rx="5" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="320" y="98" text-anchor="middle" font-size="10" fill="#3C3489" dominant-baseline="central">~5 min</text><rect x="353" y="126" width="120" height="28" rx="5" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="413" y="140" text-anchor="middle" font-size="10" fill="#444441" dominant-baseline="central">60 min</text><rect x="473" y="168" width="65" height="28" rx="5" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="505" y="182" text-anchor="middle" font-size="10" fill="#3C3489" dominant-baseline="central">~10 min</text><rect x="538" y="210" width="65" height="28" rx="5" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="570" y="224" text-anchor="middle" font-size="10" fill="#444441" dominant-baseline="central">15 min</text><rect x="603" y="252" width="65" height="28" rx="5" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="635" y="266" text-anchor="middle" font-size="10" fill="#3C3489" dominant-baseline="central">~1-3 min</text><rect x="168" y="294" width="305" height="28" rx="5" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="320" y="308" text-anchor="middle" font-size="10" fill="#444441" dominant-baseline="central">~2 hrs</text><rect x="473" y="336" width="65" height="28" rx="5" fill="#9FE1CB" stroke="#0F6E56" stroke-width="0.5"/><text x="505" y="350" text-anchor="middle" font-size="10" fill="#085041" dominant-baseline="central">~20 min</text><line x1="168" y1="382" x2="648" y2="382" stroke="#aaa" stroke-width="0.5" marker-end="url(#arrow)"/><line x1="168" y1="378" x2="168" y2="386" stroke="#aaa" stroke-width="0.5"/><text x="168" y="396" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">0</text><line x1="288" y1="378" x2="288" y2="386" stroke="#aaa" stroke-width="0.5"/><text x="288" y="396" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">1 hr</text><line x1="408" y1="378" x2="408" y2="386" stroke="#aaa" stroke-width="0.5"/><text x="408" y="396" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">2 hrs</text><line x1="668" y1="378" x2="668" y2="386" stroke="#aaa" stroke-width="0.5"/><text x="648" y="396" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">~2h 33m</text><text x="168" y="422" font-size="10" fill="#888" dominant-baseline="central">* Step 6 combines Steps 4 and 5 into a single ~20 min operation with the 15 min wait handled automatically.</text></svg>

> [!NOTE]
> The profile track (Steps 1→2→3) sets the critical path at ~2h 33min. The relational track (Steps 4→5 or Step 6) completes around the 2h 20min mark. All wait times are minimums.

---

## Prerequisites

### Environment File

Beyond the standard DEP CLI setup, the AJO Arch Foundations menu requires additional API scopes:

| Field | Description |
| --- | --- |
| `SCOPES` | Must include both Experience Platform API **and** Adobe Journey Optimizer APIs *(e.g., cjm.suppression_service.client.delete, cjm.suppression_service.client.all, openid, session, AdobeID, read_organizations, additional_info.projectedProductContext)* |

See [Getting Started](Getting-Started) for the full environment file setup instructions.

---

<br>

## Step 1: Create Profile Base

> [!WARNING]
> Before running this step, ensure the sandbox has been in a "Ready" state for at least 60 minutes.

Takes approximately **5 minutes**. Creates:

- **Identity namespaces:** customerID, planID, productID
- **Standard XDM:** Field groups, identity/relationship/reference/friendly name descriptors, schemas (enabled for profile)
- **Catalog:** Standard XDM datasets (enabled for profile)
- **Flow Service:** HTTP API Account and Dataflows
- **Profile Service:** Merge Policies, Audiences, Daily Segment Job

> [!IMPORTANT]
> After this step completes, wait at least 60 minutes before running Step 2. The CLI will prompt you to confirm this wait before Step 2 starts.

<br>

---

<br>

## Step 2: Load Profile Data

> [!IMPORTANT]
> Wait at least 60 minutes after completing Step 1 before running this step. The CLI will prompt you to confirm before proceeding.

Takes approximately **10 minutes**. Creates a fresh HTTP API base connection and dataflows, waits for flow initialization, then streams:

- **Depeche Mode** (single profile) — traits and experience events
- **Stranger Things** profiles — traits only
- **Decisioning** profiles — traits only

> [!NOTE]
> This step is idempotent — re-running it will overwrite existing trait records and skip duplicate events.

**Common Errors:** If an error occurs you can re-execute the step. It will restream trait data and skip duplicate events.

<br>

---

<br>

## Step 3: Check Profile Health

> [!IMPORTANT]
> Wait at least 15 minutes after completing Step 2 before running this step.

Nothing is created. The health check runs per-identity profile lookups and dataset diagnostics against the Profile store, returning a PASS or FAIL result for each identity.

![Profile health check output](images/profile-health-check.png)

### Common Errors

| Error | Description | Corrective Action |
| --- | --- | --- |
| `✗ Profile health check failed` / `events: FAIL` | Some profile fragments have not finished propagating or were not loaded successfully. | **Option 1:** Wait another 15 minutes and re-run Check profile health. **Option 2:** Re-run Load profile data, wait 15 minutes, then re-run Check profile health. |

<br>

---

<br>

## Step 4: Create Relational Base

> [!WARNING]
> Before running this step, ensure the sandbox has Orchestrated Campaigns available. After a sandbox reaches "Ready" state, wait up to 2 hours before starting relational deployment.

Takes approximately **2 minutes** (includes a 60-second propagation wait for schema indexing). Creates:

- **Identity namespaces:** customerID
- **Relational XDM:** Schemas, descriptors (primary keys, foreign keys, version)
- **Catalog:** Relational XDM datasets (enabled for orchestrated campaigns)

<br>

---

<br>

## Step 5: Load Relational Data

> [!IMPORTANT]
> Wait at least 15 minutes after completing Step 4 before running this step.

Takes approximately **10 minutes**. Performs the following:

- Gets DLZ credentials and uploads 11 CSV files to Azure Blob Storage
- Looks up 11 datasets from AEP Catalog
- Clears any existing dataflows for those datasets
- Creates 11 source connections, 11 target connections, 11 mapping sets, and 11 dataflows (one-time execution)

**Common Errors:** Each API call retries up to 3 times. If all retries fail, cleanup deletes all created source connections, target connections, and dataflows so you can re-attempt. Note: mapping sets cannot be deleted via API and may remain, but this does not affect re-deployment.

<br>

---

<br>

## Step 6: Deploy Relational Base & Data

> [!WARNING]
> Before running this step, ensure the sandbox has been in a "Ready" state for at least 2 hours. The CLI will prompt you to confirm, then ask: `"This process takes ~20 minutes to complete. Continue?"`

Combines Steps 4 and 5 into a single end-to-end operation with the required 15-minute propagation wait handled automatically.

Takes approximately **20 minutes** and runs in two phases:

**Phase 1 — Schema Deployment (~3 min)**
- Identity namespaces: customerID
- 11 relational schemas with descriptors (primary keys, foreign keys, version)
- 11 datasets enabled for AJO orchestrated campaigns

> [!IMPORTANT]
> 15-minute propagation wait — the deployment pauses here to allow schemas to fully index before data loading begins.

**Phase 2 — Data Loading (~10 min)**
- Uploads data files to the Data Landing Zone (DLZ)
- Looks up 11 datasets from AEP Catalog
- Clears any existing dataflows for those datasets
- Creates 11 source connections, 11 target connections, 11 mapping sets, and 11 dataflows
