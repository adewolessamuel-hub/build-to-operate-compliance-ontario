# Expiry reminders by email and Outlook calendar (Microsoft 365 / Power Automate)

This guide sets up a **daily Power Automate flow** that reads the construction Tracker. It does three things:

| When | What happens |
|---|---|
| **90 days** before expiry | Email to the owner: "1st reminder: plan the renewal". Outlook calendar events are created for the 60-day, 30-day and expiry dates. |
| **60 days** before expiry | Email: "2nd reminder: book the renewal" |
| **30 days** before expiry | Email: "3rd reminder: final, renew now" |
| **Every day after expiry** until it is renewed | Email marked **High importance**: "OVERDUE: renew now and stop affected work" |
| Every morning | An optional digest of everything due within 90 days or overdue, sent to the compliance or project manager |

Reminders cover every Tracker row with an expiry date: worker tickets, WSIB clearances, permits, insurance certificates and locates.

## What you need

- Microsoft 365 work or school account with Power Automate. The connectors used (Excel Online (Business), Office 365 Outlook) are standard ones.
- The Tracker workbook saved in **OneDrive for Business or SharePoint**.
- On the Tracker sheet, the data is an Excel table called **`tblTracker`**. It is already set up in the workbook; do not rename it or its columns.
- An **Owner email** for every row you want reminders for.

### Why the flow calculates the dates itself

The workbook's flags use `TODAY()`, which only updates when someone opens the file. The flow instead works out days to expiry each morning from the **Expiry used** column, so reminders go out on time even if nobody opens the workbook.

## Build the flow

**Create:** Power Automate → *Create* → *Scheduled cloud flow*. Name it `Daily compliance expiry reminders`. Set it to run every **1 day**, starting tomorrow at **07:00**, time zone **(UTC-05:00) Eastern Time**.

### Step 1: Initialize a variable (for the digest)
- Name `DigestRows`, type **Array**, value `[]`

### Step 2: List rows present in a table (Excel Online (Business))
- Location and Document Library: where the workbook is saved
- File: `Ontario_Construction_Compliance_Register_….xlsx`
- Table: `tblTracker`
- Show advanced options → **DateTime Format: ISO 8601**
- Settings (… menu) → **Pagination: On, threshold 1000**, if the Tracker has more than 256 rows

### Step 3: Filter array (keep rows that have an expiry and are in force)
- From: `value` (from Step 2)
- Edit in advanced mode:
```
@and(not(empty(item()?['Expiry used'])), equals(item()?['Status'], 'Issued / complete'))
```

### Step 4: Apply to each, using the output of Filter array

**4a. Compose: name it `DaysLeft`**
```
div(sub(ticks(item()?['Expiry used']), ticks(startOfDay(convertFromUtc(utcNow(), 'Eastern Standard Time')))), 864000000000)
```

**4b. Compose: name it `ExpiryText`**
```
formatDateTime(item()?['Expiry used'], 'MMMM d, yyyy')
```

**4c. Condition: is there an owner email?** `item()?['Owner email']` *is not equal to* (leave the value blank).

If yes, add a **Switch** on `outputs('DaysLeft')`:

| Case | Action: Send an email (V2) |
|---|---|
| **Equals 90** | To: `Owner email`. Subject: `1st reminder (90 days): @{item()?['Item']} - @{item()?['Holder (company / worker)']} expires @{outputs('ExpiryText')}`. Body: the row's `Reminder text (auto)`, plus `Register ID`, `Requirement (from Register)`, `Evidence location` and "Plan the renewal." |
| **Equals 60** | Same, with subject `2nd reminder (60 days): …` and "Book the renewal." |
| **Equals 30** | Same, with subject `3rd reminder (30 days) - FINAL: …` and "Renew now." Importance: **High**. |
| **Default** | Leave empty. Overdue items are handled in 4d. |

