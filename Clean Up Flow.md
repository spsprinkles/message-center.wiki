# Clean-Up Flow

The **Clean-Up Flow** is a scheduled Power Automate flow that keeps the Message Center list from growing too large. It finds list items older than the configured retention period and deletes them, so the list keeps performing well and shows only current information.

> **Note:** Before you turn this flow on, make sure the **Message Center ** SPFx app has already been deployed and has created its SharePoint list.

---

## Flow Overview

| Step | Action | Purpose |
|------|--------|---------|
| 1 | **Recurrence** | Starts the flow on a set schedule. |
| 2 | **Get Items** | Gets list items older than the configured retention period. |
| 3 | **Delete Item** | Deletes each item that Get Items returns. |

---

## Recurrence

The **Recurrence** trigger sets how often the flow runs.

- **Default schedule:** Every day at `10:00 PM`.
- **Recommendation:** Run the flow outside business hours so it doesn't affect users or other automated processes.

### To change the schedule

1. Open the flow in Power Automate and select **Edit**.
2. Expand the **Recurrence** trigger.
3. Set **Interval**, **Frequency**, **Time zone** and **At these hours** to the schedule you want.
4. Select **Save**.

> **Tip:** Set the **Time zone** explicitly. If you don't, the trigger runs in UTC, which may not match local business hours.

---

## Get Items

The **Get Items** action gets the list items that are older than the retention period.

### Configuration

| Setting | Value |
|---------|-------|
| **Site Address** | The URL of the SharePoint site where the `Message Center` SPFx app is deployed. |
| **List Name** | The list the `Message Center` SPFx app created. |
| **Filter Query** | Finds items older than **60 days** (default). |

### To change the retention period

The 60-day value is set in the `formatDateTime()` expression inside the **Filter Query**. To change it:

1. Open the **Get Items** action.
2. Find the `formatDateTime()` expression in the **Filter Query** field.
3. Change the number of days in the expression (for example, change `-60` to `-90` to keep items for 90 days).
4. Select **Update**, then **Save** the flow.

Example expression:

```
formatDateTime(addDays(utcNow(), -60), 'yyyy-MM-dd')
```

> **Important:** Use a negative number so the expression counts back from today's date. A positive number points to a future date, and the flow could then delete every item in the list.

> **Note:** By default, **Get Items** returns up to 100 items. If you expect more than that, open the action's **Settings**, turn on **Pagination** and set a **Threshold** that fits your data volume.

---

## Delete Item

The **Delete Item** action deletes each item that **Get Items** returns. Power Automate automatically places it inside an **Apply to each** loop.

### Configuration

| Setting | Value |
|---------|-------|
| **Site Address** | The same SharePoint site URL used in **Get Items**. |
| **List Name** | The same list used in **Get Items**. |
| **Id** | The `ID` dynamic content from the **Get Items** action. |

> **Caution:** Deleted items go to the site's Recycle Bin and can be restored only during the Recycle Bin retention period. Before you turn this flow on in production, run it once and confirm that only the expected items are deleted.

---

## Summary

With the default settings, the Clean-Up Flow runs every night at 10:00 PM and deletes Message Center items older than 60 days. You can change the schedule in the **Recurrence** trigger and the retention period in the **Get Items** filter query.