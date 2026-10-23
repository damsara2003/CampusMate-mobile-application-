# File-by-file guide

## Android frontend
- `app/src/main/assets/www/index.html`: app frame and shared navigation.
- `app/src/main/assets/www/css/styles.css`: colors, layout, responsive cards and controls.
- `app/src/main/assets/www/js/app.js`: page logic and interactions for existing screens.
- `app/src/main/assets/www/js/api/client.js`: optional REST client helper.
- `app/src/main/assets/www/images/events/`: event posters.
- `app/src/main/assets/www/images/sports/`: sports club posters.
- `app/src/main/assets/www/papers/`: sample model-paper PDFs.

## Android host
- `app/src/main/java/com/campusmate/MainActivity.java`: WebView activity.
- `app/src/main/AndroidManifest.xml`: Android app permissions and activity declaration.
- `app/build.gradle`: Android app build config.

## Backend
- `backend/src/main/java/com/campusmate/backend/CampusMateBackendApplication.java`: Spring Boot entry point.
- `backend/src/main/java/com/campusmate/backend/config/`: CORS and password hashing configuration.
- `backend/src/main/java/com/campusmate/backend/user/`: account model, repository, registration/login API.
- `backend/src/main/java/com/campusmate/backend/task/`: study task CRUD.
- `backend/src/main/java/com/campusmate/backend/sports/`: sports club registration CRUD.
- `backend/src/main/java/com/campusmate/backend/health/`: service health endpoint.
- `backend/src/main/resources/application.properties`: default H2 database.
- `backend/src/main/resources/application-mysql.properties`: MySQL configuration template.
