# Bainbridge Trails

Walk every public trail on Bainbridge Island. The app maps the island's trails, matches recorded walks to the
trail sections you cover, and tracks completion per trail and for the whole island, with an optional leaderboard.

| Path | What |
|---|---|
| `app/` | Kotlin Multiplatform app (Compose Multiplatform UI, Android + iOS). See `app/README.md`, `app/AGENTS.md`. |
| `backend/` | Cloudflare Worker + D1 API (auth, coverage sync, leaderboard, moderation). See `backend/README.md`. |
| `pipeline/`, `data/` | Trail data pipeline (sources → canonical trails → PMTiles / dataset in `data/dist/`). |
| `scripts/` | Asset sync, tile/terrain builds, emulator/simulator route replay, session summaries. |
| `docs/` | Product/UX specs and decisions (`docs/mvp/`), spikes, research. |
| `docs/play/`, `app/play/`, `data/play/` | **Play** — opt-in gamification of both goals (marks, Logbook, treasures, kraken, riddles, challenges, the MapFx effects engine, a scheduled content pack served by the Worker). Off by default; the pure app is unchanged when off. Start at [`docs/play/README.md`](docs/play/README.md). |
| `data/roads/`, `pipeline/src/bitrails/roads/` | **Bainbridge Roads** tracks progress on public roads by walking or running. Android builds separate [Trails and Roads flavours](app/androidApp/build.gradle.kts). iOS runs Trails. See [Roads decisions](docs/roads/decisions.md) and the [data spec](docs/roads/data-spec.md). |

## MVP status

The [MVP checklist](docs/mvp/STATUS.md) records Android emulator and iOS simulator checks against a
local backend on `v1/mvp`. Real Google and Apple sign-in were outside those checks.

The app includes onboarding, offline maps (Topo, Light and Dark), trail coverage colours, search, filters,
sorting, directions and community stats. Walk recording provides a Stop notification, live coverage,
results and celebrations. Me shows progress and walk history. Other features include generated display
names, validation and reporting, the leaderboard, account deletion, settings and queued coverage sync.

Google sign-in on Android and Apple sign-in on iOS need the owner checks below. Debug builds also offer
dev sign-in against a local backend.

### Run it

All three builds below use map assets generated in `data/dist/`. Git omits those assets.
Once you have them, run the sync and build commands for your goal from the repository root.

```sh
# Android Trails
scripts/sync-app-assets.sh
(cd app && ./gradlew :androidApp:assembleTrailsDebug)

# Android Roads needs both data/dist/ and data/roads/dist/
ROADS=1 scripts/sync-app-assets.sh
(cd app && ./gradlew :androidApp:assembleRoadsDebug)

# iOS Trails
scripts/sync-app-assets.sh
xcodebuild -project app/iosApp/iosApp.xcodeproj -scheme iosApp -sdk iphonesimulator \
  -destination 'generic/platform=iOS Simulator' build   # iOS simulator
```

For Android, substitute the [target device](app/AGENTS.md#devices) serial for `<serial>` and the same goal
(`trails` or `roads`) for both `<goal>` placeholders in
`adb -s <serial> install -r app/androidApp/build/outputs/apk/<goal>/debug/androidApp-<goal>-debug.apk`.

Start the [local API](backend/README.md#local-development) in a separate terminal. On the Android emulator,
select **Backend → Local wrangler dev** in the SloopWorks debug drawer and confirm the active backend after
restart. A plain clone uses a no-op drawer and defaults to the production URL. See [build flags](app/AGENTS.md#building-and-testing-gradle-root-is-app)
and [local backend notes](app/AGENTS.md#local-backend). Launch the iOS simulator app with `-apiBaseUrl http://localhost:8787`.

### What the owner must supply before release

1. **Google sign-in (Android)** requires a check for each package, signing certificate and target backend.
   The 2026-10-20 setup record covers one Trails debug signer. Use the [OAuth checklist](docs/setup/google-sign-in.md)
   for both Trails and Roads, including each release channel.
2. **Sign in with Apple (iOS):** an Apple Developer team, the Sign in with Apple capability on the bundle id
   (`com.bainbridgetrails.app`, entitlement already in the project), signing team in Xcode; bundle id in the
   backend's `APPLE_CLIENT_IDS` (optional `APPLE_TEAM_ID` / `APPLE_KEY_ID` / `APPLE_PRIVATE_KEY` for revocation).
3. **Backend:** a Cloudflare account; create the D1 database, apply migrations, set `ADMIN_TOKEN` and the vars
   above, deploy — step by step in [`backend/README.md`](backend/README.md#deploy-owner-only--agents-never-deploy).
   The 2026-10-20 setup record describes a temporary deployment. Before publishing, confirm the target domain
   and update `ApiConfig.PROD_BASE_URL` and the iOS metadata URLs together.
4. **Privacy policy URL** (hosted page; the in-app Privacy screen is a summary) and the account-deletion URL
   (`GET /delete-account` on the Worker, `SUPPORT_EMAIL` var) for the store listings.
5. **Store listings:** Play Console app + release signing key, foreground-service (location) declaration with
   video, data-safety form; App Store Connect app, privacy nutrition labels, screenshots and copy.
