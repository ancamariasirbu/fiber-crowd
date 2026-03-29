# fiber-crowd – V1 Implementation Plan

> A modern, accessibility-first alternative to Ravelry for the knitting & crochet community.

---

## 1. Tech Stack

| Layer        | Choice                                        | Reason                                   |
| ------------ | --------------------------------------------- | ---------------------------------------- |
| Frontend     | Next.js 14 (App Router) + TypeScript          | SSR for SEO, file-based routing, RSC     |
| Styling      | Tailwind CSS + shadcn/ui                      | Fast, accessible component base          |
| Backend      | Next.js API Routes / Route Handlers           | Keeps stack unified                      |
| Database     | PostgreSQL (via Neon or Supabase)             | Relational data, free tier               |
| ORM          | Prisma                                        | Type-safe queries, great DX              |
| Auth         | NextAuth.js v5                                | Supports OAuth (Ravelry), email/password |
| File Storage | Cloudinary                                    | Free tier, image transforms              |
| Search       | Postgres full-text search (v1) → Algolia (v2) | Avoid extra services early               |
| External API | Ravelry REST API                              | Pattern & yarn catalog                   |
| Deployment   | Vercel                                        | Free tier, native Next.js support        |

---

## 2. Project Structure

```
fiber-crowd/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx              # Authenticated shell
│   │   ├── dashboard/page.tsx
│   │   ├── stash/
│   │   │   ├── page.tsx            # Stash list
│   │   │   └── [id]/page.tsx       # Single yarn entry
│   │   ├── projects/
│   │   │   ├── page.tsx
│   │   │   └── [id]/page.tsx
│   │   └── what-can-i-make/page.tsx
│   ├── patterns/
│   │   ├── page.tsx                # Pattern browser (public)
│   │   └── [id]/page.tsx           # Pattern detail
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts
│   │   ├── patterns/route.ts       # Proxy to Ravelry API
│   │   ├── yarns/route.ts
│   │   ├── stash/route.ts
│   │   ├── projects/route.ts
│   │   └── import/ravelry/route.ts
│   └── layout.tsx                  # Root layout, theme provider
├── components/
│   ├── ui/                         # shadcn/ui primitives
│   ├── patterns/
│   │   ├── PatternCard.tsx
│   │   ├── PatternGrid.tsx
│   │   └── PatternFilters.tsx
│   ├── stash/
│   │   ├── YarnCard.tsx
│   │   └── AddYarnForm.tsx
│   ├── projects/
│   │   ├── ProjectCard.tsx
│   │   └── ProjectForm.tsx
│   ├── what-can-i-make/
│   │   └── MatchEngine.tsx
│   └── shared/
│       ├── Navbar.tsx
│       ├── ThemeToggle.tsx
│       └── AccessibilityMenu.tsx
├── lib/
│   ├── ravelry.ts                  # Ravelry API client
│   ├── prisma.ts                   # Prisma client singleton
│   ├── auth.ts                     # NextAuth config
│   └── utils.ts
├── prisma/
│   └── schema.prisma
└── types/
    ├── ravelry.ts                  # Ravelry API response types
    └── index.ts
```

---

## 3. Database Schema (Prisma)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id              String    @id @default(cuid())
  email           String    @unique
  name            String?
  image           String?
  ravelryUsername String?
  ravelryToken    String?   // OAuth token for Ravelry import
  createdAt       DateTime  @default(now())

  stash           YarnEntry[]
  projects        Project[]
  accounts        Account[]
  sessions        Session[]
}

// NextAuth required models
model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String?
  access_token      String?
  expires_at        Int?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model YarnEntry {
  id          String   @id @default(cuid())
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  // Core yarn data
  name        String
  brand       String?
  colorway    String?
  weight      YarnWeight
  fiber       String?          // "100% Merino Wool", "80% Acrylic 20% Nylon"

  // Quantity tracking
  skeinCount  Float
  yardagePerSkein Float?
  totalYardage    Float?       // Computed or manual override

  // Metadata
  notes       String?
  imageUrl    String?
  ravelryYarnId String?        // Link to Ravelry yarn DB entry

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  projectYarns ProjectYarn[]
}

model Project {
  id          String        @id @default(cuid())
  userId      String
  user        User          @relation(fields: [userId], references: [id], onDelete: Cascade)

  // Pattern reference (Ravelry or manual)
  ravelryPatternId String?
  patternName      String
  patternUrl       String?

  // Project details
  status      ProjectStatus @default(QUEUED)
  startedAt   DateTime?
  finishedAt  DateTime?
  notes       String?
  imageUrl    String?

  // Sizing
  size        String?
  modifications String?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  yarns       ProjectYarn[]
}

