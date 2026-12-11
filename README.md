# ADL ServiceDesk AI

An independent Streamlit portfolio demonstration of an AI-assisted service desk for a UK mechanical and building-services business. The prototype brings enquiry capture, evidence-led extraction, human review, work-order administration, equipment records, planned preventative maintenance (PPM) and technician service reports into one operational workspace.

> **Independent demonstration only.** This project is not an ADL Mechanical Services product, was not commissioned by ADL and is not endorsed by ADL. All customer, contact, site, asset, technician and operational records supplied with the demo are synthetic. It does not connect to ADL systems, receive real enquiries, dispatch engineers or send messages.

## Business context and scope

The service taxonomy is based on services publicly described by [ADL Mechanical Services](https://adlmechanicalservices.co.uk/):

| Domestic services | Commercial services |
|---|---|
| Boiler installation and repairs | HVAC maintenance and call-out cover |
| Power-flushing | Air handling units (AHUs) |
| Gas safety checks and landlord certificates | Refrigeration and cold rooms |
| Air conditioning | Building management systems (BMS) |
| General plumbing | Planned maintenance and building controls |

The public quotation form requests a name, email address and property address; telephone number, service type and job description are optional. The demo follows those required/optional distinctions and adds proposed workflow fields such as domestic/commercial routing, building name, equipment details, asset identifier, preferred appointment and maintenance-contract reference. These additions, the statuses, assignment steps, approval controls and service-management workflow are **design assumptions for this prototype**, not claims about ADL's internal processes.

The website also directs anyone who smells gas to the National Gas Emergency Service on **0800 111 999**, and says not to use the quotation form for that emergency. The prototype repeats that safety direction and blocks the normal enquiry-to-work-order path for detected gas emergencies.

## The problem this prototype explores

Service enquiries can arrive with incomplete or unstructured information. A service team needs to identify what the customer actually supplied, make missing details visible, suggest an administrative route and retain a human approval step. The prototype demonstrates that process without pretending to diagnose equipment or automate real-world dispatch.

```mermaid
flowchart TD
    A[Incoming enquiry] --> B[Capture and validate]
    B --> C[Evidence-led extraction]
    C --> D{Gas smell or suspected leak?}
    D -->|Yes| E[Safety escalation and 0800 111 999]
    D -->|No| F[Deterministic category and priority]
    F --> G[Human review and correction]
    G --> H[Approval]
    H --> I[Work order]
    I --> J[Technician-entered service report]
    J --> K[PDF export]
    L[Equipment register] --> M[PPM schedule]
```

## Features

- **Operational dashboard:** database-driven enquiry trends, category mix, work-order and PPM status charts, priority queue, overdue maintenance and recent activity.
- **Enquiry intake:** structured form aligned with the public quotation form, plus pasted-email analysis. Service type and job description are optional.
- **Evidence-led extraction:** sender details, UK phone numbers and postcodes, service address, building/site, equipment type, make/model, asset identifier, maintenance-contract reference and preferred visit details. Ambiguous values remain unknown for human review.
- **Deterministic routing:** domestic/commercial indicators, service taxonomy, priority suggestions and missing-information flags. Reviewers can correct category, priority and customer/site details.
- **Safety escalation:** gas-smell/leak phrases are checked before any optional LLM call. The safety state cannot be downgraded or converted into an ordinary sales work order.
- **Human approval:** editable response drafts, enquiry approval and closure, technician assignment, scheduling and work-order status updates. No email is sent.
- **Equipment and PPM:** synthetic commercial equipment register, asset-linked maintenance records and date-derived overdue/upcoming status.
- **Service reports:** technician observations kept distinct from the deterministic administrative summary, report editing, approval and A4 PDF export.
- **Activity log and demo reset:** a demonstration activity trail and an explicit confirmation before resetting synthetic data.

## Frontend design system

The Streamlit interface uses a shared design system in `assets/theme.css`, with the theme palettes and design tokens defined centrally in `app.py`. The sidebar Appearance selector switches between two separately tuned palettes:

- **Light:** soft neutral workspace background, white content surfaces, navy typography, muted teal accents and subtle borders/shadows.
- **Dark:** deep charcoal/navy workspace, elevated slate surfaces, brighter comfortable typography, visible separators and restrained teal/blue accents. Operational warning, success and emergency states use theme-specific surfaces.

The selected theme is held in Streamlit session state (`ui_theme`), so changing appearance reruns the app without intentionally clearing the active workflow or form values. Plotly chart backgrounds, axis titles, labels and gridlines follow the active palette. The sidebar retains workspace navigation, the demonstration role selector and a Demo Mode / LLM Mode availability indicator.

Theme CSS is injected with Streamlit's `st.html()` as one complete style block. This is intentional: adjacent style blocks in `st.markdown(..., unsafe_allow_html=True)` were parsed inconsistently by Streamlit's Markdown pipeline, exposing the second stylesheet as visible page text. Read-only data listings use theme-styled semantic tables with CSV export. Streamlit's Glide data grid supplied its own light palette inline and continued painting white cells in Dark Mode even when CSS variables appeared correct, so the static display tables avoid that mismatch while retaining CSV export.

The visual refresh changes presentation only. The SQLite schema, deterministic processing, optional LLM adapter, gas safety escalation, enquiry approvals, work-order creation, equipment/PPM records, report generation and activity logging remain in the existing application modules.

## Browser QA and screenshots

The supplied ZIP was launched in a real headless Google Chrome browser and inspected with Playwright against the rendered DOM, not just Streamlit `AppTest`. The raw CSS leak was reproduced before the fix and verified absent after the fix. Computed styles were checked for the application surface, sidebar, sidebar select controls, KPI cards, tables (including header and body cells), charts and Plotly axis labels in both themes.

The browser check covered all eight pages in Light and Dark Mode (16 page/theme combinations), switching themes through the actual sidebar widget and navigating away/back to force Streamlit reruns. The selected theme remained applied after reruns. The email-draft state was separately checked across a theme change. Dashboard screenshots were captured at 1440×1000 desktop and 1280×800 smaller-laptop viewports; no horizontal document overflow was detected at those sizes. These are browser screenshots, not mockups.

Screenshots are stored in `assets/screenshots/`:

1. `dashboard-light-desktop.png` and `dashboard-dark-desktop.png` — desktop dashboard in both themes.
2. `dashboard-light-laptop.png` and `dashboard-dark-laptop.png` — smaller-laptop dashboard in both themes.
3. `dashboard-table-light.png` and `dashboard-table-dark.png` — lower dashboard area showing the Recent Activity table and CSV export in both themes.
4. `css-leak-before-fix.png` — original supplied ZIP reproduced in Chrome, showing the raw stylesheet rendered as visible page text before the injection fix.

Browser validation establishes the tested viewports and components; it does not certify every possible browser, display scaling setting, or device size.

## Architecture

```text
app.py                    Streamlit navigation, UI and workflow orchestration
assets/theme.css          Shared frontend component styles and design tokens
models/schemas.py         Pydantic input and analysis schemas
ai_engine/processor.py    Evidence extraction, deterministic rules, optional LLM adapter
database/db.py            SQLite schema, migration, seed data and persistence
components/pdf.py         A4 ReportLab service report generation
tests/test_workflows.py   Safety, extraction, validation, PPM and persistence tests
assets/screenshots/       Genuine Chrome screenshots from Light/Dark browser QA
```

### Technology

- Python 3.11+
- Streamlit
- Pydantic 2
- SQLite
- pandas and Plotly
- ReportLab
- OpenAI Python SDK (optional)
- pytest

## Installation and local run

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install and launch:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

No API key is required. On first launch the app creates `data/adl_demo.db` and seeds synthetic sample records. `DATABASE_PATH` can point to another SQLite file. Relative database paths are resolved from the project directory, not the shell's current directory.

## Environment configuration

Copy `.env.example` to `.env` for local configuration:

```dotenv
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
DATABASE_PATH=data/adl_demo.db
```

The deterministic demo engine is the default and is available without credentials. If a valid key is configured, non-emergency enquiries may request short administrative summary/action suggestions from the selected model. The LLM is not authoritative for customer identity, contact details, addresses, equipment identifiers, contract references, extracted facts, category, priority or safety. The response draft remains deterministic. Malformed output, API errors or unexpected fields fall back to the deterministic result. The gas safety gate runs first and bypasses the LLM.

Never commit `.env`, API keys or Streamlit secrets. For Streamlit Community Cloud, add secrets through the app's Secrets settings rather than the repository.

## Data integrity and safety design

- Customer and equipment facts displayed in the analysis are copied from supplied/verified inputs, not model-generated fields.
- Unknown contact and site details remain blank; missing-information flags make review gaps explicit.
- Category and priority are deterministic administrative suggestions. Critical/High priority is not downgraded by model output.
- Gas-smell/leak detection is deterministic and independent of the LLM. The prototype directs the user to **0800 111 999** and blocks normal work-order creation for a flagged emergency.
- PPM status is reconciled from due dates (with explicit in-progress/completed states). Seed dates are relative to the current date.
- SQLite enables foreign-key enforcement, parameterised values, indexes, transaction rollback and additive schema upgrades.
- PDF text is XML-escaped and wrapped in an A4 document. Technician observations and the demo-generated administrative summary are labelled separately.

These safeguards reduce prototype-level failure modes; they are not a substitute for operational safety procedures, professional judgement, formal verification or a production security review.

## Testing

```bash
python -m compileall .
python -m pytest -q
```

Tests cover domestic/commercial routing, service categories, cold-room precedence, optional/missing fields, UK email/phone/postcode extraction, building/equipment/contract/appointment extraction, signature handling, accepted grounded LLM output, unsupported customer facts and technical claims, invalid JSON, missing credentials, deterministic fallback, gas emergency phrase variants and LLM bypass, High/Critical priority protection, database initialisation/persistence, work-order approval and emergency blocking, PPM date/status consistency, service-report persistence and long-text PDF generation. The LLM adapter tests mock `OpenAI` on the actual installed OpenAI Python SDK; they do not call the live API.

Frontend smoke validation additionally runs all eight pages in Light and Dark mode using Streamlit `AppTest` (16 combinations), plus a theme-state rerun check with a populated email draft. Real-browser QA used Google Chrome 158.0.8127.108 with Playwright to inspect the DOM and computed styles, test the theme selector and page reruns, and capture the screenshots listed above. The clean dependency environment used Python 3.13, Streamlit 1.68.0, OpenAI SDK 2.54.0, Pydantic 2.14.4, pandas 3.1.2, Plotly 6.9.0, ReportLab 4.5.1 and pytest 8.4.2; `pip check` reported no broken requirements and `pytest -q` reported 43 passed. The app launches without an API key. The actual OpenAI SDK was installed and imported, and its mocked adapter tests ran against that SDK; no live OpenAI request was made because no API key was supplied.

## Deployment: Streamlit Community Cloud

1. Push the repository to GitHub (without `.env`, local database files or caches).
2. In Streamlit Community Cloud, create an app from the repository and set `app.py` as the entry point.
3. Deploy. The database is created and seeded automatically on first startup.
4. Optionally add `OPENAI_API_KEY` and `OPENAI_MODEL` in the app's Secrets panel.

### SQLite persistence limitation

Streamlit Community Cloud's local filesystem is not durable production storage. A local SQLite database may be lost when an instance restarts, is rebuilt or redeployed, and it is not suitable for concurrent multi-user operations. This is acceptable only for a disposable portfolio demonstration. A real service should use a managed database such as PostgreSQL, with backups, access controls, migrations, monitoring and a documented retention policy.

## Security, privacy and limitations

- Use synthetic data only. Do not enter real customer, personal, commercially sensitive or safety-critical information.
- There is no authentication or enforced role-based access control; the role selector is a demonstration viewpoint only.
- No live inbox, outbound email, calendar, engineer dispatch, payment, BMS, IoT telemetry or ADL system is connected.
- The deterministic classifier is a rules-based prototype, not a trained diagnostic model. Priority is an administrative routing suggestion, not a technical diagnosis.
- The optional LLM requires an API key and network access. Its output is constrained and treated as untrusted; errors fall back to deterministic processing.
- Gas emergency phrase detection is a practical safeguard, not a certified emergency detector. If gas is smelled or a leak is suspected, contact the National Gas Emergency Service directly on **0800 111 999**; do not wait for this app.
- The equipment register, PPM scheduler, technician names, statuses and sample work orders are fictional workflow assumptions, not ADL operational records.
- PDF reports reproduce entered notes; they are not technical certifications, test results, compliance documents or safety approvals.
- SQLite is suitable for a local single-user demo only. Production use would require a security, privacy, safety and reliability review.

## Independent demonstration disclaimer

ADL ServiceDesk AI is an independently developed portfolio and sales demonstration inspired by publicly observable service categories and enquiry-form fields on the [ADL Mechanical Services website](https://adlmechanicalservices.co.uk/). ADL Mechanical Services has not commissioned, approved or endorsed this project. The ADL name is used solely to identify the public business context being modelled; the application and all included records are illustrative and synthetic.
