# FitMitra Safari PWA — Free Fix v4

A free Safari / Add to Home Screen tracker. No Xcode, paid API, backend or subscription. Existing FitMitra localStorage key (`fitmitra_v2`) is preserved so existing entries remain available when this update replaces the hosted files in the same browser origin.

## Files to upload to the ROOT of the existing `fitmitra` GitHub repository
- `index.html`
- `sw.js`
- `manifest.webmanifest`

## What is fixed
- Daily Review x-callback handling accepts `result`, `output`, `text`, or `shortcutOutput`.
- Imports Steps, Resting HR, HRV, VO2 Max, Walking Distance, Exercise, Active Energy, Respiratory Rate, and Cardio Recovery.
- Same-day sync updates the existing record instead of creating duplicates.
- Local date uses the iPhone's local timezone (India date no longer rolls back around midnight).
- Service worker cache version bumped to v4 so the updated page can replace the old cached page.

## One required Shortcuts check
Open the existing `FitMitra – Daily Review` shortcut. Ensure the final action returns the assembled summary text. If needed, add **Stop and Output** as the last action and feed it the Text action containing the summary. Use labels like:

```text
Steps: 8500
Resting HR: 62
HRV: 45
VO2 Max: 34
Walking Distance: 6.2 km
Exercise: 35 min
Active Energy: 420 kcal
Respiratory Rate: 15
Cardio Recovery: 28
```

Do not create new individual shortcuts. This uses the existing `FitMitra – Daily Review` shortcut.

## Important iOS limitation
Safari/PWA cannot query HealthKit directly or run Shortcuts silently in the background. The user must tap Sync and iOS may switch to Shortcuts. x-callback result delivery depends on iOS and the shortcut returning output; verify on the actual iPhone. If iOS returns without text, paste the displayed summary into the import box.

## Privacy
Logs remain in this browser's localStorage. They are not uploaded to GitHub Pages. GitHub hosts only the static app code. Export backups regularly; browser data clearing can remove local entries.
