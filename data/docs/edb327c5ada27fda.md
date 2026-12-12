Beta

Lakewatch is in [Beta](/aws/en/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page. See  [Manage workspace-level previews](/aws/en/admin/workspace-settings/manage-previews#workspace).

Post Lakewatch [alerts](/aws/en/lakewatch/alerts/) to a Slack channel. When an alert is created, Lakewatch posts a message about it to the channel. For how export behaves across destinations, see [Alert destinations](/aws/en/lakewatch/alerts/alert-destinations/).

Lakewatch posts to Slack through a workspace [notification destination](/aws/en/admin/workspace-settings/notification-destinations). A workspace admin creates the notification destination and connects it to Slack. In Lakewatch, you set the alert destination to **Databricks notification destination** and choose that notification destination. Lakewatch stores which notification destination to use, not Slack credentials.

## Supported notification destination types

You can choose a notification destination of either of these types:

* [Slack](/aws/en/admin/workspace-settings/notification-destinations#slack-destination), shown as **Slack** in the list.
* [Databricks Genie app for Slack](/aws/en/admin/workspace-settings/notification-destinations#databricks-app-destinations), shown as **Slack (Databricks app)** in the list.

## How the message is delivered

* **On alert creation**: Lakewatch sends at most one message for each new alert. The message shows the alert's title, linked to the alert in Lakewatch, its severity, whether it's a security alert or a system error, its catalog, and its ID.
* **No updates**: Lakewatch doesn't edit the message or post again when the alert changes or closes.
* **At most one time**: Lakewatch sends each alert to the destination at most one time. If a delivery fails, Lakewatch doesn't send it again, and a repeated attempt doesn't post a second message.
* **Sent means accepted**: When an export shows as sent, the Databricks notification service has accepted the message. Lakewatch can't confirm that the message appeared in Slack.
* **Blocked by a notification policy**: If a Databricks notification policy blocks messages to the destination, Lakewatch doesn't send the alert, and the export shows as not sent. This isn't a failure, and Lakewatch doesn't try again.

To open the alert in Lakewatch from the Slack message, the user must sign in to the workspace and have permissions to view the alert.

If the export fails, the alert still appears in Lakewatch. To see an alert's export status, check the **Exported to** column on the alerts list, or the **Export** attribute on the alert's details page. See [Exporting alerts](/aws/en/lakewatch/alerts/#exporting-alerts).

important

Everyone who can see the Slack channel can see the alert's title, severity, type, ID, and catalog, and a link to the alert, including people without access to the catalog in Lakewatch. Choose a channel whose members should see your alerts.

## Requirements

* The `MANAGE` privilege on your Lakewatch environment's catalog. See [Configure settings](/aws/en/lakewatch/admin/workspace-config).

## Send alerts to Slack

1. In the Lakewatch sidebar, click **Settings**, then click **Alerts**.
2. Under **Delivery**, set **Alert destination** to **Databricks notification destination**.
3. In **Notification destination**, select the Slack notification destination.

   The list shows the notification destinations in the workspace that you're using. If the list is empty, ask a workspace admin to create a Slack notification destination. If you're a workspace admin, you can create one yourself. See [Manage notification destinations](/aws/en/admin/workspace-settings/notification-destinations).
4. Click **Save changes**.

   Lakewatch checks that the notification destination exists and that you can read it. After the settings save, Lakewatch posts each new alert to the Slack channel.

To post [system errors](/aws/en/lakewatch/system-health/system-errors) to Slack, follow the same steps under **Settings** > **System errors**, and set **System error destination** to **Databricks notification destination**. System error export is configured separately from alert export, so it can use a different notification destination.

## Stop sending alerts to Slack

1. In the Lakewatch sidebar, click **Settings**, then click **Alerts**.
2. Under **Delivery**, set **Alert destination** to **Off**, or choose another destination.
3. Click **Save changes**.

Messages already posted stay in Slack. If you turn the export back on later, Lakewatch doesn't send the alerts that were created while it was off.

## Troubleshooting

* **The settings don't save, and the error says the notification destination doesn't exist or you can't read it**: The notification destination was deleted, or it's in a different workspace. Choose another notification destination.
* **The settings don't save, and the error says to try again**: Lakewatch couldn't reach the Databricks notification service or couldn't connect the notification destination. Nothing was saved. Click **Save changes** again.
* **The settings don't save, and the error says the notification destination changed while it was being saved**: Someone else changed the notification destination at the same time. Nothing was saved. Reload the page, review the settings, and save again.
* **Messages stop arriving, and each new alert's export shows a configuration failure**: The notification destination was deleted or can't be used anymore, or the Databricks notification service lost Lakewatch's link to a notification destination that still works.
  + If the notification destination was deleted or can't be used anymore, choose another notification destination and save.
  + If the notification destination still works, set **Alert destination** to **Off** and save. Then set it back to **Databricks notification destination**, select the same notification destination, and save. This restores the link.
* **The export says "Not sent: a notification policy blocked it"**: A Databricks notification policy blocked messages to that Slack destination. Contact Databricks support.
* **The alert title in a message isn't a link**: Lakewatch couldn't add a link to the alert. The rest of the message is still posted.