# Shinobi Clash — Offline Android Prototype

A small HTML5 2D fighting prototype wrapped for Android with Capacitor. The game runs locally; it does not require an account, network connection, or online PvP server.

## Included

- `www/index.html` — offline fighting prototype (Naruto-style orange ninja vs dark-haired rival, AI opponent, touch controls).
- `www/assets/concepts/character-skills-ui-concept.png` — character, skill and mobile HUD concept sheet.
- `www/assets/concepts/six-arenas-concept.png` — six arena concept sheet.
- `.github/workflows/build-apk.yml` — GitHub Actions workflow that builds a debug APK.

## Build locally

Requires Node.js 22 and Java 21.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Build with GitHub Actions

1. Create an empty GitHub repository.
2. Extract this ZIP and run the following in the project folder:

```bash
git init
git add .
git commit -m "Initial Shinobi Clash offline Android prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

3. On GitHub, open **Actions** and select **Build Android APK**.
4. Wait for the workflow to finish, open the successful run, then download the `shinobi-clash-debug-apk` artifact.

The APK is unsigned debug output for testing, not a Play Store release build.

## Current prototype limitations

- The character and arena images are concept/reference sheets included as assets; they are not yet sliced into animation-ready sprite atlases or integrated as runtime sprites.
- The current fighters are drawn with canvas shapes. The prototype has separate skill costs, damage and cooldowns, but needs further balancing and animation work.
- Offline AI only. No online PvP, account system, or server is included.
- The workflow creates the native Android project during CI, so the generated `android/` directory is not committed in this starter ZIP.
