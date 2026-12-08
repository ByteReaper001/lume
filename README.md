# LUME

**Photography, collected.** LUME is a curated online marketplace for independent photographers, built with Next.js and deployed on Vercel.

🔗 **Live demo:** [lumeplace.vercel.app](https://lumeplace.vercel.app)

---

## Overview

LUME gives independent photographers a place to present their work as a curated collection, and gives buyers a simple way to discover photographs by category, mood, or budget. Each piece is shown with its title, photographer, description, and price in Indian Rupees, so the work is presented as art rather than as generic stock.

An AI curator helps visitors find the right piece by describing the room, mood, color, or gift they have in mind.

## Features

- **Curated storefront:** Homepage with featured works, category browsing, and photographer introductions
- **Explore catalog:** Browse all works and filter by category
- **Product pages:** Detail view with description, photographer, and price
- **Photographer portfolios:** A dedicated page for each artist
- **Collection:** Add works, adjust quantities, remove items, and view a subtotal. Saved in the browser between visits
- **LUME AI curator:** Ask for recommendations by mood, subject, room, or budget. Answers are drawn only from the catalog
- **Responsive design:** Layouts adapt from mobile to desktop
- **Usage analytics:** Page-view tracking through Vercel Analytics in production

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI | React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui components |
| Icons | Lucide React |
| AI | Google AI Studio (Gemini 3.8 flash) with Vercel AI Gateway fallback |
| Hosting | Vercel (Functions, Edge Network, Environment Variables, Analytics) |

## Architecture

```
Browser
  │
  ├── Pages (Next.js App Router) ── rendered and cached on Vercel's Edge Network
  │       ├── Product and catalog data  (lib/data.ts)
  │       └── Collection state          (React context + browser cookie)
  │
  └── POST /api/lume-ai ── Vercel Function
          ├── Builds prompt from the catalog
          └── Calls LLM provider ( Vercel AI Gateway)
```


## Project Structure

```
app/
├── api/lume-ai/route.ts        # AI curator endpoint
├── cart/page.tsx               # Collection and summary
├── explore/page.tsx            # Catalog with category filters
├── login/page.tsx              # Account page
├── photographers/[id]/page.tsx # Artist portfolios
├── product/[id]/page.tsx       # Product detail
├── layout.tsx                  # Root layout and providers
├── page.tsx                    # Homepage
└── globals.css
components/
├── collect-button.tsx
└── ui/button.tsx
lib/
├── cart-context.tsx            # Cart state and persistence
├── data.ts                     # Products, categories, currency format
└── utils.ts
public/                         # Icons and placeholder assets
```

## Getting Started

### Prerequisites

- Node.js 20 or later
- pnpm

### Installation

```bash
git clone https://github.com/<your-username>/lume.git
cd lume
pnpm install
```

### Environment Variables

Create a `.env.local` file in the project root. Provide one of the following keys to enable the AI curator:

```bash
# Option 1: Groq
LumeAI_KEY=your_groq_api_key

# Option 2: Vercel AI Gateway (used if no Groq key is set)
AI_GATEWAY_API_KEY=your_gateway_key
```

The site runs without these keys, but the AI curator will return a "not configured" message.

### Run Locally

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

### Build

```bash
pnpm build
pnpm start
```

## Deployment

LUME is deployed on Vercel:

1. Import the repository in the Vercel dashboard.
2. Add the AI key under **Project Settings → Environment Variables**.
3. Every push to the main branch triggers a production deployment, and each pull request receives a preview URL.

## Roadmap

- [ ] Connect checkout to a payment gateway (Razorpay or Stripe)
- [ ] Implement authentication with magic-link sign-in
- [ ] Move product data to a database such as Vercel Postgres
- [ ] Store original image files in object storage
- [ ] Sync collection to user accounts across devices
- [ ] Add photographer onboarding and upload tools

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

Built by [Chaitanya Kherdikar](https://github.com/<your-username>).
