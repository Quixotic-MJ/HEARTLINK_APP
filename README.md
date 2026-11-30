# HeartLink

## App Purpose
HeartLink is a heart-health companion for adults who want to look after their heart, including people at risk. Users
log blood pressure, pulse, meals (tracked for sodium), sleep and exercise, and the app turns that into daily habit
feedback, recipe and exercise suggestions, and a 10-year Heart risk estimate. It reacts to risky readings with clear
emergency guidance and reminds users to get a timely in-person checkup.

HeartLink isn't made for people with heart disease, a past stroke, kidney disease, or who are pregnant. A health check
before setup advises them not to use it unless their doctor said they can.

> **Academic Capstone & Scope Note:**
> HeartLink is an applied undergraduate Capstone Research Project (**Capstone 2 at Cebu Technological University - Main Campus / CTU Main**) developed with a scalable startup vision. The clinics listed in the app are part of a curated public directory to help users locate nearby healthcare facilities; HeartLink has no commercial affiliation with these clinics. Independent medical experts review a sample of cases on the web portal so we can build datasets from their feedback; nobody monitors users through the portal. HeartLink is a supportive wellness tool (not a diagnostic medical device) and encourages professional doctor consultations whenever warning signs come up.

## 🏗️ System Architecture

```mermaid
flowchart TB
    %% Clients
    subgraph Client Tier
        Mobile[📱 Mobile App\nExpo / React Native]
        Web[🖥️ Web Portal\nVite / React]
    end

    %% Application API
    subgraph Application Tier
        API[⚡ FastAPI Gateway\nPython 3.11]

        subgraph Backend Services
            AuthSvc[Auth Service]
            TeleSvc[Health Logs & Steps]
            StorageSvc[Storage Service]
            CompSvc[Companion AI Service]
            ScoreSvc[Heart Risk & Habits Engine]
            ReviewSvc[Case Review & Dataset]
        end

        %% Internal wiring
        API --> AuthSvc
        API --> TeleSvc
        API --> StorageSvc
        API --> CompSvc
        API --> ScoreSvc
        API --> ReviewSvc
    end

    %% Data Tier
    subgraph Data Tier
        DB[(🗄️ Supabase PostgreSQL)]
        Auth[(Supabase Auth)]
        Storage[(Supabase Storage)]
    end

    %% External Services
    subgraph External Services
        Groq[🧠 Groq LLM API]
        Push[🔔 Expo Push]
        Mail[✉️ Brevo Email]
    end

    %% On the phone
    HC[❤️ Health Connect\nAndroid step data]

    %% Connections
    Mobile -- HTTPS/JSON --> API
    Web -- HTTPS/JSON --> API
    HC -- steps --> Mobile

    AuthSvc --> Auth
    AuthSvc --> DB
    AuthSvc --> Mail
    TeleSvc --> DB
    StorageSvc --> Storage
    ScoreSvc --> DB
    ReviewSvc --> DB
    CompSvc -- HTTP POST --> Groq
    API --> Push
```

### Components overview

* **Mobile App** (`HeartLink-mobile/`): for users (and family members who follow them) to log and track daily health data. Expo / React Native.
* **Web Portal** (`HeartLink-web/`): for medical experts and administrators: case review, Model Check, content (recipes, exercises, clinics, barangay contacts) and user management. It also has the public landing page. Vite / React.
* **Backend API** (`backend/`): Python 3.11 / FastAPI. Business logic, login and permissions, health data, case review, and the Heart risk and habits scores.
* **Database & Services**: Supabase (PostgreSQL, Auth, Storage). Groq's LLM API powers the optional Companion AI and progress summaries. Expo Push sends notifications; Brevo sends sign-up emails.

**Only the backend talks to Supabase.** The mobile app and web portal call the backend; direct table access with the public Supabase key is blocked (migration 020).

### How the scores work
* **Heart risk (the main number):** the chance of a heart attack or stroke in the next 10 years, from the American Heart Association's PREVENT equations, for ages 30 to 79. It's an estimate to discuss with a doctor, not a diagnosis, and it hasn't been reviewed by an expert or tested on Filipino users. Details: `backend/app/ml/HEART_RISK.md`.
* **Heart health habits (daily progress):** each area (blood pressure, activity, sleep, nicotine, body weight, diet) gets points based on the American Heart Association's Life's Essential 8, and the score is the average of the areas with data. HeartLink's own blood pressure rules set limits on it. It isn't the official score and hasn't been validated. Brisk walking from step tracking counts as activity minutes. Details: `backend/app/ml/HEART_SCORE.md`.
* **At setup:** a linear regression trained on NHANES 2017-2018 gives a starting habits score from the setup answers. Details: `backend/app/ml/STARTING_SCORE.md`.
* **Levels:** 80–100 Stable · 60–79 Moderate · 50–59 Elevated Risk · 1–49 Critical.
* **Not scored:** the optional oxygen reading (SpO2) is a safety check only: 88% or lower opens the emergency guidance, 89–92% suggests contacting a doctor (limits from MedlinePlus and Cleveland Clinic).

