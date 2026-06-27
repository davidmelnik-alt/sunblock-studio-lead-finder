# Sunblock Studio Lead Finder

A static Google Places lead finder for quickly searching local business niches, reviewing prospects, and exporting good leads to CSV.

## Run locally

Open `index.html` directly in a browser, or serve the folder with any static server.

```sh
python3 -m http.server 4173
```

Then visit `http://127.0.0.1:4173`.

## Google Maps API key

The app needs a Google Maps JavaScript API key with the Places library enabled. The key is entered in the page and saved only in the browser's `localStorage`; it is not committed to this repository.

For a published GitHub Pages site, restrict the key in Google Cloud Console to your GitHub Pages domain and enable the required Maps JavaScript API / Places API services.

## Publish

This repo is designed to publish as a static site through GitHub Pages from the `main` branch.
