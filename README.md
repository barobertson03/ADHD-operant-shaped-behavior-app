# Quest XP — Android-friendly PWA

A local-first progressive web app for earning XP from daily tasks and redeeming XP for recreation time.

## Included
- Task XP catalog (editable)
- Exercise calculator (miles, pushups, sit-ups)
- XP balance, lifetime XP, levels, weekly/daily stats
- Video game / TV reward redemption at 2 minutes per XP
- Countdown timer for redeemed activity time
- Transaction history
- JSON export/import backups
- Offline cache and installable PWA manifest

## Put it on your Android phone
A PWA must be served from HTTPS (or localhost) to be installable. The easiest route:
1. Create a GitHub repository and upload all four app files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
2. In repository Settings → Pages, deploy from the main branch / root folder.
3. Open the resulting HTTPS Pages URL in Chrome on Android.
4. Chrome menu (⋮) → **Install app** or **Add to Home screen**.
5. Launch Quest XP from the home screen.

You can also host the files on any HTTPS static host. The app stores data in the browser's local storage on that device. Use Settings → Export backup regularly. Clearing Chrome site data can erase the app's saved data.

## Notes
- The countdown records redeemed activity time but does not block or control other Android apps.
- The timer uses an end timestamp, so it can recover the remaining time after the app is backgrounded or closed.
- XP is never deducted except when you redeem a reward.
