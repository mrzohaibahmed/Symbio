# Symbio Advisory — Marketing Website

The public website for **Symbio Advisory**, built with **Next.js 15 (App Router)**, **React 19**, **TypeScript** and **Tailwind CSS 4**. It covers services, industries, case studies, careers and contact pages, and its lead-capture forms send emails from the server.

## ✨ Features

- **Marketing pages:** home, about, services (with dynamic `/services/[slug]` detail pages), industries, case studies, privacy and terms
- **Careers portal:** job listings and dynamic `/careers/[slug]` job pages, with an application form that supports file uploads
- **Lead capture:** contact, consultation and newsletter forms, validated on both client and server with **Zod** + **React Hook Form**
- **Transactional email:** API routes (`/api/contact`, `/api/careers/apply`, `/api/newsletter`) send admin notifications and confirmation emails through **Nodemailer**, with HTML templates
- **Spam protection:** honeypot fields on public forms
- **Motion & UX:** reusable **Framer Motion** animation primitives (fade, slide, stagger, magnetic buttons, page transitions) that respect `prefers-reduced-motion`
- **Theming & accessibility:** dark/light mode via `next-themes`, plus accessible **Radix UI** primitives (dialog, accordion)
- **SEO:** central metadata helpers, loading states and custom 404 pages for each route group

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui-style components, `class-variance-authority`, `tailwind-merge` |
| Forms & validation | React Hook Form, Zod |
| Animation | Framer Motion |
| Email | Nodemailer (SMTP, or a JSON transport in local dev) |
| UI primitives | Radix UI, Lucide and React Icons, Sonner toasts |

## 📁 Project Structure

```
app/
  (marketing)/      # Public pages: about, services, careers, case-studies, contact, ...
  api/              # Route handlers: contact, careers/apply, newsletter
components/         # animations, cards, forms, sections, layout, ui
data/ constants/    # Content and site configuration (services, team, jobs, offices, FAQ)
emails/             # HTML email templates
lib/                # mailer, SEO helpers, fonts, uploads
repositories/       # Data-access layer for contacts, applications, newsletter
validation/         # Zod schemas
```

Page content lives in `data/` and `constants/`, so copy can be edited without touching components. Form persistence sits behind a small **repository layer**, so the storage backend can be swapped without changing the API routes.

## 🚀 Getting Started

```bash
npm install
cp .env.local.example .env.local   # fill in SMTP values (optional for local dev)
npm run dev                        # http://localhost:3000
```

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | Canonical site URL used for SEO metadata |
| `NEXT_PUBLIC_API_URL` | Backend URL that `/api/health` is proxied to |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Outgoing mail; if unset, emails are logged locally |
| `ADMIN_EMAIL` | Address that receives form submissions |

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Lint with ESLint |
