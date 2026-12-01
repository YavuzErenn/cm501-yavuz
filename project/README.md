# Stock Camper Van

**What it is:** A website for Stock Camper Van, a caravan maker in Bursa, so that people who dream of travelling by caravan can compare models and request a quote.

**Audience:** Couples and families in Türkiye planning a camping holiday, and van owners who want their own van converted.

**Pages:**

- `index.html` (Home): what we build, upcoming trade fairs, contact details
- `models.html` (Models): three kinds of motorhome and two towed caravans, with spec tables and an example floor plan
- `about.html` (About us): our story, our awards and the FAQ
- `contact.html` (Contact and quote): the quote form, address and opening hours

**The form:** a quote request: name, e-mail, phone, city, the van you own, the motorhome size you want, and a privacy checkbox.

**What changes:** the list of trade fairs (dates and cities) and later the model list.

**Real or fictional?** Real. Stock Camper Van is a real caravan maker in Bursa (https://www.stockcampervan.com/). The company gave permission to use its name, texts, facts and photos. The texts are translated from Turkish into English. The HTML, CSS and design are my own work, not a copy of the company's site.

**Live:** https://yavuzerenn.github.io/cm501-yavuz/project/

## HTML baseline (Session 4 · prerequisite for EPA 3)

Fill in **where** each feature is used (file and element or line). Must items (M) are required; pick optional items (O) that fit your content.

| # | Feature | Where (file · element / line) |
|:--:|------------------------------------------------------------|------------------------------|
| M1 | `lang`, `charset`, `viewport`, unique `title` ("Page · Site"), `meta description`, favicon | all pages · `<head>` (index.html l. 4–10); titles: Home / Models / About us / Contact and quote · Stock Camper Van |
| M2 | landmarks `header` `nav` `main` `footer`; skip link as first element | all pages · skip link first in `<body>` (index.html l. 14), `header` l. 16, `nav` l. 19, `main` l. 29, `footer` l. 85 |
| M3 | navigation as a list, identical on all pages, `aria-current="page"` | all pages · `nav` > `ul` (index.html l. 20–27); `aria-current` on each page's own link |
| M4 | one `h1` per page, no skipped heading levels | index.html · `h1` l. 31 → `h2` l. 38, 63 → `h3` l. 42–76; contact.html · `h1` → `h2` "Request a quote", "Opening hours of the workshop"; models.html · `h1` → `h2` Motorhomes / Towed caravans; about.html · `h1` → `h2` story, awards, FAQ → `h3` award names |
| M5 | images: `alt` (or `alt=""`), `width`/`height`, `loading="lazy"` below the fold; one `figure` + `figcaption` | index.html · `figure` + `figcaption` with the photo `img/motorhome-crafter.jpg`, descriptive `alt`, `width`/`height` 720×480, `loading="lazy"` (l. 56–59); models.html · two photo `figure`s and the floor plan `figure` with `img/vanto-13-floorplan.svg` (l. 75–88) |
| M6 | lists for lists; `article`/`section` with headings where they fit | index.html · two `section`s (l. 37, 62), each a `ul` of `article`s (l. 39–81); about.html · awards as a `ul` of `article`s (l. 40–53) |
| M7 | meaningful link texts; `<address>` with `tel:` / `mailto:` links | index.html · links "Compare our motorhome sizes", "See our caravan models"; `<address>` l. 86 with `tel:` l. 89, `mailto:` l. 90 |
| M8 | `<time datetime="…">` for at least one date or time | index.html · trade fair dates l. 69, 77; about.html · award year l. 44; contact.html · opening hours (l. 101–106) |
| M9 | one form: visible labels, right `type`, `autocomplete`, "(required)" + `required`, real `<button>`; `fieldset`/`legend` for groups | contact.html · quote form (l. 35–96): visible labels, `type="email"` / `tel`, `autocomplete` (name, email, tel, address-level2), "(required)" + `required`, hints with `aria-describedby`, `fieldset`/`legend` for the radio group (l. 57), privacy checkbox, `<button>` "Send quote request" |
| M10 | W3C validator 0 errors · axe 0 violations · keyboard: everything reachable, focus visible | all 4 pages · W3C validator 0 errors, Lighthouse accessibility (axe) 100; keyboard: see Tests |
| O1 | responsive image: `srcset` + `sizes` or `<picture>` | not planned |
| O2 | data table with `<caption>` and `<th scope>` | models.html · two tables with `<caption>`, `<th scope="col">` and `<th scope="row">` (l. 35, 95) |
| O3 | `<details>` / `<summary>` (e.g. FAQ) | about.html · FAQ with five `<details>` / `<summary>` (l. 58–77) |
| O4 | `<dl>` for name–value pairs (e.g. opening hours, facts) | contact.html · opening hours as `<dl>` with `<time>` (l. 101–106) |
| O5 | `<blockquote>` with source, `<abbr>` with the expansion written out once | not planned |
| O6 | icon-only link or button with `aria-label` and `aria-hidden="true"` on the icon | not planned yet: the company has an Instagram account, so an icon link could be added later |
| O7 | `<iframe>` with `title` (map, video), privacy considered | not planned |
| O8 | `lang` on a passage in another language (e.g. `<span lang="de">`) | index.html l. 34 · `<span lang="tr">` motto; about.html l. 64 · `<span lang="tr">ÖTV</span>` |

**Tests:** validator: 2026-11-17, 0 errors and 0 warnings on all 4 pages · axe (via Lighthouse 13.5 accessibility): 100 on all 4 pages, 0 violations · keyboard (2026-11-18, local files): skip link is the first Tab stop, every link, field and the button are reachable with Tab, focus is always visible, the radio group is one Tab stop and the options change with the arrow keys · screen reader: TODO

**AI use:** I worked step by step with an AI assistant: for every part I explained what I needed, the assistant wrote it (for example the quote form, the spec tables and the English translation of the real Stock Camper Van texts), and I checked whether the result was correct before I kept it. I chose the topic and can explain every line.

## Design (EPA 3)

Stock Camper Van is for couples and families who dream of travelling by caravan, so the site should feel warm, handmade and ready for the road. The colours are warm road-trip colours: burnt orange for buttons, forest green for links and the focus ring, and a warm off-white and sand background; every text colour has at least 4.5 : 1 contrast, and dark mode only changes the colour tokens. I use system fonts, so nothing has to download on slow mobile data, and fluid headings with `clamp()` and a line length of at most `65ch` keep the text readable. The home page is mobile first, with Grid for the page layout and Flexbox inside the header, cards and footer. It changes at 40rem (intro text and motto side by side) and 60rem (the cards next to the photo), because that is where the content has room. All colours, font sizes and spaces are tokens in `style.css` and documented in `styleguide.html`. The pages were tested at 320, 768, 1280 and 1920 px, at 400 % zoom and with phone emulation in Chrome DevTools, in light and dark mode (no horizontal scrolling); contrast was calculated with the WCAG formula and checked with axe, and both pages pass the W3C validator. AI use: I built the design step by step with an AI assistant: for every part I explained what I wanted (colours, fonts, dark mode, plain CSS, layout) and the assistant wrote the CSS and the style guide for it; right after each part I checked whether it was correct and learned what I did not know yet, so I can explain every line.

## Content source

All texts, facts, model specs and the three photos (`img/*.jpg`) come from https://www.stockcampervan.com/ (checked 2026-12-01), used with the company's permission and translated into English.

Still to confirm with the company:

- the trade fair dates on `index.html` (the dates there now are placeholders, marked "date to be confirmed")
- the length of each motorhome size (the site lists 267 to 407 cm, but not which size has which length)
- the sizes of the off-road model
- whether the workshop is open on Sundays
- more photos: the two caravans (Stock Camper 400 and 530) only have drawings on the company site
