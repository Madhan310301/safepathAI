<div align="center">

<img src="./assets/hardware-animation.svg" width="100%" alt="SafePath AI — animated hardware prototype diagram" />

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
> animated SVG — it rotates, pulses, and flows on its own with no external hosting needed.
> If you'd like a literal spinning 3D render instead, export a turntable GIF from your
> Blender/3D-viewer scene and drop it in `assets/` — see the note at the bottom of this file.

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

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 520" width="100%" role="img" aria-label="SafePathAI hardware prototype animated diagram">
  <defs>
    <linearGradient id="bgGrad" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#0B1120"/>
      <stop offset="55%" stop-color="#0F1B2E"/>
      <stop offset="100%" stop-color="#0B1120"/>
    </linearGradient>
    <radialGradient id="pcbGlow" cx="50%" cy="45%" r="65%">
      <stop offset="0%" stop-color="#14B8A6" stop-opacity="0.18"/>
      <stop offset="100%" stop-color="#14B8A6" stop-opacity="0"/>
    </radialGradient>
    <linearGradient id="titleGrad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#2DD4BF"/>
      <stop offset="100%" stop-color="#F59E0B"/>
    </linearGradient>
    <filter id="softGlow" x="-60%" y="-60%" width="220%" height="220%">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <style>
    .wire { fill: none; stroke-linecap: round; stroke-dasharray: 7 7; animation: flow 1.6s linear infinite; }
    @keyframes flow { to { stroke-dashoffset: -140; } }
    .chip { font-family: 'Segoe UI', Arial, sans-serif; font-weight: 700; fill: #0B1120; }
    .chip-sub { font-family: 'Segoe UI', Arial, sans-serif; font-weight: 500; fill: #1E293B; }
    .title { font-family: 'Segoe UI', Arial, sans-serif; font-weight: 800; }
    .tagline { font-family: 'Segoe UI', Arial, sans-serif; fill: #94A3B8; }
    .feat { font-family: 'Segoe UI', Arial, sans-serif; fill: #E2E8F0; font-weight: 600; font-size: 15px; }
    .footnote { font-family: 'Segoe UI', Arial, sans-serif; fill: #64748B; font-size: 13px; }
    .badge-text { font-family: 'Segoe UI', Arial, sans-serif; fill: #0B1120; font-weight: 700; font-size: 13px; }
  </style>

  <rect width="1000" height="520" rx="22" fill="url(#bgGrad)"/>

  <!-- rotating outer rings (the "3D spin" cue) -->
  <circle cx="290" cy="278" r="228" fill="none" stroke="#2DD4BF" stroke-width="2" stroke-dasharray="3 11" opacity="0.55">
    <animateTransform attributeName="transform" type="rotate" from="0 290 278" to="360 290 278" dur="26s" repeatCount="indefinite"/>
  </circle>
  <circle cx="290" cy="278" r="208" fill="none" stroke="#F59E0B" stroke-width="1.5" stroke-dasharray="2 9" opacity="0.35">
    <animateTransform attributeName="transform" type="rotate" from="360 290 278" to="0 290 278" dur="34s" repeatCount="indefinite"/>
  </circle>

  <!-- enclosure bezel -->
  <circle cx="290" cy="278" r="196" fill="#0F1B2E" stroke="#E2E8F0" stroke-width="7" opacity="0.95"/>
  <circle cx="290" cy="278" r="196" fill="url(#pcbGlow)"/>

  <!-- wires (drawn under components) -->
  <path class="wire" d="M290,140 C290,175 290,175 235,205" stroke="#FACC15" stroke-width="3" opacity="0.85"/>
  <path class="wire" d="M290,140 C310,170 340,180 355,205" stroke="#F97316" stroke-width="3" opacity="0.85"/>
  <path class="wire" d="M190,255 C220,255 235,260 260,268" stroke="#22C55E" stroke-width="3" opacity="0.85"/>
  <path class="wire" d="M355,255 C335,265 320,268 300,270" stroke="#3B82F6" stroke-width="3" opacity="0.85"/>
  <path class="wire" d="M290,340 C290,360 290,365 250,385" stroke="#EF4444" stroke-width="3" opacity="0.85"/>
  <path class="wire" d="M290,340 C295,360 310,368 340,388" stroke="#3B82F6" stroke-width="3" opacity="0.85"/>
  <path class="wire" d="M200,400 C220,410 230,412 240,412" stroke="#F97316" stroke-width="2.5" opacity="0.8"/>
  <path class="wire" d="M380,412 C395,410 405,405 415,398" stroke="#22C55E" stroke-width="2.5" opacity="0.8"/>

  <!-- GPS signal pulses -->
  <circle cx="290" cy="170" r="6" fill="none" stroke="#2DD4BF" stroke-width="2">
    <animate attributeName="r" values="6;70" dur="2.4s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0.7;0" dur="2.4s" repeatCount="indefinite"/>
  </circle>
  <circle cx="290" cy="170" r="6" fill="none" stroke="#2DD4BF" stroke-width="2">
    <animate attributeName="r" values="6;70" dur="2.4s" begin="0.8s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0.7;0" dur="2.4s" begin="0.8s" repeatCount="indefinite"/>
  </circle>
  <circle cx="290" cy="170" r="6" fill="none" stroke="#2DD4BF" stroke-width="2">
    <animate attributeName="r" values="6;70" dur="2.4s" begin="1.6s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0.7;0" dur="2.4s" begin="1.6s" repeatCount="indefinite"/>
  </circle>

  <!-- GPS Module -->
  <rect x="220" y="110" width="140" height="65" rx="10" fill="#F1F5F9" filter="url(#softGlow)"/>
  <text x="290" y="138" text-anchor="middle" class="chip" font-size="14">GPS</text>
  <text x="290" y="156" text-anchor="middle" class="chip-sub" font-size="11">Module</text>

  <!-- MPU6500 IMU -->
  <rect x="140" y="205" width="110" height="90" rx="8" fill="#1E3A5F"/>
  <text x="195" y="240" text-anchor="middle" fill="#E2E8F0" class="chip" font-size="12">MPU6500</text>
  <text x="195" y="256" text-anchor="middle" fill="#94A3B8" class="chip-sub" font-size="10">(IMU)</text>

  <!-- NEO-6M GPS -->
  <rect x="255" y="200" width="120" height="100" rx="8" fill="#1E3A5F"/>
  <text x="315" y="242" text-anchor="middle" fill="#E2E8F0" class="chip" font-size="13">NEO-6M</text>
  <text x="315" y="258" text-anchor="middle" fill="#94A3B8" class="chip-sub" font-size="10">GPS Module</text>

  <!-- SIM800L GSM -->
  <rect x="355" y="205" width="105" height="95" rx="8" fill="#F1F5F9" filter="url(#softGlow)"/>
  <text x="407" y="240" text-anchor="middle" class="chip" font-size="11">SIM800L</text>
  <text x="407" y="255" text-anchor="middle" class="chip-sub" font-size="9">GSM</text>

  <!-- Status LED -->
  <circle cx="440" cy="185" r="6" fill="#F59E0B">
    <animate attributeName="opacity" values="1;0.15;1" dur="1.3s" repeatCount="indefinite"/>
  </circle>

  <!-- Battery -->
  <rect x="175" y="345" width="230" height="60" rx="8" fill="#F1F5F9" filter="url(#softGlow)"/>
  <text x="290" y="372" text-anchor="middle" class="chip" font-size="12">3.7V LiPo Battery</text>
  <text x="290" y="388" text-anchor="middle" class="chip-sub" font-size="9">(~1000mAh thin)</text>

  <!-- Mic -->
  <circle cx="205" cy="410" r="20" fill="#111827" stroke="#334155" stroke-width="3"/>
  <circle cx="205" cy="410" r="10" fill="#1E293B"/>

  <!-- Speaker -->
  <circle cx="395" cy="418" r="20" fill="#134E4A" stroke="#2DD4BF" stroke-width="2"/>
  <circle cx="395" cy="418" r="10" fill="#0F1B2E"/>

  <!-- divider -->
  <line x1="530" y1="60" x2="530" y2="460" stroke="#1E293B" stroke-width="1"/>

  <!-- Title block -->
  <text x="570" y="130" class="title" font-size="46" fill="url(#titleGrad)">SafePath AI</text>
  <text x="570" y="160" class="tagline" font-size="15">AI-enabled child safety monitoring wearable</text>

  <rect x="570" y="185" width="185" height="30" rx="15" fill="#2DD4BF"/>
  <text x="662" y="205" text-anchor="middle" class="badge-text">📡 Live GPS Tracking</text>

  <rect x="765" y="185" width="150" height="30" rx="15" fill="#F59E0B"/>
  <text x="840" y="205" text-anchor="middle" class="badge-text">🧭 Geofencing</text>

  <rect x="570" y="225" width="150" height="30" rx="15" fill="#F59E0B"/>
  <text x="645" y="245" text-anchor="middle" class="badge-text">🚨 SOS Alerts</text>

  <rect x="730" y="225" width="185" height="30" rx="15" fill="#2DD4BF"/>
  <text x="822" y="245" text-anchor="middle" class="badge-text">⚡ Realtime Sync</text>

  <text x="570" y="300" class="feat">🏆 Recognized at Genesis Hackathon 2026</text>
  <text x="570" y="322" class="feat" font-size="13" fill="#94A3B8">SRMEEC, Chennai</text>

  <text x="570" y="365" fill="#E2E8F0" font-family="Segoe UI, Arial, sans-serif" font-weight="600" font-size="14">Hardware stack</text>
  <text x="570" y="388" class="footnote">ESP32-C3 · NEO-6M GPS · MPU6500 IMU</text>
  <text x="570" y="406" class="footnote">SIM800L GSM · Mic + Speaker · 3.7V LiPo</text>

  <text x="570" y="440" class="footnote">Prototype build — BIHER, Chennai</text>
</svg>
---

## 👤 Author

Built by **Madhan** — B.Tech CSE, BIHER, Chennai.

<div align="center">
<sub>Made with 🩵 for safer school runs.</sub>
</div>
