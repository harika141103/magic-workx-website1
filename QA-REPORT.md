# Magic Workx — V4 responsive verification
29 December 2026 (IST)

## Scope and outcome
Single existing website. The V3 HTML is byte-for-byte unchanged; responsive improvements are in the actual shared style.css and app.js. No mobile-only routes, duplicated page, separate mobile template, or device redirect.

## Changes in production code
- Mobile/tablet menu activates at <=900px and shares the same links and content; short landscape menus scroll within the viewport. Desktop nav returns above 900px. No-JavaScript navigation is non-sticky on compact screens so it does not obscure the page.
- Service groups use one column <=560px; two columns with the third service spanning the row from 561px to 900px; three columns above 900px.
- Hero typography, buttons, image framing, section padding and container widths adapt to viewport size. Primary/secondary hero actions stack on narrow phones.
- Portfolio is single-column <=640px; layered editorial/tablet layouts adapt above that. Filters form two accessible columns on narrow phones.
- Contact form uses one column <=640px and two columns for name/company above 640px; inputs are at least 16px to avoid common mobile auto-zoom, long text wraps, and enquiry preview actions fit.
- Modal fits viewport height with vh/dvh fallback, sticky close control, responsive image/copy layout and synchronized focus restoration. Footer links meet 44px touch target height.
- Flow and scroll remain responsive without globally hiding horizontal overflow. Reduced-motion preferences remain supported.

## Actual Chromium responsive regression
Method: used managed browser preview of the original site's source; a single same-origin iframe resized to each specified CSS-pixel viewport and exercised real DOM interactions and measured actual layout geometry. First run: 554/563 assertions passed; nine intermittent focus restoration failures on modal close. Production code repaired synchronous focus restoration and preventing obsolete close events from affecting new dialogs. Full second run: **563/563 assertions passed; 0 failures; 22/22 viewports passed.**

| Viewport (CSS px) | Assertions passed |
|---|---:|
| 320 x 568 | 45/45 |
| 360 x 800 | 24/24 |
| 375 x 667 | 24/24 |
| 390 x 844 | 24/24 |
| 430 x 932 | 24/24 |
| 540 x 720 | 24/24 |
| 560 x 720 | 24/24 |
| 561 x 800 | 24/24 |
| 640 x 800 | 24/24 |
| 641 x 800 | 24/24 |
| 768 x 1024 | 45/45 |
| 820 x 1180 | 24/24 |
| 844 x 390 | 24/24 |
| 900 x 600 | 24/24 |
| 901 x 600 | 20/20 |
| 950 x 768 | 20/20 |
| 951 x 768 | 20/20 |
| 1024 x 768 | 20/20 |
| 1280 x 720 | 20/20 |
| 1440 x 900 | 41/41 |
| 1920 x 1080 | 20/20 |
| 568 x 320 | 24/24 |
| **Total** | **563/563** |

Checks: actual iframe viewport, page horizontal overflow, section/component clipping, identical content and tagline, touch target heights, navigation breakpoint, service/form columns, responsive menu fit/scroll/Escape, service disclosure and CTA selection, portfolio filtering, modal viewport fit, modal close reachability and focus restoration, required form fields, long unbroken/Unicode message layout, exact WhatsApp URL and optional company omission, edit-details state preservation, and runtime errors during interaction.
All six service disclosures, all four filters and all three modals exercised at 320, 768 and 1440 widths; at remaining widths a representative service, filter and modal exercised.
Visually inspected the 390px mobile hero and 768px tablet hero, plus existing desktop browser baseline. Desktop and tablet/mobile geometry checked by second run.

## Additional checks
- 12/12 Node enquiry tests passed; JS syntax checks passed.
- 51 unique IDs, all 33 internal anchors valid, every referenced local asset present, all labels/ARIA ID references valid.
- Original V3 HTML unchanged (same content and approved links). Original logo byte-for-byte identical; SHA-256 4c4d57f0da6ed56914b409374101c900182cbdf78f83096c8ffb8da756c9bdf2.
- Six services, three labelled illustrative portfolio concepts, Srikakulam location, approved contact values, exact tagline preserved.
- Hosting archive and offline preview generated from refined source. No QA harness included in deployable website root.
- No WhatsApp message was sent.

## Limits and deployment
Tests are actual Chromium browser rendering at simulated viewport sizes, not physical-device or Safari/Firefox testing. Actual WhatsApp app handoff, external email/phone delivery and final production deployment were not executed. Before public launch, verify approved domain, HTTPS, native Safari/iOS and Android Chrome on physical devices, and real app handoff without sending a test message to the company unless authorized. Previous Site source synchronization was blocked by TLS; this deliverable contains the fully revised, verified local project code and downloadable files, not a deployed live version.

The V3 external-review concerns about needing authentic client case studies and team photography remain; no invented claims were added. The V3 provisional responsiveness verification has now been completed in Chromium.
