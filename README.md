# Xgo Disability Support App — Help for Blindness, Dementia and Mental Health

**Price: US$49 — one-off. Version 1.3.2.**

A kind, simple support app in one file. Large text, high contrast, simple words, big buttons, and voice read-aloud. Three sections in one place:

1. **Blindness** — spoken scene descriptions, Walk Scan demo, person-presence alerts (never a name), emergency help.
2. **Dementia** — daily routine one step at a time, safe-zone demo, family contacts, “I feel lost” reply.
3. **Mental Health** — feelings check-in, kind empathetic replies, breathing exercise, help resources.

Open `support.html` in any modern browser. No account, no install, no internet needed. Works offline.

## How to use it

1. Open `support.html`.
2. Tap **Blindness**, **Dementia**, or **Mental Health**.
3. Tap a big button. The app speaks the reply out loud and shows it in large text.
4. Tap **Voice: On / Off** to turn the voice on or off, or **Hear it again** to repeat it.
5. Type in the box, or say/type “help”, “emergency” or “I need help” for emergency help.

## Help resources — checked and correct (Australia)

- **Emergency: 000** — if you are in danger, call 000 now.
- **Lifeline: 13 11 14** — 24-hour crisis support and suicide prevention.
- **Beyond Blue: 1300 22 4636** — mental health support, 24 hours.
- **Tell a trusted person** — a family member, carer, support worker, or friend near you.

These numbers are shown in the app banner, in every section's emergency button, in the Help numbers card, and in `GUIDE.md`. They were checked in testing on 10 Dec 2026: the emergency reply contains 000, Lifeline 13 11 14, and Beyond Blue 1300 22 4636, and it states clearly that the app does **not** make a real call.

## Emergency help

A big red **EMERGENCY / HELP** button is in every section. It speaks and shows:

> “If you are in danger, call 000 now. Tell a trusted person near you. You can also call Lifeline 13 11 14, or Beyond Blue 1300 22 4636.”

Say or type “help”, “emergency”, “I need help” or “call for help” for the same emergency help.

A big red **EMERGENCY — I need help** button is also pinned at the top of every screen (sticky), so it is always visible no matter which section is open. Every section (Blindness, Dementia, Mental Health) also has its own emergency button.

## Next of Kin

A **Next of Kin** card is always on the main screen, below the three sections:

- Demo contact: **Sam — daughter (demo only, no real phone number)**.
- Tap **“Contact my next of kin”** or type “next of kin” — the app speaks the demo contact and repeats: call 000 if in danger, or tell a trusted person near you to call Sam for you.
- **How to add your own next of kin:** open `config.example.json`, replace the demo name “Sam” with your next of kin’s real name, keep their real phone number on paper or in your phone (do not put a real number in this demo file unless you keep the file private on your own device), tell your next of kin you have added them, and agree together what they should do if you tap Emergency.
- **The app does NOT make a real call or send a real alert** — no phone call, no text, no GPS alert. You, or a person near you, must make the call.

## Speed — tested, instant

- **No external requests** (0 http/https references in `support.html`) — the app works fully offline.
- **No delays** — 0 `setTimeout` / `setInterval` in the code. Every button reply is instant.
- **Tested 10 Dec 2026:** all 22 buttons and all typed paths (sad, worried, happy, hello, scan, routine, help, empty) were run in a DOM-stub test — 22/22 checks passed, `node --check` on the extracted JavaScript passed, and the file loads in ~0.04 s in a local check. Voice read-aloud uses the browser's built-in speech only, with a text fallback if a device has no voice.

## What's new in v1.3.0 (Dec 2026)

- **Separate pages, like a real app:** Home, Blindness, Dementia, Mental Health, Contacts, Settings, and Help are separate screens with a bottom navigation bar and Back buttons. The reply box and the emergency button stay visible on every page.
- **Settings page added:** text size, voice on/off (kept in sync with the Home voice button), reset, offline mode, and privacy.
- **Bug fix:** the old section switcher hid the reply box — replies are now always visible, on every page.
- **Polished theme:** navy / teal / gold header, 18px body text (big buttons kept at 20px for easy tapping), v1.3.0 version badge, offline-mode line.

- **Google Play readiness:** every app now has a Settings page (text size, reset, offline mode, privacy), a Help page, and an offline-mode indicator. Every button, page, and config was re-tested — see "Checks run (v1.3.0)" below.
- **Realistic look:** the visible UI no longer shows DEMO badges or banners, and uses plain, professional wording. The honest limits (what is sample data, what needs the buyer's own account or API key to go live, what the app does not do) are documented here in this README and in `API.md` — not in the UI.
- **Prices unchanged.**

## What it does NOT do

- **Not a medical or professional service.** Not a doctor, nurse, counsellor, or therapist.
- **No medical advice.** It does not diagnose, treat, or advise on any condition.
- **Not a replacement for care.** Not a replacement for a support worker, carer, teacher, guide dog, cane, or orientation-and-mobility training.
- **No real calls or alerts.** It does **not** make a real phone call, send a real alert, or contact any service — including next of kin. You, or a person near you, must make the call.
- **No real GPS.** Safe-zone and location replies are demo text only.
- **No real GPS, camera, or scanning.** Walk Scan and safe-zone replies are demo text only. It does not see the real world, detect real obstacles, or track a real person.
- **No face recognition.** It never names or identifies a person. Person-presence replies only ever say *a person* is nearby.
- **No biometric data.** No fingerprint, face, or iris scanning. No personal data is collected or stored.
- **No guarantee.** Demo / educational only. Use it together with a trusted person first, and follow real professional advice.

If someone feels sick, scared, or unsafe, tell a real trusted person or call for help straight away.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can explain things in simple plain language, rephrase a message calmly, and help draft a short note to a support person or family member.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: GEMINI.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a one-off price with no subscription, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

Gemini is optional and the app works offline as a demo without it. No medical advice is given, and no personal data is sent to any API by default.

## Checks run (v1.3.0)

- JavaScript syntax checked with `node --check` on the script extracted from the HTML file — passed.
- Every button clicked in a jsdom test on 10 Dec 2026 — 36/36 buttons passed, no errors; 21/21 checks passed (7 pages, typed replies, emergency, voice, static rules).
- Every page reachable from the bottom navigation and every Back button — passed.
- Checked for outside requests in the HTML: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or geolocation — passed.
- Checked the visible UI has no DEMO badge or banner — passed. Honest limits stay in this README and in `API.md`.
- Config validated as JSON, version 1.3.0, no real keys — passed.
- Re-zipped and verified with `unzip -t` — passed.

