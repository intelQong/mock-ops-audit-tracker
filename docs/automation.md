# Automation

Four bots, all in **Automation → Bots**. Bots run on AppSheet's servers as the app owner, so they can write to tabs that are protected from everyone else.

## Summary

| Bot | Event | Condition | Steps |
|---|---|---|---|
| 1. Audit student changes | Data change · `Students` · Adds and Updates | `OR(ISBLANK([_THISROW_BEFORE].[StudentID]), ISNOTBLANK([ConfirmPIN]))` | Add `AuditLog` row → set `ConfirmPIN` = `""` |
| 2. Audit student deletes | Data change · `Students` · Deletes only | none | Add `AuditLog` row |
| 3. Audit check-ins | Data change · `CheckIns` · Adds only | none | Add `AuditLog` row |
| 4. Expiry alerts | Schedule · daily 08:00 · Asia/Dhaka · for each row in `Students` | `AND([Status] = "Active", [ExpiryDate] >= TODAY(), [ExpiryDate] <= TODAY() + 3)` | Email `[AssignedLead]` |

Full step values are in the [build guide, Step 6](../README.md#step-6--audit-trail-bots).

## Why Bot 1 has a condition

Bot 1 ends by blanking `ConfirmPIN`. That is itself an update to `Students`, which would fire Bot 1 again and log a second, empty "Update". The condition lets through:

- **adds**: `[_THISROW_BEFORE].[StudentID]` is blank only for a new row;
- **user edits**: a user edit always carries a PIN, because the PIN is required on every edit.

The bot's own clearing update has a blank PIN and is not a new row, so it is skipped. Keep both steps in **one** bot, in this order. If they were separate bots, the clearing bot could run first and the audit bot would then skip the real edit.

## Why `ChangedBy` uses `[LastEditedBy]`

`LastEditedBy` has *Reset on edit* on, so the editing device writes the editor's email into the row itself. The bot copies a value that arrived with the change, so it does not depend on whose identity the server uses while the bot runs. Deletes have no edited row, so Bot 2 uses `USEREMAIL()`.

## The Before / After format

```
CONCATENATE("Package=", [_THISROW_BEFORE].[Package],
            "; Start=", [_THISROW_BEFORE].[PackageStart],
            "; Lead=",  [_THISROW_BEFORE].[AssignedLead],
            "; Name=",  [_THISROW_BEFORE].[FullName],
            "; Phone=", [_THISROW_BEFORE].[Phone])
```

To track another column, add `"; Label=", [_THISROW_BEFORE].[Column]` to **Before** and the same with `[_THISROW]` to **After**, in Bots 1 and 2. Old log rows keep the old format; that is expected.

## Expiry alert email

- To: `[AssignedLead]`
- Subject: `<<[FullName]>>: package expires <<[ExpiryDate]>>`
- Body:

```
<<[FullName]>> (<<[ExamType]>>, <<[Package].[Name]>>) has <<[MocksLeft]>> mock(s) left.
The package expires on <<[ExpiryDate]>>.
Book the remaining mocks or offer a renewal.
```

A student gets up to four reminders (3, 2, 1 and 0 days before). To send only one, change the condition to `[ExpiryDate] = TODAY() + 3`.

## Monitoring

- **Manage → Monitor → Automation monitor**: every bot run, with success or the error. Check it weekly, and after any change to a bot or a column a bot uses.
- **Manage → Monitor → Audit history**: AppSheet's own log of syncs and changes per user. Use it to cross-check `AuditLog` when a record's history is disputed.
- A failed bot run means a change without an audit row. Find the change in Audit history and add the missing `AuditLog` row by hand in the sheet, with `ChangedBy` set to the real editor and a note in `After`.

## Adding a bot

1. Give it a precise condition. A data-change bot with no condition fires on every change to the table, including other bots' changes.
2. If it updates the same table it listens to, guard against firing itself (see Bot 1).
3. Test it in a copy of the app, then watch the Automation monitor for a day after going live.
