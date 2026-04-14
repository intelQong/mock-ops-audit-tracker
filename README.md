<div align="center">

# IELTS/PTE Mock Operations & Audit Tracker

**A no-code operations app for running mock exams: QR check-in, automatic package expiry, PIN-protected edits tied to each student's assigned lead, and an audit trail of every change.**

`Google AppSheet` · `Google Sheets` · `AppSheet Automation (bots)` · `No-Code`

[Case study](#case-study) · [Architecture](#architecture) · [Data model](#data-model) · [Build it step by step](#build-guide) · [Test checklist](#test-checklist) · [Limits](#known-limits) · [Technical docs](docs/README.md)

</div>

---

## Case study

### The problem

A mock-exam desk sells IELTS and PTE mock **packages**: a number of mocks that must be used before a date. Run from a paper register and a shared spreadsheet, three things go wrong:

1. **Check-in is slow and error-prone.** Staff search names by hand while a queue forms, and pick the wrong "Rahman".
2. **Expired or used-up packages still sit exams.** Nobody checks the expiry date or mock count at the door.
3. **Records change with no owner and no history.** Anyone with the sheet can change a package or a date, and nobody can say who did it or what it was before.

### The approach

Keep the spreadsheet the team already trusts as the database, and put a controlled app in front of it.

| Problem | Control in the app |
|---|---|
| Slow, wrong check-in | Every student gets a **QR code**; the check-in form scans it, so the right record opens in one scan |
| Expired packages still sit | The check-in **refuses** a student whose package is expired or used up, with the reason on screen |
| Anyone can edit anything | Only the student's **assigned lead** (or an admin) can edit, and every save needs that staff member's **PIN** |
| No history | A bot writes an **audit log** row (who, when, before, after) on every add, edit and delete |

### Why no-code

- The data already lived in Google Sheets; AppSheet reads it in place, so there was no migration.
- Staff sign in with their Google accounts; no passwords to manage.
- The app runs on the phones and laptops the desk already had, with an offline-capable mobile app and the camera as the QR scanner.
- No server to host, patch or pay for.

---

## Architecture

```mermaid
flowchart LR
    subgraph Desk["Mock desk (phones / laptops)"]
        S[Staff<br/>Google sign-in]
        C[Camera<br/>QR scan]
    end
    subgraph AppSheet["Google AppSheet app"]
        V[Views<br/>Check-in · Students · Audit]
        R[Rules<br/>Valid_If · Editable_If · Security filters]
        B[Bots<br/>Audit log · PIN clear · Expiry alerts]
    end
    subgraph Sheets["Google Sheets (one file)"]
        T1[(Students)]
        T2[(Packages)]
        T3[(CheckIns)]
        T4[(Staff)]
        T5[(StaffPINs)]
        T6[(AuditLog)]
    end
    S --> V
    C --> V
    V --> R --> Sheets
    Sheets -- data change / schedule --> B
    B --> T6
    B -- email --> S
```

## Data model

```mermaid
erDiagram
    PACKAGES ||--o{ STUDENTS : "bought as"
    STAFF ||--o{ STUDENTS : "assigned lead of"
    STUDENTS ||--o{ CHECKINS : "sits"
    STAFF ||--|| STAFFPINS : "has"
    STUDENTS ||--o{ AUDITLOG : "changes logged in"

    PACKAGES { text PackageID PK
               enum ExamType
               number MockLimit
               number ValidityDays }
    STUDENTS { text StudentID PK
               ref Package FK
               date PackageStart
               email AssignedLead FK
               text ConfirmPIN }
    CHECKINS { text CheckInID PK
               ref StudentID FK
               datetime CheckedInAt
               email CheckedInBy }
    STAFF    { email Email PK
               enum Role }
    STAFFPINS { email Email PK
                text PIN }
    AUDITLOG { text LogID PK
               text RecordID
               enum Action
               email ChangedBy
               longtext Before
               longtext After }
```

---

<a id="build-guide"></a>

## Build it step by step

The guide rebuilds the whole app from an empty Google Drive. Table and column names below are the ones the expressions use; keep them identical or update the expressions to match. No student data is included anywhere in this repository.

### Step 1 — Create the Google Sheet

Create one spreadsheet called `Mock Ops Tracker` with six tabs. Row 1 of each tab holds these headers, exactly (or import the CSV files in [`templates/`](templates), one per tab: File → Import → Insert new sheet):

| Tab | Row-1 headers |
|---|---|
| `Packages` | `PackageID` `Name` `ExamType` `MockLimit` `ValidityDays` `Price` |
| `Students` | `StudentID` `FullName` `Phone` `Email` `ExamType` `Package` `PackageStart` `AssignedLead` `ConfirmPIN` `LastEditedBy` `UpdatedAt` |
| `CheckIns` | `CheckInID` `StudentID` `MockType` `CheckedInAt` `CheckedInBy` |
| `Staff` | `Email` `Name` `Role` |
| `StaffPINs` | `Email` `PIN` |
| `AuditLog` | `LogID` `Table` `RecordID` `Action` `ChangedBy` `ChangedAt` `Before` `After` |

Then:

1. Add your packages to `Packages`, for example `IELTS-4 | IELTS 4 Mocks | IELTS | 4 | 30 | 4000`.
2. Add every staff member to `Staff` with `Role` = `Admin`, `Lead` or `Invigilator`, and one row per person in `StaffPINs` (store PINs as text so leading zeros survive: Format → Number → Plain text).
3. **Protect the tabs** (Data → Protect sheets and ranges): `AuditLog`, `StaffPINs` and `Staff` editable by the sheet owner only. The AppSheet app writes as the owner, so the app still works, but nobody can quietly edit the log or read PINs in the sheet.
4. Share the spreadsheet with **nobody** else. Staff use the app, not the sheet.

### Step 2 — Create the AppSheet app

1. In the spreadsheet: **Extensions → AppSheet → Create an app**. AppSheet opens with `Packages` as the first table.
2. **Data → Tables → + Add table**, and add the other five tabs from the same spreadsheet.
3. Set each table's **"Are updates allowed?"**:

| Table | Updates allowed |
|---|---|
| `Packages` | Updates (Admins edit it; see Step 7) |
| `Students` | Adds, Updates, Deletes |
| `CheckIns` | Adds only |
| `Staff` | Read-only |
| `StaffPINs` | Read-only |
| `AuditLog` | Adds only (only the bot adds rows; no view offers an Add button) |

### Step 3 — Configure the columns

Open **Data → Columns** for each table. Anything not listed keeps AppSheet's guess.

**Packages**

| Column | Type | Settings |
|---|---|---|
| `PackageID` | Text | Key |
| `ExamType` | Enum | Values `IELTS`, `PTE` |
| `MockLimit`, `ValidityDays` | Number | Required |
| `Price` | Price | |

**Staff** — `Email` Email, Key · `Role` Enum `Admin`, `Lead`, `Invigilator`. **StaffPINs** — `Email` Email, Key · `PIN` Text, *Show?* off.

**Students**

| Column | Type | Settings |
|---|---|---|
| `StudentID` | Text | Key · Initial value `UNIQUEID()` · Editable off |
| `FullName` | Name | Label · Required |
| `Phone` | Phone | |
| `Email` | Email | |
| `ExamType` | Enum | `IELTS`, `PTE` |
| `Package` | Ref → `Packages` | Required · Valid If `SELECT(Packages[PackageID], [ExamType] = [_THISROW].[ExamType])` |
| `PackageStart` | Date | Initial value `TODAY()` |
| `AssignedLead` | Ref → `Staff` | Required · Initial value `USEREMAIL()` |
| `ConfirmPIN` | Text | See Step 5 |
| `LastEditedBy` | Email | Initial value `USEREMAIL()` · **Reset on edit** on · Editable off |
| `UpdatedAt` | ChangeTimestamp | Editable off |

Add these **virtual columns** to `Students` (Data → Columns → + Add virtual column):

| Virtual column | Type | App formula |
|---|---|---|
| `ExpiryDate` | Date | `[PackageStart] + [Package].[ValidityDays]` |
| `MocksUsed` | Number | `COUNT([Related CheckIns])` |
| `MocksLeft` | Number | `[Package].[MockLimit] - [MocksUsed]` |
| `Status` | Enum (`Active`, `Expired`, `Exhausted`) | `IFS(TODAY() > [ExpiryDate], "Expired", [MocksLeft] <= 0, "Exhausted", TRUE, "Active")` |
| `QRCode` | Image | `CONCATENATE("https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=", ENCODEURL([StudentID]))` |

`[Related CheckIns]` is created automatically once `CheckIns[StudentID]` is a Ref (next table). The QR encodes only the random `StudentID`, never a name or phone number.

**CheckIns**

| Column | Type | Settings |
|---|---|---|
| `CheckInID` | Text | Key · Initial value `UNIQUEID()` · Show off |
| `StudentID` | Ref → `Students` | Required · **Scannable** on · **Is a part of?** off |
| `MockType` | Enum | `Full mock`, `Listening`, `Reading`, `Writing`, `Speaking` |
| `CheckedInAt` | DateTime | Initial value `NOW()` · Editable off |
| `CheckedInBy` | Email | Initial value `USEREMAIL()` · Editable off |

**AuditLog** — `LogID` Text, Key, Initial value `UNIQUEID()` · `Action` Enum `Add`, `Update`, `Delete` · `ChangedAt` DateTime · `Before`, `After` LongText.

### Step 4 — QR check-in with package enforcement

1. On `CheckIns[StudentID]` set **Valid If**:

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

   This blocks an expired or used-up package, and a second check-in for the same mock on the same day.

2. Set **Invalid value error** so the invigilator sees why:

   ```
   IF([StudentID].[Status] <> "Active",
      CONCATENATE("Blocked: package ", [StudentID].[Status],
                  " (expiry ", TEXT([StudentID].[ExpiryDate], "DD MMM YYYY"),
                  ", mocks left ", [StudentID].[MocksLeft], ")"),
      "Already checked in for this mock today")
   ```

3. **UX → Views → + New view**: name `Check-in`, For this data `CheckIns`, View type **form**, Position **first**. In its options turn on **Auto save** and **Auto re-open**, so the form clears itself for the next student after each scan.
4. On the phone, tapping the `StudentID` field shows a barcode icon; scanning a student's QR fills it. A valid scan saves straight away; a blocked one shows the error above.

**Printing QR cards:** **UX → Views → + New view** `Student cards`, data `Students`, type **deck**, primary header `FullName`, secondary `ExamType`, image `QRCode`. Open a student, print or send the image.

### Step 5 — PIN-protected edits tied to the assigned lead

1. Who may edit: on every editable `Students` column (`FullName`, `Phone`, `Email`, `ExamType`, `Package`, `PackageStart`, `AssignedLead`) set **Editable If**:

   ```
   OR(
     NOT(IN([StudentID], Students[StudentID])),
     [AssignedLead] = USEREMAIL(),
     LOOKUP(USEREMAIL(), "Staff", "Email", "Role") = "Admin"
   )
   ```

   The first line keeps new rows editable while they are being added; after that only the assigned lead or an admin can change them.

2. Who sees which PIN: **Security → Security filters → StaffPINs**: `[Email] = USEREMAIL()`. Each device only ever downloads its own user's PIN row.
3. The PIN gate: on `Students[ConfirmPIN]`

   - **Show If**: `IN([StudentID], Students[StudentID])` (only when editing an existing record)
   - **Required If**: `IN([StudentID], Students[StudentID])`
   - **Valid If**: `[_THIS] = LOOKUP(USEREMAIL(), "StaffPINs", "Email", "PIN")`
   - **Invalid value error**: `Wrong PIN`
   - **Display name**: `Your PIN to save`

   An edit cannot be saved without the signed-in staff member's own PIN, so a phone left unlocked on the desk is not enough to change a record.
4. Step 6 clears the PIN from the row straight after the save, so it never stays in `Students`.
5. **Deletes:** **Data → Tables → Students → "Are updates allowed?"**, switch to the expression form and use:

   ```
   IF(LOOKUP(USEREMAIL(), "Staff", "Email", "Role") = "Admin",
      "ALL_CHANGES", "ADDS_AND_UPDATES")
   ```

### Step 6 — Audit trail bots

**Automation → Bots → + New bot**.

**Bot 1: `Audit student changes`**

1. **Event**: Data change · Table `Students` · **Adds and Updates**.
   **Condition**: `OR(ISBLANK([_THISROW_BEFORE].[StudentID]), ISNOTBLANK([ConfirmPIN]))`
   (a new record, or a user edit that carried a PIN — this skips the bot's own PIN-clearing update below, so nothing is logged twice).
2. **Step 1 — Run a data action → Add new rows** to `AuditLog`:

   | Column | Value |
   |---|---|
   | `Table` | `"Students"` |
   | `RecordID` | `[StudentID]` |
   | `Action` | `IF(ISBLANK([_THISROW_BEFORE].[StudentID]), "Add", "Update")` |
   | `ChangedBy` | `[LastEditedBy]` |
   | `ChangedAt` | `NOW()` |
   | `Before` | `CONCATENATE("Package=", [_THISROW_BEFORE].[Package], "; Start=", [_THISROW_BEFORE].[PackageStart], "; Lead=", [_THISROW_BEFORE].[AssignedLead], "; Name=", [_THISROW_BEFORE].[FullName], "; Phone=", [_THISROW_BEFORE].[Phone])` |
   | `After` | the same expression with `[_THISROW]` instead of `[_THISROW_BEFORE]` |

3. **Step 2 — Run a data action → Set row values**: `ConfirmPIN` = `""`.

**Bot 2: `Audit student deletes`** — Event: Data change · `Students` · **Deletes only**. One step, Add new rows to `AuditLog`: `Action` = `"Delete"`, `ChangedBy` = `USEREMAIL()`, `Before` = the `CONCATENATE` from Bot 1 with `[_THISROW]`, `After` = `""`.

**Bot 3: `Audit check-ins`** — Event: Data change · `CheckIns` · Adds only. Add new rows to `AuditLog`: `Table` `"CheckIns"`, `RecordID` `[StudentID]`, `Action` `"Add"`, `ChangedBy` `[CheckedInBy]`, `After` `CONCATENATE([MockType], " at ", [CheckedInAt], "; mocks left ", [StudentID].[MocksLeft])`.

**Bot 4: `Expiry alerts`** — Event: **Schedule**, daily at 08:00, time zone Asia/Dhaka, **For each row in table** `Students`, filter:

```
AND([Status] = "Active", [ExpiryDate] >= TODAY(), [ExpiryDate] <= TODAY() + 3)
```

Step: **Send an email** to `[AssignedLead]`, subject `<<[FullName]>>: package expires <<[ExpiryDate]>>`, body with `<<[MocksLeft]>>` mocks left, so the lead can book the remaining mocks or sell a renewal.

### Step 7 — Views, roles and the audit screen

| View | Data | Type | Show If |
|---|---|---|---|
| `Check-in` | `CheckIns` | form | everyone |
| `Students` | `Students` | table, grouped by `Status` | everyone |
| `My students` | slice `MyStudents` (row filter `[AssignedLead] = USEREMAIL()`) | deck | everyone |
| `Student cards` | `Students` | deck with `QRCode` | everyone |
| `Audit log` | `AuditLog` | table, sorted `ChangedAt` descending | `LOOKUP(USEREMAIL(), "Staff", "Email", "Role") = "Admin"` |
| `Packages` | `Packages` | table | `LOOKUP(USEREMAIL(), "Staff", "Email", "Role") = "Admin"` |

On `Audit log`, remove the Add, Edit and Delete system actions (Behavior → Actions → each one's **Only if this condition is true** = `FALSE`).

### Step 8 — Security and deployment

1. **Security → Require Sign-In**: on, provider Google.
2. **Users → Share** the app with each staff email only (the same list as the `Staff` tab).
3. **Settings → Offline/Sync**: offline use on, **Automatic updates** on, so check-in keeps working on a weak connection and syncs afterwards. (Validation runs on the device; the audit bots run when the change reaches the server.)
4. **Manage → Deploy → Run deployment check**, fix any warnings, then **Move app to deployed state**.
5. Staff install the AppSheet app from the App Store / Play Store, sign in, and open *Mock Ops Tracker*.

---

## Test checklist

Run these with two staff accounts (one `Lead`, one `Admin`) and three test students before real use.

| # | Do this | Expected |
|---|---|---|
| 1 | Scan the QR of an active student | Check-in saves; form reopens empty; `MocksLeft` drops by 1 |
| 2 | Scan the same QR again for the same mock | "Already checked in for this mock today" |
| 3 | Set a test student's `PackageStart` 60 days back and scan | "Blocked: package Expired (…)" |
| 4 | Use up every mock on a package, scan again | "Blocked: package Exhausted (…)" |
| 5 | As a Lead, open a student assigned to someone else | Fields are read-only |
| 6 | Edit your own student with a wrong PIN | "Wrong PIN", save refused |
| 7 | Edit with the right PIN | Save works; `ConfirmPIN` is blank again in the sheet |
| 8 | Open `AuditLog` | One row per add/edit/check-in with who, when, before and after; no duplicate row for the PIN clear |
| 9 | As a Lead, try to delete a student | No delete action |
| 10 | As a Lead, look for the `Audit log` view | Not shown |

## Technical documentation

Reference docs for running and changing the app are in [`docs/`](docs/README.md): [architecture](docs/architecture.md), [data dictionary](docs/data-dictionary.md), [business rules](docs/business-rules.md), [automation](docs/automation.md), [security model](docs/security.md), [operations runbook](docs/operations.md) and [troubleshooting](docs/troubleshooting.md).

## Known limits

- **PINs are plain text in `StaffPINs`.** AppSheet has no hashing function. The tab is owner-only in Sheets and filtered per user in the app; for stronger assurance, replace the PIN with a second-factor step outside AppSheet.
- **Offline edits are logged when they sync,** so `ChangedAt` is the sync time, not the tap time. `UpdatedAt` on the record keeps the device time.
- **The QR image uses an external generator** (`api.qrserver.com`) and only ever sends the random `StudentID`. To keep it fully in-house, generate the codes once and store them in an Image column instead.
- **Google Sheets is the database,** which is right for one desk and a few thousand rows. Past that, point the same app at AppSheet Database or Cloud SQL; the expressions do not change.
