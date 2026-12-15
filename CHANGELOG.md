# Changelog (triber, public site)
Version lives in `<meta name="app-version">` in index.html and shows in the footer. Bump it with every release, bump `config.js?v=`, set the same number in `version.json` (the page reloads itself when they differ), and add a line here.

## 1.20.0 — 2026-12-14
- **Picks up where you stopped.** Your place in every mix is saved on this device every few seconds and whenever playback stops: you pause, another app or a phone call takes the sound, you close the page, or the browser crashes. Next visit opens the last mix with "You stopped at 47:13 · track name" and **Play from 47:13** or **Start over**.
- **Share the exact second or a track.** Share now opens a small menu: the whole mix, **from the second you are at**, or **this track**. Every tracklist row and every search result has its own link button. Links look like `?mix=ID&t=2833` (also accepts `t=47:13` or `t=47m13s`) and open on that second, showing the track name.
- **Track search.** "Search mixes or tracks" now really searches every published tracklist (all words must match) and lists the hits with their mix and time; tap one to play from there.
- **Always fresh.** The page checks `version.json` (never cached) on load, when you come back to the tab and every 30 minutes. When a new version is out it clears the browser's stored copies and reloads; if music is playing it shows an **Update** button instead of cutting the song. Your place in the mix, EQ and presets are kept.
- **Listening detail for the back office** (needs `supabase/009_listener_drill.sql` in triberabo; without it nothing breaks): device type, OS, browser, in-app browser (WhatsApp, Instagram, Facebook, TikTok …), language, time zone and screen size, where the listen started (shared link, track search, resume), which seconds were heard, and how each stretch ended (pause, another app, page hidden, seek, end). No IP address, no name. Off with `detail: false` in `config.js`, and skipped when the browser sends Do Not Track or Global Privacy Control. A one-line note in the footer says so.
- Listen bar (read-aloud) added under the footer, so it never covers the player.

## 1.19.0 — 2026-11-24
- **EQ: save your own presets.** Set the sliders, press **Save as…**, name it, and it joins the Preset list under **My presets** (up to 20, kept on this device, each remembers the 3-, 7- and 12-band settings). Saving under an existing name updates it; **Delete** (press twice to confirm) removes it. Built-in names are protected.

## 1.18.0 — 2026-11-24
- Like, EQ and Share (and Download when a mix has one) now sit to the right of the mix name, level with the title, so they are visible without scrolling past the controls. On narrow screens they wrap under the name.

## 1.17.1 — 2026-11-21
- Fix: on phones the Digital skin could stretch the whole page several screens wide and lag. The canvas's own pixel width fed back into the layout. Canvases no longer size the layout, the grid column can shrink, and horizontal overflow is clipped as a safety net.
- Faster: the Digital skin skips the glow effect and uses coarser lines on small screens.

## 1.17.0 — 2026-11-21
- Plays now record an approximate **city** (rounded to about 10 km) so the back office can show where listeners are. The visitor's IP is looked up once per tab by the free geojs.io service and is never stored. It is skipped when the browser sends Do Not Track or Global Privacy Control, and you can switch it off with `geo: false` in `config.js`. It needs `supabase/005_geo_insights.sql` (run once); without it everything still plays and nothing breaks.

## 1.16.1 — 2026-11-21
- Digital skin now fills the full width of the page, edge to edge, with more bars on wider screens, and the outer bars are no longer cut off at the sides.

## 1.16.0 — 2026-11-21
- **Digital** player skin redone to match the rainbow-equalizer look: a mirrored bar spectrum (green through blue and magenta to orange) with a soft glow, plus three flowing sine lines that swell with the music. It follows the real sound (the same analyser the equaliser uses); if the host blocks that, it falls back to a gentle simulated motion. Reduced-motion keeps the lines still. No database change.

## 1.15.0 — 2026-11-14
- New **MiniDisc** player skin: a black MD deck with a loaded cartridge (your mix cover on the label), a disc that spins while it plays, a dot-matrix display showing the mix name, the current track (long titles scroll), a track-number grid and the elapsed time, plus a stereo level meter. The buttons work: Play, Pause, Stop, back and forward 30 s, the dial skips tracks (left half = previous or restart, right half = next) and a push on its centre plays or pauses; the small arrows above skip mixes. Keyboard works too (Tab, Enter or Space). It is an original design, not a copy of any maker's panel.
- Gramophone redrawn from a real square-cabinet machine: honey-wood body with carved side panels, ebony corner posts and plinth, a big scalloped brass horn, and a nickel tone arm that tracks across the record as the mix plays. The crank is gone, as on the real one.
- Database: `supabase/004_skin_minidisc.sql` lets plays on the MiniDisc be counted under "minidisc". Run it once in the Supabase SQL editor. Until you do, the skin still works and the play is still recorded, only without a skin name. `001` is updated for fresh installs and the test suite has a new check (84 pass).

