# CLAUDE.md — Michael Jones personal microsite (“MICHAEL-JONES-OS”)

This file is **project memory for AI assistants** (Claude, Cursor, etc.): what the site is, how it should feel, where logic lives, and how it ships.

---

## One-line summary

A **personal brand / music** site for **Michael Jones** that opens like an old computer: **matrix-green countdown → terminal boot → 3D ASCII name → classic Mac System 7–style desktop** with draggable windows, pixel icons, and links to releases, presaves, streaming, and contact.

---

## Look, feel, and creative intent

### Overall vibe

- **Retro computing / hacker aesthetic** first (black screen, phosphor green `#00ff41`, VCR-style monospace).
- Then **early Macintosh (System 7 era)** on the desktop: **teal wallpaper**, **grey `#C0C0C0` windows**, **light grey title bars**, **1px black borders**, **Chicago / pixel font** (`font-pixel` in CSS).
- **Pixel-crisp UI**: icons and small UI use `imageRendering: "pixelated"` — applied to `DesktopIcon` images, menu bar image (`/4.png`), and window content images.
- **Cohesive, playful, not generic SaaS** — it should feel like a curated OS skin for an artist, not a template portfolio.

### Typography

- **Boot / countdown / terminal**: `"VCR OSD Mono"` from CDN (`layout.tsx` → `fonts.cdnfonts.com/css/vcr-osd-mono`).
- **Mac chrome**: `.font-pixel` → Chicago, Monaco, Courier New fallbacks (`globals.css`).

### Color tokens (canonical)

Defined in CSS variables (`globals.css`) and mirrored in `MacDesktop.tsx`:

| Role | Hex | Notes |
|------|-----|--------|
| Matrix green | `#00ff41` | Countdown, terminal, ASCII phase |
| Desktop teal | `#2E8B8B` | Full desktop background (`TEAL` in MacDesktop) |
| Window body | `#C0C0C0` | Classic Mac grey |
| Title bar | `#DDDDDD` | Strip behind window title + close control |

### Mobile behavior (important)

- Desktop icons use a **responsive layout** (`useIsNarrowScreen(640)`): narrow viewports get a **grid**; wide screens use a **right column** of icons.
- **Window close (×)** must work with **one tap** on touch devices — title bar and close button use higher **z-index** than the resize layer; close uses **`stopPropagation`** so it does not start a drag. Title bar is **taller on narrow screens** (`min-h-[44px]`) so the **× stays inside the grey header** while keeping a usable tap target.
- **Safe area**: `pb-safe` uses `env(safe-area-inset-bottom)` for notched phones.

---

## User journey (actual runtime flow)

Implemented in `src/app/page.tsx` (client component). Phases:

1. **`start`** — Full-screen black; **“Tap or click to start”** (green, VCR font). First interaction also tries to play boot audio (`/untitled.mp3`).
2. **`countdown`** — `CountdownPhase`: fast matrix-style countdown (configurable initial time + tick speed).
3. **`boot`** — `TerminalBootPhase`: green terminal lines (track names + boot copy), then advances.
4. **`ascii`** — `ASCIIText` (Three.js) full-screen: **“MICHAEL JONES”** with waves; duration `ASCII_DURATION_MS` (default 4500). Loaded with **`dynamic(..., { ssr: false })`** because of Three/WebGL.
5. **`desktop`** — `MacDesktop`: full fake Mac UI.

**Note:** `LetterGlitch.tsx` exists (canvas glitch effect; default colors `#2b4539`, `#61dca3`, `#61b3dc`) but is **not wired into the current `page.tsx` pipeline**. The root `README.md` still mentions a glitch step and a `GLITCH_DURATION_MS` constant — **neither exists in `page.tsx`**. Treat **source code as canonical; README.md is stale on these points**.

**Also note:** The `ascii` phase is wrapped by a local `AsciiPhase` function defined at the bottom of `page.tsx` (not a separate file). It handles **responsive Three.js sizing** (three breakpoints: &lt;420px, &lt;640px, ≥640px). To tune font sizes or plane height for the ASCII scene, edit `page.tsx → AsciiPhase`, not `ASCIIText.tsx`.

