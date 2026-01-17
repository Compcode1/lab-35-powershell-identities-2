# Lab 35 — User-Assigned Managed Identity (Alternate Scenario, Full Flow)

This lab builds deeper understanding of **user-assigned managed identities** by walking through a **different real-world scenario**, explicitly defining **all actors**, and explaining **every line of code** in plain language.

This lab is designed specifically to reinforce **SC-300 exam concepts**:
- Identity vs authentication vs authorization
- Entra ID vs Azure Resource Manager (ARM)
- Managed identity lifecycle
- Azure RBAC scope and role evaluation
- PowerShell-based configuration flows

---

## Scenario (Business Context)

Your company operates a **scheduled reporting system**.

- A background **Azure Virtual Machine (VM)** runs a script every night.
- The script collects operational data.
- The script must **write JSON files** into an Azure Storage Account container.
- Security policy forbids:
  - Storage account keys
  - Client secrets
  - Certificates
  - Hard-coded credentials

The requirement is:

**The VM must authenticate securely to Azure Storage using Azure-managed identity, with the minimum permissions required.**

You decide to use a **user-assigned managed identity**, so the same identity can later be reused by other workloads.

---

## Actor Definitions (Critical for Understanding)

### Actor: Script Code
- Runs inside a VM
- Requests an OAuth token
- Sends data to Azure Storage
- Never stores secrets

### Actor: Azure Virtual Machine
- Executes the script
- Hosts the managed identity
- Does not decide permissions

### Actor: User-Assigned Managed Identity (Azure Resource)
- Standalone Azure resource
- Reusable identity
- Attach-able to multiple resources

### Actor: Service Principal (Microsoft Entra ID)
- Identity representation in Entra ID
- **Identified by **principalId**
- Evaluated by Azure RBAC

### Actor: Microsoft Entra ID
- Authenticates the identity
- Issues OAuth tokens
- Does NOT enforce permissions

### Actor: Azure Resource Manager (ARM)
- Evaluates Azure RBAC
- Decides what the identity can do
- **Uses object IDs and scopes**

### Actor: Azure Storage Account
- Receives authenticated requests
- Asks ARM if the caller is authorized
- Allows or denies data access

**#USER-ASSIGNED MANAGED IDENTITY — RELATIONSHIPS & FLOW OF EVENTS**

This chart answers one question:

“How do all of these actors actually interact, end to end?”

============================================================

ACTOR RELATIONSHIP MAP (STATIC VIEW)

[ Application Code ]
        |
        | runs inside
        v
[ Azure VM / App Service ]
        |
        | is allowed to authenticate as
        v
[ User-Assigned Managed Identity (Azure Resource) ]
        |
        | is represented in Entra ID as
        v
[ Service Principal (principalId) ]
        |
        | is authenticated by
        v
[ Microsoft Entra ID ]
        |
        | issues access token containing objectId
        v
[ Access Token ]
        |
        | is presented to
        v
[ Azure Storage Account ]
        |
        | asks authorization question to
        v
[ Azure Resource Manager (ARM) ]
        |
        | evaluates
        v
[ Azure RBAC Role Assignment ]
        |
        | decision returned to
        v
[ Azure Storage Account ]
        |
        | allows / denies access to
        v
[ Application Code ]

============================================================

**FLOW OF EVENTS (DYNAMIC / RUNTIME VIEW)**

This is what happens WHEN THE CODE RUNS.

Step 1 — Code wants to access Storage
------------------------------------
The application code needs to write or read data.

Important:
- The code does NOT know about RBAC
- The code does NOT know about Entra ID
- The code only knows: “I need a token”

------------------------------------------------------------

Step 2 — Code calls the **platform identity endpoint**
--------------------------------------------------
The code calls a special endpoint exposed by:
- Azure VM OR
- Azure App Service

This endpoint is controlled by Azure.

The code says, effectively:
“Give me a token for this identity.”

------------------------------------------------------------

Step 3 — Platform verifies identity attachment
----------------------------------------------
Azure checks:
- Is this resource (VM / App Service) attached to a managed identity?
- If yes, which one?

If no identity is attached → STOP (failure)

------------------------------------------------------------

Step 4 — Microsoft Entra ID authenticates the identity
------------------------------------------------------
Azure asks Microsoft Entra ID:

“Can you authenticate this identity?”

Entra ID:
- Validates the managed identity
- Issues an OAuth access token
- Embeds the identity’s objectId (principalId) into the token

Important:
- Entra ID does NOT check permissions
- Entra ID does NOT know about Storage access

------------------------------------------------------------

Step 5 — Token is sent to Azure Storage
---------------------------------------
The application sends the token to Azure Storage.

Azure Storage does NOT trust the token by itself.
It must ask an authorization question.

------------------------------------------------------------

