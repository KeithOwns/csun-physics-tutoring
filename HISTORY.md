# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added
- Added universal PNG/JPEG social & browser icon assets (`favicon.png`, `apple-touch-icon.png`, `og-banner.jpg`), branded Navy & Gold `404.html` fallback page, and `noindex` directives on printable flyer HTML templates so search engines only index `jarheadtutor.com/`.
- Added local SEO foundations to `index.html` (`canonical` link, `og:image:width`/`height`/`alt`, JSON-LD `EducationalOrganization` + `FAQPage` structured data), native FormSubmit `_honey` anti-spam field, mobile `autocomplete` attributes, plus `robots.txt` and `sitemap.xml`.
- Created `MORNING_LAUNCH_KIT.md` in `G:\My Drive\Tutoring\Business\` with copy-paste Nextdoor Business Page & Spring post copy, SMS lead/review templates, Google Business Profile setup block, and print/post checklist.
- Refreshed printable flyers to the Navy & Gold brand (`Math_Physics_Logo.webp`, `(323) 364-4408`) and compiled print-ready 8.5" x 11" PDFs for CSUN (`flyer.html` / `CSUN_PHYS_100_Tutoring_Flyer_Keith-v8.pdf`, QR to `?school=csun`) and Northridge/Granada Hills/Porter Ranch High School (`flyer-highschool.html` / `Northridge_HighSchool_Tutoring_Flyer-v2.pdf`, QR to `?school=hs`).
- Added a "Meet Your Tutor" bio card featuring an optimized portrait (`keith_profile.jpg`) and verified credentials alongside a 4-question accessible FAQ accordion (`<details>`/`<summary>`).

### Changed
- Reordered `index.html` layout to place the New Student Intake Form right beneath the hero banner for immediate conversion and moved the Meet Your Tutor section (`Keith Tibbitts`) to the bottom above the footer.
- Updated all public phone links and flyer contact tabs to `(323) 364-4408` and public email links/footer to `ktibbitts@duck.com` (keeping verified FormSubmit delivery intact).
- Updated `README.md` to match the current Navy & Gold brand, `C:\Dev\csun-physics-tutoring` repo, v8/v2 flyers, and updated contact channels.
- Applied the JarHead Tutor navy-and-gold visual brand refresh to `index.html` using `Math_Physics_Logo.webp` (header, footer, favicon, and touch icon) and `Math_Physics_Banner.webp` (clean framed hero banner and OpenGraph/Twitter image) over a subtle off-white graph-paper background.
- Added dedicated **Subjects Taught** (Physics/AP Physics, Calculus AB/BC, Geometry & Algebra 1/2, Chemistry), equal-weight **Session Options** (Online Live Whiteboard vs. In-Person Northridge/CSUN), and **Credentials & Trust Signals** sections (B.S. in Physics, CA high school teaching experience, U.S. Marine Corps veteran, Northridge/CSUN local neighbor).
- Created `WYZANT_TUTORING_OPERATIONS_SEP_2026.md` documenting 20 active student outreach pitch templates, Wyzant profile/top-subject optimization, ASVAB Marine veteran qualification copy, and IB Chemistry organic reaction pathways.
- Archived raw strategy session export in `docs/Tutoring_Biz_Progress_Sep_2026.pdf`.
- Compiled print-ready 8.5" x 11" PDF flyer v7 (`CSUN_PHYS_100_Tutoring_Flyer_Keith-v7.pdf`) with `JarHeadTutor.com` apex domain, dynamic QR code, and tear-off contact tabs.

### Changed
- Updated `README.md` with complete documentation for `JarHeadTutor.com` apex domain, multi-campus query parameters, lead delivery options, and Wyzant operations guides.
- Added 3-button sticky action bar (Text, Call, Book) locked to mobile viewports for frictionless one-thumb contact.
- Added Trust & Clarity reassurance strip highlighting Marine Veteran background, rapid 15–30 min response time, and 100% clarity guarantee.
- Added direct email contact buttons to urgent contact banner and dynamically generated pre-filled `mailto:` draft button in intake submission confirmation.
- Added prominent high-conversion urgent direct-contact banner to `index.html` with one-tap SMS text and call buttons for immediate student reach.
- Connected zero-setup FormSubmit endpoint to intake form in `index.html` sending lead details directly to Keith's email address upon submission.
- Added mobile browser theme-color and status bar meta styling to `index.html` seamlessly matching the dark slate theme.
- Added inline SVG atom favicon (`⚛️`) to `index.html`, eliminating 404 favicon requests and establishing visual tab/bookmark branding.
- Added OpenGraph and Twitter Card social sharing meta tags to `index.html` for rich visual preview cards when sharing links via SMS, iMessage, WhatsApp, and social platforms.
- Added dynamic multi-campus targeting to `index.html` supporting CSUN, Pierce College, LA Valley College, LA Mission College, College of the Canyons, UCLA, and Moorpark College.
- Added URL query parameter detection (`?school=pierce`, `?school=ucla`, `?school=lavc`, etc.) to automatically customize page header, courses, and instructor options.
- Added sticky mobile quick-action bar with one-tap SMS text and smooth-scroll session booking.
- Added session format selection (Flexible, Online Zoom Whiteboard, In-Person).
- Created responsive CSUN Physics Tutoring landing page (`index.html`) with student intake form, instructor suggestions, focus radio toggles, and direct call/text fallbacks.
- Added printable 8.5" x 11" flyer template (`flyer.html`) with tear-off tabs and dynamic QR code linking to GitHub Pages.
- Added compiled 8.5" x 11" print-ready PDF flyer (`CSUN_PHYS_100_Tutoring_Flyer_Keith-v3.pdf`).
- Added Google Apps Script webhook integration (`google-apps-script.js` and `SETUP_LEADS_WEBHOOK.md`) for direct Google Sheets logging and instant email alerts.
- Added custom domain configuration (`CNAME` and `DNS_SETUP.md`) for `www.jarheadtutor.com`.
- Added client-side phone number formatting, form validation, anti-spam honeypot, and local storage submission backup.

### Changed
- Set canonical custom domain to apex `jarheadtutor.com` in `CNAME` and updated flyer QR code destination, bypassing IPv6 CNAME lookups on local Wi-Fi networks.
- Expanded Google Apps Script webhook logging and instant email alerts (`google-apps-script.js` and `SETUP_LEADS_WEBHOOK.md`) to capture Campus and Session Format across 10 spreadsheet columns.
- Broadened website title and meta descriptions for multi-campus and online physics coaching reach across the San Fernando Valley and Los Angeles.
- Updated intake form contact section on `index.html` to allow prospective students to enter cell, email, or both, with helper text and validation requiring at least one contact method.
- Tailored submission confirmation messaging to reflect whether the student provided a phone number, email address, or both.
- Updated Google Apps Script webhook notification (`google-apps-script.js` and `SETUP_LEADS_WEBHOOK.md`) to dynamically render quick actions for call, text, or email based on student input.
- Realigned flyer contact banner into a balanced 3-column layout (Phone, Website, QR code) with vertical dividers, eliminating dead space and typography inconsistencies.
- Restored original clean white-card landing page design with high contrast, legible typography, and streamlined layout.
- Migrated student intake channel from printed personal email to web form.
- Updated flyer collateral (`flyer.html` and `CSUN_PHYS_100_Tutoring_Flyer_Keith-v3.pdf`) to feature `JarHeadTutor.com` in contact banner, QR code, and tear-off tabs.

### Fixed
- Updated static and dynamic intake form confirmation messages in `index.html` to cover both online whiteboard sessions and in-person meetups near Northridge/CSUN, removing the misleading "in-person meeting" wording.
- Prevented default hero availability badge copy from being overwritten on initial page load when no `?school=`/`?campus=` query parameter is supplied.
- Fixed silent form submission drop-off by replacing dummy endpoint with FormSubmit direct email delivery to Keith, ensuring leads are captured on desktop and mobile.
- Fixed form reset display state and enabled automatic iOS URL query delimiter adjustment for all static SMS links.
- Restored dynamic pre-filled SMS text message body on intake form submission with cross-platform iOS and Android delimiter support, and added automatic Messages app launch on mobile devices.
- Fixed undefined `body` variable reference in `google-apps-script.js` and `SETUP_LEADS_WEBHOOK.md` lead notification formatting.
- Converted Google Fonts stylesheet in `index.html` to asynchronous preloaded loading with immediate system font fallback, eliminating render-blocking blank white screen hangs on congested or restricted mobile/Wi-Fi networks.
- Expanded `DNS_SETUP.md` with complete GitHub Pages dual-stack DNS configuration, adding four IPv6 `AAAA` records and verifying all four IPv4 `A` records for apex domain resilience.
- Fixed SMS text functionality across `index.html` by replacing erroneous `tel:` URL in direct contact footer with `sms:2135328781`.
- Removed `?body=` URL parameter from `sms:` links that broke native Messages app launch on iOS devices.
- Added desktop clipboard fallback toast copying `(213) 532-8781` whenever SMS links are clicked on non-mobile devices.
- Provisioned SSL certificate and enabled HTTPS enforcement for custom domains `jarheadtutor.com` and `www.jarheadtutor.com`.
- Fixed missing vertical dashed cut-line between the last two tear-off tabs on flyer collateral (`flyer.html` and compiled PDFs).

### Removed
- Removed public exposure of personal email address (`keithowen@protonmail.com`) from landing page and flyer collateral.
