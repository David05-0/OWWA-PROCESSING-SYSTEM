OWWA Scholarship Processing System - Vercel project

Pages (after deploy):
  /scholar     scholar portal (also the home page)
  /processor   processor portal

Deploy (pick one):
  A) Vercel dashboard: Add New > Project > import this folder from a GitHub repo.
     Framework Preset: Other. Build Command and Output Directory: leave empty.
  B) CLI, from this folder:  npm i -g vercel   then   vercel --prod

Before first use (Firebase console, project owwa-processing):
  1. Authentication > Sign-in method: enable Email/Password.
  2. Authentication > Settings > Authorized domains: add your Vercel domain
     (e.g. your-project.vercel.app and any custom domain).
  3. Realtime Database and Storage: paste the rules from firebase-rules.txt.
  4. Make a processor: sign in once on /processor's account, copy its UID from
     Authentication, then add  staff / <UID> = true  in Realtime Database.
