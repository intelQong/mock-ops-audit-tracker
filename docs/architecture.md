# Architecture

## Components

| Component | What it is | Responsibility |
|---|---|---|
| Google Sheets file `Mock Ops Tracker` | Six tabs, owned by one Google account | The database. Source of truth for every record |
| AppSheet app | Built from the spreadsheet with Extensions → AppSheet | Views, column rules, validation, security filters |
| AppSheet Automation | Four bots inside the same app | Audit log, PIN clearing, expiry emails |
| AppSheet mobile / web client | Play Store / App Store app or browser | What staff use; the camera is the QR scanner |
| Google sign-in | AppSheet "Require Sign-In" with Google | Identifies every user; `USEREMAIL()` comes from it |
| QR image generator | `api.qrserver.com` (only receives the random `StudentID`) | Draws the QR code image for student cards |

There is no custom server, no code repository to deploy, and no database other than the sheet.

## Where each rule runs

This matters when something behaves differently online and offline.

| Rule | Runs on | When |
|---|---|---|
| `Valid If`, `Required If`, `Editable If`, `Show If` | The device | While the form is open, before the save is allowed |
| Virtual columns (`Status`, `MocksLeft`, `ExpiryDate`) | The device, and again on the server | On every sync, and server-side inside bots |
| Security filters | The server | On sync: rows that fail the filter are never sent to the device |
| Table "updates allowed" | Device (hides actions) and server (rejects the write) | On every change |
| Bots | The server | When a change reaches the server, or on the schedule |

So check-in validation works offline, but the audit log row appears only after the device syncs.

## Check-in sequence

```mermaid
sequenceDiagram
    actor I as Invigilator
    participant App as AppSheet client
    participant Srv as AppSheet server
    participant Sh as Google Sheets
    participant Bot as Audit bot

    I->>App: Scan student QR in Check-in form
    App->>App: Valid If on CheckIns[StudentID]<br/>(Status = Active, not already in today)
    alt blocked
        App-->>I: Error with reason, nothing saved
    else allowed
        App->>App: Auto save, form re-opens empty
        App->>Srv: Sync new CheckIns row
        Srv->>Sh: Append row to CheckIns
        Srv->>Bot: Data change event (Adds)
        Bot->>Sh: Append row to AuditLog
    end
```

## Edit sequence

1. A Lead opens a student assigned to them. `Editable If` lets them change fields; for anyone else the fields are read-only.
2. Before saving, the form requires `ConfirmPIN`. `Valid If` compares it with the user's own row in `StaffPINs`, which is the only `StaffPINs` row the device holds.
3. On save, `LastEditedBy` is reset to the editor's email and `UpdatedAt` to the device time.
4. On the server, Bot 1 writes the before/after values to `AuditLog`, then blanks `ConfirmPIN`.

## Data flow summary

```
Staff device ──(Google sign-in)──▶ AppSheet ──▶ Google Sheets
     ▲                                │              │
     │                                ▼              │
     └──── expiry email ◀──── Bots (server) ◀────────┘
                                      │
                                      ▼
                                  AuditLog tab
```

## Capacity

Google Sheets is fine for one desk: thousands of students and tens of thousands of check-ins. Signs you have outgrown it are slow syncs (more than about 10 seconds) or the sheet nearing Google's cell limit. The move is to point the same tables at AppSheet Database or Cloud SQL (Data → Tables → *table* → Source); the expressions in these docs stay the same.
