<div align="center">
  <img src="https://raw.githubusercontent.com/prism-orbit/.github/main/assets/logo.png" alt="Prism Orbit" width="80"/>
  
  <h1>SK Jalrakshak</h1>
  <p><strong>IoT-Enabled Energy Monitoring Platform</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Status-Production-1D9E75?style=flat-square"/>
    <img src="https://img.shields.io/badge/Type-Enterprise-3178C6?style=flat-square"/>
    <img src="https://img.shields.io/badge/Built_by-Prism_Orbit-6C5ECF?style=flat-square"/>
  </p>
</div>

---

> **SK Jalrakshak** is an enterprise-grade platform for real-time electrical energy monitoring, remote hardware relay control, and instant push-alarm delivery - designed for industrial IoT deployments.

This repository contains the **architecture documentation and system design** for the platform. The codebase is proprietary and maintained for the client.

---

## Overview

The platform connects industrial gateway hardware to a cloud backend, streams live electrical telemetry to web and mobile dashboards, and triggers alarms when parameters breach configured thresholds - all in real-time.

**Core capabilities:**
- 📊 Live electrical parameter monitoring - voltage, current, power factor, frequency, real/reactive/apparent power, energy consumption
- 🔁 Remote relay switching via MQTT RPC from web and mobile
- 🚨 Configurable threshold alarms with push notifications to operator devices
- 🏢 Multi-tenant architecture with per-organisation branding and role-based access
- 🔐 AES-256-CBC encrypted MQTT credentials, JWT-based auth, Row Level Security

---

## System Architecture

```
┌──────────────────────┐               ┌───────────────────────┐
│  Industrial Gateway  │ ──(MQTT)───>  │  Mosquitto/EMQX Broker│
└──────────────────────┘               └───────────┬───────────┘
                                                   │
                                           (Ingestion Pool)
                                                   ▼
┌──────────────────┐               ┌───────────────────────────┐
│   React Web /    │ ──(REST)───>  │   Node.js API Server      │
│  Flutter Mobile  │ <─(Socket.io)─│     (Express.js)          │
└──────────────────┘               └─────┬───────────┬─────────┘
                                         │           │
                               (Relational)     (Time-Series)
                                         ▼           ▼
                                   ┌──────────┐ ┌──────────┐
                                   │ Supabase │ │ MongoDB  │
                                   │  (Postg) │ │  Atlas   │
                                   └──────────┘ └──────────┘
```

---

## Technology Stack

### Backend - Node.js API Server
| Concern | Technology |
|---|---|
| Core framework | Node.js + Express.js + TypeScript |
| Real-time sync | Socket.io (WebSockets) |
| IoT ingestion | Dynamic MQTT connection pool manager |
| Security | AES-256-CBC encryption (native crypto) |
| Push notifications | Firebase Admin SDK |

### Databases - Hybrid Architecture
| Engine | Purpose | Key Features |
|---|---|---|
| PostgreSQL via Supabase | Organisations, Users, Devices, Thresholds, Alerts | Row Level Security (RLS) with JWT custom claims |
| MongoDB Atlas | Real-time electrical telemetry | Native time-series schema, 7-day TTL auto-pruning |

### Web Dashboard - React Native Web
| Concern | Technology |
|---|---|
| Framework | React Native + React Native Web (Expo / Metro) |
| Language | TypeScript (shared models with backend) |
| Data | REST + WebSocket subscriptions |

### Mobile Application - Flutter
| Concern | Technology |
|---|---|
| Framework | Flutter SDK (Dart) |
| State management | Riverpod |
| Secure storage | Android Keystore + iOS Keychain |
| UI | Custom Google Fonts design system, dynamic org theming, dark mode |

### Hardware Layer - Industrial Gateway
| Concern | Detail |
|---|---|
| Device type | Industrial-grade IoT gateway |
| Protocol | MQTT - subscribes relay topics, publishes telemetry |
| Simulator | Python hardware simulator (sinusoidal mock readings) |

---

## Data Model

### Core Entities

**Organisations** - Multi-tenant portals with custom branding (logos, theme accent color, org code gateway).

**Users** - Employee profiles linked to auth accounts. Roles: Super Admin · Org Admin · Employee. Stores mobile push token registry.

**Devices** - Hardware configuration including broker URL, MQTT topic, relay controls array, AES-encrypted credentials, and live connection status (online / offline / pending).

**Thresholds** - Per-device alarm boundaries for any telemetry parameter. Severity: Warning or Critical.

**Alerts** - Triggered alarm log with violating value, acknowledgment state, and resolution tracking per employee.

---

## Functional Modules

### 🔐 Authentication Gateway
Organisation-code based login loads custom branding and establishes the tenant context. JWTs verified on all REST and WebSocket requests.

### ⚡ Live Energy Monitoring Dashboard
Real-time charts for all electrical parameters. Calculates rolling averages and cumulative energy consumption patterns automatically.

### 🔁 Guarded Relay Controller
Admin-only relay toggling from web and mobile. Commands route through the backend over MQTT RPC, switching physical gateway terminals in milliseconds.

### 🚨 Parameter Alarm Engine
Background worker compares incoming MQTT readings against device thresholds. On breach: logs the alert, triggers a local device buzzer, and pushes notification banners to all assigned operator devices.

---

## Design Highlights

- **Dual-database separation** - relational data (config, users, thresholds) in PostgreSQL; high-volume time-series telemetry in MongoDB. Each engine is optimised for its exact workload.
- **7-day TTL auto-pruning** - telemetry logs purge automatically, keeping MongoDB lean without manual maintenance.
- **Dynamic MQTT pool** - broker connections are managed per-device on the fly, supporting multi-tenant hardware deployments without restarts.
- **Shared TypeScript models** - backend and web frontend share the same type definitions, eliminating an entire class of integration bugs.
- **Python simulator** - full end-to-end testing without physical hardware, producing realistic sinusoidal electrical readings.

---

<div align="center">
  <sub>Built by <a href="https://github.com/prism-orbit">Prism Orbit</a> · <a href="https://www.linkedin.com/in/bhhc/">LinkedIn</a></sub>
</div>
