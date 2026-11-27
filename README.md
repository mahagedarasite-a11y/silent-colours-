# Silent Colours — site + admin panel (Cloudflare Pages + KV)

- `/` – the public site (content loaded from KV)
- `/admin` – login + admin panel (texts, portfolio, experience, steps, reviews, contact/links, images, backup)

## Deploy (Cloudflare Pages)
1. Upload this folder to your GitHub repo (replace the old files) and connect it to Pages.
   **Build command:** *(none)* · **Build output directory:** `public`
   (Pages automatically picks up the `functions/` folder.)
2. **Create a KV namespace**: Workers & Pages → KV → Create (any name, e.g. `silent-colours`).
3. Pages project → **Settings → Bindings (Functions) → Add → KV namespace**
   Variable name **`SC_KV`** → choose your namespace. Add it for *Production* (and Preview if you use it).
4. Pages project → **Settings → Variables and Secrets** → add a **Secret**
   `ADMIN_PASSWORD` = a long temporary password (optional `ADMIN_USER`, default `admin`).
5. Redeploy (Deployments → Retry / push a commit).
6. Open `/admin`, sign in with `admin` + that password, then go to **Security** and set your own
   username/password. It is stored (salted PBKDF2-SHA256 hash) in KV; the env password is then ignored.

### Forgot the password?
In the KV namespace delete the key `auth:admin`. The `ADMIN_PASSWORD` secret works again.

## How it is secured
- Passwords: PBKDF2-SHA256 (100k iterations, random salt), constant-time compare.
- Sessions: random 256-bit token, only its hash stored in KV with expiry; cookie is HttpOnly, Secure, SameSite=Strict.
- CSRF token + Origin check on every change request. Password change signs out all other devices.
- 5 wrong logins → that IP is locked for 15 min. (Optionally add a Cloudflare WAF rate-limit rule on `/api/admin/login`.)
- Everything saved is re-validated on the server; uploads are type-sniffed (JPEG/PNG/WebP/GIF, ≤6 MB). CSP forbids inline scripts.
- Optional extra layer: protect `/admin*` and `/api/admin/*` with Cloudflare Access.

## KV layout
`content` (site JSON) · `content:prev` (previous version) · `img:<id>` (uploaded images) · `auth:admin` · `sess:*` · `rl:*`

## Local test
`npm install && npm run dev` → http://localhost:8788/admin (password `change-me-now`)
