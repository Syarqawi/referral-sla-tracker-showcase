# Referral SLA Tracker

**A web app that tracks every patient referral from first notice to final payment, and flags each case before it misses a deadline.**

Built and maintained by **Syarqawi Ruslan** for a private specialist hospital in Malaysia (2026).
The source code is private. All screenshots below use a demo copy filled with **made-up data**:
no real patients, staff, hospitals or payers appear anywhere in this repository.

![Admin dashboard](screenshots/01-admin-dashboard.png)

---

## The problem

Referred patients pass through many hands: the payer authorises the case, an appointment is set,
the procedure is done, a report is sent, claim documents are prepared and dispatched, and payment
is collected. Each step has a service-level deadline. Without one shared tool it is hard to:

- see where each case stands,
- catch an overdue step before the deadline passes,
- see how much revenue is still outstanding,
- produce management reports without manual work.

## What I built

Two single-page web apps sharing one real-time database.

**1. Admin portal** (for the team running the cases)
- **Referral lifecycle:** nine statuses, from *New* to *Payment Received*, plus *Refused*, *Unfit*, *Cancel Request* and *Cancelled*. Each status opens only the fields that step needs, and marks the required ones.
- **Deadline tracking:** each case is checked against configurable SLA limits (authorisation, appointment, report, document preparation, dispatch, payment) and sorted into *Overdue*, *Due soon* or *On track*.
- **Timeliness alerts** for every breached step, with paging for long lists.
- **Safe editing:** a case is locked while someone edits it, so two people cannot overwrite each other. Locks clear automatically if a browser closes.
- **Corrections without data loss:** status rollback, reactivation with a recorded reason, and soft delete only (nothing is ever hard-deleted).
- **Master data:** hospitals, consultants, disciplines, services, procedures (with package prices that auto-fill on the referral form) and document receivers.
- **Outputs:** CSV reports for head office and group performance, a full backup export, and a Word cover letter generated in the browser.
- **Annual archive:** closes a year's cases in one step behind a typed confirmation.
- **Activity log:** every create and update is recorded, add-only.

**2. Management dashboard** (read-only)
- Collection rate, completion rate, pending collection and active pipeline at a glance.
- Monthly referral trend, status breakdown and performance by discipline or procedure.
- Date-range filter and light or dark theme.

![Management dashboard](screenshots/02-management-dashboard.png)

## Screenshots

| | |
|---|---|
| ![Referral list](screenshots/03-referral-list.png) | ![Referral form](screenshots/04-referral-form.png) |
| Referral list with status badges and filters | Status-aware referral form |
| ![Timeliness alerts](screenshots/05-timeliness-alerts.png) | ![SLA settings](screenshots/06-sla-settings.png) |
| Cases that missed an SLA deadline | Configurable SLA limits per step |

## Tech stack

| Layer | Choice |
|---|---|
| Front end | HTML, CSS and vanilla JavaScript in one self-contained file per app |
| Database | Firebase Realtime Database (asia-southeast1), live sync across users |
| Access control | Firebase Authentication plus database security rules |
| Hosting | Embedded in an internal Google Site, limited to invited staff |
| Documents | Word (.docx) cover letters built in the browser, CSV exports |

## Security and privacy by design

Patient data is personal data under Malaysia's Personal Data Protection Act (PDPA), so the app was built to protect it:

- **Access only through the app:** the database refuses every read and write that doesn't come from a signed-in app session.
- **Locked-down rules:** only the paths the app uses are open; everything else is denied.
- **No hard deletes:** records can only be marked deleted, so nothing is lost by mistake.
- **Tamper-evident log:** the activity log can be added to but never edited or removed.
- **Restricted access:** the app sits inside a site that only invited staff can open.
- **No data in this repository:** the code and real records stay private; this showcase uses made-up data only.

## My role

Sole designer and developer: data model, interface, database rules, testing and rollout,
built in phases that were each reviewed before the next began.

## Results

- **Clear priorities at a glance:** the team sees straight away which cases to settle first.
- **Better decisions:** overdue and at-risk cases stand out, so it is clear which ones need attention.
- **Faster reporting:** reports go out efficiently and effectively, without rebuilding them by hand.
- **Cover letters in about 30 seconds:** a document cover letter is ready to print in around 30 seconds.
- **Live and ready-to-go reports for leadership:** the management dashboard gives management and the C-suite a live view, plus reports ready to share.

---

*Want to see more? The full source code is available to interviewers on request.*
