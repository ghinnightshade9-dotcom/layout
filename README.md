# NATTA — Kawaii Cosmic Overlay v0.1

Static transparent overlay for Streamingin Embed / URL.

## Deploy
1. Extract this ZIP.
2. Upload the files to a new GitHub repository.
3. Import that repository in Vercel.
4. Choose Framework Preset: **Other**. Leave Build Command and Output Directory empty.
5. Deploy and copy the HTTPS URL.

## Streamingin setup
- Canvas: Portrait 1080×1920.
- Add Embed / URL with the Vercel URL.
- Embed bounds: x=0, y=0, w=1080, h=1920.
- Background: `transparent`; opacity: `1`; border radius: `0`.
- Keep native Streamingin elements above the Embed.

## Hybrid arrangement
HTML: header, decorative gameplay frame, visual cards, ambience and animations.
Streamingin native: Game Capture, Dynamic Text, Event Feed, Progress Bar, Leaderboard, Song Request / Lyrics.

The native widget areas in the HTML are visual placeholders only. This version does not claim to receive live events itself. Put the native Streamingin widgets on top of the Embed and align them to the cards.

Suggested starting coordinates on a 1080×1920 canvas:
- Game Capture: x=28, y=304, w=1024, h=532 (adjust to the inner gameplay window).
- Top Gift widget: left mini-card, around x=70, y=990.
- Top Like widget: right mini-card, around x=580, y=990.
- Leaderboard: supporters panel, around x=55, y=1300.
- Music/song widget: music panel, around x=720, y=1320.

Preview mode: append `?demo=1` to the URL. Remove it for normal use.
