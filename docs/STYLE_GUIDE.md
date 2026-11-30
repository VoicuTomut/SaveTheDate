# Save the Date — Style Guide

**Andrei & Camila · 16.05.2027 · Târgu Mureș**

This document is the single source of truth for how the Save the Date website looks, moves and speaks.
Every color, font, animation and sentence on the site should be traceable back to a rule here.

---

## 1. Concept & mood

> *A blue letterpress invitation that opens onto the sea.*

Andrei is from **Romania** 🇷🇴, Camila is from **Santa Cruz, Bolivia** 🇧🇴.
The site opens like a theatre: a full-screen, **clean royal-navy velvet curtain**. A tap draws it open —
**cloth-simulated and rendered in Blender** (real velvet, weight, folds and light) — onto a **deep-navy** page where
*"Save the Date"* is already waiting in pale, engraved script. Scrolling fades it away onto our film by the sea.

References: minimal digital save-the-date videos (velvet curtain reveal, embossed tone-on-tone florals, soft reveal)
and fields of blue flowers (nemophila, cornflower).

| Keyword        | In practice                                                                 |
| -------------- | --------------------------------------------------------------------------- |
| **Luxurious**  | Velvet curtain, embossed flowers, refined serif + formal script               |
| **Clean**      | One paper color everywhere, lots of air, no busy decoration                 |
| **Continuous** | Pages flow into each other; videos fade into the paper — no hard breaks     |
| **Clear**      | Videos at full quality, never tinted or blurred; text always crisp           |
| **Smooth**     | Slow, silky motion — never bouncy, never blurred                            |

**Avoid:** colored clip-art flowers, heavy overlays on video, blur effects on text, bouncy easing, emoji in copy.

---

## 2. Color

All colors live as CSS custom properties in [`css/colors.css`](../css/colors.css) —
**never hard-code a color in components.** Embossed SVG art uses the same values (see `tools/generate_emboss.py`).

| Token            | Hex       | Role                                               |
| ---------------- | --------- | -------------------------------------------------- |
| `--paper`        | `#0F1A3D` | Deep navy — the page, everywhere                   |
| `--paper-light`  | `#17244F` | Lighter navy — raised surfaces                     |
| `--paper-deep`   | `#0A1230` | Navy in shadow                                     |
| `--paper-raised` | `#162350` | Embossed flower surface                            |
| `--ink`          | `#E6ECF8` | Primary text, blue-ivory (14.3:1 on paper)         |
| `--ink-soft`     | `#B9C6E2` | Secondary text (9.9:1 on paper)                    |
| `--cornflower`   | `#9FB6EC` | Eyebrows, links, icons (8.4:1 on paper)            |
| `--curtain-velvet`| `#0B1452` | Royal-navy velvet curtain (Blender render)        |
| `--std-ink`      | `#B7C7EA` | "Save the Date" on the navy page (engraved glow)   |
| `--qr-bg` / `--qr-ink` | `#E6ECF8` / `#0F1A3D` | QR codes stay dark-on-light so every camera reads them |
| `--midnight`     | `#0F1A3A` | Video shading (only behind text)                   |
| `--white`        | `#FFFFFF` | Text on video                                      |

Rules:

- **Velvet** on the page background: cut from the opening curtain itself (`assets/texture/velvet.jpg`, made seamless by
  `tools/make_velvet.py`), so the page continues the curtain; the cards stay plain paper.
- **One paper color** for every non-video page — continuity comes from never switching backgrounds.
- **Videos stay clear.** Shading is a gradient *only* where text sits (bottom/top edge), never a full tint.
- Video pages melt into the velvet: `--melt-bottom` / `--melt-top` masks fade the picture itself to transparent (no flat colour band).
- **Pearl white** (`--pearl`) for the embossed flowers and the hand-drawn ribbon that ties the date & countdown (bow on top).
- Text on paper is ink; text on video is white with a soft shadow.

---

## 3. Typography

Google Fonts with the `latin-ext` subset (Romanian `ă â î ș ț`, Spanish `á é í ó ú ñ ¡ ¿`).

| Role          | Font                 | Usage                                                  |
| ------------- | -------------------- | ------------------------------------------------------ |
| **Script**    | *Imperial Script*    | Save the Date, names, love quote, godparents, parents, closing |
| **Serif**     | *Cormorant Garamond* | Titles, dates, times, tracked uppercase labels         |
| **Body**      | *Jost* (300)         | Paragraphs                                             |

