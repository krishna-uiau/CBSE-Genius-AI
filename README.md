# CBSE Genius AI — Android starter project

This is an Android Studio project containing a WebView-based starter app.

## Open and build
1. Install Android Studio (latest stable) on a Windows, macOS or Linux computer.
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the `CBSE_Genius_AI_Android` folder.
4. Allow Gradle sync and install the Android SDK requested by Android Studio (API 35).
5. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Android Studio will show the APK location when the build finishes.

## Included
- Black and purple mobile interface
- Class selector for Classes 1–10
- English/Hindi language selector
- Subject and chapter navigation
- AI tutor question screen (demo only)
- Class 10-only board exam section
- Sample paper / previous-paper library placeholders
- A sample maths quiz
- On-device progress counter

## Important limitations
This is a starter prototype, not a production-ready CBSE app.
- The AI tutor is not connected to a live AI model. Add a secure backend/API; never put a secret API key in the Android app.
- Complete, verified CBSE chapter content is not included yet.
- Sample papers and previous-year question papers are not bundled. Add verified, legally usable official PDFs and their source/year metadata.
- Progress is currently stored locally on the device, not synced between devices.
- The current language selector is a starter setting; full translation of all lesson content is still required.
- No ads, subscriptions or payment code is included.

The app is designed to be free for students. Hosting and AI inference may still have operating costs.
