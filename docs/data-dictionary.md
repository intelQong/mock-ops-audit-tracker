# Data dictionary

Every table and column. **Source** says who writes the value: *User* (typed in a form), *Init* (initial value when the row is created), *Reset* (initial value re-applied on every edit), *Bot* (written by automation), *Virtual* (computed, not stored in the sheet), *Admin* (edited directly in the sheet by the owner).

## Packages

What a student buys. Edited by Admins only.

| Column | Type | Key | Source | Rule / formula | Notes |
|---|---|---|---|---|---|
| `PackageID` | Text | ✓ | Admin | Required | Short code, e.g. `IELTS-4`. Never rename after students use it |
| `Name` | Text | | Admin | | Shown in dropdowns |
| `ExamType` | Enum `IELTS`, `PTE` | | Admin | Required | Filters the package dropdown on `Students` |
| `MockLimit` | Number | | Admin | Required, > 0 | Mocks included |
| `ValidityDays` | Number | | Admin | Required, > 0 | Days from `PackageStart` to expiry |
| `Price` | Price | | Admin | | Informational only |

## Students

One row per candidate per package purchase.

| Column | Type | Key | Source | Rule / formula | Notes |
|---|---|---|---|---|---|
| `StudentID` | Text | ✓ | Init | `UNIQUEID()`, not editable | Random 8-character ID; this is what the QR encodes |
| `FullName` | Name (label) | | User | Required | |
| `Phone` | Phone | | User | | |
| `Email` | Email | | User | | |
| `ExamType` | Enum `IELTS`, `PTE` | | User | | |
| `Package` | Ref → `Packages` | | User | Valid If `SELECT(Packages[PackageID], [ExamType] = [_THISROW].[ExamType])` | |
| `PackageStart` | Date | | User / Init | Initial `TODAY()` | Day 0 of validity |
| `AssignedLead` | Ref → `Staff` | | User / Init | Initial `USEREMAIL()` | Owns the record; only they (or an Admin) can edit it |
| `ConfirmPIN` | Text | | User, then Bot | See [business rules](business-rules.md#pin-gate) | Blank at rest; Bot 1 clears it after every save |
| `LastEditedBy` | Email | | Reset | `USEREMAIL()`, *Reset on edit* on | Who made the latest change; used by the audit bot |
| `UpdatedAt` | ChangeTimestamp | | Auto | | Device time of the latest change |
| `ExpiryDate` | Date | | Virtual | `[PackageStart] + [Package].[ValidityDays]` | Last day the student can still sit |
| `MocksUsed` | Number | | Virtual | `COUNT([Related CheckIns])` | |
| `MocksLeft` | Number | | Virtual | `[Package].[MockLimit] - [MocksUsed]` | Can show 0 or less |
| `Status` | Enum | | Virtual | `IFS(TODAY() > [ExpiryDate], "Expired", [MocksLeft] <= 0, "Exhausted", TRUE, "Active")` | Expired wins over Exhausted |
| `QRCode` | Image | | Virtual | QR generator URL + `ENCODEURL([StudentID])` | |
| `Related CheckIns` | List | | Virtual | Created by AppSheet from `CheckIns[StudentID]` | |

## CheckIns

One row per mock sat. Adds only.

| Column | Type | Key | Source | Rule / formula | Notes |
|---|---|---|---|---|---|
| `CheckInID` | Text | ✓ | Init | `UNIQUEID()`, hidden | |
| `StudentID` | Ref → `Students` | | User (scan) | Scannable; Valid If in [business rules](business-rules.md#check-in) | |
| `MockType` | Enum | | User | `Full mock`, `Listening`, `Reading`, `Writing`, `Speaking` | Each counts as one mock |
| `CheckedInAt` | DateTime | | Init | `NOW()`, not editable | Device time |
| `CheckedInBy` | Email | | Init | `USEREMAIL()`, not editable | |

## Staff

Read-only in the app. The owner edits it in the sheet.

| Column | Type | Key | Notes |
|---|---|---|---|
| `Email` | Email | ✓ | Must be the Google account they sign in with |
| `Name` | Text | | |
| `Role` | Enum `Admin`, `Lead`, `Invigilator` | | Drives every permission |

## StaffPINs

Read-only. Security filter `[Email] = USEREMAIL()`, so each device holds one row.

| Column | Type | Key | Notes |
|---|---|---|---|
| `Email` | Email | ✓ | Same as `Staff[Email]` |
| `PIN` | Text, hidden | | 4–6 digits stored as plain text (keeps leading zeros) |

## AuditLog

Append-only. Written by bots; owner-only in Sheets; visible to Admins in the app.

| Column | Type | Key | Notes |
|---|---|---|---|
| `LogID` | Text | ✓ | `UNIQUEID()` |
| `Table` | Text | | `Students` or `CheckIns` |
| `RecordID` | Text | | `StudentID` of the affected student |
| `Action` | Enum `Add`, `Update`, `Delete` | | |
| `ChangedBy` | Email | | From `LastEditedBy`, `CheckedInBy` or `USEREMAIL()` |
| `ChangedAt` | DateTime | | Server time when the bot ran (sync time for offline edits) |
| `Before` | LongText | | `Package=…; Start=…; Lead=…; Name=…; Phone=…` |
| `After` | LongText | | Same format; blank for deletes |

## Relationships

| From | To | Cardinality |
|---|---|---|
| `Students[Package]` | `Packages[PackageID]` | many → one |
| `Students[AssignedLead]` | `Staff[Email]` | many → one |
| `CheckIns[StudentID]` | `Students[StudentID]` | many → one |
| `StaffPINs[Email]` | `Staff[Email]` | one → one |
| `AuditLog[RecordID]` | `Students[StudentID]` | many → one (plain text, not a Ref, so log rows survive a delete) |
