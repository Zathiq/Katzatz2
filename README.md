# KATZATZ Solutions — Website

**Ideas Into Experiences.**

This is the production website for KATZATZ Solutions. It is built with Next.js (App Router), React, TypeScript, Tailwind CSS v4, Three.js through React Three Fiber and Drei, GSAP with ScrollTrigger, Framer Motion and Lenis.

## Quick start

Requirements: Node.js 20 or newer, and npm.

```bash
npm install
cp .env.example .env.local   # then fill in the values you have
npm run dev                  # http://localhost:3000
```

Production build:

```bash
npm run build
npm run start
```

Quality checks:

```bash
npx tsc --noEmit
npm run lint
```

## Deploying to Vercel

1. Push this folder to a Git repository (GitHub, GitLab or Bitbucket).
2. In Vercel, choose **Add New → Project** and import the repository. The framework is detected as Next.js and needs no build settings.
3. Under **Settings → Environment Variables**, add the variables listed below for Production (and Preview if you want).
4. Deploy, then add the `katzatz.com` domain under **Settings → Domains**.
5. Submit a test enquiry on the live `/contact` page and confirm the email arrives (see *Contact form* below).

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Recommended | Canonical URL for metadata, the sitemap, Open Graph and JSON-LD. Defaults to `https://katzatz.com`. |
| `RESEND_API_KEY` | For email | API key from [Resend](https://resend.com). |
| `CONTACT_FROM_EMAIL` | For email | A sender on a domain verified in Resend, for example `KATZATZ Website <website@katzatz.com>`. |
| `CONTACT_TO_EMAIL` | No | The inbox that receives enquiries. Defaults to `info@katzatz.com`. |
| `DATABASE_URL` | Optional | A PostgreSQL connection string. Every enquiry is also stored in `contact_submissions`, which is created automatically. |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY` | Optional | Cloudflare Turnstile spam protection. Set both or neither. |

## Contact form — current status

- The form validates input in the browser and again on the server, using the same Zod schema in `src/lib/contact-schema.ts`.
- `POST /api/contact` (`src/app/api/contact/route.ts`) applies these protections:
  - a same-origin check;
  - per-IP rate limiting (5 requests per 10 minutes);
  - a honeypot field;
  - a minimum fill time of 3 seconds;
  - optional Turnstile;
  - schema validation.
- An enquiry is accepted only if it was **actually delivered**: emailed through Resend, stored in Postgres, or both. The API answers:
  - `200` when the enquiry was delivered;
  - `503 not_configured` when no channel is set up;
  - `502` when delivery failed.
- The visitor sees a success message only on a `200`. Otherwise the form says the message was **not** sent and lists the phone number, email address and WhatsApp link instead.

**Tested:** validation errors, honeypot rejection, too-fast rejection, cross-origin rejection, and the honest "not configured" response.

**Not yet tested:** real delivery through Resend and storage in Postgres. No credentials were available while building. Once you add the keys, send one real enquiry before you rely on the form.

The rate limiter keeps its counts in memory, so each serverless instance counts on its own. For strict limits across instances, move it to a shared store such as Upstash Redis or Vercel KV.

## Content and CMS

All copy lives in typed TypeScript modules, so changing the text needs no component edits:

- `src/lib/site.ts`: company details, contact channels and navigation.
- `src/content/verticals.ts`: the four solution verticals, with their services, deliverables and concepts.
- `src/content/company.ts`: industries, process steps, strengths and startup values.
- `src/content/lab.ts`: Concept Lab entries, generated from the verticals.

**Sanity is not integrated yet.** The content modules match the document types a Sanity schema would hold (`vertical`, `service`, `concept`, `industry`, `processStep`). To migrate:

1. Create those schemas.
2. Import the current data.
3. Replace the imports with GROQ queries in the server components.

## Brand implementation notes

- **Colours:** `#FEC505`, `#1E2931`, `#FFFFFF`, `#F3F5F6` and `#64748B`. They are defined as Tailwind theme tokens in `src/app/globals.css`.
- **Fonts:** Plus Jakarta Sans for display and headings, Inter for body text. Both are self-hosted through `next/font`.
- **Logo:** used flat. It is never given 3D effects, glows or shadows, as the brand guidelines require. The reverse version is used on charcoal backgrounds.
- **3D centrepiece:** an abstract sculpture with a swarm of "pixel" cubes, inspired by the yellow pixel squares in the mark. It is not a 3D version of the logo.
- **Logo vectors (action needed):** `src/components/brand/Logo.tsx` holds an SVG traced from the supplied raster logo, and the original files are in `public/brand/`. Replace the traced paths with the official master vector artwork (SVG or AI) before launch, so the mark matches exactly.

## Honesty constraints (keep these)

KATZATZ is a new studio, and the site deliberately contains no client projects, logos, testimonials, case studies or statistics. Every visual in the Concept Lab and on the solution pages is labelled as a **Concept**, **Experiment** or **Demonstration**, and is built in code. Add real work only after it has been delivered and approved for publication.

## Project structure

```
src/
  app/                  Routes: home, about, solutions/[slug], concept-lab, industries,
                        approach, contact, privacy-policy, terms, 404, api/contact,
                        sitemap, robots, opengraph-image
  components/
    brand/              Logo (SVG)
    layout/             Header, full-screen Menu, Intro, Footer, Cursor
    providers/          Lenis smooth scroll, UI state
    three/              WebGL scene, formations, scroll store, lazy canvas
    home/               Scroll-driven homepage story
    sections/           Shared page sections
    solutions/          Service explorer, vertical panels
    visuals/            Code-built concept visuals
    lab/                Concept Lab grid and live experiment
    contact/            Contact form
  content/              Editable site content
  lib/                  Site config, schemas, hooks, server-only contact logic
```

## Performance and accessibility

- Three.js loads only on pages that use it, after hydration.
- The scene pauses when it is off-screen and lowers its resolution on slow devices.
- If WebGL is unavailable, a static poster is shown instead.
- `prefers-reduced-motion` turns off the intro, smooth scrolling, page transitions and scroll-driven motion.
- The site includes a skip link, focus-trapped menu dialog, labelled form fields with `aria-invalid` and `aria-describedby`, and keyboard support for every interactive component.
- The custom cursor appears only on devices with a fine pointer.

## Before launch

- [ ] Replace the traced logo with the master vector artwork.
- [ ] Add the Resend credentials and verify the sending domain, then send a test enquiry.
- [ ] Have the Privacy Policy and Terms reviewed by a lawyer. They are sensible drafts, not legal advice.
- [ ] Set `NEXT_PUBLIC_SITE_URL` and connect the domain.
- [ ] Optional: add Turnstile keys, a Postgres database and analytics. If you add analytics, update the Privacy Policy to match.
