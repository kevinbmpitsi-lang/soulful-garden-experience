[README.md](https://github.com/user-attachments/files/36064957/README.md)
# Soulful Garden Experience: website and event platform

## Run it on a computer
Needs Node.js 22.13 or newer.

    npm install
    cp .env.example .env      # set ADMIN_EMAIL and ADMIN_PASSWORD first
    npm run build
    npm start                 # http://localhost:3000   dashboard: /admin

The first start creates the database and loads your logo, posters, photos and the Valentine's event.
If ADMIN_PASSWORD is blank, a password is generated and printed once.

## Technology
- **Next.js and React**: fast, search-friendly server-rendered pages plus the dashboard.
- **SQLite** (built into Node): a real database with no separate account or monthly fee.
- **Local photo storage with Sharp**: every upload is resized to three web sizes and stripped of GPS data.
- Supabase was not used because it needs an account you have not set up. The database code is in `lib/db.js`
  if you later move to Postgres.

## Put it online
Use a host that runs Node or Docker **with a persistent disk**, for example Railway, Render (paid disk), Fly.io
or a VPS. Vercel and Netlify will not work as is, because they do not keep files between requests.

1. Upload this folder to a private GitHub repository.
2. Create a service from it on your host (the included `Dockerfile` can be used).
3. Add a persistent disk mounted at `/data`.
4. Set `DATA_DIR=/data`, `SITE_URL=https://yourdomain`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`.
5. Connect your domain and turn on HTTPS.
6. Back up the `/data` folder regularly. It holds everything: photos, bookings, subscribers.

Run a single server instance.

## What works now
- All public pages, event pages that switch from promotion to archive by date, countdown, filters, search
- Gallery with lightbox, swipe, share, categories, private access codes, per-photo download permission
- Guest memories and photo submissions with approval
- Contact form and newsletter sign-up (saved in the dashboard, CSV export, unsubscribe links)
- Dashboard: events, ticket types, photos, categories, news, homepage text, banner, social links, team
- External ticket links per event
- On-site booking: capacity limits, manual "mark paid", digital QR tickets, door check-in, refund status

## Needs your accounts or details
| Item | Where |
|---|---|
| This year's Computicket / Webtickets event links | Dashboard > event > Tickets |
| Email address, telephone, WhatsApp, social links | Dashboard > Website content |
| Email sending (confirmations, updates) | SMTP settings in `.env` |
| Google Analytics | Dashboard > Website content (loads only after cookie consent) |
| Hosting and domain | See above |

The Google map and YouTube videos embed without an API key.

## Not built yet
- Card payments (PayFast, Yoco, Peach Payments or similar). Refunds are recorded here but money is returned outside the site.
- Automatic expiry of unpaid reservations: cancel them under Bookings to release stock.
- Facial-recognition photo search, deliberately left out until there is a privacy and consent process.
- Self-service password reset: another administrator can change a password under Team.
- Video file uploads (use YouTube links).

## Before launch
- Confirm names, dates and venues of the three past events (they carry a yellow "Working title" label).
- Check which gathering each photo belongs to. One photo is unassigned and hidden.
- Confirm that guests shown are happy to appear online (POPIA).
- Have the privacy policy and terms reviewed; refund and entry rules are still blank.

## Testing
`scripts/smoke.py` is an end-to-end check (Python Playwright). Run it only against a throwaway database
started with `ADMIN_EMAIL=admin@example.com ADMIN_PASSWORD=test-password-123`, as it creates test records:
`python3 scripts/smoke.py <folder-for-screenshots>`
