# sabrina-oktavelia-portfolio

A premium, production-ready personal portfolio website for **Sabrina Oktavelia Tanumiharja** — L&D Specialist, Certified Trainer, Career Coach, and Podcast Host based in Jakarta, Indonesia.

Built with **Next.js 14 (App Router)** + **Tailwind CSS** + **TypeScript**.

---

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

---

## Before You Run — Add Your Photo

Place your profile photo at:

```
public/profile.jpg
```

The Hero section references this file. If the file is missing, the circular photo frame will appear as a broken image. Any standard headshot (JPG or PNG) works — rename it to `profile.jpg` and drop it into the `public/` folder.

---

## Project Structure

```
sabrina-oktavelia-portfolio/
├── public/
│   └── profile.jpg          ← Add your photo here
├── src/
│   ├── app/
│   │   ├── globals.css      ← Global styles, animations, custom CSS
│   │   ├── layout.tsx       ← Root layout + metadata
│   │   └── page.tsx         ← Main page (assembles all sections)
│   └── components/
│       ├── Navbar.tsx        ← Sticky nav, scroll-aware active state
│       ├── Hero.tsx          ← Full-screen hero with photo + stats
│       ├── About.tsx         ← Bio + C.A.R.E. values
│       ├── FeaturedWork.tsx  ← Podcast, L&D programme, community course
│       ├── Experience.tsx    ← Timeline + education + certifications
│       ├── Skills.tsx        ← Skill groups + languages
│       └── Contact.tsx       ← Contact info + mailto form
├── next.config.mjs
├── tailwind.config.ts
├── postcss.config.js
├── tsconfig.json
└── package.json
```

---

## Sections

| Section | ID | Description |
|---|---|---|
| Hero | `#hero` | Tagline, photo, key stats, CTAs |
| About | `#about` | Bio, C.A.R.E. values, links |
| Featured Work | `#work` | Podcast series, L&D programme, asahasa community course |
| Experience | `#experience` | Career timeline, education, certifications |
| Skills | `#skills` | L&D Design, Facilitation, Leadership, Tools |
| Contact | `#contact` | Contact cards + message form |

---

## Customisation

- **Colours** — The warm bronze/amber palette is defined in `tailwind.config.ts` under `colors.bronze`. Tweak hex values there to retheme globally.
- **Content** — Each component is self-contained. Edit text directly inside the data arrays at the top of each `.tsx` file.
- **Podcast playlist** — In `FeaturedWork.tsx`, update `PODCAST_VIDEO_ID` and `PODCAST_LIST_ID` if your playlist changes.
- **Fonts** — Currently loading Inter from Google Fonts via `globals.css`. Swap the `@import` URL to change the typeface.

---

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS 3
- **Language:** TypeScript
- **Animations:** CSS keyframes + Intersection Observer (no external animation library)
- **Images:** Next.js `<Image>` with remote pattern for YouTube thumbnails
