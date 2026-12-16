# NayePankh AI — Talent Discovery & Internship Analysis

NayePankh AI is a web application prototype that analyzes resume text and produces a structured candidate profile, skill-gap summary, internship-role suggestions, interview-preparation prompts, a learning roadmap, and a recruiter-oriented summary.

## Current workflow

1. A candidate submits resume text and optional skills.
2. A TanStack Start server function validates the input.
3. The server calls a configured AI gateway using a server-side `LOVABLE_API_KEY`.
4. The model is prompted to return a structured JSON analysis.
5. The application displays the result and attempts to save a record to Supabase.

The current implementation uses one model request with a coordinator prompt describing several analysis roles. It is **not** six independently running AI agents, and model-generated matches or recommendations are not verified internship vacancies or hiring decisions.

## Technology

- TanStack Start, React 19, and TypeScript
- TanStack Router and TanStack Query
- Supabase Auth and PostgreSQL integration
- Vercel AI SDK and an OpenAI-compatible server-side gateway
- Zod input validation
- Tailwind CSS and Radix UI

## Run locally

Requires Bun or Node.js.

```bash
git clone https://github.com/Debrajdutta-Developer/nayepankh-ai.git
cd nayepankh-ai
bun install
bun dev
```

Or use npm:

```bash
npm install
npm run dev
```

Build and lint:

```bash
npm run build
npm run lint
```

## Environment

Configure the Supabase URL and public anon key for the client integration, and configure `LOVABLE_API_KEY` only in the server/deployment secret store. Never put provider credentials in `VITE_*` variables or commit populated `.env` files.

## Security and limitations

- AI output is probabilistic and may contain inaccurate skill assessments, role suggestions, or recommendations. Candidates should verify results independently.
- Resume text contains personal information. Obtain consent, minimize retention, and review Supabase Row Level Security policies before storing real resumes or analyses.
- The admin dashboard and server functions must be tested with real authorization boundaries before public deployment.
- The application does not establish that suggested internships are open, legitimate, or available.
- No production security certification or hiring-decision validity is claimed.

## Repository layout

- `src/components/`: resume intake and analysis dashboard
- `src/routes/`: application and admin routes
- `src/lib/analysis.functions.ts`: server-side candidate analysis
- `src/lib/admin.functions.ts`: admin operations
- `src/integrations/supabase/`: Supabase clients and auth integration
- `supabase/migrations/`: database schema and policies

## License

See [LICENSE](LICENSE).
