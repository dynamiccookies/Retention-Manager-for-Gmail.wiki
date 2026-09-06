This page documents internal behavior for maintainers and advanced manual installers. Normal users manage the application through the Gmail sidebar.

## Application files

| File | Purpose |
|---|---|
| `retention-manager.gs` | Retention processing, Gmail cards, settings, triggers, notifications, recovery, backups, and filter cleanup |
| `appsscript.json` | Runtime, add-on configuration, Advanced Gmail service, URL allowlist, and OAuth scopes |

Both files must come from the same release. Version 0.8.0 does not use an HTML admin page or a web-app deployment.

## Main entry points

| Function | Purpose |
|---|---|
| `buildGmailHomepage()` | Gmail add-on homepage trigger; builds the native home card |
| `enforceGmailRetention()` | Main processor used by managed time-driven and queued manual runs |
| `getRetentionConfiguration()` | Initializes and returns validated settings without changing Gmail |

Normal installation and scheduling do not require selecting a function manually.

## Persistent configuration

Active settings use the schema-versioned `GMAIL_RETENTION_CONFIG` value in User Properties. Schema 6 adds `PROCESSING_MODE`.

Important defaults include:

| Setting | Default | Purpose |
|---|---:|---|
| `PROCESSING_MODE` | `message` | Independent message processing for new installations |
| `ARCHIVE_ON_LABEL` | `false` | Remove Inbox before expiration |
| `PROTECT_STARRED_MESSAGES` | `true` | Exclude starred messages |
| `ROOT_LABEL` | `Retention` | Parent label for policies |
| `DEFAULT_RETENTION_LABEL_SUFFIXES` | `7d`, `1m` | Starter children when the root is absent |
| `NOTIFICATION_RETENTION_LABEL_SUFFIX` | `1d` | Retention for generated notifications |
| `SYSTEM_NOTIFICATION_LABEL_SUFFIX` | `_System` | Marker preventing notification loops |
| `CHECK_FOR_UPDATES` | `true` | Public GitHub release checks |
| `VERBOSE_LOGGING` | `false` | Detailed diagnostic logs |

Configuration schema versions are independent of application releases. Existing schema-5 installations migrate to schema 6 with Thread mode to preserve legacy behavior. Brand-new configurations use Message mode.

The first 0.8.0 access also migrates application-owned `GMAIL_RETENTION_*` values from Script Properties to User Properties without overwriting an existing user value, then removes the old copies.

## Message-mode processing

Message mode is query-first:

1. For each recognized policy label, `messages.list` combines the label ID with a Gmail `before:` cutoff and active-message exclusions.
2. With multiple policies, a lightweight membership list allows an unexpired longer policy to veto a shorter expired one.
3. Candidates are processed in message batches.
4. `messages.trash` performs the move and normally supplies the metadata needed by the report.
5. `messages.get` is used only as a fallback when required report metadata is missing from the Trash response.

This avoids a full message or thread read for every labeled item.

## Thread-mode processing

Thread mode preserves the established conversation behavior. Candidate thread IDs are listed by policy label, then complete threads are read to determine the newest message, active members, starred protection, winning policy, and redundant labels. Because `threads.get` has a high Gmail quota cost, Thread mode uses smaller batches.

## Locks, triggers, and continuation

Per-user locks protect settings, runtime status, queued scan ownership, continuation state, backups, and filter-cleanup history. A separate active-run lock prevents overlapping enforcement work.

The application owns the recurring schedule handler and short-lived manual/continuation triggers. Schedule repair removes duplicates it owns and recreates the intended schedule.

Gmail quota rejection causes an in-execution wait through the rolling quota window. Progress is checkpointed so an interrupted or runtime-limited scan can continue without starting over.

## Deletion-report recovery

Before Gmail mutations, planned report records are serialized and stored in chunked User Properties. Checkpoints use generation switching so a failed write cannot erase the previous recoverable state.

After a run resumes, only successfully trashed ordinary messages are reported. Expired application notifications are counted separately as system cleanup and excluded from deletion-summary totals.

## Notification and filter-cleanup recovery

System-email state is recorded so later labeling failures can be retried without sending the email twice.

Filter Cleanup stores a bounded, chunked undo history in User Properties. A replacement filter is created and verified before originals are removed. Undo restores and verifies originals before deleting the replacement.

## Apps Script limits

Apps Script enforces execution, trigger, property-storage, email, and service quotas. Retention Manager uses pagination, candidate queries, per-mode batching, retry waits, user locks, checkpointed continuation, chunked recovery records, and split summaries. Large workloads may require continuation, but completed items are not reprocessed.

## Verbose diagnostics

Enable verbose logging under **System Settings**, reproduce the problem once, and then disable it. Verbose output may contain Gmail labels, IDs, message subjects, expiration calculations, policy decisions, and notification actions.
