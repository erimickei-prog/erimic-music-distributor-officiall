# ERIMIC MUSIC DISTRIBUTOR — website starter

A Next.js + Supabase starter for the ERIMIC MUSIC DISTRIBUTOR website.

## Included
- Responsive black-and-gold public homepage and pricing
- Google sign-in flow through Supabase Auth
- Authenticated artist dashboard
- Separate Google Drive OAuth consent flow scaffold
- Supabase database schema and basic row-level security
- Release and subscription data model

## Not production-ready yet
This starter is a foundation, not a launched distribution service. It does **not** yet:
- Store Google Drive refresh tokens securely (the callback intentionally stops before persistence)
- Accept music uploads
- Enforce the lifetime release quota in a concurrency-safe server transaction
- Process MTN MoMo/Airtel Money payments
- Deliver music to Spotify, Apple Music, YouTube Music or any DSP
- Provide a complete administrator console, royalty accounting, copyright workflow, or legal documents

Do not accept real artist submissions or payments until these are completed and tested.

## Requirements
- Node.js 20+
- Supabase project
- Google Cloud project for OAuth
- A domain and hosting provider (e.g. Vercel)

## Local setup
1. Install Node.js 20 or later.
2. Extract this project.
3. Run `npm install`.
4. Copy `.env.example` to `.env.local` and fill in the values.
5. Create a Supabase project and run `supabase/schema.sql` in its SQL editor.
6. In Supabase Authentication, enable Google provider and configure the Google OAuth client ID/secret and redirect URL shown by Supabase.
7. In Google Cloud Console, configure the OAuth consent screen and authorized redirect URI:
   `https://YOUR_DOMAIN/api/google-drive/callback`
8. Run `npm run dev` and open `http://localhost:3000`.

## Google integrations
There are two separate authorizations:
- **Google sign-in:** Supabase Auth Google provider. Configure the callback URL from Supabase's Google provider settings.
- **Google Drive:** Separate OAuth consent flow requesting `drive.file`, limited to files the user chooses or creates with the app. Production needs encrypted refresh-token storage and token revocation/disconnect controls.

Never share Google passwords, client secrets, service-role keys or OAuth tokens in chat.

## Domain and hosting
Deploy to a hosting provider such as Vercel. Add your custom domain in the hosting dashboard, configure the DNS records it supplies at your domain registrar, and set all production environment variables. Also configure the final domain in Supabase redirect URLs and Google OAuth authorized origins/redirect URIs.

## Subscription policy specified by owner
- First three eligible releases per artist account: free, lifetime allowance.
- Thereafter: UGX 5,000 for six months.
- The subscription clock must begin only after verified payment.
- Existing distributed releases must not be removed solely because a subscription expires.
- Clearly disclose whether partner fees, taxes, and payment charges affect this offer.

## Next engineering tasks
1. Implement artist profile creation on first login.
2. Implement server-side release creation with atomic lifetime quota enforcement.
3. Add private audio/artwork storage, MIME/size validation, signed uploads and copyright declarations.
4. Finish Drive token encryption and disconnect/revoke.
5. Integrate an approved payment gateway and verified webhooks.
6. Build secure admin roles and audit logs.
7. Obtain a multi-artist distribution agreement/API and map delivery/reporting.
8. Add privacy policy, terms, refund policy, data retention and support workflow.
9. Run security, privacy, payment and end-to-end release tests before launch.
