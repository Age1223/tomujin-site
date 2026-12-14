# Томүжин Алтернатив сургууль — website

The website for Tomujin Alternative School, built with the Tomujin design system. It's one static page with no build step, so any static host (Vercel, Netlify, GitHub Pages) can serve it as-is.

## What's public

Нүүр, Бидний тухай, Элсэлт and Бидний үр дүн are public. Хөтөлбөр is still in `index.html`, but it can't be opened: its address shows the homepage, and the menus and footer leave it out. To publish it:

1. In the script at the bottom of `index.html`, add `"program"` to `PUBLISHED` (near the top of the script): `var PUBLISHED = ["home", "about", "program", "admissions", "outcomes"];`
2. Optionally show the homepage's "Хөтөлбөртэй танилцах" button (remove `hidden data-later` from its `btn-row` in the hero).

Other things hidden for now carry `hidden data-later`; remove it to show them again. They include the "Өргөдлөө илгээгээрэй" buttons in the header and on the homepage, the homepage intro, "Алсын хараа", the graduate placeholder cards on Бидний үр дүн and the footer's join.tomujin.edu.mn link. Sections hidden this way are left out of the menus automatically.

### Previewing the unpublished pages

The Claude artifact preview is built from `index.html` by `tools/make-preview.py`. It is the same site with every page allowed to open (Хөтөлбөр included), plus a small bar in the bottom-left corner, which exists only in the preview, for switching between all five pages. `index.html` itself is what Vercel serves.

## Pages

The site has five pages. Each page has its own address, and each section can be linked directly:

| Page | Address | Example section link |
|---|---|---|
| Нүүр | `#home` | `#home-numbers` |
| Бидний тухай | `#about` | `#about-history` |
| Хөтөлбөр | `#program` | `#program-house` |
| Элсэлт | `#admissions` | `#admissions-faq` |
| Бидний үр дүн | `#outcomes` | `#outcomes-careers` |

## Files

```
index.html          the whole site: page text, styles and script
assets/
  logo-lockup.png   Tomujin logo (header, footer)
  logo-icon.jpg     browser tab icon
  photos/           school photos: 3:2 WebP, each in two sizes (-800 and -1200)
  alumni/           graduate photos for the homepage stories (from join.tomujin.edu.mn)
  press/            preview images for the "Хэвлэл дээрх нийтлэлүүд" links (WebP)
  tangrams/         tangram figures from the Tomujin design system
  unis/             university logos (WebP)
  ventures/         logos of graduates' businesses (Бидний үр дүн page)
  tominc/           TOM/INC 2026 Impact Report: a web-sized PDF, its pages as images for the in-page reader (pages/),
                    the cover and the winning projects' pictures
vercel.json         lets browsers keep the images for a day, so repeat visits load fast
```

## Editing

- **Page text:** find the page in `index.html` by its marker, e.g. `<!-- 4. ЭЛСЭЛТ / ADMISSIONS -->`, and edit the words between the tags.
- **Lists:** these live in the script at the bottom of `index.html`:
  - `SITEMAP`: the menu, its dropdowns and the footer
  - `UNIS`: university logos, in prestige order
  - `FIT`: the "Хэрвээ чи:" checklist
  - `FAQ`: questions and answers
- **13-year timeline (Хөтөлбөр page):** one column per grade, Бэлтгэл (K) to 12-р анги.
  - Each programme bar is an `<li data-from="9" data-to="11">` with a link to its section further down the page. Change `data-from` / `data-to` to move a bar (use `K` for Бэлтгэл), and update its grade text to match.
  - The three stages (Бага, Дунд, Ахлах) have a photo slot and a placeholder paragraph each.
- **Photos:** each photo sits in a `<div class="photo-slot">`.
  - To fill an empty dashed "Зураг удахгүй нэмэгдэнэ" box, replace its contents with `<img src="assets/photos/…" alt="…">`. A plain JPEG works; the site's own photos are WebP in two sizes (the browser picks the smaller one on small or ordinary screens) with a tiny blurred preview in `style`, which shows until the photo arrives.
  - Put several `<img>` in one box and it becomes a small gallery, with arrows in the corner and swiping on phones.
  - Photo boxes are 3:2 (the shape of most camera photos). Photos about 1200×800 pixels look sharp; anything much larger only slows the page down.

## Tracking (Google Analytics, Meta Pixel, Google Tag Manager)

The IDs go in `window.TRACKING` near the top of `index.html` (in `<head>`). Paste an ID between the quotes to switch that tool on; leave it empty to keep it off.

| Tool | Where to find the ID | Looks like |
|---|---|---|
| Google Analytics 4 (`ga4`) | analytics.google.com → Admin → Data streams → your web stream → Measurement ID | `G-ABC123XYZ` |
| Meta Pixel (`metaPixel`) | business.facebook.com → Events Manager → Data sources → your pixel | `123456789012345` |
| Google Tag Manager (`gtm`) | tagmanager.google.com → your container | `GTM-ABCD123` |