**4d. Condition: overdue?** `outputs('DaysLeft')` *is less than* `0`.
- If yes, **Send an email (V2)**
  - To: `Owner email`
  - Cc: the project or compliance manager
  - Importance: **High**
  - Subject: `OVERDUE: @{item()?['Item']} - @{item()?['Holder (company / worker)']} expired @{outputs('ExpiryText')}`
  - Body: "This item expired @{mul(outputs('DaysLeft'), -1)} days ago and has not been renewed. Stop the affected work until renewed proof is on file, then update the Tracker." This repeats every morning until the row is updated.

**4e. Condition: create the calendar events once.** All three must be true:
- `outputs('DaysLeft')` *is less than or equal to* `90`
- `outputs('DaysLeft')` *is greater than or equal to* `0`
- `item()?['Calendar events created']` *is not equal to* `Yes`

If yes, add three **Create event (V4)** actions in Office 365 Outlook, each with:
- Calendar: `Calendar`
- Time zone: `(UTC-05:00) Eastern Time`
- Required attendees: `Owner email`, so the owner gets the invitation in their own calendar
- Reminder: 15 minutes

| Event | Subject | Start | End |
|---|---|---|---|
| 1 | `60 days left: renew @{item()?['Item']} - @{item()?['Holder (company / worker)']}` | `addDays(item()?['Expiry used'], -60, 'yyyy-MM-ddT09:00:00')` | same date at `09:30:00` |
| 2 | `30 days left (final): renew …` | `addDays(item()?['Expiry used'], -30, 'yyyy-MM-ddT09:00:00')` | same date at `09:30:00` |
| 3 | `EXPIRES TODAY: …` | `formatDateTime(item()?['Expiry used'], 'yyyy-MM-ddT09:00:00')` | same date at `09:30:00` |

If the item was entered with fewer than 60 days left, wrap events 1 and 2 in a condition so they are only created for dates still in the future.

Then **Update a row** (Excel Online (Business)) with:
- Table: `tblTracker`
- Key Column: `Row key`
- Key Value: `@{item()?['Row key']}`
- Calendar events created: `Yes`

**4f. Append to array variable: `DigestRows`.** Only when `DaysLeft` ≤ 90. Value:
```
{
  "Item": "@{item()?['Item']}",
  "Holder": "@{item()?['Holder (company / worker)']}",
  "Owner": "@{item()?['Owner (role)']}",
  "Expires": "@{outputs('ExpiryText')}",
  "Days left": @{outputs('DaysLeft')}
}
```

### Step 5: Daily digest (after the loop)
1. **Condition:** `length(variables('DigestRows'))` *is greater than* `0`
2. **Create HTML table:** From `variables('DigestRows')`
3. **Send an email (V2)** to the project or compliance manager:
   - Subject: `Compliance digest - @{length(variables('DigestRows'))} items due within 90 days or overdue`
   - Body: the HTML table

### Optional: rows marked "Expired" without a date
Add a second Filter array on `value` with `@equals(item()?['Status'], 'Expired')`. Then send the same daily overdue email for each row it returns.

## Test it

1. Add a test row to the Tracker with:
   - Status `Issued / complete`
   - Expiry on document **exactly 90 days from today**
   - Your own email as Owner email
2. In Power Automate, select **Test → Manually**.

You should receive:
- the 90-day email
- three Outlook invitations, dated 60 days before expiry, 30 days before expiry and on the expiry date
- the digest

**Calendar events created** should change to `Yes`. Run the test again and no duplicate events should be created.

3. Change the expiry date to yesterday and run the test again. You should receive the OVERDUE email.

## How the workbook helps

The Tracker shows the same logic for anyone reading the file:
- **Reminder stage:** 1st (90 days), 2nd (60 days), 3rd (30 days), or "Overdue - remind daily"
- **Next reminder date**
- **Send reminder today?**
- **Reminder text (auto):** the drafted email body

These columns let a manager check at a glance what the flow will send.
