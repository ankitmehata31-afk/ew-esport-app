# EW ESPORT

A starter Android app shell for Free Fire community tournaments, built with Capacitor 6.

## Included
- Responsive black/red gaming UI
- Sample Bermuda, Lone Wolf and Clash Squad community events
- Free match join flow and local activity history
- Local demo player profile
- Non-cash demo points display
- GitHub Actions workflow to build a debug APK

## Build APK with GitHub
1. Create a GitHub repository named `ew-esport-app`.
2. Upload all files and folders from this project to the repository root.
3. Commit/push to the `main` branch.
4. Open the repository's **Actions** tab.
5. Select **Build EW ESPORT APK** and run it, or wait for the push workflow.
6. Open the completed workflow run, scroll to **Artifacts**, and download `ew-esport-debug-apk`.
7. Extract the ZIP to get `app-debug.apk`.

## Important before public launch
This is a working UI prototype, not a production tournament platform. Data is stored locally on one device and can be changed by the user. There is no real OTP, cloud database, secure organizer/admin role, verified match result system, payment gateway or cash-out feature. Do not collect real payments or promise cash rewards using this prototype. For a real release, add a secure backend, server-side authorization, privacy policy, age-appropriate safeguards and organizer moderation. Keep API keys and admin credentials on the server, never in the app's HTML or GitHub repository.

## App identity
- App name: EW ESPORT
- Package ID: `com.ewesport.app`
- Web assets: `www/`
