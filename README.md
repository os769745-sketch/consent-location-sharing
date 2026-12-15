# Near — consent-first location sharing

A small, dependency-free web prototype for inviting trusted contacts by phone number and sharing a **one-time** location link only when you choose.

## Run it

Open `index.html` in a modern browser. Browser geolocation generally requires HTTPS; `localhost` is also treated as a secure context. For a live hosted version, enable GitHub Pages or serve the file from another HTTPS host.

## What it does

- Accepts a phone number and opens your messaging app with an invitation you can review and send.
- Requests your browser's location only after you tap **Get my location** and grant permission.
- Prepares a map link in a text message only after you tap **Prepare share message**. You still confirm sending in your messaging app.
- Keeps contact numbers and coordinates in page memory only. They are cleared when the page is closed; **Stop & clear** removes the current location immediately.

## Important limitations

A phone number cannot reveal someone's location. The recipient must choose to open the invite and explicitly grant their own location permission. This static prototype has no server, accounts, SMS delivery service, or live location relay. Messages are opened on your device and are never sent automatically. Live sharing between devices would require a secure backend, authentication, short-lived sharing sessions, and a clear opt-in/opt-out flow for every participant.

This prototype uses the browser's native geolocation permission and generates a Google Maps URL when you choose to share. Do not use it to track anyone without their knowledge and consent.