## 1.14.1 — 2026-11-08
- Listener login switched OFF for now (config only; the code stays for the roll-out): no Sign in or Account button, no sign-in or passkey or phone options. Everyone can listen without an account. The welcome card still shows social and share links; set `showWelcome: false` in `config.js` to hide it too. Also fixed: the Sign in button could show (and do nothing) when accounts were off.

## 1.14.0 — 2026-11-08
- Passkey onboarding for listeners: after a listener signs in the first time, a "Make next time one tap" card offers to add a passkey (Not now is remembered). Account now has a Passkeys section to add, rename and delete them, and the welcome Email menu's "Sign in with a passkey" button signs in with one. Needs Supabase passkeys switched on, see ACCOUNTS.md (the Relying Party ID is one per project).

## 1.13.0 — 2026-11-08
- The Email menu now holds the full sign-in from the back office: Google, Apple, Microsoft, Yahoo and passkey buttons, then email + password with Sign in, Create account and Forgot password, plus a set-new-password step. Share by email and the emailed sign-in link sit below it. The phone code has its own "Phone" menu (shown only when `auth.phone` is on). In `config.js`, `auth.providers` takes google, apple, azure, custom:yahoo (and discord, spotify, twitch, facebook, twitter); `password` and `passkeys` switch the other two. A method that is not enabled in Supabase shows Supabase's own message when tapped.

## 1.12.0 — 2026-11-08
- Cleaner, shorter welcome screen: four drop-down menus (Sign in, Messenger, Social media, Email) instead of one long list, one open at a time. Messenger menu: WhatsApp, Telegram, Messenger, Signal, Discord. Social media menu: socials plus Spotify, SoundCloud, Mixcloud, Apple Music, Bandcamp. Email menu: share by email, write to TRIBER (set `social.email`), and the sign-in link when enabled. `social.messenger` takes a m.me link; without it Messenger opens its share sheet on phones only.

## 1.11.0 — 2026-11-08
- Optional listener accounts (all off until enabled in `config.js`, see ACCOUNTS.md): sign in with Google, Apple, Facebook, Discord, Spotify, Twitch or X; a phone code by WhatsApp (needs a Twilio account in Supabase, paid per message); an email link; and authenticator-app two-step sign-in (free) with an Account panel to set it up, rename yourself, sign out or delete your account. Needs `supabase/003_listeners.sql`.
- Fixed: `config.js` was cached under `?v=1.9.0`; it now follows the release number.

## 1.10.0 — 2026-11-08
- New welcome screen after the intro (once per device; `?welcome=1` shows it again, `?welcome=0` skips it), laid out like the back-office sign-in: logo, Auto/Warm toggles, WhatsApp and Telegram buttons, 18 more social and music platforms, then Enter TRIBER. Set the real links in `config.js` under `social`; until then WhatsApp, Telegram, Facebook, X, Threads, Reddit and Bluesky open a share window and the rest say "Link coming soon".
- Logo refreshed everywhere: site icon, favicon, home-screen icon and share image now use the rainbow emblem (the back office gets the same files).

