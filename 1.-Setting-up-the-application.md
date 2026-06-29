# Heatstress Digital Shadow — Setup Guide

## Overview

A full-stack geospatial application for visualising urban heat stress in Middelburg, Netherlands. It consists of 4 Docker services: a React/CesiumJS frontend, a FastAPI backend, a QGIS microservice, and an Nginx-based QGIS Server for WMS.

## Prerequisites

- **Docker** & **Docker Compose** installed
- **Node.js** (only if running the frontend outside Docker)
- **Python 3** + pip (only if running the backend outside Docker)
- **Data Folder** A data folder containing all base starting maps and file structure. (Provided by project manager.)

---

## Step 1 — Clone the Repository

```bash
git clone <repo-url>
cd heatstress-digital-shadow
```

---

## Step 2 — Backend Environment Variables

```bash
cp backend/.env.example backend/.env
```

Edit `backend/.env` and fill in:

| Variable | Required | Value | Where to get it |
|---|---|---|---|
| `BAG_API_KEY` | **Yes** | Your Kadaster LVBAG API key | Register at [developer.kadaster.nl](https://developer.kadaster.nl/), create an app, and request access to the **LVBAG Individuele Bevragingen** API. The key is shown in your app's dashboard. |
| `BASE_URL` | **Yes** | `https://api.bag.kadaster.nl/lvbag/individuelebevragingen/v2/` | Already pre-filled in `.env.example` — no action needed unless the endpoint changes. |
| `EP_ONLINE_API_KEY` | No | Your EP-Online API key | Go to [ep-online.nl/PublicData](https://www.ep-online.nl/PublicData) and request a public data API key. If omitted, energy label data is simply skipped — everything else still works. |

---

## Step 3 — Frontend Environment Variables

```bash
cp frontend/.env.example frontend/.env.local
```

Edit `frontend/.env.local`:

```
VITE_CESIUM_ION_TOKEN=your_token_here
```

| Variable | Required | Where to get it |
|---|---|---|
| `VITE_CESIUM_ION_TOKEN` | **Yes** (for full basemap picker) | Create a free account at [ion.cesium.com](https://ion.cesium.com/tokens), go to **Access Tokens**, and create a new token with default scopes. Copy the token string. |

> Without this token the map still loads (CartoDB basemap works without Ion), but the basemap picker options like Bing Maps and Esri imagery will return 401 errors.

---

## Step 4 — Data folder

Make sure you have replaced the standard data folder with the provided data folder before you start the application for the first time. (Contact project manager for folder)

---

## Step 5 — Start All Services

```bash
docker compose up -d
```

This starts all 4 services:

| Service | URL | Description |
|---|---|---|
| Frontend | [http://localhost:5173](http://localhost:5173) | React + CesiumJS 3D map |
| Backend | [http://localhost:8000](http://localhost:8000) | FastAPI (BAG/EP-Online/QGIS session API) |
| QGIS Microservice | [http://localhost:9000](http://localhost:9000) | PET raster computation |
| Nginx (QGIS Server) | [http://localhost:8010](http://localhost:8010) | WMS/WFS via FastCGI |

---

## Running Without Docker (Frontend Only)

If you only need the frontend locally:

```bash
cd frontend
npm install
npm run dev
```

> The frontend dev server proxies `/backend` to `http://backend:8000` and `/nginx` to `http://nginx:80`. These hostnames resolve inside Docker's network — if running outside Docker, the backend and QGIS services must be reachable or the proxy config in `vite.config.ts` needs updating.

## Running Without Docker (Backend Only)

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

---

## API Keys Summary

| Key | Service | Cost | URL |
|---|---|---|---|
| **BAG API Key** | Kadaster LVBAG | Free | [developer.kadaster.nl](https://developer.kadaster.nl/) |
| **EP-Online API Key** | EP-Online | Free | [ep-online.nl/PublicData](https://www.ep-online.nl/PublicData) |
| **Cesium Ion Token** | Cesium Ion | Free tier | [ion.cesium.com/tokens](https://ion.cesium.com/tokens) |

---

## Data Folder

In order to run the application properly a data folder is needed. This should be provided by the project managers. 

The `data/` directory is bind-mounted into both the QGIS microservice (`/data`) and QGIS Server (`/io/data`). It contains session-specific QGIS project files (`map.qgz`) and computed PET rasters. No manual setup needed — the services create files here at runtime.

---

## Troubleshooting

- **WMS tiles not loading?** Make sure both the `qgis` and `nginx` containers are running. Check `docker compose logs nginx` for errors.
- **Building click returns no data?** Verify your `BAG_API_KEY` is valid — test with `curl -H "X-Api-Key: YOUR_KEY" "https://api.bag.kadaster.nl/lvbag/individuelebevragingen/v2/panden/0687100000000816"`.
- **Basemap picker shows 401?** Your `VITE_CESIUM_ION_TOKEN` is missing or invalid. The default CartoDB basemap still works without it.
- **QGIS Server platform error on ARM Mac?** The `qgis-server` image is `linux/amd64` only — Docker Desktop's Rosetta emulation handles it, but it may be slow.
