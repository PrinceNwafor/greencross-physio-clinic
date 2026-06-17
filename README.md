# GreenCross Physiotherapy Clinic — Website Preview

A fast, mobile-first, single-page **demo/preview** site for **GreenCross Physiotherapy Clinic**
(`@greencrossphysioclinic`), a physiotherapy clinic in **Lagos**.

Built as pure **HTML + CSS + vanilla JavaScript** — no build step, no dependencies, no npm.
Just open the file (or serve the folder) and it runs.

> **Positioning:** this is a free design preview the clinic can view, own and customise.
> All copy, photos, prices, HMO list, therapist names, address, phone and WhatsApp number
> are placeholders that are easy to replace (see **Editing** below).

---

## 🚀 Run it locally

It's a static site, so any of these works.

**Option A — just open it**
Double-click `index.html`. (Videos and the map embed work best when served over HTTP — use Option B.)

**Option B — run a tiny local server (recommended)**
```bash
# from inside the greencross-physio-clinic/ folder
python -m http.server 8000
# then visit:  http://localhost:8000
```

That's the "local run command". Any static server works (e.g. `npx serve`, VS Code Live Server).

## 🏗️ Build command

**There is no build step.** This is intentional — it keeps the site fast and dependency-free.
"Building" = copying the folder to any static host. To produce a deployable bundle, just zip
or upload the whole `greencross-physio-clinic/` folder as-is.

If you ever want one, a no-op build for CI/CD is simply: `echo "static site — nothing to build"`.

---

## 📁 Structure

```
greencross-physio-clinic/
├── index.html              The full one-page site (all sections)
├── css/
│   └── style.css           Design system + GreenCross brand tokens
├── js/
│   └── main.js             Nav, scroll-spy, reveal, counters, booking + WhatsApp
├── assets/
│   ├── logo/
│   │   └── greencross-logo.jpg     ← replace with final logo (same name = no code change)
│   ├── images/
│   │   └── posture-1…8.webp        ← gallery images (replace with real clinic photos)
│   └── videos/
│       ├── weve-got-you-covered.mp4   (hero background)
│       ├── back-pain-explained.mp4
│       ├── physio-key-notes.mp4
│       ├── pain-free-active-life.mp4
│       └── live-physical-best.mp4
└── README.md
```

### Sections on the page
Hero (clinic promise + video) → Preview notice → **Treatment paths** (back/neck pain, sports
injury, stroke/neuro rehab, post-surgery rehab, home physio, posture/wellness) → Why GreenCross
→ **Services/treatments** → How it works → Trust/credibility → Stats → **Therapist bios** →
**Gallery** (photos + videos) → **Outcome testimonials** → **Booking widget** (5-step assessment
booking + WhatsApp) → **Location/map** → HMO/insurance → **FAQs** → Final CTA → Footer.

CTAs used throughout: **Book Appointment**, **Chat on WhatsApp**, **View Services**.

---

## ✏️ Editing (where to replace placeholders)

| What to change | Where |
|---|---|
| **Logo** | Drop the final file in `assets/logo/` as `greencross-logo.jpg` (keep the name → nothing else to edit). For PNG, also update the 3 `assets/logo/...` references in `index.html`. |
| **Brand colours** | `css/style.css` → `:root` tokens (`--color-primary`, `--color-accent`, `--color-gold`). Already derived from the logo. |
| **WhatsApp number** | Edit it in **two** places: the `window.GREENCROSS = { whatsapp: '…' }` line near the bottom of `index.html`, and find/replace `2348000000000` across `index.html`. Use full international format, digits only (e.g. `2348012345678`). |
| **Phone** | Find/replace `+234 800 000 0000` and `+2348000000000` in `index.html`. |
| **Email** | Find/replace `hello@greencrossphysio.com`. |
| **Address** | Find/replace `Add clinic address` / `Add clinic street address` in `index.html` (hero info bar, location section, footer, structured data). |
| **Opening hours** | Hero info bar, the Location section, and the footer `.footer__hours`. |
| **Map pin** | In the Location section, change the `<iframe>` `src` to `https://www.google.com/maps?q=YOUR+ADDRESS&output=embed`. |
| **Gallery photos** | Replace files in `assets/images/` (keep names) or edit the `<img>`/`<video>` tags in the Gallery section. |
| **Therapist names/photos/bios** | The "Our Therapists" section — replace the `[ … ]` placeholders and the `GC` initials block with a real `<img>`. |
| **Services, prices, HMO list** | Services section, HMO row, and FAQ — plain text, edit in place. |
| **Testimonials** | "Patient outcomes" section — swap for real patient quotes (with permission). |
| **Stats** | The dark stats band — edit the `data-count` numbers. |
| **Instagram** | Already linked to `@greencrossphysioclinic`. |

### How the booking flow works
The 5-step widget (**Service → Therapist → Date & Time → Your Details → Confirm**) is front-end
only. On confirm it shows a success screen with a **"Send on WhatsApp"** button that opens a chat
**pre-filled with the booking details** to your WhatsApp number. To also store bookings in a
backend, replace the `setTimeout` in the `data-booking-confirm` handler in `js/main.js` with a
`fetch()` POST to your endpoint.

---

## 📱 Mobile-first & performance notes
- Mobile-first layout; breakpoints at 1024 / 900 / 768 / 480 px.
- `overflow-x` is locked so there's **no sideways scrolling/whitespace when swiping** on phones.
- Images are `loading="lazy"`; videos are `preload="metadata"` (hero preloads for the background).
- No frameworks or web fonts beyond Google Fonts — loads fast on Nigerian mobile data.

## ✅ Before going live
Replace placeholder copy/photos/prices/HMOs/therapist names, set the real WhatsApp number, pin the
exact map address, and add real Privacy/Terms pages (footer links currently point to `#`).
