Complete the [Installation](Installation) guide before using this page.

## Open the Gmail sidebar

1. Open Gmail in the account that owns the Apps Script project.
2. Select the Retention Manager icon in the right sidebar.
3. Review the Retention Scan panel and the settings menu.

The sidebar is the application's complete command center. It contains retention rules, scheduling, notifications, labels and appearance, system settings, backups, filter cleanup, and help and diagnostics.

## Choose a processing mode

Open **Retention Rules** and select one mode:

- **Message mode — Recommended:** Each directly labeled message expires independently. A new reply remains active unless that reply also receives a retention label.
- **Thread mode:** The newest message controls the whole conversation. A new reply resets the conversation's retention clock.

New installations default to Message mode. Existing installations upgrading to 0.8.0 initially remain in Thread mode so the upgrade does not silently change established behavior.

## Choose the first schedule

1. Open **Schedule**.
2. Turn on **Enable automatic scans**.
3. Select a frequency.
4. For a daily schedule, select the approximate run time.
5. Confirm the time zone.
6. Select **Save Changes**.

Google chooses an exact execution time within the displayed trigger window. A daily schedule around 5:00 AM may run during the range shown by the card rather than exactly at 5:00 AM.

The time zone initially defaults to the add-on time zone. After the schedule is saved, the application uses that saved time zone for scheduling, display, and calendar-based retention calculations.

## Choose the root retention label

Open **Labels & Appearance**. The default root label is:

```text
Retention
```

That produces policy labels such as:

```text
Retention/7d
Retention/1m
Retention/2 years
```

Changing the root later renames the existing root and child labels in place. Gmail filters continue using the same label IDs and follow the renamed labels.

## Run the first scan

Select **Run Retention Scan** on the home card.

On a new installation, the first run creates:

```text
Retention
Retention/7d
Retention/1m
```

The starter sublabels are created only if the root label does not already exist. If the root already exists, the application assumes the label structure was intentionally customized.

The first run does not affect any message unless it already has a valid retention label and its retention period has expired.

## Apply a policy manually

1. Choose a noncritical Gmail message or conversation.
2. Apply a valid label such as `Retention/7d`.
3. Confirm the label appears.
4. Run the retention scan.

If the item has not expired under the selected processing mode, it remains active. If it has expired, eligible messages are moved to Trash and ordinary messages appear in the deletion summary.

For short testing periods, remember that the schedule controls when expiration is checked. A `Retention/15min` label does not run the application every 15 minutes.

## Create an automatic Gmail filter

Gmail filters can automatically apply retention labels to future messages.

1. Open Gmail's advanced search options.
2. Enter a sender, recipient, subject, or other search criterion.
3. Select **Create filter**.
4. Select **Apply the label**.
5. Choose a retention label.
6. Optionally apply the filter to matching existing messages.
7. Select **Create filter**.

See [Gmail Filters and Filter Cleanup](Gmail-Filters-and-Filter-Cleanup) for examples and safety guidance.

## Confirm the application is working

After a completed scan, check:

- The card shows **Success** or **Warning** rather than **Error**.
- The Started time, elapsed time, candidate count, and result counts are present.
- Expired labeled messages appear in Trash.
- A deletion summary arrives when ordinary messages were moved.
- Expired Retention Manager notifications, if any, are counted separately as cleaned up.
- The next run appears when the schedule is enabled.

If Gmail quota temporarily pauses the scan, the card explains that it will resume automatically and displays a rounded approximate wait. If a run reaches its safe execution limit, use **Continue Retention Scan** or allow the next scheduled run to resume it.
