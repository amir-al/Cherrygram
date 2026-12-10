# Building the fork

The workflow **Build Cherrygram APKs** builds the standalone Android release on every push to `local-features`. It keeps the stable application ID `uz.unnarsx.cherrygram` and uses the upstream SDK 36, NDK 27.2.12479018, CMake 3.22.1, Gradle 8.13 and Java 17. Its outputs are arm64-v8a, armeabi-v7a and universal APKs (as emitted by Gradle), plus SHA-256 checksums.

## Private configuration

Add these Actions repository secrets under Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| CHERRYGRAM_EXTRA_KT_BASE64 | Base64-encoded complete Extra.kt compatible with this source revision, including your own Telegram API credentials and required configuration. |
| CHERRYGRAM_KEYSTORE_BASE64 | Base64-encoded authorized Android signing keystore. |
| CHERRYGRAM_STORE_PASSWORD | Keystore password. |
| CHERRYGRAM_KEY_ALIAS | Signing key alias. |
| CHERRYGRAM_KEY_PASSWORD | Signing key password. |

Use `base64 -w0 FILE` on Linux or `base64 < FILE | tr -d '\n'` on macOS. Never commit these values or send them in chat. The upstream public source omits Extra.kt; its reproducible-build branch provides a starting template but this version may require additional declarations. Obtain your Telegram API credentials at https://my.telegram.org. Firebase configuration should be for your own project before production use.

## Updating an installed app

The identical package ID is **not sufficient**: Android also requires the same signing certificate (or an authorized signing-key rotation lineage), and a version code not lower than the installed app. A new keystore cannot replace the original publisher's signing key. If you have the official Cherrygram installed and do not have its signing key, this build cannot be installed over it on ordinary Android. A fresh install under the same ID requires uninstalling the old app, which can delete local app data and secret chats. Back up anything necessary first. Do not share the original developer's signing key or try to obtain it without authorization.

To run the workflow, enable Actions on the fork if necessary and push to local-features. Download the artifact from the completed run. The workflow excludes the upstream Telegram upload task and does not publish to any external service. No APK is considered built until the workflow has succeeded.

If running a manual workflow from the Actions page, note GitHub requires workflow_dispatch to exist on the default branch. The local-features push trigger works without changing main, when Actions is enabled.
