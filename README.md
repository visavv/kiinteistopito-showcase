# Kiinteistöpito

<p align="center">
  <img src="assets/app-icon.png" width="128" alt="Kiinteistöpito app icon">
</p>

<p align="center">
  A local-first property maintenance logbook built with Flutter.<br>
  It turns scattered records, receipts and old paper documents into a searchable history of a home.
</p>

<p align="center">
  <a href="https://kiinteistopito.fi">kiinteistopito.fi</a> · Android, in testing on Google Play · iOS in progress
</p>

## The problem

Homeowners often inherit a fragmented property history. Renovations live in email, invoices sit in folders, maintenance tasks are remembered informally, and older work may only exist on paper. When a problem appears or ownership changes, answering basic questions can take hours: What was repaired, who did it, what did it cost, and where is the document?

## The solution

Kiinteistöpito brings the property lifecycle into one mobile app. It stores the user's data locally by default, records work on a chronological timeline, accepts photos and documents, and performs OCR on the device so scanned text becomes searchable. Property structures, reminders, appliances, recurring costs and long-term maintenance planning share the same property-scoped data model.

Years of existing records do not have to be typed in on a phone: the owner can fill in an Excel or CSV template on a computer and import it, at setup or later.

The app is free with a small banner ad. A one-time purchase to remove ads and an optional cloud service for household sharing are planned, and are kept separate from everything that works offline today.

## Product tour

All screenshots are captures from the Android emulator using the fictional demo house bundled with the app.

### Property dashboard

Tasks, structure condition, upcoming maintenance, waste collection and running costs on one screen. Every row family shares the same layout and category colours, and opens its own card. A structure's card shows its service life against the catalogue estimate and the maintenance that belongs to it.

<table>
  <tr>
    <td><img src="assets/screenshots/home.png" alt="Property dashboard with tasks and structures"></td>
    <td><img src="assets/screenshots/home-2.png" alt="Structures and upcoming maintenance reminders"></td>
    <td><img src="assets/screenshots/structure.png" alt="Structure card for a risk structure"></td>
  </tr>
</table>

### History, costs and appliances

The timeline groups entries by year with the year's total. Costs are shown as ring or bar charts: running costs per month, renovations by category and year, and electricity use by month. Appliances open with a warranty summary.

<table>
  <tr>
    <td><img src="assets/screenshots/timeline.png" alt="Property history timeline with year totals"></td>
    <td><img src="assets/screenshots/costs.png" alt="Running costs and renovation spending as ring charts"></td>
    <td><img src="assets/screenshots/appliances.png" alt="Appliances with a warranty summary"></td>
  </tr>
</table>

### Searchable documents and spreadsheet import

Images and PDF pages are processed on the device. Recognised text is indexed for search, stays linked to the original timeline entry and can prefill a work entry for review. Existing records come in from a spreadsheet: the app previews what will be added, and rows already in the app are skipped, so the same sheet can be extended and imported again.

<table>
  <tr>
    <td><img src="assets/screenshots/documents.png" alt="Searchable documents with recognised text"></td>
    <td><img src="assets/screenshots/import.png" alt="Import from an Excel or CSV spreadsheet"></td>
  </tr>
</table>

## Main features

- Local multi-property management with property-scoped records
- Renovation and maintenance timeline with year totals and rich structured details
- Camera, gallery, PDF and general file attachments
- Offline image and scanned-PDF OCR with searchable text
- Reviewable OCR suggestions for work-entry fields
- Excel and CSV import for the house, structures, work and receipts, inspections, appliances, reminders, tasks, costs, waste bins and plans, with Finnish and English templates and duplicate-safe re-import
- Year-only, month/year and exact dates, each with an optional estimated flag
- Building structures with condition states, service-life bars and editable estimates, including pipe relining and coating
- Ring and bar charts for running costs, renovation spending and electricity use
- Tasks, recurring maintenance reminders and local notifications
- Appliances with a warranty summary, waste collection schedules that move on by themselves, and recurring property costs
- Completed-task recovery, undo for quick actions and a 30-day trash for deleted records
- Company-ready text export with user-selected property and history fields, and PDF property reports
- Complete ZIP backup and restore, with optional password encryption, named after the property address
- Finnish and English UI, light and dark themes, four colour themes and an in-app text size setting
- Screen reader labels with spoken chart summaries, and 48 dp touch targets

## Typical workflow

```mermaid
flowchart LR
    A[Create a property or import a spreadsheet] --> B[Add work, tasks, structures and appliances]
    B --> C[Attach a photo, PDF or scanned paper]
    C --> D[On-device OCR]
    D --> E[Searchable document and timeline record]
    E --> F[Reminders, charts, reports and planning]
    F --> G[Encrypted backup or reviewed company export]

    H[Future cloud service] -.-> I[Household sharing and sync]
    E -. optional later .-> H
```

## Engineering approach

| Area | Approach |
|---|---|
| Client | Flutter and Dart for one Android/iOS codebase, with a web preview fallback |
| State | A property-scoped application model serialised as versioned JSON snapshots |
| Persistence | Atomic snapshot writes, repair that sets aside malformed fields instead of rejecting the whole file, app-owned attachment files and SQLite FTS indexing |
| OCR | Google ML Kit text recognition on the device, including scanned PDF pages |
| Import | A schema-driven importer for .xlsx and .csv: header detection in either language, UTF-8, UTF-16 and Windows-1252, Finnish number and date forms, loose matching against the service-life catalogue |
| Charts | Custom-painted ring, stacked bar and period charts, no chart dependency |
| Reminders | A pure scheduling planner for recurring occurrences, reconciled against the platform's pending notifications |
| Documents | `pdfrx` for PDF handling and the `pdf` package for generated reports |
| Recovery | Validated ZIP import/export, checksums, restore checkpoints and optional password encryption |
| Native services | File and image pickers, notifications, secure storage, ads and in-app purchase adapters behind build-time switches |
| Quality | About 900 unit, widget, accessibility, layout and persistence tests, plus release-build checks |

## Future work

- Finish closed testing and publish on Google Play
- Release the iOS version from the same codebase
- Switch on the one-time purchase that removes ads
- Build the optional cloud service: sign-in, sync, household sharing and a browser version
- Handover of a home's records to the next owner
