


# Aegis

Customization of [SIEM Security Dashboard](https://github.com/shagunn04/siem-security-dashboard) maintained by Ammar ([merodev2099@gmail.com](mailto:merodev2099@gmail.com)). See [CUSTOMIZATION.md](CUSTOMIZATION.md) for provenance, license details and changed files.

A production-style, defensive **Security Information and Event Management (SIEM)** dashboard built for cybersecurity learning and portfolio development.

The system ingests safe, simulated security logs, normalizes them into a searchable event schema, evaluates detection rules, generates alerts, and provides a modern SOC-style interface for monitoring and investigation.

> **Educational & Defensive Use:** This project is designed exclusively for defensive security learning. It does not include exploitation, malware, credential theft, or attack automation. All suspicious activity is represented using simulated logs and telemetry.

---

## Overview

The **SIEM Security Dashboard** demonstrates an end-to-end security monitoring workflow, from log ingestion to event normalization, detection, alert generation, and investigation.

```text
Log Sources
     ↓
Log Ingestion
     ↓
Parsing & Normalization
     ↓
Normalized Events
     ↓
Detection Rule Engine
     ↓
Alerts & Correlation
     ↓
SOC Dashboard
```

The application combines a **FastAPI backend**, **PostgreSQL database**, and **React/TypeScript frontend** to simulate a complete Security Operations Center (SOC) workflow.

---
## Screenshots

![Overview dashboard](docs/screenshots/overview-dashboard.png)

### Planned Views

* Event investigation drawer
* Alert timeline with analyst notes
* Detection rules management
* Threat intelligence pages

---

## Features

### 🔍 Log Ingestion & Processing

* Upload support for **JSON, CSV, TXT, and LOG** files
* File type and size validation
* API-based ingestion for structured events and raw log lines
* Separate storage for raw logs and normalized events
* Parsers for:

  * SSH authentication logs
  * Web access logs
  * Application login JSONL
  * Firewall-style events
  * CSV files
  * Generic text logs

### 📊 Event Normalization

Converts different log formats into a unified SIEM-style event schema.

Normalized events can include:

* Timestamp
* Source IP
* Destination IP
* Username
* Hostname
* Event type
* Category
* Severity
* Message
* HTTP fields
* Geographic country
* Original raw log line

This normalized structure enables consistent **searching, filtering, correlation, and detection** across different log sources.

### 🚨 Detection & Alerting

The built-in detection engine identifies suspicious patterns such as:

* Failed login attempts
* Successful login following failed attempts
* Administrative logins
* Unusual countries
* 404 response spikes
* Directory probing
* Sensitive path access
* Request bursts
* Suspicious user agents
* Firewall denial spikes
* Blacklisted indicators

The alert management system supports:

* Alert status updates
* Related events
* Analyst investigation notes
* Investigation timelines
* Event-to-alert relationships
* Active alert correlation
* Duplicate investigation prevention

### 🛡️ Threat Intelligence

The application maintains local threat intelligence indicators for:

* IP addresses
* Domains
* Usernames

These indicators are evaluated by the detection engine when processing incoming security events.

### 👥 Role-Based Access Control

The dashboard supports three user roles:

| Role        | Permissions                                                     |
| ----------- | --------------------------------------------------------------- |
| **Admin**   | Manage users, detection rules, threat indicators, and demo data |
| **Analyst** | Upload logs, update alert status, and add investigation notes   |
| **Viewer**  | View dashboards, events, alerts, rules, and threat indicators   |

### 🖥️ SOC Dashboard

The frontend provides a dark SOC-style interface featuring:

* Security metrics
* Interactive Recharts visualizations
* Event and alert filtering
* Severity badges
* Loading states
* Empty states
* Toast notifications
* Protected routes
* Investigation panels
* Reusable UI components

### 🧪 Demo Environment

The project includes automated demo-data generation:

* **500+ simulated security events**
* Realistic security alerts
* Fake users and telemetry
* Reserved documentation IP ranges
* Demo data seeding and cleanup
* Preconfigured detection rules
* Baseline threat intelligence indicators

---

## Tech Stack

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS
* Recharts
* Axios
* Lucide Icons

### Backend

* Python
* FastAPI
* SQLAlchemy
* Pydantic
* JWT
* bcrypt
* Passlib

### Database & Infrastructure

* PostgreSQL
* Alembic
* Docker
* Docker Compose

---

## Architecture

```mermaid
flowchart LR
    A["Uploaded Files / API Logs"] --> B["FastAPI Ingestion Service"]
    B --> C["RawLog Table"]
    B --> D["Parser & Normalizer"]
    D --> E["NormalizedEvent Table"]
    E --> F["Detection Rule Engine"]
    G["ThreatIndicator Table"] --> F
    F --> H["Alert / AlertEvent / AlertNote Tables"]
    H --> I["React SOC Dashboard"]
    E --> I
```

### Backend Architecture

The backend separates core responsibilities into independent modules:

```text
Backend
├── Authentication
├── API Routes
├── Log Ingestion
├── Parsers
├── Normalization
├── Detection Rules
├── Alert Management
├── Threat Intelligence
├── Database Models
└── Schemas
```

### Frontend Architecture

The frontend uses:

* Typed API clients
* Reusable UI primitives
* Protected routes
* Dashboard metrics
* Alert investigation panels
* Event filtering
* Toast notifications
* Loading and empty states

---

## Database Schema

### User

Stores authentication and authorization information:

* Username
* Email
* Hashed password
* Role

### RawLog

Stores the original uploaded or API-submitted log content.

### NormalizedEvent

Represents parsed security events using a common schema:

* Timestamp
* Source IP
* Destination IP
* Username
* Hostname
* Event type
* Category
* Severity
* Message
* HTTP fields
* Geographic country
* Raw log line

### DetectionRule

Defines how security events are evaluated:

* Name
* Description
* Severity
* Enabled state
* JSON conditions
* Threshold
* Time window

### Alert

Represents a detected security investigation:

* Title
* Severity
* Status
* Source IP
* Affected user
* First seen
* Last seen
* Event count

### AlertEvent

Maintains relationships between alerts and their related events.

### AlertNote

Stores analyst investigation notes associated with alerts.

### ThreatIndicator

Stores local threat intelligence values for:

* IP addresses
* Domains
* Usernames

---

## API Endpoints

### Authentication

```text
POST /api/auth/register
POST /api/auth/login
```

### Dashboard

```text
GET /api/dashboard/summary
```

### Log Ingestion

```text
POST /api/logs/upload
POST /api/logs/ingest
```

### Events

```text
GET /api/events
GET /api/events/{id}
```

### Alerts

```text
GET /api/alerts
GET /api/alerts/{id}
PATCH /api/alerts/{id}/status
POST /api/alerts/{id}/notes
```

### Detection Rules

```text
GET /api/rules
POST /api/rules
PATCH /api/rules/{id}/toggle
```

### Threat Intelligence

```text
GET /api/threat-intel
POST /api/threat-intel
PATCH /api/threat-intel/{id}
DELETE /api/threat-intel/{id}
```

### Administration

```text
GET /api/admin/stats
GET /api/admin/users
POST /api/admin/users
PATCH /api/admin/users/{id}
```

### Demo Data

```text
POST /api/demo/seed
DELETE /api/demo/clear
```

Interactive API documentation is available at:

```text
http://localhost:8000/api/docs
```

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

* Docker
* Docker Compose

For local development without Docker:

* Python 3.x
* Node.js
* PostgreSQL
* npm

---

## Run with Docker

The easiest way to start the complete application is:

```bash
docker compose up --build
```

Once the containers are running:

| Service           | URL                              |
| ----------------- | -------------------------------- |
| Frontend          | `http://localhost:5173`          |
| Backend API       | `http://localhost:8000`          |
| API Documentation | `http://localhost:8000/api/docs` |

The backend automatically creates the required database tables during local development and ensures that demo users, built-in detection rules, and baseline threat indicators are available.

---

## Local Development

### 1. Start PostgreSQL

Create a PostgreSQL database named:

```text
mini_siem
```

### 2. Start the Backend

```bash
cd backend

python -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt

copy .env.example .env

uvicorn app.main:app --reload
```

### 3. Start the Frontend

Open another terminal:

```bash
cd frontend

npm install

copy .env.example .env

npm run dev
```

---

## Environment Variables

### Backend

| Variable             | Description                              |
| -------------------- | ---------------------------------------- |
| `DATABASE_URL`       | SQLAlchemy PostgreSQL connection URL     |
| `JWT_SECRET_KEY`     | Secret key used for JWT signing          |
| `JWT_EXPIRE_MINUTES` | JWT token lifetime                       |
| `CORS_ORIGINS`       | Allowed frontend origins                 |
| `MAX_UPLOAD_BYTES`   | Maximum upload size                      |
| `AUTO_CREATE_TABLES` | Enables local-development table creation |

### Frontend

| Variable       | Description                                            |
| -------------- | ------------------------------------------------------ |
| `VITE_API_URL` | Backend API base URL, e.g. `http://localhost:8000/api` |

---

## Demo Credentials

The project includes three predefined demo roles:

| Role    | Username  | Password          |
| ------- | --------- | ----------------- |
| Admin   | `admin`   | `AdminPass123!`   |
| Analyst | `analyst` | `AnalystPass123!` |
| Viewer  | `viewer`  | `ViewerPass123!`  |

Use the **Admin** interface to seed or clear demo telemetry.

---

## Sample Logs

Sample log files are located under:

```text
backend/sample_logs
```

Available samples include:

```text
ssh_auth.log
web_access.log
firewall.log
application_logins.jsonl
```

Administrators and analysts can upload these files through the **Upload Logs** page.

The backend then:

1. Stores the original log content
2. Parses individual records
3. Normalizes them into SIEM events
4. Evaluates enabled detection rules
5. Generates or updates alerts
6. Returns parsing results and errors

---

## Detection Rule Engine

Detection rules are stored in the database and evaluated whenever new normalized events are created.

Each rule can define:

* JSON conditions
* Grouping fields such as `source_ip` or `username`
* Threshold
* Time window
* Severity
* Enabled state

The rule engine evaluates recent events within the configured time window and associates matching events with alerts.

When an investigation is already active, related events are linked to the existing alert rather than creating unnecessary duplicate alerts.

### Custom Rules

Custom rules created through the UI currently use a simple threshold-based pattern over an event type grouped by source IP.

---

## Security Considerations

The project follows defensive security practices throughout the simulated environment:

* Passwords are hashed using bcrypt through Passlib
* JWTs are signed server-side
* JWT credentials are never logged
* Uploaded files are restricted by extension and size
* Uploaded text is sanitized before storage
* Frontend secrets are not embedded in source code
* CORS is configured through environment variables
* Demo telemetry uses reserved documentation IP ranges
* Demo users and security events are entirely simulated

> This project is **not intended to replace a production SIEM**. It is a safe learning and portfolio project demonstrating defensive log analysis, detection, alerting, and SOC investigation workflows.

---

## Project Structure

```text
siem-security-dashboard/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── parsers/
│   │   ├── rules/
│   │   └── main.py
│   │
│   ├── sample_logs/
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   │
│   ├── package.json
│   └── .env.example
│
├── docs/
│   └── screenshots/
│
├── docker-compose.yml
└── README.md
```

> Adjust the structure above if the final repository structure differs.

---

## Project Links

* **Source Code:** https://github.com/shagunn04/siem-security-dashboard
* **API Documentation:** `http://localhost:8000/api/docs`
* **Live Demo:** Add deployed URL when available

---

## Roadmap

Future improvements include:

* [ ] Full-text search indexes
* [ ] Celery workers for large ingestion batches
* [ ] Saved searches
* [ ] Case management
* [ ] CSV export for events and alerts
* [ ] Automated backend tests
* [ ] Playwright UI smoke tests
* [ ] OpenTelemetry instrumentation
* [ ] Detection rule simulation mode
* [ ] Expanded threat intelligence integrations
* [ ] Advanced event correlation

---

## License

This project is licensed under the **MIT License**.
