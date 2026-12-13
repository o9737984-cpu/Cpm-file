# CPM Files — Cloudflare starter

A Cloudflare Pages + Pages Functions + D1 + R2 starter. No Supabase.

## Included
- Username/password accounts (email is optional)
- Secure password hashing (PBKDF2 via Web Crypto)
- HttpOnly session cookie
- Preset profile avatars
- Optional email recovery using Resend
- App uploads stored in private R2; pending until approved
- Developer-only review desk
- Catalogue refreshes every 30 seconds without redeploying

## Important limitations
- This is a starter, not a security audit. Add Cloudflare WAF rate limits to `/api/auth/*` and `/api/apps/upload`, monitor abuse, and test before public launch.
- Upload cap is 80 MB in this starter. Increase only after checking your Cloudflare plan's request-body limits and implementing direct multipart R2 uploads for larger files.
- Email recovery works only after configuring a verified sender with Resend and setting `RESEND_API_KEY` and `MAIL_FROM` as Pages secrets. Accounts without a recovery email cannot recover a forgotten password.
- iOS IPA files do not install just because they are downloaded. Distribute iOS apps only through Apple's supported signing and distribution methods.
- Review every upload before approval. Only accept software the uploader owns or is authorized to distribute. This starter does not scan binaries for malware.
- Do not expose secrets in frontend files.

## 1. Create Cloudflare resources
In Cloudflare dashboard:
1. Create a D1 database named `cpm-files-db`.
2. Create a private R2 bucket named `cpm-files-uploads`.
3. Copy the D1 database ID into `wrangler.toml`.

## 2. Initialize database
Install Node.js and Wrangler on a computer with a terminal, then run from this folder:

```bash
npx wrangler d1 execute cpm-files-db --remote --file=./schema.sql
```

If you use the iPad only, you can still edit/upload the repository in GitHub, but the first D1 setup is easiest from Cloudflare's dashboard/terminal environment.

## 3. Connect Pages to GitHub
1. Push this folder's contents into your `cpm-files` GitHub repository.
2. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
3. Select the repository.
4. Framework preset: None. Build command: leave blank. Build output directory: `public`.
5. Add D1 binding `DB` pointing to `cpm-files-db`.
6. Add R2 binding `FILES` pointing to `cpm-files-uploads`.
7. Deploy.

The Pages Functions in `/functions` are deployed with the Pages project. Direct dashboard upload does not deploy Functions; connect Git or use Wrangler.

## 4. Make your account the Developer
1. Register your own account through the deployed website.
2. In Cloudflare D1 console, run this SQL, replacing the username:

```sql
UPDATE users SET role='developer' WHERE username='YOUR_USERNAME';
```

3. Sign out and sign in again. The Developer badge and review desk will appear.

Never let users choose their own role. Only grant the developer role through the database/admin process.

## 5. Optional email recovery
Configure a Resend account and verify the sender domain/address. In Pages project → Settings → Variables and Secrets, add:
- `RESEND_API_KEY` (secret)
- `MAIL_FROM` (plain variable, e.g. `CPM Files <accounts@your-verified-domain.example>`)

Then redeploy. Recovery emails are only used to send one-time reset codes. Knowing an email address alone does not grant account access.

## 6. Upload review
Users upload APK/IPA files. They remain `pending`. Your Developer account can approve/reject them. Approved apps show in the public catalogue within about 30 seconds; no website redeploy is needed.

## API overview
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/logout`
- `POST /api/auth/recover`
- `POST /api/auth/reset`
- `POST /api/profile`
- `GET /api/apps`
- `POST /api/apps/upload`
- `GET /api/apps/:id/download`
- `GET /api/admin/pending`
- `POST /api/admin/review`

## Before public launch
Add rate limits, abuse reporting, content moderation, upload quotas, file scanning, account deletion/export, recovery email verification, and a clear privacy/terms page. The recovery email in this MVP is not verified at registration; improve that before relying on it for high-value accounts.
