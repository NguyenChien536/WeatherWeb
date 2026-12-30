# WeatherNow

<p align="center">
  <strong>A responsive real-time weather dashboard aggregating OpenWeatherMap, WeatherAPI, and Windy into a unified interface.</strong><br>
  Current conditions · Hourly &amp; 8-day forecasts · Interactive charts · Live Windy map · Theme &amp; unit preferences.
</p>

<p align="center">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="Recharts" src="https://img.shields.io/badge/Recharts-3.8-22B5BF?style=flat-square">
  <img alt="Axios" src="https://img.shields.io/badge/Axios-1.13-5A29E4?style=flat-square&logo=axios&logoColor=white">
</p>

---

## Live Interface Preview

<p align="center">
  <img src="docs/screenshots/weather-dashboard.png" alt="WeatherNow main dashboard showing Hanoi live weather conditions and hourly forecast" width="100%">
  <br>
  <em>Main dashboard view: current conditions, dynamic weather card, astro data, UV/wind/humidity/visibility/pressure metrics, and hourly forecast strip.</em>
</p>

<p align="center">
  <img src="docs/screenshots/weather-charts.png" alt="WeatherNow 24-hour temperature trend chart and 8-day forecast" width="100%">
  <br>
  <em>Analytics view: interactive 24-hour trend chart (Recharts), 8-day outlook, and weather-aware lifestyle recommendations.</em>
</p>

*Screenshots captured directly from the running React application using live Hanoi meteorological data normalized through the client's API schema.*

---

## Data Flow & Architecture

```mermaid
flowchart LR
    U[User / Browser] --> S[SearchBar &amp; Geolocation]
    S --> H["useWeather Hook<br/>(State · Units · Loading · Error)"]
    H --> SVC["weatherService.js<br/>(Axios Clients)"]
    SVC --> OWM["OpenWeatherMap<br/>One Call 3.0 &amp; Geocoding"]
    SVC --> WAPI["WeatherAPI.com<br/>UV · AQI · Autocomplete"]
    SVC --> WDY["Windy API v2<br/>Point Forecast"]
    OWM --> N["Data Normalization Layer"]
    WAPI --> N
    WDY --> N
    N --> UI["Dashboard Components<br/>Card · Charts · Forecast · Map"]
```

1. Users search for a city (debounced autocomplete) or allow browser geolocation.
2. `useWeather` coordinates parallel provider requests, loading states, error handling, and unit conversion (`°C`/`°F`, wind, pressure, visibility).
3. `weatherService.js` resolves coordinates and calls OpenWeatherMap One Call 3.0, WeatherAPI.com, and Windy API v2.
4. Provider responses are normalized into a consistent dashboard payload consumed by `WeatherCard`, `HourlyForecast`, `Forecast`, `WeatherChart`, `LifestyleActivities`, and `WeatherMap`.

---

## Features

| Feature | Description |
|---|---|
| **Current Conditions** | Temperature, feels-like, high/low, humidity, pressure, wind, visibility, UV index, and sunrise/sunset times |
| **Hourly &amp; 8-Day Forecasts** | Horizontal multi-day hourly strip and 8-day daily outlook |
| **Interactive Trend Charts** | Switchable 24-hour forecast curves powered by Recharts |
| **Interactive Weather Map** | Embedded Windy map with overlay selector (Wind, Temp, Rain, Clouds, Pressure) and expand toggle |
| **City Search &amp; Geolocation** | Debounced autocomplete suggestions, current location lookup, and saved favorite cities in `localStorage` |
| **Lifestyle Insights** | Activity suitability recommendations (Running, Car Wash, Driving, UV Protection) derived from current conditions |
| **Themes &amp; Units** | Dark/light theme toggle and configurable measurement units persisted in `localStorage` |
| **Resilient UX States** | Loading placeholders, animated transitions (Framer Motion), and retryable error states |

---

## Data Providers

| Provider | Used For |
|---|---|
| **OpenWeatherMap One Call 3.0** | Current conditions, hourly (48h) and daily (8d) forecasts |
| **OpenWeatherMap Geocoding** | Forward and reverse city-to-coordinate lookup |
| **WeatherAPI.com** | Search suggestions, UV index, and air-quality indices |
| **Windy API v2** | Point wind/atmospheric forecast and interactive map overlays |

*Feature availability depends on provider subscriptions, API access permissions, and usage quotas.*

---

## Tech Stack

- **UI:** React 19, Tailwind CSS, Lucide React
- **Data Visualization &amp; Motion:** Recharts 3.8, Framer Motion
- **Networking:** Axios
- **State &amp; Persistence:** React Hooks, `localStorage`

---

## Getting Started

### Prerequisites
- Node.js 18+
- npm or Yarn
- API keys for OpenWeatherMap, WeatherAPI.com, and Windy

### 1. Clone &amp; Install
```bash
git clone https://github.com/NguyenChien536/WeatherWeb.git
cd WeatherWeb
npm install --legacy-peer-deps
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` (never commit `.env`):
```bash
cp .env.example .env
```
```dotenv
REACT_APP_OPENWEATHER_API_KEY=your_openweathermap_key
REACT_APP_WEATHER_API_KEY=your_weatherapi_key
REACT_APP_WINDY_API_KEY=your_windy_key
```

### 3. Run Locally &amp; Build
```bash
npm start      # Starts dev server at http://localhost:3000
npm run build  # Creates production build in build/
```

---

## Project Structure

```text
src/
├── api/
│   └── weatherService.js       # Multi-provider Axios clients & normalization
├── hooks/
│   ├── useWeather.js           # Data orchestration, units, error & retry state
│   ├── useWeatherVideo.js      # Condition-aware video background selection
│   └── useDebounce.js          # Debounced city autocomplete input
├── components/
│   ├── WeatherCard.jsx         # Hero condition card & metric tiles
│   ├── HourlyForecast.jsx      # Multi-day hourly strip
│   ├── Forecast.jsx            # 8-day daily forecast
│   ├── WeatherChart.jsx        # Interactive Recharts trend curves
│   ├── WeatherMap.jsx          # Windy interactive map & overlay controls
│   ├── LifestyleActivities.jsx # Weather-aware activity indices
│   ├── SearchBar.jsx           # City search & autocomplete dropdown
│   ├── HeaderControls.jsx      # Clock, unit/theme toggles & favorites
│   ├── SettingsMenu.jsx        # Full unit preferences panel
│   ├── MediaBackground.jsx     # Theme-based ambient background
│   └── StatusStates.jsx        # Loading & retryable error UI
├── App.js
└── index.js
```

## Security &amp; Limitations

`REACT_APP_*` environment variables are embedded into the client-side bundle by Create React App. Treat them as public browser keys, configure HTTP referrer/domain restrictions in each provider dashboard, and never store private server-side secrets in this repository.

## Author

**Nguyễn Đình Chiến** — IT Student @ Hanoi University · [GitHub](https://github.com/NguyenChien536) · [LinkedIn](https://www.linkedin.com/in/%C4%91%C3%ACnh-chi%E1%BA%BFn-nguy%E1%BB%85n-48548a343/)
