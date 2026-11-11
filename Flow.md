# Power Automate Flows

## Overview

The Message Center app uses Power Automate flows to get Microsoft 365 Message Center posts from the Microsoft Graph API and save them to a SharePoint Online list. The SPFx web part then shows the items from that list to users.

The solution has the following flows:

| Flow | Purpose |
|------|---------|
| **Message Center Flows** (2) | Get Message Center posts from Microsoft Graph, then create or update the matching items in the SharePoint list. |
| **Clean-Up Flow** | Deletes list items older than 60 days so the list doesn't grow too large. |

### Download the Flow Packages

1. Go to the [Message Center releases](https://github.com/spsprinkles/message-center/releases) page.
2. Download the flow packages for your environment.
3. Also download the **Clean-Up** flow package (`.zip`).

> **Note:** Install the Clean-Up flow too. Without it, the SharePoint list keeps growing, which can slow the web part and push the list past SharePoint's list view threshold.

### Prerequisites

> [!IMPORTANT]
> The flow needs an **app registration** in Microsoft Entra ID with the following **Microsoft Graph application permission**:
>
> - `ServiceMessage.Read.All`
>
> A Global Administrator or Privileged Role Administrator must grant **admin consent** for this permission.

Before you continue, make sure that:

- The SPFx app is deployed and has created its SharePoint list.
- The app registration exists and has admin consent for the permission above.
- You have the app registration's **Client ID**, **Client Secret** and **Tenant ID**.
- You can create flows in the target Power Automate environment.

> [!WARNING]
> If you are deploying to **GCC High, DoD or another higher impact level** environment, make the changes described in [Higher Impact Levels](https://github.com/spsprinkles/message-center/wiki/installation#higher-impact-levels) before you configure the flows.

---

## Import the Flow Packages

Repeat the steps below for **each** flow package.

1. Sign in to Power Automate and select the target environment.
2. Select **My flows** in the left navigation.
3. Select **Import** > **Import Package (Legacy)**.

### Step 1: Select the File

1. Select **Upload** (or **Browse**).
2. Select the flow package (`.zip`) you downloaded.
3. Wait for the upload to finish and the package details to appear.

### Step 2: Import Setup

The **Import Setup** option defaults to **Create as new**.

| Scenario | Action |
|----------|--------|
| **New installation** | Leave it set to **Create as new**. |
| **Updating an existing flow** | Select the **Create as new** link, change it to **Update**, and select the existing flow to replace. |

### Step 3: Connections

1. In the **Related resources** section, select **Select during import** next to each connection.
2. Choose an existing connection or create a new one with the right account.
3. Select **Save**.

> **Tip:** Use a service account rather than a personal account for these connections. Then the flows keep running if a team member's account is disabled or their permissions change.

### Step 4: Import

1. Confirm that every resource shows a valid connection.
2. Select **Import**.
3. Wait for the confirmation message that the import succeeded.

---

## Update the SPFx Configuration

After you import the flows, connect the **Message Center** flow to the SPFx web part:

1. Open the **Message Center** flow in Power Automate.
2. Copy the **Flow ID** from the browser address bar. It is the GUID that follows `/flows/` in the URL.
3. Go to the SharePoint page that contains the Message Center web part and edit the page.
4. Open the web part properties and paste the Flow ID into the flow configuration setting.
5. Save and republish the page.

---

## Configure the Flows

Each imported flow must be configured for your environment. Open each flow, select **Edit**, update the actions below and select **Save**.

### Message Center Flow

The Message Center flow runs on a schedule. It uses the app registration to get Message Center posts from Microsoft Graph and keeps the SharePoint list up to date.

#### Recurrence

Sets how often the flow runs.

- **Default:** Every day at `10:00 PM`.
- Change **Interval**, **Frequency**, **Time zone** and **At these hours** as needed.

> **Tip:** Set the **Time zone** explicitly. If you don't, the trigger runs in UTC.

#### Set Client ID

Set the value to the **Application (client) ID** of the app registration.

#### Set Client Secret

Set the value to the **client secret** created for the app registration.

> [!CAUTION]
> Treat the client secret as a credential. In the action's **Settings**, turn on **Secure inputs** and **Secure outputs** so the secret doesn't appear in run history. Before the secret expires, create a new one and update this action.

#### Set Tenant ID

Set the value to the **Directory (tenant) ID** of the Microsoft Entra tenant that contains the app registration.

#### Get Access Token to Graph

This action requests an OAuth access token for Microsoft Graph. Check the **scope** value and confirm that it targets the correct Graph endpoint for your cloud:

| Cloud | Graph Scope |
|-------|-------------|
| Commercial / GCC | `https://graph.microsoft.com/.default` |
| GCC High | `https://graph.microsoft.us/.default` |
| DoD | `https://dod-graph.microsoft.us/.default` |

> **Note:** For GCC High and DoD, the token endpoint must also use `https://login.microsoftonline.us` instead of `https://login.microsoftonline.com`.  For higher impact levels, please refer to your documentation for appropriate endpoints.

#### Get Message Item

Checks whether a Message Center post already exists in the list.

- **Site Address:** The URL of the SharePoint site where the SPFx app is deployed.
- **List Name:** The list the SPFx app created.

#### Create Item

Adds new Message Center posts to the list.

- **Site Address:** The URL of the SharePoint site where the SPFx app is deployed.
- **List Name:** The list the SPFx app created.

By default, new items are created with **Is Approved** set to `false`. Users don't see them until an approver reviews and approves them, and a notification email is sent when new items need approval.

> **Tip:** To show all items to users right away without approval, change **Is Approved** to `true` in this action.

#### Update Item

Updates existing items when Microsoft changes a Message Center post.

- **Site Address:** The URL of the SharePoint site where the SPFx app is deployed.
- **List Name:** The list the SPFx app created.

#### Send an Email (V2)

Sends a notification when new items are created and need approval.

- **To:** Enter the email address of each approver, or a distribution list or shared mailbox. Separate multiple addresses with semicolons (`;`).

> **Tip:** Use a distribution list or shared mailbox so you don't have to edit the flow when approvers change.

### Clean-Up Flow

For configuration details, see [Clean-Up Flow](https://github.com/spsprinkles/message-center/wiki/Clean-Up-Flow).

---

## Validate the Configuration

After you configure the flows:

1. Open the **Message Center** flow and select **Run** to start it manually.
2. Check the run history and confirm that every action succeeded.
3. Confirm that new items appear in the SharePoint list.
4. Confirm that the approval notification email arrived.
5. Approve an item and confirm that it appears in the Message Center web part.