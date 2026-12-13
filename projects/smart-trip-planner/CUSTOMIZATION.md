# Customization guide

## Make a safe copy first

Create a new Git branch or keep a backup before editing `index.html`. The prototype is a single-file HTML application: CSS is in a `<style>` section and behavior is in a `<script>` section.

## Common changes

1. **Branding:** Update the page `<title>`, visible `<h1>` and introductory paragraph.
2. **Colors and layout:** Edit CSS variables and rules in the page's `<style>` section. Test at desktop and mobile widths.
3. **Travel guidance:** Find the weather suitability/scoring functions in the `<script>` section. Adjust thresholds only after testing hot, cold, rainy and windy scenarios.
4. **Attraction categories:** Locate the Wikidata SPARQL query builder (`placesQuery`) and refine the query. Verify query performance and data coverage.
5. **Map and routing:** Look for `gmaps`, `gdir` and the OSRM request. For production use, replace the public OSRM demo endpoint with a service you are permitted to operate at your expected traffic volume.
6. **New features:** Add filters, saved itineraries or exports gradually; use a backend for accounts, confidential data or private API credentials.

## How to add another agent to the portfolio

1. Create `projects/new-agent-name/index.html`.
2. Put that agent's documentation and license in the same project folder.
3. Copy the featured project card in the root `index.html` and update the title, description and relative link to `projects/new-agent-name/`.
4. Add a new visible full URL using the correct domain/path.
5. Test both the original Smart Trip Planner link and the new agent link before committing.

## Test checklist

- [ ] Page loads on Edge and Chrome at desktop and mobile widths.
- [ ] Destination selection works with valid and invalid locations.
- [ ] Dates inside and beyond the forecast horizon show correct labels.
- [ ] Missing API responses produce understandable messages, not broken pages.
- [ ] Weather scores, alerts and packing advice are clearly presented as suggestions.
- [ ] External maps and share actions work.
- [ ] Browser console contains no new errors.
- [ ] No secret API key, password or personal data is committed to GitHub.

## Attribution and licensing

Preserve the MIT license notice if distributing copies or substantial portions of this code. Check the separate licensing, attribution and acceptable-use rules of Open-Meteo, Wikidata, OpenStreetMap/OSRM and other external providers before publishing modified or commercial versions.