Rules:

- Tracked uppercase labels (`SAVE THE DATE`, `CUNUNIA RELIGIOASĂ`) use Cormorant 600, `letter-spacing ≈ 0.3–0.5em`,
  with equal `padding-left` so they stay optically centred.
- **Text must never be cut:** fluid sizes with `clamp()`, wrapping allowed, `text-wrap: balance` for script lines,
  no fixed widths on text.
- Script never below `1.75rem`, always weight 400 with `font-synthesis: none` (it has one weight; never a fake bold).
- The "&" between names is always Cormorant Garamond *italic 300*, never the script ampersand.
- Script lines get extra inline padding so swashes are never clipped.
- Numbers use lining figures (`font-variant-numeric: lining-nums`).

---

## 4. Layout

- **Mobile first** — most guests open the link from WhatsApp.
- Pages: centred single column, max `640px` (text) / `980px` (wide content), generous vertical padding.
- Pearl flower sprays (`emboss-side.svg`) sit beside the content, not in the gaps between sections: each is tied to a spot in the text (`.edge-anchor`) and grows in from the edge of the screen, about half of it showing, whole, with no fade, behind the text. They alternate sides, never touch text and never reach past a section edge, on any screen; since they move with the content, Safari's bars showing or hiding doesn't shift them.
- Thin `1px` lines (ink at 22–45% opacity) separate items; no boxes or cards — except the two stationery cards
  (details + reply), drawn like an invitation's enclosure and reply cards: raised navy paper, fine double rule,
  embossed corners. Side by side on desktop, stacked on phones.
- Photos and film get a thin white inner frame line, like a mounted print.

### Page structure

1. **Curtain** — full screen, clean royal-navy velvet (Blender cloth render), with only a discreet "tap to open" ring.
   Tap → the curtain draws open and reveals *"Save the Date"*, already there on the deep-navy page (it is in the render
   itself, captured from the site, so the hand-off to the live page is invisible). A scroll cue sits under it.
   Scroll, swipe or tap → Save the Date fades away onto the playing hero film.
2. **Hero film** — beach kiss video (AI-sharpened), clear; names, date, place over a bottom shade.
3. **Invitation** — script names, one simple sentence, date box (*MAI · DUMINICĂ | 16 | 2027 · ORA 12:00*), countdown.
4. **Our story** — love quote *"Te iubesc până la infinit și mai departe"*, framed film of us walking toward each other,
   Santa Cruz ↔ Târgu Mureș arc with a gliding heart, "11.000 km" and *"Ce înseamnă 11.000 de kilometri…?"*.
5. **Godparents** — Ciprian & Andreea Nicoară.
6. **The day** — ceremony 12:00 Catedrala Mică · reception 14:00 Casa Boema; 🇷🇴 & 🇧🇴 *"Două tradiții, o singură petrecere"*;
   add to calendar; **photo QR codes** (see the photos → `gallery.html`; add your photos → `upload.html`, no account).
7. **For our guests** — *Details* card (attire: elegant · formal, a touch of royal blue, no colour code required;
   party until midnight; parking; Hotel Sandoria) and *Reply* card (RSVP by 1 April 2027: name, accepts / declines,
   adults, children, additional details or allergies → Google Sheet). Questions: Andrei & Camila's WhatsApp numbers as
   plain text (no links, no QR).
8. **Closing film** — sunset lift, played once and resting on the last frame; "Vă așteptăm", names, flags.

Controls: small language pill (top right) and a small round music button (bottom right), both glass so they read on paper and video.

---

## 5. Motion

| Token           | Value                            | Use                               |
| --------------- | -------------------------------- | --------------------------------- |
| `--ease-silk`   | `cubic-bezier(0.16, 1, 0.3, 1)`  | Entrances, reveals, carousel      |
| `--ease-velvet` | `cubic-bezier(0.76, 0, 0.24, 1)` | Line drawing                      |
| `--ease-breeze` | `cubic-bezier(0.45, 0, 0.55, 1)` | Looping: breathing hint, heart    |

- Durations are long: reveals 0.9–1.1 s; the curtain plays at 0.75× (about 4.4 s); Save the Date fades over 2 s.
- **Smooth scrolling** via Lenis (falls back to native).
- Reveals: **fade + 26px rise only** — no blur, so text is crisp at every frame.
- Curtain: a pre-rendered film (3.3 s, 30 fps, motion blur), cloth-simulated in Blender — the realism comes from physics,
  not CSS. The hero video is the texture behind the curtain in the render, and the live hero video starts at the same
  moment, so the hand-off is seamless. Fully reproducible from `tools/blender/` (see the README there).
