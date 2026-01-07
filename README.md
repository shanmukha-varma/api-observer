# API Traffic Inspector

A real-time **API traffic inspection, observability, and replay platform** for frontend applications.

This project provides a production-style alternative to the browser DevTools Network tab, with **live streaming**, **historical analysis**, and **safe request replay**, built using **Angular**, **.NET**, and **MongoDB**.

---

## What This Project Does

API Traffic Inspector allows you to:

- Passively capture frontend API calls (fetch & XMLHttpRequest)
- Inspect request and response payloads in real time
- Persist API traces for historical debugging
- Replay captured API calls with controlled overrides
- Compare original vs replayed responses
- Observe multiple applications and environments from a single dashboard

This is an **observability and debugging tool**, not a business application.

---

## Why This Exists

Browser DevTools:
- Lose data on refresh
- Are single-user
- Cannot replay requests safely
- Do not persist history

This project solves those problems by introducing:
- Client-side instrumentation
- Centralized trace collection
- Real-time streaming
- Controlled replay mechanics

---

## 🏗️ High-Level Architecture

