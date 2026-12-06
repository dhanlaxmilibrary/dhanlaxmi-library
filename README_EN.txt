DHANLAXMI LIBRARY — PROFESSIONAL ENGLISH EDITION (V6 — English Professional Edition)

Interface:
- Entire app interface in English
- Updated premium blue, teal, purple and gold visual theme
- Responsive layout for iPhone and desktop browsers

Features:
- Dashboard with student counts, monthly collection and outstanding balance
- Cabin A–E with 30 seats
- Student profiles with photo, contact details and address
- Add student with Paid in Full, Partially Paid or Pending status
- Student search and fee-status filters
- Payment history and monthly renewal
- Seat change, fee reminders and WhatsApp message handoff
- Printable fee receipt
- Owner profile, local PIN lock and JSON backup / restore

Update steps:
1. Download and extract this ZIP.
2. Before updating, download a JSON backup from the current app.
3. Replace the files in the root of the existing GitHub repository with these files.
4. Commit the changes and wait for GitHub Pages to publish.
5. Close and reopen the Home Screen app. The service worker cache version is V6 — English Professional Edition.

Important:
- Keep the same GitHub Pages URL and local storage key to preserve data on this iPhone.
- Always keep a backup before replacing app files.
- Data remains on this device. Cloud backup and multi-device synchronization are not enabled.
- WhatsApp reminders open a prepared message; the user must review and send it.
- The PIN is a local device lock, not server-side authentication.


V7 RECEIPT / WHATSAPP:
- Receipt now opens inside the app, with Close, Back to Student and Go to Home controls.
- PDF is generated as a real PDF file (jsPDF is loaded from CDN, so internet is required the first time).
- On iPhone, use the iOS Share sheet and choose Save to Files if direct download is not offered.
- WhatsApp receipt and reminder messages are in Hindi; the app interface remains English.

CLOUD BACKUP:
- Automatic cloud backup is NOT enabled in this package yet.
- It needs a Supabase project, an authenticated owner login, a database table and Row Level Security policies. Do not put a service-role key in the app.
- Until this is configured, use Settings > Download Backup regularly. Data is still local to this iPhone.


VERSION 8 UPDATE
- Added a separate dashboard list for students whose membership expires in 1 to 7 days.
- Added an Expiring in 1-7 Days filter in the Students section.
- Added an in-app receipt preview and Download PDF button. PDF download uses jsPDF from a CDN; internet is required. If the library cannot load, a print-to-PDF fallback is provided.
- Keep the same GitHub Pages repository and URL when replacing these files so existing local data remains on the same origin. Export a JSON backup before updating.

VERSION 9 UPDATE
- Receipt PDF now uses the iPhone/browser's native Hindi-capable text rendering and Print/Save as PDF flow, avoiding broken Devanagari glyphs from the built-in jsPDF Helvetica font.
- WhatsApp fee reminder message is now in Hindi.
- Expiring in 1-7 Days remains directly beside Expired Students in the student filter.
