<p align="center">
  <img src="docs/images/banner.png" alt="School IT automations built with n8n" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/n8n-2-x-ea4b71-da3fa4.svg" alt="n8n 2.x" />
  <img src="docs/images/badges/docker-self-hosted-2496ed-b18a62.svg" alt="Docker, self-hosted" />
  <img src="docs/images/badges/javascript-code-nodes-f7df1e-ddd0c4.svg" alt="JavaScript Code nodes" />
  <img src="docs/images/badges/google-sheets-34a853-4c2951.svg" alt="Google Sheets" />
  <img src="docs/images/badges/gmail-ea4335-86fdfc.svg" alt="Gmail" />
  <img src="docs/images/badges/claude-api-d97757-35c810.svg" alt="Claude API" />
</p>

A set of six n8n workflows built for a school's IT operations. They keep the student roster in sync across Google Sheets and Drive, prepare photo and ID card requests for newly enrolled students, record daily attendance in weekly term sheets, email absence notices to parents and a daily summary to staff, and post an AI-written morning brief for the IT team to Google Chat. The workflows run on a self-hosted n8n instance in Docker. This is a demo copy: screenshots use fictional students, and the school appears as Demo International School (DIS).

The workflow files are private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/photo-request.png" alt="New student photo request email with upload and confirm buttons" /></td>
    <td width="50%"><img src="docs/images/card-request.png" alt="ID card request email with a checklist of new students" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/attendance-summary.png" alt="Daily attendance summary for staff with present and absent counts" /></td>
    <td width="50%"><img src="docs/images/absence-notice.png" alt="Absence notice email to a parent" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Emails rendered from the workflows' own templates with fictional students. The email text is in Thai, with dates in the Thai Buddhist calendar.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| New student onboarding | Finds students enrolled in the last 7 days and emails a photo request (upload and confirm buttons) and an ID card request with a checklist |
| ID card data | Works out each card's "Good Thru" date from the student's year group and exports a dated `.xls` card list to Google Drive |
| Roster sync | Copies the master student list into the daily attendance sheet and the current term's attendance file, keyed by Student ID |
| Term file setup | Creates the academic-year folder and copies the term attendance file from a template when they do not exist yet |
| Attendance tracking | Writes each student's status for today into the right weekday column of the current week's tab, keeping earlier days |
| Parent and staff notices | Emails an absence notice to a parent and a daily present and absent summary, with the absent list, to staff |
| IT morning brief | Every weekday at 07:30 gathers tickets, stock, licences, inbox and tasks, flags what needs attention and posts a Claude-written brief to Google Chat |

## Workflows

### New student photo and ID card sync

| | |
|---|---|
| **What it does** | Reads the master student list and runs four branches: photo and ID card request emails for active students enrolled in the last 7 days; card "Good Thru" dates and a dated `.xls` export to Drive that replaces the previous one; a roster upsert into the attendance sheet; and students not marked active written to a separate list sheet |
| **Trigger** | Every Monday at 09:00 |
| **Services** | Google Sheets, Google Drive, Gmail |

```mermaid
flowchart LR
    T(["Every Monday 09:00"]) --> R["Read master student list"] --> M["Map columns"]
    M --> A["Active students<br/>with a Student ID"] --> N["Enrolled in the<br/>last 7 days"]
    N --> P["Photo request email"]
    N --> C["ID card request email"]
    M --> G["Good Thru date<br/>from year group"] --> X["Export .xls to Drive<br/>replace previous file"]
    M --> S["Upsert roster into<br/>attendance sheet"]
    M --> L["Students not marked active<br/>to list sheet"]
```

### New student ID card reminder

| | |
|---|---|
| **What it does** | Reads the master student list, keeps rows that have a Student ID, finds students enrolled in the last 7 days and emails the IT team an HTML card request |
| **Trigger** | Manual run |
| **Services** | Google Sheets, Gmail |

```mermaid
flowchart LR
    T(["Manual run"]) --> R["Read master student list"] --> M["Map columns<br/>drop rows without ID"] --> N["Enrolled in the last 7 days<br/>three date formats"] --> H["Build HTML card request"] --> E["Email IT team"]
```

### Student roster sync

| | |
|---|---|
| **What it does** | Works out the academic year, term and teaching week, makes sure the year folder and the term attendance file exist in Drive (creating the folder and copying the file from a template when needed), then upserts the master student list into the term file and the daily attendance sheet |
| **Trigger** | Daily at 07:00 |
| **Services** | Google Drive, Google Sheets |

```mermaid
flowchart TD
    T(["Daily 07:00"]) --> C["Academic year, term and week<br/>skip weekends and midterm break"] --> F{"Year folder<br/>in Drive?"}
    F -- no --> MK["Create year folder"] --> CP["Copy term file<br/>from template"]
    F -- yes --> E{"Term file<br/>exists?"}
    E -- no --> CP
    E -- yes --> SY["Read master list, map columns,<br/>drop rows without ID"]
    CP --> SY
    SY --> U1["Upsert term file<br/>Student List tab"] --> U2["Upsert daily<br/>attendance sheet"]
    SY --> X["Card list .xls export"]
```

### Weekly attendance tracker

