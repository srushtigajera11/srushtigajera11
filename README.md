<!-- Header banner (capsule-render): navy → teal -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E3A8A,100:0D9488&height=200&section=header&text=Srushti%20Gajera&fontSize=52&fontColor=FFFFFF&fontAlignY=36&desc=Full-stack%20developer%20%C2%B7%20TypeScript%20%C2%B7%20React%20%C2%B7%20Next.js%20%C2%B7%20Node.js&descSize=17&descAlignY=58" alt="Srushti Gajera, full-stack developer" width="100%" />
</p>

<p align="center">
  <a href="https://srishh.vercel.app"><img src="https://img.shields.io/badge/Portfolio-srishh.vercel.app-0D9488?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/srushti-gajera"><img src="https://img.shields.io/badge/LinkedIn-srushti--gajera-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:srushtigajera113@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-C2410C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

Hi! I build full-stack web apps, mostly with React/Next.js on the front and Node.js on the back. I started with the MERN stack, and lately I've been going deeper into the backend: background jobs, Postgres, file storage, and making things behave when two people click the same button at once.

I like the part of a project where the happy path works and the real problems start. Right now I'm working through advanced Next.js and backend system design, mostly by building something real and fixing whatever breaks.

<br>

<!-- Project banner: Receiptry (its own orange/amber) -->
<img src="https://capsule-render.vercel.app/api?type=soft&color=0:C2410C,100:F59E0B&height=90&text=Receiptry&fontSize=34&fontColor=FFFFFF&fontAlignY=44&desc=Invoice%20review%20workbench%20%C2%B7%20what%20I%27m%20building%20now&descSize=15&descAlignY=76" alt="Receiptry: invoice review workbench" width="100%" />

Upload an invoice or a receipt photo, and Receiptry reads it, checks it and puts it next to the original so a person can confirm it before it's exported for accounting. Built for Indian businesses (GST, GSTIN, ₹), works with any currency.

The parts I'm proudest of:

- **OCR that admits when it's unsure.** Text-based PDFs are read directly with pdf.js and photos go through Tesseract. A rule-based parser pulls out the supplier, GSTIN, dates and amounts. Every field gets a confidence score, and the GSTIN checksum and *subtotal + tax = total* are used to verify values. All open source, no paid AI API.
- **Click a field, see where it came from.** Each value is highlighted on the original page, so checking an invoice takes seconds instead of squinting at two windows.
- **It learns from approvals.** Once you've approved a supplier's invoices, the next one from them gets its misread name, missing GSTIN or guessed currency fixed from that history, and every auto-filled value says where it came from.
- **Supplier disputes, done like real accounts payable.** If the invoice itself is wrong, you don't edit it to pass validation: Receiptry drafts a message to the supplier with the exact numbers and tracks the reply (revised invoice, credit note or accepted as printed). Everything lands in an audit trail.
- **Safe under retries and double clicks.** Every status change is a guarded update inside a transaction, so a background job that runs twice or two reviewers clicking at once can't corrupt a record.

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/BullMQ%20%2B%20Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="BullMQ and Redis" />
  <img src="https://img.shields.io/badge/Tesseract%20OCR-3C873A?style=flat-square" alt="Tesseract OCR" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

<a href="https://github.com/srushtigajera11/receiptry-front"><img src="https://img.shields.io/badge/Frontend%20repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Frontend repo" /></a>
<a href="https://github.com/srushtigajera11/receiptry-api"><img src="https://img.shields.io/badge/API%20repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="API repo" /></a>
<img src="https://img.shields.io/badge/Live%20demo-coming%20soon-78716C?style=for-the-badge" alt="Live demo coming soon" />

<br><br>

<!-- Project banner: Learnify (blue) -->
<img src="https://capsule-render.vercel.app/api?type=soft&color=0:1D4ED8,100:38BDF8&height=90&text=Learnify&fontSize=34&fontColor=FFFFFF&fontAlignY=44&desc=Learning%20management%20system&descSize=15&descAlignY=76" alt="Learnify: learning management system" width="100%" />

A course platform with student and instructor roles, payments and progress tracking.

- JWT authentication with role-based access
- Razorpay payment integration
- Wishlist, course enrollment and order history
- User dashboard with gamification points
- Fully responsive UI

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white" alt="Razorpay" />
</p>

<a href="https://learnify-lms-five-kappa.vercel.app/"><img src="https://img.shields.io/badge/Live%20demo-0D9488?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo" /></a>
<a href="https://github.com/srushtigajera11/Learnify-lms"><img src="https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repo" /></a>

<br><br>

<!-- Project banner: Portfolio (teal) -->
<img src="https://capsule-render.vercel.app/api?type=soft&color=0:0F766E,100:2DD4BF&height=90&text=Portfolio&fontSize=34&fontColor=FFFFFF&fontAlignY=44&desc=My%20personal%20site&descSize=15&descAlignY=76" alt="Portfolio: my personal site" width="100%" />

My projects, skills and how to reach me, built with React and Tailwind CSS.

<a href="https://srishh.vercel.app"><img src="https://img.shields.io/badge/Live-0D9488?style=for-the-badge&logo=vercel&logoColor=white" alt="Live site" /></a>
<a href="https://github.com/srushtigajera11/Portfolio"><img src="https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repo" /></a>

<br><br>

## Things I learned the hard way

- An OCR engine will happily read **₹2,09,346** as **22,09,346**. Cross-checking totals catches it; trusting the scan doesn't.
- A `setInterval` that refreshes a page every 3 seconds can quietly flood your own API once responses take longer than 3 seconds.
- Browsers won't open an email app from code that runs after a network request. It has to come straight from a click.

## Tools I use

| Area | What I use |
|---|---|
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![BullMQ](https://img.shields.io/badge/BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black) |

<br>

<p align="center">
  Open to full-stack and backend roles. If you're working on something interesting, I'd love to hear about it.
</p>

<!-- Footer banner: same navy → teal -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E3A8A,100:0D9488&height=110&section=footer" alt="" width="100%" />
