# 🚀 CivicFix – Geo-Based Civic Complaint Management Platform

CivicFix is a geo-based civic complaint management platform that enables citizens to report public issues such as garbage accumulation, sanitation problems, and other civic infrastructure concerns using image evidence and geographical location data.

The platform uses geographical coordinates to identify the appropriate municipality and implements duplicate complaint detection using spatial validation.

🌐 **Live Application:** https://civicfix-8w0l.onrender.com

📂 **GitHub Repository:** https://github.com/ankitakr9/civicfix

---

## 📸 Application Screenshots

### Login Page
![CivicFix Login Page](screenshots/login.png)

### Dashboard
![CivicFix Dashboard](screenshots/dashboard.png)

---

## ✨ Features

- **OTP-Based Authentication:** Phone number authentication with OTP generation and temporary storage using Redis.
- **JWT Authentication:** Secures REST API authentication using JSON Web Tokens.
- **Geo-Based Complaint Routing:** Identifies the appropriate municipality using geographical coordinates.
- **Image Upload:** Uploads complaint images to Cloudinary and uses secure HTTPS image URLs.
- **Duplicate Complaint Detection:** Detects nearby duplicate complaints using Haversine distance calculation within a 100-meter radius and a defined time window.
- **Redis Integration:** Stores OTP data temporarily for verification.
- **Complaint Management:** Supports civic complaint submission and tracking.
- **Dockerized Environment:** Uses Docker and Docker Compose for containerized application and local database services.
- **Cloud Deployment:** Deployed on Render with TiDB Cloud (MySQL-compatible database) and Upstash Redis.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 21 |
| Backend Framework | Spring Boot |
| Security | Spring Security, JWT |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL, TiDB Cloud |
| OTP Storage | Redis, Upstash Redis |
| Image Storage | Cloudinary |
| Containerization | Docker, Docker Compose |
| Frontend | HTML, CSS, JavaScript |
| Build Tool | Maven |
| Deployment | Render |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    User[Citizen] --> Frontend[Web Application]
    Frontend --> API[Spring Boot REST APIs]

    API --> Auth[OTP Authentication]
    Auth --> Redis[(Redis)]

    API --> JWT[JWT Authentication]

    API --> ComplaintService[Complaint Service]

    ComplaintService --> DB[(MySQL / TiDB Cloud)]
    ComplaintService --> Cloudinary[Cloudinary Image Storage]

    ComplaintService --> Geo[Geographical Validation]
    Geo --> Municipality[Municipality Routing]
```

---

## 🔄 Application Workflow

1. Citizen enters their phone number.
2. Backend generates an OTP and stores it temporarily in Redis.
3. Citizen verifies the OTP and receives a JWT token.
4. Citizen uploads an image of the civic issue.
5. Image is uploaded to Cloudinary using a secure HTTPS URL.
6. Citizen submits the complaint with its description and geographical coordinates.
7. Backend checks for nearby duplicate complaints using the Haversine distance formula.
8. The complaint is associated with the appropriate municipality based on geographical boundaries.

**Note:** OTPs are currently generated and stored in Redis and printed in backend logs for development and testing. An SMS gateway can be integrated for actual SMS delivery.

---

## 🔌 API Endpoints

### 1. Send OTP

**POST** `/api/auth/send-otp`

Example request:

```json
{
  "phone": "9999999999"
}
```

### 2. Verify OTP

**POST** `/api/auth/verify-otp`

Used to verify the OTP and authenticate the user.

### 3. Upload Image

**POST** `/api/upload`

Content-Type: `multipart/form-data`

Form Data:

```text
file: image.jpg
```

Returns the uploaded Cloudinary image URL.

### 4. Create Complaint

**POST** `/api/complaints`

Example request:

```json
{
  "imageUrl": "cloudinary_image_url",
  "latitude": 28.6139,
  "longitude": 77.209,
  "description": "Garbage on road"
}
```

---

## ☁️ Cloud Deployment

CivicFix is deployed using the following services:

| Service | Purpose |
|---|---|
| Render | Spring Boot application hosting |
| TiDB Cloud | Cloud-hosted MySQL-compatible database |
| Upstash Redis | Cloud Redis for temporary OTP storage |
| Cloudinary | Complaint image storage |
| Docker | Application containerization |

### Deployment Configuration

- Application packaged and deployed using a multi-stage Dockerfile.
- Render automatically provides the application port through the `PORT` environment variable.
- Database and Redis connections are configured using environment variables.
- Cloudinary credentials and JWT secret are configured securely through Render environment variables.
- Sensitive configuration files are excluded from Git using `.gitignore` and `.dockerignore`.

**Live Application:** https://civicfix-8w0l.onrender.com

**Note:** Render's free instance may spin down after inactivity, so the first request can take additional time to respond.

---

## ⚙️ Local Installation and Setup

### Prerequisites

Make sure you have installed:

- Java 21
- Maven
- MySQL 8
- Redis
- Docker Desktop
- Git

### 1. Clone Repository

```bash
git clone https://github.com/ankitakr9/civicfix.git
cd civicfix
```

### 2. Start MySQL and Redis

Run:

```bash
docker compose up -d
```

This starts:

- MySQL on port `3307`
- Redis on port `6379`

### 3. Configure Application Properties

Create an `application.properties` file inside:

```text
src/main/resources/
```

Add your own credentials:

```properties
# MySQL Configuration
spring.datasource.url=jdbc:mysql://localhost:3307/civicfix
spring.datasource.username=root
spring.datasource.password=your_mysql_password

spring.jpa.hibernate.ddl-auto=update
server.port=8080

# Redis Configuration
spring.data.redis.host=localhost
spring.data.redis.port=6379

# Cloudinary Configuration
cloudinary.cloud-name=your_cloud_name
cloudinary.api-key=your_api_key
cloudinary.api-secret=your_api_secret

# JWT Configuration
jwt.secret=your_secure_random_secret
```

**Important:** Never commit `application.properties` or expose API secrets, database passwords, or JWT secrets on GitHub.

### 4. Run the Application

Using Maven Wrapper:

```bash
./mvnw spring-boot:run
```

Or using Maven:

```bash
mvn spring-boot:run
```

### 5. Access Application

Open your browser:

```text
http://localhost:8080/
```

---

## 🐳 Docker Configuration

CivicFix includes Docker configuration for building and running the Spring Boot application.

Build the Docker image:

```bash
docker build -t civicfix .
```

Run the container:

```bash
docker run -d --name civicfix -p 8080:8080 civicfix
```

For cloud deployment, configure the required database, Redis, Cloudinary, and JWT environment variables.

---

## 📁 Project Structure

```text
CivicFix/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/civicFix/civicFix/
│       │       ├── config/
│       │       ├── controller/
│       │       ├── security/
│       │       ├── service/
│       │       └── ...
│       │
│       └── resources/
│           ├── static/
│           └── application.properties
│
├── screenshots/
│   ├── login.png
│   └── dashboard.png
│
├── Dockerfile
├── .dockerignore
├── docker-compose.yml
├── pom.xml
└── README.md
```

---

## 👩‍💻 Author

**Ankita Kumari**

GitHub: https://github.com/ankitakr9

Repository: https://github.com/ankitakr9/civicfix

---

⭐ If you find this project interesting, consider giving the repository a star!