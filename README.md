# JarHead Tutor (`jarheadtutor.com`) — Northridge, CSUN & Online STEM Tutoring

Production landing page, lead capture infrastructure, and printable campaign collateral for in-person and live online tutoring in Physics (AP & College), Calculus (AP AB/BC & College), Geometry, Algebra 1 & 2, and Chemistry across Northridge, Granada Hills, Porter Ranch, CSUN, Pierce College, LAVC, COC, UCLA, and online.

- **Live URL:** [jarheadtutor.com](https://jarheadtutor.com/)
- **GitHub Pages:** `https://keithowns.github.io/csun-physics-tutoring/`
- **Canonical Local Git Repo:** `C:\Dev\csun-physics-tutoring`

---

## Architecture & Contact Channels

Students and parents connect with Keith through:
1. **Digital Intake Form (Top of Page):** Captures student/parent name, phone and/or email, school/level, subject/course, teacher/professor, preferred session format (Flexible, Online Zoom Whiteboard, or In-Person), focus area, and notes. Includes FormSubmit `_honey` bot protection, mobile autofill, `localStorage` submission backup, and online/in-person confirmation copy.
2. **Direct Call / Text:** `(323) 364-4408` with automatic cross-platform iOS/Android `sms:` formatting and desktop clipboard fallback.
3. **Public Email Alias:** `ktibbitts@duck.com` (insulates personal Gmail from public page display).
4. **Multi-Campus & High School Query Parameters:** Automatically adapts the hero availability badge, course list, and instructor suggestions via URL query strings:
   - `?school=hs` (Northridge / Granada Hills / Porter Ranch High School)
   - `?school=csun` (Cal State Northridge)
   - `?school=pierce`, `?school=lavc`, `?school=lamc`, `?school=coc`, `?school=ucla`, `?school=moorpark`

---

## File Structure

| File / Folder | Purpose |
| :--- | :--- |
| `index.html` | Production Navy & Gold landing page with top intake form, Subjects, equal-weight Online/In-Person Session Options, Credentials, 4-question FAQ accordion, Meet Keith bio card, JSON-LD local SEO schema, and mobile sticky action bar. |
| `Math_Physics_Logo.webp` | Primary square navy-and-gold emblem (header, footer, favicon, touch icon, printable flyers). |
| `Math_Physics_Banner.webp` | 16:9 framed hero banner and OpenGraph/Twitter social share image. |
| `keith_profile.jpg` | Web-optimized `600x798` portrait for the Meet Your Tutor bio section. |
| `flyer.html` & `CSUN_PHYS_100_Tutoring_Flyer_Keith-v8.pdf` | Current Navy & Gold printable 8.5" x 11" CSUN campus flyer with 8 vertical tear-off tabs and QR code pointing to `jarheadtutor.com/?school=csun`. |
| `flyer-highschool.html` & `Northridge_HighSchool_Tutoring_Flyer-v2.pdf` | Current Navy & Gold printable 8.5" x 11" High School flyer (Northridge, Granada Hills, Porter Ranch) with 8 tear-off tabs and QR code pointing to `jarheadtutor.com/?school=hs`. |
| `robots.txt` & `sitemap.xml` | Search engine crawl guidance and canonical sitemap for `https://jarheadtutor.com/`. |
| `WYZANT_TUTORING_OPERATIONS_SEP_2026.md` | Wyzant tutoring operations guide (20 pitch templates, top-subject config, ASVAB veteran qualification, IB Chemistry organic reference). |
| `google-apps-script.js` & `SETUP_LEADS_WEBHOOK.md` | Optional Google Apps Script webhook for logging leads to Google Sheets. |
| `DNS_SETUP.md` & `CNAME` | Dual-stack IPv4/IPv6 DNS setup and custom apex domain (`jarheadtutor.com`) for GitHub Pages. |
| `HISTORY.md` | Project changelog following Keep a Changelog format. |

---

## Printing the Flyers

Print directly from the compiled 1-page Letter PDFs (no browser print tweaking needed):
- **CSUN Campus Boards** (Live Oak Hall, Eucalyptus Hall, Noski Auditorium, USU): `CSUN_PHYS_100_Tutoring_Flyer_Keith-v8.pdf`
- **High School / Community Boards** (Northridge Branch Library, Granada Hills & Porter Ranch coffee shops): `Northridge_HighSchool_Tutoring_Flyer-v2.pdf`

Settings: Letter (`8.5" x 11"`), Scale `100%`, single-sided. Slit along the vertical dashed lines at the bottom for tear-off tabs.