**Start screen interaction:** All three event types are wired — `click`, `touchstart`, and `keydown` all trigger the transition out of the `start` phase.

---

## Tech stack

| Piece | Version / notes |
|-------|------------------|
| Framework | **Next.js 15** (App Router) |
| UI | **React 19** |
| Styling | **Tailwind CSS 3** |
| 3D ASCII | **Three.js** (`ASCIIText` only) |
| Analytics | **`@vercel/speed-insights`** in `layout.tsx` |
| API routes | **None** — static/client experience |
| Env vars | **None required** |

---

## Repository and deployment

### GitHub

- Typical remote: **`https://github.com/CodeCreatorManMike/MICHAEL-JONES-OS.git`**
- Default branch: **`main`**

### Vercel

- **Recommended host**: import the GitHub repo, framework **Next.js**, build `npm run build`, install `npm install`.
- **Production deploy** happens on **push to the branch connected to that Vercel project** (usually `main`).
- **Gotcha:** Multiple Vercel projects can exist with similar names (e.g. `michael-jones-os` vs `michael-jones-os-ypuv`). Only the project **actually connected to this repo + branch** auto-updates. Custom domains attach to **one** project — confirm **Settings → Git** and **Settings → Domains** on the project you care about.

### Local commands

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build (same as CI/Vercel)
npm run start    # serve production build locally
npm run lint
```

### Next.js config

- `next.config.ts` sets `outputFileTracingRoot` so file tracing resolves correctly if multiple lockfiles exist nearby — **do not remove** without checking deploy traces.

---

## Directory map (what matters)

```
src/app/
  layout.tsx      Root layout, fonts, Speed Insights, ExtensionErrorFilter, viewport
  page.tsx        Phase orchestration (start → … → desktop)
  globals.css     Tailwind + CSS variables + safe-area + .font-pixel

src/components/
  MacDesktop.tsx       Main “OS”: menu bar, icons, windows, tracks, links (largest file)
  CountdownPhase.tsx   Matrix countdown
  TerminalBootPhase.tsx BOOT_LINES sequence
  ASCIIText.tsx        Three.js ASCII (dynamic import only)
  LetterGlitch.tsx     Unused in current page flow (available for future)
  ExtensionErrorFilter.tsx  Suppresses MetaMask/extension noise in dev overlay

src/hooks/
  useIsNarrowScreen.ts  matchMedia breakpoint helper (default 640px)

public/
  icons/          PNG icons for desktop + folder (see icons/README.md if present)
  listen_now/     Track icons + audio files referenced by TRACKS in MacDesktop
  untitled.mp3    Boot sound
  robots.txt
```

Large binaries may live under `public/`; **git and host limits** apply — README mentions hosting heavy media externally if needed.

---

## Mac desktop — behavior spec

### Menu bar

- White bar, black bottom border, **“Michael Jones”** left, clock + small pixel image (`/4.png`) + **?** right.

### Desktop icons (`DesktopIcon`)

- Single **`onClick`** opens associated window or runs `onOpen` for special cases (external links).
- Icons load from **`/icons/{iconFile}.png`**.

### Windows

- **Draggable** via title bar pointer handlers (`handleTitleBarPointerDown`) with pointer capture.
- **Resizable** from edges/corners; resize layer **`z-[30]`**, title bar **`z-[60]`**, close **`z-[70]`** so controls stay tappable on mobile.
- **Focus / z-order**: clicking a window raises it (`focusWindow`).

### Window IDs and purposes

| `WindowId` | Title (typical) | Role |
|------------|-----------------|------|
| `notePad` | Note Pad | Short welcome copy |
| `about` | About This Computer | Bio / spec gag |
| `systemFolder` | System Folder | Decorative Finder-style grid |
| `songs` | Music Links | DSP link grid (`DSP_LINKS`) |
| `contact` | Contact | Email + click-to-copy |
| `readme` | README | Long-form bio / press-style copy |
| `blog` | Blog | Placeholder: “coming soon” |
| `folder` | Folder | Hub grid: README, Listen Now, Songs, Presaves (external), Music Videos (external), EPK (external), etc. |
| `listenNow` | Listen Now | Local grid of tracks; plays audio from `/listen_now/` |
| `socialMedia` | Social Media | `SOCIAL_LINKS` |

### External URLs (single source of truth)

All in **`src/components/MacDesktop.tsx`** — update constants there unless splitting later:

- **Presaves (Feature.fm):** `PRESAVES_URL` → `https://ffm.to/2rkxbkn` (campaign **TOMORROW**).
- **Music videos:** `MUSIC_VIDEOS_URL` → YouTube channel videos tab.
- **EPK:** `EPK_DRIVE_URL` → Google Drive folder (opens **`noopener,noreferrer`**; avoid adding `?usp=sharing` unless the artist wants it).
- **Contact:** `CONTACT_EMAIL`
- **DSP / social:** `DSP_LINKS`, `SOCIAL_LINKS`

