# CSUN & Multi-Campus Physics Tutoring System (JarHeadTutor.com)

Digital landing page, lead capture infrastructure, and printable campaign collateral for in-person and online physics & STEM tutoring across California State University, Northridge (CSUN), Pierce College, LA Valley College, UCLA, and Greater Los Angeles.

Live URL: **[jarheadtutor.com](https://jarheadtutor.com)**  
GitHub Pages: `https://keithowns.github.io/csun-physics-tutoring/`

---

## Architecture & Privacy Model

To insulate personal contact information from public exposure, email addresses (`keithowen@protonmail.com`) are removed from all flyers and public web assets. Students connect with Keith through:
1. **The Digital Intake Webpage**: Captures student name, phone number, campus email, course selection, professor, and target focus areas. Powered by FormSubmit for direct email delivery and Google Sheets via Google Apps Script webhooks.
2. **Direct Call / Text**: Urgently connects via `(213) 532-8781` with automatic SMS formatting on iOS and Android.
3. **Multi-Campus Query Parameters**: Automatically adapts branding and course suggestions by URL query (e.g. `?school=csun`, `?school=pierce`, `?school=ucla`, `?school=lavc`).

---

## File Structure

| File / Folder | Purpose |
| :--- | :--- |
| `index.html` | Production landing page with responsive intake form, multi-campus detection, atom SVG favicon, anti-spam honeypot, and modal confirmation. |
| `flyer.html` | High-contrast, printable 8.5" &times; 11" campus flyer with 8 vertical tear-off tabs and dynamic QR code linking to `jarheadtutor.com`. |
| `CSUN_PHYS_100_Tutoring_Flyer_Keith-v7.pdf` | Current print-ready 8.5" &times; 11" compiled PDF flyer v7. |
| `WYZANT_TUTORING_OPERATIONS_SEP_2026.md` | Comprehensive Wyzant tutoring operations guide (20 active pitch templates, subject config, ASVAB veteran qualification, and IB Chemistry reference). |
| `docs/Tutoring_Biz_Progress_Sep_2026.pdf` | Raw strategy session archive from Gemini ("CSUN Student Tutoring Strategy"). |
| `google-apps-script.js` | Webhook code for logging student leads directly to Google Sheets and sending instant email notifications. |
| `SETUP_LEADS_WEBHOOK.md` | Deployment guide for Google Apps Script sheet integration. |
| `DNS_SETUP.md` | Dual-stack DNS configuration for `jarheadtutor.com` (IPv4 `A` records and IPv6 `AAAA` records). |
| `CNAME` | Custom apex domain configuration for GitHub Pages (`jarheadtutor.com`). |
| `HISTORY.md` | Project changelog following Keep a Changelog standard. |

---

## Printing the Flyer

1. Open `flyer.html` in Chrome, Edge, or Firefox (or print `CSUN_PHYS_100_Tutoring_Flyer_Keith-v7.pdf` directly).
2. Press `Ctrl + P` (Print).
3. Set **Destination** to "Save as PDF" or select your printer.
4. Verify:
   - **Paper size**: Letter (8.5" &times; 11")
   - **Margins**: Default or None
   - **Headers and footers**: Unchecked
5. Cut the vertical lines along the bottom tear-off tabs and post across Live Oak Hall, Eucalyptus Hall, and Noski Auditorium bulletin boards.
