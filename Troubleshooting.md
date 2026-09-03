# Troubleshooting

Start with the symptom below. If the listed resolution does not work, enable verbose logging and collect the failed Apps Script execution details before opening an issue.

## Sidebar icon does not appear

**Likely causes:** The add-on test deployment is not installed, Gmail was not refreshed, or an older deployment is still installed.

**Resolution:**

1. Open **Deploy → Test deployments** in the correct Apps Script project.
2. Confirm that the Google Workspace add-on is installed.
3. Refresh Gmail completely.
4. Check Gmail's right sidebar and expand it if collapsed.
5. Remove obsolete test deployments if duplicate icons appear.

## Sidebar says “Content can’t be loaded”

**Likely causes:** Authorization is incomplete, the manifest and source files are from different versions, or Gmail still has an obsolete add-on deployment cached.

**Resolution:**

1. Confirm all three files came from the same release.
2. Save the Apps Script project.
3. Reinstall the add-on test deployment.
4. Refresh Gmail.
5. Approve any requested permissions.
6. Review the latest failed Apps Script execution for the specific error.

## Advanced Settings button is missing

**Likely cause:** The one-time setup trigger has not yet stored the active web-app URL.

**Resolution:**

1. Confirm that a versioned web-app deployment exists and remains active.
2. Open the web-app URL once while signed into the owning account.
3. Refresh Gmail.
4. Reopen or refresh the sidebar.

The installer should not manually paste the URL or run a setup function.

## Advanced Settings opens a Google Drive error

**Likely causes:** The active web-app deployment was archived, the deployment has not been updated, or Google selected the wrong account in a multi-account browser session.

**Resolution:**

1. Open **Deploy → Manage deployments**.
2. Confirm that the web-app deployment is active.
3. Confirm that it executes as the owner and is limited to the owner.
4. Open its URL while signed into the owning account.
5. Refresh Gmail and retry.

## Multiple Google accounts cause an access error

Google Apps Script does not reliably support simultaneous multi-login for this web-app flow. Adding `authuser` to the URL does not consistently resolve the account selection.

Sign out of the other Google accounts and retry with only the owning account signed in. Alternatively, use an Incognito or private window signed into only that account.

## Authorization is requested again

A new release may add a Google service or permission. Replace the complete manifest, review the requested access, and approve it before depending on scheduled scans.

If authorization appears unexpectedly without an update, confirm that the Apps Script project and deployment belong to the same account.

## Schedule trigger could not be created

**Likely causes:** The account has reached its Apps Script trigger limit, duplicate obsolete triggers exist, or authorization is incomplete.

**Resolution:**

1. Open Apps Script **Triggers**.
2. Review triggers owned by the project.
3. Remove obsolete or duplicate triggers you recognize.
4. Open Advanced Settings and use **Repair schedule**.
5. Save the schedule again.

Do not delete an unfamiliar trigger belonging to another project.

## “Too many time-based triggers” appears

The Google account or Apps Script project has reached its trigger quota. Remove obsolete triggers, especially those left by older installations or failed tests, then repair the schedule.

## A scheduled scan did not run at the exact time

Apps Script schedules use approximate trigger windows. A daily 5:00 AM setting does not guarantee execution at precisely 5:00 AM. Compare the actual run with the range displayed by the sidebar.

If no execution occurred within a reasonable period, review trigger health in Advanced Settings.

## Run Now remains queued

The sidebar queues a background trigger. Refresh the card after a short wait.

If it remains queued:

1. Check Apps Script executions for a started or failed run.
2. Check the project’s trigger list for the one-time trigger.
3. Confirm that authorization is complete.
4. Repair the schedule if the administration page reports unhealthy triggers.

The application prevents another Run Now request while a run is queued or active.

## A scan exceeded the execution-time limit

Apps Script imposes execution limits. The next run can recover a pending deletion report and report messages that actually reached Trash before the interruption.

For a very large mailbox:

- Run the scan again after recovery completes.
- Use a more frequent schedule so fewer messages accumulate between runs.
- Review execution logs for repeated Gmail API failures.

## Starter labels were not created

Starter labels are created only when the configured root label does not exist.

If `Retention` already exists, create the desired child labels manually or remove the empty root label and run the scan again. The application does not continuously recreate starter labels.

## No valid retention labels were found

Confirm that each policy label:

- Begins with the configured root label
- Contains a positive integer
- Uses a supported unit
- Uses `min` or a longer alias for minutes rather than `m`

Valid examples:

```text
Retention/12hrs
Retention/12 hours
Retention/7d
Retention/6 months
```

Run `runRetentionLabelDiagnostics()` with verbose logging enabled to see how labels are parsed.

## Messages were not moved to Trash

Check:

- The conversation has a valid retention label.
- The newest message is older than the retention period.
- A newer reply did not reset the conversation’s clock.
- Another longer retention policy is not winning.
- The scan completed rather than remaining queued, skipped, or failed.
- The message is not one of the application's system notifications being handled silently.

## A Trash link opens the wrong Gmail account

The application builds links with the owning Gmail address instead of a browser-specific `/u/0/` index. Confirm that the target account is signed into the browser opening the link.

## A pending deletion report could not be recovered

Install the latest version of all three application files and update the active web-app deployment. Earlier development builds could reconstruct a compressed report without the MIME type required by Apps Script.

Do not manually delete Script Properties before reviewing the execution log and confirming whether messages were moved to Trash.

## No update notice appears

Confirm that:

- **Check for updates** is enabled.
- A newer published release exists.
- The release tag uses semantic versioning such as `v0.7.0`.
- GitHub is reachable and has not rate-limited the request.

GitHub failures do not stop retention processing and may suppress the notice temporarily.

## Filter cleanup could not remove original filters

Do not repeat the merge immediately. Use **Undo last merge**, inspect Gmail filters for duplicates, and refresh the analysis.

If deletion repeatedly fails, confirm that the complete manifest is installed and Gmail filter-management permission was approved.

## Undo could not remove the combined filter

Review Gmail filters manually. Compare them with the JSON backup downloaded during the merge. Preserve at least one filter providing the intended retention coverage before removing duplicates.

## Enable verbose logging

1. Open Advanced Settings.
2. Expand **System settings**.
3. Enable verbose logging.
4. Save changes.
5. Reproduce the problem once.
6. Open Apps Script **Executions** and review the failed or completed execution.
7. Disable verbose logging afterward.

Verbose logs may contain message subjects, label names, and conversation IDs.

## Open a useful bug report

Include:

- Installed application version
- Whether the action came from the sidebar, administration page, or schedule
- Exact error text
- Approximate failure time and time zone
- Relevant execution-log entries
- Expected and actual behavior
- Steps that reproduce the problem

Remove private message content, email addresses, subjects, and account identifiers before posting logs publicly.
