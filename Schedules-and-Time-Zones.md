Retention Manager uses a managed Apps Script trigger to run scans automatically. The schedule can be created, changed, repaired, or disabled from the Gmail card's **Schedule** page.

## Retention period versus scan frequency

These are separate concepts:

- A retention period determines when a labeled message or thread becomes eligible for Trash.
- A schedule determines when the application checks for eligible items.

A `Retention/12hrs` label does not run the application every 12 hours. If the scan runs daily, eligible items are processed during the first daily scan after the 12-hour period has expired.

## Google trigger windows

Apps Script time-driven triggers do not guarantee an exact minute. The sidebar displays the approximate time range in which Google should run the trigger.

For example, a daily time of 5:00 AM may appear as:

```text
Sep 4, 2026 · 4:45–5:15 AM CDT
Daily at 5:00 AM
```

This is expected behavior. It does not indicate that the schedule is broken.

## Choosing a schedule

Choose a scan frequency based on the shortest retention policy you actually use:

- Monthly or yearly policies usually do not need frequent scans.
- Daily or weekly policies generally work well with a daily scan.
- Hour-based policies may require an interval schedule.
- Minute-based policies are best reserved for controlled testing because Apps Script timing is approximate.

More frequent scans consume more Apps Script and Gmail API quota. Running more often than the retention policies require provides little benefit.

## Initial time zone

When no schedule has been configured, the Gmail add-on uses the time zone provided by Google.

The project manifest uses `Etc/UTC` only as a technical fallback. It is not intended to become every user’s operating time zone.

## Saved time zone

After the schedule is saved, the application uses the selected time zone for:

- Creating the managed trigger
- Displaying last-run and next-run times
- Displaying notification timestamps
- Calendar-day, week, month, and year retention calculations

The time zone remains stable when the user travels. Opening the application in another time zone does not silently change the saved schedule.

## Traveling or moving

Temporary travel normally requires no change. Keeping the saved home time zone prevents schedule and calendar calculations from shifting unexpectedly.

If the move is permanent:

1. Open **Schedule** in the Gmail card.
2. Select the new time zone.
3. Save the schedule.
4. Confirm the next-run range.

## Change the schedule

1. Open **Schedule**.
2. Change the enabled state, frequency, daily run time, or time zone.
3. Select **Save Changes**.

The application replaces its managed trigger only when schedule settings require a change or the current trigger is unhealthy.

## Disable automatic scans

1. Open **Schedule**.
2. Turn off **Enable automatic scans**.
3. Select **Save Changes**.

Disabling the schedule removes the managed time-driven trigger. Settings and Gmail labels remain available, and **Run Retention Scan** can still start a manual scan.

## Repair a schedule

The Schedule page reports duplicate, missing, obsolete, or otherwise unhealthy managed triggers. Select **Repair Schedule** to replace them with one trigger matching the saved configuration.

## Run Retention Scan

**Run Retention Scan** queues a one-time background trigger so the card action does not exceed the shorter execution limit applied to add-on interactions.

The runtime status progresses through states such as Queued, Running, Success, Warning, Error, or Skipped. Refresh the sidebar to see the current elapsed time and result.

The application prevents a second request from starting while another run is queued or running.
