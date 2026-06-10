# SAP BTP Tenant Setup — Automation Plan

> Analysis of the team meeting (Sandeep, Sai Kumar, Alisha, Daxesh) discussing automation of the **"Stack with APM — Totally New Tenant Setup"** workflow.  
> **Deadline:** June 12th (set by Jarret)

---

## Meeting Summary

The team discussed automating the end-to-end process of setting up a **new SAP BTP sub-account** with SAP APM (Asset Performance Management). Currently, all steps are performed **manually via the BTP Cockpit UI**. The goal is to replace this with **scripted automation** using BTP CLI, CF CLI, and potentially SAP CIA (Cloud Integration Automation) tool.

### Key Participants & Roles
| Person | Role |
|--------|------|
| **Sandeep** | Lead / Coordinator — driving the automation initiative |
| **Sai Kumar** | Knows the manual process, documenting steps |
| **Alisha** | New to BTP CLI, needs to set up tooling |
| **Daxesh** | Knows SAP S4HANA user creation (SU01 t-code), MTA deployment |

### Key Decisions Made
- Focus on **sub-account level** automation (not global account/user addition)
- SAP **Boosters** were evaluated but **rejected** — they run one service at a time and can't set up entitlements
- **BTP CLI + CF CLI** is the primary automation path
- **SAP CIA tool** is needed for S4HANA integration (new to everyone, needs exploration)
- **Terraform** was briefly discussed as an alternative but not prioritized
- Everyone needs to install **BTP CLI** and **CF CLI** (Imran for admin password help)

---

## The 8 Automation Blocks (from Flowchart)

Below is a detailed breakdown of each block, the current manual process, and the automation approach.

---

### Block 1: AsInt BTP Platform Setup — Sub-Account Creation & Entitlements

**Current Manual Process:**
1. Go to BTP Cockpit → Global Account → Account Explorer
2. Click "Create Sub-account"
3. Provide: Display Name, Region (AWS/Azure), Parent directory
4. Navigate to sub-account → Entitlements → Manage Assignments
5. Click Edit → Add Services (as per requirement list) → Add Service Plan → Save

**Automation Approach: ✅ BTP CLI**

```powershell
# Step 1: Login to BTP
btp login --sso --url https://cpcli.cf.eu10.hana.ondemand.com

# Step 2: Create Sub-Account
$subAccountId = (btp create accounts/subaccount `
    --display-name "NewTenant-APM" `
    --subdomain "newtenant-apm-unique" `
    --region "us10" `
    --format json | ConvertFrom-Json).guid

# Step 3: Assign Entitlements (loop through required services)
$entitlements = @(
    @{ service = "application-logs"; plan = "lite" },
    @{ service = "xsuaa"; plan = "application" },
    @{ service = "destination"; plan = "lite" },
    @{ service = "connectivity"; plan = "lite" },
    @{ service = "html5-apps-repo"; plan = "app-host" },
    @{ service = "saas-registry"; plan = "application" },
    @{ service = "event-mesh"; plan = "default" },
    @{ service = "SAPLaunchpad"; plan = "standard" }
    # ... Sai Kumar to share the full entitlement list
)

foreach ($ent in $entitlements) {
    btp assign accounts/entitlement `
        --subaccount $subAccountId `
        --service-name $ent.service `
        --plan-name $ent.plan `
        --amount 1
}
```

> [!IMPORTANT]
> **Sai Kumar** needs to share the complete list of entitlements required for a new APM tenant. This list was recently shared with Sharon.

**Feasibility:** ✅ Fully automatable

---

### Block 2: Activation of BTP Services — Before Deployment

**Current Manual Process:**
1. Go to sub-account → Instances and Subscriptions
2. Click "Create" → Select service (e.g., Event Mesh, APM, Build Work Zone)
3. Select plan (e.g., "default" for subscription)
4. Choose runtime (Cloud Foundry), space, instance name
5. Click "Create"
6. Repeat for each service (3 manual ones: Event Mesh, APM, Build Work Zone)

**Automation Approach: ✅ BTP CLI + CF CLI**

```powershell
# Target the sub-account
btp target --subaccount $subAccountId

# Create subscriptions (BTP-level services)
btp subscribe accounts/subscription `
    --subaccount $subAccountId `
    --app "SAPLaunchpad" `
    --plan "standard"

btp subscribe accounts/subscription `
    --subaccount $subAccountId `
    --app "asset-performance-management" `
    --plan "standard"

# Login to CF space
cf login -a https://api.cf.us10.hana.ondemand.com -o "my-org" -s "my-space"

# Create service instances (CF-level services)
cf create-service enterprise-messaging default event-mesh-instance
cf create-service hana hdi-shared hana-hdi-instance
```

> [!NOTE]
> HTML5 instances are auto-created during deployment. Only **Event Mesh**, **APM**, and **Build Work Zone** need manual/scripted creation.

**Feasibility:** ✅ Fully automatable

---

### Block 3: Integration of SAP APM with S4HANA