model ProjectYarn {
  id          String     @id @default(cuid())
  projectId   String
  yarnEntryId String
  project     Project    @relation(fields: [projectId], references: [id], onDelete: Cascade)
  yarn        YarnEntry  @relation(fields: [yarnEntryId], references: [id])
  skeinsUsed  Float?
}

enum YarnWeight {
  LACE
  FINGERING
  SPORT
  DK
  WORSTED
  ARAN
  BULKY
  SUPER_BULKY
  JUMBO
}

enum ProjectStatus {
  QUEUED
  IN_PROGRESS
  ON_HOLD
  FINISHED
  FROGGED        // Knitting term: unraveled/abandoned
}
```

---

## 4. Feature Implementation Guide

### Feature 1: Pattern Browser

**Goal:** Let any visitor search and browse patterns from the Ravelry catalog.

**Ravelry API endpoints to use:**

- `GET /patterns/search.json` — faceted pattern search
- `GET /patterns/{id}.json` — pattern detail

**Key query params for search:**

```
craft=knitting|crochet
pc=cardigan|hat|socks|...     (pattern category)
weight=fingering|dk|worsted|...
availability=free|purchase
difficulty_range=1|2|3|4|5
pa=true                        (photo available)
sort=best|date|projects
```

**Implementation steps:**

1. Create `lib/ravelry.ts` — a typed API client wrapping `fetch` with your API key
2. Create `app/api/patterns/route.ts` — a Next.js route handler that proxies search requests (keeps your API key server-side)
3. Build `PatternFilters` component — sidebar or top-bar with filter controls (shadcn Select, Checkbox, Slider)
4. Build `PatternCard` — image, name, designer, difficulty dots, free/paid badge
5. Implement URL-synced filter state using `nuqs` library (keeps filters in the URL for shareability)
6. Add loading skeleton states for accessibility

**Filters to expose in UI:**

- Craft type (knitting / crochet)
- Category (hat, sweater, socks, shawl, blanket, etc.)
- Skill level (beginner → advanced)
- Yarn weight
- Free only toggle
- Has photo toggle

---

### Feature 2: Pattern Detail Page

**Goal:** Show full pattern info with a clear CTA to add to project queue.

**Implementation steps:**

1. Fetch pattern by ID from Ravelry API in a Next.js server component (SSR for SEO)
2. Display: photos gallery, description, yarn requirements (weight, yardage), needle size, gauge, difficulty
3. Show "Start a Project" button → opens project creation modal pre-filled with pattern data
4. Show "Already on Ravelry?" link to original pattern
5. Keep a `ravelryPatternId` reference on any project created from this page

---

### Feature 3: User Auth

**Goal:** Email/password auth + optional Ravelry OAuth for import.

**Implementation steps:**

1. Set up NextAuth with Credentials provider (email + bcrypt password)
2. Add Ravelry as a custom OAuth provider:
   ```ts
   // Ravelry uses OAuth 1.0a — handle this carefully
   // Alternatively: use their "personal" API key flow for import
   // Register app at ravelry.com/pro/developer
   ```
3. Create register/login pages using shadcn Form components
4. Protect dashboard routes using NextAuth middleware (`middleware.ts`)
5. Store `ravelryToken` on the User model for import functionality

**Note:** Ravelry uses OAuth 1.0a (not 2.0), which NextAuth doesn't support natively. For V1, use their "personal access" tokens approach — users paste in their Ravelry credentials and you request a token on their behalf, or just use simple username/password for your own app and skip Ravelry import for V1.

---

### Feature 4: Yarn Stash Tracker

**Goal:** Users log their yarn inventory with weight, yardage, fiber, and colorway.

**Implementation steps:**

1. Build `AddYarnForm` with fields: name, brand, colorway, weight (enum select), fiber, skein count, yardage per skein, notes, photo upload
2. Auto-compute `totalYardage = skeinCount × yardagePerSkein`
3. Implement Cloudinary upload for yarn photos (drag-and-drop using `react-dropzone`)
4. Stash list page: card grid view, filterable by weight
5. Optional: "Find this yarn on Ravelry" search — use Ravelry yarn search API to suggest a match and pull metadata automatically

**Cloudinary upload flow:**

```ts
// Client: upload directly to Cloudinary using unsigned upload preset
// Store returned URL in your DB — never store the file yourself
const formData = new FormData();
formData.append("file", file);
formData.append("upload_preset", process.env.NEXT_PUBLIC_CLOUDINARY_PRESET);
const res = await fetch(
  `https://api.cloudinary.com/v1_1/${CLOUD_NAME}/image/upload`,
  {
    method: "POST",
    body: formData,
  },
);
```

---

### Feature 5: Project Tracker

**Goal:** Link patterns + yarn + notes into a tracked project with status.

**Implementation steps:**

1. Project creation form: pattern name/link (or search Ravelry), status, size, yarn selection from stash, notes, photo
2. Project detail page: all info + edit capability + status update
3. Project list: filterable by status (queued / in progress / finished / frogged)
4. Link projects to stash entries via `ProjectYarn` join table
5. Public project page: `/{username}/projects/{id}` — shareable URL showing finished object, pattern used, yarn used

---

### Feature 6: "What Can I Make?" Engine ⭐

**Goal:** User inputs yarn they own → get matching pattern suggestions.

This is the killer differentiator. Here's the exact logic:

**Step 1: User inputs**

- Select yarn entries from their stash (or enter weight + yardage manually if not logged in)
- Optionally filter by: craft type, category (hat / socks / sweater), skill level

**Step 2: Match logic**

```ts
// Core algorithm
async function findMatchingPatterns(yarn: YarnInput, filters: PatternFilters) {
  // Query Ravelry patterns API with:
  // - weight matching the yarn weight
  // - yardage_max <= user's total yardage (Ravelry supports this filter)
  // - any additional category/skill filters

  const params = {
    weight: yarn.weight,
    yardage_max: yarn.totalYardage,
    craft: filters.craft,
    pc: filters.category,
    sort: "projects", // Most popular first
    availability: filters.freeOnly ? "free" : undefined,
  };

  return ravelryClient.searchPatterns(params);
}
```

**Step 3: Display**

- Same `PatternCard` grid as the pattern browser
- Show "You have enough yarn for this!" indicator
- "You'd need X more yards" for near-misses (within 20% of required yardage)

**Why this is portfolio gold:** It's an end-to-end feature that connects your database (stash) to an external API (Ravelry) with real user value and a clear demo narrative.

---

### Feature 7: Accessibility System ⭐

**Goal:** Be meaningfully better than Ravelry at accessibility — make it a core narrative.

**Implementation checklist:**

```
Contrast & Color
 □ WCAG AA minimum contrast everywhere (4.5:1 for text)
 □ High-contrast mode toggle stored in localStorage
 □ Never rely on color alone to convey information