Step 6 — Azure Storage asks ARM for authorization
-------------------------------------------------
Azure Storage asks Azure Resource Manager:

“Is identity X allowed to perform action Y at scope Z?”

Where:
- X = principalId from the token
- Y = requested operation (read, write, list, etc.)
- Z = resource scope (storage account, container, etc.)

------------------------------------------------------------

Step 7 — ARM evaluates Azure RBAC
---------------------------------
ARM checks:
- Is there an RBAC role assignment?
- Does it match:
  - This identity?
  - This action?
  - This scope?

If yes → allow  
If no → deny  

------------------------------------------------------------

Step 8 — Decision flows back to the app
---------------------------------------
Azure Storage:
- Allows or blocks the operation
- The application sees success or failure

No secrets were used.
No credentials were stored.
No keys were exposed.

============================================================

CRITICAL BOUNDARIES (EXAM GOLD)

Microsoft Entra ID:
- Authenticates identities
- Issues tokens
- Does NOT enforce permissions

Azure Resource Manager (ARM):
- Enforces permissions
- Evaluates RBAC
- Does NOT authenticate identities

Managed Identity:
- Is an identity
- Is NOT a permission set
- Is NOT a role

RBAC Role Assignment:
- Grants permissions
- Is evaluated at runtime
- Always targets an identity objectId

============================================================

ONE-SENTENCE MENTAL MODEL

**“Code asks for a token, Entra ID proves who it is, ARM decides what it can do.”**

If you can replay this flow in your head, you understand the system.


---

## Control-Plane Separation (Exam Critical)

- **Entra ID** → Authentication (Who are you?)
- **ARM** → Authorization (What can you do, and where?)
- **VM Platform** → Execution + identity broker

---

## Step-by-Step Configuration Flow


---

## Step 1 — Create the user-assigned managed identity

### The code
    New-AzUserAssignedIdentity `
      -ResourceGroupName RG-App `
      -Name uami-webapp-reader `
      -Location eastus

### What problem this step is solving

Before anything can authenticate or access anything else, an **identity must exist**.

This step answers exactly one question:

> “Create an identity that Azure can later authenticate and authorize.”

Nothing more.

### What this command really is

`New-AzUserAssignedIdentity` is an **Azure Resource Manager (ARM)** create operation.

This is critical.

- It does **not** authenticate anything  
- It does **not** grant permissions  
- It does **not** attach the identity to an app or VM  

It creates an **Azure-managed identity resource**.

### What is created (two linked objects)

This single command creates **two different but linked objects**:

1. **Azure resource (management object)**
   - Lives in a resource group
   - Has a resource ID
   - Has a location
   - Is managed by ARM

2. **Microsoft Entra ID service principal (identity object)**
   - Lives in Microsoft Entra ID
   - Has an immutable object ID (principalId)
   - Can later receive OAuth tokens

You never manually create the service principal.
Azure creates and maintains it for you.

This dual-object reality is fundamental.

### Line-by-line explanation

`-ResourceGroupName RG-App`  
Tells ARM where the **Azure resource wrapper** lives.

- Required because every ARM resource must belong to exactly one resource group
- Enables RBAC, policy, lifecycle management

It does **not** scope the identity’s permissions.

---

`-Name uami-webapp-reader`  
The **name of the Azure resource**, not the Entra ID object.

- Used by humans and ARM tooling
- Appears in resource IDs
- Not used for authorization

RBAC will never evaluate this name.

---

`-Location eastus`  
Specifies the region for the **ARM resource metadata**.

- The identity itself is global in Entra ID
- Tokens are not region-bound
- Authentication is not region-bound

ARM requires a location for all resources.

### What exists after Step 1

- Identity exists ✔
- No app can use it ❌
- No permissions are assigned ❌
- Authentication not yet possible ❌

This is correct and intentional.

### Mental lock-in

After Step 1, you should think:

> “I have created an identity that exists, but nothing is allowed to use it yet.”

---

## Step 2 — Attach the identity to the compute resource (App Service / VM)

### The code
    Set-AzWebApp `
      -ResourceGroupName RG-App `
      -Name WebApp01 `
      -AssignIdentity `
      -UserAssignedIdentityId "/subscriptions/<SUBID>/resourceGroups/RG-App/providers/Microsoft.ManagedIdentity/userAssignedIdentities/uami-webapp-reader"

### What problem this step is solving

After Step 1, the identity exists — but **nothing is allowed to present it**.

Step 2 answers:

> “Which Azure resource is allowed to authenticate as this identity?”

This is a **trust-binding step**, not a permission step.

### What this command really is

`Set-AzWebApp` is an **ARM update operation**.

It modifies the **identity configuration** of an existing App Service.

It does not:
- Grant permissions
- Assign RBAC roles
- Modify Entra ID objects

### Line-by-line explanation

`-ResourceGroupName RG-App`  
Locates the App Service resource in ARM.

ARM resources are uniquely identified by:
- Subscription
- Resource group
- Resource name

---

`-Name WebApp01`  
The ARM name of the App Service resource.

This is **not**:
- Your code name
- A hostname
- An identity

---

`-AssignIdentity`  
Explicitly enables identity support on the App Service.

Without this flag:
- Identity configuration is not modified
- No identity can be used

Think of this as:
> “Turn on identity capability for this resource.”

---

`-UserAssignedIdentityId "<full resource ID>"`  
This is the **ARM resource ID** of the managed identity.

Why the full ID is required:
- Names are not unique
- ARM needs an unambiguous reference

This creates a **binding**:
> “This App Service is allowed to request tokens as this identity.”

### What exists after Step 2

- Identity exists ✔
- App Service can authenticate as the identity ✔
- Identity still has zero permissions ❌
- Access to storage will fail ❌

### Mental lock-in

Step 2 grants **the right to ask for a token**, not access.

---

## Step 3 — Retrieve the Entra ID object ID (principalId)

### The code
    $identity = Get-AzUserAssignedIdentity `
      -ResourceGroupName RG-App `
      -Name uami-webapp-reader

    $principalId = $identity.PrincipalId

### What problem this step is solving

Azure RBAC does **not** authorize apps.
It authorizes **Entra ID object IDs**.

So we must answer:

> “Which exact Entra ID object should RBAC evaluate?”

That object is identified by `principalId`.

### What this command returns

`Get-AzUserAssignedIdentity` returns the **Azure resource representation**.

That object includes:
- ARM metadata
- A pointer to the Entra ID service principal

`PrincipalId` is:
- The immutable object ID of the service principal
- The only identifier RBAC cares about

### Why RBAC requires object IDs

Names:
- Are not unique
- Can change
- Are unsafe for authorization

Object IDs:
- Are immutable
- Globally unique
- Used internally by Entra ID and ARM

RBAC always evaluates object IDs.

### What exists after Step 3

- Identity exists ✔
- App can authenticate ✔
- We know the exact identity RBAC will evaluate ✔
- Still no permissions ❌

### Mental lock-in

RBAC authorizes **identities**, not resources or names.

---

## Step 4 — Grant access using Azure RBAC

### The code
    New-AzRoleAssignment `
      -ObjectId $principalId `
      -RoleDefinitionName "Storage Blob Data Reader" `
      -Scope "/subscriptions/<SUBID>/resourceGroups/RG-App/providers/Microsoft.Storage/storageAccounts/streports01"

