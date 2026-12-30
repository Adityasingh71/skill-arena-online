# 🎮 SkillArena — Real-Money Skill Gaming Platform

A complete, runnable full-stack app: **React (Vite) + Tailwind** frontend, **Node/Express + Socket.io** backend,
JWT/OTP auth, a three-bucket wallet ledger, server-authoritative multiplayer games, UPI deposits,
instant payouts, KYC, and an admin dashboard.

> ⚠️ **Demo payments:** `PAYMENT_MODE=simulation` by default — deposits/payouts are simulated so you can
> test the full money loop locally. RazorpayX/Cashfree hooks + webhook verification are wired in
> `backend/src/payments.js`. No real money moves until you add live keys.

## Quick start

```bash
# 1) Backend  (terminal 1)
cd backend && npm install && npm start          # http://localhost:8000

# 2) Frontend (terminal 2)
cd frontend && npm install && npm run dev       # http://localhost:5173
```

Open http://localhost:5173 and use the one-tap demo logins in the auth modal:

| Account | Email | Password | Notes |
|---|---|---|---|
| Demo Player | `demo@skillarena.in` | `demo123` | ₹1,350 across buckets, KYC verified |
| Admin | `admin@skillarena.in` | `admin123` | Full ops dashboard |

Or log in with **Mobile OTP** — in dev the OTP is shown on screen (and in the backend console).

## Folder structure

```
skill-arena/
├── README.md
├── .env.example                 # JWT, rake %, payment + DB config
├── docker-compose.yml           # Postgres 16 + Redis for production
├── database/
│   └── schema.sql               # Production Postgres schema (ACID ledger design)
├── backend/
│   ├── server.js                # Express + HTTP + Socket.io bootstrap
│   ├── data/db.json             # Demo JSON store (auto-seeded; gitignore in prod)
│   └── src/
│       ├── db.js                # Persistence (swap for `pg` using schema.sql)
│       ├── auth.js              # JWT, admin guard, rate limiter, restricted states
│       ├── wallet.js            # ⭐ THE ledger: deposit/winnings/bonus buckets, entry-fee debit order, TDS calc
│       ├── payments.js          # RazorpayX / Cashfree deposit + payout hooks, webhook verify
│       ├── routes.js            # REST API (auth, wallet, KYC, withdraw, webhook, admin)
│       ├── socket.js            # Matchmaking queues + game rooms + bot fill (demo)
│       └── games/logic.js       # Server-only game logic (mines, quiz bank, crash-point RNG)
└── frontend/
    ├── vite.config.js           # /api + /socket.io proxy to backend (same-origin in preview)
    ├── tailwind.config.js
    └── src/
        ├── main.jsx · index.css · api.js · socket.js
        └── App.jsx              # Landing, Lobby, Wallet, Game Room, Admin (single-page app)
```

## How the money loop works

1. **Deposit** — `POST /api/wallet/deposit/init` creates a gateway order and returns a UPI intent + QR
   data-URL (backend `qrcode`). In live mode the Deposit Balance is credited **only** when the gateway
   webhook (`POST /api/payments/webhook`, HMAC-verified) confirms capture.
2. **Play** — joining a queue does *not* debit. When a match forms, `wallet.debitEntryFee()` atomically
   debits **Bonus → Deposit → Winnings** and writes a ledger row. Prize pool = `2 × entry × (1 − rake%)`;
   the winner's **Winnings** bucket is credited automatically at match end. Draws refund to Deposit.
3. **Withdraw** — winnings only, min ₹100, PAN KYC mandatory, blocked in restricted states.
   `POST /api/wallet/withdraw` applies TDS (30% on net winnings above ₹10,000/FY per s.194BA tracker),
   pays instantly ≤ ₹10,000 via the payout hook, and flags larger amounts for admin audit
   (Approve → payout, Reject → amount returned to Winnings).

## Games (server-authoritative — clients send intents only)

| Game | Mode | Anti-cheat |
|---|---|---|
| **Mines Duel** | 2P race, alternate turns on own 5×5 boards, 5 hidden mines; bust on a mine or first to 12 safe tiles | Mine layout generated & held server-side; only your revealed tiles are ever sent |
| **Quiz Duel** | 2P, 5 questions × 10s, 100 pts/correct | Correct answers never leave the server until both have answered (or time expires) |
| **Crash** | Solo cash-out vs server crash point (99% RTP distribution) | Crash point rolled server-side at round start; client only sends "cash out" |

