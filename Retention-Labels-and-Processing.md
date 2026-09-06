Retention Manager processes Gmail messages carrying a valid retention-policy label beneath the configured root label.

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

Matching is not case-sensitive, and spaces between the number and unit are optional. The single-letter alias `m` means **month**; use `min` or a longer alias for minutes.

## Processing modes

### Message mode — Recommended

Each directly labeled active message is evaluated independently from its own received date.

- A new reply does not reset an older message's clock.
- A new reply remains active unless it independently receives a retention label, such as from a Gmail filter.
- A message already in Trash is not processed again.
- This mode uses Gmail list queries to find expired candidates before performing detailed work, making it the more efficient choice for notification mail, advertisements, one-time codes, and similar clutter.

### Thread mode

The newest message controls the entire labeled conversation.

- A new reply resets the retention clock for the conversation.
- When the conversation expires, its eligible active messages are moved to Trash.
- This mode is useful when the user wants to preserve a conversation as a unit, but inspecting complete threads uses more Gmail API quota.

New installations default to Message mode. Installations upgraded from an earlier release initially stay in Thread mode to preserve their previous behavior.

## Multiple retention labels

The policy that expires latest wins.

In Message mode, all policies directly applying to the candidate message must be expired before it can move to Trash. In Thread mode, expiration timestamps are calculated from the newest message and redundant shorter or equivalent labels can be removed.

For example, `Retention/1 month` and `Retention/45 days` use calendar-aware calculations rather than assuming a month is 30 days.

## Date and time calculations

- **Minutes and hours** use elapsed time.
- **Days and weeks** use calendar-day arithmetic.
- **Months and years** use calendar-aware arithmetic.

Calendar calculations use the saved schedule time zone. If a target month does not contain the original day, the date is clamped to the last valid day.

## What happens at expiration

For each eligible item, the application:

1. Identifies expired candidates with Gmail list queries.
2. Resolves multiple retention policies.
3. Saves recoverable report data before changing Gmail.
4. Moves eligible active messages to Trash.
5. Uses the Trash response for summary metadata and performs a separate metadata request only when required information is missing.
6. Sends a deletion summary for ordinary messages moved during the run.

The application does not permanently delete messages. Gmail controls permanent deletion from Trash.

## Result counts and notification cleanup

The home card reports ordinary messages moved to Trash separately from expired Retention Manager notifications cleaned up. Only ordinary messages appear in the deletion-summary subject and body, so the visible scan count and email count are not misleadingly combined.

Generated notifications are cleaned up silently when they expire. This prevents a delete-notify-delete loop.

## Archive on label

When **Archive when a retention label is applied** is enabled, directly retention-labeled active messages have the Inbox label removed before expiration. It is off by default.

## Protect starred messages

When **Protect starred messages** is enabled, starred messages are excluded from retention processing. It is on by default.

## Quota pauses and continuation

Gmail applies rolling per-user quota limits. When a request reaches that limit, Retention Manager temporarily pauses and resumes automatically after the displayed approximate delay. The delay is rounded up to the next five seconds.

The application also checkpoints progress for safe continuation after an interruption or execution-time boundary. A continuation does not start the scan over or re-trash already completed messages.
