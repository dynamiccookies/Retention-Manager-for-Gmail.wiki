Retention Manager for Gmail™ runs inside the user's Google Apps Script project. Its permissions support Gmail retention processing, native card administration, managed schedules, filter cleanup, and optional update checks.

## Gmail access

The application uses `gmail.modify` to:

- Read Gmail labels and message metadata needed for retention decisions
- Add and remove Gmail labels
- Move eligible messages to Trash
- Restore managed messages when required by recovery workflows
- Create and send summaries to the account that owns the installation

It does not permanently delete Gmail messages.

## Gmail filter-management access

The `gmail.settings.basic` permission is used only when the user opens and operates **Filter Cleanup**. It permits the application to review filter definitions, create and verify a replacement, remove originals after an approved merge, and restore originals during undo. Retention scans do not automatically rewrite filters.

## Trigger access

Apps Script trigger permission is required to create and repair the managed schedule, queue a background manual scan, continue interrupted work, and remove obsolete or completed application-owned triggers.

## Locale, time zone, and identity

`script.locale` supplies locale and time-zone context for the add-on. The saved schedule time zone controls triggers, displayed timestamps, and calendar retention calculations. The account email identifies the owner to whom system notifications are sent.

## External requests

When update checking is enabled, the application requests public release information from this repository's GitHub Releases API. It does not send Gmail content, addresses, labels, message IDs, or saved settings to GitHub. GitHub availability never blocks retention processing.

## Data processed and stored

Gmail information is processed within the user's Apps Script execution environment. Message mode focuses on messages directly carrying recognized policies; Thread mode reads labeled conversations when complete-conversation behavior is selected.

The application stores validated settings, schedule state, runtime progress, backups, filter-cleanup undo history, notification state, and deletion-report recovery data in per-user Apps Script User Properties.

Older supported installations migrate application-owned values once from Script Properties to User Properties and remove the old copies. Deleting the Apps Script project removes these properties.

## Notification content and logs

Deletion summaries can contain subject, sender, received time, retention label, and a Gmail Trash link. They are sent to the account that owns the installation.

Normal logs contain operational status and errors. Verbose logs can include subjects, label names, conversation IDs, message IDs, and detailed decisions. Enable verbose logging only while troubleshooting and redact private information before sharing logs publicly.

## Source transparency

Manual installers can review every application file before adding it to Apps Script. Download files only from published releases and use `retention-manager.gs` and `appsscript.json` from the same version.

Retention Manager for Gmail™ is an independent project and is not affiliated with Google. Gmail is a trademark of Google LLC.

## Revoke access

1. Disable the managed schedule.
2. Uninstall the Gmail add-on test deployment.
3. Delete the Apps Script project.
4. Remove the application from the Google Account permissions page if it remains listed.

See [Updating and Uninstalling](Updating-and-Uninstalling) before deleting the project.
