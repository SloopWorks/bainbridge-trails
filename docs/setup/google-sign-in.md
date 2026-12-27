# Google sign-in setup (Android)

The 2026-10-20 setup record describes a Google Cloud project, a consent screen in Testing, a web client and
one Android client for a Trails debug signer. It recorded no Roads or release client. The record cannot
confirm current provider settings or end-to-end sign-in for any row below.

## Match the installed app to the backend

Use the [Android build configuration](../../app/androidApp/build.gradle.kts) to identify the variant.
For each distribution channel, check the package and **SHA-1 of the certificate signing the installed APK**
against an Android OAuth client in the web client's project. Repeat for each distinct signer, even when
the package is unchanged. Switching datasets in Trails debug leaves the package unchanged.

| Variant | Installed package | Signer to check | Backend to verify |
|---|---|---|---|
| `trailsDebug` | `com.bainbridgetrails.app.dev` | Debug certificate on each local or Shipyard APK | Local or production, as selected |
| `roadsDebug` | `com.bainbridgetrails.roads.dev` | Debug certificate on each local or Shipyard APK | Local or production, as selected |
| `trailsRelease` | `com.bainbridgetrails.app` | Direct release certificate or Play app signing certificate | `ApiConfig.PROD_BASE_URL` |
| `roadsRelease` | `com.bainbridgetrails.roads` | Direct release certificate or Play app signing certificate | `ApiConfig.PROD_BASE_URL` |

- For a directly distributed or Shipyard APK, inspect the certificate with `apksigner verify --print-certs <apk>`.
  Use its SHA-1 for OAuth. Shipyard's expected signer field uses SHA-256.
- For Play installs, use the app signing certificate shown in Play Console under **App integrity**.
  The upload key alone cannot establish which certificate signs the installed app. Unsigned CI builds
  and locally debug-signed release tests provide no release sign-in evidence.
- Android debug defaults to the production URL. The [real debug drawer](../../app/AGENTS.md#local-backend)
  can select a local Worker. The in-tree shim has no backend switch. Confirm the active backend before testing.

## Owner checklist

1. Confirm the intended project, consent status and eligible test account. Check or create a web client
   in that project and an Android OAuth client for each required package and signer pair.
2. Use the **web** client ID as the Gradle property `googleWebClientId` for the build. A blank value disables
   the Google button. Credential Manager uses the web ID as the ID token audience.
   The [Worker](../../backend/src/auth.ts) must accept that same web ID in the target
   environment's comma-separated `GOOGLE_CLIENT_IDS`. Neither side needs a web client secret.
   Follow the [owner deployment guide](../../backend/README.md#deploy-owner-only--agents-never-deploy) for changes.
3. On the signed-out **Profile** screen of the intended build, select **Sign in with Google**. Confirm a
   signed-in profile and `POST /v1/auth/google` returning 200 on the intended Worker. The separate local
   dev sign-in flow does not exercise Google OAuth.
4. Record the date, build, variant, channel, signer source and backend environment. Mark the package and
   certificate match, web audience match and sign-in result separately as passed, failed or unchecked.
   Keep account details, certificate fingerprints, client IDs, tokens and raw logs out of the evidence.
