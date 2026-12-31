# Study Tracker Firebase setup

The app now has Google sign-in controls and Firestore cloud sync code. Cloud sync stays disabled until you configure your own Firebase project.

## 1. Create a Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. In Project Overview, add a Web app (</>) named Study Tracker.
3. Copy the Firebase web configuration values.

## 2. Enable Google sign-in
1. Open Authentication → Get started → Sign-in method.
2. Enable Google and select a support email.
3. In Authentication → Settings → Authorized domains, add the domain where Study Tracker is hosted.

## 3. Create Firestore
1. Open Firestore Database → Create database.
2. Create the database.
3. Open its Rules tab and publish the contents of firestore.rules in this repository.

The rules restrict each account to its own users/{uid}/studyTracker document.

## 4. Configure this repository
1. Open firebase-config.js in GitHub and choose Edit.
2. Replace the placeholder values with the exact values from your Firebase Web app:
   apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId.
3. Commit the changes. Never put a Firebase service-account JSON or Admin SDK private key in the web app.

## 5. Sync devices
1. Open Study Tracker on your PC and go to Settings → Cloud sync → Sign in with Google.
2. Use the same Google account on your phone.
3. Press Sync now on the first device to upload its local data.
4. On the other device, press Sync now and choose whether to download the existing cloud copy or upload this device's copy.
5. Once the initial choice is made, future app saves upload automatically.

Before your first sync, export a backup on each device. If cloud data already exists, Sync now asks you to choose download (replaces local data) or upload (replaces cloud data); this version does not merge records.

## Limitations in this first version
- Subjects, tasks, timetable, appointments, study log, revisions, flashcards, focus logs, settings and memo text sync.
- Memo photo attachments are still stored locally in IndexedDB and are not uploaded.
- The Google popup flow is for normal browsers. Android WebView may block popup sign-in; native Android Firebase Authentication, Android OAuth client registration, and SHA fingerprints still need to be completed and tested before Google login can be called working in the installed APK. Package name: com.studytracker.app.
- No cloud sync is active until you configure Firebase and test the first sign-in/sync.
