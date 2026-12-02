# OSH Records App

A web application for occupational safety and health (OSH) consultancies that keep
statutory records for many client companies. It replaces spreadsheets and Word
forms with one system: 12 records per client, a single overview of upcoming and
expired deadlines, and a weekly e-mail report with a PDF attached.

> **Status:** in use as a demo with fictional data; being prepared for production.
> **Source code is private.** A live demo and a code walkthrough are available on request.

*Screenshots from the demo. All names, companies and figures are fictional.*

**Deadlines overview** — everything due soon or overdue, across all clients

![Deadlines overview](docs/rokovi.png)

| Client overview | One of the 12 records |
| --- | --- |
| ![Client overview](docs/klijent.png) | ![Work equipment record](docs/evidencija.png) |

**Audit log** — who changed what and when

![Audit log](docs/dnevnik.png)

## What it does

- **12 statutory records per client** — workplaces, employees, workplace injuries,
  occupational diseases, safety training, hazardous substances, work environment
  testing, work equipment and PPE, reports to the inspectorate, medical
  examinations, technical documentation and OSH documentation.
- **Data is entered once** — employees, workplaces and equipment are picked from
  lists in the other records instead of being retyped.
- **Deadlines in one place** — inspections, trainings and tests that are due soon
  or overdue, across all clients.
- **Weekly e-mail report** with a PDF summary.
- **Attachments** — findings, certificates and scans next to each entry, served
  only to signed-in users.
- **Nothing is deleted** — entries are archived with a reason and a date, and every
  change is recorded in an audit log.
- **Roles** — administrators manage users and clients; accounts are created by an
  administrator only.

## My role

Sole developer: gathering requirements with the client, writing the specification,
designing the data model and the interface, implementation, automated tests and
deployment.

## Tech stack

| Area | Technology |
| --- | --- |
| Backend | Python, Django 5.2 LTS |
| Interface | Django templates, Tailwind CSS v4, HTMX, Alpine.js |
| Database | PostgreSQL (SQLite for development and the demo) |
| PDF and e-mail | WeasyPrint, transactional e-mail provider |
| Tests | pytest, factory_boy, Playwright (end-to-end), performance test on a large fictional dataset |
| Deployment | Docker, Render (demo) |

## Security and privacy

- Access is checked on the server for every page; the interface only hides what a
  user may not do.
- Health data never appears in logs, e-mails or e-mailed PDFs.
- Uploaded files are checked by content, stored under random names and never served
  as public static files.
- Secrets live only in environment variables; the repository contains no real
  client data, and the demo uses fictional names and companies.
