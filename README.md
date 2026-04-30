# live-poll
# LivePoll 🗳️

A lightweight, serverless live polling web app. Create a question, share a QR code, collect answers in real time, and see the results on a pie chart — all from a single HTML file with no backend.

## Features

- Build a poll with up to 4 options
- Set a timer: 1, 2, or 3 minutes
- Generates a QR code and shareable link instantly
- Voters scan and submit from any device on the same network
- Results update live as votes come in
- Pie chart and percentage bar shown when time is up
- All data lives in memory — nothing is stored, nothing persists after the session

## How it works

Poll data is encoded directly into the URL. Voters open that link (or scan the QR), which decodes the poll question from the URL and shows the voting page. Votes are sent back to the host tab using the browser's built-in BroadcastChannel API — no server, no WebSockets, no database.

When the timer runs out, voting is locked and the results chart appears. Refreshing the host tab clears everything.

## Tech stack

| Tool | Purpose |
|------|---------|
| HTML / CSS / Bootstrap 5 | Structure and responsive layout |
| Vanilla JS (ES6) | All logic — no frameworks |
| BroadcastChannel API | Real-time vote sync between tabs |
| qrcode.js (CDN) | Client-side QR code generation |
| Chart.js (CDN) | Pie and percentage bar charts |

## Limitations

- Voters and the host must be on the **same browser / same origin** for BroadcastChannel to work (best for classroom or same-device demo use)
- No data is saved — closing the tab ends the poll permanently
- Not designed for large-scale or cross-device voting without a backend

## Deployment

Upload the single `index.html` file to GitHub Pages or any static host. No build step required.

## Usage

1. Open the app and type your question and options
2. Choose a timer duration
3. Click **Start Poll** — a QR code and link will appear
4. Participants scan or open the link and submit their vote
5. Watch the countdown — results chart appears automatically when time is up
