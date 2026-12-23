# Shortify (Linkify URL Shortener)

Full-stack URL shortener built with **Next.js**, **MongoDB**, **NextAuth**, **Tailwind CSS**, and **ShadCN UI**.

**Live Demo:** [linkify-url-shortner.vercel.app](https://linkify-url-shortner.vercel.app)

---

## Overview

Shortify lets users generate short URLs mapped to custom slugs, store links persistently in MongoDB, and redirect seamlessly via dynamic Next.js App Router routes.

## Key Features

- **Custom Short Link Generation** — Create and persist shortened URLs via `app/api/generate/route.js`
- **Dynamic Redirects** — Resolve short slugs through `app/[shorturl]/page.js`
- **Authentication & Registration** — Integrated with NextAuth and dedicated `app/register` flow
- **Responsive UI** — Clean ShadCN / Radix UI components (alerts, cards, tooltips, inputs) styled with Tailwind CSS
- **Additional Pages** — About and Contact pages included

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router), React, Tailwind CSS, Radix / ShadCN UI, Lucide Icons |
| **Backend & APIs** | Next.js App Router API routes |
| **Database** | MongoDB (`mongodb` native driver) |
| **Auth** | NextAuth (`next-auth`) |

## Project Structure

```text
app/
├── [shorturl]/         # Dynamic redirect handler
├── about/              # About page
├── api/generate/       # Link generation API route
├── components/         # Shared Navbar component
├── contact/            # Contact page
├── register/           # User registration page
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

## Contributing

Issues and pull requests are welcome.
