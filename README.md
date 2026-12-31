# Happy New Year, Gemara!

A personal 2027 greeting from Harsh Popat for the Gemara community. Open the wish, explore Gemara’s seven layers through a bridge story, read thank-you notes and save a personalized card as a PNG.

## Local preview

Run `python -m http.server 8000 --directory public` from the repository root and open http://localhost:8000. No packages or API keys are required.

## Deploy on Vercel

Import this repository using the **Other** framework preset. Keep the repository root as the project root and leave the build command empty. The included `vercel.json` sets the output directory to `public`. Deploy the feature branch for a preview or merge it into the production branch before deploying.

## Customize

- Edit the landing page and community introduction in `public/index.html`.
- Adjust the typography and responsive layout in `public/style.css`.
- Edit the bridge walkthrough, notes, greeting text, animations and card export in `public/celebrate.js`.
- Keep `public/night.webp` alongside the page for the background and exported cards.

The browser renders cards locally. Names are never sent to a server by the page. Sound is enabled by default and begins on the first user click, subject to browser audio restrictions. Visitors can mute it using the speaker button.
