# FocusGuard

An Android focus and distraction-monitoring app built with Flutter, Kotlin (Android AccessibilityService), SQLite, and a Python FastAPI content evaluation backend.

FocusGuard monitors active YouTube and YouTube Shorts playback in the background, evaluates whether the content aligns with the user's career goal and focus keywords, tracks daily behavioral metrics locally, and triggers tiered focus nudges and reminders.

## Tech Stack

- **Mobile App:** Flutter (Dart), Material UI, `flutter_local_notifications`
- **Native Android Layer:** Kotlin (`AccessibilityService`, `MediaMonitorService`, Flutter `MethodChannel`)
- **Local Storage:** SQLite (`sqflite`)
- **Backend API:** Python, FastAPI, Pydantic, Uvicorn

## Core Features

- **Native Content Capture (`android/.../AccessibilityMonitorService.kt`, `MediaMonitorService.kt`):** Foreground Android Accessibility Service with off-main-thread scanning that captures YouTube video and YouTube Shorts titles/metadata and bridges updates to Flutter via `MethodChannel`.
- **Goal-Aware Decision Engine (`lib/services/decision_engine.dart`):** Scores captured content against the user's career goal and user-defined focus keywords, caches verdicts locally by content hash to avoid duplicate API calls, and escalates interventions on unproductive streaks.
- **Custom Reminders & Nudges:** Supports user-defined reminder messages and high-priority local notifications (`IMPORTANCE_HIGH`) for focus nudges.
- **Behavioral Metrics Layer (`lib/services/behavior_analytics_service.dart`):** Aggregates daily session frequency, average session duration, night usage, productive vs. unproductive counts, distraction ratio, and daily focus score.
- **Local-First SQLite Persistence (`lib/services/db_service.dart`):** Stores `AppSessions`, `Content`, `Verdicts`, `User_Profile`, `BehavioralMetrics`, and cached verdicts locally, with offline fallback if the API is unavailable.
- **Content Scoring API (`machine_learning/api_server.py`):** FastAPI service exposing `POST /evaluate_content` returning `is_productive` and `relevance_score` (`0.0` to `1.0`).

## Local Setup

### 1. Backend Evaluation Server

```bash
cd machine_learning
pip install fastapi uvicorn pydantic
uvicorn api_server:app --host 0.0.0.0 --port 8000
```

Configure environment variables from `.env.example` and update `ApiService.evaluateContentUrl` in `lib/services/api_service.dart` to match your local server IP/port.

### 2. Flutter Android App

```bash
flutter pub get
flutter run
```

Enable the FocusGuard service under **Android Settings > Accessibility** to start live monitoring.
