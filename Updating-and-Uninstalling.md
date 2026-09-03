# Updating and Uninstalling

Manual installations are updated by replacing the three Apps Script files and creating a new version of the existing web-app deployment.

## Before updating

1. Review the [latest release](https://github.com/dynamiccookies/Retention-Manager-for-Gmail/releases/latest).
2. Read its release notes for new permissions, migration steps, or behavior changes.
3. Consider creating a settings backup in Advanced Settings.
4. Confirm that no retention scan is queued or running.

## Routine update

1. Download `retention-manager.gs`, `admin.html`, and `appsscript.json` from the same release.
2. Replace the contents of all three files in the existing Apps Script project.
3. Save the project.
4. Select **Deploy → Manage deployments**.
5. Edit the active web-app deployment.
6. Select **New version**.
7. Select **Deploy**.
8. Refresh Gmail and reopen the sidebar.
9. Approve any newly requested permissions.
10. Confirm that the version link shows the expected release.
11. Select **Run Now** and confirm that the scan succeeds.

Update the existing web-app deployment instead of creating a replacement deployment. Updating it preserves the web-app URL already used by the sidebar and notification emails.

## Settings during an update

Active user settings are stored in Script Properties rather than in the replaceable `.gs` source file. Routine source replacement does not require settings to be entered again.

The application validates and migrates supported older configuration schemas when needed. Configuration created by a newer unsupported application version is rejected rather than downgraded.

## New permissions

A release may use an additional Google service or permission. Google may request authorization again after the manifest is replaced.

Review the release notes and requested permissions before approving them. Scheduled processing may not resume until authorization is complete.

## Migration from version 0.5.0 or earlier

Versions through 0.5.0 stored user choices directly in source code. Use this sequence once:

1. Before replacing the old source, record customized user settings.
2. Replace all release files and save the project.
3. Run `getRetentionConfiguration()` once.
4. Open **Project Settings → Script Properties**.
5. Apply the recorded choices within `GMAIL_RETENTION_CONFIG` using the current configuration structure.
6. Save the property.
7. Run `enforceGmailRetention()` and confirm that it succeeds.

This migration is not required for later routine updates.

## Disable automatic processing

To stop automatic scans without removing the installation:

1. Open the Gmail sidebar.
2. Turn off **Schedule → Enabled**.
3. Select **Save Settings**.

This removes the managed schedule trigger but retains the Apps Script project, settings, labels, and manual **Run Now** option.

## Uninstall completely

1. Disable the schedule.
2. Open **Deploy → Test deployments** in Apps Script.
3. Uninstall the Google Workspace add-on test deployment.
4. Open **Deploy → Manage deployments**.
5. Archive the private web-app deployment.
6. Delete the Apps Script project if it is no longer needed.
7. Remove retention labels and Gmail filters you no longer want.
8. Revoke the application's Google-account access if desired.

## What uninstalling does not do

Uninstalling does not:

- Restore messages already moved to Trash
- Recreate labels removed during earlier runs
- Remove Gmail filters unless the user deletes them
- Change Gmail's automatic Trash cleanup
- Recover deleted settings after the Apps Script project is removed

Restore any needed messages from Trash before Gmail permanently deletes them.
