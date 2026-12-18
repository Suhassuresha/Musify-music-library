# Musify music library

The catalogue interface for the Musify micro-frontend demo. Vite exposes the React `MusicLibrary` component as a remote module for the [Musify main app](https://github.com/Suhassuresha/Musify-main-app).

## Features

- Browse the sample music catalogue.
- Filter, sort, and group entries by album, artist, or title.
- Show controls based on the role passed in by the host.
- Share React through Vite Module Federation.

## Run locally

Requirements: Node.js and npm.

```bash
git clone https://github.com/Suhassuresha/Musify-music-library.git
cd Musify-music-library
npm install
npm run dev
```

The Vite development server uses port `4174`. To use it with the host, also start [Musify-main-app](https://github.com/Suhassuresha/Musify-main-app) and ensure its remote URL in `vite.config.js` points to the deployed library's `assets/remoteEntry.js`.

## Build

```bash
npm run build
npm run preview
```

The production remote entry is generated under `dist/assets/remoteEntry.js`.

## Demo security

Roles are for demonstrating UI behavior only. They are supplied by the host browser app and are not authenticated or authorized by a backend. Do not use this client-side role state to protect real data or operations.

## Related deployment

- Library demo: [musify-music-library.vercel.app](https://musify-music-library.vercel.app)
- Host repository: [Musify-main-app](https://github.com/Suhassuresha/Musify-main-app)
