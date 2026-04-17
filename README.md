# LayaCheck v2

A rebuilt version of your Bharatanatyam rhythm analysis project with:
- upload video with or without audio
- optional separate audio upload
- built-in reference track support
- live camera recording from the browser
- MediaPipe-based movement extraction
- librosa beat detection
- beat-by-beat timing comparison
- PNG plots, CSV export, and PDF report generation
- dark UI close to your original layout

## Your current versions this project is designed around
- Python 3.13.5
- Node 20.20.0
- npm 10.8.2

## Input behavior
1. If the uploaded video contains audio, that audio is used.
2. If the video has no audio, uploaded separate audio is used.
3. If neither is available, the selected built-in track is used.
4. If none of the above exist, analysis is blocked with a clear error.

## Important hosting note
The frontend is easy to host on Vercel.
The backend is intentionally kept as a normal FastAPI app because MediaPipe, OpenCV, beat detection, and PDF generation are much better suited to local/private use than serverless video processing.

### Best deployment for your personal use
- host the frontend on Vercel if you want
- run the backend privately on your own laptop when you need it

That gives you a clean UI online, while keeping the heavy analysis local and reliable.

---

## Folder structure

```text
layacheck_v2/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── processing/
│   ├── reports/
│   ├── sample_tracks/
│   └── temp/
├── frontend/
│   ├── src/
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
└── README.md
```

---

## Backend setup

Open terminal in `backend`:

```bash
cd backend
python -m uvicorn app:app --reload --port 8000
```

Backend URLs:
- API root: `http://localhost:8000`
- health: `http://localhost:8000/health`
- tracks list: `http://localhost:8000/tracks/list`

### Add built-in tracks
Drop `.mp3`, `.wav`, `.m4a`, or `.ogg` files into:

```text
backend/sample_tracks/
```

They will automatically appear in the frontend dropdown.

---

## Frontend setup

Open terminal in `frontend`:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL:
- `http://localhost:5173`

The Vite config already proxies `/api` to `http://localhost:8000`.

---

## How to use

### Option 1: Upload a video with audio
- Upload dance video
- Click **Analyze**
- LayaCheck extracts the video audio automatically

### Option 2: Upload a silent video + separate audio
- Upload video
- Upload audio file
- Click **Analyze**

### Option 3: Upload a silent video + choose built-in track
- Upload video
- Select a built-in track from dropdown
- Click **Analyze**

### Option 4: Live recording
- Select a track or upload audio first
- Start camera
- Start recording
- Stop recording
- Click **Analyze**

---

## Outputs generated
For each analysis run, the backend creates a new report folder inside:

```text
backend/reports/<job_id>/
```

That folder contains:
- `LayaCheck_Report.pdf`
- `beat_analysis.csv`
- `timeline.png`
- `deviation.png`
- `audio_beats.png`

---

## What the analysis actually measures
This version is focused on **rhythm accuracy**, not posture correction.

It does:
- extract lower-body movement using MediaPipe landmarks
- estimate dancer step moments using ankle and heel motion
- detect beats from audio using librosa
- compare each detected step with the nearest beat
- classify timing quality and highlight worst mistake windows

It does **not** do posture scoring.

---

## Notes about accuracy
This project works best when:
- the full body is visible
- feet are clearly seen
- the camera is reasonably stable
- the background is not too cluttered
- the music is clear and not too noisy
- the video is short to medium length

Since you said you will use only simple videos, this is a good fit.

---

## Vercel notes for frontend only
If you want to deploy just the frontend:
- import the `frontend` folder into Vercel
- optionally set `VITE_API_BASE` to your backend URL if not using local proxy

For local use, you do not need that.

---

## Files you may want to customize
- `frontend/src/styles.css` → UI styling
- `frontend/src/App.jsx` → layout and workflow
- `backend/processing/steps.py` → step detection logic
- `backend/processing/beats.py` → beat extraction behavior
- `backend/processing/report.py` → PDF and plots

---

## Reality note
This is a solid working rebuild, but rhythm analysis from normal video is still an approximation. The generated accuracy depends on pose visibility, foot clarity, video timing quality, and how closely the detected motion peaks match actual foot strikes.

That said, for a final-year project with simple videos, graphs, CSV, and PDF reporting, this is a strong and user-friendly base.
