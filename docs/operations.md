# Operations runbook

Step-by-step procedures for day-to-day changes. Each says who does it.

## Add a staff member

*Sheet owner.*

1. `Staff` tab: add `Email`, `Name`, `Role`.
2. `StaffPINs` tab: add `Email` and a new 4–6 digit `PIN` (plain text). Give the PIN to the person face to face.
3. AppSheet: **Users → Share app** with the same email.
4. They install AppSheet, sign in with that Google account, open *Mock Ops Tracker*, and sync.

## Remove a staff member

*Sheet owner. Do it on their last day.*

1. AppSheet: **Users**, remove their email. They can no longer sign in.
2. Reassign their students: in the app as Admin, filter `Students` by `AssignedLead` and change each to another lead (each change is logged). For many rows, change `AssignedLead` in the sheet and add one `AuditLog` row noting the bulk reassignment.
3. Delete their `StaffPINs` row. Keep their `Staff` row (old audit rows and check-ins still refer to it) but set `Role` to `Invigilator`.

## Reset a PIN

*Sheet owner.* Change the `PIN` in `StaffPINs`. The person syncs the app (pull down to refresh) and uses the new PIN.

## Register a student

*Any staff.*

1. **Students → +**. Fill name, phone, exam type, package, start date. `AssignedLead` defaults to you; change it if someone else owns the student.
2. Save. Open the student in **Student cards** and print or send the QR code.

## Renew or extend a package

*The student's lead, or an Admin. Needs your PIN.*

- **Renewal (new package):** change `Package` to the new package and `PackageStart` to today. Used mocks still count, because `MocksUsed` counts every check-in. To start the count from zero, register the renewal as a **new student row** instead, and the old row stays as history.
- **Extension (more days, same package):** move `PackageStart` later by the number of extra days.

Both are logged with before and after values.

## Add or change a package

*Admin.* **Packages** view → add or edit. Do not change `MockLimit` or `ValidityDays` of a package students already hold unless that change should apply to all of them, because it does immediately. To change the offer for new sales only, add a new package and stop selling the old one.

## Fix a wrong check-in

*Sheet owner.* `CheckIns` is add-only in the app, on purpose.

1. In the sheet, find the row in `CheckIns` (filter by `StudentID` and date) and delete it.
2. In `AuditLog`, add a row: `Table` = `CheckIns`, `RecordID` = the `StudentID`, `Action` = `Delete`, `ChangedBy` = your email, `ChangedAt` = now, `Before` = the deleted row's mock type and time, `After` = the reason.
3. Ask staff to sync. `MocksLeft` goes back up by one.

## Read the audit log

*Admin.* **Audit log** view, newest first. Search by `RecordID` (from the student's detail view) to see one student's full history. Each `Update` row shows the old values in `Before` and the new values in `After`.

## Back up

*Sheet owner, monthly.* **File → Make a copy** of the spreadsheet into a dated backup folder. Google Sheets also keeps version history (File → Version history) for restoring a single bad change.

## Restore after a bad change

1. Find the change in `AuditLog` (who, when, before).
2. As Admin in the app, set the fields back to the `Before` values. The restore is itself logged.
3. If many rows are affected, restore the tab from **File → Version history** and add an `AuditLog` row describing the restore.
