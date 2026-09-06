Start with the symptom below. If the resolution does not work, enable verbose logging, reproduce the problem once, and collect the failed Apps Script execution details before opening an issue.

## Sidebar icon does not appear

1. Open **Deploy → Test deployments** in the correct Apps Script project.
2. Confirm that the Google Workspace add-on test deployment is installed.
3. Refresh Gmail completely.
4. Expand Gmail's right sidebar if it is collapsed.
5. Uninstall obsolete test deployments if duplicate icons appear.

## Sidebar says “Content can't be loaded”

1. Confirm `retention-manager.gs` and `appsscript.json` came from the same release.
2. Save the Apps Script project.
3. Uninstall and reinstall the add-on test deployment.
4. Refresh Gmail.
5. Approve any requested permissions.
6. Review the latest failed Apps Script execution.

Version 0.8.0 does not require `admin.html`, an Advanced Settings URL, or a web-app deployment.

## Authorization is requested again

A new release may add a Google service or permission. Replace the complete manifest and approve the requested access before depending on scheduled scans.

## Schedule cannot be saved or repaired

The account or project may have reached its time-driven trigger limit, or older development versions may have left obsolete triggers.

1. Open Apps Script **Triggers**.
2. Review triggers owned by this project.
3. Remove obsolete or duplicate Retention Manager triggers you recognize.
4. Open **Schedule** in the Gmail card.
5. Select **Repair Schedule**.
6. Save the schedule again.

Do not delete an unfamiliar trigger belonging to another project.

## A scheduled scan did not run at the exact time

Apps Script schedules use approximate trigger windows. A daily 5:00 AM setting does not guarantee execution at precisely 5:00 AM. Compare the actual run with the range displayed by the card.

## A scan is temporarily paused

Gmail applies a rolling per-user quota. The card displays an approximate resume delay rounded up to the next five seconds. Retention Manager resumes automatically; do not repeatedly start another scan.

## Run Retention Scan remains queued

1. Refresh the card after a short wait.
2. Check Apps Script **Executions** for a started or failed run.
3. Confirm authorization is complete.
4. Review this project's trigger list.
5. Repair the schedule if its page reports an unhealthy trigger.

## Continue Retention Scan appears

The previous execution saved a continuation checkpoint after reaching a safe runtime boundary or recoverable interruption. Selecting **Continue Retention Scan** resumes from that checkpoint rather than starting over. The next scheduled run can also resume pending work.

## Starter labels were not created

Starter labels are created only when the configured root label does not exist. If `Retention` already exists, create the desired children manually or remove the empty root and run the scan again.

## No valid retention labels were found

Confirm that each policy label begins with the configured root, contains a positive integer, and uses a supported unit. Use `min` for minutes because `m` means months.

Valid examples:

```text
Retention/12hrs
Retention/7d
Retention/6 months
```

## Messages were not moved to Trash

Check:

- The message carries a valid retention label.
- **Protect starred messages** is not excluding it.
- In Message mode, the directly labeled message itself is old enough.
- In Thread mode, the conversation's newest message is old enough.
- A longer retention policy is not still active.
- The scan completed rather than remaining queued, paused, or failed.

## The scan result and deletion-summary count differ

Version 0.8.0 reports ordinary messages moved to Trash separately from expired Retention Manager notifications cleaned up. Only the ordinary-message count belongs in the deletion summary. If the labels differ, verify that both files came from the same release and review the execution log.

## A pending deletion report could not be recovered

Install the latest `retention-manager.gs` and `appsscript.json` from the same release. Do not manually erase User Properties before reviewing the execution log because they may contain recoverable report state.

## No update notice appears

Confirm **Check for updates** is enabled and a newer published semantic-version release exists. GitHub failures do not stop retention processing and may temporarily suppress an update notice.

## Filter Cleanup cannot remove or restore filters

Do not repeat the merge immediately. Use **Undo last merge**, inspect Gmail filters for duplicates, and refresh the analysis. Preserve at least one filter providing the intended retention coverage.

## Enable verbose logging

1. Open **System Settings**.
2. Enable **Verbose diagnostic logging**.
3. Save changes.
4. Reproduce the problem once.
5. Open Apps Script **Executions** and review the execution.
6. Disable verbose logging afterward.

Verbose logs may contain message subjects, label names, conversation IDs, and message IDs.

## Open a useful bug report

Include the installed version, processing mode, triggering action, exact error, approximate time and time zone, relevant log entries, expected behavior, actual behavior, and reproduction steps. Remove private content, addresses, subjects, and identifiers before posting logs publicly.