| | |
|---|---|
| **What it does** | Reads term dates from a config tab to find the current term and week, writes the Monday to Friday dates into that week's tab, then puts today's status for each student into the matching weekday column, merges it with the rows already in the tab by Student ID and writes the result back |
| **Trigger** | Daily at 09:00 |
| **Services** | Google Sheets, Google Drive |

```mermaid
flowchart TD
    T(["Daily 09:00"]) --> TC["Read term config tab"] --> W["Current term and week"]
    W --> D["Monday to Friday dates"] --> H["Write dates into<br/>week tab header"]
    W --> F["Find term file in Drive"] --> R["Read daily attendance"]
    H --> J(("both ready"))
    R --> J
    J --> A["Today's status into<br/>weekday column"]
    J --> O["Rows already<br/>in week tab"]
    A --> MG["Merge by Student ID"]
    O --> MG
    MG --> U["Update week tab"]
```

### Parent absence alerts

| | |
|---|---|
| **What it does** | Reads the daily attendance sheet, builds an HTML absence notice for a parent, counts present and absent students and emails staff a summary with the absent list |
| **Trigger** | Daily at 09:00, skipped on Sundays |
| **Services** | Google Sheets, Gmail |

```mermaid
flowchart LR
    T(["Daily 09:00"]) --> D{"Sunday?"}
    D -- no --> R["Read attendance sheet"] --> F["Rows with blank<br/>or present status"]
    F --> P["Absence notice"] --> G1["Email parent"]
    F --> S["Count present<br/>and absent"] --> H["Daily summary"] --> G2["Email staff"]
```

### IT morning brief

| | |
|---|---|
| **What it does** | Pulls six sources in parallel (dashboard, stock, licences, tickets, inbox summary and task list), computes alerts in code, asks Claude to write a short brief in Thai from that data only, and posts it to a Google Chat space |
| **Trigger** | Monday to Friday at 07:30 (cron) |
| **Services** | Apps Script web app over the IT log sheet, Gmail and Google Tasks; Claude API; Google Chat |

```mermaid
flowchart LR
    T(["Mon to Fri 07:30"]) --> C["Settings"] --> G["Gather in parallel<br/>dashboard, stock, licences,<br/>tickets, inbox, tasks"]
    G --> A["Alerts in code<br/>overdue tickets, low stock,<br/>renewals within 30 days"]
    A --> P["Build Claude request"] --> L["Claude Messages API"] --> X["Extract brief"] --> GC["Post to Google Chat"]
```

## Highlights

- **School calendar logic.** The roster sync and the attendance tracker work out the academic year, term and teaching week themselves, counting school days only and skipping the midterm break. The attendance tracker reads term dates from a config tab, so a new calendar needs no workflow change.
- **Files that set themselves up.** At the start of a year or term the roster sync creates the year folder and copies the term attendance file from a template, so nobody has to prepare files by hand each term.
- **Safe to rerun.** Sheet writes are upserts keyed on Student ID, so a second run updates rows instead of adding duplicates.
- **Partial weekly updates.** The attendance tracker merges today's column into the existing week tab, so earlier days stay as they were.
- **Messy input handled.** Enrolment dates arrive in three formats (`19-Aug-24`, `19/08/2024`, `2024-08-19`) and are normalised before the 7-day check.
- **ID card validity rule.** The "Good Thru" date is the August of the year the student finishes their school phase (KG2, Year 6 or Year 13), derived from the class name.
- **AI with guardrails.** In the morning brief, every count and alert is computed in code before the model sees the data. The prompt tells it to use only the data given, never invent figures and never write full student or parent names, and the system prompt is cached.
- **Operations.** n8n runs in Docker with a pinned image version, the Asia/Bangkok time zone and its data on a named volume. Upgrades follow a backup-first routine with the previous image kept for rollback.

## Tech stack

- **Automation:** n8n 2.x, self-hosted in Docker, with schedule and cron triggers
- **Logic:** JavaScript in n8n Code nodes
- **Google Workspace:** Google Sheets, Google Drive and Gmail nodes over OAuth2, plus an Apps Script web app as the data gateway for the morning brief
- **AI:** Claude Messages API through the HTTP Request node
- **Messaging:** Gmail for HTML emails, Google Chat incoming webhook for the brief

## Architecture

```mermaid
flowchart LR
    SCH(["Schedules and cron"]) --> N8N["n8n in Docker<br/>pinned version, named volume,<br/>Asia/Bangkok time zone"]
    N8N <--> SH[("Google Sheets<br/>student master list,<br/>attendance, term files")]
    N8N <--> DR[("Google Drive<br/>year folders, templates,<br/>card list exports")]
    N8N --> GM["Gmail<br/>parents, staff, IT team"]
    N8N <--> AS["Apps Script web app<br/>IT log, inbox, tasks"]
    N8N <--> CL["Claude API"]
    N8N --> GC["Google Chat"]
```

The six workflows fall into three groups:

- **Student data:** student roster sync, new student photo and ID card sync, new student ID card reminder
- **Attendance:** weekly attendance tracker, parent absence alerts
- **IT operations:** IT morning brief

They share one data model: the master student list is the source, Student ID is the key in every sheet, and each term has its own attendance file named after the academic year and term, with one tab per teaching week.

## Notes

- Demo copy: student names, IDs and the school name shown here are fictional.
- Emails and the morning brief are written in Thai for the school's staff and parents.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
