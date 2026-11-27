# TIB Systems – Free Live GRC Class registration page

Single static page (`index.html`) for the free live class:
**Run a real SAP GRC risk analysis, live — Saturday 12 December 2026, 4 PM Lagos / 3 PM London / 10 AM New York (Microsoft Teams).**

## How registration works
1. The visitor fills in name, email, WhatsApp number, country and current role.
2. They tap **Confirm on WhatsApp**, which opens a pre-filled message with their details to the TIB number.
3. If `ENDPOINT` is set, the details are also POSTed as JSON to that URL.

## Settings (bottom of index.html)
| Setting | What it does |
|---|---|
| `WA_NUMBER` | WhatsApp number that receives registrations, international format without + (e.g. 2348030608512) |
| `ENDPOINT` | Optional URL that saves each registration (Supabase Edge Function, Google Apps Script, Zapier webhook). Leave empty for WhatsApp only. |
| `EVENT` | Event name shown in the WhatsApp message |

JSON sent to `ENDPOINT`: `name, email, phone, country, role, source, event, at`

## Tracking where people came from
Add `?src=` to every link you share:
- YouTube: `…/?src=youtube`
- LinkedIn: `…/?src=linkedin`
- WhatsApp: `…/?src=whatsapp`
- Ads: `…/?src=meta-ads`

## Changing the date for the next class
Search index.html for `12 December`, `20261212T150000Z` (Google Calendar, UTC) and `Sat 12 Dec` and update all three.
