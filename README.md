# VisionAI zero-budget starter

This is a beginner-friendly, mobile-first front-end prototype. It runs as a static website.

## What works
- Responsive dashboard for Android and desktop browsers
- Text-to-video, image-to-video, AI avatar and editing modes
- Prompt fields and local demo preview status

## What is not connected yet
- Real AI video generation
- Login, database and cloud project storage
- Credits, subscriptions and payment processing

The create button is explicitly a demo; it does not generate a video. Do not collect payments until authentication, server-side payment verification, credit accounting, privacy and provider costs are implemented.

## Publish free with GitHub Pages
1. Create a GitHub account.
2. Create a new public repository named `visionai`.
3. Upload `index.html` from this folder to the repository root.
4. In the repository, open Settings -> Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL it shows.

You can do these steps in Chrome on Android. If GitHub's desktop controls are hard to see, use Chrome's three-dot menu and choose Desktop site.

## Next development steps
1. Publish and test the static prototype.
2. Add a backend and authentication.
3. Add a real video provider through server-side API calls; keep API keys secret.
4. Add database-backed credits and verified payment webhooks.
5. Test costs and limits before offering paid plans.

No domain purchase, card details or paid API key is required for this first prototype.
