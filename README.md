## I build business software end to end

I'm a computer engineer in Mexico. I work across the whole stack: the database, the API, the screens people use every day, and the integrations that connect them.

### Projects

**ERP for an education company** (private, preparing for production)<br>
I'm the only developer of the system that will replace the company's Odoo: classes, attendance, payments, point of sale and a student portal. It installs on a phone, records payments without a connection, and alerts a supervisor right away when a refund needs approval. I also moved over the history of 788 students, with 842 of 842 checks matching, and set up the server with encrypted backups and rollback scripts.<br>
`Django REST Framework` `PostgreSQL` `React` `TypeScript` `Passkeys`

**Openpay payments for WooCommerce** (private, ready for production)<br>
Card payments with mandatory 3D Secure. An order is marked as paid only after the server checks the charge with Openpay, and a job looks for missed payments every 15 minutes.<br>
`PHP` `WooCommerce` `Webhooks`

**Bora 09G diagnostics** (in progress)<br>
A tool that reads my car's engine and transmission while it's being driven, to find a fault that only shows up when the gearbox is hot. I'm polishing it now and will make the repository public soon.<br>
`Python` `CAN bus` `KWP2000`

**Lead follow-up worker** (in production)<br>
Connects the Kommo CRM, WhatsApp and Meta, and limits 26 automatic triggers to business hours. It replaced the company's previous Make scenarios.<br>
`Cloudflare Workers` `D1` `Webhooks` `Meta Conversions API`

**WhatsApp receipts for Odoo** (in production)<br>
A 67-line scheduled job that sends each student their receipt.<br>
`Python` `WhatsApp Cloud API`

**SMOA, academic operations system** (Universidad de Guadalajara, 2022 to 2025)<br>
A web app that brings professors, students, classrooms and curricula together in one place. I designed and built the sign-in, role-based access, real-time scheduling and automated reports.<br>
`Python` `Django` `SQL` `JavaScript`

### Experience

**Systems and IT, education company** (current)<br>
I run the company's systems: the ERP above, Odoo with about 20 automations, a CRM with 57 bots and 64 message templates, and the website, which I rebuilt on WordPress with a custom theme and plugin.

**Software development and QA, Outlier** (freelance)<br>
React pages, Python bug fixes checked with pytest, and Rust features built from written specifications.

**IT support, Aceves Spirits** (internship)<br>
Support for four departments, computer and printer maintenance, and help with the network.

**3D LiDAR annotation for autonomous vehicles, Remotasks**<br>
Labeling, quality control and feedback to other annotators.

### Tools

| Area | What I use |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL, PHP, Rust, Java |
| **Backend** | Django, Django REST Framework, Celery, PostgreSQL |
| **Frontend** | React, Vite, Tailwind CSS, TanStack Query, installable web apps (PWA) |
| **Testing** | pytest, Vitest, Testing Library, Playwright, axe-core |
| **Security** | Two-factor sign-in, passkeys, Argon2, 3D Secure |
| **Servers** | Linux, nginx, Gunicorn, DigitalOcean, Cloudflare |
| **Integrations** | WhatsApp Cloud API, Meta Conversions API, Openpay, Odoo, Kommo |

### Education

**Computer Engineering, Universidad de Guadalajara** (degree awarded)<br>
Courses: three CCNAv7 networking modules and Python Essentials 1.<br>
Languages: native Spanish and advanced English.
