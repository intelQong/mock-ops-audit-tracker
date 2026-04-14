# Security model

## Who can do what

| Action | Invigilator | Lead | Admin | Sheet owner |
|---|---|---|---|---|
| Sign in to the app | ✓ | ✓ | ✓ | ✓ |
| Check a student in | ✓ | ✓ | ✓ | ✓ |
| See all students | ✓ | ✓ | ✓ | ✓ |
| Register a new student | ✓ | ✓ | ✓ | ✓ |
| Edit a student (with own PIN) | own assigned only | own assigned only | all | sheet |
| Delete a student | — | — | ✓ | sheet |
| See the audit log | — | — | ✓ | ✓ |
| Edit the audit log | — | — | — | ✓ (protected range) |
| Edit packages | — | — | ✓ | ✓ |
| Manage staff and PINs | — | — | — | ✓ |

Roles come from `Staff[Role]`. Someone who is not shared on the app cannot sign in at all.

## Layers

1. **Authentication**: AppSheet *Require Sign-In* with Google. The app is shared only with the staff email list.
2. **Data the device receives**: the security filter on `StaffPINs` (`[Email] = USEREMAIL()`) keeps other people's PINs off the device entirely.
3. **What the user can change**: table update modes, `Editable If` per column, and view `Show If` for the Admin-only views.
4. **Proof of presence**: the PIN on every edit, so an unlocked phone left on the desk is not enough.
5. **Accountability**: the audit log, plus AppSheet's own Audit history.
6. **The sheet itself**: shared with nobody; `AuditLog`, `Staff` and `StaffPINs` are protected ranges, owner only.

## Personal data

- Stored: name, phone, email, exam type, package, check-in history. No ID documents, no payment details, no scores.
- The QR code contains only the random `StudentID`. Losing a student card does not reveal who the student is.
- The external QR generator receives only `StudentID`. To remove that dependency, see [Known limits](../README.md#known-limits).
- Retention: delete or anonymise students a fixed time after their last mock (for example 12 months). An Admin deletes the record in the app so the delete is audit-logged.

## Risks and how they are handled

| Risk | Handling | Remaining gap |
|---|---|---|
| Staff edits a record they don't own | `Editable If` | The owner can still edit the sheet directly, which is not logged by the bots (Google Sheets version history still shows it) |
| Unlocked phone used by someone else | PIN on every edit | Check-ins need no PIN, by design, to keep the queue fast |
| Audit log altered | Protected range; no edit actions in the app | The sheet owner can edit it. Keep the owner account separate from daily staff accounts |
| PIN leaked | Each person sees only their own PIN | PINs are plain text in the sheet; AppSheet has no hashing. Rotate on any suspicion |
| Leaver keeps access | Offboarding steps in the [runbook](operations.md#remove-a-staff-member) | Access remains until someone runs the steps |
| Wrong device clock | Validation uses the device date | Keep automatic time on all devices |

## Review checklist (quarterly)

- [ ] App's shared users = `Staff` tab = people who still work there.
- [ ] Sheet sharing list is empty; protected ranges still in place.
- [ ] Automation monitor shows no failed runs, or each one was handled.
- [ ] PINs rotated for anyone who left or reported a problem.
- [ ] Old students deleted or anonymised under the retention rule.
