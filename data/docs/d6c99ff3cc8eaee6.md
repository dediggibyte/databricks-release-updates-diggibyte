Genie Search builds and maintains a search index across the sources where your organization keeps its knowledge: Google Drive, Jira, Confluence, SharePoint (Beta), and Workday. Databricks ingests and indexes the content along with each document's permissions, and keeps both current as they change.

With Genie Search, Genie searches one index that covers all of your connected sources, instead of querying each source separately. Genie Search also extends [Genie Ontology](/aws/en/genie/genie-ontology/) beyond Databricks, so Genie can draw on your documents and tickets as context when it answers questions. [Users see only the content they can already open in the source](#permissions).

Workday also powers org directories in Genie One. See [Connect a people source for Genie One](/aws/en/genie/genie-ontology/connect-people-source).

important

Genie Search stores a copy of your connected sources' content and permissions in Databricks, in the geo that an account admin selects when they connect the first source. This geo can differ from the geos of some of your workspaces. By connecting a source, you agree that Databricks stores this data in that geo. Workday directory data is also served to users in every geo where your account has a workspace. See [Storage and location](#storage).

## Requirements

* Databricks account admin privileges
* A workspace in a [supported geo](#supported-regions).
* An admin for each source you connect, such as a Google Workspace admin, an Atlassian admin, or a Microsoft Entra Privileged Role Administrator or Global Administrator, to authorize access. This can be a different person from the Databricks account admin.

## Supported regions

Genie Search stores all of an account's indexed data in one geo. When you connect your first source, select a supported geo in **Data residency Geo**. Your account must have at least one workspace in that geo. Sources you connect later use the same geo. See [Storage and location](#storage).

Genie Search supports the following [Databricks Geos](/aws/en/resources/databricks-geos):

* Americas
* Asia
* Australia and New Zealand
* Europe
* India

The Americas geo includes Canada and Brazil, the Europe geo includes the United Kingdom, and the Asia geo includes South Korea and Indonesia.

Genie Search isn't available in the Mainland China or Middle East and Africa geos, or in AWS GovCloud regions.

## Supported sources

Genie Search indexes the following sources.

| Source | What's indexed | How you authenticate |
| --- | --- | --- |
| Google Drive | Google Workspace files, Microsoft Office files, PDFs, and text files, except those in shared drives you exclude during setup. See the supported file types in [Limitations](#limitations). | Google Cloud service account with domain-wide delegation |
| Jira Cloud | All projects that the authorizing user can access | Your own Atlassian OAuth 2.0 app |
| Confluence Cloud | All spaces that the authorizing user can view | Your own Atlassian OAuth 2.0 app |
| SharePoint Online (Beta) | Files in SharePoint Online sites in your Microsoft 365 tenant, except the site collections you exclude during setup. See the supported file types in [Limitations](#limitations). | Your own Microsoft Entra ID application with a certificate |
| Workday | Worker profiles from a custom Workday Reports-as-a-Service (RaaS) report, for org directories in Genie One | See [Connect a people source for Genie One](/aws/en/genie/genie-ontology/connect-people-source). |

←✕

| Source | What's indexed | How you authenticate |
| --- | --- | --- |
| Google Drive | Google Workspace files, Microsoft Office files, PDFs, and text files, except those in shared drives you exclude during setup. See the supported file types in [Limitations](#limitations). | Google Cloud service account with domain-wide delegation |
| Jira Cloud | All projects that the authorizing user can access | Your own Atlassian OAuth 2.0 app |
| Confluence Cloud | All spaces that the authorizing user can view | Your own Atlassian OAuth 2.0 app |
| SharePoint Online (Beta) | Files in SharePoint Online sites in your Microsoft 365 tenant, except the site collections you exclude during setup. See the supported file types in [Limitations](#limitations). | Your own Microsoft Entra ID application with a certificate |
| Workday | Worker profiles from a custom Workday Reports-as-a-Service (RaaS) report, for org directories in Genie One | See [Connect a people source for Genie One](/aws/en/genie/genie-ontology/connect-people-source). |

## Connect a source

Start each connection from the account console.

1. In the [account console](https://accounts.cloud.databricks.com), click **Genie**.
2. Click **Connect source**.
3. Select the source.
4. In **Data residency Geo**, select the geo where the source's index is stored. You can select only a geo where your account has a workspace. If the account already has a source, select the same geo. See [Storage and location](#storage).

Then complete the steps for your source. Set any Google Drive or SharePoint exclusions when you first connect the source. You can't change an exclusion list later, even by removing and re-adding the source.

* Google Drive
* Jira
* Confluence
* SharePoint (Beta)
* Workday

You need a Google Cloud project where you can create a service account, and a Google Workspace admin who can grant domain-wide delegation in the Google Admin console.

1. Create a service account and a JSON key:

   1. In the Google Cloud console, go to **IAM & Admin > Service Accounts**.
   2. Click **Create service account**.
   3. Enter a name and description for the service account, then click **Create and continue**.
   4. Click **Done**. You don't need to grant project-level roles.
   5. On the **Service Accounts** page, click the service account that you created.
   6. On the **Keys** tab, click **Add key > Create new key**.
   7. Select **JSON**, then click **Create**. The JSON key file downloads to your machine.
2. Enable the Google APIs that the service account uses:

   1. In the Google Cloud console, go to **APIs & Services > Library**.
   2. Search for **Google Drive API**, click it, and click **Enable**.
   3. Search for **Admin SDK API**, click it, and click **Enable**.
3. Grant domain-wide delegation:

   1. In the Google Cloud console, copy the service account's **Unique ID** (client ID) from the **Details** tab.
   2. In the [Google Admin console](https://admin.google.com), go to **Security > Access and data control > API controls**.
   3. Under **Domain-wide delegation**, click **Manage domain-wide delegation**.
   4. Click **Add new**.
   5. In **Client ID**, paste the service account's unique ID.
   6. In **OAuth scopes**, enter the following read-only scopes, separated by commas:

      Text

      ```
      https://www.googleapis.com/auth/drive.readonly,https://www.googleapis.com/auth/admin.directory.user.readonly,https://www.googleapis.com/auth/admin.directory.group.readonly,https://www.googleapis.com/auth/admin.reports.audit.readonly
      ```
   7. Click **Authorize**.
4. In the **Connect Google Drive** dialog in Databricks, paste the full contents of the JSON key, including the opening and closing braces, into **Service account JSON**.
5. In **Admin email**, enter the email of a Google Workspace admin who can read users, groups, and shared drives. The service account acts as this admin. The admin must have the Google Workspace **Drive and Docs > Manage shared drives** privilege.
6. In **Excluded shared drives (optional)**, enter up to 100 shared drives to exclude from ingestion, one per line. Enter each drive's ID or the link to its top-level folder, such as `https://drive.google.com/drive/folders/0AbCdEfGhIjKlUk9PVA`. You can't exclude a user's My Drive or individual folders.

   Genie Search verifies that the shared drives exist before starting ingestion.
7. Click **Start ingestion**.

If you skip any of the delegation, API, or scope steps, ingestion can fail or miss content until you finish that setup.

The user who authorizes the connection must have the `ADMINISTER JIRA` and `BROWSE USERS AND GROUPS` global permissions. See [Global permissions](https://support.atlassian.com/jira-cloud-administration/docs/manage-global-permissions/) in the Atlassian documentation.

1. In the **Connect Jira** dialog, copy the callback URL.
2. In the [Atlassian developer console](https://developer.atlassian.com/console/myapps/), click **Create > OAuth 2.0 integration**, enter a name, and click **Create**. To use an existing OAuth app instead, open it and add the scopes and callback URL in the following steps.
3. Go to **Permissions > Jira API** (under **API scopes**) and click **Add**.
4. Click **Classic Scopes > Edit Scopes**, then add `read:jira-work` and `read:jira-user`.
5. Click **Granular Scopes > Edit Scopes**, then add the following scopes:
   * `read:project-role:jira`
   * `read:project-category:jira`
   * `read:project:jira`
   * `read:user:jira`
   * `read:avatar:jira`
   * `read:group:jira`
   * `read:application-role:jira`
   * `read:workflow:jira`
   * `read:issue-security-level:jira`
   * `read:issue-security-scheme:jira`
   * `read:audit-log:jira`
   * `read:sprint:jira-software`
   * `read:board-scope:jira-software`
   * `read:board-scope.admin:jira-software`
6. Go to **Authorization**, click **Add**, and enter the callback URL that you copied.
7. Go to **Settings** and copy the **Client ID** and **Secret**.
8. In the **Connect Jira** dialog, enter the **Jira site URL**, including `https://`. For example, `https://yourcompany.atlassian.net`. Don't add a path or trailing slash. If your site uses a custom domain, enter the original `atlassian.net` URL (Atlassian's fallback URL) instead. Custom-domain URLs aren't supported.
9. Enter the **Client ID** and **Client secret** of your OAuth app.
10. Click **Authorize**, choose the Jira site, and click **Accept**.
11. Click **Start ingestion**.

The user who authorizes the connection must have the `CONFLUENCE ADMINISTRATOR` global permission and access to every space you want to index. See [Manage global permissions](https://support.atlassian.com/confluence-cloud/docs/manage-global-permissions/) in the Atlassian documentation.

1. In the **Connect Confluence** dialog, copy the callback URL.
2. In the [Atlassian developer console](https://developer.atlassian.com/console/myapps/), click **Create > OAuth 2.0 integration**, enter a name, and click **Create**. To use an existing OAuth app instead, open it and add the scopes and callback URL in the following steps.
3. Go to **Permissions > Confluence API** (under **API scopes**) and click **Add**.
4. Click **Granular Scopes > Edit Scopes**, then add the following scopes:
   * `read:page:confluence`
   * `read:attachment:confluence`
   * `read:space:confluence`
   * `read:configuration:confluence`
   * `read:label:confluence`
   * `read:space.permission:confluence`
   * `read:content.permission:confluence`
   * `read:content-details:confluence`
   * `read:group:confluence`
   * `read:user:confluence`
   * `read:audit-log:confluence`
   * `read:analytics.content:confluence`
5. Go to **Authorization**, click **Add**, and enter the callback URL that you copied.
6. Go to **Settings** and copy the **Client ID** and **Secret**.
7. In the **Connect Confluence** dialog, enter the **Confluence site domain**, without `https://`. For example, `yourcompany.atlassian.net`. If your site uses a custom domain, enter the original `atlassian.net` domain (Atlassian's fallback URL) instead. Custom-domain URLs aren't supported.
8. Enter the **Client ID** and **Client secret** of your OAuth app.
9. Click **Authorize**, choose the Confluence site, and click **Accept**.
10. Click **Start ingestion**.

Beta

SharePoint in Genie Search is in [Beta](/aws/en/release-notes/release-types). To use it, an account admin must turn on the **Genie Search Index (SharePoint)** preview in the [account console](https://accounts.cloud.databricks.com). See  [Manage account-level previews](/aws/en/admin/workspace-settings/manage-previews#account).

You need a Microsoft Entra admin with the Privileged Role Administrator or Global Administrator role to grant admin consent, because the application requests Microsoft Graph application permissions. Genie Search reads SharePoint with app-only access and authenticates with a certificate. Client secrets aren't supported.

To see SharePoint results, each user's Databricks username must match their user principal name (UPN), email address, or an email alias in Microsoft Entra ID. Guest users in your Microsoft Entra ID tenant don't see SharePoint results.

1. Register a Microsoft Entra ID application that only Genie Search uses. With a dedicated application, you can review, rotate, and remove access for Genie Search without affecting other tools.

   1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **Entra ID > App registrations** and click **New registration**.
   2. Enter a name. Under **Supported account types**, select **Single tenant only**. Don't add a redirect URI.
   3. Click **Register**.
   4. On the **Overview** page, copy the **Application (client) ID** and **Directory (tenant) ID**.
2. Create a certificate and private key. The private key must be an unencrypted PKCS #8 RSA key in PEM format, which starts with `-----BEGIN PRIVATE KEY-----`. Encrypted keys and other key formats fail the connection check. For example, the following command creates a certificate that's valid for 365 days:

   Bash

   ```
   openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=Genie Search" -keyout genie-search-key.pem -out genie-search-cert.pem
   ```

   Create the key on a trusted computer, because it isn't encrypted. Keep both files. You upload the certificate to Microsoft Entra ID, and you provide both files when you connect the source.
3. Upload the certificate to the application. In the app registration, click **Certificates & secrets > C