Motion
 □ All animations wrapped in prefers-reduced-motion media query
 □ No animations by default — add them as progressive enhancement
 □ No autoplay on any media

Typography
 □ Minimum 16px base font size
 □ Line height ≥ 1.5 for body text
 □ User-resizable text (never use px for font sizing — use rem)

Keyboard Navigation
 □ All interactive elements reachable by Tab
 □ Visible focus ring on all focusable elements (never outline: none)
 □ Skip-to-content link at top of every page
 □ Modal traps focus correctly (use shadcn Dialog which handles this)

Screen Reader
 □ All images have meaningful alt text (or alt="" for decorative)
 □ Form inputs have associated <label> elements
 □ Icon-only buttons have aria-label
 □ Dynamic content updates announced via aria-live regions
 □ Page titles are meaningful and unique

ARIA
 □ Landmark regions: <header>, <main>, <nav>, <footer>
 □ Filter sidebar uses role="search" or appropriate landmark
 □ Status messages (saved, error) use role="status" or role="alert"
```

**Accessibility settings panel** (floating button or in user settings):

- Toggle high contrast mode
- Toggle reduced motion
- Increase base font size (+1 step, +2 steps)
- These settings persist in localStorage

**Testing approach:**

1. Run axe DevTools browser extension on every page
2. Navigate entire app using only keyboard — document issues
3. Run VoiceOver (Mac) or NVDA (Windows) through main user flows
4. Include a brief accessibility statement on the site

---

## 5. Ravelry API Client

```ts
// lib/ravelry.ts

const RAVELRY_BASE = "https://api.ravelry.com";

// Ravelry uses HTTP Basic Auth with your app credentials
const headers = {
  Authorization: `Basic ${Buffer.from(
    `${process.env.RAVELRY_USERNAME}:${process.env.RAVELRY_PASSWORD}`,
  ).toString("base64")}`,
  "Content-Type": "application/json",
};

export interface PatternSearchParams {
  query?: string;
  craft?: "knitting" | "crochet";
  weight?: string;
  pc?: string; // pattern category
  availability?: "free" | "purchase";
  difficulty_range?: string; // e.g. "1|3"
  yardage_max?: number;
  sort?: "best" | "date" | "projects" | "recently_popular";
  page?: number;
  page_size?: number;
}

export async function searchPatterns(params: PatternSearchParams) {
  const query = new URLSearchParams(
    Object.entries(params)
      .filter(([_, v]) => v !== undefined)
      .map(([k, v]) => [k, String(v)]),
  );

  const res = await fetch(`${RAVELRY_BASE}/patterns/search.json?${query}`, {
    headers,
    next: { revalidate: 3600 }, // Cache for 1 hour
  });

  if (!res.ok) throw new Error(`Ravelry API error: ${res.status}`);
  return res.json();
}

