### Overview

The application uses two Power Automate Flows to retrieve data from the API call and add items to the SharePoint list.  There is a separate Power Automate Flow used to clean up items older than 60 days.  The `Message Center` releases can be found [here](https://github.com/spsprinkles/message-center/releases).   Download the appropriate files for your environment and ensure to download the Clean Up zip file as well.  The Clean Up flow will ensure your SPO list does not grow too large. 

[IMPORTANT]
> The flow will require an application registration with the following permissions to the Graph API:

* ServiceMessage.Read.All

Be sure to make modifications needed for **Higher Impact Levels** as described [here](installation#higher-impact-levels)

### Import Flow Package

Access your flow environment. Click on `My flows` from the left navigation. Once the page loads, click on `Import Package (Legacy)` to import the flow to your environment. You will need to complete the following for both of the flow packages.

#### Select File

Click on `Browse` and select the flow package you downloaded.

#### Import Setup

The import setup will default to `Create as new`. If you are updating an existing flow, then click on the link to change the option to `Update`.

#### Connections

Click on the `Select during import` links for the connectors, and select the account.

#### Import Flow

Click on `Import` to add/update the flow to your environment.

### Update SPFx Configuration

Note the `Message Center` flow id and update the SPFx webpart configuration with this information.

### Configure Flows

Each flow will need to be configured for your environment.

#### Message Center Flow

This is a recurrence flow. It requires an app registration in 

##### Recurrence

The default is set to run at `10PM every day`.

##### Set Client ID

Set the client id from the app registration.

##### Set Client Secret

Set the client id from the app registration.

##### Set Tenant ID

Set the client id from the app registration.

##### Get Access Token to Graph

Review the scope value and ensure it's targeting the correct graph api endpoint for this tenant.

##### Get Message Item

Set the web url and list created by the SPFx app.

##### Create Item

Set the web url and list created by the SPFx app. By default the new items will set the `Is Approved` field value to `false`. A notification will be sent when new items are created for approval. You can adjust this setting if you want to make all items available to the users.

##### Update Item

Set the web url and list created by the SPFx app.

##### Send an email (V2)

Set the email(s) for any new items created notification.