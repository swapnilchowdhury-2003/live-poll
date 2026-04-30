```markdown
# LivePoll 🗳️

A serverless live polling web app. Create a question, share a QR code, collect 
votes from any device in real time, and see the results on a chart — all from 
a single HTML file.

## Live Demo

https://your-username.github.io/live-poll/

## Features

- Create a poll with up to 4 options
- Set a timer: 1, 2, or 3 minutes
- Generates a QR code and shareable link instantly
- Voters scan from any device on any network
- Results update live as votes come in
- Pie chart and percentage bar shown when time is up
- Poll data is deleted from Firebase automatically when the timer ends

## How it works

The host creates a poll and gets a QR code linking to the same page with the 
poll data encoded in the URL. Voters scan the QR, pick an option, and their 
vote is written to Firebase Realtime Database. The host tab listens for changes 
and updates the chart instantly. When the timer runs out, the poll node is 
deleted from Firebase — nothing is stored permanently.

## Tech stack

| Tool | Purpose |
|------|---------|
| HTML / CSS / Bootstrap 5 | Structure and responsive layout |
| Vanilla JS (ES6) | All logic — no frameworks |
| Firebase Realtime Database | Live vote sync across devices |
| qrcode.js | Client-side QR code generation |
| Chart.js | Pie and percentage bar charts |

## Setup

This app uses Firebase Realtime Database. To run your own instance:

1. Go to console.firebase.google.com and create a project
2. Enable Realtime Database and set rules to allow read/write
3. Register a web app and copy the Firebase config
4. Replace the `firebaseConfig` object in `index.html` with your own
5. Deploy to GitHub Pages or any static host

## Deployment

No build step required. Upload `index.html` to GitHub Pages:

1. Create a public repository
2. Upload `index.html`
3. Go to Settings → Pages → Deploy from branch → main → Save
4. Your app will be live at `https://your-username.github.io/repo-name/`

## Usage

1. Open the app and enter your question and options
2. Choose a timer duration (1, 2, or 3 minutes)
3. Click **Start Poll** — a QR code and shareable link will appear
4. Participants scan the QR or open the link on their device
5. Results chart appears automatically when the timer ends
6. Poll data is wiped from Firebase after the session

## Limitations

- No authentication — anyone with the link can vote
- One vote per session is enforced client-side only
- Not designed for large-scale polling (Firebase free tier applies)

## License

MIT
```
