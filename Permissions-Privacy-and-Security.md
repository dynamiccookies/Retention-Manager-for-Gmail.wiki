# Permissions, Privacy, and Security

Retention Manager for Gmail™ runs inside the user’s Google Apps Script project. Its permissions support Gmail retention processing, managed schedules, private administration, and optional update checks.

## Gmail access

The application requires access to:

- Read Gmail labels, conversations, and message metadata
- Add and remove Gmail labels
- Move eligible messages to Trash
- Restore or return managed messages to the Inbox when required by recovery workflows
- Create and send deletion-summary and update-notification emails to the owning account

The application uses `gmail.modify` rather than requesting unrestricted full-mailbox access.

## Gmail filter-management access

The `gmail.settings.basic` permission is used only when the user opens and operates Filter cleanup.

It allows the application to:

- Review Gmail filter definitions
- Create a verified replacement filter
- Remove original filters after a merge
- Restore original filters during undo

Retention scans do not automatically rewrite Gmail filters.

## Trigger access

Apps Script trigger permission is required to:

- Create and update the managed retention schedule
- Queue a background Run Now request
- Perform one-time discovery of the private web-app deployment
- Remove obsolete or completed application-owned triggers

The application identifies its own trigger handlers and does not intentionally manage triggers belonging to unrelated projects.

## Locale and time-zone access

The `script.locale` permission allows the Gmail add-on to receive the user’s locale and time-zone information. This is used to propose the initial schedule time zone.

After configuration, the saved schedule time zone controls scheduling, displayed timestamps, and calendar-based retention calculations.

## External requests

When update checking is enabled, the application requests public release information from GitHub for this repository.

The request identifies the public repository. It does not send:

- Email bodies
- Message subjects
- Sender or recipient addresses
- Gmail labels
- Conversation or message IDs
- Saved application settings

If GitHub is unavailable, retention processing continues without update information.

## Data processed inside Google

Gmail information is processed within the user’s Apps Script execution environment. The application uses message metadata and labels needed to determine retention and build deletion reports.

The application processes only:

- Conversations carrying a valid policy beneath the configured root label
- Notification conversations carrying the application’s temporary system label

## Data stored in Script Properties

The Apps Script project stores operational information such as:

- Validated user settings
- Administration preferences
- Schedule configuration
- Runtime status
- Settings backups
- Filter-cleanup undo history
- Notification-delivery recovery records
- Pending deletion-report recovery data
- Last notified release information
- Discovered private web-app URL

This data remains associated with the user’s Apps Script project. Deleting the project removes its Script Properties.

## Notification content

Deletion summaries contain subject, sender, received time, retention label, and a direct Trash link for each reported message. These emails are sent to the same Gmail account that owns the installation.

Because notification emails contain mailbox metadata, protect the Gmail account and avoid forwarding summaries to unauthorized recipients.

## Logs

Normal execution logs contain operational status and errors. Verbose logging can include message subjects, label names, conversation IDs, and detailed processing decisions.

Enable verbose logging only while troubleshooting, and remove private information before sharing logs in a public issue.

## Source transparency

Manual installers can review every application file before adding it to Apps Script. Download files only from the project’s published releases and use all required files from the same version.

Retention Manager for Gmail™ is an independent project and is not affiliated with Google. Gmail is a trademark of Google LLC.

## Revoke access

To end access completely:

1. Disable the managed schedule.
2. Uninstall the Gmail add-on test deployment.
3. Archive the web-app deployment.
4. Delete the Apps Script project.
5. Remove the application from the Google Account connections or permissions page if it remains listed.

See [Updating and Uninstalling](Updating-and-Uninstalling) before deleting the project.

## Report a security concern

Use the repository’s [issue tracker](https://github.com/dynamiccookies/Retention-Manager-for-Gmail/issues) for non-sensitive problems. Do not post credentials, private emails, complete logs containing mailbox information, or other sensitive data in a public issue.
