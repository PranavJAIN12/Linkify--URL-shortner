# Shortify (Linkify URL Shortener)

URL shortener built with **Next.js**, **MongoDB**, **Tailwind CSS**, and **ShadCN UI**.

**Live Demo:** [linkify-url-shortner.vercel.app](https://linkify-url-shortner.vercel.app)

---

## Overview

Shortify lets users generate short URLs mapped to custom slugs, prevents duplicate slugs in MongoDB (`bitlinks.url`), and redirects via dynamic Next.js App Router routes.

## Key Features

- **Custom Short Link Generation** — Create and persist shortened URLs with duplicate-slug checks via `app/api/generate/route.js`
- **Dynamic Redirects** — Resolve short slugs through `app/[shorturl]/page.js`
- **Responsive UI** — Clean ShadCN / Radix UI components (alerts, cards, tooltips, inputs) styled with Tailwind CSS
- **Additional Pages** — About, Contact, and a UI-only Register form (`app/register/page.js`, not wired to a backend auth provider)

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router), React, Tailwind CSS, Radix / ShadCN UI, Lucide Icons |
| **Backend & APIs** | Next.js App Router API routes |
| **Database** | MongoDB (`mongodb` native driver) |

## Project Structure

```text
app/
├── [shorturl]/         # Dynamic redirect handler
├── about/              # About page
├── api/generate/       # Link generation API route (MongoDB)
├── components/         # Shared Navbar component
├── contact/            # Contact page
├── register/           # Registration form UI (placeholder)
└── shorten/            # URL shortening UI
components/ui/          # ShadCN / Radix UI primitives
lib/
├── mongodb.js          # MongoDB connection helper
└── utils.js            # Classname/UI helpers
```

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB database (local or Atlas)

### Installation

```bash
git clone https://github.com/PranavJAIN12/Linkify--URL-shortner.git
cd Linkify--URL-shortner
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
MONGODB_URI=
NEXT_PUBLIC_HOST=http://localhost:3000
```

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` — Start the development server (`next dev --turbopack`)
- `npm run build` — Build for production
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint

## Notes

`next-auth` is listed in `package.json` but is not currently wired into the application. Authentication is a planned enhancement if needed later.

## Contributing

Issues and pull requests are welcome.
