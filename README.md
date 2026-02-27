# Landon Hotel Reservations
### WGU D387 – Advanced Java

**Student:** Tanner Abraham
**Student ID:** 012121915

A full-stack hotel reservation scheduling application built with a **Spring Boot Java back end** and an **Angular front end**. This project was modified to include multithreaded internationalization, time zone conversion, currency display, and containerized deployment via Docker.

---

## Features

- **Multilingual Welcome Messages** — Displays a welcome message in both English and French using Java resource bundles, with a separate thread for each language
- **Currency Display** — Reservation prices displayed in USD ($), Canadian dollars (C$), and euros (€)
- **Time Zone Conversion** — Live presentation times displayed simultaneously in ET, MT, and UTC
- **Dockerized Deployment** — Application packaged into a single Docker image for containerized deployment

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Back End | Java 17, Spring Boot |
| Front End | Angular, TypeScript |
| Build Tool | Maven |
| Containerization | Docker |
| Cloud Provider | AWS (ECS + ECR) |

---

## Project Structure

```
hotel-reservations/
├── Dockerfile
├── pom.xml
├── mvnw / mvnw.cmd
├── src/
│   ├── main/
│   │   ├── java/edu/wgu/d387_sample_code/
│   │   │   ├── config/
│   │   │   │   ├── ApiConfig.java
│   │   │   │   ├── ConversionConfig.java
│   │   │   │   └── DatabaseConfig.java
│   │   │   ├── convertor/
│   │   │   │   ├── ReservationService.java
│   │   │   │   ├── ReservationServiceImpl.java
│   │   │   │   ├── RoomService.java
│   │   │   │   └── RoomServiceImpl.java
│   │   │   ├── entity/
│   │   │   │   ├── ReservationEntity.java
│   │   │   │   └── RoomEntity.java
│   │   │   ├── internationalization/
│   │   │   │   ├── TZConvert.java            # Time zone conversion logic
│   │   │   │   ├── TZConvertController.java   # REST controller for time zones
│   │   │   │   ├── WelcomeMessage.java        # Threaded welcome message logic
│   │   │   │   └── WelcomeController.java     # REST controller for welcome messages
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── rest/
│   │   │   ├── D387SampleCodeApplication.java
│   │   │   ├── H2Bootstrap.java
│   │   │   └── ServletInitializer.java
│   │   ├── resources/
│   │   │   ├── translation.properties         # Base resource bundle
│   │   │   ├── translation_en_US.properties   # English translations
│   │   │   ├── translation_fr_CA.properties   # French (Canadian) translations
│   │   │   ├── application.properties
│   │   │   └── static/                        # Built Angular front end
│   │   └── UI/                                # Angular source code
│   │       ├── src/app/
│   │       ├── angular.json
│   │       └── package.json
│   └── test/
└── target/
    └── D387_sample_code-0.0.2-SNAPSHOT.jar
```

---

## Getting Started

### Prerequisites
- Java 17
- Node.js
- Maven
- Docker
- IntelliJ IDEA (Ultimate Edition)

### Run Locally

**1. Clone the repository:**
```bash
git clone https://github.com/TannerAbraham/hotel-reservations.git
cd hotel-reservations
```

**2. Build the JAR:**
```bash
mvn package -DskipTests
```

**3. Run the application:**
```bash
java -jar target/D387_sample_code-0.0.2-SNAPSHOT.jar
```

**4. Open in browser:**
```
http://localhost:8080
```

---

## Docker Deployment

**1. Copy the JAR to project root:**
```bash
cp ./target/D387_sample_code-0.0.2-SNAPSHOT.jar ./D387_sample_code-0.0.2-SNAPSHOT.jar
```

**2. Build the image:**
```bash
docker build -t d387-landon-hotel .
```

**3. Run the container:**
```bash
docker run --name D387_012121915 -p 8080:8080 d387-landon-hotel
```

**4. Verify it's running:**
```bash
docker ps
```

---

## Internationalization

Resource bundles are located in `src/main/resources/`:

| File | Language |
|------|----------|
| `translation_en_US.properties` | English (US) |
| `translation_fr_CA.properties` | French (Canadian) |

Each language is loaded and displayed using a dedicated thread via Java's `ResourceBundle` and `Locale` classes. The `WelcomeMessage.java` class implements `Runnable` and handles the threaded execution.

---

## Time Zone Conversion

`TZConvert.java` handles converting a single presentation time into all three required zones:

- **ET** — Eastern Time
- **MT** — Mountain Time
- **UTC** — Coordinated Universal Time

The converted times are exposed via `TZConvertController.java` and displayed on the front end.

---

## Cloud Deployment

This application is designed to be deployed to **AWS** using the following services:

1. Build and push the Docker image to **Amazon Elastic Container Registry (ECR)**
2. Deploy using **Amazon Elastic Container Service (ECS)** with a Fargate launch type
3. Configure the task definition to expose port 8080
4. Attach a load balancer for traffic routing and auto-scaling

---

## License

This project was completed as part of WGU's D387 Advanced Java course. Please do not publicly distribute solution code.
