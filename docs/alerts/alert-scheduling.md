title: Alert Scheduling
description: Choose on which days and at which hours an alert rule sends notifications

Alert scheduling controls **when an alert rule is allowed to notify you**. You set it per alert rule, on the rule's Schedule tab, as a weekly plan: for each day of the week you choose whether notifications are on all day, off all day, or on only during the time intervals you specify.

By default, every day is set to **All day**, so a new alert rule notifies you at any time.

![Schedule tab of an alert rule: the Timezone label above a list of weekdays, Monday to Friday set to Intervals and Saturday and Sunday set to Inactive all day](/docs/images/alerts/alert-scheduling-week.png)

## What scheduling does and does not do

Scheduling only affects **notifications**. It does not pause the alert rule.

- The alert rule keeps evaluating its condition around the clock.
- If an alert fires outside the schedule, it is still recorded and, for alert rules that belong to an App, still appears in [Alert Events](/docs/alerts/alert-events/). Only the e-mails and [notification hooks](/docs/alerts/alert-notifications/) (Slack, PagerDuty, webhooks, and so on) are skipped.
- Skipped notifications are **not** sent later when the schedule opens again. They are dropped.
- Every notification is checked against the schedule at the time of its own event. This includes "back to normal" (recovery) notifications. If an alert fires at 03:00 outside the schedule and recovers at 10:00 inside it, you receive only the recovery notification.

If you need to stop a Synthetics monitor from running at all, for example during planned maintenance, use [Scheduled Monitor Pauses](/docs/synthetics/scheduled-pauses/) instead.

## Schedule types

Each day of the week has a **Schedule type**:

| Schedule type | Notifications on that day |
|---|---|
| **All day** | Sent at any time. This is the default. |
| **Inactive all day** | Never sent. |
| **Intervals** | Sent only during the time intervals you add for that day. |

![Saturday expanded, with the Schedule type dropdown open showing All day, Inactive all day, and Intervals](/docs/images/alerts/alert-scheduling-schedule-types.png)

To add an interval, expand the day and click **New Interval**, then set the **From** and **To** times. Adding an interval switches the day's Schedule type to **Intervals**. A day can have more than one interval, for example 08:00 - 12:00 and 13:00 - 17:00.

!!! note
    A day set to **Intervals** but with no intervals added sends no notifications, just like **Inactive all day**.

To reuse a day's settings on other days, open the day's **Copy To** menu and pick a day, or pick **All** to copy it to the whole week.

To start over, click **Reset Changes** next to **Schedule** in the alert rule's section list. It sets every day back to **All day**. The button is shown only when at least one day is set to something other than **All day**. Like every other change in the form, the reset takes effect only when you save the alert rule.

## Time zone

The Schedule tab shows the **Timezone** your schedule's times are in. This is the time zone set under **Account > Info**, or your browser's time zone if none is set there.

- The time zone is saved with the alert rule when you save it. If you change your time zone later, existing alert rules keep their old time zone until you edit and save them again.
- If several people edit an alert rule, the schedule uses the time zone of whoever saved it last.
- Schedules follow local wall-clock time, including daylight saving time changes. An interval of 09:00 - 17:00 means 9 AM to 5 PM local time all year.

## How intervals are matched

- **The start time is included, the end time is not.** An interval of 09:00 - 17:00 covers alerts from 09:00:00 up to, but not including, 17:00:00.
- **To run until the end of the day, set the end to 00:00.** For example, 18:00 - 00:00 covers 6 PM until midnight.
- **An interval cannot cross midnight.** The start must come before the end (except for an end of 00:00, described above). For an overnight window, split it across two days. See the overnight example below.

## Examples

### Workdays only, 9 AM to 5 PM

1. On **Monday**, click **New Interval** and set it to **09:00 - 17:00**.
2. Use Monday's **Copy To > All** to copy it to every day.
3. Set **Saturday** to **Inactive all day**, then use Saturday's **Copy To > Sunday**.

![Monday expanded with the interval 09:00 to 17:00 and the Copy To menu open, listing All and each other weekday](/docs/images/alerts/alert-scheduling-copy-to.png)

The result is the schedule shown at the top of this page.

### Quiet nights

To receive notifications every day from 7 AM to 10 PM only:

1. On **Monday**, click **New Interval** and set it to **07:00 - 22:00**.
2. Use **Copy To > All**.

### Overnight on-call window, 10 PM to 6 AM

Because an interval cannot cross midnight, give each day two intervals: one for the early morning and one for the late evening.

1. On **Monday**, click **New Interval** twice and set the intervals to **00:00 - 06:00** and **22:00 - 00:00**.
2. Use **Copy To > All**.

This covers every night from 10 PM to 6 AM.

### Weekends only

1. Set **Monday** to **Inactive all day** and use **Copy To > All**.
2. Set **Saturday** and **Sunday** to **All day**.

## Related

- [Alert Notifications](/docs/alerts/alert-notifications/): where notifications are sent
- [Alert Recipients](/docs/alerts/alert-recipients/): who receives them
- [Alert Events](/docs/alerts/alert-events/): every triggered alert, notified or not
- [Scheduled Monitor Pauses](/docs/synthetics/scheduled-pauses/): stop Synthetics monitors from running during a time window
