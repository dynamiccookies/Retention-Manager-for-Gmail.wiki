# Getting Started

Complete the [Installation](Installation) guide before using this page.

## Open the Gmail sidebar

1. Open Gmail in the account that owns the Apps Script project.
2. Select the Retention Manager icon in the right sidebar.
3. Review the current status, last run, next run, schedule, and root retention label.

The sidebar is the basic command center. It can manage the schedule, change the root label, save settings, start a scan, refresh status, and open Advanced Settings.

## Choose the first schedule

1. Turn **Schedule** on.
2. Select a frequency.
3. For a daily schedule, select the approximate run time.
4. Confirm the time zone.
5. Select **Save Settings**.

Google chooses an exact execution time within the displayed trigger window. A daily schedule around 5:00 AM may run during the range shown by the card rather than exactly at 5:00 AM.

The time zone initially defaults to the browser or add-on time zone. After the schedule is saved, the application uses that saved time zone for scheduling, display, and calendar-based retention calculations.

## Choose the root retention label

The default root label is:

```text
Retention
```

That produces policy labels such as:

```text
Retention/7d
Retention/1m
Retention/2 years
```

You may change the root label before creating filters. Changing it later renames the existing root and child labels in place. Gmail filters continue using the same label IDs and follow the renamed labels.

## Run the first scan

Select **Run Now** in the sidebar or **Run retention scan** on the administration page.

On a new installation, the first run creates:

```text
Retention
Retention/7d
Retention/1m
```

The starter sublabels are created only if the root label does not already exist. If the root already exists, the application assumes the label structure was intentionally customized.

The first run does not affect any message unless the message already has a valid retention label and its retention period has expired.

## Apply a policy manually

To test without creating a filter:

1. Choose a noncritical Gmail conversation.
2. Apply a valid retention label such as `Retention/7d`.
3. Confirm the label appears on the conversation.
4. Run the retention scan.

If the conversation has not expired, it remains in Gmail. If it has expired, its active messages are moved to Trash and included in the deletion summary.

For short testing periods, remember that the schedule controls when the application checks for expiration. A `Retention/15min` label does not run the application every 15 minutes.

## Create an automatic Gmail filter

Gmail filters can automatically apply retention labels to future messages.

1. Open Gmail's advanced search options.
2. Enter a sender, recipient, subject, or other search criterion.
3. Select **Create filter**.
4. Select **Apply the label**.
5. Choose a retention label.
6. Optionally apply the filter to matching existing conversations.
7. Select **Create filter**.

See [Gmail Filters and Filter Cleanup](Gmail-Filters-and-Filter-Cleanup) for examples and safety guidance.

## Confirm the application is working

After a completed scan, check:

- The sidebar result shows Success or Warning rather than Error.
- The administration page records the successful run time and counts.
- Expired labeled messages appear in Trash.
- A deletion summary arrives when ordinary messages were moved.
- The next run appears when the schedule is enabled.

If the scan fails, open [Troubleshooting](Troubleshooting).

## Open Advanced Settings

Select **Advanced Settings** in the Gmail sidebar for:

- Complete email-notification settings
- Filter-cleanup suggestions
- Label settings and system-label color
- Detailed schedule management
- Settings backups
- Diagnostic and internal options

See [Settings and Administration](Settings-and-Administration) for a complete reference.