**Current Manual Process:**
1. Create a **technical user** in SAP S4HANA (T-code: SU01)
2. Maintain the S4HANA URL in **Cloud Connector** (system mapping)
3. Create a **Destination** in BTP sub-account pointing to S4HANA
   - Includes: URL, technical user credentials, proxy type (OnPremise)
4. The destination enables BTP to pull master data (functional locations, equipment) from S4HANA

**Automation Approach: ⚠️ Partially Automatable**

| Step | Tool | Automatable? |
|------|------|:---:|
| Create technical user in S4HANA | SAP GUI (SU01) / BAPI | ⚠️ Needs SAP RFC/BAPI |
| Cloud Connector system mapping | Cloud Connector API | ⚠️ Has REST API |
| Create BTP Destination | Destination Service API / JSON import | ✅ Yes |

```powershell
# Create destination via BTP Destination Service REST API
# Or use a destination JSON config file approach:
$destinationConfig = @{
    Name = "S4HANA_SYSTEM"
    Type = "HTTP"
    URL = "https://s4hana-system.company.com:443"
    ProxyType = "OnPremise"
    Authentication = "BasicAuthentication"
    User = "TECHNICAL_USER"
    Password = "***"
    LocationID = "CLOUD_CONNECTOR_LOCATION"
} | ConvertTo-Json

# Import via Destination Service API
Invoke-RestMethod -Uri "$btpApiUrl/destination-configuration/v1/destinations" `
    -Method POST `
    -Headers @{ Authorization = "Bearer $accessToken" } `
    -Body $destinationConfig `
    -ContentType "application/json"
```

> [!WARNING]
> **SAP CIA (Cloud Integration Automation)** was mentioned as the tool for this step. The team confirmed **nobody has used CIA before** — it's new for everyone. CIA needs to be explored in a trial account first.

> [!IMPORTANT]
> **SAP CIA** = SAP Cloud Integration Automation service. It provides guided, workflow-based integration setup. Subscribe via BTP Service Marketplace → "Cloud Integration Automation". Key roles needed:
> - `CIASIntegrationAdministrator`
> - `CIASIntegrationExpert`
> - `CIASIntegrationMonitor`

**Feasibility:** ⚠️ Partially automatable — S4HANA side requires exploration

---

### Block 4: Setup Functional Configuration & Initial Data Load

**Current Manual Process:**
- Configure APM functional settings within the APM application
- Start the initial data load from S4HANA to BTP

**Automation Approach: ⚠️ Needs Research**

> [!IMPORTANT]
> The team needs to check if **SAP APM APIs** exist for setting up functional configuration programmatically. This was flagged in the flowchart as an open investigation item.

**Feasibility:** ⚠️ Requires API exploration

---

### Block 5: AsInt Application Deployment (Fiori, DC, Data Management Apps)

**Current Manual Process:**
1. Build the MTA archive (`mbt build`)
2. Deploy via CF CLI (`cf deploy`)
3. This auto-creates HTML5 app instances and other dependent services

**Automation Approach: ✅ CF CLI + MTA Plugin**

```powershell
# Build MTA
mbt build -p cf

# Deploy MTA to CF
cf deploy ./mta_archives/my-app_1.0.0.mtar

# With extension descriptor for environment-specific config
cf deploy ./mta_archives/my-app.mtar -e ./config/prod-config.mtaext
```

> [!NOTE]
> Daxesh has already pushed MTA changes to GitHub. The CI/CD job needs to be triggered to deploy.

**Feasibility:** ✅ Fully automatable (already partially done via CI/CD)

---

### Block 6: Destinations & Cloud Connector + BWZ Site Setup

**Current Manual Process:**
1. Set up destinations in BTP (for S4HANA connectivity)
2. Configure Cloud Connector (virtual-to-internal host mapping)
3. Set up SAP Build Work Zone site and content

**Automation Approach: ⚠️ Partially Automatable**

```powershell
# Destination can be imported via JSON config
# Cloud Connector has REST APIs for system mapping
# BWZ site setup - check if BTP CLI can achieve this (flagged in flowchart)
```

**Feasibility:** ⚠️ Check if BTP CLI can handle BWZ site setup

---

### Block 7: Data Sync to AsInt Apps

**Current Process:**
- Event Layer Schedulers handle data synchronization automatically

**Automation Approach: ✅ Already Automated**

> [!TIP]
> As noted in the flowchart: "Event Layer Schedulers will take care of this." No additional automation needed.

**Feasibility:** ✅ Already handled

---

### Block 8: User Groups Mapping to Role Collections

**Current Manual Process:**
1. Go to BTP sub-account → Security → Role Collections
2. Map user groups from Identity Provider to BTP role collections

**Automation Approach: ✅ BTP CLI**

