# Shoppable Video Studio

A Next.js demo that uses Twelve Labs to identify items in video and display time-based product markers during playback.

**Original project and implementation:** [mrnkim/ShoppableVideo](https://github.com/mrnkim/ShoppableVideo) by **mrnkim** and the upstream contributors. This standalone adaptation changes the repository name and README. The original code and commit history are retained.

![Original demo screenshot](public/screenshot.png)

## Run locally

1. Run `npm install` in the project folder.
2. Copy `.env.example` to `.env.local`. Set `TWELVELABS_API_KEY` and `NEXT_PUBLIC_DEFAULT_INDEX_ID` for your own Twelve Labs project. Keep the API key out of Git.
3. Run `npm run dev` and open `http://localhost:3000`.

## What it demonstrates

The demo loads a video from a Twelve Labs index, reads or generates product metadata, and shows links for on-screen items. The product links open Amazon search results; this repository does not process purchases.

See the [upstream guide](https://github.com/mrnkim/ShoppableVideo#readme) for the original architecture and setup notes.
