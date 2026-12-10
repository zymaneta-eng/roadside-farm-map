# 🍊 Roadside Farm Map (`roadside-farm-map`)

[![React 19](https://img.shields.io/badge/React-19-61dafb.svg)](https://react.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%7C%20Realtime-3ecf8e.svg)](https://supabase.com/)
[![PWA](https://img.shields.io/badge/PWA-installable-orange.svg)](#-key-features)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI previews of the commercial `roadside-farm-map` application. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

**Live demo:** https://u-dorogi.vercel.app

A hyperlocal, **mobile-first map of roadside farm stands**. Farmers drop a pin and publish their produce, prices, stock and hours in under a minute; buyers see who is selling **right now**, get a driving route and contact the seller. Ships as an installable **PWA** and as a **Telegram Mini App**, in four languages (English, Spanish, Ukrainian, Russian). Launched for the Valencia and Alicante citrus belt.

---

## 🎯 Who It Is For

- **Small farmers and growers** who sell oranges, vegetables, honey or olive oil from a car or a table by the road and need buyers to find them today, not next week.
- **Buyers, locals and tourists** who want fresh produce straight from the grower and need to know whether the stand is still open before they drive there.
- **Agricultural co-ops, regional tourism and local-market organisers** who want a white-label map of direct-sale points.

---

## ✨ Key Features

- **Live map of active stands** — open / closing-soon status, category dropdown, "open now only" switch, real-time updates for every visitor when a stand opens, changes or closes.
- **Stands expire by design** — each stand lives from 15 minutes to 16 hours, so the map never shows a farmer who went home hours ago.
- **Three-step "add a stand" wizard** — location (GPS or tap on the map), product (preset catalogue or a custom product with its own icon), hours and contacts. Photo from the camera or an illustrated template.
- **Seller self-service** — edit price, stock level, hours, photos and description; extend by an hour; take the stand down. No account and no password: ownership is a device-bound token.
- **In-app routing** — the driving route is drawn on the app's own map with time and distance; a single tap hands off to Google Maps for turn-by-turn navigation.
- **Buyer Q&A** — comments under each stand; seller replies are verified and marked by the server.
- **Seller plans (Free / Pro / Top)** — highlighted and gold pins, higher place in the list, up to 10 photos, visible call / WhatsApp buttons, "Freshly picked today" badge, promo banner, view and click statistics.
- **Installable** — Android install prompt on first visit, "Add to Home Screen" guide on iOS, offline-cached map tiles.
- **SEO-ready** — Open Graph preview, JSON-LD, sitemap and crawlable multilingual description.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Clients["Clients"]
        PWA["Installable PWA\n(Android / iOS / desktop)"]
        TMA["Telegram Mini App"]
    end

    subgraph Front["React 19 SPA (Vite, Tailwind 4)"]
        MAP["Leaflet + MapLibre\n(OpenFreeMap vector tiles)"]
        UI["Wizard · Stand sheet · Nearby list\nEdit · Plans · Route card"]
        SW["Service Worker\n(tile cache, app shell)"]
    end

    subgraph Backend["Supabase"]
        PG[("Postgres\nRLS + column grants")]
        RPC["SECURITY DEFINER RPCs\ncreate / update / extend / remove\ncomments · plans · stats"]
        RT["Realtime\n(spots, comments)"]
        ST["Storage\n(stand photos)"]
    end

    OSRM["OSRM routing"]
    GM["Google Maps\n(navigation hand-off)"]

    PWA --> Front
    TMA --> Front
    UI -->|read| PG
    UI -->|write| RPC --> PG
    PG --> RT --> UI
    UI --> ST
    UI --> OSRM
    UI --> GM
    MAP --- UI
    SW --- MAP
```

---

## 🔐 Security Model

| Concern | Approach |
|---|---|
| Writes | Clients can only **read** tables. Every write goes through a `SECURITY DEFINER` function with `search_path = ''` and server-side validation. |
| Ownership without accounts | 32 random bytes kept on the device; only its SHA-256 hash is stored, and that column is not readable by clients. |
| Seller contacts | Phone and Telegram are not exposed by the table API. They are returned only for paid stands, or to the owner. |
| Abuse limits | Active stands per device, comment rate per stand, lifetime bounds, photo count per plan, validated prices, lengths and photo URLs. |
| Photos | Client-side resize to 1000 px JPEG; bucket accepts JPEG only, ≤ 2 MB, no overwrite. |
| Paid plans | Requested from the app, approved by an administrator only; approval functions are not callable by clients. |
| Hosting | Static build on Vercel, strict security headers, only the public anon key in the bundle. |

---

## 🔄 Stand Lifecycle

```mermaid
sequenceDiagram
    participant F as Farmer (device token)
    participant API as Supabase RPC
    participant DB as Postgres
    participant B as Buyers (Realtime)

    F->>API: create_spot(product, prices, hours, photos)
    API->>DB: validate, store hash of token
    DB-->>B: INSERT → pin appears
    F->>API: update_spot / extend_spot
    API->>DB: owner check, validate
    DB-->>B: UPDATE → card refreshes
    F->>API: remove_spot (or time runs out)
    API->>DB: expires_at = now()
    DB-->>B: UPDATE → pin disappears
```

---

## 🧰 Tech Stack

- **Frontend:** React 19, Vite 8, Tailwind CSS 4, Leaflet + MapLibre GL (OpenFreeMap), lucide-react.
- **Backend:** Supabase — Postgres with RLS, PL/pgSQL RPCs, Realtime, Storage.
- **Routing:** OSRM; Google Maps deep link for navigation.
- **Delivery:** Vercel (static), service worker, Web App Manifest, Telegram WebApp SDK.

---

## 📌 Known Limitations & Roadmap

- Online payments for seller plans (currently requested in-app and confirmed manually).
- Notifications to sellers about questions and plan status.
- Native store listings (Google Play / App Store).
- Self-hosted routing instead of the public OSRM server.
- Automatic clean-up of photos from expired stands.

---

## 🖼️ User Interface Preview

All screenshots use fictional demo stands.

| Live map | Nearby list & seller tools | Stand card |
|---|---|---|
| ![Map of roadside farm stands around Gandia and Oliva with plan-highlighted pins](screenshots/01-map.png) | ![Nearby list with the seller's own stand, edit / extend / remove tools and a promoted stand](screenshots/02-nearby.png) | ![Stand card with Top and Freshly picked badges, promo banner, prices, stock and hours](screenshots/03-stand.png) |

| In-app route | Plans & promotion | Add a stand |
|---|---|---|
| ![Driving route drawn on the app map with time, distance and Navigate button](screenshots/04-route.png) | ![Seller plans: Start (free), Farmer Pro and Roadside Top](screenshots/05-plans.png) | ![Add-a-stand wizard, product step with photo templates and categories](screenshots/06-add.png) |

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The application is closed-source proprietary software available for **commercial licensing**, **white-label deployment** for your region or co-op, or **custom integration**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
