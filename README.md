# hexaimmo

HexaImmo est un agent IA pour les agences immobilières. Il répond aux prospects en quelques secondes, 24 h/24, sur WhatsApp et sur le site de l'agence, à partir des fiches des biens ; il les qualifie (revenus, situation, garant) et réserve les visites directement dans l'agenda Google de l'agent. L'agent peut reprendre la main sur une conversation à tout moment.

## Stack

| Couche | Technologie |
| --- | --- |
| Langage | TypeScript (partout) |
| Monorepo | Turborepo + pnpm |
| Web | Next.js, Tailwind CSS, shadcn/ui, TanStack Table, React Hook Form + Zod |
| Mobile agent | Application web installable (PWA) |
| Widget de chat | Script autonome (une ligne à coller sur le site de l'agence) |
| API | NestJS |
| Base de données | PostgreSQL + Prisma + pgvector (recherche dans les fiches) |
| Tâches de fond | Redis + BullMQ |
| Fichiers | Stockage compatible S3 (MinIO en local) |
| IA | LLM via `packages/ai` (OpenAI GPT-4o-mini ou Mistral) |
| WhatsApp | WhatsApp Business Cloud API ou WATI (via `packages/messaging`) |
| Agenda | Google Calendar API |
| Tests | Vitest (logique), Playwright (écrans) |
| CI/CD | GitHub Actions |
| Erreurs | Sentry |

## Organisation du code

```
hexaimmo/
├── apps/
│   ├── im-web/                 # Next.js : écrans agent et patron, PWA mobile
│   ├── im-widget/              # widget de chat à intégrer sur les sites des agences
│   └── im-api/                 # NestJS : un module par fonction
│       └── src/modules/
│           ├── auth/           # connexion, sessions
│           ├── agencies/       # agences, agents, rôles, secteurs
│           ├── properties/     # biens, photos, import CSV
│           ├── knowledge/      # index RAG des biens (pgvector)
│           ├── assistant/      # moteur de réponse IA, tâches « je demande à l'agent »
│           ├── channels/       # WhatsApp, widget (Instagram plus tard)
│           ├── prospects/      # qualification, score A/B/C, reprise en main
│           ├── visits/         # Google Agenda, créneaux, réservations, rappels
│           └── dashboard/      # compteurs du patron
├── packages/
│   ├── database/               # schéma Prisma, migrations, données de test
│   ├── shared/                 # types et schémas Zod partagés
│   ├── ui/                     # composants partagés (shadcn/ui)
│   ├── files/  ai/  messaging/  jobs/   # paquets communs 3LM
├── docker-compose.yml
├── .env.example
└── .github/workflows/          # CI
```

Chaque module NestJS a la même forme. Exemple avec le module `visits` :

```
visits/
├── visits.module.ts            # assemble le module
├── visits.controller.ts        # routes HTTP
├── visits.service.ts           # logique métier
├── google-calendar.client.ts   # appels à l'API Google Agenda
├── dto/                        # données entrantes (validées avec Zod)
└── visits.service.spec.ts      # tests
```

## Architecture

**Principe :** un monolithe modulaire. Une seule API (NestJS) découpée en modules ; un **worker** (même code) traite les messages entrants, les appels à l'IA et les rappels planifiés via des files Redis. Tous les canaux passent par le même moteur de réponse.

```mermaid
flowchart LR
    PROSPECT[Prospect<br/>WhatsApp / site] --> WH[Webhook WhatsApp<br/>ou widget]
    AGENT[Agent / patron<br/>web et mobile] --> WEB[im-web<br/>Next.js]
    WH --> API[im-api<br/>NestJS]
    WEB --> API
    API --> PG[(PostgreSQL<br/>+ pgvector)]
    API -->|tâche| REDIS[(Redis)]
    REDIS --> WORKER[worker]
    WORKER --> LLM[LLM]
    WORKER --> WA[WhatsApp API]
    WORKER --> GCAL[Google Agenda]
    WORKER --> PG
```

**Le parcours d'un prospect**

1. À 21 h, un prospect écrit sur WhatsApp : « Le T2 rue de Rivoli est toujours disponible ? »
2. L'API reçoit le webhook et ajoute une tâche « répondre ».
3. Le worker retrouve la fiche du bien (filtres SQL + recherche pgvector) et demande au LLM une réponse fondée uniquement sur la fiche, dans la langue du prospect.
4. Le prospect reçoit la réponse avec les photos, puis les questions de qualification ; son score A/B/C est calculé.
5. L'IA propose 2 créneaux libres de l'agent du secteur (Google Agenda) ; le prospect choisit ; l'événement est créé et la confirmation part avec l'adresse et le code porte.
6. La veille à 18 h, rappel de confirmation ; sans confirmation, la visite est annulée et le créneau libéré.
7. À tout moment, l'agent peut reprendre la conversation : l'IA se tait.

## Les règles du projet

1. Chaque table métier a un `agency_id` ; une agence ne voit jamais les données d'une autre.
2. L'IA répond uniquement à partir des fiches ; si elle ne sait pas, elle crée une tâche pour l'agent au lieu d'inventer.
3. Les informations sensibles (code porte, adresse exacte si l'agence le souhaite) ne sont données qu'après une visite confirmée.
4. Une conversation reprise par un agent ne reçoit plus de réponse de l'IA.
5. Les messages WhatsApp envoyés à l'initiative de l'agence (rappels, relances) utilisent des modèles approuvés.
6. Les données des prospects (revenus, situation) sont collectées avec information du prospect, utilisées uniquement pour la location et supprimées après la durée prévue (RGPD).
7. Tout ce qui est lent (appels IA, envois, rappels) passe par une tâche BullMQ.
8. Aucun secret (clés API, jetons Google) dans le code ou dans Slack ; les jetons sont stockés chiffrés.
9. Chaque réponse de l'IA est journalisée avec les fiches utilisées.

## Infrastructure

| Environnement | Où | Mise à jour |
| --- | --- | --- |
| Local | `docker compose up -d` (PostgreSQL avec pgvector, Redis, MinIO) puis `pnpm dev` | Le développeur |
| Staging | Hébergeur UE, agence et biens fictifs, numéro WhatsApp de test, agenda Google de test | Automatique à chaque fusion sur `main` |
| Production | Hébergeur UE, PostgreSQL et Redis managés, stockage S3 | Version taguée après la démo de fin de sprint |

Toutes les données (conversations, prospects, sauvegardes) restent dans l'Union européenne.