## 1.9.4 — 2026-11-08
- Intro film background changed from the dark navy (#06070A, with a faint glow near the top) to pure black (#000000) in both the 16:9 and 9:16 versions. The intro screen behind the video is now black too, so there is no edge between them. Rough edge: a faint grey smudge can still show beside the emblem for a fraction of a second near the 4 second mark.

## 1.9.3 — 2026-11-08
- Portrait intro: the colored blurred fill above and below the picture is gone. The 16:9 picture stays centered horizontally and vertically on the same dark backdrop as the film itself, with its top and bottom edges feathered into it so there is no visible strip. Landscape is unchanged.

## 1.9.2 — 2026-11-08
- Intro film: the white/grey card and grey flash behind the logo are keyed out, so the emblem, waveform and TRIBER lettering play on the dark backdrop the whole way through. Still full frame and uncropped in 16:9 and 9:16 (portrait uses a darker blurred fill). Rough edge: a faint light smudge can show beside the emblem for a fraction of a second near the 4 second mark.

## 1.9.1 — 2026-11-08
- Intro film replaced with the new Triber.mp4 at full frame, nothing cropped: 16:9 for landscape, and the whole 16:9 picture centered over a soft blurred fill for portrait. The sparkle mark in the bottom-right corner is painted out in both.

## 1.9.0 — 2026-11-06
- New intro film: a 16:9 version for landscape and a 9:16 version for portrait (the 16:9 picture stays centered, with a soft blurred fill instead of black bars). The right one is picked by device orientation.
- The Now playing window carries a multicolor LED spectrum synced to the music: red bass through green mids to violet highs. The LED pill turns it off.
- The equaliser gains a 12-band mode (32 Hz to 16 kHz). Every band has its own color, a live LED meter on both sides of its fader, a colored gain fill, and the spectrum and response curve are colored by frequency. Presets carry over to 12 bands.
- Playback now routes through the audio engine by default so the LEDs can read the music. If an audio host blocks that, the mix plays flat and the LEDs stay dim.

## 1.8.0 — 2026-11-06
- New TRIBER emblem in the header and footer, centered on a 16:9 canvas for landscape screens and 9:16 for portrait (switches with device orientation).

## 1.7.1 — 2026-11-05
- The now-playing strip says "Paused on" (not "Up next") when you pause mid-mix.

## 1.7.0 — 2026-11-05
- Mix cover art: shows beside the title, as the record label on the Vinyl and Gramophone skins, on the CD, and as the lock-screen artwork.

## 1.6.0 — 2026-11-05
- Gramophone skin redrawn from a real brass-horn machine: scalloped brass bell, curved neck, nickel tone arm that tracks the record, mahogany cabinet with turned posts, crank.
- New Master control in Your sound: Normalize, Loud, Max (compressor, makeup gain, limiter and soft clip) with a gain-reduction readout.
- Tracklist rows size to their content and wrap long artist and title text instead of cutting it off.

## 1.5.2 — 2026-11-03
- Tracklist rows read “Track name by Artist name”, matching the now-playing line.

## 1.5.1 — 2026-11-03
- New purple and grey palette in both modes. Light: Orchid Purple #8A3FFC, Muted Amethyst #A76FE6, Charcoal #262626, Neutral Grey #6F6F6F, off-white #F4F4F6. Dark: Electric Violet #A78BFA, Neon Lavender #C084FC, Onyx #121214, Dark Slate #222226, Soft Silver #F3F4F6, Steel Grey #9CA3AF.
- Button text picks black or white automatically for contrast on any genre colour; genre-coloured text is darkened in light mode.

## 1.5.0 — 2026-11-03
- Light and Dark appearance that follows the system by default (Auto), with an Auto / Light / Dark switch in the header. On a Mac or iPhone set to switch at sunset, the site changes with it.
- Optional “Warm” night tint (a Night-Shift-style filter) for devices without Night Shift. It is off by default and does not replace Night Shift: the system's own warm shift still applies on top.
- Colour tokens, theme-color (browser bar), form controls and scrollbars follow the scheme; higher-contrast preference respected; EQ display now sharp on Retina screens.

## 1.4.2 — 2026-11-03
- Updated supabase-js from 2.45.4 to 2.118.0, loaded as the exact file with a subresource-integrity hash so a tampered CDN copy is refused.

## 1.4.1 — 2026-11-01
- Now-playing line reads “Track name by Artist name” (Mixcloud style), without BPM/key/label. Those stay in the tracklist.

## 1.4.0 — 2026-11-01
- Track labels: each track can carry BPM, musical key and record label. They show in the tracklist, the “now playing” line and the cassette label.
- Needs the 002_track_labels.sql migration on Supabase (the site still works without it, just without the extra labels).

## 1.3.0 — 2026-11-01
- Realistic animated skins to match the cassette: reel-to-reel (gold flanges that spin, tape packs that move across, VU needles that follow the sound, tape counter), wooden gramophone (spinning record and cog, tonearm that tracks inward), 8-track cartridge (spinning spoked reel, shrinking tape pack, program lights follow the track, handwritten label) and a gold-and-slate turntable (strobe-dot platter, tonearm tracks in, start LED).
- Skins use original artwork inspired by classic gear; no brand names.
- All motion stops under prefers-reduced-motion.

## 1.2.0 — 2026-11-01
- New realistic cassette skin: black shell, gold three-window hubs, tape packs that move from the left reel to the right as the mix plays, reels that spin faster as their pack shrinks, tape path across the head.
- Cassette label is handwritten and randomly shows the mix title or the current track title/artist (rerolled per mix and per track, with random paper colour and side A/B).
- Listener equaliser (EQ button): 3-band and 7-band, fader controls, presets, live response curve and spectrum, saved on the device. Needs audio hosting with CORS (Supabase Storage is fine); mixes on hosts without CORS play flat.

## 1.1.0 - 2026-11-01
- New logo intro video (Ed's Triber.mp4), sparkle mark removed.
- Intro now autosizes to any window (fits width and height, 16:9, safe-area aware).
- Version shown in the footer; assets and config.js carry ?v= so browsers pick up new files.

## 1.0.0 - 2026-11-01
- First release: player with 7 skins, tracklist now-playing, comments, likes, downloads, genres, demo mode.
