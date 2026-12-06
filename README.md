# Campus Study Spot Finder

A Java Spring Boot web application that helps students discover study locations based on Wi-Fi, noise level, charging outlets and crowd level.

## Features

- View sample study locations
- Add, edit and delete study spots
- Search by spot name or location
- Filter by Wi-Fi availability and noise level
- View location details
- Submit ratings and reviews
- Validate required fields
- Store application data in a local H2 file database

## Technology stack

- Java 17
- Spring Boot 3.4.5
- Spring MVC and Thymeleaf
- Spring Data JPA
- H2 Database
- HTML, CSS
- JUnit 5 / Spring Boot Test

## Requirements

- JDK 17 or later
- Internet connection for the first Maven dependency download
- Windows, macOS or Linux

## Run on Windows

1. Extract the project ZIP.
2. Open the extracted `Campus_Study_Spot_Finder` folder in VS Code, IntelliJ IDEA or another Java IDE.
3. Open Terminal in the folder that contains `pom.xml`.
4. Run:

   ```cmd
   .\mvnw.cmd spring-boot:run
   ```

5. Open http://localhost:8080 in your browser.

The first run may take a few minutes because Maven downloads dependencies.

## Run on macOS / Linux

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

## Run tests

Windows:

```cmd
.\mvnw.cmd test
```

macOS / Linux:

```bash
./mvnw test
```

## H2 database console

While the application is running, open http://localhost:8080/h2-console

Use:
- JDBC URL: `jdbc:h2:file:./data/studyspotdb`
- User Name: `sa`
- Password: leave blank

## Main routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | List, search and filter study spots |
| GET | `/spots/new` | Open add form |
| POST | `/spots` | Save a new spot |
| GET | `/spots/{id}` | View details and reviews |
| GET | `/spots/{id}/edit` | Open edit form |
| POST | `/spots/{id}/update` | Update a spot |
| POST | `/spots/{id}/delete` | Delete a spot |
| POST | `/spots/{id}/reviews` | Add a review |

## Notes

This is an MVP intended for learning and portfolio development. It does not yet include user accounts, role-based admin access, map integration, image uploads or production security. Add and test those features before describing them on a resume.