What the site reports:
- **Page views:** one each time a page is opened, named like `/about`, `/outcomes`, `/admissions` (the homepage is `/`).
- **Waitlist sign-ups:** `generate_lead` in Google Analytics and `Lead` in Meta, sent after a sign-up is saved to the Leads sheet. No phone numbers or school names are sent.
- **Google Tag Manager** gets the same two as `page_view` and `waitlist_signup` events in its data layer. Use it for any other tool (TikTok Pixel, Hotjar, LinkedIn…) without changing the site's code.

The Claude preview doesn't include this part, so looking at the preview is never counted. Tracking also only switches on at tomujin.edu.mn, so opening the site from your own computer or a Vercel test link isn't counted either.

## Lead form

The "Дэлгэрэнгүй мэдээлэл авах" form sits in the homepage hero. Once you scroll past it, a button in the bottom-right corner opens it, and it settles into the "Чамд тохирох сургууль байна уу?" section when you scroll there. It is one form moving between these places, so anything typed stays. Each answer goes to the **Tomujin website leads** Apps Script (a standalone project in the school's Google account; its code is `tools/lead-form.gs`). The script adds a row to the **Leads** tab of "TAS | Admissions Data 2026-2027":

| Leads column | What goes in |
|---|---|
| Холбогдсон огноо | the date the lead arrived |
| Сонирхсон анги | the grade number from the form |
| Одоогийн сургууль | the school from the form |
| Хаагуур холбогдсон | Website |
| Утасны дугаар | the phone number |
| Имэйл хаяг | the email address (from the hero form; the column is optional, add it to the sheet to collect emails) |

It finds the columns by their header names, so moving columns around is fine, but renaming one of those headers breaks it. It fills the first row where those columns are empty and adds rows when the sheet runs out.

The form sends to the web app address in its `action` attribute in `index.html`. If you change the script, publish it with **Deploy → Manage deployments → Edit → New version** so that address stays the same.

## Events and talk pages

Two separate pages, each its own file (not part of `index.html`):

| Page | Address | File |
|---|---|---|
| Эвентүүд (in the main menu) | `/events` | `events/index.html` |
| Цасанжингийн яриа (not in any menu, link only) | `/tsasanjin-talk` | `tsasanjin-talk/index.html` |
| Гандигийн яриа (not in any menu, link only) | `/gandi-talk` | `gandi-talk/index.html` |
| Мөнхжингийн яриа (not in any menu, link only) | `/munkhjin-talk` | `munkhjin-talk/index.html` |
| Анунгоогийн яриа (not in any menu, link only) | `/anungoo-talk` | `anungoo-talk/index.html` |

- **Events list:** `events/data.js`, one entry per event. `/events` puts the nearest upcoming one in the hero; finished events move to "Өнгөрсөн" by themselves. The filter buttons come from `EVENT_TYPES`.
- **Talk page:** the recording goes in `data-youtube` on the video box, and the article goes in `<article class="article">`. Instructions are in comments in the file. To make another talk page, copy the `tsasanjin-talk` folder and change `THIS_EVENT`.
- **Tomujin is Talking on the home page:** give a talk in `events/data.js` a `photo` (square speaker photo) and a `teaser` (one sentence). It then gets a card in the "Төгсөгчидтэйгээ хийсэн ярилцлага" section after the alumni quotes: "Удахгүй" while it's upcoming, "Ярилцлагыг унших" once it's over and has a `page`. The newest finished one also shows in a pop-up on the home page, once per visitor, 5 seconds after they arrive. A new interview shows to everyone again, even people who closed the last one.
- **Sign-ups:** every form on these pages (event registration, the pop-up, the bottom section) sends name, phone, email, school, grade and which event it was for to the Apps Script in `tools/events-signups.gs`. Its web app URL goes in `SIGNUP_URL` at the top of `events/events.js`. Until then, test copies only pretend to send.
- The shared files (`events/events.css`, `events.js`, `data.js`) live outside `assets/` so browsers don't cache old event lists for a day.
- Tracking reports `generate_lead` / `Lead` with the event's id (never personal details).

## Fonts

- **Raleway** (text) and **Google Sans** (numbers) load from Google Fonts.
- **Gotham** is used for numbers only on computers that already have it installed. No Gotham files are included, because putting Gotham on a website needs a separate web license from Hoefler&Co. Everyone else sees Google Sans.

## Credits

The university logos come from Wikipedia and Wikimedia Commons. They are trademarks of their universities, and some are hosted on Wikipedia under fair use. Confirm the school is comfortable using them before a public launch.
