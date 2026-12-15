# Trip itinerary site

Static GitHub Pages site → https://pattyhsu.github.io/trip/ (repo `pattyhsu/trip`, branch `main`).
`index.html` lists the trips as cards; each trip is one self-contained page (`kyoto.html`, `newyork.html`, …)
with all CSS/JS inline and no build step.

## Before building or changing a page: match the other pages

**Copy what most trip pages do, not whichever page happens to be open.** Some pages are one-offs
(see the list below). Before adding a component, grep the other pages for it and follow the
majority.

### Day maps: Google Maps embeds only
- Every day gets a Google Maps **directions** embed in a `.day-map` box with a `.map-label`, as on
  `sandiego.html`, `kyoto.html`, and `qingdao.html`:
  ```html
  <div class="day-map">
    <div class="map-label">A → B → C</div>
    <iframe src="https://www.google.com/maps/embed?pb=…" allowfullscreen loading="lazy"></iframe>
  </div>
  ```
- `pb` format: `!1m{M+15}!1m12!1m3!1d{scale}!2d{lng}!3d{lat}!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1`
  `!4m{M}!3e{mode}` then for each stop i
  `!4m5!1s0x0%3A0x{i}!2s{Name+Address}!3m2!1d{lat}!2d{lng}`, ending with
  `!5e0!3m2!1szh-TW!2sus!4v1`.
  - Here `M = 1 + 6 × stops`.
  - `mode`: `0` = driving, `2` = walking.
- A single place can use `https://www.google.com/maps?q=Place+Name&z=13&output=embed`.
- **Don't use Leaflet/OpenStreetMap maps.** `barcelona.html` is the only page with them and
  should not be copied for maps.
- After pushing, check on the live page that the Google route draws.

## Page conventions
- Fonts: Noto Serif TC + Cormorant Garamond. Each trip has its own palette, and its index card is
  tinted to match.
- The page is laid out as:
  - a sticky day nav with a `‹ 旅程` back link
  - a hero
  - an overview with info cards
  - a `✅ 訂位狀態` bookings card
  - day blocks with `.timeline-item`s
  - a footer
- All pages carry `<meta name="robots" content="noindex">`.
- Booking status appears only in the 訂位狀態 card, never inline in the timeline:
  - `✅ 確認` (booked)
  - `⚠️ 待訂位` (to book)
  - `◻️ 候選` (maybe)
- Text is terse and factual Traditional Chinese, with no sentimental taglines. `cancun.html` is all
  English.
- Apply venue names and times exactly as given. When a stop changes, keep the day subtitle and the
  bookings card in sync.

## Deploy
After each change: `git add <file> && git commit && git pull --rebase && git push`. The remote
sometimes has commits made elsewhere. Pages takes about a minute to update.
