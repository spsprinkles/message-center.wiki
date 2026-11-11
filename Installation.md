# Installation

## Download the Latest Release

Download the latest solution files from the [Message Center releases](https://github.com/spsprinkles/message-center/releases) page. Each release includes the flow packages for every supported environment.

### Requirements

> [!IMPORTANT]
> The flow needs an **app registration** in Microsoft Entra ID with the following **Microsoft Graph application permission**:
>
> - `ServiceMessage.Read.All`
>
> A Global Administrator or Privileged Role Administrator must grant **admin consent** for this permission before the flow can get data.

---

## Environments

Download the packages that match your Microsoft 365 cloud environment. Each environment has two packages: the main **Message Center** flow and the **Clean-Up** flow.

| Environment | Message Center Flow | Clean-Up Flow |
|-------------|---------------------|---------------|
| **Default** (Commercial, GCC and Education) | `MessageCenter.zip` | `MessageCenterCleanup.zip` |
| **DoD** | `MessageCenterDoD.zip` | `MessageCenterCleanupDoD.zip` |

### Default Environment (Commercial, GCC and Education)

Use these packages for Commercial, GCC and Education tenants. They target the standard Microsoft Graph endpoints.

- `MessageCenter.zip`
- `MessageCenterCleanup.zip`

### DoD Environment

Use these packages for DoD tenants. They are preconfigured with the DoD Microsoft Graph endpoints.

- `MessageCenterDoD.zip`
- `MessageCenterCleanupDoD.zip`

---

## Higher Impact Levels

> [!WARNING]
> In higher impact level environments, you must edit the flow package **before** you import it. If you import an unedited package, the import may fail or the flow may point to the wrong SharePoint site and list.

### Before You Begin

Collect the following information:

| Item | Description |
|------|-------------|
| **Site URL** | The full URL of the SharePoint site that hosts the M365 Service Health App (for example, `https://contoso.sharepoint.us/sites/ServiceHealth`). |
| **List ID** | The unique ID (GUID) of the list created during the [Install](https://github.com/spsprinkles/message-center/wiki/Installation#install-list) process. |

#### Find the List ID

1. Go to the SharePoint list created during installation.
2. Select **Settings** (gear icon) > **List settings**.
3. Look at the browser address bar. The URL ends with a value like this:

   ```
   List=%7B12345678-ABCD-1234-ABCD-123456789ABC%7D
   ```

4. Copy the value **between** `%7B` and `%7D`. This is the List ID.

   ```
   12345678-ABCD-1234-ABCD-123456789ABC
   ```

> **Note:** `%7B` and `%7D` are the URL-encoded forms of `{` and `}`. Don't include them in the List ID.

### Step 1: Extract the Flow Package

1. Extract the flow package (`.zip`) to a local folder.
2. Open the **Microsoft.Flow** folder.
3. Open the **flows** folder.
4. Open the subfolder inside it. Its name is a GUID.
5. Open **definition.json** in a text editor, such as Visual Studio Code or Notepad++.

### Step 2: Update the Connection References

> [!IMPORTANT]
> **definition.json** contains **three** `OpenApiConnection` sections. Update **all three** with your Site URL and List ID.

For **each** `OpenApiConnection` section:

1. Search for `OpenApiConnection` to find the next section.
2. In the `dataset` line, replace the existing URL with your **Site URL**.
3. In the `table` line, replace `<GUID>` with your **List ID**.

Example (before):

```json
"dataset": "https://<existing-site-url>",
"table": "<GUID>"
```

Example (after):

```json
"dataset": "https://contoso.sharepoint.us/sites/ServiceHealth",
"table": "12345678-ABCD-1234-ABCD-123456789ABC"
```

4. Repeat these steps for the remaining `OpenApiConnection` sections.

### Step 3: Save and Repackage

1. Save **definition.json**.
2. Go back to the root of the extracted folder, which contains **Microsoft.Flow** and **manifest.json**.
3. Select **all of the contents** of the root folder and compress them into a new `.zip` file.

> [!CAUTION]
> Zip the **contents** of the root folder, not the root folder itself. If the package has an extra top-level folder, Power Automate rejects it during import.

### Step 4: Verify Your Changes

Before you import the package, confirm that:

- [ ] All **three** `dataset` values point to your Site URL.
- [ ] All **three** `table` values contain your List ID.
- [ ] No `<GUID>` placeholders remain in the file.
- [ ] The file is still valid JSON, with no missing quotes, commas or brackets.

After you verify your changes, continue to [Import the Flow Packages](https://github.com/spsprinkles/message-center/wiki/Flow#import-flow-package).