# Flow Studio AI

A browser-based creative video workspace. This repository is a standalone HTML application and does not require a build step.

## Features
- Import multiple reference images and organize them into scenes
- Write a scene prompt and choose a visual style
- Preview a slow camera-zoom animation on each image
- Render a motion-based slideshow video in the browser with selectable aspect ratio, FPS and transitions
- Download the rendered WebM video

## Run locally
Open `index.html` in a recent browser with Canvas capture and MediaRecorder support.

## Deploy on GitHub Pages
1. Open **Settings → Pages**.
2. Choose **Deploy from a branch**, select `main` and `/(root)`, then save. Alternatively, use the included GitHub Actions deployment workflow.

## Important limitations
This is not equivalent to Google Flow and does not currently generate new AI imagery or AI video from text. It animates images you upload, adds text overlays, and records the result as WebM. Real text-to-video and image-to-video generation require a compatible model/provider, server-side integration, and provider access. Unlimited free generation cannot be guaranteed.

Never put private API keys in this public repository or browser-side JavaScript. A future provider integration should keep secrets on a server-side backend.