Matchmaking: per `(game, entryFee)` FIFO queues over Socket.io. Entry tiers ₹10/25/50/100.
Demo-only: if no human joins within 8s a labelled bot fills the seat so every game is instantly playable.

## API summary

```
POST /api/auth/request-otp        POST /api/auth/verify-otp     (mobile OTP, JWT issued)
POST /api/auth/register           POST /api/auth/login          (email + password)
GET  /api/me                      GET  /api/wallet              GET /api/wallet/transactions
POST /api/wallet/deposit/init     POST /api/wallet/deposit/verify (simulation mode only)
POST /api/kyc                     POST /api/wallet/withdraw
POST /api/payments/webhook        (RazorpayX/Cashfree callbacks, HMAC-verified)
GET  /api/admin/stats             POST /api/admin/withdrawals/:id/approve|reject
```

Socket events: `queue:join/leave/waiting`, `match:found`, `match:end`, `mines:reveal/update`,
`quiz:answer/question/reveal`, `crash:join/tick/cashout/cashed/busted`, `wallet:update`, `error:toast`.

## Database

Demo runs on `backend/data/db.json` (atomic temp-file+rename writes; every balance change appends an
immutable ledger row **before** persisting). For production, `docker-compose.yml` + `database/schema.sql`
define the equivalent Postgres model — `users`, `wallets` (3 buckets + optimistic-lock `version`),
`transactions` (append-only ledger, indexed by user/reference), `matches`, `match_players`,
`withdrawals`, `deposits`, `otp_challenges` — with money stored as integer paise. Redis backs OTPs,
queues and rate-limiting at scale; Socket.io scales via the Redis adapter.

## Security & compliance checklist

- ✅ JWT auth (7-day), bcrypt passwords, rate limiting on OTP/deposit/withdraw endpoints
- ✅ Server-side everything: outcomes, timers, scoring — client never trusted
- ✅ KYC (PAN) gate before withdrawals; restricted-state list enforced on deposit, play and withdraw
- ✅ 18+ messaging, responsible-gaming deposit limits, TDS estimate shown pre-withdrawal, prominent disclaimer on landing + lobby
- 🔧 Before real money: live RazorpayX/Cashfree keys in a secret manager, `NODE_ENV=production`
  (hides dev OTPs), Postgres persistence, webhook-signature enforcement, NSDL PAN + DigiLocker checks,
  geolocation IP/state gating, self-exclusion workflow, and a licence/legal opinion per state.

## Extending

- **Ludo / Rummy:** add entries to `GAMES` + a `logic.js` engine + a `socket.js` room handler following
  the Mines pattern (server holds state, clients send moves, `endMatch()` settles the wallet).

## 🌐 Website ONLINE karna (Google par public link)

**Abhi turant (temporary public link):** production build serve hoti hai ek hi server se —
`cd frontend && npm run build` ke baad `cd backend && node server.js` website + API + Socket.io
sab ek hi port (8000) par chala deta hai. Is port ko Cloudflare quick-tunnel se public kiya ja sakta hai:
`cloudflared tunnel --url http://localhost:8000` → `https://<random>.trycloudflare.com` link
Google Chrome par kahin bhi khulta hai (jab tak ye server/tunnel chal raha hai).

**Permanent online (24×7):** `render.yaml` ready hai —
1. `skill-arena-online.zip` (root folder mein) download karke GitHub repo mein upload karo, ya Render se seedha deploy karo.
2. [render.com](https://render.com) → **New → Web Service** → repo connect karo → **Create** (build/start commands `render.yaml` se auto).
3. Render public URL dega (`https://skillarena-xxxx.onrender.com`) — wahi aapki website ka Google par khulne wala link hai.
   Domain chahiye to Render Settings mein custom domain (e.g. `skillarena.in`) add karke registrar mein CNAME laga do.
- **Tables/lobby scaling:** move queues to Redis lists keyed by `game:fee`; broadcast live tables from match state.