### Listen Now tracks

- **`TRACKS`** array: label, **`iconFile`** (full filename including `.png` extension, e.g. `"SIRENS ICON.png"`, under `/listen_now/`), **`audioFile`** (same folder, mixed formats: `.wav`, `.m4a`, `.mp3`).
- Playback uses hidden `<audio>`; overlay stop square when playing.

### Folder row actions

- **`runFolderItemAction`**: if `isLink` + `url`, `window.open(..., "_blank", "noopener,noreferrer")`; else opens nested `windowId`.

---

## Audio and autoplay

- **Boot:** `/untitled.mp3` after user gesture on start screen (browser autoplay policy).
- **Tracks:** user gesture per play in Listen Now.

---

## Accessibility and UX details

- Close buttons have **`aria-label="Close"`**.
- Start screen: **`aria-label="Tap to start"`**.
- **`viewportFit: cover`** and safe-area padding for mobile.

---

## Extension / dev noise

- **`ExtensionErrorFilter`** (client `useEffect`): prevents MetaMask and extension-injected script errors from polluting the Next.js dev overlay. **Not a license to hide real app bugs** — only extension-related noise.

---

## Design constraints for future changes

1. **Preserve the OS illusion** — avoid modern Material/Cards breaking the Mac chrome unless intentionally redesigning.
2. **Touch-first on small screens** — keep tap targets ≥ ~44px where possible; don’t put interactive resize handles above title bar without checking z-index.
3. **Keep external links consistent** — `noopener,noreferrer` for new tabs.
4. **Presaves URL** — artist updates campaigns; change **`PRESAVES_URL`** only when swapping Feature.fm links (folder UI uses that constant).
5. **Do not switch to static export** without auditing dynamic imports and asset paths (README guidance).

---

## Metadata

- **Site title:** “Michael Jones” (`layout.tsx` metadata).
- **Description:** “Personal brand / content / music”.

---

## Quick “where do I change X?”

| Goal | Location |
|------|----------|
| Countdown duration / speed | `CountdownPhase.tsx` — `INITIAL_*`, `TICK_MS` |
| Terminal lines | `TerminalBootPhase.tsx` — `BOOT_LINES` |
| ASCII duration | `page.tsx` — `ASCII_DURATION_MS` |
| Desktop colors / windows / links / tracks | `MacDesktop.tsx` |
| Global fonts / body overflow | `layout.tsx`, `globals.css` |
| Glitch effect (if re-added to flow) | `LetterGlitch.tsx` + wire into `page.tsx` |

---

## Maintainer intent (from project history — preserve unless asked otherwise)

- **Presaves** should open the **current** Feature.fm campaign (URL maintained in code).
- **EPK** opens the **Drive folder** directly; icon must display correctly (`epk_icon.png` under `/icons/`).
- **Mobile:** closing windows must **not** require double-tap; **×** stays **inside** the grey title bar.

---

*Last curated for assistants: aligns with Next.js 15 app in `personal_microsite`. README.md is intentionally left stale — it mentions a glitch phase, `GLITCH_DURATION_MS`, and double-click icons, none of which match the actual code. Do not update CLAUDE.md from README; update from source.*
