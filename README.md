# Malabar Transit 3D

Kerala Bus Simulator - Vite + Three.js + Capacitor 6, landscape-first.

## Run web
```bash
npm install
npm run dev
```
## Multiplayer server
```bash
npm run server
```
Set VITE_WS_URL in .env for production.
## Android APK
```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
In Android Studio: Build > Build APK. Landscape lock is in capacitor.config.json + src/mobile/capacitorInit.js; also set android:screenOrientation="landscape" in AndroidManifest activity.

## Assets to plug in
See public/models/README.md, public/textures/README.md, public/audio/README.md. Without them, procedural Kerala fallback (chassis/skeleton/full body, Malayalam shop signs, potholes, coconut palms) runs immediately.
