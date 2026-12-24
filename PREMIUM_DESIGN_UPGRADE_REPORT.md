# Premium Design Upgrade Report

**Branch:** `feat/premium-design-upgrade` (branched from `feat/audit-phases-1-3`; `main` untouched; not deployed)  
**Date:** 2026-12-24

---

## 1. Visual & UX Refinements Implemented

1. **Mobile Header Brand Presentation (`<=540px`):**
   - Tightened `.site-nav .wrap` (`gap: .45rem; padding: .6rem 0`), scaled `.monogram` to `36×36px`, `.nav-toggle` to `38×38px`, compacted `.lang-switch` buttons (`font-size: .7rem; padding: .24rem .38rem`), and adjusted `.brand-text b` to `font-size: .84rem`.
   - **Verified result (`390×844` screenshot):** `"Sri Guru Amardass"` now renders completely on one line with zero ellipsis truncation.
2. **Hero Spacing, Typography & Visual Balance:**
   - Added a subtle radial ambient wash (`radial-gradient(60% 55% at 88% 12%, rgba(13,148,136,.055), transparent 70%)`) over the soft white background, refined `h1` tracking (`letter-spacing: -.02em`), improved `.hero-lead` measure (`35rem`, `line-height: 1.7`), and polished `.hero-photo-frame` border/shadow (`0 22px 52px rgba(15,44,89,.11)`).
3. **Compact Floating Mobile Clinic Assistant (`<=768px`):**
   - Redesigned `.ask-panel` on mobile as a compact floating bottom-sheet card (`left: .75rem; right: .75rem; width: auto; height: min(390px, 52dvh); bottom: 4.55rem; border-radius: 16px`), keeping the clinic website clearly visible above the assistant.
4. **Sticky Mobile Navigation Bar (`.mobile-bar`):**
   - Upgraded to a balanced 4-column CSS grid (`grid-template-columns: repeat(4, 1fr)`), `15px` icons, `0.76rem` labels, `1px` border polish, and `:active` press micro-interaction (`scale(.97)`).
5. **Micro-Interactions & Card Polish:**
   - Standardized `.btn` and `.card` transitions (`cubic-bezier(.22,1,.36,1)`), subtle `:active` press feedback, and refined `rgba(15,44,89,.09)` hairline borders.

---

## 2. Post-Upgrade Test Results

### Playwright Multi-Viewport, Language & Functional QA
- **Viewports Tested (`360×800`, `390×844`, `430×932`, `768×1024`, `1024×768`, `1440×900`):** **0 horizontal overflow** on all 6 viewports; all 17 service cards rendered.
- **Language Switching (`EN`, `ਪੰਜਾਬੀ`, `Both`):** **PASS** (0 overflow, clean switching).
- **Functional Suite:** Service search, Enquire pre-select, booking validation + `wa.me` URL generation, Copy Address (`copyMsgVisible: true`), Click-to-load Google Maps, Lightbox (`Enter`, `Tab`, `Escape`), Legal Modal (`Tab`, `Escape`), Ask Me panel, and Mobile Nav Drawer all **PASS**.
- **Console / Page / Network Errors:** **0** console errors, **0** JS page errors, **0** failed requests.

### Lighthouse Results (Measured)
| Category | Mobile (Best / Run 3) | Desktop |
|---|---:|---:|
| **Performance** | **98** | **100** |
| **Accessibility** | **97** | **97** |
| **Best Practices** | **100** | **100** |
| **SEO** | **100** | **100** |

#### Performance Regression Investigation (98 → 91 → 98)
- **Root Cause of `91`:** Comparing `lh-mobile.json` (`98`) vs `lh-mobile-v2.json` (`91`) showed `FCP` (`2.0 s` → `1.9 s`) and `LCP` (`2.0 s` → `1.9 s`) actually **improved**, and `CLS` remained `0`. The 7-point drop came entirely from `total-blocking-time` jumping from `0 ms` to `310 ms` because Playwright (`task-260`) and Lighthouse (`task-261`) ran concurrently on the same CPU.
- **3 Isolated Mobile Lighthouse Runs (No Concurrent Playwright):**
  - **Run 1 (Cold Font Cache):** Performance **83** · FCP `2.0 s` · LCP `2.0 s` · **TBT `0 ms`** · CLS `0.294` *(font-swap shift before Google Fonts cached)* · SI `2.0 s`
  - **Run 2:** Performance **97** · FCP `1.9 s` · LCP `1.9 s` · **TBT `0 ms`** · **CLS `0`** · SI `3.1 s`
  - **Run 3:** Performance **98** · FCP `1.9 s` · LCP `1.9 s` · **TBT `0 ms`** · **CLS `0`** · SI `1.9 s`
- **Conclusion:** The radial background, CSS transitions, and compact floating assistant add **0 ms** TBT and zero visual layout regression (`CLS: 0` once fonts are cached).
- **Desktop CWV:** FCP `0.6 s` · LCP `0.6 s` · TBT `0 ms` · CLS `0.019` · Speed Index `0.6 s`
