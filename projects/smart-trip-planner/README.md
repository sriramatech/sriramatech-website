# Smart Trip Planner Agent

A browser-based travel-planning prototype by **Srirama Chandra Murthy Kuchibhotla**. This is a featured project in the [SriramaTech portfolio](https://sriramatech.com).

**Live demo (after publishing):** https://sriramatech.com/projects/smart-trip-planner/

![Smart Trip Planner architecture](architecture.png)

## What it does

- Looks up a destination and travel dates.
- Compares daily weather conditions and air quality to suggest more suitable days for outdoor activities.
- Finds nearby attractions and landmarks using Wikidata.
- Estimates road distances and driving times using the public OSRM routing service, when available.
- Generates a suggested day-by-day plan, travel alerts, packing checklist and sharing options.
- For dates beyond the available forecast window, may use historical conditions from the corresponding dates in the previous year; **historical weather is not a forecast**.

## Try it

1. Open [the live demo](https://sriramatech.com/projects/smart-trip-planner/) after the files have been published.
2. Enter a destination, choose dates and relevant preferences.
3. Generate a trip plan and review the weather, places, routes and packing suggestions.

The app uses live public services and needs internet access. Public endpoints can be slow, unavailable, or rate-limited. Verify travel details and conditions independently.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Entire browser application: layout, styling and JavaScript |
| `architecture.png` | Architecture overview |
| `ARCHITECTURE.md` | Data flow and design details |
| `INSTALLATION.md` | Local setup and GitHub Pages deployment |
| `CUSTOMIZATION.md` | Safe changes and extension ideas |
| `LICENSE` | MIT open-source license |

## Technology and external services

- HTML, CSS and vanilla JavaScript (no build step, database, or app backend).
- [Open-Meteo](https://open-meteo.com/) geocoding, forecast, historical weather and air quality endpoints.
- [Wikidata Query Service](https://query.wikidata.org/) for nearby points of interest.
- [OSRM demo routing service](https://project-osrm.org/) for road distance estimates.
- Google Maps links for optional external map/directions viewing.

Calls to public APIs are made directly from the visitor's browser. The app does not implement an account system or a server-side database. Search terms and location coordinates are sent to the relevant external services to generate results; review their privacy and usage policies before production use.

## Documentation

- [Architecture](ARCHITECTURE.md)
- [Installation and publishing](INSTALLATION.md)
- [Customization](CUSTOMIZATION.md)

## Limitations

This is a demonstration/prototype, not a production travel-booking system. Travel scores are heuristic, not guarantees. OSRM's public demo endpoint is not appropriate for high-volume commercial use; arrange a hosted or self-managed routing service for production. Confirm the terms and attribution requirements of every data provider before commercial use.

## License

MIT License; see [LICENSE](LICENSE). Third-party services and data remain governed by their own licenses and terms.

© 2026 Srirama Chandra Murthy Kuchibhotla.

**Visual in this file was generated with Microsoft Copilot.**
