# Note Pad

A teacher's notebook: class groups with homework and tests, topics checklist, test schedule and notes.
Sign in with Google; data syncs through Firestore (`users/{uid}/data/notebook`) and works offline.

Live: https://notepad2145.web.app

## Deploy
Every push to `main` deploys to Firebase Hosting through `.github/workflows/deploy.yml`.
It needs one repository secret, `FIREBASE_SERVICE_ACCOUNT`: the JSON key from
Firebase console → Project settings → Service accounts → Generate new private key.

Manual deploy instead: `firebase deploy --only hosting`
