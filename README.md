# KinProof Website

A warm, high-converting, ethical landing page/funnel for **KinProof** — a service that helps families protect older loved ones from AI voice scams, fake bank calls, and tech-support fraud.

## Files

- `index.html` — complete standalone landing page with inline CSS and JavaScript
- `privacy.html` — Privacy Policy page
- `terms.html` — Terms of Service page
- `family-plan.html` — Printable Family Scam Protection Plan (for session deliverables)
- `thank-you.html` — Post-purchase thank you page
- `brand/kinproof-logo.svg` — primary vector logo
- `brand/kinproof-logo.png` — primary PNG logo
- `brand/kinproof-icon.svg` — icon/favicon vector mark
- `brand/kinproof-icon.png` — icon PNG for profiles/payment pages
- `brand/brand-guide.md` — name, slogan, colors, and messaging guide

## Current funnel setup

1. Visitor completes the free family risk check
2. Visitor chooses/reviews the recommended package
3. Visitor pays securely through **Square Payment Links**
4. Visitor books a KinProof session through **Jason's Google Calendar Appointment Schedule**
5. Visitor receives prep checklist and Zoom/session details

## What you need to replace before going live

Open `index.html` and search for this block:

```js
const SQUARE_LINKS = {
  family: 'https://square.link/u/REPLACE-KINPROOF-FAMILY-129',
  phone: 'https://square.link/u/REPLACE-PHONE-LOCKDOWN-199',
  privacy: 'https://square.link/u/REPLACE-PRIVACY-CLEANUP-399'
};
const GOOGLE_APPOINTMENT_LINK = 'https://calendar.google.com/calendar/u/0/appointments/schedules/REPLACE-WITH-JASONM-BOOKING-LINK';
```

Replace each placeholder with your real live links.

Also replace the GA4 placeholder:
- Search for `G-XXXXXXXXXX` and replace with your real Google Analytics 4 Measurement ID

## Square setup

Create three Square Payment Links:

1. **KinProof Family Plan** — `$129`
2. **Phone Lockdown** — `$199`
3. **Privacy Cleanup** — `$399`

Recommended Square settings:

- Collect customer name, email, and phone number.
- Add a note/custom field: "Who are we helping protect?"
- Add refund policy text.
- In the Square confirmation message, include the Google Calendar booking link.
- If Square allows a post-payment redirect/confirmation button, send buyers to Jason's Google Calendar Appointment Schedule.

## Google Calendar setup

1. Log into your Google account.
2. Click **Create** → **Appointment schedule**.
3. Name it: `KinProof Setup`.
4. Duration: `30 minutes`.
5. Add buffer time: 10–15 minutes.
6. Add location: Zoom or Google Meet.
7. Add booking form fields: Name, Email, Phone, Package purchased, Phone type, Notes.
8. Copy the public appointment schedule link.
9. Paste it into `GOOGLE_APPOINTMENT_LINK` in `index.html`.

## What is included in the website

- Warm trust-based hero section
- 60-second interactive family risk check funnel
- Kickstarter pre-launch email capture
- Ethical conversion psychology: empathy, clarity, safety, low-friction next step
- Square-ready package/pricing section
- Google Calendar booking flow section
- 30-minute session timeline
- FAQ
- Mobile sticky CTA
- Cookie consent banner
- Privacy-first trust language
- FTC/FBI resource links
- Printable Family Protection Plan (family-plan.html)
- Privacy Policy + Terms of Service pages
- Google Analytics 4 placeholder (needs real ID)

## Compliance note

Do not use fake testimonials, fake urgency, fake scarcity, or unverified statistics. Do not store family safe words. Do not create or store customer voice clones unless you have explicit written consent and a strong deletion policy.
