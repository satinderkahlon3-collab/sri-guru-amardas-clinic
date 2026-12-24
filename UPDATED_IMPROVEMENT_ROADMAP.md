# Updated Improvement Roadmap

**Branch:** `feat/audit-phases-1-3`  
**Date:** 2026-12-24

---

## Completed (Phases 1–3)
- [x] **Phase 1:** Added `index.html`, `robots.txt`, `sitemap.xml`, `canonical`, `og:url`, absolute `og:image`/`twitter:image` placeholders, and 17-service JSON-LD.
- [x] **Phase 2:** Fixed `Both | EN | ਪੰਜਾਬੀ` language toggle, adjusted doctor portrait `object-position: center 20%`, added modal `Tab` focus trapping, added `<noscript>` service list + `#fName` focus on enquire, and added click-to-load Google Maps.
- [x] **Phase 3:** Backed up original `.jpg` files to `assets-backup/`, converted used assets to `.webp` (`55.7%` size reduction), removed unused `practitioners-three.jpg` from `assets/`, replaced dynamic `.innerHTML` in form/legal modals, hardened `istNow()` and `copyAddress`, and added `_headers` + `vercel.json` security/cache configs.

## Remaining Before Domain Launch
- [ ] Replace `YOUR-DOMAIN` with your live domain in `index.html`, `clinic.html`, `robots.txt`, and `sitemap.xml`.
- [ ] Run a live Chrome DevTools responsive check (`360px`–`1440px`) and Lighthouse audit.
- [ ] Merge `feat/audit-phases-1-3` into `main` after your approval and deploy to an HTTPS static host (Cloudflare Pages, Netlify, or Vercel).

## Future Phases (Phases 4–5 — Optional)
- [ ] Add verified Google Business Profile review quotes once more reviews are received.
- [ ] Optional serverless email/CRM webhook alongside WhatsApp booking.
- [ ] Live reception token board backend integration (replacing the interactive demo).