## 👥 User Roles & Access

| Role | Where | What they do |
|------|-------|--------------|
| **User** | Mobile app | Log vitals, meals, exercise and sleep; see their Heart risk, habits and suggestions; find nearby clinics and their nearest barangay's emergency contacts. |
| **Family member** | Mobile app | Follows a user who invited them: sees their week and gets alerts for emergency readings. |
| **Medical Expert: Cardiologist** | Web portal | Reviews the health part of each sampled case, and approves a case before it joins the dataset. |
| **Medical Expert: Dietitian** | Web portal | Checks the recipes suggested for a case. |
| **Medical Expert: Physical Therapist** | Web portal | Checks the exercises suggested for a case. |
| **Admin** | Web portal | Users, content (recipes, exercises, clinics, barangay contacts), broadcasts, feedback; picks the weekly case sample. |
| **Super Admin** | Web portal | Everything an Admin can do, plus creating staff accounts and verifying clinicians. |

New staff get a one-time temporary password and must set their own on first login.

## 📁 Repository Structure

```plaintext
CAPSTONE-2/
├── backend/               # FastAPI server, scores, case review, database migrations (backend/supabase)
├── HeartLink-web/         # Web admin & expert portal, and the landing page
├── HeartLink-mobile/      # Mobile app
├── docker-compose.yml     # Local development with Docker (see DOCKER.md)
├── DOCKER.md              # Team guide: run the backend + portal with Docker
└── render.yaml            # Backend hosting settings (Render)
```

## 🌐 Deployments & Environments

| Component | Provider | Branch | URL |
|-----------|----------|--------|-----|
| **Backend API (live)** | Render | `main` | `https://heartlink-app-b8ba.onrender.com` |
| **Backend API (staging)** | Render | `staging` | `https://heartlink-staging.onrender.com` |
| **Web Portal (live)** | Vercel | `main` | `https://heartlink-admin-six.vercel.app` |
| **Web Portal (staging)** | Vercel | `staging` | `https://heartlink-admin-git-staging-quixotic-mjs-projects.vercel.app` |
| **Mobile app** | Expo (EAS Build) | — | Android APKs: `preview` profile uses staging, `production` uses live (`HeartLink-mobile/eas.json`) |
| **Database & Storage** | Supabase | shared | Managed service |

**Branches:** work happens on feature branches, merges into `staging` for testing, then into `main` (the live site). Staging and live share **one Supabase database**, so database changes reach the live app right away. See [backend/supabase/README.md](backend/supabase/README.md) for how to change the database safely. The free Render services sleep after 15 minutes, so the first request can take up to a minute.

## ⚙️ Prerequisites

* **Python 3.11** (backend)
* **Node.js 20+** and `npm` (web portal and mobile app)
* **Expo Go** on your phone, or an Android/iOS emulator
* Or **Docker Desktop** to run the backend and portal without installing Python/Node for them (see below)

## 🚀 Local Development Setup

The secret values for the `.env` files (Supabase keys, login secret, email and AI keys) aren't in this repository. Ask the project lead for them.

### Option A: Docker (recommended for the team)
Runs the backend and web portal with one command. Full guide: **[DOCKER.md](DOCKER.md)**.
```bash
cp backend/.env.example backend/.env   # then fill in the values (ask the project lead)
docker compose up --build
```
Backend: http://localhost:8000 · Portal: http://localhost:5173 · Mobile app: see step 3 below.

### Option B: Run each part yourself

**1. Backend API (FastAPI)**
```bash
cd backend
pip install -r requirements.txt
cp .env.example .env   # then fill in the values
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
Runs on http://localhost:8000. `--host 0.0.0.0` lets your phone reach it over Wi-Fi.

**2. Web Admin Portal (React/Vite)**
```bash
cd HeartLink-web
npm install
cp .env.example .env
npm run dev
```
Runs on http://localhost:5173 and forwards `/api` calls to the backend.

**3. Mobile App (React Native/Expo)**
```bash
cd HeartLink-mobile
npm install
cp .env.example .env   # set EXPO_PUBLIC_API_URL=http://<your computer's Wi-Fi IP>:8000
npx expo start --go
```
Scan the QR code with Expo Go (same Wi-Fi as the computer), or press `a` / `i` for an emulator. `--go` is needed because the project also supports installed builds. Step tracking only works in an installed Android build, not in Expo Go.

### Tests
* Backend: `cd backend && pytest`
* Web portal: `cd HeartLink-web && npm test`
* Mobile app: `cd HeartLink-mobile && npx jest`

## 📚 More documentation
* [DOCKER.md](DOCKER.md): Docker setup for the team
* [backend/README.md](backend/README.md) · [HeartLink-web/README.md](HeartLink-web/README.md) · [HeartLink-mobile/README.md](HeartLink-mobile/README.md)
* [backend/supabase/README.md](backend/supabase/README.md): making database changes
* `backend/app/ml/`: how the Heart risk, habits and starting scores are calculated, with sources
