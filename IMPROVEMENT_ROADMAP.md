# Improvement Roadmap — Sri Guru Amardass Electropathy Clinic

**Audited Target:** `clinic.html`  
**Audit Date:** 2026-12-24  
**Goal:** Prioritized, non-destructive action plan to take the website from `8.0 / 10` to `9.5+ / 10` before and after domain launch.

---

## PHASE 1: Critical Issues (Before Public Launch)
1. **Create `index.html` entry point** (copy/rename `clinic.html` to `index.html` or configure root rewrite) so `https://YOUR-DOMAIN/` resolves cleanly without a 404. *(SEO-1 — High)*
2. **Fix the `ਪੰਜਾਬੀ` language toggle (`data-lang="pa"`)**: either add `.en-only` spans to English-only blocks or simplify the toggle to `Both | English` until full Punjabi body copy is added. *(FN-1 — Medium)*
3. **Configure live domain SEO metadata**: uncomment `<link rel="canonical">`, add `og:url`, update `og:image` / `twitter:image` to absolute `https://` URLs, and add `robots.txt` + `sitemap.xml`. *(SEO-2, SEO-3 — Medium)*

## PHASE 2: Design & User Experience Improvements
4. **Fix doctor portrait framing**: add `object-position: center 20%` (or adjust aspect ratio) on `#doctors .doctor-card img` (`assets/practitioners-two.jpg`) so faces/turbans have generous headroom. *(UI-2 — Medium)*
5. **Resolve unused asset**: either add `assets/practitioners-three.jpg` to `#galleryGrid` or remove it from `assets/`. *(UI-1 — Low)*
6. **Add keyboard `Tab` focus trap** inside `#lightbox`, `#legalModal`, and `#askPanel` for full WCAG modal compliance. *(UI-4 — Medium)*
7. **Improve `copyAddress` & `istNow()` resilience**: add `execCommand` fallback for non-HTTPS contexts and use `Intl.DateTimeFormat().formatToParts()` for IST calculations. *(FN-2, FN-3 — Low)*

## PHASE 3: SEO & Performance Improvements
8. **Convert `assets/*.jpg` to WebP** (and resize to display dimensions) to cut image payload by ~60–75% and boost mobile LCP. *(PERF-1 — High)*
9. **Expand JSON-LD `availableService`** to list all 17 clinic care areas and add a `<noscript>` fallback for `#condGrid`. *(SEO-4, UI-3 — Low)*
10. **Add HTTP security & caching headers** (`CSP`, `Referrer-Policy`, `X-Content-Type-Options`, Brotli/Gzip, `Cache-Control`) at hosting/CDN level, and replace `msgBox.innerHTML` with DOM node creation. *(SEC-1, SEC-2, PERF-3 — Medium)*

## PHASE 4: Advanced Features & Premium Enhancements
11. **Embed an interactive Google Maps card** in `#contact` (lazy-loaded `<iframe>` or static map preview with click-to-load) for faster directions.
12. **Add verified patient review excerpts** once more Google Business Profile reviews are collected (with patient permission and verbatim text).
13. **Optional serverless form notification**: pair the WhatsApp flow with an email/CRM webhook (e.g., Web3Forms / Formspree / clinic backend) for patients who prefer email/callback without WhatsApp.

## PHASE 5: Long-Term Growth Opportunities
14. **Google Business Profile optimization**: keep both Jamalpur and Shahbajpur (Branch No. 02) profiles synced with exact NAP (Name, Address, Phone), seasonal hours, and clinic photos.
15. **Multilingual health education articles** (e.g., Electropathy FAQs, Diabetes & Kidney lifestyle tips in English & Punjabi) to capture local organic search traffic across Tarn Taran and Amritsar districts.
16. **Live clinic token board integration**: connect `#tracker` to a lightweight clinic reception dashboard (e.g., Firebase / Supabase) so patients can see real-time queue numbers from home.
