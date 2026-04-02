# Lawn Minder — Seasonal Lawn Care Reminder App

## Overview

Lawn Minder is a simple, practical reminder app for homeowners who want to stay on top of their lawn care without needing to remember what to do and when. It delivers timely, seasonal task reminders based on your lawn type, grass type, and geographic region — so you stop guessing and start acting at the right time of year.

---

## Core Concept

Most lawn care advice is generic. Lawn Minder is personalized. You tell it where you live, what kind of grass you have, and what your lawn goals are — and it tells you exactly what to do and when to do it, broken down by month and season.

---

## Key Features

### Location-Aware Scheduling
Reminders are tailored to your climate zone (USDA Hardiness Zone or similar) so that a user in Minnesota and a user in Georgia get appropriately different advice at different times of year.

### Grass Type Profiles
Supports common grass types including:
- Cool-season grasses (Kentucky Bluegrass, Tall Fescue, Perennial Ryegrass)
- Warm-season grasses (Bermuda, Zoysia, St. Augustine, Centipede)

Each grass type has its own optimal care calendar.

### Task Categories
Reminders cover the full range of seasonal lawn care tasks:
- **Mowing** — when to start, frequency, height recommendations by season
- **Fertilizing** — product type, timing, and application rates
- **Overseeding / Aeration** — best windows by grass type and region
- **Watering** — seasonal guidance and drought tips
- **Weed control** — pre-emergent and post-emergent timing
- **Pest & disease alerts** — seasonal watch items for common issues
- **Winterizing / Spring green-up** — prep tasks at seasonal transitions

### Reminder Delivery (Planned)
- In-app push notifications
- Optional email digest (weekly or monthly)
- A simple seasonal calendar view

### Notes & History Log
Users can log what they actually did and when, building a personal history of their lawn care over time. This helps spot patterns and improve results year over year.

---

## Scope Guard

- This is a **reminder and guidance tool**, not a smart irrigation controller
- No hardware integrations (no soil sensors, no sprinkler systems) in MVP
- No e-commerce or product purchasing features
- No professional landscaper tools or scheduling

---

## Tech Stack (TBD)

Stack has not been finalized. Candidates:

- **Frontend / Mobile:** .NET MAUI or React Native (cross-platform mobile-first)
- **Backend:** .NET Web API
- **Data:** SQLite or simple JSON task calendar definitions
- **Notifications:** Firebase Cloud Messaging (FCM) or native platform notifications

---

## Project Status

🟡 **Planning / Pre-development** — README and concept only. No code yet.
