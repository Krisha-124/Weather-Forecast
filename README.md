# SkyCast – Weather Forecast Website

A responsive weather forecast application built with React, JavaScript, and CSS. It lets users search for a city or use browser location to view current weather and a 7-day forecast.

## Features
- Search weather by city name
- Detect the user's location (browser permission required)
- Current temperature, feels-like temperature, humidity, wind speed, and precipitation
- 7-day weather forecast with daily high and low temperatures
- Loading and error messages
- Responsive layout for desktop and mobile

## Technologies
- React
- JavaScript
- CSS
- Vite
- Open-Meteo Geocoding and Forecast APIs (no API key required)

## Run locally

1. Install [Node.js](https://nodejs.org/).
2. Extract this project ZIP and open the `Weather-Forecast` folder in VS Code.
3. Open a terminal in that folder and run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the local URL shown in the terminal (usually `http://localhost:5173`).


## API references
- Forecast API: https://open-meteo.com/en/docs
- Geocoding API: https://open-meteo.com/en/docs/geocoding-api

Weather data is provided by Open-Meteo. Location detection requires browser permission and a secure context (localhost or HTTPS).


