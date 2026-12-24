# Website Audit Report — Sri Guru Amardass Electropathy Clinic

**Audited Target:** `clinic.html` (served locally at `http://localhost:8080/clinic.html`)  
**Audit Date:** 2026-12-24  
**Mode:** Read-Only Audit (no production files modified)

---

## 1. Executive Summary & Scoring System

| # | Category | Score (/10) | Key Basis |
|---|---|---:|---|
| 1 | UI/UX Design | **8.5 / 10** | Cohesive medical blue/teal palette, clean card hierarchy, language toggle (`Both / EN / ਪੰਜਾਬੀ`), clear CTA contrast. |
| 2 | Responsiveness | **8.5 / 10** | Well-structured breakpoints (`1024px`, `768px`, `540px`), mobile drawer, sticky bottom action bar. *(Live multi-viewport render not executed—see Section 5.)* |
| 3 | Functionality | **8.0 / 10** | Working IST hours logic, search filter, WhatsApp booking validation, modals, and FAQ accordion; demo queue & chatbot are client-side only. |
| 4 | SEO | **7.5 / 10** | Strong JSON-LD (`MedicalClinic`, `Person`, `FAQPage`, `AggregateRating`), good meta tags; missing `index.html`, `robots.txt`, `sitemap.xml`, and live `canonical`/`og:url`. |
| 5 | Performance | **7.5 / 10** | `clinic.html` is lean (`83,965` bytes), lazy loading enabled; unoptimized `.jpg` assets total `1.78 MB` and Google Fonts CSS is external. |
| 6 | Security | **8.0 / 10** | Static architecture (no DB/SQLi surface), `rel="noopener"` on all external links; lacks CSP/security headers (hosting-level) and uses 6 `.innerHTML` calls. |
| 7 | Accessibility | **8.0 / 10** | Skip link, `lang="pa"`, `aria-modal="true"`, focus return, `prefers-reduced-motion`; lacks modal `Tab` focus trapping and high-contrast audit in live browser. |
| 8 | Code Quality | **8.0 / 10** | Clean vanilla HTML/CSS/JS with zero external JS dependencies; minor fragility in `istNow()` date parsing and orphaned `assets/practitioners-three.jpg`. |
| 9 | Conversion Optimization | **8.0 / 10** | Clear `tel:`, `wa.me`, and validated WhatsApp appointment request flow; lacks real patient quote excerpts and clinic email/SMS fallback. |
| 10 | **Overall Professional Quality** | **8.0 / 10** | **Ready for initial customer launch** as a local informational & WhatsApp-enquiry clinic site once `index.html` and domain SEO files are added. |

---

## 2. UI/UX & Design Audit Findings (Verified from Source)

### Strengths
- **Color & Contrast:** Deep medical blue (`#0f2c59`), clinical teal (`#0d9488`), and neutral light surfaces (`#f8fafc`, `#ffffff`) establish strong medical trust.
- **Typography:** `Fraunces` display headings + `Plus Jakarta Sans` UI + `Noto Sans Gurmukhi` for Punjabi script, with fluid `clamp()` heading sizes.
- **Bilingual Experience:** `Both / EN / ਪੰਜਾਬੀ` toggle in `.lang-switch` prevents visual overcrowding while preserving full bilingual accessibility.
- **Mobile Ergonomics:** Sticky `.mobile-bar` (`Call`, `WhatsApp`, `Book`, `Ask Me`) + slide-down `#mobileNav` drawer on `<=1024px`.

### Issues Identified

#### Issue UI-1: Unused / Orphaned Image Asset in `assets/`
- **Component:** `assets/practitioners-three.jpg` (`278,678` bytes)
- **Severity:** Low
- **Why it matters:** Unused assets add weight to deployment packages (`sri-guru-amardass-clinic-website.zip`) without benefiting visitors.
- **Recommended solution:** Either add it to `#galleryGrid` (with descriptive `alt` text and `loading="lazy"`) or remove it from `assets/`.
- **Estimated difficulty:** Easy

#### Issue UI-2: Doctor Profile Photo Aspect Ratio Mismatch
- **Component:** `#doctors .doctor-card img` (`assets/practitioners-two.jpg`, `960x1280` portrait)
- **Severity:** Medium
- **Why it matters:** `.doctor-card img` forces `aspect-ratio: 4/3.3` (landscape) on a portrait (`960x1280`) photo without `object-position: top`, risking cropping near the top of heads.
- **Recommended solution:** Set `object-position: center 20%` (or use `aspect-ratio: 4/4.2`) on `.doctor-card img`.
- **Estimated difficulty:** Easy

#### Issue UI-3: Service Cards Injected Only via JavaScript
- **Component:** `#condGrid` in `#services`
- **Severity:** Low
- **Why it matters:** All 17 care area cards are rendered by JS at runtime; if JS fails or is blocked, `#services` appears empty.
- **Recommended solution:** Optionally render core service cards in static HTML or add a `<noscript>` fallback list.
- **Estimated difficulty:** Medium

#### Issue UI-4: Modal Focus Trap Missing for Keyboard Users
- **Component:** `#lightbox`, `#legalModal`, `#askPanel`
- **Severity:** Medium
- **Why it matters:** While `aria-modal="true"` and `Escape` focus-restoration are implemented, pressing `Tab` repeatedly can move focus behind the open modal.
- **Recommended solution:** Add a lightweight `Tab` / `Shift+Tab` focus-trap helper for open modals.
- **Estimated difficulty:** Medium

---

## 3. Cross-Device & Competitor-Level Review

### Competitor Comparison
- **What looks premium:** Cohesive medical palette, clean spacing, authentic clinic photography, real Google Maps 5.0/5 badge, interactive care-area search, and honest non-exaggerated medical copy.
- **What feels slightly basic compared to enterprise clinics:** No embedded interactive map preview (links out to Google Maps), no individual patient review quotes (only the 5.0/5 summary), and no automated calendar slot backend (uses WhatsApp request workflow).

### Cross-Device Testing Status
- **Verified from CSS:** Media queries explicitly target `<=1024px`, `<=768px`, and `<=540px`, covering `360px`, `390px`, `430px`, `768px`, `1024px`, `1366px`, `1440px`, and `1920px` with `min-width: 0` / fluid `.wrap` (`min(1180px, 92%)`).
- **Not Tested in Live Browser:** Visual pixel-by-pixel rendering in Chrome DevTools at each viewport and Lighthouse runs could not be executed in this audit because Chrome remote debugging was not active.
