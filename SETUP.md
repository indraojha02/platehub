# PlateHub — Full Business App starter

This project is a React + Vite marketplace with a Firebase integration path and Capacitor Android wrapper.

## Included
- Customer-facing home, caterer discovery, filters, caterer profile and quotation enquiry.
- Customer email/password sign-in and registration.
- Caterer registration with pending approval.
- Caterer package management starter.
- Admin approval interface (admin role must be assigned securely in Firestore).
- Bengali / English language toggle for core navigation and landing content.
- Responsive layout for mobile and desktop.
- Capacitor configuration for Android packaging.
- Firestore security rules starter.

## 1. Requirements
Install Node.js 20 LTS or newer, npm, and Android Studio (for Android builds).

## 2. Install
```bash
npm install
cp .env.example .env
```

## 3. Create Firebase project
1. Open https://console.firebase.google.com/ and create a project named PlateHub.
2. Add a Web App in Project settings and copy its Firebase config into `.env`.
3. Enable Authentication → Sign-in method → Email/Password.
4. Create Firestore Database.
5. Publish the contents of `firestore.rules` in Firestore → Rules.
6. Create a `users` document whose document ID is your Firebase Auth UID and set `role: "admin"` to grant the first administrator. Do this manually in the Firebase Console; public signup intentionally cannot create admins.

Example `.env`:
```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project
VITE_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```
Restart Vite after changing `.env`.

## 4. Run website
```bash
npm run dev
```
Build:
```bash
npm run build
```

## 5. Android app
Install Android Studio and the Android SDK, then:
```bash
npm run android:add
npm run android:sync
npm run android:open
```
In Android Studio, build an APK/AAB from the generated Android project.

## Important production work still required
This is a functional starter, not a production-certified marketplace. Before accepting real customers or payments:
- Deploy and test Firestore rules with the Firebase Emulator Suite.
- Move privileged admin operations to trusted Cloud Functions / server-side code and use Firebase custom claims for admin roles.
- Add server-side validation, rate limiting, anti-spam and abuse controls.
- Add image upload/storage with file type and size validation.
- Add a real review moderation and reporting workflow.
- Add privacy policy, terms, consent, deletion/export flows and support contact.
- Add push notifications (FCM), email/SMS verification and password recovery UX.
- Implement payments only through a compliant payment provider; never store card details.
- Add booking status workflows, availability conflict checks, audit logs and backups.
- Replace demo caterer records and Unsplash photos with verified partner data and licensed assets.

## Demo data
When Firestore is not configured, the app displays clearly labeled sample caterer listings. Demo data is not a real business directory and cannot receive cloud-persisted bookings.

## 6. PlateHub Firebase project configuration
A `.env` file has been prepared with the Firebase Web App configuration supplied by the project owner. Keep `.env` private in source control (it is ignored by `.gitignore`). Firebase Web API keys are identifiers, not admin credentials; apply HTTP referrer restrictions in Google Cloud when the final website domain is known.
