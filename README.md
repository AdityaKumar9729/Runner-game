# Runner Game

Simple endless runner game ka Android version. Game ek hi HTML file
(`app/src/main/assets/index.html`) mein hai aur Android app use WebView mein
fullscreen chalata hai — internet ki zaroorat nahi hai.

## Features

- Jump + double jump, duck / fast-fall
- Coins (+25 score) aur shield power-up (ek takkar bacha leta hai)
- Score, coins aur distance HUD, best score
- Time ke saath badhti speed, har 250m par level-up
- Pause/resume, restart, sound on/off, game-over screen
- Phone par bade Jhuko/Kudo buttons, tap aur swipe controls

## APK banana

GitHub Actions workflow (`.github/workflows/build-apk.yml`) har push par
debug APK banata hai aur use `v1.0` Release mein `RunnerGame.apk` naam se
publish karta hai. Actions tab se artifact bhi download kar sakte ho.

Local build (Android SDK + JDK 17 chahiye):

```bash
gradle assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

## Install

`RunnerGame.apk` download karke phone par open karo. Android "unknown apps"
ki permission maange to allow kar dena. Ye debug-signed APK hai, Play Store
ke liye nahi hai.
