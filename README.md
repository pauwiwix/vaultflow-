# VaultFlow — Money, Bills & Everything Tracker

A self-contained liquid-glass personal finance web app with Light (green-white glow) and Dark (black-purple glow) themes, animated charts, quick transaction recorder, recurring bills, budgets, goals, and Web Audio + haptic feedback.

## Option 1: Host on GitHub Pages (Instant Web & Mobile App)
1. Upload all files in this folder to a new GitHub repository (`main` branch).
2. Go to **Settings → Pages → Source** and select **GitHub Actions** (uses `.github/workflows/deploy-pages.yml` automatically).
3. Open your live GitHub Pages URL on Android Chrome and tap **Menu (⋮) → Add to Home screen**.

## Option 2: Build an Android `.apk` with Capacitor
Make sure Node.js and Android Studio are installed, then run:
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
In Android Studio, select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
