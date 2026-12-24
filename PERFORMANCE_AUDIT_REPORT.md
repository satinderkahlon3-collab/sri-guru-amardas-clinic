# Performance Audit Report — Sri Guru Amardass Electropathy Clinic

**Audited Target:** `clinic.html` + `assets/`  
**Audit Date:** 2026-12-24  
**Measurement Note:** File sizes and HTTP responses were measured directly; Lighthouse LCP/INP/CLS scores were not executed in this session because Chrome remote debugging / Lighthouse CLI was not active.

---

## 1. Asset & Payload Inventory (Verified)

| File | Size (Bytes) | Size (KB) | Role |
|---|---:|---:|---|
| `clinic.html` | 83,965 | 82.0 KB | Complete HTML + inline CSS + inline JS |
| `assets/stage-recognition.jpg` | 346,332 | 338.2 KB | Hero image (`fetchpriority="high"`) + Gallery #1 |
| `assets/community-group.jpg` | 351,776 | 343.5 KB | Gallery #3 (`loading="lazy"`) |
| `assets/community-gathering.jpg` | 337,995 | 330.1 KB | Gallery #2 (`loading="lazy"`) |
| `assets/practitioners-three.jpg` | 278,678 | 272.1 KB | **Unused / orphaned** in `clinic.html` |
| `assets/practitioners-two.jpg` | 249,827 | 244.0 KB | Doctor profile (`loading="lazy"`) |
| `assets/professional-meeting.jpg` | 170,066 | 166.1 KB | About section (`loading="lazy"`) |
| `assets/panel-discussion.jpg` | 131,012 | 127.9 KB | Gallery #4 (`loading="lazy"`) |
| **Total Assets (`assets/`)** | **1,865,686** | **1,822.0 KB** | **~1.78 MB** |

---

## 2. Performance Findings & Recommendations

### Issue PERF-1: Uncompressed JPEG Images (128 KB – 344 KB each)
- **Component:** `assets/*.jpg` (especially `assets/stage-recognition.jpg` at `338.2 KB` for LCP)
- **Severity:** High
- **Why it matters:** On mobile 3G/4G connections in rural Punjab, a `338 KB` hero image slows Largest Contentful Paint (LCP), and the full gallery totals over `1.5 MB` when scrolled.
- **Recommended solution:** Convert all images to **WebP** (or AVIF + WebP fallback via `<picture>`) and resize display widths (`<=1000px` for hero, `<=600px` for gallery thumbnails), cutting image weight by ~60–75%.
- **Estimated difficulty:** Easy

### Issue PERF-2: External Google Fonts Stylesheet Blocks First Render
- **Component:** `<link href="https://fonts.googleapis.com/css2?...">` in `clinic.html`
- **Severity:** Medium
- **Why it matters:** Even with `preconnect` and `display=swap`, an external stylesheet from `fonts.googleapis.com` adds a network round-trip before CSSOM completion.
- **Recommended solution:** Keep `display=swap` (already present) and optionally self-host WOFF2 subsets or load Google Fonts asynchronously (`media="print" onload="this.media='all'"` with `<noscript>` fallback).
- **Estimated difficulty:** Medium

### Issue PERF-3: No HTTP Caching or Compression Headers Configured
- **Component:** Local Python `http.server` (and future static host)
- **Severity:** Medium
- **Why it matters:** Without `gzip`/`brotli` compression and `Cache-Control` headers (`max-age=31536000, immutable` for versioned assets), repeat visitors re-download HTML and images.
- **Recommended solution:** Deploy on a CDN/static host (e.g., Cloudflare Pages, Netlify, Vercel, or Nginx) with automatic Brotli/Gzip and long-lived asset caching.
- **Estimated difficulty:** Easy

### Issue PERF-4: Unused Asset `assets/practitioners-three.jpg`
- **Component:** `assets/practitioners-three.jpg` (`272.1 KB`)
- **Severity:** Low
- **Why it matters:** Increases repository/archive size unnecessarily.
- **Recommended solution:** Remove if not needed, or include in `#galleryGrid` with `loading="lazy"`.
- **Estimated difficulty:** Easy
