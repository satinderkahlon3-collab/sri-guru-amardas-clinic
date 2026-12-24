# Functionality Test Report — Sri Guru Amardass Electropathy Clinic

**Audited Target:** `clinic.html` (`http://localhost:8080/clinic.html`)  
**Audit Date:** 2026-12-24  
**Scope:** Static code inspection + HTTP endpoint verification (live browser click-testing not executed; no real WhatsApp/phone calls triggered).

---

## 1. Interactive Element Matrix

| Element / Journey | Implementation | Verification Status | Notes |
|---|---|---|---|
| Local HTTP Serving (`clinic.html` + 7 `assets/*.jpg`) | Python HTTP server on `:8080` | **Verified (HTTP 200)** | All 8 URLs returned `200 OK`. |
| Navigation Links (`#top`, `#about`, `#services`, `#doctors`, `#testimonials`, `#contact`, `#appointment`) | Smooth-scroll anchor links | **Verified in HTML** | All target IDs exist in DOM. |
| Mobile Drawer (`#navToggle`, `#mobileNav`) | Toggles `.open` & `aria-expanded` | **Verified in JS** | Auto-closes on link click. |
| Language Switcher (`.lang-switch`) | Toggles `body.lang-en` / `body.lang-pa` | **Verified in JS** | Updates `.pa` / `.pa-sub` / `.en-only` visibility. |
| Live IST Clinic Hours (`openStatus()`) | `Asia/Kolkata` + Apr–Sep / Oct–Mar | **Verified in JS** | Updates `#openDot`, `#openText`, `#trackerSession`. |
| Care Areas Search (`#condSearch`) | Filters 17 conditions + `#condEmpty` | **Verified in JS** | Searches English, Gurmukhi, and Romanized terms. |
| Enquire / Book Links (`.service-link`) | Scrolls to `#appointment` & sets `#fConcern` | **Verified in JS** | Pre-selects matching `<option>`. |
| Patient Tracker Demo (`#addToken`, `#nextPatient`, `#resetQueue`) | Client-side array state | **Verified in JS** | Clearly labeled `Interactive Demo · Sample Tokens Only`. |
| Appointment Request Form (`#bookForm`) | Validates Name, 10-digit Phone, Email, Sun/Mon off, past dates; opens `wa.me` | **Verified in JS** | Duplicate-click lock (`3s`); never fakes server confirmation. |
| Gallery Lightbox (`#galleryGrid` -> `#lightbox`) | Click + `Enter`/`Space` + `Escape` | **Verified in JS** | Restores focus to opener on close. |
| Legal Modals (`Privacy Policy`, `Terms & Conditions`) | `#legalModal` | **Verified in JS** | Opens/closes with `Escape` and focus return. |
| Click-to-Call (`tel:+919876888747`, `tel:+918511370620`) | Standard `tel:` URIs | **Verified in HTML** | Present in topbar, hero, doctor, FAQ, contact, footer, mobile bar. |
| External Links (Google Maps, Justdial, Instagram) | `target="_blank" rel="noopener"` | **Verified in HTML** | 0 links missing `rel="noopener"`. |

---

## 2. Functionality Issues Found

### Issue FN-1: `.en-only` Class Defined in CSS Language Toggle but Unused in HTML
- **Component:** `body.lang-pa .en-only` in CSS vs. HTML body
- **Severity:** Medium
- **Why it matters:** Selecting **ਪੰਜਾਬੀ** (`data-lang="pa"`) hides `.pa`? No, it's supposed to hide English-only blocks (`.en-only`), but `.en-only` is not applied to English headings/paragraphs, so clicking **ਪੰਜਾਬੀ** currently has no visible effect.
- **Recommended solution:** Either apply `.en-only` to English-only text spans or make the toggle switch between `Both` and `English Only` (`Both | EN`) until full Punjabi translations exist for every section.
- **Estimated difficulty:** Easy

### Issue FN-2: `istNow()` Uses Locale String Re-Parsing
- **Component:** `function istNow()` in `clinic.html`
- **Severity:** Low
- **Why it matters:** `new Date(new Date().toLocaleString("en-US",{timeZone:"Asia/Kolkata"}))` relies on browser parsing of `en-US` date strings, which can behave inconsistently in non-standard JS engines.
- **Recommended solution:** Use `Intl.DateTimeFormat("en-CA", { timeZone: "Asia/Kolkata", ... }).formatToParts(new Date())` for deterministic IST year/month/day/hour/minute extraction.
- **Estimated difficulty:** Easy

### Issue FN-3: `copyAddress` Has No Legacy Fallback or Error Message
- **Component:** `#copyAddress` click handler
- **Severity:** Low
- **Why it matters:** On non-HTTPS origins (other than `localhost`) or older browsers where `navigator.clipboard` is undefined, clicking **Copy Address** silently does nothing.
- **Recommended solution:** Add a `document.execCommand("copy")` fallback or display the address text with a "Press Ctrl+C to copy" fallback message.
- **Estimated difficulty:** Easy

### Issue FN-4: No Real Backend / Email / Payment Gateway
- **Component:** `#bookForm`
- **Severity:** Info (Expected for static site)
- **Why it matters:** Email is optional in the form and is included in the WhatsApp message text rather than sent via SMTP/API. No payment gateway or login exists (appropriate for an informational clinic site).
- **Recommended solution:** If automated SMS/email confirmations are needed later, connect `#bookForm` to a serverless form endpoint (e.g., Formspree, Resend, or a clinic backend).
- **Estimated difficulty:** Medium
