<h1 align="center">AI Fitness Trainer</h1>

<p align="center">
  A voice-driven fitness coach that generates personalized workout and diet plans through natural conversation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-black?logo=next.js" />
  <img src="https://img.shields.io/badge/React-19-61dafb?logo=react" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript" />
  <img src="https://img.shields.io/badge/Tailwind-4-38bdf8?logo=tailwindcss" />
  <img src="https://img.shields.io/badge/Convex-1.23-8b5cf6" />
  <img src="https://img.shields.io/badge/Clerk-auth-6c47ff" />
  <img src="https://img.shields.io/badge/Vapi-voice-00d4ff" />
  <img src="https://img.shields.io/badge/Gemini-AI-4285f4?logo=google" />
</p>

---

## Overview

Talk to an AI coach. Get a personalized plan. That's it.

Instead of filling out long intake forms, users have a natural voice conversation with an AI fitness assistant that asks about their goals, fitness level, injuries, and dietary needs. The conversation data is sent to a backend that uses Google Gemini to generate two structured plans — a workout schedule and a diet plan — which are then saved to the user's profile.

## Features

- **Voice-first onboarding** — Real-time spoken conversation with an AI coach (powered by Vapi)
- **AI-generated workout plans** — Day-by-day exercise splits with sets and reps tailored to the user's fitness level and injuries
- **AI-generated diet plans** — Daily calorie targets and meal breakdowns respecting dietary restrictions
- **Authentication** — Sign in with Google, GitHub, or email (via Clerk)
- **Real-time sync** — Convex database with live updates as new plans are generated
- **Active program management** — Users can generate multiple programs; only the latest is marked active
- **Responsive UI** — Works across desktop, tablet, and mobile

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI primitives |
| Auth | Clerk |
| Database | Convex (real-time, serverless) |
| Voice AI | Vapi (browser SDK + server webhooks) |
| LLM | Google Gemini 2.0 Flash |
| Icons | Lucide React |

---

## Architecture

```mermaid
flowchart LR
    User([User Browser])
    NextJS[Next.js App]
    Clerk[Clerk Auth]
    Vapi[Vapi Voice AI]
    Convex[Convex Backend]
    Gemini[Google Gemini]
    DB[(Convex DB)]

    User -->|Sign in| Clerk
    Clerk -->|JWT| NextJS
    User -->|Voice call| Vapi
    Vapi -->|Webhook with intake data| Convex
    Convex -->|Generate plans| Gemini
    Gemini -->|Workout + Diet JSON| Convex
    Convex -->|Persist| DB
    DB -->|Real-time subscription| NextJS
    NextJS -->|Render plan| User
    Clerk -->|user.created webhook| Convex
```

## User Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Clerk
    participant N as Next.js
    participant V as Vapi Assistant
    participant X as Convex HTTP
    participant G as Gemini

    U->>C: Sign up / Sign in
    C->>X: POST /clerk-webhook (user.created)
    X->>X: Create user in DB
    U->>N: Open /generate-program
    U->>V: Click "Start Call", speak
    V->>U: AI coach asks questions
    U->>V: Provides goals, stats, preferences
    V->>X: POST /vapi/generate-program (intake JSON)
    X->>G: Generate workout plan prompt
    G-->>X: Workout JSON
    X->>G: Generate diet plan prompt
    G-->>X: Diet JSON
    X->>X: Validate + save to plans table
    X-->>V: 200 OK
    V->>U: "Your plan is ready!"
    N->>U: Redirect to /profile, show plan
