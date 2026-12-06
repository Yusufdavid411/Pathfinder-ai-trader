# Start here

PathFinder AI Trader (PAT) is a Telegram-first FX market scanner and an approval-based trading project. The immediate goal is for David or another authorized tester to approve a candidate on a phone and see the matching order appear in IQ Option’s own **Practice** account. The longer-term goal is to keep that workflow available when the tester’s laptop is off.

**Start with the browser build.** The tracked Chrome content script cannot currently parse. The previous cloud checks found active Functions and a registered Telegram webhook, but an end-to-end order in an actual IQ Option Practice account has yet to be verified. This handoff was refreshed on 2026-12-06 against application commit `3c01711` on `master`. Use the checked-out source and Git history for current behavior. The [master build guide](docs/CODEX_MASTER_BUILD_GUIDE.md) records the original project direction; the [roadmap](ROADMAP.md), [build-status notes](docs/BUILD_STATUS.md), and service READMEs describe different stages and can lag the code.

## 1. What we are building

- **Telegram is the working control surface.** `/scan` pulls FX candles and uses EMA, RSI, momentum, and candle-quality rules to return an eligible candidate or explain why to wait. A presented candidate is saved to Firestore. The chat can accept, ignore, or reject it. A scan by itself cannot queue a trade.
- **Practice order flow is implemented in source and blocked at Chrome startup.** Selecting Demo, arming, and tapping **Accept & Queue** can create a signed request. The intended executor is a Chrome extension in an actual IQ Option Practice session, reached through a local Python bridge. Telegram can report an execution receipt separately from the initial queue acknowledgment. Real mode is displayed as a locked target and cannot be armed.
- **Other surfaces are foundations.** The React dashboard and Flutter app have navigation and Firebase client helpers, but their login screens are placeholders and neither has the trading workflow. The FastAPI service has health and authenticated profile routes. It defaults to an in-memory profile repository and has a separate Firestore adapter. The AI Engine is a health-only service and the Learning Engine is a scaffold. The scanner is rule-based.
- **Still planned.** A proven Practice order and receipt, reliable operation away from the laptop, scheduled scans and alerts, candidate outcome settlement, and Telegram history and performance. User registration, Telegram-to-user linking, and shared web/mobile history come after the Telegram workflow is proven. Candidate market outcomes must be tracked even when a user skips a candidate, and must be separate from user decisions, broker receipts, and actual broker settlement. Any future real-money work requires a separately reviewed broker integration.

## 2. Where we stopped

