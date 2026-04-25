BBE Staff Training Tracker - Firebase Version

Steps:
1. Create Firebase project.
2. Add a Web App and paste the Firebase config into firebase-config.js.
3. Enable Firestore Database.
4. Enable Firebase Storage.
5. Upload index.html, style.css, app.js, firebase-config.js to GitHub Pages.
6. Open the website and click Load Default Rules.

Temporary test Firestore rules:
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} { allow read, write: if true; }
  }
}

Temporary test Storage rules:
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} { allow read, write: if true; }
  }
}

Important: These test rules are open. Use only for testing. Add login/authentication before real company rollout.
