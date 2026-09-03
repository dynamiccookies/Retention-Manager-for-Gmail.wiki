# Retention Labels and Processing

Retention Manager processes only Gmail conversations carrying a valid retention-policy label beneath the configured root label.

## Label format

The default root is `Retention`. A valid policy label combines that root, a slash, a positive number, and a supported unit.

| Unit | Examples | Accepted aliases |
|---|---|---|
| Minutes | `Retention/15min`, `Retention/15 minutes` | `min`, `mins`, `minute`, `minutes` |
| Hours | `Retention/2h`, `Retention/2 hours` | `h`, `hr`, `hrs`, `hour`, `hours` |
| Days | `Retention/7d`, `Retention/7 days` | `d`, `day`, `days` |
| Weeks | `Retention/2w`, `Retention/2 weeks` | `w`, `wk`, `wks`, `week`, `weeks` |
| Months | `Retention/1m`, `Retention/6 months` | `m`, `mo`, `mos`, `mon`, `mons`, `month`, `months` |
| Years | `Retention/1y`, `Retention/2 years` | `y`, `yr`, `yrs`, `year`, `years` |

Matching is not case-sensitive, and spaces between the number and unit are optional.

## Minutes versus months

The single-letter alias `m` always means **month**. Use `min`, `mins`, `minute`, or `minutes` for minutes.

This avoids interpreting a label intended for months as a dangerously short retention period.

## Custom root labels

Changing the root replaces the word `Retention` in every managed label. For example, a root of `Email Cleanup` recognizes:

```text
Email Cleanup/7d
Email Cleanup/30 days
Email Cleanup/6 months
```

Starter labels, notification labels, system labels, and policy parsing are derived from the saved root label.

Changing the root through the sidebar or administration page renames the existing Gmail label and its child labels. Because Gmail filters refer to label IDs, existing filters continue applying the renamed labels.

## Conversation-level behavior

Gmail labels operate at the conversation level. When one message in a conversation receives a retention label, the policy applies to every active message in that conversation.

Expiration is calculated from the newest message. A new reply changes the newest-message date and resets the retention clock for the entire conversation.

This protects active conversations from expiring according to the date of an older message.

## Multiple retention labels

When a conversation has more than one valid retention label, the application calculates the actual expiration timestamp for each policy. The policy that expires latest wins.

All shorter or equivalent policies are removed automatically.

For example:

```text
Retention/1 month
Retention/45 days
```

The application does not assume one month equals 30 days. It calculates both dates from the newest message date. In most cases, 45 days expires later and remains while the one-month label is removed.

Equivalent policies are resolved consistently. `Retention/60min` and `Retention/1h` expire at the same time, so one stable winner remains and the duplicate policy is removed.

## Date and time calculations

- **Minutes and hours** use elapsed time.
- **Days and weeks** use calendar-day arithmetic.
- **Months and years** use calendar-aware arithmetic.

Calendar calculations use the time zone saved with the schedule. Months and years are not converted into fixed numbers of days. If the target month does not contain the original day, the date is clamped to the last valid day. One month after January 31 is therefore the last valid day of February.

## When processing occurs

The retention period determines when a conversation becomes eligible. The scan schedule determines when eligibility is checked.

A 12-hour policy paired with a daily schedule can remain in Gmail until the next daily run. Select a scan frequency appropriate for the shortest policies in use.

## What happens at expiration

For an expired conversation, the application:

1. Confirms that Gmail metadata can be read safely.
2. Resolves the winning retention policy.
3. Records the messages needed for the deletion summary.
4. Moves active messages to Trash.
5. Skips messages already in Trash.
6. Removes managed retention labels when appropriate.
7. Sends a deletion summary for ordinary messages moved during the run.

The application does not permanently delete messages. Gmail controls how long messages remain in Trash and when they are permanently deleted.

## Mixed Inbox and Trash conversations

A conversation may contain some messages already in Trash and other active messages. The application processes messages individually in this situation:

- Messages already in Trash are not processed again.
- Eligible active messages can still be moved to Trash.
- The deletion summary includes only messages newly moved by the current run.

## Archive on label

When **Archive on label** is enabled, the application removes the Inbox label from directly retention-labeled active messages before they expire. This is a message-level operation, so unrelated messages in the same conversation are not archived solely because another message received a retention label.

Archive warnings are recorded without hiding the main retention result. Review **Last recorded error** in Advanced Settings if a run completes with archive warnings.
