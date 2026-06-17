# 🛰 Sun-Moon Transit Predictor — Wiki

Predicts and detects aircraft — and satellites (**ISS, Hubble, Tiangong**) — transiting across the **Sun and Moon disc** from a fixed observer, end-to-end on a **Raspberry Pi 5** with `dump1090-fa`, a web UI, an optional e-paper panel + buzzer, and Pushover alerts.


![Pi 5 + e-paper stand with ADS-B dongle — and a real H-alpha Sun transit behind](https://raw.githubusercontent.com/joergs-git/sun-moon-transit-predictor/main/3D-Prints/sunmoon-adsb-casestand.jpg)

**[🚀 Setup](Setup)**, **[🛰 Usage](Usage)**, **[⚙️ Advanced](Advanced)**, **[📚 Reference](Reference)**, **[📊 Stats & Learnings](Stats-and-Learnings)**, **[❓ FAQ](FAQ)**

> New here and something's not working? Jump straight to **[❓ FAQ & Troubleshooting](FAQ)** — checking dump1090, empty plane lists, no alerts, updating.

---

# 📑 Contents

### [🚀 Setup — install & run](Setup)
- [Quick start (Raspberry Pi)](Setup#quick-start-raspberry-pi)
- [Hardware + software bill of materials](Setup#hardware--software-bill-of-materials)
- [ADS-B receiver setup (dump1090-fa + AirNav FlightStick)](Setup#ads-b-receiver-setup-dump1090-fa--airnav-flightstick)
- [Quick install on the Pi 5](Setup#quick-install-on-the-pi-5)
- [Service control (systemd)](Setup#service-control-systemd)
- [Updating the service](Setup#updating-the-service)

### [🛰 Usage — alerts, web UI, display](Usage)
- [Web UI](Usage#web-ui)
- [E-paper display (optional, v0.31.0)](Usage#e-paper-display-optional-v0310)
- [Pushover setup & test push](Usage#pushover-setup--test-push)
- [Satellite transits — ISS, Hubble & Tiangong](Usage#satellite-transits--iss-hubble--tiangong-v090-multi-sat-v0320)
  - [Can you actually photograph it? — the numbers](Usage#can-you-actually-photograph-it--the-numbers)
- [Sky-target passes — satellite × deep-sky object](Usage#sky-target-passes--shoot-a-satellite-crossing-a-deep-sky-object-v0340)

### [⚙️ Advanced — watchlist, triggers, internals](Advanced)
- [Predictive watchlist (24 h preview)](Advanced#predictive-watchlist-24-h-preview)
- [Schedule augmentation (OpenSky, optional)](Advanced#schedule-augmentation-opensky-optional)
- [SharpCap capture trigger (optional)](Advanced#sharpcap-capture-trigger-optional)
- [Candidate lifecycle (planned → radio → candidate → imminent → stale)](Advanced#candidate-lifecycle-planned--radio--candidate--imminent--stale)
- [How the prediction works](Advanced#how-the-prediction-works)
- [End-to-end pipeline reference](Advanced#end-to-end-pipeline-reference)

### [📚 Reference — config, API, limits, trivia](Reference)
- [Configuration](Reference#configuration)
- [HTTP API](Reference#http-api)
- [Where files live](Reference#where-files-live)
- [Project layout](Reference#project-layout)
- [Manual run (development / non-Pi)](Reference#manual-run-development--non-pi)
- [Tests](Reference#tests)
- [Assumptions and limitations](Reference#assumptions-and-limitations)
- [Status](Reference#status)
- [Trivia & statistical insights](Reference#trivia--statistical-insights)

### [📊 Stats & Learnings — the history report](Stats-and-Learnings)
- [How to generate it (browser 📊 Stats button / `npm run analyze`)](Stats-and-Learnings#how-to-generate-it)
- [What the all-time report answers (a–h)](Stats-and-Learnings#what-it-answers)
- [Example learnings from a real dataset](Stats-and-Learnings#example-learnings-a-real-37-day-dataset-rheine--nw-germany)
- [Recommended defaults derived from your data](Stats-and-Learnings#recommended-defaults-the-report-derives-from-your-data)

### [❓ FAQ — common questions & troubleshooting](FAQ)
- [Checking dump1090 / no aircraft received](FAQ#receiver-dump1090-fa)
- [Predictor service & web UI](FAQ#predictor-service-stp)
- [Alerts, updating, offline use](FAQ#alerts-updates-the-rest)

### [🛰 Public satellite-transit alerts — free signup](https://joergs-git.github.io/sun-moon-transit-predictor/alerts/)
Subscribe with just your location to get a **Pushover 24–48 h before the ISS, Hubble or Tiangong crosses the Sun or Moon at your site** — exact second, promo link, one-click unsubscribe. No account needed. Runs as a **GitHub Actions cron worker** (3×/day) that re-uses this repo's prediction engine *read-only* (nothing in `src/` changes); signup page hosted on **GitHub Pages**, subscribe/confirm/unsubscribe via Supabase Edge Functions.
- [📡 Signup page ↗](https://joergs-git.github.io/sun-moon-transit-predictor/alerts/)
- [Setup & internals (`alerts/README.md`)](https://github.com/joergs-git/sun-moon-transit-predictor/blob/main/alerts/README.md)

---

*Also: [main README](https://github.com/joergs-git/sun-moon-transit-predictor#readme) · [E-paper & buzzer details](https://github.com/joergs-git/sun-moon-transit-predictor/blob/main/display/README.md) · [3D-printed stand](https://github.com/joergs-git/sun-moon-transit-predictor/blob/main/3D-Prints/README.md) · [public transit-alert signup ↗](https://joergs-git.github.io/sun-moon-transit-predictor/alerts/)*
