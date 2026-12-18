# IBGA Website

The official website of the **International Business and Governance Academy (IBGA)**, a South African academy offering executive education, business and management training, governance programmes, and consulting services.

> Empowering Leaders, Strengthening Institutions.

## About the site

The site is a single, self-contained HTML page (`index.html`). It has no build step, no framework and no server. All styles, scripts, icons and the founder's photo are embedded in the file, so it can be hosted on any static host.

### Pages

The site uses hash-based navigation, so each page has its own link:

| Page | Link | Contents |
|---|---|---|
| Home | `#home` | Introduction, 3-year targets, the four pillars, speaker banner, IBGA's commitment |
| About Us | `#about` | Vision, mission, founder profile |
| Programmes | `#programmes` | Courses and durations for each pillar, consulting approach |
| Partnerships | `#partnerships` | Partnership models, national priorities, compliance and procurement credentials |
| Speaker | `#speaker` | Dr Zinhle P. Khumalo's profile, qualifications, research and speaking engagements |
| Contact & Enrol | `#contact` | Organisation and learner enquiry forms, contact details |

### Features

- Responsive layout for phones, tablets and desktops (collapsible menu below 1000px)
- Light and dark mode, following the visitor's device setting
- Enquiry forms that hand off to WhatsApp with the visitor's details pre-filled
- Floating WhatsApp chat button on every page
- Accessible markup: labelled form fields, keyboard focus states, reduced-motion support

## Brand

| Token | Colour | Use |
|---|---|---|
| Primary Navy | `#1B365D` | Header, footer, headings |
| Academy Gold | `#C5A059` | Buttons, highlights, logo roof |
| Charcoal | `#2B2B2B` | Body text |
| Tint | `#F5F6F8` | Alternating section backgrounds |

Fonts (Google Fonts): **Cinzel** for display headings and the wordmark, **Jost** for body text.

## Running locally

No installation is needed. Either open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

### GitHub Pages

1. Push `index.html` to the `main` branch.
2. Go to **Settings → Pages**, set the source to **Deploy from a branch**, and choose `main` / root.
3. Under **Custom domain**, enter the domain (e.g. `www.ibga.co.za`).
4. At the domain registrar, add:
   - a `CNAME` record for `www` pointing to `<username>.github.io`
   - `A` records for the bare domain pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
5. Once DNS has updated, tick **Enforce HTTPS**.

The site also deploys as-is to Cloudflare Pages, Netlify or Vercel (framework: *Other*, no build command, output directory: root).

## Editing content

All content lives in `index.html`. Each page is a `<section data-view="...">` block, marked with an HTML comment (`<!-- ABOUT -->`, `<!-- PROGRAMMES -->`, and so on). Edit the text directly between the tags.

To change the WhatsApp number, update it in three places: the `WA_NUMBER` value in the script at the bottom of the file, and the two `https://wa.me/...` links (the contact card button and the floating button). Use international format with digits only, e.g. `27839425255`.

## Contact forms

The forms do not submit to a server. When a visitor completes a form, the site checks the required fields and then opens WhatsApp with the enquiry pre-filled, addressed to IBGA's number. The visitor sends the message from their own WhatsApp.

To also receive enquiries by email, connect the forms to a form service such as Formspree or Web3Forms, or to a small backend. Never place API keys or email passwords in `index.html`: the file is public.

## To do

- [ ] Duration for Executive Leadership Development
- [ ] Domain-based email address (replace the current personal address)
- [ ] SETA / QCTO accreditation details, if applicable
- [ ] Delivery format, venues, intake dates and fees for programmes
- [ ] Additional team members and partner organisations

## Ownership

© 2026 International Business and Governance Academy. All rights reserved. Content, branding and images belong to IBGA and may not be reused without permission.