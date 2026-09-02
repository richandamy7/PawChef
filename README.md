# PawChef — Supabase Account Build

This GitHub Pages-ready package preserves the single-file React 18/Babel demo and adds real Supabase email/password accounts.

## Included account features

- Create account with required email and password
- Email-verification message and resend control
- Sign in and persistent browser sessions
- Forgot-password email and in-app password update
- Sign out with local account data cleared from the device
- Per-user cloud persistence for the existing PawChef JSON data model
- Automatic import of existing local demo data when a user first signs in and has no cloud record
- Local-first behavior if the database table has not been created yet

## Required Supabase setup

1. Open Supabase Dashboard → SQL Editor and run `supabase-setup.sql` once.
2. Under Authentication → Sign In / Providers → Email, enable the Email provider, allow new sign-ups, and enable Confirm Email.
3. Under Authentication → URL Configuration, set Site URL to the exact live GitHub Pages address and add that same address under Redirect URLs. Include the trailing slash if the live URL uses one.
4. For production email delivery, configure custom SMTP. Supabase's default email sender is best treated as a testing service.

No secret key, service-role key, or database password is used or required by this build.

## Publish

Upload all files in this folder to the repository root. GitHub Pages should deploy from the `main` branch and `/(root)`. The service worker uses network-first loading for same-origin files and has a new cache name so existing installations update.

## Data model

`public.pawchef_user_data` stores one JSON document per authenticated user. Row Level Security restricts select/insert/update operations to the matching `auth.uid()`. This compatibility model preserves the current app. It can later be normalized into dedicated dogs, pantry, recipes, meal-plans and settings tables without changing authentication.

## Demo and safety notes

Demo Mode remains active and makes no paid AI calls. Its sample recipes are not for feeding. The nutrition screen remains a planning/screening interface, not veterinary approval or laboratory analysis.
