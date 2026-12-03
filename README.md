# Replit Clone ⚡

A high-performance, feature-rich cloud IDE and coding environment built from scratch with **Next.js App Router**, **TypeScript**, **Tailwind CSS**, **Prisma**, **PostgreSQL**, and **Better Auth**. Designed to replicate core Replit capabilities including real-time code execution, secure file management, interactive terminal prompts, and AI-powered coding assistance.

---

## 🚀 Key Features

- **Interactive Cloud IDE Workspace**: Multi-file tree explorer, syntax-highlighted code editor, and live preview panes.
- **Secure Authentication & Session Management**: Powered by **Better Auth** and Prisma adapter with robust PostgreSQL persistence.
- **AI-Powered Code Assistant**: Integrated LLM code generation and terminal shell prompt shell for automated debugging and assistance.
- **Real-time Terminal & Shell**: Embedded command execution and prompt runner mirroring a live server environment.
- **Robust Database Schema**: PostgreSQL models for Users, Projects, Files, Sessions, and Cart/Orders management.

---

## 🛠️ Tech Stack

- **Framework**: Next.js 16 (App Router, Server Actions, API Routes)
- **Language**: TypeScript (Strict typing across client and server)
- **Styling**: Tailwind CSS v4 & PostCSS
- **Database & ORM**: PostgreSQL, Prisma ORM (`@prisma/client`, `@prisma/adapter-pg`)
- **Authentication**: Better Auth (`better-auth`, `@better-auth/prisma-adapter`)
- **AI & Integration**: Anthropic SDK (`@anthropic-ai/sdk`), Zod validation

---

## 📦 Getting Started

### Prerequisites

- Node.js 18+ installed
- PostgreSQL database instance (local or hosted e.g. Neon, Supabase)

### Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/kailash1354/replit-clone.git
   cd replit-clone
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root directory:
   ```env
   DATABASE_URL="postgresql://user:password@localhost:5432/replit_clone?schema=public"
   BETTER_AUTH_SECRET="your_secure_auth_secret"
   BETTER_AUTH_URL="http://localhost:3000"
   ANTHROPIC_API_KEY="your_anthropic_api_key"
   ```

4. **Run Database Migrations**:
   ```bash
   npx prisma migrate dev
   ```

5. **Start the Development Server**:
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser to view the workspace.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