- Respect `prefers-reduced-motion`: instant reveals, no autoplay.
- Animate only `transform` and `opacity`.

---

## 6. Imagery, video & music

- Only our own photos and videos. Raw originals stay in `resources/` (git-ignored).
- Photos: max 1600px, JPEG q80, **EXIF/GPS stripped**.
- Videos: H.264, CRF 20–23, full 1080p (portrait crops for phones where needed), muted, `playsinline`,
  played only while on screen.

| File                | Source            | Where           |
| ------------------- | ----------------- | --------------- |
| `hero(-portrait)`   | beach kiss (edit), Real-ESRGAN x4plus | Hero  |
| `story`             | walking together  | Our story       |
| `closing(-portrait)`| beach at sunset, starts mid-kiss (first 3.25 s trimmed); loops, holding the last frame 2.5 s | Closing |
| `curtain(-portrait)`| Blender cloth render (`tools/blender/curtain.py`) | Curtain opening |

- **Music:** *Contigo Quiero Todo* (Edgar Alejandro), our own recording at `assets/audio/contigo-quiero-todo.mp3`
  (192 kbps MP3), played by a hidden `<audio>` element. Starts with the curtain tap, fades in, loops; the round button pauses / resumes (remembered).
- **Gallery (`gallery.html`):** guests' photos shown on the site itself, never a Drive page — a masonry wall in
  reading order (newest first), each photo a mounted print with a thin white inner frame and a caption strip (who took
  it · hairline heart with likes); guest filter as small tracked names on one line; lightbox with the guest's name in
  script, likes, swipe / arrows, download. Only the couple (secret key) sees a × to delete photos. Images are served by Google from the shared Drive folder.
- **RSVP & photo uploads:** one Google Apps Script (`tools/apps-script/`); its URL and the album link live in
  `js/config.js`. Until filled, the codes show "link coming soon" and the forms say "available soon".

---

## 7. Voice & languages

Fully trilingual: **Română (default) · English · Español**, auto-detected, switchable, remembered, `?lang=ro|en|es`.

- All copy lives in `js/i18n.js`.
- Tone: warm, short, elegant.
- Proper names never translated: **Catedrala Mică**, **Casa Boema**, **Târgu Mureș**, **Santa Cruz**.

| Item       | Value                                       |
| ---------- | ------------------------------------------- |
| Couple     | Andrei & Camila                             |
| Godparents | Ciprian & Andreea Nicoară                   |
| Date       | Sunday, 16 May 2027                         |
| Ceremony   | 12:00 — Catedrala Mică, Târgu Mureș         |
| Reception  | 14:00 — Restaurant Casa Boema, Târgu Mureș  |

---

## 8. Quality checklist

- [ ] No text cut or overlapping decoration at 360px, 390px and desktop widths
- [ ] Contrast ≥ 4.5:1 for body text
- [ ] Videos sharp, untinted; shading only behind text
- [ ] Keyboard reachable controls with visible focus
- [ ] `prefers-reduced-motion` honored
- [ ] Works on iOS Safari & Android Chrome

---

## 9. File organization

```
/
├── index.html
├── css/
│   ├── colors.css            # color tokens (only place with color values)
│   └── style.css             # layout, components, motion
├── js/
│   ├── config.js             # Apps Script + album links
│   ├── i18n.js               # RO / EN / ES copy
│   ├── main.js               # curtain, music, auto-scroll, reveals, countdown, RSVP, …
│   ├── upload.js             # upload.html: guests' photos, no account
│   └── gallery.js            # gallery.html
├── assets/
│   ├── florals/              # pearl-white embossed flowers + ribbon frame (generated)
│   ├── img/                  # optimized photos
│   ├── video/                # optimized videos + posters
│   └── audio/                # background song
├── upload.html               # add your photos (QR target)
├── gallery.html              # everyone's photos: masonry wall, guest filter, lightbox
├── tools/
│   ├── apps-script/          # RSVP → Google Sheet, photos → Google Drive (setup in its README)
│   ├── generate_emboss.py    # regenerates the flowers in assets/florals (generate_ribbon.py: the ribbon)
│   └── blender/              # velvet curtain scene (cloth simulation + render script)
├── docs/
│   └── STYLE_GUIDE.md
└── resources/                # raw originals (git-ignored)
```
