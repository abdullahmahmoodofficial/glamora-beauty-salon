# Glamora Beauty Salon

Website **#31 of the 100 Websites Challenge** — a complete, professional
website for a beauty salon in Lahore, Pakistan.

Built by **Abdullah Mahmood**.

## What it is

A six-page beauty salon website for **Glamora Beauty Salon**:

- **Home** (`index.html`) — hero with open-now badge, why Glamora,
  popular services preview, booking banner, testimonials
- **Services** (`services.html`) — nine services with fixed Rs. prices
  and a filter by category (All / Hair / Skin / Nails / Makeup):
  Haircut & Styling (Rs. 2,500), Hair Colour & Highlights
  (Rs. 8,000), Keratin Treatment (Rs. 12,000), Signature Facial
  (Rs. 5,000), HydraGlow Facial (Rs. 7,500), Full Body Waxing
  (Rs. 4,000), Manicure & Pedicure (Rs. 3,500), Bridal Makeup
  (Rs. 25,000), Party Makeup (Rs. 10,000)
- **Stylists** (`stylists.html`) — three senior stylists with
  specialties and a specialty filter: Ayesha Khan (Senior Stylist &
  Colour Expert, 10 yrs), Mahnoor Fatima (Skin & Facial Specialist,
  8 yrs), Sana Raza (Bridal Makeup Artist, 7 yrs). "Book with"
  links pre-select the stylist on the booking page
- **Booking** (`booking.html`) — three clear steps: pick service &
  stylist, see the price live, then submit. The service price,
  extras (Deep Conditioning Rs. 1,500, Head Massage Rs. 1,000,
  Nail Art Rs. 800) and total update live; a submitted booking
  gets a reference like `GL-XXXXXX` and a one-tap WhatsApp
  confirmation to the salon
- **About** (`about.html`) — the salon's story (founded 2018),
  three beauty packages: Glow Monthly (Rs. 9,000/month), Glamour
  Monthly (Rs. 15,000/month), Bridal Bliss (Rs. 45,000 one-time);
  testimonials (4.9★ from 850+ clients) and FAQs
- **Contact** (`contact.html`) — 1st Floor, Plaza 7, Main Boulevard,
  Johar Town, Lahore. Mon–Thu & Sat 10:00 AM – 9:00 PM, Fri
  10:00 AM – 1:00 PM & 3:00 – 9:00 PM, Sun 11:00 AM – 7:00 PM.
  Salon reception 0300 345 6789, hello@glamora.pk, Google Maps
  directions, and an inquiry form

## How to run locally

No build step and no backend. Any static server works:

```bash
# Option 1 — Python (from this folder)
python3 -m http.server 8000
# then open http://localhost:8000

# Option 2 — just open index.html in a browser
```

Google Fonts (Manrope + Playfair Display) load from
fonts.googleapis.com; the site falls back to system fonts offline.

## Project structure

```text
.
├── index.html            # Home
├── services.html         # Services + prices + category filter
├── stylists.html         # Stylists + specialty filter
├── booking.html          # Booking steps, live estimate, reference + WhatsApp
├── about.html            # Story, packages, testimonials, FAQs
├── contact.html          # Hours, location, inquiry form
├── assets/
│   ├── css/
│   │   └── style.css     # All styles (responsive, light + dark)
│   ├── js/
│   │   └── script.js     # Menu, filters, booking form + live estimate
│   │                     # + reference + WhatsApp, inquiry form, FAQ,
│   │                     # hours highlight, open/closed badge
│   └── img/
│       ├── img-01.jpg    # Hero — salon interior
│       ├── img-02.jpg    # Stylist blow-drying a client's hair
│       ├── img-03.jpg    # Facial treatment
│       ├── img-04.jpg    # Hair styling with curling iron
│       ├── img-05.jpg    # Manicure in progress
│       └── img-06.jpg    # Bridal makeup
├── README.md
└── .gitignore
```

## Notes

- Bookings are front-end only: the form validates the required fields
  and shows an on-page confirmation. There is no server or database.
- Prices, stylists, hours and contact details are the salon's own
  content from the finished website — please update them here if the
  salon changes them.
- The hero "Open Now" badge is time-aware: it reads the visitor's
  clock against the opening hours above.

## Challenge

This is website #31 in Abdullah Mahmood's **100 Websites Challenge**
— one professional business website at a time, following the
"Top 100 Business Website Ideas for Pakistan" list.
