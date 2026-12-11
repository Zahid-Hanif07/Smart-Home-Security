# AI-Based Smart Home Security & Voice Assistant System

**Smart CCTV Monitoring & AI-Powered Home Automation**

Academic Final Year Project — KFUEIT, Spring 2026
Authors: Zahid Hanif and Amish Abdullah

## Overview

This project is an academic smart-home security prototype combining a Python desktop monitoring application, a FastAPI backend, a Supabase data layer, a Flutter mobile client, and an ESP32 connectivity baseline.

It is intended for controlled academic evaluation. It is not a certified security product and does not guarantee identity, liveness, or physical protection.

## Main features

- Live camera monitoring with OpenCV and a PySide6 desktop dashboard.
- Motion detection and face detection using YuNet.
- Face embeddings and identity matching using OpenCV SFace.
- Owner-scoped homes, member enrollment, face records, alerts, and security logs.
- FastAPI routes for authentication-aware home, device, face, alert, log, and video operations.
- Flutter mobile views for authentication, homes, enrolled members, alerts, camera status, and authorized stream access.
- Optional owner-only push notification delivery through Firebase Cloud Messaging.
- ESP32 Wi-Fi, backend health-check, serial logging, and low-voltage input baseline.

## Important limitations

- The system uses a single-owner account model. People associated with a home are enrollment records in `home_members`; they are not documented as independent household users.
- Physical door-lock control is disabled. The ESP32 firmware does not unlock doors, drive a production relay, poll commands, or provide physical-state feedback.
- Presentation-attack detection and FaceOcc paths must not be treated as independent authorization decisions. Experimental MiniFASNet assets are evaluation-only.
- Voice-assistant model assets and related historical work are subject to academic/non-commercial restrictions and are not redistributed by this repository.
- Model binaries, biometric data, database exports, credentials, and private runtime data must remain outside a public checkout unless their specific rights and privacy status have been verified.

## Technology stack

- Python, FastAPI, Uvicorn, PySide6, OpenCV, Pydantic, pytest
- Flutter/Dart, Provider, Supabase Flutter, Firebase Messaging
- Supabase Auth, PostgreSQL, Row Level Security, Storage, and Realtime
- ESP32 Arduino firmware

## Project structure

```text
app/                 Python desktop application, backend, security, and services
mobile/              Flutter mobile application
esp32_firmware/      ESP32 connectivity and input-status baseline
supabase/            Database schema and migrations
tests/               Python tests
mobile/test/         Flutter tests
docs/                Existing project and audit records
models/              Local model directory; restricted artifacts are not public-release assets
run.py               Desktop application entry point
requirements.txt     Python dependencies
```

## Setup overview

Use a development machine and test Supabase project. Keep credentials in an untracked local `.env` file or approved secret store.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Configure the local environment with development values only. Never commit `.env`, service-role keys, JWT secrets, Firebase service-account files, device credentials, or access tokens.

Start the desktop dashboard:

```powershell
python run.py
```

Start the FastAPI backend from the project root:

```powershell
python -m app.api.main
```

The default backend port is `8085`. The health endpoint is `/health`; interactive API documentation is available at `/docs`.

Run the Flutter client:

```powershell
cd mobile
flutter pub get
flutter analyze
flutter test
```

Supply a development backend URL with `--dart-define=API_BASE_URL=...` where required. Apply `supabase/schema.sql` and reviewed migrations to a disposable development project; do not apply migrations blindly to a production database.

## Safety and privacy

Do not publish `.env` files, private keys, database dumps, backups, logs, security evidence, face images, face embeddings, biometric datasets, restricted model binaries, voice assets, virtual environments, build output, or local caches. Review every file individually before staging.

## License

No final project license is asserted in this README. Original project code, third-party libraries, pretrained models, datasets, images, and fonts may have different rights. Confirm copyright ownership and artifact-specific redistribution permissions before selecting a project license.

## Academic context

This work was developed as a KFUEIT Spring 2026 Final Year Project by Zahid Hanif and Amish Abdullah. KFUEIT branding or endorsement should not be inferred from this repository.
