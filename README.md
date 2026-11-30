<a href="https://more-usability-200568.framer.app/"><img src=".github/assets/banner.webp" alt="Starnite, an all-in-one platform for marketing agencies" width="100%"></a>

<p align="center">
  <a href="https://more-usability-200568.framer.app/"><b>Landing page</b></a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#what-is-inside">What is inside</a> &nbsp;·&nbsp;
  <a href="#run-it-locally">Run it locally</a>
</p>

<br>

Starnite is the software side of lt&m: one place for a marketing agency to run its clients, funnels, pipelines, conversations and payments. This repository is the prototype. It brings several SaaS builds together in one Next.js app, so each part of the product could be tried before it was designed as a whole.

The landing page in the screenshots is the current design, built in Framer. The product itself is not public.

<br>

## Screenshots

<img src=".github/assets/screens.webp" alt="The Starnite landing page on a desktop browser and on a phone" width="100%">

<br>

## What is inside

| Area | Route | What it does |
| --- | --- | --- |
| Agency platform | <code>/plura</code>, <code>/agency</code> | Agencies, sub-accounts for clients, funnels, pipelines and media |
| Automation | <code>/fuzzie</code> | A visual editor for workflows that connect outside tools |
| Workspace | <code>/cypress</code> | Shared workspaces with folders and documents |
| AI assistant | <code>/(corina)</code> | Chat, appointments and email marketing for a business |
| Billing | across the app | Stripe subscriptions and one-time payments |

<br>

## Built with

<table>
  <tr><td><sub>FRAMEWORK</sub></td><td>Next.js (App Router), React, TypeScript</td></tr>
  <tr><td><sub>AUTH</sub></td><td>Clerk</td></tr>
  <tr><td><sub>DATA</sub></td><td>Prisma with PostgreSQL, Supabase</td></tr>
  <tr><td><sub>PAYMENTS</sub></td><td>Stripe and Stripe Connect</td></tr>
  <tr><td><sub>UPLOADS</sub></td><td>UploadThing, Uploadcare</td></tr>
  <tr><td><sub>UI</sub></td><td>Tailwind CSS, shadcn/ui, Tremor charts</td></tr>
</table>

<br>

## Run it locally

```bash
git clone https://github.com/AbbadonTRD/Starnite-Prototype.git
cd Starnite-Prototype
npm ci
npm run dev
```

The app needs your own keys for Clerk, Stripe, the database and the upload services in `.env.local`. Then open `http://localhost:3000`.

<br>

<sub>Designed and built by <a href="https://github.com/AbbadonTRD">Tiago Cevallos</a> at lt&m in Switzerland.</sub>
