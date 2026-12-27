# Downcount (v4 Edition)

Make a **live countdown** for the moments that matter, style it in the **Custom Theme Studio**, pick or upload your own **custom emoji stickers**, export **PNG share cards**, or **embed on your own website**. Downcount works locally and can optionally use Firebase accounts to sync your data across devices.

Based on [TheRealDev123/downcount-](https://github.com/TheRealDev123/downcount-).

## Core Features (Always On)

- **Basic guest countdowns** — Create and view a simple countdown without an account. Sign in or create an account to customize themes/emojis and share countdowns; shared countdown links remain public to view.
- **Accounts & cloud sync** — Sign in with email/password or Google, create an account with your name, and sync countdown data across devices.
- **🎨 Custom Theme Studio (`#/themes` & Inline Modal)** — Design and save unlimited custom themes with solid or linear gradient backgrounds (`0°–360°` angle slider), custom text & accent colors, 4 digit typography options, optional **Neon Glow**, starter templates, and a **Randomize Harmony** generator. Custom themes carry right over into shared links and website embeds.
- **Animation Maker** — Create custom animations in the installed app and apply them to countdowns.
- **😀 Rich Emoji Picker & Custom Emoji Uploader** — Search 70+ curated emojis across 7 categories or **upload your own custom PNG, JPG, GIF, WebP, or SVG stickers** (auto-scaled and saved locally in your browser).
- **📸 Export 1200×630 PNG Share Cards** — Download a crisp social share card image of any countdown with one click.
- **🔁 Recurring Countdowns, 📌 Pinning, Categories & Search** — Organize countdowns by category, pin top priorities, and repeat events daily, weekly, monthly, or yearly.
- **More & data transfer** — The More page includes News, Settings, app installation, and share/import or backup tools.

## Opt-In Cool Extras (Turn On in `#/settings`)

All extra visual, productivity, and audio features are **OFF by default** so the app stays clean out of the box, and can be toggled ON individually (or all at once) in **More → Settings** (`#/settings`):

- **🕰️ 3D Flip Clock, SVG Progress Rings & Tenths (`.0`)** — Unlock 3D mechanical flip cards, circular SVG gauges, minimal poster typography, and live tenths-of-a-second counters.
- **✨ Animated Particle Backgrounds** — Add interactive HTML5 canvas overlays inside countdowns (*Sparkles, Rising Orbs, Snow, Sakura Petals, Cyber Matrix Rain, Rising Embers*).
- **⏱️ Focus / Pomodoro Studio & Ambient Soundscapes (`#/focus`)** — Unlock the Focus timer tab with real-time Web Audio synthesized soundscapes (*Soft Pink Rain, Warm Harmonics Drone, Theta Binaural*).
- **✅ Event Checklists & 🌍 World Launch Timezones** — Add preparation checklists and global launch timezone comparisons to countdown pages.
- **🎆 Extra Finale Animations & 🔊 Celebration Sound Chimes** — Both extra finale effects (*Fireworks, Emoji Fountain, Cyber Strobe*) and synthesized celebration chimes (*Crystal Chord, 8-Bit Arcade, Royal Fanfare, Zen Bowl*) are **off by default** until turned on in Settings.

## Run or Deploy

Unzip the archive and upload all files directly to your [GitHub repository](https://github.com/TheRealDev123/downcount-) (and enable **GitHub Pages** on the `main` branch), or serve locally with `npx serve .` or `python3 -m http.server 8000`.

## Firebase, usernames & shared countdowns

Downcount uses Firebase Authentication and Firestore. Account data remains under `users/{uid}`. Public countdowns use `countdowns/{code}` with a collision-checked, random five-character alphanumeric document ID, so shared URLs look like `/s/aB3x9`. Each document stores the countdown config, theme, animation, lock state, creator UID and username, plus timestamps. Username reservations are stored in `usernames/{normalizedUsername}` and the signed-in profile in `users/{uid}/profile/public`.

New countdowns require an account and are saved to Firestore. Locked countdowns can only be changed by their creator. Unlocked countdowns can be updated by any visitor with the link, including visitors who are not signed in. The Firestore rules enforce these permissions. Publish them with:

```sh
firebase deploy --only firestore:rules
```

The Firebase web config in `firebase-config.js` is public client configuration, not a service-account credential. In Firebase Console, enable Email/Password and Google sign-in, create Firestore, and authorize the deployed hostname for Authentication.

GitHub Pages uses `404.html` to boot the app for direct `/s/{code}` visits. The existing hash routes and URL-parameter countdown links remain supported and show a **Legacy Version** badge when opened.

For local Firestore Rules validation, run `firebase emulators:exec --only firestore --project demo-downcount "node --check app.js"`. The emulator needs Java and downloads its emulator binary the first time.
