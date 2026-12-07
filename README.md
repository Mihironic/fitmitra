# FitMitra Safari v5

Free Safari PWA. Upload these four files to the root of the existing GitHub Pages repository.

## Included
- Local-only daily logs and backup/restore.
- Food diary automatically estimates calories and protein from supported food names and portions using a small offline rule-based reference. Estimates are approximate; unknown foods will not receive invented numbers.
- Apple Watch metrics can be imported from the existing FitMitra – Daily Review Shortcut output.
- Dashboard displays today's synced steps, HRV, active energy and exercise, plus latest RHR and VO2 max.

## Important iOS limitation
Safari/PWA cannot directly read HealthKit. The existing Shortcuts integration uses x-callback-url, but iOS may return the callback to Safari rather than the Home Screen web app. Safari browser and installed Home Screen web app storage may be isolated. If the callback lands in Safari, use the displayed output and import it into the Home Screen app; this is a platform limitation, not a background sync. True automatic HealthKit access requires a native app.

## Food estimate limitations
Offline estimates cover common portions/foods (rice, roti, dal, eggs, rohu/fish, chicken, paneer, sabzi, fruit, roasted chana, curd). They are not nutrition-label values and depend on actual portion, recipe and oil. Add specific quantities; unsupported foods will not be assigned made-up calories.
