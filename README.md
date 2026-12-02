# SIF Digital Connection — SIF Social Hub

Internal command and social media publishing workspace for **Shangrila International Freight Pvt. Ltd.** (Bishalnagar, Kathmandu, Nepal), built as a separate project from the legacy `sif-digital-connect` link directory.

## Overview

- **Purpose:** Centralized admin login and social media / dispatch workspace for Shangrila International Freight.
- **Target Platforms:** Facebook, Instagram, LinkedIn, YouTube, and TikTok.
- **Access Model:** Single administrator login (`Only me (Admin)`), with planned multi-factor authentication (MFA) and server-side publishing.
- **Current Stage:** Early workspace & roadmap phase (initial repository setup in [`sif-digitalconnection`](https://github.com/ConnectwithSIF0/sif-digitalconnection)).

## Planned Architecture

- **Frontend:** Next.js, React, and Tailwind CSS (with a prototype login + dispatch queue interface for local testing).
- **Backend & APIs:** Next.js server routes, scheduled publishing worker (`workers/scheduled-publishing/`), and platform publishers (`lib/publishers/facebook.ts`, `instagram.ts`, `linkedin.ts`, `youtube.ts`, `tiktok.ts`).
- **Database & Auth:** [Supabase](https://chatgpt.com/c/6b0fbb47-5898-83e8-9e37-ee44d982c97b#_R_alqm7akpd7ctlhi3al5bdad5_) (PostgreSQL, authentication, Row Level Security, and media storage).
- **AI Assistant:** Caption, hashtag, post idea, rewrite, and calendar generation using a configured AI API key on the server.

## Planned Repository Layout

```text
sif-digitalconnection/
├── app/
│   ├── login/
│   ├── dashboard/
│   ├── accounts/
│   ├── composer/
│   ├── calendar/
│   ├── media-library/
│   ├── analytics/
│   └── settings/
├── components/
├── lib/
│   ├── supabase/
│   ├── ai/
│   ├── security/
│   └── publishers/
├── database/
│   ├── schema.sql
│   └── migrations/
├── workers/
│   └── scheduled-publishing/
├── public/
│   └── sif-brand-assets/
├── .env.example
├── package.json
└── README.md
