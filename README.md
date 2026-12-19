# Hotel Rajneesh – Android Daily Vegetable Manager

A bilingual (Tamil + English) Android app for recording daily vegetable quantities. Entries are saved locally with Room first. The app then syncs the saved entries to Firebase Firestore when a network connection is available. It retries syncing the local records when the app starts and whenever the user taps Save.

## Features in this starter release
- Tamil / English toggle
- Date navigation (previous / next day)
- Initial vegetable list based on the supplied Hotel Rajneesh sheet
- Quantity in kilograms and received checkbox
- Save daily entry to on-device Room database
- Firebase anonymous sign-in and per-user Firestore cloud backup
- Entry history by date
- Add additional vegetables
- Works offline for local entry; cloud sync requires internet

## Requirements
- Android Studio Ladybug or newer
- JDK 17
- Android SDK 35
- A Firebase project (for cloud backup)

## 1. Open the project
1. Extract this project ZIP.
2. Open the `hotel-rajneesh` folder in Android Studio.
3. Allow Gradle sync to finish. Select JDK 17 if prompted.

## 2. Configure Firebase cloud backup
1. Open https://console.firebase.google.com/ and create a Firebase project.
2. Add an Android app with package name exactly: `com.hotelrajneesh.app`.
3. Download `google-services.json` and place it in the `app/` folder (next to `app/build.gradle.kts`). Do not commit this file to a public repository if you want to keep project configuration private.
4. In Firebase Authentication → Sign-in method, enable **Anonymous**.
5. In Firestore Database, create a database.
6. Publish the following Firestore security rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

The app stores cloud records under `users/{anonymousUid}/dailyEntries/{yyyy-MM-dd}/vegetables/{vegetableName}`. Each installation gets its own anonymous user. This starter does not yet include account linking or restore-to-a-new-phone; keep your Firebase project and app data safe.

## 3. Build the APK
1. In Android Studio, choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
2. Wait for the build to complete.
3. Android Studio shows a notification with **locate**. The debug APK is normally at:
   `app/build/outputs/apk/debug/app-debug.apk`
4. Copy the APK to your Android phone and install it. If Android asks, allow installation from that file manager/source.

For a shareable release APK, choose **Build → Generate Signed Bundle / APK → APK**, create and securely store a signing key, then follow the wizard. Never share your private keystore or passwords.

## 4. Push to GitHub
Create a new empty GitHub repository, then run these commands from this folder:

```bash
git init
git add .
git commit -m "Initial Hotel Rajneesh Android app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/hotel-rajneesh.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Add `google-services.json` locally for Firebase builds; it is intentionally excluded from the repository by `.gitignore`.

## Notes
- Local Room data is saved before cloud sync is attempted.
- If cloud sync fails, the entry remains on the phone and the app retries local records on the next launch or Save action.
- The cloud sync currently uploads local records; it does not download records from a previous phone. A proper multi-device restore and conflict-resolution flow should be added before relying on multiple phones.
- Date is stored in ISO format (`yyyy-MM-dd`) to keep history sortable.

## 5. Build an APK using only your Android phone (GitHub Actions)
You can start the APK build from the GitHub website in your phone browser; Android Studio is not required.

1. Sign in at https://github.com/ and create a **New repository** named `hotel-rajneesh`.
2. Choose **Add file → Upload files** and upload the contents of this project folder (including the hidden `.github` folder). Commit the files to the `main` branch.
3. Open the repository's **Actions** tab. If prompted, enable workflows.
4. Select **Build Hotel Rajneesh APK** and tap **Run workflow** (or wait for the first push workflow to finish).
5. Open the completed workflow run. Under **Artifacts**, download `hotel-rajneesh-debug-apk` and extract the ZIP to get `app-debug.apk`.
6. Tap the APK on your phone and allow your browser/file manager to install apps from that source if Android asks.

**Important:** If you did not add your real Firebase `google-services.json`, the workflow creates a temporary build-only configuration so the APK can compile. Daily entries can still be saved locally, but cloud backup will not work until you add your real Firebase configuration and rebuild. For cloud sync, follow section 2 above. Do not upload private keystores or passwords.
