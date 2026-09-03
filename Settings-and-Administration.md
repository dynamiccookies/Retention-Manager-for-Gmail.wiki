# Settings and Administration

The Gmail sidebar provides the basic controls needed for normal use. The private Advanced Settings page contains the complete configuration, status history, backups, filter cleanup, and diagnostics.

## Gmail sidebar

The sidebar displays:

- Schedule state
- Last run and result
- Next expected trigger range
- Runtime details for queued or running scans
- Schedule controls
- Root retention label
- **Save Settings**
- **Run Now**
- **Advanced Settings**
- Installed version linked to the matching GitHub release

Use **Refresh** after starting a run to update elapsed time and completion status.

## Administration dashboard

The top dashboard displays:

- Current application status
- Saved schedule
- Last successful scan
- Last recorded error

The last successful scan separates its run time, conversations reviewed, messages moved, and total emails sent. Archive counts and warnings appear when applicable.

## Email notification settings

### Notification email subject prefix

Controls the text placed before the deletion count. The default is:

```text
[Retention Manager]
```

The administration page updates the subject example as the user types.

### Notification email retention period

Controls the retention label applied to generated notifications. The default is `1d`, producing `Retention/1d` when the default root is used.

## Label settings

### Root retention label

The parent label beneath which valid policies are recognized. The default is `Retention`.

Changing the root renames the existing root and child labels. Existing Gmail filters follow the renamed labels because they use the same Gmail label IDs.

### Starter retention labels

Comma-separated child-label suffixes created only when the root label does not already exist. The defaults are `7d` and `1m`.

Adding a suffix here does not continuously maintain that label. These values are used only when initializing a missing root-label structure.

### System-notification label

The internal child label used to prevent notification loops. The default is `_System`.

### Label color

The `_System` label is red by default. Select another Gmail-supported color, or select **Reset color** to restore Gmail's default uncolored label appearance.

### Archive on label

When enabled, directly retention-labeled Inbox messages are archived before expiration. See [Retention Labels and Processing](Retention-Labels-and-Processing).

## Schedule settings

Controls whether scheduled scans are enabled, their frequency, the approximate daily run time when applicable, and the saved time zone.

The panel also reports trigger health and provides a repair action when the installed triggers do not match the saved schedule.

See [Schedules and Time Zones](Schedules-and-Time-Zones).

## Settings backups

The application can create named backups of the current user settings. Use backups before making significant changes or testing a different configuration.

Available actions include:

- Create a backup
- Review backup details
- Restore a backup
- Delete an unwanted backup
- Export settings when offered by the interface

Restoring a backup validates the saved settings before making them active. Schedule changes may require the managed trigger to be updated separately through Schedule settings.

## System settings

### Verbose logging

Adds detailed diagnostic information to Apps Script execution logs. It should normally remain off because logs may contain message subjects, label names, and conversation IDs.

### Check for updates

Allows the application to check the public GitHub Releases API for a newer published version. See [Notifications and Update Checks](Notifications-and-Update-Checks).

## Saving changes

The settings page validates recognized fields before saving. Invalid retention periods, empty required labels, unknown color values, and incompatible configuration data are rejected before Gmail is changed.

Use:

- **Save changes** to validate and store modified settings.
- **Discard changes** to restore the last loaded values.
- **Save schedule** for schedule-specific changes.

Closing the page with unsaved changes discards those browser-only edits.

## Where settings are stored

User settings are stored in the Apps Script project’s Script Properties under `GMAIL_RETENTION_CONFIG`. They are separate from the replaceable source files and normally survive a routine source update.

The application validates the complete stored configuration whenever it is loaded. Invalid or unsupported data stops processing before Gmail is changed rather than silently reverting to defaults.

Normal users should change settings through the sidebar or administration page instead of editing Script Properties.