### What problem this step is solving

Authentication now works.
Authorization still fails.

Step 4 answers:

> “What is this identity allowed to do, and where?”

This is the **only step where access is actually granted**.

### What this command really is

`New-AzRoleAssignment` creates an **authorization rule** in ARM.

It does not:
- Modify the identity
- Modify the App Service
- Issue tokens

It stores a rule for later evaluation.

### Line-by-line explanation

`-ObjectId $principalId`  
Specifies **which identity** is being authorized.

This is:
- The Entra ID service principal object ID
- Not the App Service
- Not the managed identity resource

---

`-RoleDefinitionName "Storage Blob Data Reader"`  
Defines **what actions are allowed**.

This is a **data-plane role**:
- Allows reading blob data
- Does not allow management operations

Least privilege is intentional.

---

`-Scope "<storage account resource ID>"`  
Defines **where the permission applies**.

Scope controls blast radius.

- Narrow scope → safer
- Broad scope → riskier

Same role, different scope = completely different security outcome.

### What exists after Step 4

- Identity exists ✔
- App can authenticate ✔
- Identity is authorized ✔
- Access to storage succeeds ✔

### Final mental lock-in

Step 4 is the **only step that grants access**.  
Everything before it only enables identity.

---

## One-sentence end-to-end summary

Create identity → allow a resource to use it → identify it precisely → grant it permissions.
Everything else is noise.

---

## Runtime Flow (End-to-End)

1. Script requests token from VM identity endpoint
2. VM platform verifies identity attachment
3. Microsoft Entra ID issues access token
4. Token sent to Azure Storage
5. Azure Storage asks ARM to evaluate RBAC
6. ARM approves or denies request

No secrets.  
No keys.  
No certificates.

---

## Exam Lock-In Rule

**Identity creation ≠ authentication ≠ authorization**

Each step is separate.  
SC-300 tests every boundary.

---

## Why This Lab Matters for SC-300

This scenario reinforces:
- User-assigned identity lifecycle
- Object ID vs resource ID
- Data-plane RBAC roles
- Scope selection
- PowerShell-based configuration flows

If you understand this lab, managed identity questions stop being time-consuming.
