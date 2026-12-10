# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project

A marketing website for a **domestic cleaning company in Birmingham, UK**.
Its job is to win local customers: explain the services, show the areas
covered, build trust, and make it easy to ask for a quote by phone, email
or WhatsApp.

The business details are not decided yet. Every unknown fact is a
placeholder in square brackets, such as `[Company Name]`, `[0121 000 0000]`
or `[£XX]`. **Never invent real-looking business facts**: names, phone
numbers, prices, reviews, insurance, DBS checks, awards or years in
business. Leave a placeholder and list it for the owner to fill in.

## Structure

```
index.html    # The whole site: one page with sections (see below)
styles.css    # All styling
script.js     # Mobile menu, footer year, quote form -> email
README.md     # Short project description
CLAUDE.md     # This file
```

Sections of `index.html`, in order, each with an `id` used by the nav:
header/nav, `#home` (hero), `#services`, `#why-us`, `#how-it-works`,
`#areas`, `#quote` (contact + quote form), footer.

## Development

- **No build step, no dependencies.** Open `index.html` in a browser, or
  run `python3 -m http.server` and visit http://localhost:8000.
- **No test suite.** Check changes by viewing the page at phone width
  (about 375px) and desktop width (about 1280px). Playwright and Chromium
  are pre-installed in the cloud environment for screenshots.
- **Hosting**: static, so GitHub Pages, Netlify or similar. Not set up yet.
- The quote form has no server: `script.js` turns it into a pre-filled
  email (`mailto:`). If a form service (e.g. Formspree, Netlify Forms) is
  chosen later, replace that and update this file.

## Conventions

- **Audience**: homeowners and tenants in Birmingham. Plain, friendly,
  trustworthy wording; short sentences; no jargon.
- **UK English and formats**: colour, organise, enquiry; £ prices;
  0121 phone numbers; UK postcodes (B13, B15...).
- **Mobile first.** Most visitors are on phones. Phone numbers are
  `tel:` links, and a call/quote button is always easy to reach.
- **Plain HTML, CSS and a little vanilla JavaScript.** No frameworks,
  build tools or npm unless the owner asks. The site must work with
  JavaScript turned off (except the form-to-email step).
- **Semantic, accessible HTML**: one `<h1>`, ordered headings, `alt` text
  on images, labels on every form field, visible focus styles, good
  colour contrast.
- **CSS**: design tokens (colours, fonts, spacing) are custom properties
  on `:root` in `styles.css`; change them there, not in individual rules.
  Two-space indentation, kebab-case class names (`.service-card`).
  Flexbox and Grid are both fine.
- **Local SEO**: keep the `<title>`, meta description and headings
  mentioning "cleaning" and "Birmingham"; keep the LocalBusiness JSON-LD
  in `<head>` in step with the visible contact details.
- **Images**: none yet. Add them under `images/`, compressed, with
  descriptive file names and `alt` text. Use only photos the owner has
  rights to.

## Git

- `main` is the default branch. Commit on the assigned working branch;
  don't push to `main` or open pull requests unless asked.
- Short, imperative commit messages (`Add pricing section`).
