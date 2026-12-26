# QuickAcad Student Services

A student-services website with service information, pricing, and an order form.
The Express backend serves the frontend and emails order details and uploaded
reference files to the administrator, then sends a confirmation email to the
student.

## Features

- Responsive landing page with service descriptions, pricing, and contact links.
- Order form for reports, presentations, abstracts, ECE projects, and plagiarism
  checking.
- Client-side form validation, price estimates, and optional reference-file
  attachments.
- Express API that accepts order submissions and sends notification and
  confirmation emails through Gmail SMTP.
- Health endpoint at `GET /api/health`.

## Screenshots

These screenshots show the site and its local backend running; no customer
submissions or private student files are included:

![QuickAcad home page](screenshots/homepage.png)

![Order form](screenshots/order-form.png)

![Backend health endpoint](screenshots/backend-health.png)

## Project structure

```text
.
├── backend/
│   ├── routes/order.js       # Order upload and email workflow
│   ├── server.js             # Express app and static-file server
│   ├── package.json
│   ├── package-lock.json
│   └── .env.example          # Safe placeholders; no credentials
├── frontend/
│   ├── css/style.css
│   ├── js/main.js
│   ├── js/order.js
│   ├── index.html
│   └── order.html
├── screenshots/
└── vercel.json
```

## Run locally

Requirements: Node.js 18 or newer and npm.

In PowerShell, from the repository root:

```powershell
Set-Location backend
npm ci
Copy-Item .env.example .env
```

Edit `backend\.env` and set `SMTP_USER`, `SMTP_PASS`, and `ADMIN_EMAIL`.
`SMTP_PASS` must be a Gmail App Password for the account used to send mail.
Then start the server:

```powershell
npm start
```

Open <http://localhost:3000>. Confirm that the backend is responding with:

```powershell
Invoke-RestMethod http://localhost:3000/api/health
```

The health endpoint returns `{"status":"ok"}`. The order API is
`POST /api/order` and accepts multipart form fields for `name`, `email`,
`phone`, `service`, `deliveryTime`, `topic`, and `description`, plus up to 10
files. Each file is limited to 10 MB.

## Email configuration and deployment

The backend reads configuration from `backend\.env` locally and from deployment
environment variables in production:

| Variable | Purpose |
| --- | --- |
| `SMTP_USER` | Gmail account used to send mail |
| `SMTP_PASS` | Gmail App Password |
| `ADMIN_EMAIL` | Address that receives new-order notifications |
| `PORT` | Optional local server port; defaults to `3000` |

The root `vercel.json` configures the Express server as the Vercel function and
routes the frontend and API through it. Add the SMTP variables in the Vercel
project settings before enabling order submissions.

Orders are emailed; this project does not include a database or an admin
dashboard for storing or browsing orders. The WhatsApp contact links are part
of the frontend markup and can be changed there.

## Security and privacy

- Never commit `backend\.env`, email passwords, or real student submissions.
- `.env.example` contains placeholders only; replace them in a local ignored
  `.env` file or deployment secret settings.
- The repository intentionally excludes dependencies, Vercel local metadata,
  uploaded files, and private configuration.
