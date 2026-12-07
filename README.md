<p align="center">
  <img src="frontend/public/medisense-horizontal-color.svg" alt="MediSense" width="480">
</p>

<p align="center">
  <b>A Computer Vision Assisted Medication Adherence Monitoring System</b><br>
  CSCI 490 Senior Capstone · Joseph Lorenzo Bautista
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/ESP--IDF-E7352C?logo=espressif&logoColor=white" alt="ESP-IDF">
  <img src="https://img.shields.io/badge/OpenMV-MicroPython-2B2728" alt="OpenMV">
</p>

MediSense checks whether the right compartment of a 7-day pill organizer was actually opened, which a normal medication reminder can't tell you. Every compartment has a reed switch, and an overhead camera also watches the lids, so the system can compare both readings to the schedule. It also reminds the user at the station when a dose is due and shows everything on a live dashboard with alerts, adherence history, and an optional pulse reading.

> MediSense only records physical interactions, so "opened" does not mean the pill was taken. The system does not diagnose anything or make medication decisions, and pulse readings are for information only, since this is a student prototype and not a medical device.

<p align="center">
  <img src="docs/images/rig_iso_back_left.png" alt="MediSense Rig BL" width="75%">
  <img src="docs/images/eng_draw.png" alt="MediSense Eng Drawing" width="90%">
</p>

> Rig Setup (Back Left View) Render and Drawing 

<p align="center">
  <img src="docs/images/ms_dash.png" alt="MediSense Dashboard" width="60%">
</p>

> MediSense Dashboard 


## Features

A lid opening only counts as taken when the lid sensor and the camera agree on the compartment, so a reading from just one sensor gets flagged as needing confirmation. When a dose is due, the LED under that compartment lights up and the station beeps, and pressing the Silence button quiets the buzzer for 10 minutes while the LED stays on. The dashboard shows today's doses, the latest activity and camera confidence for each compartment, whether the station and camera are online, and a full event log that can be exported as a CSV.

Alerts for missed doses, unexpected openings, openings the camera couldn't confirm, and a station that goes offline stay on the dashboard until someone acknowledges them. The history page shows on-time, late, and missed percentages over the last 7 and 30 days, and the user can take an optional pulse reading at the station after a dose by holding the Silence button for 1.5 s. Two load cells under the organizer read its weight. The user adds or changes doses in the schedule editor (for instance, "Medication A at 8:00, Mon-Fri"), and each day's dose goes into that day's compartment automatically. Everything on the dashboard is protected with a Supabase Auth login.


## How It Works

```mermaid
flowchart LR
    L["Reed switches<br/>(7 lids)"] --> E[ESP32]
    C["OpenMV camera<br/>(AprilTags)"] -- UART --> E
    P["Pulse sensor<br/>+ load cells"] --> E
    S["Silence button"] --> E
    E -- "Wi-Fi · HTTP" --> B[FastAPI backend]
    B <--> D[("Supabase<br/>PostgreSQL")]
    B --> W["Next.js dashboard"]
    E --> R["LED strip<br/>and buzzer"]
```

1. When a lid opens, the magnet on the lid moves away from the reed switch in that compartment, and the ESP32 picks it up.
2. Each lid has an AprilTag at its hinge that stands on edge while the lid is closed and lies flat facing the camera once it opens, so the camera reports which tag it sees and how confident it is.
3. The ESP32 waits up to 2.5 s for the camera and then sends one event with both readings to the backend.
4. The backend compares the event to the schedule (on time, late, unexpected, or needs confirmation), stores it, and creates an alert if something needs attention.
5. Every 30 seconds the ESP32 also sends a heartbeat with the station's status and lid states, and the backend replies with any compartment that has a dose due, which is how the station knows which LED to light and when to beep.
6. The dashboard updates within a few seconds.

A hand over the organizer can hide a tag but can't create one, so if the camera is blocked, the worst that can happen is a missed confirmation.

## Results


| Test | Result |
| --- | --- |
| Lid sensors, each of 7 lids opened 5 times | 35 / 35 correct, no cross-triggers |
| Sensor fusion, correct lid with the camera agreeing | Verified on time (pass) |
| Sensor fusion, lid opened with its tag covered | Needs confirmation (pass) |
| Sensor fusion, same dose opened again | Unexpected access (pass) |
| Sensor fusion, lid opened with no dose due | Unexpected access (pass) |
| Camera agreement on all 7 lids | 7 / 7 (pass) |
| Camera, all lids closed for 60s | 0 false opens |
| Camera, hand held over the tags for 10s | 0 false opens |
| Camera, each lid opened 5 times | Detected on all 7 lids, decision margin 0.43 to 0.82 |
| Pulse sensor, 5 readings vs a manual 10s count | Within 5 BPM on 5 / 5 (mean error 3.8 BPM) |
| Pulse reading, station to dashboard | Stored with BPM and signal quality (pass) |
| Unit tests (pytest) | 175 passing |

| Measure | Median |
| --- | --- |
| Camera confirmation after the lid opens | 625 ms |
| Lid open to event stored | ~2.2s |

## Hardware

