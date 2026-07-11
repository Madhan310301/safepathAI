<div align="center">

<img src="./assets/banner.gif" width="100%" alt="SafePath AI — live tracking banner" />

# 🛰️ SafePath AI

**AI-enabled child safety monitoring platform** — a connected wearable + real-time console
that keeps parents and schools informed, without keeping kids on a leash.

[![Made with React](https://img.shields.io/badge/Frontend-React-2DD4BF?style=flat-square)](#)
[![Vite](https://img.shields.io/badge/Bundler-Vite-F59E0B?style=flat-square)](#)
[![Tailwind CSS](https://img.shields.io/badge/Styling-TailwindCSS-2DD4BF?style=flat-square)](#)
[![Supabase](https://img.shields.io/badge/Backend-Supabase-F59E0B?style=flat-square)](#)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32--C3-2DD4BF?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Prototype-F59E0B?style=flat-square)](#)

</div>

---

## 📖 Overview

SafePath AI pairs a compact GPS + IMU wearable with a web console so parents and school
admins can see where a child is, get alerted the moment something looks wrong, and verify
pickups — all backed by a realtime Supabase data layer so the map and alerts update live,
no refresh needed.

---

## ✨ Features

- 👨‍👩‍👧 **Parent login and monitoring console**
- 🏫 **School admin dashboard**
- 🗺️ **Live tracking** with route overlays and geofences
- 🚨 **Alerts and risk insights**
- 📜 **Activity history and pickup verification**
- ⚙️ **Settings, notifications, and help pages**
- ⚡ **Supabase-backed data layer** with realtime refresh
- 🔊 **Parent-only emergency audio window** (hardware-ready UX, see below)

---

## 🧠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite |
| Styling / UI | Tailwind CSS, shadcn/ui |
| Maps | Leaflet |
| Backend / Realtime | Supabase |
| Firmware target | ESP32-C3 |
| Positioning | NEO-6M GPS module |
| Motion sensing | MPU6500 IMU |
| Connectivity | SIM800L GSM |
| Power | 3.7V LiPo battery (~1000mAh, thin cell) |

---

## 🔩 Hardware Prototype

<div align="center">
<img src="./assets/hardware-animation.gif" width="85%" alt="SafePath AI — animated hardware prototype diagram" />
</div>

The wearable puck packs everything onto a single small board:

| Component | Role |
|---|---|
| **NEO-6M GPS Module** | Live location fix |
| **MPU6500 (IMU)** | Motion / fall / impact detection |
| **SIM800L GSM** | Cellular connectivity for data + SOS |
| **Mic + Speaker** | Two-way emergency audio |
| **3.7V LiPo Battery** | ~1000mAh thin-cell power source |
| **ESP32-C3** | Onboard controller tying it all together |

🏆 *SafePath AI was recognized at Genesis Hackathon 2026, SRMEEC Chennai.*

> The animated diagram above mirrors the actual board layout. GitHub READMEs can't run a
> live 3D viewer (scripts/iframes are stripped for security), so this is a self-contained
> looping GIF — it rotates, pulses, and flows on its own with no external hosting needed.
> If you'd like a literal spinning 3D render instead, export a turntable GIF from your
> Blender/3D-viewer scene and swap it in at `assets/hardware-animation.gif`. The top-of-page
> banner (`assets/banner.gif`) is a separate live-tracking themed graphic, kept distinct
> from this board diagram.

---

## 🚀 Getting Started

1. Copy `.env.example` to `.env`
2. Add your Supabase values
3. Run:

```bash
npm install
npm run dev
```

---

## 🔑 Environment Variables

**Required**

```env
VITE_SUPABASE_URL=your_project_url
VITE_SUPABASE_ANON_KEY=your_anon_key
```

**Optional — hardware-ready emergency audio**

```env
VITE_EMERGENCY_AUDIO_URL=        # audio relay or clip URL for the emergency audio player
VITE_AUDIO_SESSION_ENDPOINT=     # backend endpoint to mark audio window open/close
VITE_DEVICE_LED_ENDPOINT=        # device endpoint/bridge to toggle the hardware LED
```

Without these, the UI still works and shows the one-minute privacy-controlled audio
workflow for demo/hackathon presentation purposes.

---

## 🗄️ Backend

Uses the SQL schema and seed data already created in Supabase.

---

## 🏗️ Build

```bash
npm run build
```

---

## 🚨 Hardware-Ready Emergency Audio UX

This build includes a **parent-only, temporary emergency audio window**:

- A one-minute, privacy-controlled audio session a parent can open from the console
- Designed to bridge to a real device relay via `VITE_EMERGENCY_AUDIO_URL`
- Optional hardware LED indicator toggling via `VITE_DEVICE_LED_ENDPOINT` so the child's
  device visibly shows when an audio window is active — no silent listening
- Fully demoable without any hardware connected

---

## 📸 Screenshots

<!-- Drop console screenshots here, e.g.: -->
<!-- <img src="./assets/console-live-tracking.png" width="700" alt="Live tracking console" /> -->

---

## 🤝 Contributing

Issues and PRs are welcome. Please open an issue first for larger changes so we can
align on approach before you put in the work.

---

## 📄 License

Add your chosen license here (e.g. MIT).

---

## 👤 Author

Built by **Maddy** — B.Tech CSE, BIHER, Chennai.

<div align="center">
<sub>Made with 🩵 for safer school runs.</sub>
</div>
