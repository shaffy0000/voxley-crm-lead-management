# Voxley CRM — Cold Calling & Lead Management

**A role-based mobile CRM that takes a lead from discovery to signed client: find, qualify, script, call, follow up, meet, convert.**

> 🔒 Source code is private. This repository is a showcase of the project.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/State-Riverpod-5A4FCF)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Deno](https://img.shields.io/badge/Edge%20Functions-Deno%20%2F%20TypeScript-000000?logo=deno&logoColor=white)
![Firebase](https://img.shields.io/badge/FCM-Push-FFCA28?logo=firebase&logoColor=black)
![OpenAI](https://img.shields.io/badge/AI-Azure%20OpenAI-412991)

---

## Overview

**Voxley CRM** is an internal sales tool built for a digital agency's cold-calling team. It replaces spreadsheets and
paper registers with a single lightweight app where **one login = one dashboard**: when a user signs in, the app
detects their role and loads only that role's module.

- **Admins** run the pipeline — users, lead distribution, targets, reports and the activity log.
- **Lead Managers** add leads (manually, by CSV, or through automated discovery) and write a custom script per lead.
- **Callers** work their daily queue, call or WhatsApp each lead, log the outcome, book meetings and handle follow-ups.

Behind the app, Supabase Edge Functions discover new businesses from OpenStreetMap, scrape their websites, and use an
LLM to qualify each lead and draft a call script — so callers always know *why* they are calling and *what to offer*.

## Key features

**Admin**
- Dashboard: today's / total leads and calls, 7-day trend chart, meetings and conversions
- User management — create, edit and suspend Lead Manager and Caller accounts
- Assign / reassign any lead, plus one-tap **auto-distribute** across callers
- **Call Status** breakdown by outcome with drill-down, **Leads History** by date, **Interested Leads** pipeline
- Weekly **reports**: conversion funnel and caller leaderboard against call targets
- **Find Leads**: discover businesses by city and category from OpenStreetMap and import them in one tap
- Daily targets per user, **broadcast** push announcements, full **activity log**, CSV export by date range

**Lead Manager**
- Add leads manually or via **CSV bulk upload**, with duplicate-phone detection
- Custom script per lead, "Unscripted leads" filter and personal stats

**Caller**
- **Today's Leads** queue with lead detail, AI score, pain point and the lead's script
- Tap to call or open **WhatsApp** click-to-chat
- Log outcomes — *Interested* (books a meeting), *Not interested*, *Call later* (creates a follow-up), *No answer*,
  *Wrong number* — with an attempt counter that suggests closing after 3 failed tries
- **Follow-up queue**, meetings, and a personal performance view

**AI & automation**
- **AI lead qualification**: website scraping + signal detection (booking systems, WhatsApp, ordering platforms) and an
  LLM verdict with recommended service, pain point, reason and score — run every 5 minutes by `pg_cron`
- **AI script generator** that drafts a tailored opening script for a lead
- **Push notifications** (FCM): new-lead batches, daily unfinished-target nudges, due follow-ups and admin broadcasts
- **Offline queue** for call logs on poor connections, realtime lead updates

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/01_admin_dashboard.png" width="230" alt="Admin dashboard"/><br/><sub>Admin: dashboard & auto-distribute</sub></td>
    <td align="center"><img src="screenshots/02_admin_call_activity.png" width="230" alt="Call activity"/><br/><sub>Admin: call activity & CSV export</sub></td>
    <td align="center"><img src="screenshots/03_admin_pipeline.png" width="230" alt="Pipeline"/><br/><sub>Admin: pipeline & win rate</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/04_caller_queue.png" width="230" alt="Caller queue"/><br/><sub>Caller: prioritised queue with AI score</sub></td>
    <td align="center"><img src="screenshots/05_caller_lead_detail.png" width="230" alt="Lead detail"/><br/><sub>Caller: dial, WhatsApp, log outcome</sub></td>
    <td align="center"><img src="screenshots/06_lead_manager.png" width="230" alt="Lead manager"/><br/><sub>Lead Manager: daily target & leads</sub></td>
  </tr>
</table>

<sub>Screenshots are from the Flutter web build running against a local demo backend with sample data (fictional businesses and numbers).</sub>

## Tech stack

| Layer | Technology |
|---|---|
| App | Flutter (Dart), Material 3, Inter (Google Fonts), Android-first |
| State / navigation | Riverpod, go_router with role-based redirects |
| Backend | Supabase — Auth, PostgreSQL with Row Level Security, Realtime, RPCs, `pg_cron` |
| Server logic | 5 Supabase Edge Functions (Deno / TypeScript): lead discovery, lead qualification, script generation, push, admin user creation |
| AI | Azure OpenAI, called only from Edge Functions (no keys in the app) |
| Data sources | OpenStreetMap Overpass API for business discovery |
| Notifications | Firebase Cloud Messaging, flutter_local_notifications, Crashlytics |
| Other | fl_chart, csv + file_picker, url_launcher (dialer / WhatsApp), flutter_secure_storage, connectivity_plus |

## Architecture

```
                      ┌──────────── Flutter app ────────────┐
 Login ──▶ role from `users` ──▶ go_router redirect ──▶  Admin shell | Lead Manager shell | Caller shell
                      └──────────────┬──────────────────────┘
                                     │ Riverpod providers → Supabase client
                                     ▼
 Supabase: Auth · Postgres (RLS per role) · RPCs (atomic call logging, weekly stats) · Realtime
     │
     ├── Edge Function discover_leads  ──▶ OpenStreetMap Overpass
     ├── Edge Function qualify_leads   ──▶ website scrape + LLM verdict   (pg_cron, every 5 min)
     ├── Edge Function generate_script ──▶ LLM
     └── Edge Function send_push       ──▶ Firebase Cloud Messaging       (pg_cron schedules)
```

- **Role isolation**: each role has its own feature folder and route tree; access is enforced in the database with
  RLS, not only in the UI.
- **Secrets stay server-side**: the app ships only the public Supabase config; AI and push credentials live in Edge
  Function secrets.
- Codebase audited end-to-end (client, Edge Functions, SQL migrations and live database), with fixes tracked in
  phased SQL migrations.

## Status

🚀 **Feature-complete internal tool, under active refinement.** Core phases (auth & roles, lead manager,
admin, caller, reporting, notifications) plus AI qualification, script generation and lead discovery are built.
A client-facing portal and in-app dialing are out of scope for v1.
