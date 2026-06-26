# ISC Mbujimayi — Plateforme Académique Digitale

Plateforme complète de gestion académique et e-learning pour l'Institut Supérieur de Commerce de Mbujimayi (DRC).

## Run & Operate

- **Frontend**: workflow `ISC Platform` → `VITE_CLERK_PUBLISHABLE_KEY=$CLERK_PUBLISHABLE_KEY PORT=25266 BASE_PATH=/ pnpm --filter @workspace/isc-platform run dev`
- **API**: workflow `artifacts/api-server: API Server` → port 8080
- `pnpm install` — installer toutes les dépendances
- `pnpm run typecheck` — vérification TypeScript complète
- `pnpm run build` — build toutes les packages
- `pnpm --filter @workspace/api-spec run codegen` — régénérer hooks et schemas depuis OpenAPI
- `pnpm --filter @workspace/db run push` — pousser le schéma DB (dev uniquement)
- `pnpm --filter @workspace/api-server run seed` — seeder les données initiales

## Required env/secrets

- `DATABASE_URL` — PostgreSQL (auto-provisionné par Replit)
- `CLERK_PUBLISHABLE_KEY` — Clerk auth (pk_test_...)
- `CLERK_SECRET_KEY` — Clerk auth (sk_test_...)
- `RESEND_API_KEY` — Emails (re_...)
- `VITE_CLERK_PUBLISHABLE_KEY` — injecté via commande workflow ($CLERK_PUBLISHABLE_KEY)
- `VITE_CLERK_PROXY_URL` — optionnel, proxy Clerk
- `PAYMENT_CALLBACK_SECRET` — optionnel, sécurité callbacks mobile money

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite + Wouter v3 (routing) + Tailwind CSS v4
- API: Express 5 + Clerk auth
- DB: PostgreSQL + Drizzle ORM
- Auth: Clerk (rôles stockés en DB, pas dans publicMetadata)
- Validation: Zod, drizzle-zod
- API codegen: Orval (OpenAPI → React Query hooks + Zod schemas)
- Build: esbuild (CJS bundle)
- i18n: i18next (FR/EN)
- PDF: pdfkit (certificats)
- Emails: Resend
- Paiements: Mobile Money (Orange, Airtel, MTN)

## Where things live

- `lib/api-spec/openapi.yaml` — source de vérité API
- `lib/db/src/schema/` — schémas Drizzle ORM
- `lib/api-client-react/src/generated/` — hooks React Query générés
- `lib/api-zod/src/generated/` — schemas Zod générés
- `artifacts/api-server/src/routes/` — routes Express
- `artifacts/api-server/src/middlewares/auth.ts` — middleware Clerk + rôles
- `artifacts/isc-platform/src/` — frontend React
- `artifacts/isc-platform/src/App.tsx` — routes Wouter
- `artifacts/isc-platform/src/pages/` — toutes les pages par rôle
- `CONTEXT.md` — contexte métier détaillé
- `SPECS.md` — spécifications modules

## Architecture decisions

- **Wouter v3** à la place de react-router-dom (bundle 1.5kB vs 50kB — réseau DRC)
- **Rôles en DB** (`users.role`) pas dans Clerk `publicMetadata` — permet JOINs SQL et changements atomiques
- **Mobile Money DRC** : opérateurs MTN, Airtel, Orange ; types INSCRIPTION | MINERVAL | EXAM_FEES
- **Callback paiement** sécurisé via `PAYMENT_CALLBACK_SECRET` + header `x-callback-secret`
- **VITE_CLERK_PUBLISHABLE_KEY** doit être passé en préfixe de commande workflow (pas comme secret direct)

## Product

Rôles utilisateurs : VISITOR, STUDENT, TEACHER, ACADEMIC_SERVICE, FINANCIAL_SERVICE, ADMIN, DIRECTOR.
Modules : e-learning (cours/modules/chapitres), inscriptions, paiements mobile money, certificats PDF, forum, chatbot FAQ, analytics par rôle.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- `VITE_CLERK_PUBLISHABLE_KEY` doit être injecté dans la commande workflow avec `VITE_CLERK_PUBLISHABLE_KEY=$CLERK_PUBLISHABLE_KEY`
- Le workflow API utilise le port 8080 (déjà géré par l'artifact toml)
- Après `pnpm --filter @workspace/api-spec run codegen`, toujours relancer `pnpm run typecheck:libs`
- Les schémas de body OpenAPI doivent être nommés par entité (ex: `CourseInput`), pas par opération (ex: `CreateCourseBody`) pour éviter TS2308

## Pointers

- `CONTEXT.md` — contexte complet du projet ISC Mbujimayi
- `SPECS.md` — spécifications détaillées par module
- Voir le skill `pnpm-workspace` pour la structure monorepo