```powershell
# Map role collections to user groups
$roleMappings = @(
    @{ roleCollection = "APM_Admin"; group = "APM_ADMIN_GROUP" },
    @{ roleCollection = "APM_User"; group = "APM_USER_GROUP" },
    @{ roleCollection = "APM_Viewer"; group = "APM_VIEWER_GROUP" }
)

foreach ($mapping in $roleMappings) {
    btp assign security/role-collection `
        --role-collection $mapping.roleCollection `
        --to-group $mapping.group `
        --of-trust-configuration "custom-idp-name" `
        --subaccount $subAccountId
}
```

**Feasibility:** ✅ Fully automatable

---

## Feasibility Summary

| # | Block | Tool | Automatable | Priority |
|---|-------|------|:-----------:|:--------:|
| 1 | Sub-Account + Entitlements | BTP CLI | ✅ Yes | 🔴 High |
| 2 | BTP Service Activation | BTP CLI + CF CLI | ✅ Yes | 🔴 High |
| 3 | S4HANA Integration | CIA / Destination API | ⚠️ Partial | 🟡 Medium |
| 4 | Functional Config + Initial Load | APM APIs (TBD) | ⚠️ Research | 🟡 Medium |
| 5 | App Deployment (MTA) | CF CLI + MTA Plugin | ✅ Yes | 🔴 High |
| 6 | Destinations + BWZ Setup | Destination API / BTP CLI | ⚠️ Partial | 🟡 Medium |
| 7 | Data Sync | Event Schedulers | ✅ Already done | 🟢 Low |
| 8 | User Group → Role Mapping | BTP CLI | ✅ Yes | 🔴 High |

---

## Open Questions

> [!IMPORTANT]
> **Q1:** Sai Kumar — Can you share the complete entitlement list that was recently shared with Sharon? This is critical for Block 1 automation.

> [!IMPORTANT]
> **Q2:** Should we use **Terraform** (recommended by SAP, as the btp-setup-automator is now archived) or stick with **PowerShell + BTP CLI scripts**? Terraform provides state management and is more robust for production.

> [!WARNING]
> **Q3:** Does the team have access to a **BTP Trial Account** to safely explore SAP CIA and test automation scripts before running on production?

> [!IMPORTANT]
> **Q4:** What is the list of **role collections and user groups** that need mapping (Block 8)? Is there a standard template used across tenants?

> [!IMPORTANT]
> **Q5:** For the **Build Work Zone** site setup (Block 6) — is there a standard site template/content that can be exported and re-imported for each new tenant?

---

## Proposed Changes

### Phase 1: Environment Setup & Quick Wins (Blocks 1, 2, 8)

#### [NEW] [setup_btp_cli.ps1](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/setup_btp_cli.ps1)
- Script to install and configure BTP CLI and CF CLI
- Set up environment variables
- Verify connectivity

#### [NEW] [config/tenant_config.json](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/config/tenant_config.json)
- JSON configuration file containing:
  - Sub-account parameters (name, region, subdomain)
  - Entitlement list with service names and plans
  - Service instances to create
  - Role collection → user group mappings

#### [NEW] [scripts/01_create_subaccount.ps1](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/scripts/01_create_subaccount.ps1)
- Creates the sub-account with specified parameters
- Assigns all entitlements from the config file

#### [NEW] [scripts/02_activate_services.ps1](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/scripts/02_activate_services.ps1)
- Creates subscriptions (BTP-level)
- Creates service instances (CF-level)

#### [NEW] [scripts/03_map_role_collections.ps1](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/scripts/03_map_role_collections.ps1)
- Maps user groups to role collections from config

---

### Phase 2: Deployment Automation (Block 5)

#### [NEW] [scripts/04_deploy_applications.ps1](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/scripts/04_deploy_applications.ps1)
- Builds and deploys MTA archives
- Supports extension descriptors for tenant-specific config

---

### Phase 3: Integration & Advanced (Blocks 3, 4, 6)

#### [NEW] [scripts/05_setup_destinations.ps1](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/scripts/05_setup_destinations.ps1)
- Creates BTP destinations via Destination Service API
- Imports destination JSON configs

#### [NEW] [docs/cia_exploration_notes.md](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/docs/cia_exploration_notes.md)
- Documentation from CIA tool exploration (to be filled)

---

### Master Orchestrator

#### [NEW] [run_tenant_setup.ps1](file:///e:/1) Rough Work/33) BTP CLI & CF CLI/run_tenant_setup.ps1)
- One-click master script that orchestrates all blocks sequentially
- Reads from `tenant_config.json`
- Provides progress reporting and error handling

---

## Verification Plan

### Automated Tests
- Run each script in **dry-run mode** (where supported) first
- Verify sub-account creation: `btp list accounts/subaccount`
- Verify entitlements: `btp list accounts/entitlement --subaccount <id>`
- Verify services: `btp list services/instance --subaccount <id>`
- Verify role mappings: `btp list security/role-collection --subaccount <id>`

### Manual Verification
- Test on a **BTP Trial Account** before production
- Validate via BTP Cockpit UI that all services are correctly provisioned
- Sandeep to review and prepare PPT showcase for Jarret
