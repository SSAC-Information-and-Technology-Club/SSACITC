# v3.1: logo-only header, language switch removed, smaller drawer view buttons

# v3 changes (full check + home redesign)

## Fixed
- **PC layout bug:** the sidebar icons (`.nav-icon`) only had a size inside the phone media query, so on PC they rendered at 512px and pushed the whole page away. Icons are now sized everywhere and hidden in the PC top bar.
- **Sidebar (phone/tablet):** Panel item now has an icon and a rotating arrow, submenu links are indented, active page is highlighted, "Join SSACITC" button text is readable (it was dark on dark), compact/expanded buttons use proper icons and show which mode is on.
- **Header actions:** Join/Log in buttons no longer wrap; the duplicate "Log in" on PC is removed; tablets get a clean two-row header.
- **Fonts:** every `font:` shorthand now has a fallback (Outfit/Manrope -> sans-serif) so text never turns into serif if Google Fonts is slow.
- Hero no longer has the stray lighter box behind it.

## New home page
- Hero order: logo -> full club name (large) -> "SINCE 2023 · N MEMBERS" badge -> tagline -> Join / Explore buttons. The number comes from the approved-member count in `publicStats/main` (open the Admin dashboard once to refresh it). Until a number is available it shows "SINCE 2023 · STUDENT-LED TECH COMMUNITY".
- Club introduction taken from the official proposal: Club overview, Vision & Mission, Strategic objectives (01-06), Core activity areas, Guiding values, Event portfolio, Moving forward + contact.
- Event posters (Olympiad 2023, Nova Spectrum '24, VisionNEX 25) are in `images/`. They were cropped from phone screenshots, so replace them with the original files using the same names for sharper results. Tap a poster to enlarge.
- Tech background: perspective grid, circuit lines, scan line, floating code symbols and the node network. Animations switch off for "reduced motion".

## Tested (headless Chromium)
- Widths 320 / 375 / 414 / 768 / 820 / 1024 / 1280 / 1536: no sideways scrolling, all images load.
- All public pages open on phone and PC with no JavaScript errors or 404s.
- Home page with sample Firebase data: member count, stats and upcoming event render correctly.
- Not tested: live Firebase login, uploads and admin screens (same code as before).

---

# SSACITC Website — Home & Admin Upgrade

This update is based on the current SSACITC project bundle, including its member/panelist application workflows.

## Included files

- `index.html` — public pages, navigation and page containers
- `style.css` — responsive layout, home page, hero and floating topic tags
- `panel.css` — dashboards, application inbox and admin controls
- `script.js` — Firebase app, homepage data rendering, event manager, video manager and existing club workflows
- `boot.js` — loading/error fallback
- `qr.js` — QR generator
- `logo.jpg`, `hero.jpg` — site visual assets
- `firestore.rules` — Firestore security rules, including public event details and aggregate homepage stats
- `storage.rules` — Admin-only video uploads to Firebase Storage

## Home page changes

- Hero headline: **Build. Break. Learn. Together.**
- Join SSACITC is the first hero action; Explore the club is second.
- Login / My account is visible in the top header.
- Floating Build, AI · Create, Robotics and Web · Design tags remain around the logo.
- “What we do” shows workshop, student project and video-learning cards.
- Homepage stat strip shows approved members, shared projects and workshops. Member totals are exposed only as aggregate counts through `publicStats`, not by making member records public. Admin dashboard visits refresh this aggregate.
- Upcoming event card displays a confirmed event's date, time, venue and description.
- Member spotlight shows current committee profiles and their role descriptions.
- Featured videos are rendered on the homepage when Admin selects **Home page** in the video manager.

## Admin controls and content

- Registration open/close and application-window controls are moved below the dashboard stats and quick-action cards.
- Application inbox tabs use a mobile-friendly two-column segmented layout and four columns on wider screens.
- Admin has a new **Upcoming events** page to publish or delete confirmed workshops, meetings, competitions, orientations and other events.
- In Admin → Videos, choose **Home page** to feature a YouTube link or direct video. Admin can also upload a video file from a device (up to 300 MB); Firebase Storage rules restrict uploads/deletes to the verified Admin account.

## Firebase deployment

1. Replace the website files in the GitHub Pages root with the files in this folder. Keep `index.html`, `script.js`, `style.css`, `panel.css`, `boot.js`, `qr.js`, `logo.jpg` and `hero.jpg` together in the root.
2. In Firebase Console → Firestore Database → Rules, review and publish `firestore.rules`.
3. In Firebase Console → Storage → Rules, review and publish `storage.rules`.
4. Sign in as the verified Admin and open the Admin dashboard once. This refreshes the public aggregate counts in `publicStats/main`.
5. Open Admin → Upcoming events and publish real event dates, times and venues. Do not publish placeholder event details.
6. Open Admin → Videos, add a YouTube URL or upload a video file, and choose **Home page** to show it on the homepage.
7. Test with designated Admin, panelist, approved member and pending-registration accounts before announcing the update.

## Validation performed

- JavaScript syntax checked with Node.js for `script.js`, `boot.js` and `qr.js`.
- HTML parsed; no duplicate IDs or missing internal hash targets found.
- CSS brace balance checked for `style.css` and `panel.css`.
- Static checks only: live Firebase authentication, Firestore/Storage rules, video playback/upload, Admin event publishing and print flows still need testing in the actual Firebase project.
