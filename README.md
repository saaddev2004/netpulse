# NetPulse

**Website and server monitoring with HTTP, HTTPS, and ICMP.** NetPulse tracks uptime and response times, then records outages, slow responses, and recoveries as separate events.

[Live dashboard](https://netpulse-frontend-nine.vercel.app/) · [Screenshots](#screenshots) · [Run locally](#run-locally) · [Testing](#testing-and-verification) · [API](#api-reference)

![NetPulse overview with target health, six hours of response times, rolling availability, and recent incidents](screenshots/overview.webp)

## How NetPulse handles incidents

A service can start responding again and still be too slow. NetPulse tracks reachability and latency separately so that a recovery does not hide a performance problem.

For example, consider an HTTP target with a **500 ms warning** threshold and a **1,000 ms critical** threshold.

| Check result | Target state | What happens |
| --- | --- | --- |
| 39 ms | Online | NetPulse records the first successful check. |
| Timeout | Offline | An outage opens. |
| Two more timeouts | Offline | The third consecutive failure triggers a single repeated-failure event. |
| 720 ms | Warning | The outage closes and a latency warning opens. |
| 41 ms | Online | The warning resolves. |

Each check adds a row to the response history. The event log highlights changes in state, so repeated checks during one outage do not create a new outage every time.

## Screenshots

These snapshots show one monitoring session. The [live dashboard](https://netpulse-frontend-nine.vercel.app/) may show different targets and results.

<details>
<summary><strong>Monitored targets</strong> · Filter by status, run checks, or export CSV files</summary>

![Monitored targets with status filters, HTTP and ICMP methods, last check times, and CSV exports](screenshots/targets.webp)

</details>

<details>
<summary><strong>Target details</strong> · Inspect latency, thresholds, and individual checks</summary>

For the GitHub target, 5,993 of 6,007 recorded checks succeeded. The dashboard reports 99.77% availability for that sample.

![GitHub target with a 24-hour response chart, availability breakdown, configuration, and recent checks](screenshots/target-details.webp)

</details>

<details>
<summary><strong>Event log</strong> · Follow an incident from detection to recovery</summary>

[Open the full event log screenshot](screenshots/event-log.webp)

<img src="screenshots/event-log.webp" alt="Scrollable history of warning, critical, and recovery events with resolution status" width="391">

</details>

## Architecture

| Component | Tools | Responsibility |
| --- | --- | --- |
| Dashboard | React, Vite, Tailwind CSS | Compare targets, inspect response history, and manage thresholds. |
| REST API | Node.js, Express, Zod | Validate requests, manage targets, and serve metrics and CSV reports. |
| Monitoring | Axios, ping | Run HTTP(S) and ICMP checks, measure latency, and evaluate state changes. |
| Storage | MySQL | Store target settings, individual results, and incident history. |

The backend skips overlapping checks for the same target. It stores configuration in `monitored_targets`, check history in `monitoring_results`, and incident transitions in `events`.

## Run locally

Use Git, Node.js 18 or later, npm 9 or later, and MySQL 8. For ICMP checks, the backend host also needs a working `ping` command and permission to use it.

### 1. Clone and install

```bash
git clone https://github.com/saaddev2004/netpulse.git
cd netpulse
npm --prefix backend install
npm --prefix frontend install
```

### 2. Initialize MySQL

From the repository root, open the MySQL command-line client with an account that can create a local database. Run these commands at the MySQL prompt.

```sql
CREATE DATABASE IF NOT EXISTS network_monitor_db;
USE network_monitor_db;
SOURCE backend/schema.sql
```

Alternatively, open [backend/schema.sql](backend/schema.sql) in MySQL Workbench and run it against the selected database.

### 3. Configure the backend

Create `backend/.env` using the [environment template](.env.example). Replace the example username and password with credentials for your local database. Keep this file out of version control.

```dotenv
NODE_ENV=development
PORT=5000
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=network_monitor_db
RESULT_RETENTION_DAYS=30
REPEATED_FAILURE_THRESHOLD=3
```

### 4. Start both services

Open two terminals at the repository root. Start the API in the first terminal.

```bash
npm --prefix backend run dev
```

Check [API health](http://localhost:5000/api/v1/health), then start the dashboard in the second terminal.

```bash
npm --prefix frontend run dev
```

Open the local URL printed by Vite, usually [localhost:5173](http://localhost:5173). In **Monitored Targets**, add a website you control, select **Check Now** on its details page, and confirm that a new result appears in **Recent Probe Cycles**.

## Testing and verification

Run the backend suite from the repository root with the Node.js test runner.

```bash
npm --prefix backend test
```

The previously recorded run passed **43 of 43 tests**. Run the command above to check your current revision.

| Area | Cases covered |
| --- | --- |
| API | Invalid payloads, missing targets, disabled checks, and database health failures |
| Monitoring | Threshold boundaries, slow recovery, duplicate incidents, and overlapping checks |
| Scheduling | Stopping checks for disabled or deleted targets |
| Reports | CSV quoting, empty result sets, and spreadsheet formula escaping |

## API reference

The local API base URL is `http://localhost:5000/api/v1`. Replace `:id` with a target ID.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Check API and database health |
| GET | `/dashboard/summary` | Read dashboard metrics |
| GET, POST | `/targets` | List or create monitored targets |
| GET, PATCH, DELETE | `/targets/:id` | Read, edit, or remove a target |
| PATCH | `/targets/:id/enabled` | Pause or resume monitoring |
| POST | `/targets/:id/check` | Run a manual check |
| GET | `/targets/:id/history` | Read previous check results |
| GET | `/targets/:id/uptime` | Read target availability |
| GET | `/events` | Filter incidents and recoveries |
| GET | `/targets/reports/targets.csv` | Export target configuration |
| GET | `/targets/reports/results.csv` | Export monitoring results |

For example, request unresolved incidents from your local API.

```bash
curl "http://localhost:5000/api/v1/events?isResolved=false"
```

---

Built by [Muhammad Saad](https://github.com/saaddev2004) · [Project repository](https://github.com/saaddev2004/netpulse)
