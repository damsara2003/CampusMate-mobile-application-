# CampusMate — separated frontend + backend source

This ZIP keeps the Android Studio WebView app and adds a separate Spring Boot REST backend. Source files are arranged page-by-page / feature-by-feature so they can be edited independently.

## Project map

- `app/src/main/assets/www/index.html` — shared app shell: login, header, sidebar, bottom navigation and page mount point.
- `app/src/main/assets/www/css/styles.css` — complete Black + Gold design system and responsive layout.
- `app/src/main/assets/www/js/app.js` — existing page rendering and UI interactions (dashboard, timetable, study planner, profile, events, sports, model papers, help desk, etc.).
- `app/src/main/assets/www/js/api/client.js` — optional frontend API client for backend calls.
- `app/src/main/java/com/campusmate/MainActivity.java` — Android WebView host and local PDF downloads.
- `backend/src/main/java/com/campusmate/backend/user/` — register/login and user entity/repository.
- `backend/src/main/java/com/campusmate/backend/task/` — study-task entity, repository and CRUD endpoints.
- `backend/src/main/java/com/campusmate/backend/sports/` — sports registration entity, repository and endpoints.
- `backend/src/main/java/com/campusmate/backend/health/` — health check endpoint.
- `backend/src/main/resources/application.properties` — local H2 database config.
- `backend/src/main/resources/application-mysql.properties` — MySQL profile template.

## Run Android frontend
1. Extract the ZIP.
2. Open the `CampusMate` folder in Android Studio.
3. Wait for Gradle Sync, then run the `app` configuration on an emulator/device.

## Run backend (Java 17 + Maven required)
Open a terminal in `CampusMate/backend` and run:
```bash
mvn spring-boot:run
```
Then test `http://localhost:8080/api/health`. H2 data persists under `backend/data/`.
The H2 console is at `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:file:./data/campusmate`, username `sa`, blank password).

### Switch to MySQL
1. Create database `campusmate` in MySQL.
2. Set environment variables `DB_USERNAME` and `DB_PASSWORD`.
3. Run `mvn spring-boot:run -Dspring-boot.run.profiles=mysql`.

## API endpoints
- `GET /api/health`
- `POST /api/auth/register` JSON: `{ "fullName":"Demo Student", "username":"demo1", "email":"demo@example.com", "password":"change-this-password" }`
- `POST /api/auth/login` JSON: `{ "login":"demo1", "password":"change-this-password" }`
- `GET /api/tasks?userId=1`
- `POST /api/tasks` JSON: `{ "userId":1, "title":"Read chapter 1", "description":"Review notes", "completed":false }`
- `PUT /api/tasks/{id}` with the same task JSON
- `DELETE /api/tasks/{id}?userId=1`
- `GET /api/sports?userId=1`
- `POST /api/sports` JSON: `{ "userId":1, "club":"Chess Club", "studentName":"Demo Student", "contact":"demo@example.com" }`
- `DELETE /api/sports/{id}?userId=1`

## Important honest limitation
The current Android UI is still an offline-capable prototype and continues to use local storage for most existing screens. The added Spring Boot API is a separate runnable backend with real database persistence for accounts, study tasks and sports registrations; it is **not yet fully wired into every UI screen**. Login currently returns a prototype response and does not issue a signed JWT; before production use, add token-based authentication, endpoint authorization, password reset verification, and integrate each page with the API. Do not store real sensitive student/payment information in this demo.
