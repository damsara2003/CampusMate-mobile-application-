# CampusMate – Faculty Portal Update

## Open in Android Studio
1. Extract this ZIP.
2. Open the `CampusMate` folder in Android Studio.
3. Let Gradle sync. If Android Studio asks for an SDK, set it in Settings > Android SDK.
4. Run the `app` configuration on an emulator/device.

## Faculty portal
On the student sign-in screen, choose **Faculty Portal**.
1. Select one of the five faculties.
2. Continue to Faculty Login or choose Register faculty.
3. Register a faculty account, then sign in with the registered email/username and password.
4. The dashboard is scoped to the registered faculty code and can record student enrollment and payment values.
5. Use Logout to return to faculty selection.

Supported faculties:
- FACULTY OF BUSINESS
- FACULTY OF COMPUTING
- FACULTY OF ENGINEERING
- FACULTY OF SCIENCE
- FACULTY OF POSTGRADUATE & PROFESSIONAL ADVANCEMENT

## Edit the UI
- `app/src/main/assets/www/index.html` — page structure
- `app/src/main/assets/www/css/styles.css` — colours, spacing, forms, cards, responsive layout
- `app/src/main/assets/www/js/app.js` — page behaviour, faculty selection, registration/login, dashboard and local demo data
- `app/src/main/java/com/campusmate/MainActivity.java` — Android WebView wrapper

## Important data/security note
This CampusMate ZIP is a local/offline Android WebView prototype. Faculty accounts and faculty enrollment/payment records are saved in WebView local storage on the device, not a central server database. Accounts are not shared between devices, and the demo password reset changes the local prototype account only. Do not use real sensitive student/payment data or deploy this for production until a secure backend database, server-side password hashing, authorization and recovery flow are integrated.


Dashboard update: The Faculty Portal shortcut is located in the TODAY'S CLASSES card on the student dashboard. Open it from there to access faculty selection, login, and registration.
