Manual installations are updated by replacing the two Apps Script files and reinstalling the test deployment when required.

## Before updating

1. Review the [latest release](https://github.com/dynamiccookies/Retention-Manager-for-Gmail/releases/latest).
2. Read its notes for permission, migration, or behavior changes.
3. Create a settings backup from **Settings Backups**.
4. Confirm that no scan is queued or running.

## Routine update

1. Download `retention-manager.gs` and `appsscript.json` from the same release.
2. Replace both files in the existing Apps Script project.
3. Save the project.
4. Open **Deploy → Test deployments**.
5. Uninstall and reinstall the Google Workspace add-on test deployment if the updated card does not appear immediately or the release notes direct you to do so.
6. Refresh Gmail completely.
7. Approve any newly requested permissions.
8. Confirm that the version link shows the expected release.
9. Select **Run Retention Scan** and confirm that the scan succeeds.

Version 0.8.0 has no HTML file or web-app deployment to update.

## Settings during an update

Settings are stored in User Properties rather than the replaceable source file. Routine source replacement does not require settings to be entered again.

On the first 0.8.0 run, supported application-owned values migrate automatically from the former Script Properties store to User Properties. Existing installations initially remain in Thread mode; new installations default to Message mode.

The application validates and migrates supported older configuration schemas. Configuration created by a newer unsupported version is rejected rather than downgraded.

## New permissions

A release may use an additional Google service or permission. Google may request authorization again after the manifest is replaced. Review the release notes and requested permissions before approving them.

## Disable automatic processing

1. Open **Schedule** in the Gmail card.
2. Turn off **Enable automatic scans**.
3. Select **Save Changes**.

This removes the managed schedule trigger but retains the project, settings, labels, and manual scan action.

## Uninstall completely

1. Disable automatic scans.
2. Open **Deploy → Test deployments** in Apps Script.
3. Uninstall the Google Workspace add-on test deployment.
4. Delete the Apps Script project if it is no longer needed.
5. Remove retention labels and Gmail filters you no longer want.
6. Revoke the application's Google-account access if desired.

Uninstalling does not restore messages already moved to Trash, remove Gmail filters automatically, or recover settings after the Apps Script project is deleted.
