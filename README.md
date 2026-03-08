# Recruiter Outreach Automation

Automated recruiter outreach pipeline built on Make.com — pulls contacts from Apollo, deduplicates, sends personalized cold emails with resume, and logs everything to a tracking sheet. Handles 30+ recruiter emails per day on autopilot.

## How It Works

```mermaid
flowchart LR
    A[Apollo API\nFetch Labels] --> B[Apollo API\nSearch Contacts]
    B --> C[Iterator\nLoop Contacts]
    C --> D{Valid?\nEmail + Name}
    D -->|No| X[Skip]
    D -->|Yes| E{Already\nContacted?}
    E -->|Yes| X
    E -->|No| F[Download\nResume PDF]
    F --> G[Send\nPersonalized Email]
    G --> H[Log to\nDatastore]
    H --> I[Log to\nGoogle Sheet]
```

## Pipeline Breakdown

| Step | Tool | What It Does |
|------|------|-------------|
| 1 | Apollo API | Fetches label IDs to identify target recruiter lists |
| 2 | Apollo API | Searches contacts by label — returns name, email, title, company, LinkedIn |
| 3 | Iterator | Loops through each contact individually |
| 4 | Filter | Validates contact has both email and first name (skips incomplete records) |
| 5 | Datastore | Checks if email was already contacted (deduplication) |
| 6 | Google Drive | Downloads latest resume PDF |
| 7 | Gmail | Sends personalized email — subject includes company name, body references their org |
| 8 | Datastore | Records email/name/date to prevent future duplicates |
| 9 | Google Sheets | Logs full contact details + status + date to a tracking spreadsheet |

## Key Design Decisions

**Deduplication via Datastore** — Before sending, every contact is checked against a Make.com datastore keyed by email address. This prevents duplicate outreach even across multiple runs or overlapping Apollo labels.

**Personalization at Scale** — Each email dynamically inserts the recruiter's first name and company name. The subject line reads "Reaching Out to Join {Company}" — specific enough to avoid spam filters, generic enough to work across industries.

**Resume as Attachment** — Pulls the latest version from Google Drive on every run, so updating the resume once propagates to all future sends automatically.

**Full Audit Trail** — Every sent email is logged to Google Sheets with: name, email, title, company, website, LinkedIn URL, status, and date. Makes follow-up tracking straightforward.

## Tech Stack

- **Make.com** — Orchestration and workflow automation
- **Apollo.io API** — Recruiter contact sourcing and search
- **Gmail API** — Personalized email delivery with attachments
- **Google Drive API** — Dynamic resume retrieval
- **Google Sheets API** — Outreach tracking and logging
- **Make.com Datastore** — Contact deduplication

## Files

- `Recruiter Outreach.blueprint.json` — The complete Make.com scenario blueprint (importable)

## Results

- 30+ personalized recruiter emails per day
- Zero duplicate sends across multiple runs
- Full tracking spreadsheet for follow-up management
- Resume updates propagate automatically

---

*Built as part of an automated job search system. The blueprint JSON can be imported directly into Make.com.*