export async function getPattern(id: string | number) {
  const res = await fetch(`${RAVELRY_BASE}/patterns/${id}.json`, {
    headers,
    next: { revalidate: 86400 }, // Cache for 24 hours
  });

  if (!res.ok) throw new Error(`Ravelry API error: ${res.status}`);
  return res.json();
}

export async function searchYarns(query: string) {
  const res = await fetch(
    `${RAVELRY_BASE}/yarns/search.json?query=${encodeURIComponent(query)}&page_size=10`,
    { headers },
  );

  if (!res.ok) throw new Error(`Ravelry API error: ${res.status}`);
  return res.json();
}
```

---

## 6. Environment Variables

```bash
# .env.local

# Database
DATABASE_URL="postgresql://..."

# NextAuth
NEXTAUTH_SECRET="your-secret-here"
NEXTAUTH_URL="http://localhost:3000"

# Ravelry API (register at ravelry.com/pro/developer)
RAVELRY_USERNAME="your-app-username"
RAVELRY_PASSWORD="your-app-password"

# Cloudinary
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME="your-cloud-name"
NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET="fiber-crowd_unsigned"
CLOUDINARY_API_KEY="..."
CLOUDINARY_API_SECRET="..."
```

---

## 7. Build Order (Recommended Sequence)

Build in this order to always have a working, demo-able app at each step.

```
Week 1 — Foundation
  □ Init Next.js project with TypeScript + Tailwind + shadcn/ui
  □ Set up Prisma + PostgreSQL (Neon free tier)
  □ Implement auth (NextAuth, email/password)
  □ Basic layout: Navbar, footer, skip-to-content link
  □ Deploy skeleton to Vercel

Week 2 — Pattern Browser (public, no auth needed)
  □ Ravelry API client
  □ Pattern search API route (server-side proxy)
  □ PatternFilters component
  □ PatternCard + PatternGrid
  □ Pattern detail page
  □ URL-synced filter state (nuqs)

Week 3 — Stash Tracker
  □ YarnEntry Prisma model + migrations
  □ Add yarn form + Cloudinary upload
  □ Stash list page
  □ Edit/delete yarn entries

Week 4 — Project Tracker
  □ Project Prisma model + migrations
  □ Create project form (with pattern search)
  □ Project list + detail pages
  □ Link yarn from stash to project
  □ Public project page (/[username]/projects/[id])

Week 5 — "What Can I Make?" + Polish
  □ Match engine (stash → Ravelry pattern search)
  □ Accessibility audit + fixes (axe + keyboard test)
  □ Accessibility settings panel
  □ High contrast mode
  □ Loading skeletons + error states throughout
  □ Mobile responsive pass

Week 6 — Portfolio Prep
  □ Seed database with demo data
  □ Write README with architecture diagram
  □ Record a 2-minute demo video
  □ Write a case study: "Why accessibility matters in niche communities"
```

---

## 8. Key Dependencies

```bash
npx create-next-app@latest fiber-crowd --typescript --tailwind --app

npm install \
  prisma @prisma/client \
  next-auth @auth/prisma-adapter \
  @tanstack/react-query \
  nuqs \
  react-dropzone \
  zod \
  react-hook-form @hookform/resolvers \
  bcryptjs \
  clsx tailwind-merge

npx shadcn@latest init
npx shadcn@latest add button card input label select checkbox slider dialog form toast skeleton badge
```

---

## 9. Portfolio Story Angles

When presenting this project to hiring managers, lean into these narratives:

1. **"I identified a real gap in a $10B market"** — shows product thinking, not just code
2. **"I made accessibility a core feature, not an afterthought"** — rare and impressive in portfolios
3. **"I integrated and abstracted a third-party API"** — shows real-world API skills
4. **"I designed a relational schema for a many-to-many domain"** — shows backend maturity (yarn ↔ projects is a real M:N)
5. **"The 'What Can I Make?' feature connects two data sources to create genuine user value"** — shows systems thinking

---

## 10. Scope Guardrails (What NOT to build in V1)

Avoid scope creep. These are explicitly out of scope for V1:

- ❌ Designer profiles or pattern uploads (your own)
- ❌ Community forum or comments
- ❌ Direct pattern sales / payments
- ❌ AI yarn substitution
- ❌ Ravelry OAuth import (complexity not worth it for portfolio)
- ❌ Native mobile app
- ❌ Email notifications
- ❌ Social follows / feeds

If a hiring manager asks "what would you build next?" — that's your V2 list.
