# StayNest

StayNest is a front-end vacation rental browser and demo booking app built as a single-file student portfolio project using plain HTML, CSS, and JavaScript.

## Features

- **Browse & filter stays:** Explore 10 fictional stays across Indian cities (Goa, Manali, Hyderabad, Vizag, Jaipur, Munnar, Chennai, Pondicherry, Ooty, and Mumbai) filtered by category (`All`, `Beach`, `Cabins`, `City`, `Countryside`, `Luxury`).
- **Search & sort:** Search by stay name or city, filter by guest capacity, and sort by Recommended, Price (low to high / high to low), or Top rated.
- **Interactive booking modal:** View descriptions and amenities, pick check-in/check-out dates and guest count, and see a live price breakdown (nightly subtotal, $25 cleaning fee, and 12% service fee).
- **Double-booking check:** Prevents reserving overlapping dates for the same listing.
- **Saved stays & trips:** Toggle favorites and manage/cancel demo bookings, persisted in the browser with `localStorage`.
- **Responsive layout:** Adapts cleanly for desktop and mobile screens.
- **Layered image loading:** Looks for local images in `images/<id>.{jpg,jpeg,png,webp}` first, falls back to online placeholder photos, and finally renders CSS gradients if offline.

## Tech Stack

- HTML5
- CSS3 (CSS variables, Grid, Flexbox, media queries)
- Vanilla JavaScript (ES6+, `localStorage`)

## How to Run Locally

No installation or build step is needed. Just open `index.html` (or `staynest.html`) in any modern web browser.

## Adding Custom Listing Photos (Optional)

Create an `images/` folder next to the HTML file and name each photo after the listing's numeric ID (`1` through `10`), for example:

- `images/1.jpg` — Sunset Bay Villa
- `images/2.jpg` — Pine Ridge Cabin

Supported extensions are `.jpg`, `.jpeg`, `.png`, and `.webp`.

## Disclaimer

All listings, names, descriptions, and prices are fictional. Bookings are simulated locally in the browser and no real reservations or payments are processed.
