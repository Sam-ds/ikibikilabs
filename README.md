# Ikibiki Labs

The studio site for **Ikibiki Labs**, an independent Android studio. It showcases
two apps in build:

- **Helpful Pets**, a digital wellness companion that turns screen-time goals
  into a living pet.
- **One Achiever**, a cinematic goal tracker for milestones, money goals, habits
  and the days that matter.

**Live site:** <https://ikibikilabs.space>
**Hosting:** GitHub Pages (static, no build step)

---

## Pages

| Path | What it is |
| --- | --- |
| `/` | Studio showcase for both apps |
| `/helpful-pets.html` | Helpful Pets product page |
| `/one-achiever.html` | One Achiever product page |
| `/privacy-policy.html` | Pets by Ikibiki privacy policy (Helpful Pets) |
| `/one-achiever-privacy.html` | One Achiever privacy policy |
| `/404.html` | Custom "off the path" page |

The two privacy policies are separate because each app handles data differently.
Both are public, indexable and linked from the site footer, the app pages and the
404 page.

---

## What is on the site

**Studio home**

- A hero with one real screen from each app
- Two app cards with status, feature tags, screens and privacy links
- Studio principles and a direct contact band
- No email capture or waitlist form

**Helpful Pets**

- Real Android screens for Home, Focus, Insights, Habits, Pet voice, Reminders
  and Hydration
- Nap mode art with the four buddies
- A drag, arrow and snap buddy carousel
- An honest build timeline
- The `prefers-reduced-motion` path

**One Achiever**

- An emerald and gold cinematic theme using the app's own Manrope and Playfair
  Display fonts
- Reverse countdowns, money goals, the money hub, life events, habits, sharing
  and password-locked private goals
- A home-screen widget panel with life event counters and the Money Tracker
- Eighteen real captures from the Android build, from goals and money to
  widgets, habits and settings
- A private-by-design panel and a dedicated policy link

All imagery, fonts and content are local. There are no third-party runtime
dependencies, analytics, adverts or storage.

---

## Project structure

```
.
├─ index.html                     # studio showcase
├─ helpful-pets.html              # Helpful Pets product page
├─ one-achiever.html              # One Achiever product page
├─ privacy-policy.html            # Pets by Ikibiki privacy policy
├─ one-achiever-privacy.html      # One Achiever privacy policy
├─ 404.html
├─ css/
│  ├─ styles.css                  # Helpful Pets design system and shared base
│  ├─ showcase.css                # studio homepage
│  ├─ one-achiever.css            # One Achiever product page
│  ├─ legal.css                   # shared legal layout
│  └─ one-achiever-legal.css      # One Achiever legal theme
├─ js/
│  └─ main.js                     # menu, reveals, carousels, progress bar
├─ assets/
│  ├─ img/                        # Helpful Pets screens, art, logos
│  ├─ fonts/                      # Nunito 400/600/700/800
│  └─ one-achiever/
│     ├─ screens/                 # 18 real One Achiever captures
│     ├─ fonts/                   # Manrope and Playfair Display
│     ├─ brand-logo.png
│     ├─ brand-mark.png
│     └─ og.png                   # 1200x630 share card
├─ og-image.png                   # Helpful Pets share card
├─ og-studio.png                  # studio share card
├─ favicon.svg
├─ apple-touch-icon.png
├─ manifest.webmanifest
├─ CNAME                          # ikibikilabs.space
├─ robots.txt
├─ sitemap.xml
└─ .nojekyll
```

The Helpful Pets app lives in a separate Flutter project (`D:\opencode\digikpets`
on this machine). One Achiever lives in `D:\opencode\cross_it_off`. The images in
`assets/` come from those builds, so the site reflects the real products rather
than mockups.

---

## Preview locally

```powershell
python -m http.server 4173
```

Open <http://127.0.0.1:4173/>. Use a second terminal if port 4173 is already in
use.

---

## Deploy to GitHub Pages

1. Push this folder to `Sam-ds/ikibikilabs`.
2. In **Settings > Pages**, deploy from `main` / `(root)`.
3. Set the custom domain to `ikibikilabs.space`. The committed `CNAME` keeps it.
4. Point DNS at GitHub Pages:

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `sam-ds.github.io` |

5. Enable **Enforce HTTPS** once the certificate is issued.

---

## Updating the pages

- **Studio copy and app cards:** `index.html` and `css/showcase.css`.
- **Helpful Pets status, screens and roadmap:** `helpful-pets.html`,
  `assets/img/` and `css/styles.css`.
- **One Achiever copy and screens:** `one-achiever.html`, `assets/one-achiever/`
  and `css/one-achiever.css`.
- **Helpful Pets privacy:** `privacy-policy.html` and `css/legal.css`.
- **One Achiever privacy:** `one-achiever-privacy.html` and
  `css/one-achiever-legal.css`.
- **Share cards:** replace `og-studio.png`, `og-image.png` or
  `assets/one-achiever/og.png`.
- **Dates:** search for `26 November 2026` in the legal pages when the policy
  version changes.

When a build reaches Google Play, update the app status pills on the studio and
product pages from "in build" to "Available on Google Play".

---

## Responsive behaviour

- Tested from 320px phones through 1920px desktops.
- Below 980px the studio hero stacks, the app cards become one column and the
  One Achiever hero art resizes.
- The Helpful Pets buddy carousel and both screenshot rows scroll horizontally
  with native touch and swipe.
- The mobile menu is keyboard accessible and closes on Escape.
- `prefers-reduced-motion` is respected throughout.

---

## Notes

- All imagery and fonts are local. There are no third-party runtime dependencies.
- The header uses the official dark brush logo, converted to a white transparent
  asset (`assets/img/logo-ikibiki-labs.png`).
- The One Achiever package name is intentionally not printed on the site.
- No analytics, no storage, no email collection.

---

## Privacy policies

- **Pets by Ikibiki (Helpful Pets):**
  <https://ikibikilabs.space/privacy-policy.html>
- **One Achiever:**
  <https://ikibikilabs.space/one-achiever-privacy.html>

The Pets by Ikibiki policy is effective 9 November 2026, version 2026-11-09.1.
The One Achiever policy is effective 26 November 2026, version 2026-11-26.1.
