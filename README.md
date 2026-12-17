# Florida Dental Clinic, Al Khan, Sharjah: unofficial website preview

A bilingual preview (English at `/`, Arabic at `/ar/`) for Florida Dental Clinic,
office 101, Al Khan Street, Sharjah. Made for the clinic to review. It is not the
clinic's official site and it is not indexed (`noindex, nofollow, nocache` on both
routes, and `robots.txt` disallows everything).

Built and checked on 17 December 2026.

## Facts and sources

| Fact on the page | Value used | Source |
| --- | --- | --- |
| Trading name (English) | Florida Dental Clinic | The clinic's own lit sign on Al Khan Street and its Google listing |
| Trading name (Arabic) | عيادة فلوريدا لطب الأسنان | The same sign |
| Address | Office 101, first floor, Faraj Al-Mubarak Saif Al Adhab Al Mansoori Building, Al Khan Street, Sharjah | Google listing address field, opened 17 Dec 2026 |
| Building alias | "Al Bayan building, Al Khan" | The listing's own note: «الموقع: Al Bayan building - Al khan». Shown as a note, not as the address |
| WhatsApp / mobile | +971 56 356 7432 | Google listing phone field; `wa.me/971563567432` opens a profile named **Florida Dental Clinic** |
| WhatsApp Business account | Yes: profile name "Florida Dental Clinic" | `https://wa.me/971563567432`, checked 17 Dec 2026 |
| Landline | 06 556 2966 | The clinic's own night sign on Al Khan Street, which carries the number under the Arabic name. Labelled as the landline and linked as `tel:`; it is not the WhatsApp number |
| Hours | Sat and Mon-Thu 10:00-21:00, Sun 10:00-19:00, Fri closed | Google listing hours panel, read 17 Dec 2026 (Thu, Fri, Sat, Sun and Mon read directly; Tue and Wed from the same panel's weekly range). The listing notes the business edited its hours three weeks earlier |
| Rating | 4.9 from 309 reviews | Google listing, 17 Dec 2026 |
| Treatments | Extraction, wisdom teeth, root canal treatment | The clinic publishes no treatment menu. These three are what its own reviewers name, from the listing's review topics: قلع السن 17 mentions, سن العقل 7, معالجة لب الأسنان 17 |
| Facebook | facebook.com/FloridaDentalClinic | Name search, 17 Dec 2026 |
| Web presence | A domain, `floridaclinics.ae`, that resolves to a WordPress "we're doing some work on the site" page: owned, not published. No website of its own. Presence is the Facebook page and the Google listing | Checked 17 Dec 2026: the domain serves the WordPress placeholder, and English and Arabic name searches return directories only (mideastclinics, 2GIS, hospitalexaminer, yandex, dentist-dubai, healthfinder) |

Google Maps place: https://www.google.com/maps/search/?api=1&query=Florida+Dental+Clinic+Al+Khan+Sharjah

### Still trading

Most recent review is two weeks old (BASSEM ALNADER, on the listing, read
17 Dec 2026) and the business edited its hours three weeks earlier, so the
listing is actively maintained. No closure notice found.

### Review quote

Wissam Matar, a year ago, on the clinic's Google listing, quoted as written in
Arabic. Chosen because it is typical: an ordinary wisdom-tooth extraction with
the two things the other reviews keep mentioning, a light hand and no
complications, rather than the most effusive review on the page (duaa dahmimesh's
five-star paragraph was passed over for that reason). The English route carries a
rendering labelled as a translation.

### Deliberately left out

- **Doctors.** The clinic publishes no roster. Reviews name Dr Adnan Khalid and
  Dr Afea, and the quote names Dr Adnan, but no roster is implied.
- **A treatment menu.** None is published; the three listed are attributed to
  reviewers and the page says so.
- **Prices, insurance, parking.** Not published anywhere verifiable.

## Layout and build

`build.py` writes both routes from one source: it takes the base path and the
output directory as arguments.

    python3 build.py "/florida-dental-clinic" ~/work/build-florida

Section order follows what the clinic actually publishes: the practical facts
(hours, address, both numbers, rating) come before the treatments, because the
hours panel and the closed Friday are the first thing the listing answers. Palette
is measured from the clinic's own photographs: navy wordmark on a white wall, mint
glass at the reception front, near-black sign field at night. Display type is sans
here, unlike the other previews, to read clinical rather than editorial.

Photographs in `photos/` are the clinic's own, from its public Google listing,
cropped and upscaled where the source was small. `ba/` holds the shared
before-and-after illustration set; the page says in both languages that those are
illustrations, not this clinic's patients.

Fonts are self-hosted in `fonts/`.
