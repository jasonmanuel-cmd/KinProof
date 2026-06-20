# KinProof Landing Page

A warm, high-converting, ethical landing page/funnel for **KinProof** — a service that helps families protect older loved ones from AI voice scams, grandparent scams, fake bank calls, and tech-support fraud.

## Files

- `index.html` — complete standalone website with inline CSS and JavaScript.
- `brand/kinproof-logo.svg` — primary vector logo.
- `brand/kinproof-logo.png` — primary PNG logo.
- `brand/kinproof-icon.svg` — icon/favicon vector mark.
- `brand/kinproof-icon.png` — icon PNG for profiles/payment pages.
- `brand/brand-guide.md` — name, slogan, colors, and messaging guide.

## Current funnel setup

The site is now wired for this flow:

1. Visitor completes the free family risk check.
2. Visitor chooses/reviews the recommended package.
3. Visitor pays securely through **Square Payment Links**.
4. Visitor books a KinProof session through **Jason's Google Calendar Appointment Schedule** under `jasonm@coaibakersfield.com`.
5. Visitor receives prep checklist and Zoom/session details.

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

## Square setup

Create three Square Payment Links:

1. **KinProof Family Plan** — `$129`
2. **Phone Lockdown** — `$199`
3. **Privacy Cleanup** — `$399`

Recommended Square settings:

- Collect customer name, email, and phone number.
- Add a note/custom field: “Who are we helping protect?”
- Add refund policy text.
- In the Square confirmation message, include the Google Calendar booking link.
- If Square allows a post-payment redirect/confirmation button, send buyers to Jason’s Google Calendar Appointment Schedule.

## Google Calendar setup under jasonm@coaibakersfield.com

In Google Calendar:

1. Log into `jasonm@coaibakersfield.com`.
2. Click **Create** → **Appointment schedule**.
3. Name it: `KinProof Setup`.
4. Duration: `30 minutes` for standard sessions. Optional: create 45 or 60 minute schedules for larger packages.
5. Add buffer time: 10–15 minutes.
6. Add location: Zoom or Google Meet.
7. Add booking form fields:
   - Name
   - Email
   - Phone
   - Package purchased
   - Parent/grandparent phone type: iPhone, Android, landline, not sure
   - Anything we should know?
8. Copy the public appointment schedule link.
9. Paste it into `GOOGLE_APPOINTMENT_LINK` in `index.html`.

## What is included in the website

- Warm trust-based hero section
- 60-second interactive family risk check funnel
- Ethical conversion psychology: empathy, clarity, safety, low-friction next step
- Square-ready package/pricing section
- Google Calendar booking flow section
- 30-minute session timeline
- FAQ
- Mobile sticky CTA
- Privacy-first trust language
- FTC/FBI resource links

## Compliance note

Do not use fake testimonials, fake urgency, fake scarcity, or unverified statistics. Do not store family safe words. Do not create or store customer voice clones unless you have explicit written consent and a strong deletion policy.
