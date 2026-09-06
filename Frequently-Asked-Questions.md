## Does the application permanently delete messages?

No. It moves eligible active messages to Gmail Trash. Gmail controls permanent deletion from Trash.

## Does a retention label apply to one message or the entire conversation?

The user chooses:

- **Message mode** evaluates each directly labeled message independently and is the default for new installations.
- **Thread mode** applies the newest-message retention clock to the entire conversation.

## What happens when someone replies to an old conversation?

In Message mode, the older directly labeled message keeps its own expiration date and the new reply stays active unless it also receives a retention label. In Thread mode, the reply becomes the newest message and resets the conversation's retention clock.

## What happens when multiple retention labels apply?

The policy that expires latest wins. In Message mode, a message moves only after every policy directly applying to it has expired. Thread mode can also remove redundant shorter or equivalent labels.

## Why use Message mode?

It matches the common use case of automatically cleaning up independent notifications, advertisements, one-time codes, and other non-conversational mail. Its query-first scan also avoids the expensive complete-thread read required for every Thread-mode candidate.

## Does `m` mean minutes or months?

`m` means months. Use `min`, `mins`, `minute`, or `minutes` for minutes.

## Can I create my own retention periods?

Yes. Create a Gmail child label beneath the saved root using a positive number and supported unit, such as `Retention/45d` or `Retention/18 months`.

## Will changing the root label break Gmail filters?

No. The application renames the existing root and child labels. Gmail filters continue referring to the same label IDs.

## Why were starter labels not created?

They are created only when the root label does not exist. If the root already exists, the application assumes the structure was customized.

## How exact is the scheduled run time?

It is approximate. Apps Script chooses a time within the trigger window displayed by the card.

## Can I use the application without an automatic schedule?

Yes. Disable automatic scans and use **Run Retention Scan** when needed.

## Why does a scan say it is paused?

Gmail applies a rolling per-user quota. Retention Manager temporarily pauses after a quota rejection and resumes automatically after the approximate delay displayed on the card. No intervention is needed during that wait.

## Why is there a Continue Retention Scan button?

The run saved its progress before reaching an execution boundary or recoverable interruption. Continuing resumes from the checkpoint rather than starting over.

## Why are “messages moved” and “notifications cleaned up” separate?

Only ordinary messages belong in the deletion summary. Expired Retention Manager notifications are removed silently to prevent notification loops, so the card reports them separately.

## Why does saving a setting briefly show a spinner?

Native Gmail card actions run on the Apps Script server. Even a small save must invoke the server and rebuild the updated card.

## Why does the application need Gmail permissions?

It must read labels and metadata, apply or remove labels, move eligible messages to Trash, send summaries, and manage filters only when the user explicitly uses Filter Cleanup. See [Permissions, Privacy, and Security](Permissions-Privacy-and-Security).

## Is email information sent to GitHub?

No. Optional update checking requests public release information without sending Gmail content or mailbox metadata.

## Can I update the source without losing settings?

Yes. Settings are stored in User Properties separately from replaceable source files. Install all files from the same release and reinstall the test deployment when directed by the release instructions.

## Do I need an HTML admin page or web-app deployment?

No. Version 0.8.0 places all administration in native Gmail add-on cards.
