# SafeHaven

> A crisis-support web app for domestic violence survivors, hidden inside a working calculator, news reader and weather app.

**Live:** https://safehaven.marqlott.dev

[![Next.js](https://img.shields.io/badge/Next.js-14_(Pages_Router)-000000?style=flat-square&logo=nextdotjs)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Socket.io](https://img.shields.io/badge/Socket.io-v4.8-010101?style=flat-square&logo=socketdotio)](https://socket.io/)
[![MongoDB Atlas](https://img.shields.io/badge/MongoDB-Atlas_%2B_GridFS-47A248?style=flat-square&logo=mongodb)](https://www.mongodb.com/)
[![Mongoose](https://img.shields.io/badge/Mongoose-v8-880000?style=flat-square&logo=mongoose)](https://mongoosejs.com/)
[![OpenRouter](https://img.shields.io/badge/OpenRouter-LLM_Gateway-6366F1?style=flat-square)](https://openrouter.ai/)
[![Mapbox GL](https://img.shields.io/badge/Mapbox_GL-v3-000000?style=flat-square&logo=mapbox)](https://www.mapbox.com/)
[![ElevenLabs](https://img.shields.io/badge/ElevenLabs-Speech_Pipeline-FF6B00?style=flat-square)](https://elevenlabs.io/)
[![PWA](https://img.shields.io/badge/PWA-Network--Only_Zero--Trace-5A0FC8?style=flat-square&logo=pwa)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
[![Security](https://img.shields.io/badge/Security-Zero--Trace_Duress_Vault-green?style=flat-square&logo=security)](https://nodejs.org/api/crypto.html)

**Status:** hackathon prototype built for HackDavis 2026. It has not had a security audit. Read [Caveats](#caveats) before trusting it with anyone's safety.

> If you are in danger right now, call 911. The National Domestic Violence Hotline is 1-800-799-7233 (call or text) or [thehotline.org](https://www.thehotline.org).

## Background

People living with an abuser often share devices with them, and those devices get checked. Clearing browser history looks suspicious. A safety website or a crisis app on the home screen can make things worse.

SafeHaven installs as an ordinary utility (**Calculator Pro**, **Kiwi News** or **Weather Now**) that actually works. A small dot in the corner opens the private tools: anonymous chat with trusted friends, a one-tap SOS that shares your location, an evidence journal, a support chatbot and a map of nearby shelters and legal aid. One key press or swipe throws you back to the cover app and wipes the session.

## Usage

With the app running locally (see [Install](#install)):

| Go to | What you see |
| :--- | :--- |
| `/` | Landing page explaining the project |
| `/preview/calculator` (or `news`, `weather`) | Public demo of a cover app, no login needed |
| `/app/calculator` (or `news`, `weather`) | The real thing: a cover app with the private-mode dot |
| `/downloads` | How to install a cover app to the home screen as a PWA |

A typical session:

1. Open `/app/calculator`. It's a fully working iOS-style calculator.
2. Tap the faint dot in the bottom-left corner. You're sent to log in (or register).
3. After login you land in the private space: **Home, SOS, Chat, Journal, Aid**.
4. Press `Escape`, or swipe sideways on a phone. You're back on the calculator, logged out, with caches cleared. Refreshing a private page also ends the session.

**Duress password.** At registration you can set a second password. Logging in with it opens the same account but hides every journal entry marked private, so you can unlock the app in front of someone without exposing evidence.

**Demo data.** `node scripts/seed-demo.js` creates a main account (`demo_main` / `demo1234`), seven demo friends, community journal entries and chat history.

## Install

Requires Node.js 18.17+ (for Next.js 14) and a MongoDB database (Atlas or local).

```bash
git clone https://github.com/Marqlo-C/safehaven-crisis-support-app.git
cd safehaven-crisis-support-app
npm install
cp .env.example .env          # then fill in the values below
node scripts/seed-demo.js     # optional demo accounts
npm run dev                   # http://localhost:3000
```

For production: `npm run build`, then `npm start`. Both modes run the custom `server.js`, which hosts Next.js and Socket.io on one port, so a serverless host that only runs Next.js won't carry the live chat.

### Configuration

Only two variables are required. Everything else switches on a feature, and `.env.example` explains where to get each key.

| Variable | Needed for |
| :--- | :--- |
| `MONGODB_URI` | **Required.** All data and file storage |
| `JWT_SECRET` | **Required.** Login sessions. Generate with `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"` |
| `OPENROUTER_API_KEY` | SafeBot support chat, and AI search fallback in Aid |
| `NEXT_PUBLIC_MAPBOX_TOKEN` | Aid map. `MAPBOX_ACCESS_TOKEN` optionally overrides it for server-side search |
| `ELEVENLABS_API_KEY` | Voice dictation and read-aloud |
| `NEWSAPI_AI_KEY` | Live headlines in Kiwi News (sample stories without it) |
| `NEXT_PUBLIC_LOGO_DEV_TOKEN` | Publisher logos in Kiwi News |
| `NEXT_PUBLIC_SAFE_EXIT_URL` | Where panic exit goes when you aren't on a cover app (default `https://www.google.com`) |
| `ALLOWED_ORIGIN` | Socket.io CORS origin in production |
| `PORT`, `HOSTNAME`, `NODE_ENV` | Server basics (defaults: `3000`, `localhost`, `development`) |

Features can also be turned off without touching code in [`src/config/config.json`](src/config/config.json). The full list is in [CONTRIBUTING.md](CONTRIBUTING.md#11-subsystem-configuration-matrix--feature-toggles).

## How it works

| Piece | Mechanism | Details |
| :--- | :--- | :--- |
| No traces on the device | Session-only `HttpOnly` cookie, a service worker that deletes caches instead of filling them, `no-store` and `no-referrer` headers everywhere | [§5](CONTRIBUTING.md#5-zero-trace-security-duress-core--forensic-evasion) |
| Panic exit | `Escape` or swipe: clear session storage, purge caches, log out, `location.replace` back to the cover | [§5.4](CONTRIBUTING.md#4-zero-latency-multi-vector-panic-exit) |
| Duress login | Second bcrypt hash per user. A duress login signs `duressMode: true` into the JWT and journal queries filter out private entries | [§5.3](CONTRIBUTING.md#3-dynamic-duress-query-stripping-srcservicesjournalprivacyservicejs) |
| Chat and SOS | Anonymous names (e.g. `SoftFern`), friend-gated Socket.io rooms. SOS sends a Google Maps link to every trusted contact, rejecting locations older than 5 minutes | [§6](CONTRIBUTING.md#6-real-time-emergency-mesh--incident-dispatch) |
| Evidence journal | Photos, audio, video and PDFs up to 50 MB, buffered in memory, stored in GridFS, streamed back with byte ranges so media can seek | [§7](CONTRIBUTING.md#7-private-evidence-journal--media-streaming-engine) |
| SafeBot | Gemma 4 via OpenRouter with a trauma-informed system prompt that surfaces 911 and the hotline. ElevenLabs for speech in and out | [§8](CONTRIBUTING.md#8-support-chat--trauma-informed-pipeline) |
| Aid map | Mapbox search for shelters, legal, financial and counseling help, widening 20 → 40 → 75 miles, with AI-generated search terms in rural areas | [§9](CONTRIBUTING.md#9-geospatial-search--cascading-aid-discovery) |

Diagrams, a file map and code walkthroughs live in the [Architecture section of CONTRIBUTING.md](CONTRIBUTING.md#architecture).

## Caveats

- **Not audited.** This was built in a hackathon. Treat the privacy claims as design goals that have not been tested by anyone independent.
- **Duress mode hides journal entries only.** Friends, chat history and trusted contacts look the same under either password.
- **One known local trace:** liked community journals are cached in `localStorage` under `sh_liked_journals`.
- **The cover apps are real but simple.** Weather Now is a static screen with a link to AccuWeather, and Kiwi News shows bundled sample stories without a NewsAPI.ai key.
- **Single instance only.** The rate limiter and Socket.io state live in memory, so running more than one server process breaks both.
- **Free-tier AI.** SafeBot uses a free OpenRouter model with no fallback, so it fails when that model is rate-limited.

## Team

Built at HackDavis 2026 by [@Marqlo-C](https://github.com/Marqlo-C), [@alfredts999](https://github.com/alfredts999), [@Cheemasukh962](https://github.com/Cheemasukh962) and [@amritbrar1250-alt](https://github.com/amritbrar1250-alt).

## License

MIT.
