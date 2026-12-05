# Bethania Ward Sunday School

A phone-friendly schedule for Sunday School teachers. Sign in with an email link, see your Sundays, ask a sub, and — if you are an admin — build the schedule.

The app is a static site (Vite, React, and TypeScript). It talks to the existing Supabase project from the browser. It does not need its own server, and it does not change the database schema.

It is meant to be served at [https://sundayschool.jaredaller.com](https://sundayschool.jaredaller.com).

## Local development

```bash
npm install
npm run dev
```

Open http://localhost:5173

`npm test` checks dates, the sub text, and the schedule rules. `npm run build` typechecks and writes `dist/`.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Public publishable key (or the legacy anon key) |

If those are not set, the app uses the Bethania project defaults in `src/lib/supabase.ts`. Copy `.env.example` to `.env.local` only when you want to point somewhere else.

The key in the app is public by design. Row level security decides what a signed-in teacher can read or change. Do not put the service role key in this project.

The legacy anon key, if a tool rejects the publishable key:

`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InNyanN6cWF2amtlcGJkaGF3c21rIiwicm9sZSI6ImFub24iLCJpYXQiOjE3OTY0MzM5NjEsImV4cCI6MjExMjAwOTk2MX0.g4oML7chLQqox2olQN3OvijQG3XkETHJsFSB96uUOI8`

### Look around without signing in

Open http://localhost:5173/?preview=1

That sample schedule stays in the browser. It does not read or write the real database. `/?preview=empty` shows the same screens before any Sundays or subs have been added.

## Sign-in

Teachers sign in with `signInWithOtp`. The app sets `shouldCreateUser: false`, so it will not create accounts, and `emailRedirectTo` is the current site origin.

Before a teacher can receive a link:

1. Add them under **Manage → Teachers**, using the email they will type on the sign-in screen.
2. Invite that same email in the Supabase dashboard (**Authentication → Users → Invite**). The database links the new account to the teacher row by email.

In **Authentication → URL Configuration**, set the Site URL to `https://sundayschool.jaredaller.com` and add redirect URLs for that origin, `http://localhost:5173`, and any GitHub Pages origin you use. Magic links only return to URLs on that list.

Dates are shown in America/New_York, in plain language (“This Sunday”, “December 6”).

## What teachers see

- **My Sundays** — upcoming Sundays for the signed-in teacher, with the class, co-teachers, and status.
- **I’ll be away** — marks that Sunday absent and opens the sub list. Active subs have one-tap Call and Text links. The text is prefilled: “Hi &lt;name&gt;, could you sub for my &lt;class&gt; class on Sunday, &lt;date&gt;? Thanks! - &lt;teacher&gt;”. Saving a name (and an optional phone) marks the Sunday covered. **I’ll be there** undoes it.
- **Full schedule** — every class on upcoming Sundays. A class marked away with no sub is highlighted.
- **Manage** (admins only) — add or edit one Sunday, add every Sunday in a stretch and choose the teachers, manage subs and teachers, and see the gaps.

An empty assignments table and an empty subs table are normal. The screens explain that nothing has been added yet.

## Deploy

The production build is the `dist/` folder. Any static host works.

### GitHub Pages

`.github/workflows/pages.yml` builds the site and deploys it with GitHub Actions on pushes to `main`. Enabling Pages is left to the owner:

1. On GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Merge this project to `main`. The workflow publishes the site.

Until Pages is set to GitHub Actions, the deploy job has nowhere to publish.

`public/CNAME` contains `sundayschool.jaredaller.com`. The custom domain also needs a DNS CNAME record pointing at the GitHub Pages host (for a user or organization site, that is `<owner>.github.io`). Add the domain under **Settings → Pages → Custom domain** as well.

### Vercel

Import the repository as a static Vite project. The build command is `npm run build` and the output directory is `dist`. Add `sundayschool.jaredaller.com` as a custom domain, then create the DNS CNAME record Vercel shows you. No server or rewrite is required: the app is a single page and uses the URL hash for sections.
