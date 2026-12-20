# DARK AI Android starter

Native Android starter project for DARK AI.

## Build an APK with GitHub Actions
1. Upload the contents of this folder to the root of your GitHub repository.
2. Open the repository's **Actions** tab.
3. Select **Build DARK AI APK** and run it, or push a commit to `main`.
4. Open the completed workflow run and download the `DARK-AI-debug-apk` artifact.
5. Extract the downloaded ZIP and install `app-debug.apk` on your Android phone. Android may ask you to allow installs from that browser/file manager.

## Current starter features
- Native Kotlin + Jetpack Compose UI
- Home dashboard and bottom navigation
- Feature screens and local demo toggles
- Basic session-only budget total
- AI chat screen placeholder

## Not yet connected
AI chat backend, keyboard spell-check/IME, floating overlay service, Gmail OAuth and bank email parsing, notification access, and call handling. These require separate secure integrations and Android permissions.

Never put an OpenAI API key in this Android app source or in GitHub. Use a secure backend and store the key as a server secret.