| Commit                                                                                                             | What changed                                                                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`4f788e5`](https://github.com/Yusufdavid411/Pathfinder-ai-trader/commit/4f788e5b3f2687269621682e0f4cd23cda80bae5) | First version of this handoff, added the repository instructions and README link. Documentation only.                                                                                              |
| [`3c01711`](https://github.com/Yusufdavid411/Pathfinder-ai-trader/commit/3c0171159a7f05764e3399a25daeac58bf823091) | Latest application change, 2026-10-16. Replaced locally generated Demo order receipts with an IQ Option Practice connector, a localhost gateway, and revised Firebase claim and completion checks. |
| [`bde0690`](https://github.com/Yusufdavid411/Pathfinder-ai-trader/commit/bde0690be197ffabea029aefbee0afde49b5048d) | Added Telegram controls, signed execution queue, initial local simulator, and automated check coverage.                                                                                            |
| [`6e4736c`](https://github.com/Yusufdavid411/Pathfinder-ai-trader/commit/6e4736c4543a9fde9d6e725dd5b29d22c5ee5e3b) | Added Firestore-backed candidate presentation and chat-bound decisions.                                                                                                                            |
| [`5ab2551`](https://github.com/Yusufdavid411/Pathfinder-ai-trader/commit/5ab25517e949b7876b755a30e84f433984580154) | Hardened quote freshness in the original read-only reader. Its remote feature branch is already part of `master`.                                                                                  |

- **Rechecked on the Windows laptop on 2026-12-06.** With Node 25.2.1 and the existing Python 3.14.4 virtual environment, 46 JavaScript/TypeScript tests passed (15 browser module tests and 31 Functions tests). All 29 Python tests passed with a fresh writable pytest temp directory, with one Starlette TestClient deprecation warning. The earlier verification needed the same temp-directory workaround and also passed lint and the dashboard build. These are local checks, not a fresh Node 22/24 or Python 3.12 setup.
- **Packaged Chrome check failed.** `npm run build:extension` exits successfully, but [the bundle builder](scripts/build-extension.js) strips `export function` and leaves `export async function executePracticeOrder` inside a classic content script. `node --check browser/iq-option-reader/content-script.bundle.js` fails with `Unexpected token 'export'` for both the tracked bundle and a rebuild from a Git snapshot. The existing tests import source modules and miss this failure.
- **Cloud state (historical, not rechecked for this refresh).** The prior handoff records an October deployment of four Functions, a successful Telegram menu sync, and a live claim endpoint that rejected the legacy simulator payload with HTTP 412. It records Firestore rules deployment in the preceding release and December read-only checks listing all four Functions as active in `us-central1` with a registered Telegram webhook, zero pending updates, and no last error. These checks do not identify the exact source of the active revision or verify the current Firestore rules, provider entitlements, or a live `/scan`. An earlier Telegram screenshot verifies a `/status` reply, not a market scan or order.
- **CI and device status.** The [October Practice run](https://github.com/Yusufdavid411/Pathfinder-ai-trader/actions/runs/38866883807) and [preceding Demo run](https://github.com/Yusufdavid411/Pathfinder-ai-trader/actions/runs/38852007745) on GitHub Actions both show failure with zero job steps. The earlier session reported a GitHub billing lock. A local bridge listener answered in October with the extension unready. In December the listener did not answer. Chrome installation, a signed-in Practice heartbeat, the live order, and its receipt have not been demonstrated. No always-on host or phone-only execution has been verified. A fresh setup on another computer and a Flutter device build were also outside these checks.

## 3. How it fits together

```text
Telegram /scan and approval → Firebase HTTPS Functions → Firestore request
→ Python bridge → local Chrome extension → signed-in IQ Option Practice tab
→ browser observation → bridge completion → Firestore and Telegram receipt
```

| Code or service                                                                                                                                        | Responsibility                                                                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Firebase Functions source](firebase/functions/src)                                                                                                    | `index.ts` exposes `telegramWebhook`, `syncTelegramCommandMenu`, `bridgeClaimExecution`, and `bridgeCompleteExecution`. `marketData.ts` and `marketScanner.ts` fetch and evaluate FX candles. `patCommands.ts`, `candidateTracking.ts`, `tradingControl.ts`, and `executionRequests.ts` handle chat controls, decisions, queue, and receipts.           |
| [Firestore schema](firebase/firestore/SCHEMA.md) and [rules](firebase/firestore/firestore.rules)                                                       | `signals` stores presented candidates and decisions. `telegram_trading_controls` stores per-chat settings. `execution_requests` holds signed requests and execution state. `system_runtime/broker_bridge` tracks the most recent bridge heartbeat. These collections are server-only. User profiles use a separate `users` collection with owner rules. |
| [Python broker service](services/broker_engine/README.md) and [Windows scripts](scripts/README.md)                                                     | `bridge.py` polls Firebase, verifies signed commands, and submits receipts. `gateway.py` runs the loopback HTTP listener and exchanges readiness, a pending request, and its result with Chrome. The `demo_bridge` script names predate the Practice connector.                                                                                         |
| [Chrome extension](browser/iq-option-reader/README.md)                                                                                                 | Manifest V3 content script, service worker, visible traderoom collector, Practice executor, and diagnostic panel. The worker and manifest expect the bridge at `127.0.0.1:8765`. The quote collector and the [snapshot adapter](broker_engine/iq_option/market-data-adapter.js) do not feed the Telegram scanner.                                       |
| [Python notification service](services/notification_engine/README.md)                                                                                  | Separate local polling prototype for basic Telegram replies. Use a dedicated development bot for it. The hosted Telegram workflow uses Firebase’s webhook and does not depend on this Python runner.                                                                                                                                                    |
| [Trusted API](services/api/README.md), [dashboard](apps/dashboard/README.md), [Flutter client](apps/mobile/README.md), and [shared packages](packages) | Profile API and client foundations. Neither app is required for the Telegram workflow. The [AI Engine](services/ai_engine/README.md) and [Learning Engine](services/learning_engine/README.md) are separate foundations in this repo.                                                                                                                   |

This repository contains the application source, both npm lockfiles, extension bundle, Firebase rules and configuration, and [test-only GitHub Actions workflow](.github/workflows/ci.yml). No second application repository is referenced by the build or deployment configuration. The external pieces are the Firebase/GCP project and persistent data, service identities, Secret Manager, Telegram bot and webhook configuration, market-data provider accounts, and the signed-in IQ Option browser session. Firebase Functions run on Node 22 in `us-central1`. Cloud Functions/Cloud Run, Cloud Build, Artifact Registry, Secret Manager, Firestore, and the configured billing and runtime IAM permissions must remain available. See [Firebase project selection](.firebaserc) and [deployment configuration](firebase.json). Firebase Auth and Storage are client foundations and are outside the Telegram execution path. No tracked hosting or Windows VPS setup exists for the browser or Python bridge.

## 4. Continue on another computer

### Clone, install, build, and test

Use Windows PowerShell for these commands. Install Git, Node 24 for the root workspace (CI uses Node 22 for Functions), and Python 3.12 with the Windows Python launcher. Install desktop Chrome for the Practice flow. Use an authorized GitHub account with access to the repository.

```powershell
git clone --branch master https://github.com/Yusufdavid411/Pathfinder-ai-trader.git
Set-Location Pathfinder-ai-trader
git status --short --branch

npm.cmd ci
npm.cmd --prefix firebase/functions ci
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e './services/api[dev]' -e './services/notification_engine[dev]' -e './services/broker_engine[dev]'

npm.cmd run format:check
npm.cmd run lint
npm.cmd test
.\.venv\Scripts\python.exe -m pytest services/api/tests services/notification_engine/tests services/broker_engine/tests
npm.cmd run build:functions
npm.cmd run build:dashboard
npm.cmd run build:extension
node --check browser/iq-option-reader/content-script.bundle.js
```

The last command is expected to fail until step 1 below is fixed. If pytest reports Windows temp-directory permission errors, give it a new disposable base directory and disable its cache for that run.

```powershell
$patTestTemp = Join-Path ([System.IO.Path]::GetTempPath()) ('pat-pytest-' + [Guid]::NewGuid().ToString('n'))
.\.venv\Scripts\python.exe -m pytest services/api/tests services/notification_engine/tests services/broker_engine/tests -p no:cacheprovider --basetemp "$patTestTemp"
```

### Configuration and access

Create an ignored root `.env.local` using the [.env.example template](.env.example) as a list of names. Add only the settings needed for the service you are running. Leave unused bridge overrides absent because empty overrides can replace working defaults.

| Scope                                                        | Variable names                                                                                                                                                                                                |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Firebase Functions Secret Manager bindings                   | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `TELEGRAM_ALLOWED_CHAT_IDS`, `TWELVE_DATA_API_KEY`, `ALPHA_VANTAGE_API_KEY`                                                                                  |
| Local broker bridge                                          | `TELEGRAM_WEBHOOK_SECRET`, `FIREBASE_PROJECT_ID`, `PAT_BRIDGE_ID`, `PAT_BRIDGE_POLL_SECONDS`, `PAT_BRIDGE_LOCAL_PORT`, `PAT_BRIDGE_CLAIM_URL`, `PAT_BRIDGE_COMPLETE_URL`                                      |
| Local Telegram polling and webhook tools                     | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_CHAT_IDS`, `TELEGRAM_WEBHOOK_SECRET`                                                                                                                                  |
| FastAPI and Google application credentials                   | `FIREBASE_PROJECT_ID`, `GOOGLE_APPLICATION_CREDENTIALS`, `PAT_API_ALLOWED_ORIGINS`                                                                                                                            |
| Dashboard Vite configuration, in `apps/dashboard/.env.local` | `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`, `VITE_FIREBASE_MEASUREMENT_ID` |
| Flutter configuration                                        | `PAT_ENV` (Dart define). `FLUTTER_FIREBASE_PROJECT_ID` appears in the template but currently has no Dart reader.                                                                                              |

- **Firebase/GCP:** Ask the project owner to grant individual access appropriate to the task. Install the [Firebase CLI](https://firebase.google.com/docs/cli) with `npm.cmd install -g firebase-tools`, then use `firebase.cmd login`, `firebase.cmd projects:list`, and `firebase.cmd functions:list --project pathfinder-ai-trader` to confirm access and target. The runtime uses Firebase Admin and needs authorized Firestore access and Secret Manager bindings. The earlier setup needed `roles/datastore.user` and `roles/serviceusage.serviceUsageConsumer` for the Functions runtime account. Check current IAM before changing it. Use approved Google application credentials for live FastAPI auth and obtain web client configuration from the Firebase project's registered app.
- **Secrets and Telegram:** Obtain the local bridge secret through the owner’s authorized secret-sharing process. It must match the target Functions binding because the code reuses it for webhook authentication, bridge authentication, and request signing. The bot owner manages bot access through Telegram BotFather. Use an explicit test chat allowlist and a dedicated bot/project for isolated webhook and queue tests. Keep bot, provider, and signing secrets outside Git. The bridge needs its signing secret but can run without the Telegram bot token or market-data keys.
- **Market data and broker access:** Get provider credentials from the project owner or the authorized Twelve Data and Alpha Vantage accounts. Confirm FX intraday entitlement. Ask the owner to rotate any credential previously exposed in chat or screenshots; recreate access directly through the provider instead of copying from old messages. For authorized Practice testing, sign in to IQ Option directly in Chrome and select Practice. Recreate the Chrome extension installation and login on the destination host.

### Run the Practice flow after fixing the bundle

On the Windows host, start the bridge from the repo root.

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts/start_demo_bridge.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts/demo_bridge_status.ps1
```

In Chrome’s `chrome://extensions`, enable Developer mode, choose **Load unpacked**, and select `browser/iq-option-reader` from the checkout. Sign in and open the Practice traderoom. After rebuilding, reload the extension and refresh the traderoom. Confirm the panel reports `READY` and `PRACTICE`, and `Invoke-RestMethod http://127.0.0.1:8765/health` reports extension readiness.

In the authorized Telegram test chat, use `/execution_status`, choose **Demo** via `/mode`, send `/stake 1`, `/arm`, then `/scan`. Tap **Accept & Queue** on one valid candidate, then compare the receipt with the position in the Practice traderoom. Use `/disarm` after the test. `/emergency_stop` blocks new claims. A click already handed to the extension can still be in progress. Stop the local process with `powershell.exe -ExecutionPolicy Bypass -File scripts/stop_demo_bridge.ps1`.

### Run the other components locally

```powershell
# Dashboard, from the repo root
npm.cmd run dev:dashboard

# API, from the repo root
Push-Location services/api
..\..\.venv\Scripts\python.exe -m uvicorn main:app --reload
Pop-Location
# In another terminal: Invoke-RestMethod http://127.0.0.1:8000/health

# AI Engine health shell, from the repo root, using FastAPI/Uvicorn from the API install
Push-Location services/ai_engine
..\..\.venv\Scripts\python.exe -m uvicorn main:app --reload --port 8001
Pop-Location

# Optional Telegram polling prototype, with a separate bot that has no webhook
powershell.exe -ExecutionPolicy Bypass -File scripts/start_telegram_bot.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts/stop_telegram_bot.ps1
```

For Flutter, install stable Flutter with Dart 3.12 or newer and run `flutter pub get` and `flutter analyze` in `apps/mobile`. The tracked checkout has Dart source without platform runners or runnable tests. To try the shell on Android from a disposable checkout, generate the runner there with `flutter create --platforms=android .`, connect an authorized test device or emulator, then use `flutter run` or `flutter build apk --debug`. Confirm the app identifier and Firebase app registration before attempting live auth.

## 5. Decisions worth keeping

- **Keep Telegram and broker execution separate.** Firebase can answer scans while the laptop is off. Practice order execution still needs an awake host with a working bridge and an open, signed-in Chrome traderoom. Running Python alone on a server cannot replace that browser session. An always-on Windows host was discussed as a future deployment choice.
- **Use explicit approval and keep Real locked.** Demo starts disarmed, mode and stake changes disarm it, and each order needs its own approval. The queue limits each chat to one active request and ten daily requests and bounds the stake. Keep command signing, claim checks, expiry windows, and access controls when changing the executor.
- **Use IQ Option’s own Practice account as the acceptance test.** The old Pathfinder simulator only recorded a local result and was retired as the order path. The repo has no approved public broker order API integration. The current experiment uses visible page controls, which need validation against the real traderoom. A visible Practice position matching the request is the acceptance evidence. DOM notifications alone can be ambiguous.
- **Keep cloud checks distinct from local and live checks.** Previous runs used Twelve Data after the Alpha Vantage FX intraday endpoint required a premium entitlement. Provider access can change. GitHub Actions runs checks only, while deployment and setting a bot webhook are separate operator actions.
- **Treat market data and results honestly.** The scanner's percentage is a heuristic score, not a measured win probability. A provider returning candles does not certify candle freshness or timezone. The Telegram scanner uses general FX data, not the broker's OTC feed; a market-direction outcome from those candles cannot establish what settled at the broker. Verify provider usage and redistribution rights before enabling public market-data delivery or scheduled alerts.

## 6. What is not on GitHub

Before this documentation refresh, the single local branch `master` matched GitHub's default branch `master` at `4f788e5`. There were no local-only branches, unpushed commits, staged or unstaged changes, unignored untracked files, extra worktrees, or stashes. GitHub also had the already-merged reader feature branch from section 2. Recheck with `git status --short --branch`, `git branch -avv`, `git ls-remote --symref origin HEAD`, and `git rev-list --left-right --count HEAD...origin/master` after switching computers.

The ignored local configuration is essential and must be recreated from authorized sources. Reinstall dependencies and rebuild ignored output from the source and lockfiles. Local runtime PID markers, logs, and the polling offset do not move with Git and generally need no migration. Browser extension installation, login, CLI sign-in sessions, cloud data, secrets, service configuration, and historical chat context also do not move with Git. No additional local file was identified as a required build or runtime input. If an operational record needs transferring, use a private channel and retain only the information the next operator needs.

## 7. Next three steps, in order

1. **Fix and verify the packaged Chrome script.** Update the builder so top-level module exports are removed correctly or use a supported bundling approach. Regenerate the tracked bundle and add a check of the actual classic script. Done when a clean build passes `node --check browser/iq-option-reader/content-script.bundle.js` and Chrome loads the extension on the traderoom without a script error.
2. **Prove one end-to-end Practice order on a controlled Windows host.** First verify a manual `/scan` with the authorized test bot: check provider, pair, candle timestamp/timezone, and that stale or unavailable data cannot be used for approval. Use one traderoom tab. Verify account, asset, amount, expiry, direction, and confirmation controls against the live site. Review duplicate delivery and uncertain results before sending a test order. The gateway can return the same pending token to multiple tabs, stale cloud claims can requeue, and the receipt detector can match generic notifications or unrelated position changes. Simulate a disconnect and duplicate delivery in tests, and check IQ Option before retrying any uncertain live attempt. Done when one Telegram approval produces exactly one matching Practice position and receipt, and Real or ambiguous account views cause no click.
3. **Move the proven flow to an always-on host.** Decide who owns the remote Windows session and how it will recover from reboot, browser exit, or broker sign-out. Set up one authorized runner, restrict the test bot to known chats, and add health reporting. Done when a Practice approval from Telegram on a phone yields the matching broker position and receipt with the laptop off, and disconnect/restart drills yield accurate status and no duplicate order.
