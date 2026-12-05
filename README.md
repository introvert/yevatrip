# 🌴 Yeva Travel Agency™

A fun 90s-style landing page for Yeva's birthday surprise. She picks a winter destination and dates, confirms (good luck clicking "No"), gets a fake boarding pass, and **you get a push notification** with her choices so you can book the real thing.

It's one static file: `index.html`. No build step.

## Before you send her the link

1. **Get the notifications.** Install the free [ntfy](https://ntfy.sh) app (iOS/Android) and subscribe to the topic
   `yevatrip`. You can also open https://ntfy.sh/yevatrip in a browser.
   - To use your own topic, change `ntfyTopic` in the `CONFIG` block at the top of the `<script>` in `index.html`.
   - Anyone who knows the topic name can read it, so keep it unguessable.
2. You'll get two pings: 👀 when she first opens the site, and 🎉 with the full booking when she confirms.
   Set `notifyOnOpen: false` to turn off the first one.
3. Optional: set `agentEmail` so a "Send manually" button can email you if the notification fails.

## Testing without spoiling anything

Open `index.html?test`. Test mode sends no notifications and saves nothing.

## Hosting (GitHub Pages)

`.github/workflows/pages.yml` publishes the site on every push. Live URL: **https://introvert.github.io/yevatrip/**

If the first run fails with a "Pages not enabled" error: Repo → Settings → Pages → Source: **GitHub Actions**,
then re-run the workflow (Actions tab → "Publish to GitHub Pages" → Run workflow).

## What she fills in
- **Where:** Thailand, Tulum (Mexico) and Bali (Indonesia) carry an "⭐ Agents' pick" badge and win the 🎰 spin 3× more often. Miami is shown as disabled.
- **When:** one or more *free windows* (from → until) plus a preferred trip length. Exact flight dates stay "top secret": you choose them inside her windows.
- **How:** vibe, must-haves, a note. ("Who's coming?" is commented out in the HTML.)
- Each notification also includes her approximate location (country/city from her IP via ipwho.is, falling back to geojs.io), timezone and browser language.

## Easter eggs
- 🔊 WEIRD button: ocean waves + a warped-cassette drone + random silly noises (seagull, dial-up modem, duck, sad trombone, airhorn…) with fake closed captions
- Click the sun 5 times (or use the Konami code ↑↑↓↓←→←→BA) for 🪩 disco mode
- ♫ MIDI button plays a chiptune Happy Birthday
- Try clicking "No" on the "Are you sure?" dialog
