# FoodBridge

### Smart Food Donation and Management System

FoodBridge is a team-based academic project built to help restaurants share surplus food with NGOs. It provides separate access for restaurants, NGOs and administrators.

## Features

- Restaurant and NGO registration and login
- Restaurant users can publish food donation details
- NGOs can browse and filter available donations
- Verified NGOs can accept donations
- Donation status tracking: Available, Accepted, Picked Up and Completed
- Expired available donations are marked as expired
- Admin users can verify NGO accounts and view users and donations

## Technologies Used

- Java 25
- Spring Boot and Spring MVC
- Thymeleaf, HTML and CSS
- Spring Data JPA / Hibernate
- MySQL
- Spring Security and BCrypt
- Maven

## Project Structure

```text
FoodBridge/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │       ├── static/
│   │       └── templates/
│   └── test/
├── docs/
├── app.py
├── requirements.txt
├── pom.xml
└── README.md
```

## Run the Spring Boot Application

### Requirements

- JDK 25
- MySQL 8 or later
- A terminal or Java IDE

### Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/Chitrita189/FoodBridge.git
   cd FoodBridge
   ```

2. Create the database in MySQL:

   ```sql
   CREATE DATABASE foodbridge;
   ```

3. Open `src/main/resources/application.properties` and update the database URL, username and password for your local MySQL setup.

4. Run the application:

   **Windows:**

   ```bash
   .\\mvnw.cmd spring-boot:run
   ```

   **macOS / Linux:**

   ```bash
   ./mvnw spring-boot:run
   ```

5. Open `http://localhost:8080` in your browser.

## Python Dashboard

The repository also contains `app.py`, a separate Streamlit dashboard. It currently sends requests to a local REST API at `http://localhost:8080`. The current Spring Boot source does not include the API endpoints used by this dashboard, so it should be treated as an experimental, not-yet-integrated component.

## Tests

Run the available Java tests with:

```bash
./mvnw test
```

The current test class contains a basic Spring application context-load test. Additional tests for registration, login, donation creation, role permissions and donation status changes would improve coverage.

## Project Background

This is a team academic project. This repository is a fork of the original project repository: [pvcsemitau/FoodBridge](https://github.com/pvcsemitau/FoodBridge).
