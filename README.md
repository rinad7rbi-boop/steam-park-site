# STEAM PARK

A bilingual Arabic/English responsive static website connected to Supabase.

## Included
- Project gallery for the 10 supplied projects
- Arabic RTL / English LTR language toggle (choice remembered in browser)
- Anonymous visitor voting and live leaderboard
- Guest message wall (messages remain hidden until approved)
- Responsive layout for phones, tablets, and desktops

## Supabase project
Project URL: https://cnrpzzpidvvtvqidzbho.supabase.co

The frontend uses the Supabase **publishable** key. It is expected to be public and is protected by database grants and Row Level Security. Never place a service-role or secret key in this website.

## Required dashboard step before voting works
Enable **Anonymous Sign-Ins**:
1. Open Supabase Dashboard → Authentication → Sign In / Providers.
2. Enable the Anonymous provider / Allow anonymous sign-ins.
3. Save.

Voting uses Supabase anonymous auth sessions. A visitor's anonymous user ID is stored in the browser session and the database enforces one vote per anonymous account. Clearing browser storage or using another browser/device can create another anonymous account, so this is a practical exhibition deterrent, not identity verification. For stronger anti-abuse, add CAPTCHA/Turnstile and server-side rate limits.

## Guest message moderation
New messages are inserted with `approved = false`, and only approved messages are publicly readable. Review and approve them in Supabase Table Editor → `public.guest_notes`. Do not expose database admin credentials in the frontend.

## Project images
The cards currently use emoji artwork as placeholders. Replace the emoji card art with uploaded project photos later if desired. The current data follows the supplied 10-project list.

## Run locally
Because the app uses JavaScript modules, serve the folder with a local static server, for example:
`python -m http.server 8000`
Then open `http://localhost:8000`.

## Deploy
This is a static site. It can be deployed to a static host such as Render Static Sites, GitHub Pages, or Netlify. Set the publish directory to the folder containing `index.html`; no build command is required.