The station has an ESP32 (ESP-WROOM-32 DevKit) on an expansion board and an OpenMV Cam H7 R2, which is mounted overhead on a 2020 aluminum extrusion frame with a 3D-printed mount. The 7-day pill organizer has a magnet and a reed switch in every compartment, along with printed 20 mm AprilTags (TAG36H11, IDs 1-7), and white LED strips keep the lighting consistent for the camera. The organizer sits on a board supported by two 1 kg load cells, each with its own HX711. A WS2812B LED strip (driven through an SN74AHCT125N level shifter on a soldered perfboard), an active buzzer, and a Silence button handle reminders at the station, and a pulse sensor takes the optional heart-rate reading.

| Part | ESP32 pin |
| --- | --- |
| Reed switches, Sun to Sat (compartments 1-7) | GPIO 13, 14, 18, 19, 21, 22, 23 |
| OpenMV camera UART (camera P4 / P5) | GPIO 16 (RX) / GPIO 17 (TX) |
| WS2812B LED strip (data) | GPIO 32 |
| Active buzzer | GPIO 27 |
| Silence button | GPIO 4 |
| Pulse sensor | GPIO 34 |
| Load cell #1 (front) HX711 DT / SCK | GPIO 25 / 26 |
| Load cell #2 (back) HX711 DT / SCK | GPIO 35 / 33 |

## Repository Layout

```
firmware-esp32/    ESP-IDF (C): lid sensors, camera UART, reminders, heartbeat, pulse sensor, load cells
firmware-openmv/   MicroPython: AprilTag detection, camera view check
backend/           FastAPI app, SQL migrations, pytest tests
frontend/          Next.js dashboard, login, schedule editor, history and pulse pages
```

## Getting Started

### Backend

The backend needs Python 3 and a Supabase project with every migration in `backend/sql/` applied in order, starting with `001`.

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# create .env with SUPABASE_URL and SUPABASE_KEY (service role key)
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API docs: http://localhost:8000/docs

### Frontend

```bash
cd frontend
npm install
# create .env.local with NEXT_PUBLIC_API_URL, NEXT_PUBLIC_SUPABASE_URL
# and NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
npm run dev
```

Open http://localhost:3000 and log in with an account created in Supabase Auth.

### Firmware

For the ESP32, copy `firmware-esp32/main/secrets.h.example` to `secrets.h` and fill it in with the 2.4 GHz Wi-Fi details and the backend URL, then run `idf.py build flash monitor` from `firmware-esp32/`. For the camera, run `firmware-openmv/detection-v3.py` in OpenMV IDE with the lighting already set, since the script locks the camera's exposure when it starts.

## API

The ESP32 uses the device endpoints on the local network, and every other `/api` endpoint needs a login token.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/events` | Device: receive a lid event, classify it, store it |
| POST | `/api/devices/heartbeat` | Device: station status and lid states, replies with doses due |
| GET | `/api/events` | Recent events, newest first |
| GET | `/api/schedule/today` | Today's doses with their status |
| GET | `/api/compartments` | The 7 compartments and their latest activity |
| GET | `/api/device` | Station and camera status |
| GET, POST | `/api/medications` | List or add medications |
| GET, POST, PATCH, DELETE | `/api/schedules` | Manage dose schedules |
| GET | `/api/alerts` | Open alerts |
| POST | `/api/alerts/{id}/ack` | Acknowledge an alert |
| GET | `/api/history`, `/api/analytics` | Dose history and on-time, late and missed percentages for 7 and 30 days |
| POST | `/api/pulse` | Device: raw pulse samples, replies with BPM and signal quality |
| GET | `/api/pulse`, `/api/pulse/{id}` | Pulse readings and one reading with its waveform |

## How Events Are Classified

`backend/app/classify.py` checks these rules in order, and the first one that matches wins.

| Rule | Status |
| --- | --- |
| Lid closed | `lid_closed` |
| No dose due within ±60 min, or the dose was already taken | `unexpected_access` |
| Camera saw a different compartment, or no camera reading | `needs_confirmation` |
| Opened more than 30 min after the scheduled time | `verified_late` |
| Otherwise | `verified_on_time` |

The `upcoming`, `due` and `missed` statuses are worked out from the schedule when it's read, and missed-dose alerts keep the dose's scheduled time so the history stays accurate.

## Testing

```bash
cd backend
source .venv/bin/activate
pytest -q
```

The 175 unit tests cover the classification, alert, analytics, device status, and pulse signal processing rules. For hardware tests, `backend/sql/test_sched_rows.sql` adds a dose that is due right now in today's compartment, and all of the test results come from the real station.

## Known Limitations

MediSense can tell that a compartment was opened, but not that the medication was taken. The ESP32 needs a 2.4 GHz WPA2-Personal network that it shares with the backend, and the camera detection depends on consistent lighting and the organizer staying in the same spot. There is only one caregiver account, the device endpoints have no authentication yet, and the pulse reading is informational and not a medical measurement.

<!-- add any more limitations found during final testing or the expo -->

## Future Work

A custom 3D-printed dock would hold the electronics and a removable pill tray, which would make the station easier to refill and keep the camera aligned. Other ideas for later are device authentication, support for multiple users, a servo that keeps a compartment locked until its dose is due, a small machine learning model compared against the AprilTag detection, and phone or email notifications for caregivers.

## Tech Stack

FastAPI · Python · Supabase (PostgreSQL) · Next.js · React · TypeScript · Tailwind CSS · ESP-IDF (C) · OpenMV (MicroPython)