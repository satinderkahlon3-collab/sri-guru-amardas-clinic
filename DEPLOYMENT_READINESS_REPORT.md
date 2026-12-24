# Deployment Readiness Report

**Approved Branch:** `feat/audit-phases-1-3`  
**Production Branch:** Not merged / not deployed  
**Date:** 2026-12-24

---

## 1. Infrastructure & Readiness Summary

| Layer | Provider | Status | Action Needed Before Launch |
|---|---|---|---|
| **Source Control** | GitHub | Clean working tree on `feat/audit-phases-1-3` (`4f3f4f9`) | Add GitHub `origin` remote (`git remote -v` is currently empty) and push `feat/audit-phases-1-3`. |
| **Hosting & CDN** | Vercel | `vercel.json` configured & valid | Connect GitHub repo in Vercel; optionally add `.vercelignore` for `assets-backup/`, `qa-screenshots/`, `*.md`, and `.zip`. |
| **Backend / DB** | Supabase | **Not required** | Keep static (WhatsApp-first); do not add unnecessary Supabase dependencies. |
| **Domain & DNS** | Hostinger | Waiting for domain name | Point `@` (`A`) and `www` (`CNAME`) to Vercel DNS targets shown in Vercel Dashboard. |

---

## 2. GitHub Repository & Branch Status (Verified)
- **Current branch:** `feat/audit-phases-1-3`
- **Working tree:** Clean (`0` uncommitted changes)
- **Committed history:**
  - `4f3f4f9` — `qa: fix nav, favicon, lightbox img and add FINAL_QA_REPORT`
  - `35e65d0` — `feat: implement audit phases 1-3 (SEO, WebP, a11y, security)`
- **Remote (`git remote -v`):** None configured yet.
- **Note on `main`:** `main` has no commits yet because `git init` was run right before `feat/audit-phases-1-3`.

### Exact GitHub Steps (When Approved)
1. Create an empty repository on GitHub (do not initialize with README).
2. Link remote and push the feature branch for a Vercel Preview Deployment:
   ```bash
   git remote add origin https://github.com/<YOUR-ORG-OR-USER>/<YOUR-REPO>.git
   git push -u origin feat/audit-phases-1-3
   ```
3. Only after verifying the Vercel Preview URL and updating `YOUR-DOMAIN`, create/merge into `main`:
   ```bash
   git checkout -b main
   git push -u origin main
   ```

---

## 3. Vercel Configuration Verification (`vercel.json`)
`vercel.json` is valid JSON and verified for static clinic hosting:
- **Routing (`rewrites`):** `/` → `/index.html` (and `/clinic.html` is also served directly).
- **Security Headers (`/(.*)`):**
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: SAMEORIGIN`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy: camera=(), microphone=(), geolocation=()`
  - `Content-Security-Policy`: `default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; frame-src https://maps.google.com https://www.google.com; connect-src 'self';`
- **Caching (`/assets/(.*)`):** `Cache-Control: public, max-age=31536000, immutable` (plus automatic Vercel Brotli/Gzip compression).
- **Optional `.vercelignore` (Recommended before deploy):** Exclude `assets-backup/`, `qa-screenshots/`, `*.md`, and `sri-guru-amardass-clinic-website.zip` so internal audit files and backups are not publicly served.

---

## 4. Supabase Assessment
- **Is Supabase required?** **No.**
- **Why:** All clinic workflows are static or client-side:
  - Appointment requests validate locally and open WhatsApp (`+91 98768-88747`).
  - The patient queue tracker (`#tracker`) is an interactive demo preview.
  - There is no user authentication, patient database, or server API.
- **Recommendation:** Do **not** provision a Supabase project for launch. Revisit Supabase only if you later build a live reception token board or patient portal.

---

## 5. Remaining `YOUR-DOMAIN` Placeholders (4 Files, 13 Lines)
Replace `YOUR-DOMAIN` with your actual domain once confirmed:
- `index.html`: lines `25`, `29`, `35`, `39`, `72`
- `clinic.html`: lines `25`, `29`, `35`, `39`, `72`
- `robots.txt`: line `5`
- `sitemap.xml`: lines `5`, `11`

---

## 6. Hostinger DNS & Vercel Domain Setup Steps
1. In **Vercel Dashboard** → **Project Settings** → **Domains**, add your domain (e.g., `yourdomain.com` and `www.yourdomain.com`).
2. In **Hostinger hPanel** → **Domains** → **DNS / Nameservers** → **DNS Records**:
   - Delete any default parked `A` / `AAAA` records for `@` and `www`.
   - Add **A record**: Name `@`, Points to `76.76.21.21` (or the exact IP displayed in Vercel), TTL `300`–`3600`.
   - Add **CNAME record**: Name `www`, Points to `cname.vercel-dns.com` (or the exact CNAME displayed in Vercel), TTL `300`–`3600`.
3. Wait for DNS propagation and verify in Vercel that **SSL/TLS Certificate** is issued automatically.

---

## 7. Production Deployment Plan (Awaiting Your Approval)
1. **Confirm your domain name & GitHub repo URL.**
2. **Update `YOUR-DOMAIN`** across `index.html`, `clinic.html`, `robots.txt`, and `sitemap.xml` (and optionally add `.vercelignore`).
3. **Push `feat/audit-phases-1-3` to GitHub** and verify on a **Vercel Preview URL**.
4. **Approve & merge to `main`** to trigger Vercel Production Deployment.
5. **Configure Hostinger DNS** to point to Vercel and verify HTTPS, headers, `robots.txt`, `sitemap.xml`, and WhatsApp Open Graph preview.
