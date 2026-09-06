Gmail filters automatically apply retention labels to messages matching a sender, recipient, subject, or other Gmail search criterion.

## Create a retention filter

Example: retain messages from `example.com` for seven days.

1. Open Gmail.
2. Open the advanced search options in the search bar.
3. Enter `example.com` in the **From** field, or enter this search:

   ```text
   from:example.com
   ```

4. Select **Create filter**.
5. Select **Apply the label**.
6. Choose `Retention/7d`.
7. Optionally select **Also apply filter to matching conversations**.
8. Select **Create filter**.

The filter controls which messages receive the policy. Retention Manager controls when they expire under the selected processing mode.

## Apply policies to existing messages

When creating a filter, select **Also apply filter to matching conversations** to label current matches. Review the Gmail search results before doing this, especially with short retention periods.

You can also select conversations manually and apply a retention label in bulk.

## Change a policy

Edit the Gmail filter and select a different retention label. The script does not need to be modified.

If the root label was renamed through Retention Manager, filters continue using the renamed label because Gmail retains its label ID.

## Filter safety

Before creating a filter:

- Search Gmail using the intended criteria.
- Review both recent and older matches.
- Confirm that the retention period is appropriate for every result.
- Avoid short periods for messages that may require a reply or recordkeeping.
- Confirm that the selected processing mode matches the intended behavior. Message mode treats each directly labeled message independently; Thread mode uses the newest message for the whole conversation.

## Filter cleanup

The Gmail card includes a dedicated **Filter Cleanup** page. It identifies simple filters that perform the same retention action and can be combined safely.

The analysis is loaded only when the panel is opened or refreshed.

## Eligible suggestions

A merge is suggested only when two or more filters:

- Apply the same valid label beneath the configured root
- Perform no action other than applying that label
- Each use one supported simple sender, recipient, or subject criterion

The application combines the simple criteria into a Gmail `OR` query.

## Filters intentionally excluded

The application does not suggest filters that:

- Use complex criteria across multiple fields
- Archive messages
- Mark messages read or important
- Forward messages
- Delete messages
- Remove labels
- Apply additional labels
- Perform any action other than applying one retention label

Leaving these filters unchanged avoids altering behavior that cannot be represented safely by one simple combined query.

## Review a suggestion

Each suggestion displays:

- Target retention label
- Number of original filters
- Individual original criteria
- Proposed combined Gmail query

Review the combined query before selecting **Merge filters**.

## Merge filters

When a merge is approved, the application:

1. Reads the current filters again to ensure the suggestion is still valid.
2. Creates the replacement filter.
3. Reads the replacement back from Gmail and verifies its criteria and action.
4. Saves an undo record.
5. Downloads a JSON backup of the original filter definitions.
6. Deletes the original filters.

The replacement is created and verified before any original is removed.

## Undo the last merge

The panel offers **Undo last merge** while a saved undo record is available.

Undo recreates and verifies missing original filters before removing the combined replacement. If every original cannot be restored, the combined filter remains in place to preserve coverage.

Only the most recent available merge can be undone through the panel. Keep the downloaded JSON backup as an additional record.

## Partial failures

If the replacement was created but an original could not be removed:

1. Do not run the same merge again immediately.
2. Select **Undo last merge**.
3. Review Gmail filters for duplicates.
4. Refresh the cleanup analysis.

If undo also fails, use the downloaded JSON backup to compare the intended criteria and actions with Gmail's current filters. See [Troubleshooting](Troubleshooting).
