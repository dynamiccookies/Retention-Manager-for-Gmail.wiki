All administration is performed in the native Gmail sidebar. Select a menu item on the home card to open its settings page, then use the back arrow to return.

## Home card

The Retention Scan panel displays the current status, Started time, live progress, messages moved, expired system notifications cleaned up, elapsed time, estimated completion, and the action appropriate to the current state.

The home card also displays the managed schedule, next run, last recorded error, and menu items for every settings area.

## Retention Rules

### Processing mode

- **Message mode — Recommended:** Each directly labeled message expires independently.
- **Thread mode:** The newest message controls the entire conversation.

See [Retention Labels and Processing](Retention-Labels-and-Processing) before changing an existing installation's mode.

### Archive when labeled

Removes the Inbox label from directly retention-labeled messages before expiration. This is off by default.

### Protect starred messages

Excludes starred messages from retention processing. This is on by default.

Expired messages always move to Trash; there is no permanent-delete option.

## Schedule

Controls whether automatic scans are enabled, their frequency, approximate daily time when applicable, and saved time zone. **Repair Schedule** replaces missing, duplicate, or unhealthy managed triggers.

See [Schedules and Time Zones](Schedules-and-Time-Zones).

## Notifications

Controls the deletion-summary subject prefix and the retention period applied to generated Retention Manager notifications.

## Labels & Appearance

- **Root retention label:** Parent beneath which policy labels are recognized; default `Retention`.
- **Starter labels:** Child suffixes created only when the root label does not exist; defaults `7d` and `1m`.
- **System-notification label:** Internal child label that prevents notification loops; default `_System`.
- **System-label color:** A Gmail-supported color palette, including reset to Gmail's uncolored default.

Changing the root renames existing managed labels in place, so Gmail filters continue using the same label IDs.

## System Settings

- **Check for updates:** Requests public release information from GitHub during retention processing.
- **Verbose diagnostic logging:** Adds troubleshooting details to Apps Script logs. Leave it off during normal use because logs may contain message subjects, label names, and IDs.

## Settings Backups

Create named backups, inspect their details, restore or delete a selected backup, and export a backup as JSON. The export email identifies the backup date, time, and change type.

To import an external backup, paste its JSON into **Paste backup JSON**. Native Gmail add-on cards do not provide a local file-picker widget.

The delete confirmation identifies the selected backup before permanent removal.

## Filter Cleanup

Analyzes simple Gmail filters and suggests safe combinations when filters apply the same retention action. Review every proposal before approving it. See [Gmail Filters and Filter Cleanup](Gmail-Filters-and-Filter-Cleanup).

## Help & Diagnostics

Displays version and support links, saved state information, and actions intended for troubleshooting.

## Saving changes

Each settings page validates its own fields. Selecting **Save Changes** updates User Properties and refreshes the card. Gmail add-on actions are server calls, so a short loading indicator is normal even for a small settings change.

## Where settings are stored

Settings, backups, progress, and recovery state are stored per user in Apps Script **User Properties**. They are separate from the replaceable source files and normally survive a routine source update.

When an older installation first runs version 0.8.0, application-owned values are copied from the former Script Properties store to User Properties and the old copies are removed. The existing installation is initially assigned Thread mode to preserve its earlier behavior.

User Properties are managed by the application and are not edited from the Apps Script Project Settings page. Use the sidebar pages instead. Invalid or unsupported stored data stops processing before Gmail is changed rather than silently reverting to defaults.
