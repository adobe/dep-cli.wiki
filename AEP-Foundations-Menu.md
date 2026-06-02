## Options

| # | Option | Description | Dependencies |
| --- | --- | --- | --- |
| 1 | Create profile base | Deploys identity namespaces, XDM field groups, schemas, datasets, merge policies, and audiences | — |
| 2 | Load profile data | Creates HTTP API connections and dataflows, then streams Depeche Mode profile data (traits and experience events) and lookup datasets | `Create profile base` must have completed; wait at least 60 minutes before running |
| 3 | Check profile health | Validates that all profile data is present in the Profile store using per-identity lookups and dataset diagnostics | `Load profile data` must have completed; wait at least 15 minutes before running |

![AEP Foundations Menu](images/aep-foundations-menu.png)
*Example terminal output*

**Jump to:** [Prerequisites](#prerequisites) · [Step 1](#step-1-create-profile-base) · [Step 2](#step-2-load-profile-data) · [Step 3](#step-3-check-profile-health)

---

## End-to-End Deployment Timeline

Total time: approximately **2 hours 33 minutes**.

<svg width="100%" viewBox="0 0 900 340" xmlns="http://www.w3.org/2000/svg" style="font-family:Arial,sans-serif;display:block"><defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="#888" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs><rect x="168" y="10" width="10" height="10" rx="2" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="182" y="15" font-size="10" fill="#444" dominant-baseline="central">Profile track</text><rect x="268" y="10" width="10" height="10" rx="2" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="282" y="15" font-size="10" fill="#444" dominant-baseline="central">Wait / propagation</text><line x1="288" y1="26" x2="288" y2="270" stroke="#ccc" stroke-width="0.5" stroke-dasharray="3 4"/><line x1="408" y1="26" x2="408" y2="270" stroke="#ccc" stroke-width="0.5" stroke-dasharray="3 4"/><text x="160" y="56" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Sandbox wait</text><text x="160" y="98" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Step 1: Create profile base</text><text x="160" y="140" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Propagation wait</text><text x="160" y="182" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Step 2: Load profile data</text><text x="160" y="224" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Propagation wait</text><text x="160" y="266" text-anchor="end" font-size="10" fill="#555" dominant-baseline="central">Step 3: Check health</text><rect x="168" y="42" width="120" height="28" rx="5" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="228" y="56" text-anchor="middle" font-size="10" fill="#444441" dominant-baseline="central">~60 min</text><rect x="288" y="84" width="65" height="28" rx="5" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="320" y="98" text-anchor="middle" font-size="10" fill="#3C3489" dominant-baseline="central">~5 min</text><rect x="353" y="126" width="120" height="28" rx="5" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="413" y="140" text-anchor="middle" font-size="10" fill="#444441" dominant-baseline="central">60 min</text><rect x="473" y="168" width="65" height="28" rx="5" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="505" y="182" text-anchor="middle" font-size="10" fill="#3C3489" dominant-baseline="central">~10 min</text><rect x="538" y="210" width="65" height="28" rx="5" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/><text x="570" y="224" text-anchor="middle" font-size="10" fill="#444441" dominant-baseline="central">15 min</text><rect x="603" y="252" width="65" height="28" rx="5" fill="#CECBF6" stroke="#534AB7" stroke-width="0.5"/><text x="635" y="266" text-anchor="middle" font-size="10" fill="#3C3489" dominant-baseline="central">~1-3 min</text><line x1="168" y1="292" x2="648" y2="292" stroke="#aaa" stroke-width="0.5" marker-end="url(#arrow)"/><line x1="168" y1="288" x2="168" y2="296" stroke="#aaa" stroke-width="0.5"/><text x="168" y="306" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">0</text><line x1="288" y1="288" x2="288" y2="296" stroke="#aaa" stroke-width="0.5"/><text x="288" y="306" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">1 hr</text><line x1="408" y1="288" x2="408" y2="296" stroke="#aaa" stroke-width="0.5"/><text x="408" y="306" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">2 hrs</text><line x1="668" y1="288" x2="668" y2="296" stroke="#aaa" stroke-width="0.5"/><text x="648" y="306" text-anchor="middle" font-size="10" fill="#888" dominant-baseline="central">~2h 33m</text></svg>

> [!NOTE]
> The sandbox must be in a "Ready" state for at least 60 minutes before running Step 1. All wait times are minimums.

---

## Prerequisites

### Environment File

| Field | Description |
| --- | --- |
| `API_KEY` | Client ID from your Developer Console project |
| `CLIENT_SECRET` | Client Secret from your Developer Console project |
| `IMS_ORG` | Your IMS Organization ID (must end with `@AdobeOrg`) |
| `SANDBOX_NAME` | Target sandbox name (should be empty and of type `dev`) |
| `SCOPES` | Must include Experience Platform API scopes *(e.g., openid, session, AdobeID, read_organizations, additional_info.projectedProductContext)* |

### Platform Requirements

- Administrative privileges for an IMS Org with **Real-Time CDP** entitlements
- Developer Console project with access to Adobe Experience Platform APIs
- An Adobe Experience Platform role with **all permissions** granted for the target sandbox
- Sandbox should be empty and of type `dev`

---

<br>

## Step 1: Create Profile Base

> [!WARNING]
> Before running this step, ensure the sandbox has been in a "Ready" state for at least 60 minutes.

Takes approximately **5 minutes**. Creates:

- **Identity Namespaces (4):** customerID, storeID, productID, planID
- **Schema Registry:**
  - Classes (1)
  - Field Groups (13)
  - Schemas (10)
  - Identity Descriptors (12)
  - Relationship/Reference Descriptors (6)
  - Friendly Name Descriptors (3)
- **Catalog:** Datasets (10)
- **Profile Service:**
  - Merge Policies (2) — default merge policy + dep: No Stitch
  - Audiences (1) — Any Event Streaming (within the hour)

> [!IMPORTANT]
> After this step completes, wait at least 60 minutes before running Step 2. This allows AEP to finish propagating schema and dataset metadata from the control plane to the data plane. The CLI will prompt you to confirm this wait before Step 2 starts.

<br>

---

<br>

## Step 2: Load Profile Data

> [!IMPORTANT]
> Wait at least 60 minutes after completing Step 1 before running this step. The CLI will prompt you to confirm before proceeding.

Takes approximately **10 minutes**. Creates:

- An HTTP API base connection and 10 dataflows (one per dataset)
- Waits up to 5 minutes for all dataflows to reach an active state
- Streams the following data into the Profile store:
  - **Depeche Mode profile** — traits (3 record datasets) and experience events (7 event datasets)
  - **Lookup data** — 3 lookup datasets (store, product, plan)

> [!NOTE]
> This step is idempotent — re-running it will overwrite existing trait records and skip duplicate events. It recreates the HTTP connection and dataflows fresh each time.

<br>

---

<br>

## Step 3: Check Profile Health

> [!IMPORTANT]
> Wait at least 15 minutes after completing Step 2 before running this step.

Nothing is created. The health check runs per-identity profile lookups and dataset diagnostics against the Profile store, returning a PASS or FAIL result for each identity. A successful run reports all identities passing.

### Common Errors

| Error | Description | Corrective Action |
| --- | --- | --- |
| `✗ Profile health check failed` / `depeche.mode@dep.com — traits: PASS, events: FAIL` | Some profile fragments have not finished propagating or were not loaded successfully. | **Option 1:** Wait another 15 minutes and re-run Check profile health. **Option 2:** Re-run Load profile data, wait 15 minutes, then re-run Check profile health. |
