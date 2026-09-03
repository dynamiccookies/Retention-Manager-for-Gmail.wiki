# Technical Reference

This page documents internal behavior for maintainers and advanced manual installers. Normal users should manage settings through the Gmail sidebar and Advanced Settings.

## Application files

| File | Purpose |
|---|---|
| `retention-manager.gs` | Retention processing, Gmail sidebar, settings, triggers, notifications, recovery, filter cleanup, and server-side administration functions |
| `admin.html` | Private administration-page structure, styling, client-side validation, and Apps Script calls |
| `appsscript.json` | Apps Script runtime, add-on configuration, Advanced Gmail service, URL allowlists, and authorization scopes |

All three files must come from the same release.

## Public functions

| Function | Purpose |
|---|---|
| `enforceGmailRetention()` | Main retention processor used by managed time-driven triggers |
| `runRetentionLabelDiagnostics()` | Read-only label diagnostics without creating labels or reading, relabeling, or trashing conversations |
| `getRetentionConfiguration()` | Initializes and returns the validated active settings without changing Gmail |

Normal installation and scheduling do not require selecting a function manually. The sidebar and administration page create managed triggers.

## Persistent configuration

Active settings are stored in the Script Property `GMAIL_RETENTION_CONFIG` as a schema-versioned JSON object.

```json
{
  "schemaVersion": 4,
  "settings": {
    "VERBOSE_LOGGING": false,
    "ROOT_LABEL": "Retention",
    "ARCHIVE_ON_LABEL": false,
    "DEFAULT_RETENTION_LABEL_SUFFIXES": ["7d", "1m"],
    "NOTIFICATION_SUBJECT_PREFIX": "[Retention Manager]",
    "NOTIFICATION_RETENTION_LABEL_SUFFIX": "1d",
    "SYSTEM_NOTIFICATION_LABEL_SUFFIX": "_System",
    "SYSTEM_NOTIFICATION_LABEL_COLOR": "#cc3a21",
    "CHECK_FOR_UPDATES": true
  }
}
```

Every recognized field is compared directly. The application does not depend on JSON property order to determine whether settings changed.

## User settings

| Setting | Default | Purpose |
|---|---:|---|
| `VERBOSE_LOGGING` | `false` | Enables detailed execution logging |
| `ROOT_LABEL` | `Retention` | Parent label for managed retention policies |
| `ARCHIVE_ON_LABEL` | `false` | Removes Inbox from directly labeled active messages before expiration |
| `DEFAULT_RETENTION_LABEL_SUFFIXES` | `7d`, `1m` | Starter children created only when the root is absent |
| `NOTIFICATION_SUBJECT_PREFIX` | `[Retention Manager]` | Prefix for generated notification subjects |
| `NOTIFICATION_RETENTION_LABEL_SUFFIX` | `1d` | Retention policy applied to generated notifications |
| `SYSTEM_NOTIFICATION_LABEL_SUFFIX` | `_System` | Temporary marker preventing notification loops |
| `SYSTEM_NOTIFICATION_LABEL_COLOR` | `#cc3a21` | Gmail-supported system-label background color; blank restores the Gmail default |
| `CHECK_FOR_UPDATES` | `true` | Enables checks for newer GitHub releases |

## Configuration schemas

Configuration schema versions are separate from application release versions. A supported older schema is validated and migrated before the current structure is saved.

A configuration created by a newer unsupported version is rejected rather than downgraded. Invalid JSON, missing fields, unknown fields, unsupported durations, and incorrect types stop the run before Gmail is changed.

## Important internal constants

| Constant | Purpose |
|---|---|
| `VERSION` | Installed semantic version displayed in the application and notifications |
| `PROJECT_REPOSITORY_URL` | Repository used for links and release checks |
| `UPDATE_CHECK_CACHE_SECONDS` | Successful GitHub response cache duration |
| `UPDATE_CHECK_FAILURE_CACHE_SECONDS` | Brief cache for failed GitHub requests |
| `UNIT_ALIASES` | Maps accepted unit names to normalized units |
| `THREAD_PAGE_SIZE` | Number of labeled conversations retrieved per Gmail page |
| `MAX_ROWS_PER_NOTIFICATION` | Maximum deletion rows per summary email |
| `LOCK_TIMEOUT_MS` | Maximum initial wait for the retention-run lock |

These values are release-controlled behavior rather than user preferences.

## Locking and run ownership

The main processor acquires a script lock before restoring triggers or changing queued and running state. This prevents overlapping scans and protects the ownership of a queued Run Now request.

Runtime-state updates use a user lock around read, modify, and write operations so simultaneous status changes do not overwrite newer data.

The administration page and sidebar reject a new manual run while another run is queued or running.

## Managed triggers

The application owns handlers for:

- Scheduled retention processing
- Background Run Now execution
- One-time web-app URL discovery

Schedule health checks detect missing, duplicate, and obsolete managed triggers. Repair recreates the intended schedule without requiring the installer to select a function.

## Deletion-report recovery

Before Trash changes begin, report records are serialized, compressed, encoded, and divided across Script Properties small enough to respect per-property limits.

The outbox records:

- Run date
- Message IDs
- Subjects and sender details needed for the summary
- Winning retention labels
- Trash links
- Number of summary parts already sent

Checkpoint updates write a new chunk generation before switching the metadata pointer. The older generation is removed only after the new one becomes active.

After an interrupted planned run, the application reads each recorded message with the Gmail API and reports only messages that actually reached Trash.

## Notification recovery

After sending a managed system email, the application records the message and thread before applying labels and Inbox state. A later run retries incomplete Gmail changes without sending the email again.

## Gmail API retry behavior

Read and mutation helpers retry selected temporary Gmail API failures. Permanent precondition failures stop the run before destructive work when reliable metadata cannot be obtained.

Caches used for Gmail API lookups are invalidated after relevant mutations.

## Update-check behavior

Update checks are separate from administration-page data loading and settings operations. The administration page can render even if GitHub is slow or unavailable.

Successful release results are cached for up to six hours. Failures are cached briefly to prevent repeated requests during an outage.

## Filter-cleanup storage

Filter cleanup stores a bounded, chunked undo history in Script Properties. A replacement filter is created and verified before original filters are removed. Undo restores and verifies originals before deleting the replacement.

## Verbose diagnostics

Enable verbose logging under System settings, then run `runRetentionLabelDiagnostics()` or reproduce the failing operation.

Detailed or computed log payloads are created through callbacks only when verbose logging is active, avoiding unnecessary message and object processing during normal runs.

Verbose output can include:

- Gmail account and session context
- Raw and normalized labels
- Label lookup and verification
- Recognized and rejected policies
- Conversation IDs and message subjects during enforcement
- Expiration calculations
- Winning-policy decisions
- Label mutations
- Notification actions
- GitHub release responses

Disable verbose logging after troubleshooting.

## Apps Script limits

Apps Script enforces execution-time, trigger, property-storage, email, and service quotas. The application uses pagination, locking, cached lookups, background triggers, chunked report storage, and split summaries to operate within those limits, but very large workloads may require more than one scheduled run.
