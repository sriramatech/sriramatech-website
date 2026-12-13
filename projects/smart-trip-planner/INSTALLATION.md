# Installation and GitHub Pages publishing

## Requirements

- A current web browser (Microsoft Edge, Chrome or Firefox).
- Internet access to public weather, geocoding, places and routing services.
- A GitHub repository with GitHub Pages enabled to publish online.
- No Node.js, Python, package installation or API key is required for this prototype.

## Folder structure

```text
index.html                         # SriramaTech portfolio homepage
projects/
  smart-trip-planner/
    index.html                     # Agent application
    README.md
    ARCHITECTURE.md
    architecture.png
    INSTALLATION.md
    CUSTOMIZATION.md
    LICENSE
```

## Local preview

1. Extract the provided ZIP file.
2. Open the top-level `index.html` to view the portfolio.
3. Select **Try the Smart Trip Planner Agent**, or open `projects/smart-trip-planner/index.html` directly.
4. Test destination search and travel planning with an internet connection. Some browsers restrict cross-origin requests from local files; if so, preview using a local static web server or GitHub Pages.

## Publish to an existing GitHub Pages website

1. Open the repository that already serves `sriramatech.com`.
2. **Back up** the existing homepage and project files before replacing anything.
3. Upload the ZIP contents **without an extra enclosing folder**: `index.html` must be at the repository's published root, and `projects/smart-trip-planner/` must be a subfolder there.
4. Commit the changes to the branch and folder configured as your GitHub Pages publishing source (often the root of `main`).
5. Wait for the GitHub Pages deployment to finish in **Actions** or **Settings → Pages**.
6. Open `https://sriramatech.com/` and select **Try the Smart Trip Planner Agent**.
7. Confirm that `https://sriramatech.com/projects/smart-trip-planner/` opens directly and that the API-dependent functions load.

> The example URLs assume your custom domain `sriramatech.com` points to the repository's root. If your site uses a project-specific GitHub Pages path, change the visible URL in the homepage accordingly. The relative demo link works when the folder layout is preserved.

## Troubleshooting

- **404:** Check the exact folder name, capitalization, Pages source branch and published root.
- **Page loads but no results:** Check browser developer tools (F12) for blocked API calls, network errors or provider rate limits.
- **Custom domain inaccessible from a corporate laptop:** A corporate proxy or security policy may block it. Do not bypass managed security; ask IT to investigate.
- **No styling:** Upload the entire folder and preserve file names. The application itself is self-contained.

## Adding future projects

Create a new folder such as `projects/incident-triage-agent/`, place its `index.html` and docs there, and add a new project card to the portfolio homepage. Do not overwrite the Smart Trip Planner folder.
