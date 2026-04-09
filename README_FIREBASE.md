# Plan 3 — Firebase setup

This project is a static site + Firebase backend:
- Hosting serves the HTML pages
- Firestore stores votes
- Cloud Functions provides `/api/submitVotes` and `/api/getResults`

## Pages
- Guest: `/index.html` → `/vote-male.html` → `/vote-female.html` → `/thanks.html`
- Admin: `/admin.html` and `/admin/results.html` (password: `malam`)

## 1) Install prerequisites (once)
- Install Node.js 20+
- Install Firebase CLI:

```bash
npm i -g firebase-tools
```

## 2) Login

```bash
firebase login
```

## 3) Create/select Firebase project
In the Firebase Console:
- Create a new project
- Enable **Firestore Database** (Production mode is fine; rules are managed by `firestore.rules`)

## 4) Initialize in this folder
From this directory:

```bash
firebase init
```

Choose:
- Functions (JavaScript)
- Firestore
- Hosting

When asked:
- **Public directory**: `.` (dot)
- **Configure as a single-page app**: No
- **Set up automatic builds/deploys**: No

## 5) Install function dependencies

```bash
cd functions
npm i
cd ..
```

## 6) Deploy

```bash
firebase deploy
```

After deploy, Firebase will print your Hosting URL (QR should point to that base URL).

## Notes
- This is “one device, one vote” enforcement (similar strength to Tally’s cookie approach).
- If you want stronger enforcement later, we can switch to badge codes or login.

