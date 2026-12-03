<h1 id="polaroid-wall">
  <picture>
    <source media="(max-width: 650px) and (prefers-color-scheme: dark)" srcset="docs/readme/cover-mobile-dark.jpg">
    <source media="(max-width: 650px)" srcset="docs/readme/cover-mobile-light.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/cover-dark.jpg">
    <img src="docs/readme/cover-light.jpg" alt="Polaroid Wall: guests post photos from their phones and they appear on the venue TV as Polaroids, shown as the photo wall and the TV slideshow with generated demo photos">
  </picture>
</h1>

**Polaroid Wall is a guest photo wall for weddings, celebrations and multi-day events.** Guests scan a QR code, enter a shared password, snap a photo and write a short note. It appears on a live Polaroid-style wall that everyone at the event can see, and on the venue TV.

There are no cloud services to sign up for: one small Node process, a SQLite file and a folder of photos. It was built for a six-day wedding with about fifty guests.

| Stage | Runs on | Tested | License |
| --- | --- | --- | --- |
| Live, built for a six-day wedding | Node.js 20+, Express, SQLite and sharp, with Caddy in front | No automated test suite | MIT |

**[Run it locally](#quickstart)** · [Deploy it on a server](docs/deploy.md) · [Settings and admin API](docs/reference.md) · [Build note on forkthis](https://forkthis.ai/polaroid-wall/)

<a id="features"></a>

## What it can do

- **Post a photo from your phone.** Enter the event password once, then post photos with a short note. JPEG, PNG, HEIC/HEIF from iPhones, WebP and GIF all work. A confetti burst fires on every successful upload.
- **Browse the wall.** Photos sit in a grid of tilted Polaroid cards with the notes in handwritten script. New photos appear within 30 seconds without a page refresh. Filter chips let guests browse by event day (Welcome, Rehearsal, Wedding Day and so on), and returning guests see a "new since your last visit" strip at the top.
- **Keep a photo.** Tap any card to open it full screen, or save it with its note as a Polaroid PNG.
- **Put it on the venue TV.** `/tv/` shows a new photo every nine seconds with a slow Ken Burns pan, a live clock, the photo count, and the upload address and password.
- **Look after the photos.** The admin page at `/admin.html` lets you browse every photo, edit a guest's name or note, delete a photo, or download everything as one ZIP.
- **Keep it private.** By default the event password gates viewing as well as uploads. Guests enter it once and stay signed in for a month. Set `PRIVATE_WALL=0` for a public wall.
- **Back it up.** An optional hourly job copies the database and the photos, keeping the last 48 of each.

<a id="tv--slideshow-mode"></a>

## See it

| Photo wall | Admin panel |
|---|---|
| <img src="docs/wall-desktop.jpg" alt="The photo wall: a grid of tilted Polaroids with handwritten notes and an Add your photo button"> | <img src="docs/admin-dashboard.jpg" alt="The admin panel: a grid of every photo with edit, delete and download controls"> |

<p align="center">
  <img src="docs/tv-mode.jpg" alt="TV slideshow: one Polaroid of a ceremony setup with a handwritten note, the photo count, and the upload address and password in the corner">
</p>

The screenshots use generated demo photos and made-up guests (see [`demo/`](demo)).

<a id="quick-start-local-dev"></a>

## Quickstart

Needs Node.js 20 or newer. This runs everything from one process on your own machine.

```bash
cd server
npm install

# SERVE_STATIC=1 makes the Node server also serve index.html, tv/, admin.html, img/ and /uploads
APP_DIR=/tmp/pw/app WEB_ROOT=/tmp/pw/web SERVE_STATIC=1 \
UPLOAD_PASSWORD=demo-password ADMIN_PASSWORD=admin-demo \
node server.js
```

Open <http://127.0.0.1:3300/> (wall), `/tv/` (slideshow) and `/admin.html` (admin).

Want something to look at? From the repository root, in a second terminal, seed it with the bundled demo photos:

```bash
node demo/seed.js http://127.0.0.1:3300 demo-password
```

<a id="deployment-vps--caddy--systemd"></a>

In production, leave `SERVE_STATIC` unset and let Caddy or nginx serve the static files. Photos in `/uploads` are always served by the Node process so the viewing session protects them. [docs/deploy.md](docs/deploy.md) walks through a server setup: a system user, the systemd unit, a Caddyfile and the backup job.

<a id="tech-stack"></a>
<a id="project-structure"></a>
<a id="security-notes"></a>

## How it’s built

```
polaroid-wall/
├── index.html              # Main guest-facing page (no build step)
├── admin.html              # Admin panel (view, edit, delete, download ZIP)
├── robots.txt              # Keeps the whole site out of search engines
├── js/
│   ├── config.js           # Your event: names, dates, days
│   ├── wall.js             # The wall, uploads, lightbox and sign-in gate
│   ├── itinerary.js        # Itinerary modal
│   └── admin.js            # Admin panel
├── tv/
│   ├── index.html          # TV/slideshow mode
│   └── tv.js
├── img/
│   └── hero.jpg            # Hero background (replace with your own)
├── server/
│   ├── server.js           # Express backend
│   ├── package.json
│   ├── backup.sh           # Hourly backup script
│   └── polaroid-wall.service  # systemd unit template
├── demo/
│   ├── seed.js             # Uploads the demo photos to a running server
│   └── photos/             # Generated demo images (no real people)
└── docs/                   # Screenshots, the deploy guide and the reference
```

- **One process, one file.** Node.js 20 and Express 4 with five dependencies: `multer` for uploads, `sharp` for images, `better-sqlite3` for the database (in WAL mode), and `archiver` for the ZIP export. The front end is plain HTML and JavaScript with no framework and no build step. Fonts are Cormorant Garamond, Dancing Script and Jost from Google Fonts.
- **Phone photos.** `sharp` turns each upload upright from its EXIF data, re-encodes it as JPEG at up to 2048 pixels, and crops a 640-pixel thumbnail around the most interesting part of the picture. Re-encoding drops EXIF data, GPS location included. Formats are identified by their magic bytes, with dimension and pixel limits checked before decoding.
- **Files.** Names are random and chosen by the server. Each photo is written to a `.part` file and renamed when complete. Photos are served with no dotfiles and no directory listing.
- **Sessions.** A viewing session is an HMAC-SHA256-signed expiry in an `HttpOnly`, `SameSite=Lax` cookie, issued only after the event password. Passwords are compared in constant time. Eight wrong guesses per IP in 15 minutes, on the guest or admin password, lock that IP out until the window passes. Uploads are limited to 200 per IP per 15 minutes, generous for shared venue Wi-Fi.
- **Headers.** A Content-Security-Policy with `script-src 'self'`, so there are no inline scripts or handlers anywhere, plus `frame-ancestors 'none'`, `nosniff` and `noindex`. `robots.txt` disallows everything.
- **On the server.** A dedicated `nologin` user under systemd hardening, writing to two folders only and listening on 127.0.0.1 behind Caddy, which handles HTTPS. `backup.sh` takes a hot SQLite backup and a tarball of the uploads.
- **The Polaroid download.** Each saved Polaroid is drawn with the Canvas API in the guest's own browser, so the server never renders images on request.

## One design decision

**Built for a TV nobody touches.** During a wedding nobody walks over to fix the TV, so it looks after itself. It holds a wake lock so the screen never sleeps, hides the cursor after three seconds, and checks for new photos every 30 seconds. On a private wall it asks for the event password once and keeps a month-long session.

<a id="configuration"></a>
<a id="backend-environment-variables"></a>

## Make it yours

All event-specific text lives in the `CONFIG` block in `js/config.js`:

```js
const CONFIG = {
  names:         'Alex & Jordan',           // displayed in hero and header
  monogram:      'A♡J',                     // short monogram for header + footer
  eventDate:     '2026-06-21T17:00:00-05:00', // ISO datetime of main event (for countdown)
  eventLabel:    'The Big Day',             // shown in sticky header
  venue:         '[Your Venue]',            // short venue name
  location:      '[Your City]',             // city shown in header
  headerRight:   'Jun 21, 2026<br>[Venue]', // top-right header text (HTML ok)
  heroDate:      'Saturday, June 21, 2026 · 5:00 PM',
  heroVenue:     '[Your Venue Name · Your City]',
  countdownText: 'until the big day.',
  days: [
    { id:'2026-06-19', label:'Arrival' },
    { id:'2026-06-20', label:'Rehearsal' },
    { id:'2026-06-21', label:'The Big Day', wedding:true },
    { id:'2026-06-22', label:'Farewell' },
  ]
};
```

- **The itinerary.** Update the itinerary modal in `index.html` (search for `<!-- ITINERARY MODAL -->`) with your actual schedule.
- **The TV page.** Update the names, domain and password text in `tv/index.html`.
- **The hero image.** Replace `img/hero.jpg` with your own.
- **Passwords and privacy.** Set `UPLOAD_PASSWORD`, `ADMIN_PASSWORD`, `SESSION_SECRET` and `PRIVATE_WALL` as environment variables in your systemd unit or `.env` file, never in source. [docs/reference.md](docs/reference.md) lists every variable and the admin API.

<a id="admin-panel"></a>

## Known limits

- **One shared password.** Guests share the event password; there are no individual guest accounts. The admin page isn't linked from the guest pages, so bookmark it.
- **Polling, not push.** The wall and the TV check for new photos every 30 seconds, so a new photo can take up to half a minute to appear.
- **One server.** Photos and the database live on the same machine as the app, and the backup job keeps its copies there too. Copy them elsewhere if you want off-site backups.

<a id="license"></a>

## Credits and license

[MIT License](LICENSE), copyright 2026 Jason Clark. Built on Express, sharp, better-sqlite3, multer and archiver.

---

<p><img src="docs/readme/fork.svg" width="18" height="18" alt=""> <b>Part of <a href="https://forkthis.ai/">forkthis</a></b> · projects and proofs of concept · <a href="https://forkthis.ai/polaroid-wall/">Polaroid Wall’s build note</a></p>
