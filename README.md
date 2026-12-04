# Aviv Agiv — אביב עגיב

Elegant, minimal, bilingual (Hebrew / English) one-page site for Aviv Agiv,
strategic communications & crisis-management advisor.

Built as a fast, dependency-free static site — perfect SEO, works everywhere.

## Structure

```
index.html            Hebrew homepage (RTL) — primary / default
en.html               English homepage (LTR)
accessibility.html    Accessibility statement (Hebrew)
accessibility-en.html Accessibility statement (English)
css/style.css         All styles (shared)
js/main.js            Reveals, nav, mobile menu, contact form, accessibility widget (shared)
assets/hero/          Hero portrait (cut-out, transparent WebP)
assets/gallery/       Podcast section photo
assets/clients/       Client logos (colour originals; mono/ = the white versions shown)
assets/og-image.jpg   Link-preview image for WhatsApp / social (1200×630)
assets/favicon.svg    Favicon
robots.txt            Crawler directives
sitemap.xml           Sitemap with hreflang alternates
CONTENT-TODO.md       Copy that still needs the client's approval
```

Page order: Hero → About → Services → Clients → Podcast → Contact.

## Hosting

Served by GitHub Pages from `main` (https://nitzansky.github.io/aviv-agiv-2/).
Every push to `main` goes live within a minute or two.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Still open before launch

1. **Domain** — `https://avivagiv.co.il` (not registered yet) is used in the
   canonical, hreflang, Open Graph and structured-data tags of every page, and in
   `sitemap.xml` and `robots.txt`. Once the real domain is bought, replace it
   everywhere and set it as the custom domain in the repo's Pages settings.
   Link previews (`og-image.jpg`) only work once the domain is live.
2. **LinkedIn** — the footer LinkedIn link is still `#` in both pages.
3. **Accessibility coordinator** — fill in `[שם רכז/ת הנגישות]` /
   `[Accessibility coordinator name]` in the two statements (legally required).
4. **Podcast** — the Spotify link opens a show titled "קייס סטאדי…", while the
   site calls the podcast "אביב מתעורר". Confirm the right show with the client.
5. **Contact form** — sends through Formspree (`https://formspree.io/f/xwlbeoae`,
   the form's `action` in both pages), which forwards to the inbox set in the
   Formspree account. Send one test message to confirm delivery.

## Notes

- **Fonts**: Assistant (Hebrew + headings) and Inter, from Google Fonts.
  No other external dependencies.
- Fully responsive, RTL/LTR aware, keyboard-accessible, and respects
  `prefers-reduced-motion`.

## Accessibility (WCAG 2.2 AA)

- Skip-to-content link (visible on focus); `<main>` is a focus target.
- Semantic landmarks (`header`/`nav`/`main`/`footer`), logical heading order,
  and `lang` on the page plus on individual foreign-language snippets.
- All text meets AA contrast (≥4.5:1); UI borders/focus rings meet ≥3:1.
- Visible focus indicators everywhere; menus and the mobile launcher are
  operable by keyboard and close on `Esc` with focus returned to the trigger.
- Accessible contact form: associated labels, required indicators,
  inline error messages (icon + text, not colour alone), `aria-invalid`,
  and an `aria-live` status message on submit.
- Decorative motion/graphics are hidden from assistive tech and paused under
  `prefers-reduced-motion`.
- **Accessibility widget** on every page (person icon, bottom corner): text-size
  steps, high contrast, highlight links, text spacing, readable font, pause
  motion, large cursor, and reset. Choices persist in `localStorage` across
  pages. Linked from a dedicated **Accessibility Statement** page in both
  languages (referencing WCAG 2.2 AA and Israeli Standard IS 5568).
