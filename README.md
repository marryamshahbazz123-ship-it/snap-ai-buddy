# Snap AI Buddy

A mobile-friendly, yellow-and-black companion dashboard with:
- AI chat interface (optional OpenAI-compatible API)
- Local group notes helper
- Quick reply suggestions
- Shortcut to the official Snapchat website

## Run it
Open `index.html` in a modern browser. No build tools are required.

## Enable AI
Open **Settings** in the dashboard and enter an API endpoint, model, and API key from a provider you are authorized to use. The key is stored in this browser's local storage for personal testing. Do not use a real key on a shared device, and never publish a configured key in this public repository. API providers may charge for usage; check their pricing and free-tier limits before use.

## Publish with GitHub Pages
1. In this repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for GitHub Pages to publish and use the URL shown there.

## Important limitations
This is an independent companion app, not an official Snapchat product. It does **not** connect to Snapchat private chats, read or send Snapchat messages/snaps, or administer actual Snapchat group members. Group notes are saved locally in the browser on the device being used. Use Snapchat itself for account and group actions.
