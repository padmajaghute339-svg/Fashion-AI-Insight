# Fashion AI Insight (StyleAI)

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Drizzle_ORM-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-0F766E?style=flat-square)

**StyleAI** (`Fashion-AI-Insight`) is a full-stack AI personal fashion and wardrobe stylist monorepo. It combines a digital closet manager, weather-aware outfit recommendation engine, interactive stylist chat, saved looks collection, and trend curation powered by an OpenAPI-typed TypeScript architecture.

**Live Workspace:** [Fashion-AI-Insight on Replit](https://replit.com/@padmajaghute339/Fashion-AI-Insight)

---

## Architecture

```mermaid
flowchart LR
    A["StyleAI Frontend\n(React + Vite + Tailwind + TanStack Query)"] --> B["Generated API Client\n(@workspace/api-client-react via Orval)"]
    B --> C["Express 5 REST API\n(artifacts/api-server)"]
    C --> D["Zod Schema Validation\n(@workspace/api-zod)"]
    C --> E["Drizzle ORM + PostgreSQL\n(@workspace/db)"]
```

---

## Key Features

- **Digital Wardrobe Management:** Add, categorize, favorite, track wear counts, and remove clothing items (`Tops`, `Bottoms`, `Outerwear`, `Shoes`, `Bags`, `Jackets`).
- **Weather-Aware Outfit Generator:** Generates scored outfit combinations tailored to current temperature, humidity, rain probability, and occasion.
- **Interactive AI Stylist Chat:** Conversational styling recommendations backed by `/api/style` endpoints.
- **Saved & Trending Looks:** Bookmark curated looks, inspect style palettes, and customize personal style profiles.
- **End-to-End Type Safety:** Shared OpenAPI specification (`lib/api-spec`) generates React Query hooks (`lib/api-client-react`) and Zod validators (`lib/api-zod`) via Orval.

---

## Monorepo Structure

```text
Fashion-AI-Insight/
├── artifacts/
│   ├── style-ai/             # React + Vite + Tailwind CSS + Radix UI frontend
│   ├── api-server/           # Express 5 backend API & style routes
│   └── mockup-sandbox/       # Component preview & UI sandbox
├── lib/
│   ├── api-spec/             # OpenAPI spec & Orval codegen configuration
│   ├── api-client-react/     # Generated React Query hooks
│   ├── api-zod/              # Generated Zod validation schemas
│   └── db/                   # PostgreSQL connection & Drizzle ORM schema
├── scripts/                  # Workspace automation scripts
├── package.json              # Root pnpm workspace scripts
├── pnpm-workspace.yaml
└── LICENSE
```

---

## Getting Started

### Prerequisites
- **Node.js** `20+` (or `24`)
- **pnpm**
- **PostgreSQL** (`DATABASE_URL` environment variable)

### Installation & Local Development

```bash
git clone https://github.com/padmajaghute339-svg/Fashion-AI-Insight.git
cd Fashion-AI-Insight

# Install workspace dependencies
pnpm install

# Push Drizzle database schema
pnpm --filter @workspace/db run push

# Start the Express API server (port 5000)
pnpm --filter @workspace/api-server run dev

# In a second terminal, start the StyleAI frontend
pnpm --filter @workspace/style-ai run dev
```

### Useful Workspace Scripts

```bash
# Typecheck all libraries and artifacts
pnpm run typecheck

# Build all packages
pnpm run build

# Regenerate API client hooks & Zod schemas from OpenAPI spec
pnpm --filter @workspace/api-spec run codegen
```

---

## License

This project is licensed under the [MIT License](LICENSE).
