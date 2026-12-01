# Busy Martin

A Busy Bar–style pixel pomodoro timer for an old iPhone, built as a single web page.

- 25/5 (0.5 credit) and 50/10 (1 credit) focus sessions for WORK, STUDY and OTHER
- Clock, Sofia weather (Open-Meteo) and the current or next Google Calendar event
- History by day, week and month, synced to a Google Sheet through an Apps Script web app
- Night mode from 22:00 to 09:00

The Apps Script URL and key are never stored in this repo. Each phone gets them once from a setup link
(`…/busy-martin/#u=<script url>&k=<key>&d=<device name>`) and keeps them on the device.

Add `?fast` to the URL to run minutes as seconds for testing.

When publishing a change, bump `VERSION` in `index.html` and the number in `version.txt` together: open apps reload themselves (only when no session is running) once they see the new number.
