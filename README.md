# Random Serj Tankian

A single-page fan toy that shows a random, freely-licensed photo of Serj Tankian (System of a Down) each time you click the button.

## Use it

Open `index.html` in your browser (double-click it, or drag it into a browser tab). Needs an internet connection — it queries the [Wikimedia Commons](https://commons.wikimedia.org/) API live for photos on every page load.

## How it works

- On load, fetches a pool of Commons file pages tagged with "Serj Tankian" (photos, not logos/maps).
- Each click picks a random photo from the pool and shows its title, photographer/license, and a link back to the source page.
- No backend, no build step, no API key — just static HTML calling a public API with CORS enabled via `origin=*`.
