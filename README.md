# WeatherNow

<p align="center">
  <strong>A responsive weather dashboard with forecasts, charts, city search and an interactive weather map.</strong><br>
  Built with React, Tailwind CSS and multiple weather data providers.
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="Recharts" src="https://img.shields.io/badge/Recharts-Data%20Visualization-22A699?style=flat-square">
  <img alt="Axios" src="https://img.shields.io/badge/Axios-HTTP%20Client-671DDF?style=flat-square&logo=axios">
</p>

## Project overview

WeatherNow brings several weather data sources into one dashboard. It combines current conditions, forecast views, charts, weather maps and configurable display preferences.

## Visual overview

![WeatherNow data flow](docs/architecture.svg)

*Architecture diagram: React components use custom hooks and a centralized Axios service to retrieve and normalize external weather data.*

The repository also includes a weather background asset used by the interface:

<p align="center">
  <img src="src/assets/backgrounds/day.jpg" alt="Daytime weather background asset used by WeatherNow" width="82%">
</p>

*This is an application background asset, not a screenshot of a live API response.*

## Features

| Feature | Description |
|---|---|
| Current weather | Temperature, feels-like temperature, humidity, pressure and wind |
| Forecasts | Hourly forecast strip and multi-day forecast |
| Weather charts | Interactive forecast charts with switchable metrics |
| Weather map | Windy-powered map and point forecast |
| City search | Search suggestions, geolocation and debounced input |
| Preferences | Dark/light theme and configurable measurement units |
| Saved cities | Favorite locations stored in browser local storage |
| Weather visuals | Weather-aware background media and condition icons |
| UX states | Loading and error states with retry support |

## Data providers

| Provider | Used for |
|---|---|
| OpenWeatherMap One Call 3.0 | Current weather, hourly and daily forecast |
| OpenWeatherMap Geocoding | City-to-coordinate and reverse-geocoding lookup |
| WeatherAPI.com | Search suggestions, UV index and air-quality data |
| Windy API v2 | Point forecast and interactive weather-map experience |

Some features depend on provider access, API subscriptions and quota. A valid key does not guarantee that every endpoint is enabled for the account.

## Technology

- **UI:** React 19
- **Styling:** Tailwind CSS
- **Charts:** Recharts
- **Motion:** Framer Motion
- **HTTP:** Axios
- **Icons:** Lucide React
- **State & browser persistence:** React hooks and localStorage

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm or Yarn
- API keys for the providers used by the features you want to run

### 1. Clone the repository

```bash
git clone https://github.com/NguyenChien536/WeatherWeb.git
cd WeatherWeb
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure API keys

Create a local `.env` file from the example:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Set the following variables in `.env`:

```dotenv
REACT_APP_OPENWEATHER_API_KEY=your_openweathermap_key
REACT_APP_WEATHER_API_KEY=your_weatherapi_key
REACT_APP_WINDY_API_KEY=your_windy_key
```

Do not commit `.env` or expose real API keys in screenshots, issues or commits. Create a new build/restart the development server after changing environment variables.

### 4. Start the app

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

### 5. Create a production build

```bash
npm run build
```

## Application structure

```text
src/
├── api/
│   └── weatherService.js
├── hooks/
│   ├── useWeather.js
│   ├── useWeatherVideo.js
│   └── useDebounce.js
├── components/
│   ├── WeatherCard.jsx
│   ├── WeatherChart.jsx
│   ├── WeatherMap.jsx
│   ├── Forecast.jsx
│   ├── HourlyForecast.jsx
│   ├── SearchBar.jsx
│   ├── HeaderControls.jsx
│   ├── SettingsMenu.jsx
│   ├── MediaBackground.jsx
│   ├── LifestyleActivities.jsx
│   └── StatusStates.jsx
├── assets/
│   ├── backgrounds/
│   └── icons/
├── App.js
├── index.js
└── index.css
```

## Data flow

1. The user searches for a city or shares coordinates.
2. The `useWeather` hook coordinates loading, error and weather-data state.
3. `weatherService.js` resolves coordinates and calls the required provider clients.
4. Provider responses are mapped into the data shape consumed by dashboard components.
5. Components render current conditions, charts, forecasts and map data.

## Project status and limitations

This repository contains the React client. Weather data depends on third-party APIs, external availability, account permissions and usage quotas. API keys supplied through a React `REACT_APP_*` variable are included in the browser bundle; treat them as public client-side credentials and restrict them according to each provider's recommendations. Do not place private server-side secrets in this application.

## Author

**Nguyen Dinh Chien** · [GitHub](https://github.com/NguyenChien536)
