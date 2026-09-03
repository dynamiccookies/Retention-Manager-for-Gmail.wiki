# Frequently Asked Questions

## Does the application permanently delete messages?

No. It moves eligible active messages to Gmail Trash. Gmail controls permanent deletion from Trash.

## Does a retention label apply to one message or the entire conversation?

The entire Gmail conversation. Gmail labels are conversation-based in this workflow, so every active message in the labeled conversation is governed by the winning policy.

## What happens when someone replies to an old conversation?

Expiration is recalculated from the newest message. A new reply resets the retention clock for the entire conversation.

## What happens when a conversation has multiple retention labels?

The application calculates the real expiration time for every valid policy and keeps the one that expires latest. Shorter or equivalent policies are removed.

## Does `m` mean minutes or months?

`m` means months. Use `min`, `mins`, `minute`, or `minutes` for minutes.

## Can I create my own retention periods?

Yes. Create a Gmail child label beneath the saved root using a positive number and supported unit, such as `Retention/45d` or `Retention/18 months`. The available policies are not limited to the starter labels.

## Can I change the root label?

Yes. Change it from the Gmail sidebar or Advanced Settings.

## Will renaming the root label break existing Gmail filters?

No. The application renames the existing root and child labels. Gmail filters continue referring to the same label IDs.

## Why were the starter labels not created?

They are created only when the root label does not exist. If the root already exists, the application assumes the label structure was customized and does not add starter labels.

## How exact is the scheduled run time?

It is approximate. Apps Script chooses a time within the trigger window displayed by the sidebar.

## Which time zone does the application use?

It uses the time zone saved with the schedule for triggers, displayed timestamps, and calendar-based retention calculations.

## What happens when I travel to another time zone?

The saved time zone remains unchanged. This prevents temporary travel from shifting the schedule or calendar calculations. Change it manually after a permanent move.

## Can I use the application without an automatic schedule?

Yes. Disable the schedule and use **Run Now** when needed. Automatic processing will not occur while the schedule is disabled.

## Can I start more than one scan?

The application prevents another administration-page or sidebar scan from starting while one is queued or running.

## Why does the application need Gmail permissions?

It must read labels and message metadata, apply and remove labels, move eligible messages to Trash, restore messages to the Inbox during recovery, send summaries, and manage filters only when the user explicitly uses Filter cleanup.

See [Permissions, Privacy, and Security](Permissions-Privacy-and-Security).

## Is email information sent to GitHub?

No. Update checking sends a request for public release information. It does not transmit email content or mailbox metadata.

## Can I disable update checks?

Yes. Turn off **Check for updates** under System settings.

## Can I use Advanced Settings while signed into multiple Google accounts?

Not reliably. Google Apps Script may select the wrong account and show a Drive access-error page. Sign out of other accounts or use a private window signed into only the installation owner’s account.

## Are settings preserved during an update?

Yes. Settings are stored in Script Properties separately from the replaceable source files. Use all files from the same release and update the existing web-app deployment.

## Can the application update its own source code?

No. A script cannot replace the files in its own Apps Script project without broader project-management access and a separate Google Cloud setup. Manual installations must follow the documented update process.

## What happens after uninstalling?

Scheduled processing stops after its trigger is removed, but uninstalling does not restore messages already in Trash or remove Gmail labels and filters automatically.

## Can filter merges be undone?

The most recent saved merge can be undone from Filter cleanup. The application also downloads a JSON backup of the original filter definitions.

## Why does the application create `_System`?

It temporarily identifies the application’s own notification conversations so their later expiration does not generate another notification and create an endless loop.

## Why is the `_System` label red?

Red is the application default so the temporary internal label is recognizable. Choose another supported color or reset it to Gmail’s default appearance under Label settings.

## Why did one run send several deletion summaries?

Large reports are divided into multiple emails to stay within safe message and table sizes. Each email identifies its part number and the total deleted-message count.
