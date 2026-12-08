# ARMS — Academic Records Management System

**Awolia College of Arabic Language and Literature**
نظام إدارة السجلات الأكاديمية — كلية الأولية للغة العربية وآدابها

A bilingual (English / Arabic) web app, built on **Google Apps Script** and **Google Sheets**, for managing student records, grades, transcripts and certificates.

> **አጭር መግለጫ (Amharic):** ARMS የኮሌጁ የተማሪዎች ውጤት፣ ትራንስክሪፕትና ሰርተፍኬት መቆጣጠሪያ ሲስተም ነው። ዳታው በ Google Sheets ውስጥ ይቀመጣል፤ ገጹ በ Google Apps Script Web App ይሠራል።

---

## Features

- **Transcript** — A4 portrait, 4 semesters per sheet (2 × 2), bilingual letterhead, photo and CGPA.
- **Certificate** — A4 landscape, one sheet, full-bleed frame.
- **Print / PDF** — fixed A4 page sizes, narrow margins, no scaling.
- **Student File** — Current students and Former students, with a separate **Student List** (printable, 34 students per page).
- **Grades** — enter or paste grades, grade report, history, incomplete-results view.
- **Edit Data (ማስተካከያ)** — authorised users can correct student data (names, sex, dates of birth) and certificate data (certificate number, classification). Every change is logged.
- **Home dashboard** — students by level (Degree (R) / Diploma (R) / Diploma (W)) and by batch, complete vs. incomplete results, and administrative staff counts (Super Admin only).
- **Records Setup** — officials (Dean, Registrar, Department head), dates, grading scale, classification and course lists, for all batches or one batch.
- **Users and permissions** — role-based access, forced password change at first login, password reset by e-mail code.
- **Activity log** and **monthly backup** of the data spreadsheets to Google Drive.

## Project files

| File | Purpose |
|------|---------|
| `Acms.gs` | Server side (Apps Script): sheet access, grade evaluation, users, permissions, config, backups, API (`route_`). |
| `Acms.html` | Client side: all pages, styles and print layouts in a single file. |

## Requirements

- A Google account that owns the student spreadsheets.
- One Google Sheet per batch (admission year) in the expected column layout (see `CONFIG.COLS` and `CONFIG.HEADER` at the top of `Acms.gs`).

## Setup

1. Create a new Apps Script project (script.google.com).
2. Add `Acms.gs` as a script file, and `Acms.html` as an HTML file named `Acms` (so it matches what `doGet` serves).
3. Open `Acms.gs` and adjust `CONFIG`: sheet name, first student row, column letters, time zone, mail sender name.
4. Run `setup()` once and authorise the requested permissions. It creates the **ARMS Data** spreadsheet (users, registered sheets, activity log, config).
5. **Deploy → New deployment → Web app**
   - Execute as: *Me*
   - Who has access: *Anyone with the link*
6. Copy the web app URL into `CONFIG.APP_URL` (used in e-mails), then deploy a **new version**.
7. Open the URL, sign in with the initial administrator account described in the header comment of `Acms.gs`. You are asked to change the password immediately.
8. Register your batch spreadsheets (Settings / Register), then set officials and dates in **Records Setup**.

> After every change to `Acms.gs` or `Acms.html` you must create a **new version** of the deployment for it to take effect.

## Permissions

| Permission | Allows |
|------------|--------|
| `viewCurrent` / `viewFormer` | See current / former students, Home dashboard, Student List |
| `transcript` / `certificate` | Print transcript / certificate |
| `editGrades` | Enter or edit grades (can be limited to some batches) |
| `editConfig` | Records Setup |
| `register` | Register students and courses |
| `editData` | Edit student data and certificate data |

Super Admin has every permission, and manages users and settings.

## Printing tips

In the browser or phone print dialog use:

- Paper size **A4**
- Margins **None**
- Scale **100 %** (not "Fit to page")
- Headers and footers **off**

Transcript pages are portrait and certificates are landscape. Print them separately if your phone's print service ignores page orientation.

## Security notes

- Do **not** commit real spreadsheet IDs, e-mail addresses, deployment URLs or passwords to a public repository. Keep `CONFIG.APP_URL` and any registered sheet IDs private (or replace them with placeholders before publishing).
- Student data lives in Google Sheets and the ARMS Data spreadsheet, not in this repository.
- Change the initial administrator password at first login.

## Status

Active development. Edit Data, Student List and the Home dashboard were added recently and should be checked against real data before production use.

## Contact

Awolia College — Awolia Asco, Addis Ababa, Ethiopia

## License

Add a license of your choice (for example MIT) before publishing.
