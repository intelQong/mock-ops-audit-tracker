# Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Scan says "Blocked: package Expired" but the student says they paid for longer | Wrong `PackageStart` or wrong `Package` | Lead checks the record and corrects it (logged); see [renew or extend](operations.md#renew-or-extend-a-package) |
| Scan says "Blocked … Exhausted" one mock early | A duplicate or wrong check-in counted | Check the student's `Related CheckIns`; [fix a wrong check-in](operations.md#fix-a-wrong-check-in) |
| "Already checked in for this mock today" for a genuine second sitting | Same mock type twice in one day is blocked by design | Pick the right `MockType`, or have an Admin add the row in the sheet with an `AuditLog` note |
| Scan fills nothing / "not a valid value" | QR from an old card of a deleted student, or a QR not made by this app | Find the student by name; reprint their card |
| Barcode icon missing on `StudentID` | *Scannable* is off, or the form is open in a desktop browser without a camera | Turn on *Scannable*; check in from the phone app |
| "Wrong PIN" with the right PIN | The device hasn't synced since the PIN changed, or the `PIN` cell lost a leading zero | Sync; make sure the `StaffPINs[PIN]` column is formatted as plain text |
| Lead can't edit their own student | `AssignedLead` is not exactly their sign-in email, or `Staff[Email]` differs in case or spaces | Correct the email in `Staff` and on the student |
| Admin sees the student but no Delete action | `Staff[Role]` isn't exactly `Admin`, or the update-mode expression is missing | Fix the role value; re-check Data → Tables → Students |
| Edit saved but no `AuditLog` row | The device hasn't synced yet, or Bot 1 failed | Sync; then check Automation monitor ([monitoring](automation.md#monitoring)) |
| Two `AuditLog` rows for one edit | Bot 1's condition removed, or the PIN-clear step was moved to another bot | Restore the condition and the step order ([why](automation.md#why-bot-1-has-a-condition)) |
| `ConfirmPIN` still has a value in the sheet | Bot 1's second step failed | Clear it by hand; check Automation monitor |
| No expiry emails | Bot 4 paused, wrong time zone, or `AssignedLead` email invalid | Check the bot's schedule and time zone (Asia/Dhaka) and the monitor |
| Status differs between two phones | One phone has an old sync or a wrong date | Sync both; set automatic date and time |
| Sync takes more than 10 seconds | Sheet has grown large | Archive old check-ins to a separate file, or move to AppSheet Database ([capacity](architecture.md#capacity)) |
| New column doesn't appear in the app | AppSheet hasn't re-read the sheet structure | Data → Tables → *table* → **Regenerate structure**, then re-apply the column settings it resets |

## Before asking for help

Collect: the student's `StudentID`, the staff email, the time, the exact error text, and the matching rows from `AuditLog` and Automation monitor.
