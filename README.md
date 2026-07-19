# NobilAssur — Mobile insurance mini-app (case study)

> 📝 This is a **case study**, not a source repository. NobilAssur is proprietary
> software developed for **NOBILA Assurance Benin**, so the code is private. This
> write-up describes the architecture and my role.

---

## Overview

**NobilAssur** is a mobile-insurance **mini-app** (H5 / WebView) embedded inside
the **Celliis Wa** super-app. It lets users subscribe to insurance products, pay
through the super-app''s payment rails, and manage their contracts and claims —
all without leaving Celliis. A separate back-office and provider portal support
the operations side.

**My role:** full-stack design and development — architecture, database schema,
authentication, payment integration and deployment.

## Architecture

Three connected spaces:

- **Client space (WebView)** — product subscription, contracts and claims, served
  as an H5 mini-app inside Celliis Wa.
- **Admin back-office** — a role-based console (5 roles) for managing products,
  contracts, claims and users.
- **Provider portal** — a dedicated space for partner providers.

## Key technical work

- **Celliis autologin integration** — resolving identity from the super-app
  (MSISDN from the identifier field), handling cases where fields such as last
  name are never provided.
- **Payment integration** — Celliis JS SDK, merchant configuration, order
  constraints and TLS handling.
- **Data model** — Celliis identity fields consolidated into the users table,
  with helper logic to create/update users on the fly.
- **Operations** — Supabase Storage buckets, scheduled Vercel cron jobs for
  contract lifecycle, statistics generation.

## Tech stack

`Next.js (App Router)` · `TypeScript` · `Prisma` · `PostgreSQL / Supabase` ·
`NextAuth v5` · `Tailwind CSS` · `shadcn/ui` · `Vercel`

## Screenshots

<!-- Add mockups or blurred/anonymized screenshots here (no sensitive data) -->

---

_Case study by [Gilles Thibaut Hounkponou](https://github.com/Gilles-Thibaut) ·
[LinkedIn](https://www.linkedin.com/in/gilles-hounkponou-9593341a8)_
