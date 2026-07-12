# DevsForVenezuela — Crisis Response Platform

A free, open-source web platform connecting volunteer wellness professionals (psychologists, physical therapists, social workers) with earthquake-affected survivors in Venezuela.

## Mission

Fast, reliable, and secure connection between survivors who need support and verified professionals willing to help, with the fewest possible steps, the least data collected, and the strongest protections for everyone involved.

## How It Works (v1)

1. A professional registers and uploads credentials
2. An admin manually verifies those credentials
3. A survivor submits a request for support
4. An admin manually matches the request to an approved professional
5. The professional receives contact info and reaches out directly (phone/WhatsApp)

No automated matching, no in-app messaging, no analytics dashboards in v1, deliberately minimal so we can ship fast and safely.

## Tech Stack

- **Frontend:** Next.js, Tailwind CSS
- **Backend:** Next.js API routes
- **Database & Storage:** Supabase (Postgres with row-level security, file storage for credentials)
- **Hosting:** Vercel

## Non-Negotiables

These are not up for debate regardless of timeline pressure:

- Manual credential verification (no auto-approval)
- Row-level security enforced on all sensitive tables
- Crisis support resources and disclaimers on every survivor-facing page
- Minimal data collection, no sensitive health history fields, ever

## Contributing

We'd love your help. See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to get started, no special access required, just fork and open a PR.

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](./LICENSE) for details.

In short: if you modify this code and run it as a service (even without redistributing it), you must make your modified source available too. This keeps the project, and any derivative crisis-response tools genuinely open.

## Status

🚧 Early build phase - foundation (data model, Supabase setup) in progress. Target launch: **July 24**.
