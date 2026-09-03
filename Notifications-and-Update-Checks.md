# Notifications and Update Checks

Retention Manager sends deletion summaries to the Gmail account that owns the installation. It can also send a one-time update-only notice when a newer release is available and no deletion summary is produced.

## Deletion summaries

A summary is sent when ordinary messages are moved to Trash.

Example subject:

```text
[Retention Manager] 12 messages deleted
```

The subject prefix can be changed in Advanced Settings.

## Summary contents

The HTML summary includes:

| Column | Description |
|---|---|
| Subject | Direct link to the conversation in Gmail Trash |
| Sender | Original sender information |
| Received | Original message date and time |
| Retention | Winning policy that caused expiration |

The footer links to Advanced Settings, the project repository, and the installed release.

## Large summaries

Large runs are split into multiple emails to stay within email-size and table-size limits. Each subject includes the total message count and part number.

The application records progress after each part. If a later part fails, a retry continues with the remaining parts instead of resending the completed emails.

## Interrupted-run recovery

Before messages are moved to Trash, the application saves the report information required to notify the user. If the run stops because of an error or execution-time limit, the next run checks which planned messages actually reached Trash and sends the appropriate report.

Report checkpoints are replaced safely so a failed checkpoint cannot erase the previous recoverable report.

## Notification labels

Generated notifications receive two labels:

```text
Retention/1d
Retention/_System
```

The exact names depend on the saved root, notification-retention period, and system-label suffix.

The `_System` label is red by default. Its color can be changed under Label settings or reset to Gmail’s default uncolored appearance.

## Notification cleanup

When a notification reaches its retention period:

- It is moved to Trash silently.
- It is not included in another deletion summary.
- Its retention and system labels are removed.
- The temporary system label is deleted when no active notification uses it.

This prevents a delete-notify-delete loop.

## Preventing duplicate notification emails

The application records a sent system email before performing later Gmail labeling and Inbox operations. If one of those later operations fails, a future run retries the Gmail changes without sending the email again.

## Update checks

When **Check for updates** is enabled, the application checks the repository’s latest published GitHub release during retention processing.

When a newer semantic version is found:

- Deletion summaries display a link to the newer release.
- If no deletion summary is sent, the application can send one update-only notice for that release.
- Later runs do not repeatedly send the same update-only notice.

## How update checks behave

The update check:

- Uses the public GitHub Releases API
- Compares semantic versions such as `v0.7.0`
- Ignores draft and prerelease versions not returned as the latest published release
- Caches a successful result for up to six hours
- Briefly caches failures to avoid repeated requests during an outage
- Does not block retention processing when GitHub is unavailable
- Sends no Gmail content or mailbox metadata to GitHub

Administration-page loading and settings changes do not wait for GitHub. Update information is requested separately after the main page data loads.

## Disable update checks

1. Open Advanced Settings.
2. Expand **System settings**.
3. Turn off **Check for updates**.
4. Save changes.

Disabling the setting affects only release checks and update notices. It does not disable retention scans or deletion summaries.