```

## Data Model

```mermaid
erDiagram
    users ||--o{ plans : owns
    users {
        string clerkId PK
        string name
        string email
        string image
    }
    plans {
        string userId FK
        string name
        object workoutPlan
        object dietPlan
        boolean isActive
    }
```

**`workoutPlan` shape:**
```json
{
  "schedule": ["Monday", "Wednesday", "Friday"],
  "exercises": [
    {
      "day": "Monday",
      "routines": [
        { "name": "Bench Press", "sets": 3, "reps": 10 }
      ]
    }
  ]
}
```

**`dietPlan` shape:**
```json
{
  "dailyCalories": 2200,
  "meals": [
    {
      "name": "Breakfast",
      "foods": ["Oatmeal with berries", "Greek yogurt", "Black coffee"]
    }
  ]
}
```

---

## Project Structure

```
ai-fitness-trainer/
├── convex/                    # Convex backend
│   ├── auth.config.ts         # Clerk JWT provider config
│   ├── http.ts                # HTTP routes (Clerk + Vapi webhooks)
│   ├── plans.ts               # Plan queries + mutations
│   ├── users.ts               # User sync mutations
│   └── schema.ts              # Database schema
├── public/                    # Static assets
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── (auth)/            # Sign-in / Sign-up routes
│   │   ├── generate-program/  # Voice intake page
│   │   ├── profile/           # User programs dashboard
│   │   ├── layout.tsx
│   │   └── page.tsx           # Landing page
│   ├── components/            # React components
│   │   ├── ui/                # shadcn/ui primitives
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── UserPrograms.tsx
│   │   └── ...
│   ├── constants/             # Static content (plans, features)
│   ├── lib/                   # Shared utilities
│   │   └── vapi.ts            # Vapi client instance
│   ├── providers/             # React context providers
│   └── middleware.ts          # Clerk route protection
├── components.json            # shadcn/ui config
├── next.config.ts
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** 18+ and npm
- Accounts on [Clerk](https://clerk.com), [Convex](https://convex.dev), [Vapi](https://vapi.ai), and [Google AI Studio](https://aistudio.google.com/apikey) — all have free tiers sufficient for this project

### 1. Clone and install

```bash
git clone <your-repo-url>
cd ai-fitness-trainer
npm install
```

### 2. Initialize Convex

```bash
npx convex dev
```

Follow the prompts to create a new Convex project. This writes `CONVEX_DEPLOYMENT` and `NEXT_PUBLIC_CONVEX_URL` to `.env.local` automatically.

**Keep this terminal running** — it deploys backend code on save and watches for schema changes.

### 3. Configure environment variables

Create a `.env.local` file in the project root:

```dotenv
# Clerk (authentication)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Vapi (voice AI — use the Public Key, never the Private Key)
NEXT_PUBLIC_VAPI_API_KEY=...
NEXT_PUBLIC_VAPI_WORKFLOW_ID=...

# Convex (auto-filled by `npx convex dev`)
CONVEX_DEPLOYMENT=...
NEXT_PUBLIC_CONVEX_URL=...
```

### 4. Set Convex server-side secrets

```bash
npx convex env set GEMINI_API_KEY <your_google_ai_studio_key>
npx convex env set CLERK_WEBHOOK_SECRET <whsec_... from Clerk webhook>
```

### 5. Configure Clerk → Convex JWT

In the Clerk dashboard → **JWT Templates** → **+ New template** → pick **Convex**. Save. This auto-populates the issuer.

Then update `convex/auth.config.ts` with your Clerk Frontend API URL:

```ts
export default {
  providers: [
    {
      domain: "https://YOUR-INSTANCE.clerk.accounts.dev/",
      applicationID: "convex",
    },
  ],
};
```

### 6. Create Clerk webhook → Convex

In the Clerk dashboard → **Webhooks** → **Add Endpoint**:
- URL: `https://<your-deployment>.convex.site/clerk-webhook`
- Events: `user.created`, `user.updated`
- Copy the signing secret into `CLERK_WEBHOOK_SECRET` (step 4)

### 7. Configure the Vapi Assistant

In the Vapi dashboard → **Assistants** → create or edit an assistant:
- **Model:** Google Gemini 2.0 Flash (free tier via BYOK with your Google AI Studio key)
- **First Message:** greet the user with `{{full_name}}`
- **System Prompt:** fitness intake prompt that collects age, height, weight, goal, level, workout days, injuries, and dietary restrictions
- **Tools tab:** attach a function tool pointing to `https://<your-deployment>.convex.site/vapi/generate-program` with parameters: `user_id`, `age`, `height`, `weight`, `injuries`, `workout_days`, `fitness_goal`, `fitness_level`, `dietary_restrictions`
- Click **Publish** and copy the Assistant ID into `NEXT_PUBLIC_VAPI_WORKFLOW_ID`

### 8. Run the app

```bash
# Terminal 1 — keep Convex running
npx convex dev

# Terminal 2 — Next.js
npm run dev
```

Open http://localhost:3000.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Next.js dev server (with Turbopack) |
| `npm run build` | Production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npx convex dev` | Start Convex dev deployment (watches `convex/`) |
| `npx convex env list` | List server-side environment variables |
| `npx convex deploy` | Deploy Convex to production |

---

## Deployment

### Vercel (frontend)

1. Push your repo to GitHub
2. Import into Vercel
3. Add all the `NEXT_PUBLIC_*` and `CLERK_SECRET_KEY` env vars from `.env.local`
4. Deploy

### Convex (backend)

```bash
npx convex deploy
```

Then set the production secrets:

```bash
npx convex env set --prod GEMINI_API_KEY <key>
npx convex env set --prod CLERK_WEBHOOK_SECRET <whsec_...>
```

Update your Clerk production webhook to point at the production Convex URL.

### Production Clerk webhook

Production Clerk instances need a separate webhook pointing at your production Convex `.convex.site` URL with a separate signing secret.

---

## Free-Tier Budget

| Service | Free Tier | Enough For |
|---|---|---|
| Clerk | 10,000 MAU | Personal + small-scale production |
| Convex | 1M function calls / 1GB storage | Development + light production |
| Vapi | $10 credit (~70 min of calls) | Full development + demo |
| Google Gemini | 1,500 requests/day | Development; upgrade for production |

The entire stack can be built and demoed at **$0**.

---

## Troubleshooting

| Issue | Likely Cause | Fix |
|---|---|---|
| `No auth provider found matching the given token` | Clerk domain in `convex/auth.config.ts` doesn't match your instance | Update the `domain` field and ensure `npx convex dev` is running |
| Voice call does nothing on click | Mic permission denied OR wrong env vars | Check browser mic permission; verify `NEXT_PUBLIC_VAPI_*` in `.env.local`; restart `npm run dev` |
| User doesn't appear in Convex after signup | Clerk webhook misconfigured | Check Clerk webhook Logs tab; verify URL ends with `.convex.site/clerk-webhook` |
| Voice call works but no plan saved | Vapi tool not wired to the assistant | Attach the `generate_program` function tool in the assistant's Tools tab and republish |
| Gemini errors in Convex logs | `GEMINI_API_KEY` not set in Convex env | Run `npx convex env set GEMINI_API_KEY <key>` |
| Env changes don't take effect | Next.js caches env on startup | Stop `npm run dev` with Ctrl+C and restart |

---

## License

See [LICENSE](LICENSE).
