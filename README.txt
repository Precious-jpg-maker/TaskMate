# TaskMate (Android-friendly PWA)

## Included
- Add, edit, delete, and complete tasks
- Priority, due dates, optional reminder times, recurring task setting
- Daily/weekly/monthly/one-time chores
- Daily checklist, upcoming tasks, and progress summary
- Saves data locally on the device
- Basic browser notifications while the app is open

## Run it
1. Extract this ZIP.
2. Host the folder on an HTTPS static host (for example, GitHub Pages or Netlify). A service worker/PWA install requires HTTPS (localhost also works for testing).
3. Open the hosted link in Chrome on your Android phone.
4. Use Chrome menu (⋮) > **Add to Home screen** or **Install app**.

## Important reminder limitation
This starter app stores data on the device/browser. Reminder notifications are checked while TaskMate is open; Android/Chrome may suspend background pages, so it cannot guarantee alerts while fully closed. Reliable scheduled notifications while closed require a native Android app or a push-notification backend. Data is stored in this browser's local storage and does not automatically sync to another device.

## Privacy
No account or server is used by this starter version. Tasks remain in the browser storage on the device. Clearing browser site data may erase them.
