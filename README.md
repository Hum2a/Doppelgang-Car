# Doppelgang-Car

**Upload a photo. Meet the car that fits your face.**

[![Live site](https://img.shields.io/badge/demo-doppelgang--car.vercel.app-0f172a)](https://doppelgang-car.vercel.app)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-2563eb)](LICENSE)
[![Nuxt 3](https://img.shields.io/badge/frontend-Nuxt%203-00dc82)](https://nuxt.com)
[![Flask](https://img.shields.io/badge/api-Flask-000000)](https://flask.palletsprojects.com)

Doppelgang-Car is a small web app that estimates age, gender, and emotion from a portrait, scores those against a built-in car catalogue, then looks up specifications and a photo for the winner. The page you see is a Nuxt app. The matching runs in a Flask API on your machine or a host you control.

The live frontend is [doppelgang-car.vercel.app](https://doppelgang-car.vercel.app). The in-app title is spelled **Doppelgan-Car**. Matching on that site only works when the build was pointed at a running API.

<p align="center">
  <img src="client/public/Doppelgan-Car.png" alt="Doppelgang-Car logo: a split silver and blue car face inside a round badge" width="220">
</p>

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [How matching works](#how-matching-works)
- [API](#api)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Privacy](#privacy)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- Upload a portrait, preview it, and clear it before you send it.
- DeepFace reads age, dominant gender, and dominant emotion. The image is resized to 256×256 first, and TensorFlow is pinned to CPU.
- A scored catalogue picks a make, model, and year. Age counts for more than emotion, and emotion counts for more than gender. If nothing scores above 3, a catalogue entry is chosen at random.
- [API Ninjas Cars](https://api-ninjas.com/api/cars) fills in specifications. If the lookup fails, the response still names the matched car and includes an `error` field.
- [Unsplash](https://unsplash.com/developers) supplies a photo when `UNSPLASH_ACCESS_KEY` is set. Otherwise the response uses a placeholder image URL.
- An About page lives at `/about`. The default layout does not mount the navbar component, so open that path directly.

## Tech stack

| Layer | What it uses |
| --- | --- |
| Frontend | Nuxt 3, Vue 3, Vue Router, one global stylesheet |
| API | Flask, Flask-CORS, `python-dotenv` |
| Vision | DeepFace, OpenCV, NumPy, TensorFlow CPU, tf-keras |
| Data | API Ninjas Cars API, optional Unsplash search |
| Hosting | Frontend on Vercel. The API is written to honour `PORT` and bind on `0.0.0.0`, which suits hosts such as Render. |

`redis` is listed in `server/requirements.txt`. The Redis client in `server/app.py` is commented out, so you do not need a Redis server to run the app.

## Getting started

### Prerequisites

- Node.js 18 or newer (Nuxt 3.15)
- Python 3.9 or newer
- A free [API Ninjas](https://api-ninjas.com/api/cars) key

DeepFace downloads model weights on first analysis. That needs network access and a bit of disk. The first request is slower than the ones after it.

### Install the API

```bash
cd server
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `server/.env`. Leave values empty rather than inventing them, except `API_KEY`, which the car lookup needs:

```bash
API_KEY=
BASE_URL=https://api.api-ninjas.com/v1/cars
UNSPLASH_ACCESS_KEY=
PORT=5000
```

| Variable | Required | Role |
| --- | --- | --- |
| `API_KEY` | Yes, for real specifications | Sent as `X-Api-Key` to API Ninjas |
| `BASE_URL` | No | Defaults to `https://api.api-ninjas.com/v1/cars` |
| `UNSPLASH_ACCESS_KEY` | No | Car photo search. Omitted results use a placeholder URL |
| `PORT` | No | Defaults to `5000` |

### Run the API

```bash
python app.py
```

Flask listens on `0.0.0.0:$PORT` (locally, <http://127.0.0.1:5000>). `app.py` starts debug mode. See [SECURITY.md](SECURITY.md) before you expose that process to the internet.

### Install the frontend

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

Open <http://localhost:3000>. The page reads `VITE_API_URL` and, if that variable is unset, calls `http://127.0.0.1:5000`. Restart the dev server after you change `.env`.

```bash
VITE_API_URL=http://127.0.0.1:5000
```

`server/app.ipynb` is an old notebook from early dependency experiments. The app you run is `server/app.py`.

## Scripts

From `client/`:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Nuxt dev server on port 3000 |
| `npm run build` | Production build |
| `npm run generate` | Statically generate the frontend |
| `npm run preview` | Serve the production build locally |
| `npm run postinstall` | `nuxt prepare` (runs after install) |

From `server/`, with the virtual environment active:

```bash
python app.py
```

There is no root package, no test runner, and no lint script.

## How matching works

1. The browser posts the file as multipart field `file` to `POST /process-photo`.
2. The file is saved under `server/uploads/` with a scrubbed filename, then resized.
3. DeepFace returns age, `dominant_gender`, and `dominant_emotion`.
4. `advanced_match_car` scores the catalogue in `server/app.py` (Ferrari 488 GTB, Lamborghini Huracan, Tesla Model S, Mercedes-Benz E-Class, Ford F-150, Volkswagen Beetle, Jeep Wrangler, Toyota Corolla).
5. The API asks API Ninjas for that make, model, and year, asks Unsplash for an image, and returns both as JSON.

`map_features_to_car` is still in `app.py` and is not called by the route. The live matcher is `advanced_match_car`.

## API

### `POST /process-photo`

Multipart form with one field, `file` (an image). No other routes are registered.

**200** — the API Ninjas object for the first hit, plus `image_url`. Field names depend on API Ninjas (city and highway MPG, cylinders, and so on). A lookup miss still returns the catalogue make, model, and year, with `error` set:

```json
{
  "car": {
    "make": "Tesla",
    "model": "Model S",
    "year": 2023,
    "image_url": "https://images.unsplash.com/...",
    "error": "Exact match not found, using fallback values"
  }
}
```

**400** — `{ "error": "No file uploaded" }`

**500** — `{ "error": "Facial analysis failed or no faces detected" }` when DeepFace finds no face or throws. The browser shows a generic “Something went wrong” message for any failed response.

## Project structure

```
Doppelgang-Car/
├── client/                  # Nuxt 3 app
│   ├── components/          # Card, Footer, Navbar (not mounted by the layout)
│   ├── layouts/default.vue  # Renders the current page only
│   ├── pages/index.vue      # Upload, preview, and result
│   ├── pages/about.vue      # Short about copy
│   ├── public/              # Logo and favicon
│   ├── styles/global.css
│   ├── nuxt.config.ts       # Active Nuxt config
│   └── nuxt.config.js       # Same settings, unused when the .ts file is present
├── server/
│   ├── app.py               # Flask app and car catalogue
│   ├── app.ipynb            # Early experiment notebook
│   ├── requirements.txt
│   └── .env.example
├── LICENSE
└── README.md
```

`server/uploads/` is created at runtime and is gitignored.

## Deployment

**Frontend.** `npm run build` in `client/`, then host the Nuxt output. On Vercel the project is already published at <https://doppelgang-car.vercel.app>. Set `VITE_API_URL` to the public origin of the Flask app (no path, no trailing slash) before the build, for example `https://your-api.example.com`. The browser calls that origin directly, so the API must allow the site’s origin.

**API.** Install `server/requirements.txt` on the host, set `API_KEY`, `UNSPLASH_ACCESS_KEY`, and `PORT`, and start `app.py`. The process binds to `0.0.0.0` and reads `PORT`, which is what Render and similar hosts expect. DeepFace’s model files need a writable disk and enough memory for TensorFlow. The first request after a cold start is the slow one.

This repository does not ship a Dockerfile, a Render blueprint, or a GitHub Actions workflow.

## Privacy

Analysis runs inside the Flask process. The photo is not uploaded to API Ninjas or Unsplash. Those calls only include the matched make, model, and year (Unsplash also gets a text query such as `Tesla Model S car`).

The saved file in `server/uploads/` is not removed after a successful or failed analysis. Delete that directory yourself if you do not want to keep portraits, and do not commit it.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md). Questions about running the app are covered in [SUPPORT.md](SUPPORT.md). History is summarised in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. Copyright (c) 2026 Humza Butt. See [LICENSE](LICENSE).

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a) — [Hum2a/Doppelgang-Car](https://github.com/Hum2a/Doppelgang-Car)
