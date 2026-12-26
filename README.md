# otgs.fun: Oxford The Global School, Nanded

A rebuilt website for Oxford The Global School (CBSE Affiliation No. 1130737), made with [Astro](https://astro.build).
It is a fast, static site with no server or database, and it can be hosted anywhere (Firebase Hosting config included).

**Live:** [otgs.fun](https://otgs.fun) · Official school website: [oxfordtheglobalschool.com](https://oxfordtheglobalschool.com)

## Run it

```bash
npm install
npm run dev       # local dev server with hot reload, http://localhost:4321
npm run build     # production build into dist/
npm run preview   # serve the built site
npm run check     # type-check the project
```

Requires Node 22.22 or newer.

## Where things live

| What | Where |
| --- | --- |
| School details, phone numbers, nav, board results, toppers, testimonials | `src/data/site.ts` |
| Leadership names, photos and messages | `src/data/leaders.ts` |
| Stages, talking points, Prep Zone exams, core values | `src/data/academics.ts` |
| Activities, houses (and their colours), "We Love", summer camp | `src/data/life.ts` |
| Admission steps, documents, placement table, FAQs | `src/data/admissions.ts` |
| Upcoming events (from the Academic Calendar) | `src/data/events.ts` |
| Mandatory disclosure PDFs | `src/data/disclosures.ts` (links to the official site) |
| Gallery albums and photo captions | `src/data/gallery.ts` |
| Pages | `src/pages/` |
| Design tokens (colours, type, buttons) | `src/styles/global.css` |
| Photos | `src/assets/` (Astro converts them to AVIF/WebP at build time) |

### Common updates

- **New academic year:** change `admissionsYear` in `src/data/site.ts`, and in `src/data/events.ts` replace the dates
  and update `academicCalendarYear` and the calendar PDF link. Past events hide themselves automatically (by the
  visitor's date, so the site doesn't need redeploying), and the section disappears once every listed event has passed.
- **New results:** add a row to `boardResults` and replace `toppers` in `src/data/site.ts`.
- **Gallery photos:** drop numbered photos (`22.jpg`, `23.jpg`, …; JPEG, PNG or WebP) into an album folder under
  `src/assets/gallery/`. To add a new album, create the folder and add an entry to `albums` in `src/data/gallery.ts`
  (the build stops with a message naming any folder that has no entry).
- **Everyday moments:** the first eight photos in `src/assets/gallery/moments/` (recent photos from the school's
  Instagram) appear on the homepage as "Real days, real smiles", and the first, ninth, fourth and third make up the
  "A day at OTGS" collage on the Life page. Give each one a caption in `captions` in `src/data/gallery.ts`.

## How enquiries work

The enquiry and school-tour forms have no backend. Submitting opens WhatsApp (to +91 93224 13340) or the visitor's
email app (to oxfordtgsnnd@gmail.com) with the details pre-filled, so every enquiry reaches the school directly and
nothing is stored by the website.

## Deploying

The site is on Firebase Hosting. Every push to `main` is built, checked and deployed to
[otgs.fun](https://otgs.fun) by `.github/workflows/deploy.yml`.

`firebase.json` sets clean URLs, caching headers, and 301 redirects from the old WordPress URLs such as
`/about-otgs/` and `/chairmans-message/`. To deploy by hand with the Firebase CLI:

```bash
npm run build
firebase hosting:channel:deploy preview --project piyushbodaa-sites-26   # preview, for 7 days
firebase deploy --only hosting --project piyushbodaa-sites-26            # production
```

Any static host (Netlify, Cloudflare Pages, GitHub Pages) also works: upload `dist/` after `npm run build`.

## License

The source code is released under the [MIT License](LICENSE). The school's name, crest, photographs and written
content are **not** covered by it; see [NOTICE.md](NOTICE.md).

## Optional analytics

Google Analytics loads only on the canonical HTTPS production hostname after an explicit
**Allow analytics** choice. The **Analytics settings** control allows declining or withdrawing.
Browser Do Not Track and Global Privacy Control signals keep analytics off. No page or
consent ping is sent before opt-in. Only fixed public page labels and basic device information
are measured; URL queries/fragments, referrers and anything typed into forms are excluded.
Advertising features are disabled in the integration.
See [ANALYTICS.md](ANALYTICS.md) for the release verification requirements.
