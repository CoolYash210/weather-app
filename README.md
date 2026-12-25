# 🌦️ Weather App

A polished, single-file weather web app. Search any city on Earth and instantly see the
current temperature and conditions, humidity, wind, an hour-by-hour outlook, and a
5-day forecast — no sign-up and no API key required.

## ✨ Features

- **City search with live suggestions** — start typing and pick from matching places
  (with region and country, so "Delhi" vs "Delhi, US" is never a guess)
- **📍 My location** — one tap uses your device GPS for weather where you are
- **Current conditions** — big temperature, condition with icon (day/night aware),
  feels-like temperature, and today's high/low
- **Detail cards** — humidity, wind speed + direction + gusts, precipitation,
  sea-level pressure, UV index, sunrise and sunset
- **⏰ Next 24 hours** — hourly temperature, condition icons and rain probability
- **📅 5-day forecast** — daily condition, high/low with a temperature-range bar,
  rain chance and max wind
- **°C / °F toggle** — converts temperature and wind units, remembered between visits
- **Recent & popular cities** — one-tap chips for places you check often
- **Graceful errors** — clear messages for unknown cities, denied location permission,
  slow responses and being offline, with a Retry button
- **Offline-friendly** — your last forecast is cached in the browser and shown
  (marked as saved) when the network is unavailable, then refreshed when you're back
- **Dark, modern, mobile-responsive UI** with keyboard-friendly search
  (arrow keys + Enter) and reduced-motion support

## ▶️ How to run

Just open `index.html` in any modern browser — that's it. No build step, no server,
no dependencies. An internet connection is needed for live weather data.

> Tip: to share it, drop the single `index.html` file on any static host
> (GitHub Pages, Netlify, etc.).

## 🛠️ Tech

- **HTML, CSS, vanilla JavaScript** — everything in one `index.html` file
- **[Open-Meteo](https://open-meteo.com/)** free APIs (no API key):
  - Geocoding API — turns city names into coordinates
  - Forecast API — current, hourly and daily weather
- **localStorage** — unit preference, recent cities, and the last forecast cache
- WMO weather codes mapped to friendly labels and icons

## 📁 Project structure

```
weather-app/
├── index.html   # the entire app: markup, styles and logic
└── README.md
```

## 🔒 Privacy

Searches go directly from your browser to Open-Meteo. Recent cities and the cached
forecast never leave your device, and location is only used when you tap
"My location".
