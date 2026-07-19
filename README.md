# Monthly Savings Tracker

A simple, private savings tracker — sign in with Google, log savings entries whenever you add money, and remove any entry at any time. Synced across devices via Firebase.

## Features
- Google sign-in (your data is private to your account only)
- Add an entry: amount + optional note (e.g. "July savings")
- Delete any entry, anytime
- Running total + optional savings goal with a progress bar

## Setup (one-time)

### 1. Create/reuse a Firebase project
Go to [console.firebase.google.com](https://console.firebase.google.com/) and create a new project (or reuse an existing one, like the one from your Base Metrics app).

### 2. Enable Google sign-in
**Build → Authentication → Sign-in method → Google → Enable**

### 3. Create a Firestore database
**Build → Firestore Database → Create database** (start in production mode).

### 4. Set Firestore security rules
Go to the **Rules** tab in Firestore and replace the default rules with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /savers/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;

      match /entries/{entryId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

This ensures each person can only read or write their own savings data — nobody else's.

### 5. Get your Firebase config
**Project settings (gear icon) → General → Your apps → Web app (</> icon)** — register an app if you haven't, then copy the `firebaseConfig` object.

### 6. Paste your config into `index.html`
Open `index.html` and replace this block near the bottom with your actual values:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 7. Add your GitHub Pages domain as an authorized domain
**Authentication → Settings → Authorized domains → Add domain** → add `abdulsamad2030.github.io` (same step you did for Base Metrics).

## Deploy
No build tools needed — push `index.html` straight to a repo and enable GitHub Pages (`main` branch, `/root`).

## By
Abdulsamad Murtala Haruna — Kano, Nigeria
