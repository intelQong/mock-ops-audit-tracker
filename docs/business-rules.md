# Business rules

Each rule: what it means in plain words, the expression that enforces it, where it lives, and the edge cases.

## Package status

**Rule:** a package is *Active* until its expiry date has passed or its mocks are used up.

- Where: `Students[Status]` (virtual column).
- Expression: `IFS(TODAY() > [ExpiryDate], "Expired", [MocksLeft] <= 0, "Exhausted", TRUE, "Active")`
- `ExpiryDate` = `[PackageStart] + [Package].[ValidityDays]`. A 30-day package started on 1 April expires on 1 May, so the student can still sit on 1 May; it is refused on 2 May (`TODAY() > [ExpiryDate]`).
- Edge cases:
  - Changing `Package` or `PackageStart` recalculates status at once, and the change is audit-logged. This is how a package is renewed or extended (see the [runbook](operations.md#renew-or-extend-a-package)).
  - `TODAY()` is the device's date. A device with the wrong date gets the wrong status; keep device time automatic.

## Check-in

**Rule:** a student can sit a mock only while their package is Active, and only once per mock type per day.

- Where: `CheckIns[StudentID]` → Valid If.

```
AND(
  [StudentID].[Status] = "Active",
  ISBLANK(
    FILTER("CheckIns",
      AND([StudentID] = [_THISROW].[StudentID],
          DATE([CheckedInAt]) = TODAY(),
          [MockType] = [_THISROW].[MockType],
          [CheckInID] <> [_THISROW].[CheckInID]))
  )
)
```

- Error text: the *Invalid value error* expression in the build guide, which shows the status, expiry date and mocks left.
- Edge cases:
  - A student on their last mock is Active, so the check-in is allowed; afterwards `MocksLeft` = 0 and the next scan is refused as *Exhausted*.
  - Two devices checking in the same student offline at the same moment can both succeed, because neither has seen the other's row. The audit log shows both; the runbook covers [removing a duplicate](operations.md#fix-a-wrong-check-in).
  - The scan fills a Ref, so a QR from another app or a deleted student shows "not a valid value" and is refused.

## Edit rights

**Rule:** after a student is created, only their assigned lead or an Admin can change the record.

- Where: Editable If on `FullName`, `Phone`, `Email`, `ExamType`, `Package`, `PackageStart`, `AssignedLead`.

```
OR(
  NOT(IN([StudentID], Students[StudentID])),
  [AssignedLead] = USEREMAIL(),
  LOOKUP(USEREMAIL(), "Staff", "Email", "Role") = "Admin"
)
```

- The first line is true only while a new row is being added, so whoever registers a student can fill the form.
- Reassigning a student: the current lead or an Admin changes `AssignedLead`. After saving, the old lead can no longer edit.

<a id="pin-gate"></a>

## PIN gate

**Rule:** every edit to an existing student needs the editor's own PIN.

| Setting on `Students[ConfirmPIN]` | Expression |
|---|---|
| Show If | `IN([StudentID], Students[StudentID])` |
| Required If | `IN([StudentID], Students[StudentID])` |
| Valid If | `[_THIS] = LOOKUP(USEREMAIL(), "StaffPINs", "Email", "PIN")` |
| Invalid value error | `Wrong PIN` |

- The lookup can only find the user's own PIN, because the security filter means the device holds no other `StaffPINs` row.
- Bot 1 blanks `ConfirmPIN` straight after the save, so the PIN does not stay in `Students`.
- New students do not ask for a PIN: creating a record is logged as an `Add`, and nothing existed to be tampered with.

## Deletes

**Rule:** only Admins can delete a student.

- Where: `Students` → Are updates allowed? (expression form)

```
IF(LOOKUP(USEREMAIL(), "Staff", "Email", "Role") = "Admin",
   "ALL_CHANGES", "ADDS_AND_UPDATES")
```

- Every delete is logged by Bot 2 with the full "before" values.
- Prefer moving a student to an expired state (set `PackageStart` in the past) over deleting, so their check-in history stays linked.

## Changing a rule safely

1. Change it in a copy of the app first (Manage → Versions → Copy app), pointed at a copy of the sheet.
2. Run the [test checklist](../README.md#test-checklist).
3. Make the same change in the live app, and note it in the app description with the date.
