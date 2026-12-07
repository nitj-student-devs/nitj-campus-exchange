# NITJ Campus Exchange

A student-run, peer-to-peer campus bulletin board for **Lost & Found** and a **Buy & Sell marketplace**, built for the NIT Jalandhar community.

> **Disclaimer:** This is an independent student community project. It is not officially affiliated with, endorsed by, or operated by Dr B R Ambedkar NIT Jalandhar or its administration.

## Features
- Lost, Found and For-Sale listings with photos, categories and campus locations
- WhatsApp contact button (numbers are only visible to logged-in users)
- Email/password login, no page reloads, toast notifications
- Report button for fake or misleading posts
- Admin panel: delete posts, ban/unblock users, reports queue, cleanup tools, NITJ-only domain lock, emergency "Pause site" switch
- Embeddable in the ERP portal with `?embed=true`
- Client-side image compression (max 500px JPEG, stored as Base64)
- Read-friendly design for the Firebase free tier: manual refresh, `limit(50)`, server-side category filter

## Tech
Single-file front end (`public/index.html`): Tailwind CSS (CDN), Lucide icons, Firebase compat SDK (Auth, Firestore, optional App Check). No build step.

## Project layout
```
public/index.html          the whole app
firestore.rules            security rules (set your admin email!)
firestore.indexes.json     composite index for category + newest-first
firebase.json              hosting + rules config
```

## Setup
1. Create a Firebase project; enable **Authentication → Email/Password** and **Firestore**.
2. Replace the `firebaseConfig` object in `public/index.html` with your own web app config.
3. In `firestore.rules`, replace `YOUR_ADMIN_EMAIL@nitj.ac.in` with the admin's college email.
4. Deploy:
   ```
   npm i -g firebase-tools
   firebase login
   firebase use --add
   firebase deploy
   ```
5. Add your hosting domain under Authentication → Settings → Authorized domains.
6. Optional but recommended: enable **App Check** (reCAPTCHA v3), paste the site key into `APPCHECK_SITE_KEY` in `index.html`, and restrict the API key to your domain in Google Cloud Console.

## Embedding in an ERP portal
Use `https://your-site/?embed=true` as the iframe `src`. Set `Content-Security-Policy: frame-ancestors 'self' https://<erp-domain>` in `firebase.json` headers so only the ERP can frame the page. Hosting under a subdomain of the ERP avoids third-party storage blocking in Safari.

## Security notes
- The Firebase web config is public by design; access is controlled by `firestore.rules` and App Check.
- No phone numbers or emails are stored in public documents. WhatsApp numbers live in `posts/{id}/private/contact`.
- Admin is detected by a rules-protected read (`admin_check/me`), so the admin email is not in the front-end code.
- Free-tier limits: 50k reads/day. Consider the Blaze plan with a low budget alert for a full campus rollout.

## Roadmap ideas (help wanted)
- "Sign in with Google" restricted to `@nitj.ac.in`
- Move photos to Firebase Storage, add pagination and full-text search
- Cloud Functions for server-side rate limiting and auto-expiry of old posts
- Hindi/Punjabi interface, push notifications for matching lost items
- Moderator roles beyond a single admin

## Contributing
Issues and pull requests are welcome. Please don't commit secrets, student data, or real admin emails.
