# Cook

A cloud IDE and app builder built from scratch with **Next.js App Router**, **TypeScript**, **Tailwind CSS**, **Prisma**, **PostgreSQL**, and **Better Auth**. Inspired by Replit: write code in the browser, get help from an AI coding agent, preview the result live, and publish it to a shareable URL.

## Features

- **Cloud IDE workspace** — multi-file tree explorer, syntax-highlighted editor, and live preview panes
- **AI coding agent** — a streaming Anthropic Claude agent over Server-Sent Events, with Plan Mode and a multi-tool Build Mode that reads, edits, and writes files and validates the build
- **Live preview** — on-demand esbuild preview runtime with automatic stack detection and sandboxed iframe previews
- **Authentication** — Better Auth with email/password, Google, and GitHub OAuth 2.0, backed by Prisma and PostgreSQL
- **Multi-tenant data model** — Prisma schema covering workspaces, projects, artifacts, deployments, and agent conversations
- **Billing** — Stripe Checkout, Billing Portal, and idempotent webhooks enforcing Free / Pro tiers
- **Real-time terminal** — embedded command execution and prompt runner

## Tech Stack

- **Framework:** Next.js 16 (App Router, Server Actions, API Routes)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4, PostCSS
- **Database & ORM:** PostgreSQL, Prisma ORM
- **Authentication:** Better Auth
- **AI:** Anthropic Claude SDK
- **Preview runtime:** esbuild
- **Payments:** Stripe
- **Validation:** Zod

## Getting Started

### Prerequisites

- Node.js 18+
- A PostgreSQL database (local, or hosted e.g. Neon, Supabase)

### Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/kailash1354/Cook.git
   cd Cook
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   Create a `.env` file in the root directory with these variable **names** (values are yours alone):
   ```env
   DATABASE_URL="postgresql://user:password@localhost:5432/cook?schema=public"
   BETTER_AUTH_SECRET="your_secure_auth_secret"
   BETTER_AUTH_URL="http://localhost:3000"
   NEXT_PUBLIC_APP_URL="http://localhost:3000"
   GOOGLE_CLIENT_ID="your_google_client_id"
   GOOGLE_CLIENT_SECRET="your_google_client_secret"
   GITHUB_CLIENT_ID="your_github_client_id"
   GITHUB_CLIENT_SECRET="your_github_client_secret"
   ANTHROPIC_API_KEY="your_anthropic_api_key"
   STRIPE_SECRET_KEY="your_stripe_secret_key"
   STRIPE_PRO_PRODUCT_ID="your_stripe_pro_product_id"
   STRIPE_PRO_PRICE_ID="your_stripe_pro_price_id"
   ```

4. Run database migrations:
   ```bash
   npx prisma migrate dev
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
Cook/
├── app/            # Next.js App Router pages, API routes, and server actions
├── components/     # UI components (editor, terminal, preview, workspace)
├── lib/            # Auth, Prisma client, Anthropic agent, Stripe, preview runtime
├── prisma/         # Prisma schema and migrations
└── public/         # Static assets
```

## License

Distributed under the MIT License. See `LICENSE` for more information.
