# Architecture — Smart Trip Planner Agent

![Architecture diagram](architecture.png)

## Overview

The traveler opens `index.html` in a browser. The page contains its own HTML, CSS and JavaScript. No application backend, database or login service is included in this prototype.

## Request and response flow

1. **Input:** A visitor enters a destination, dates and preferences.
2. **Geocoding:** JavaScript queries Open-Meteo to resolve the destination to coordinates.
3. **Weather:** The browser requests forecasts, air-quality information, or previous-year historical weather where relevant.
4. **Attractions:** The browser queries Wikidata's SPARQL endpoint for nearby places.
5. **Distances:** The browser can call the public OSRM routing endpoint for approximate road distance and time.
6. **Plan:** JavaScript combines the responses to produce daily weather suitability scores, suggested sightseeing days, warnings, packing suggestions and links to external maps.
7. **Display:** Results appear within the browser page. The app does not implement persistent user storage.

## External dependencies

| Provider | Used for | Important caveat |
| --- | --- | --- |
| Open-Meteo | Destination search, weather, air quality, historical data | Forecast horizon and API availability are limited; historical values are not future predictions. |
| Wikidata Query Service | Attractions and landmarks | Coverage and availability vary by location. |
| OSRM public demo | Approximate driving routes | Public demo has usage restrictions and no uptime guarantee. |
| Google Maps | Optional outbound map/directions links | Opens a third-party service. |

## Security and privacy

- This static site has no backend and no application database.
- The browser sends destinations, coordinates and requested dates to third-party services; the application cannot promise those providers do not log requests.
- Avoid entering confidential personal information.
- Keep external URLs on HTTPS and do not embed secret API keys in client-side JavaScript.
- If adding user accounts, saved trips, payments or private API keys, introduce an appropriately secured backend and privacy controls.

## Deployment

GitHub Pages serves `projects/smart-trip-planner/index.html` as the page at `/projects/smart-trip-planner/` when the repository is published at the domain root. The portfolio homepage links to this relative path.

**Visual in this file was generated with Microsoft Copilot.**
