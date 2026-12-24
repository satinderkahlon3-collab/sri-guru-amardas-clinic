# Security Audit Report — Sri Guru Amardass Electropathy Clinic

**Audited Target:** `clinic.html`  
**Audit Date:** 2026-12-24

---

## 1. Security Posture Overview
- **Architecture:** 100% static client-side HTML/CSS/JS. There is **no backend database, no authentication/session cookies, no API keys/secrets in source code, and no file upload or payment processing**.
- **External Links:** Static scan confirmed **0** `target="_blank"` links missing `rel="noopener"`.
- **Form Handling:** Appointment requests are formatted client-side into a `wa.me` URL; no patient data is persisted or transmitted to third-party servers by the site itself.

---

## 2. Security Issues & Hardening Recommendations

### Issue SEC-1: Missing Content Security Policy (CSP) and HTTP Security Headers
- **Component:** Hosting / `<head>` (no CSP, `X-Frame-Options`, `X-Content-Type-Options`, or `Referrer-Policy`)
- **Severity:** Medium
- **Why it matters:** Without a CSP and `X-Content-Type-Options: nosniff` / `Referrer-Policy: strict-origin-when-cross-origin`, the site lacks defense-in-depth against injection or clickjacking when deployed.
- **Recommended solution:** Configure HTTP security headers on the web server/CDN (or add `<meta name="referrer" content="strict-origin-when-cross-origin">` and a CSP allowing `'self'`, `https://fonts.googleapis.com`, and `https://fonts.gstatic.com`).
- **Estimated difficulty:** Easy

### Issue SEC-2: 6 `.innerHTML` Assignments in Client-Side JavaScript
- **Component:** `clinic.html` JS (`card.innerHTML`, `sel.innerHTML`, `row.innerHTML`, `msgBox.innerHTML`, `legalBody.innerHTML`)
- **Severity:** Low
- **Why it matters:** Currently, user-controlled inputs (`name`, `phone`, `email`, `note`) are **not** interpolated into `legalBody`, `card`, or `row`, and `msgBox.innerHTML` only embeds `encodeURIComponent(...)` inside `url`. However, using `.innerHTML` with `url` is a fragile pattern if future edits relax URL encoding.
- **Recommended solution:** Replace `msgBox.innerHTML` with `document.createElement("a")` + `.textContent` so no user-influenced string ever touches `.innerHTML`.
- **Estimated difficulty:** Easy

### Issue SEC-3: Development Server (`python -m http.server`) Used Locally
- **Component:** Local preview (`http://localhost:8080/clinic.html`)
- **Severity:** Info (Local only)
- **Why it matters:** Python's `http.server` is strictly for local development and is not hardened for public internet traffic.
- **Recommended solution:** Never expose `python -m http.server` to production; deploy static files to a production host (Cloudflare Pages, Netlify, Vercel, or Nginx/Apache with HTTPS).
- **Estimated difficulty:** Easy
