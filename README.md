# FitMitra Safari PWA — Free build

This is the Safari / Add to Home Screen version. It does not require Xcode, a paid API, a paid backend, or a subscription.

## Included
- Home dashboard, weight and waist history, food diary, activity log, yoga/meditation log, daily and weekly checklists, progress chart, backup and restore.
- Local browser storage on the iPhone.
- Apple Watch shortcut launcher for the existing shortcuts: Steps, Exercise, Active Energy, Resting Heart Rate, HRV, Walking Distance, VO₂ Max, Respiratory Rate, Cardio Recovery, and Daily Review.
- Daily Review uses an x-callback URL to try to return the shortcut output to this PWA. Recognised labelled values (steps, resting HR, HRV, VO₂ max, walking distance) are imported. A paste/import fallback is included.

## Install on iPhone
1. Host the `FitMitra` folder on a free HTTPS static host (for example, GitHub Pages).
2. Open the HTTPS site in **Safari** on the iPhone.
3. Tap Share → **Add to Home Screen** → Add.
4. Open FitMitra from the Home Screen.
5. Open the Watch tab and tap **Sync Apple Watch data**.

## Shortcut integration limitations
- Existing shortcut names are referenced exactly as created: `FitMitra – Steps`, `FitMitra – Exercise`, `FitMitra – Active Energy`, `FitMitra – Resting Heart Rate`, `FitMitra – HRV`, `FitMitra – Walking Distance`, `FitMitra – VO₂ Max`, `FitMitra – Respiratory Rate`, `FitMitra – Cardio Recovery`, and `FitMitra – Daily Review`.
- iOS may switch to the Shortcuts app. Safari/PWA cannot read HealthKit directly or guarantee a silent background run.
- Return-to-app data transfer depends on the iOS Shortcuts x-callback behavior and must be tested on the user's iPhone. If the callback does not return text, paste the Daily Review output into the import box.
- The import parser needs labelled output such as `Steps: 8500`, `Resting HR: 62`, `HRV: 45`, `VO2 Max: 34`, `Walking Distance: 6.2 km`. Other fields from the shortcut are retained in the returned text but are not currently mapped to the dashboard.
- No sleep shortcut is included because the user previously reported that it has no data.

## Privacy
Data is stored in localStorage in the browser/PWA on this device. Export a backup regularly. Clearing website data or removing the web app may remove local data. This is not an encrypted medical-record system and does not upload health data to a server.
