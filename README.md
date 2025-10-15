# Hospital Management System

A full-stack Hospital Management System with Spring Boot backend and React (Vite) frontend, deployed using Docker with CI/CD best practices.

## 📋 Project Overview

This system provides authentication (signup/login) and hospital module management including:
- User Authentication (Signup & Login with JWT)
- Dashboard with Hospital Modules
- Doctors Management
- Patients Management  
- Appointments Management

## 🏗️ Architecture

### Backend
- **Framework**: Spring Boot 3.4.10
- **Language**: Java 21
- **Database**: MySQL 8.0
- **Security**: Spring Security with JWT
- **Port**: 8081 (local), 8080 (Docker)

### Frontend
- **Framework**: React 19
- **Build Tool**: Vite 7
- **Routing**: React Router DOM
- **HTTP Client**: Axios
- **Port**: 5173

## 🚀 Getting Started

### Prerequisites
- Java 21
- Maven 3.9+
- Node.js 16+
- Docker & Docker Compose
- MySQL 8.0 (for local development)

### Local Development Setup

#### 1. Database Setup
```bash
# Start MySQL container
docker run -d --name mysql-hospital \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=hospital \
  -p 3307:3306 \
  -v mysql-hospital-data:/var/lib/mysql \
  mysql:8.0
```

#### 2. Backend Setup
```bash
cd hospital-backend
chmod +x mvnw
./mvnw clean install -DskipTests
java -jar target/hospital.jar
```

Backend will run on: `http://localhost:8081`

#### 3. Frontend Setup
```bash
cd hospital-frontend
npm install
npm run dev
```

Frontend will run on: `http://localhost:5173`

## 🐳 Docker Deployment

### Deploy with Docker Compose
```bash
cd hospital-backend
docker-compose up --build -d
```

This will:
- Start MySQL database on port 3308 with persistent volume
- Build and deploy backend on port 8080
- Create isolated network for containers

### Verify Deployment
```bash
# Test signup endpoint
curl "http://localhost:8080/auth/signup?username=testuser&email=testuser@gmail.com&password=admin123"

# Expected: User registered successfully!
```

### Docker Architecture
- **MySQL Container**: Stores persistent data in `hospital-mysql-data` volume
- **Backend Container**: Spring Boot application with health checks
- **Network**: Isolated bridge network for secure communication

## 📡 API Endpoints

### Authentication

#### Signup
```bash
# GET method
GET /auth/signup?username=user&email=user@example.com&password=pass123

# POST method
POST /auth/signup
Content-Type: application/json

{
  "username": "user",
  "email": "user@example.com",
  "password": "pass123"
}
```

#### Login
```bash
POST /auth/login
Content-Type: application/json

{
  "username": "user",
  "password": "pass123"
}
```

Returns JWT token for authenticated requests.

## 🔧 Configuration

### Backend Configuration
File: `hospital-backend/src/main/resources/application.properties`

```properties
# Application
spring.application.name=hospital
server.port=8081

# Database (Local)
spring.datasource.url=jdbc:mysql://localhost:3307/hospital
spring.datasource.username=root
spring.datasource.password=root

# JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Docker Configuration
File: `hospital-backend/docker-compose.yml`

Environment variables for containerized deployment:
- `SPRING_DATASOURCE_URL`: jdbc:mysql://mysql:3306/hospital
- `SERVER_PORT`: 8081 (mapped to 8080 externally)

## 📦 Project Structure

```
cicd-lab-exam/
├── hospital-backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/klu/hospital/
│   │   │   │   ├── controller/
│   │   │   │   │   └── AuthController.java
│   │   │   │   ├── entity/
│   │   │   │   │   └── User.java
│   │   │   │   ├── repository/
│   │   │   │   │   └── UserRepository.java
│   │   │   │   ├── security/
│   │   │   │   │   ├── JwtUtil.java
│   │   │   │   │   ├── SecurityConfig.java
│   │   │   │   │   └── UserDetailsServiceImpl.java
│   │   │   │   ├── service/
│   │   │   │   │   └── UserService.java
│   │   │   │   └── HospitalApplication.java
│   │   │   └── resources/
│   │   │       └── application.properties
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── pom.xml
│
└── hospital-frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   └── Navbar.css
    │   ├── pages/
    │   │   ├── Dashboard.jsx
    │   │   ├── Login.jsx
    │   │   └── Signup.jsx
    │   ├── App.jsx
    │   └── main.jsx
    ├── package.json
    └── vite.config.js
```

## 🧪 Testing

### Test Local Backend (Port 8081)
```bash
# Signup
curl -X POST http://localhost:8081/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"username":"john","email":"john@example.com","password":"password123"}'

# Login
curl -X POST http://localhost:8081/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"john","password":"password123"}'
```

### Test Docker Backend (Port 8080)
```bash
# Signup
curl "http://localhost:8080/auth/signup?username=testuser&email=testuser@gmail.com&password=admin123"
```

### Test Frontend
Open browser: `http://localhost:5173`
- Navigate to Signup page
- Register a new user
- Login with credentials
- Access Dashboard

## 🛠️ CI/CD Best Practices

### Docker Multi-Stage Build
- **Build Stage**: Maven with Eclipse Temurin 21
- **Runtime Stage**: JRE Alpine (minimal footprint)
- **Benefits**: Smaller image size, faster deployment

### Volume Management
- **MySQL Data**: Persists across container restarts
- **Volume Name**: `hospital-mysql-data`
- **Location**: Docker managed volume

### Health Checks
```yaml
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
  timeout: 20s
  retries: 10
```

### Container Orchestration
- Sequential startup with `depends_on`
- Health-based dependency management
- Isolated network for security

## 📊 Database Schema

### Users Table
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);
```

## 🔐 Security

- Passwords encrypted with BCrypt
- JWT-based authentication
- CORS enabled for frontend communication
- Spring Security configuration

## 📝 Environment Variables

### Docker Environment
```yaml
# MySQL
MYSQL_ROOT_PASSWORD: root
MYSQL_DATABASE: hospital

# Backend
SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/hospital
SPRING_DATASOURCE_USERNAME: root
SPRING_DATASOURCE_PASSWORD: root
SERVER_PORT: 8081
```

## 🚦 Container Status

```bash
# Check running containers
docker ps

# Check logs
docker logs hospital-backend
docker logs hospital-mysql

# Stop containers
docker-compose down

# Remove volumes
docker-compose down --volumes
```

## 📖 Additional Commands

```bash
# Rebuild without cache
docker-compose build --no-cache

# View container stats
docker stats hospital-backend hospital-mysql

# Execute commands in container
docker exec -it hospital-backend sh
docker exec -it hospital-mysql mysql -uroot -proot hospital
```

## 🎯 Verification URLs

- **Frontend**: http://localhost:5173
- **Backend (Local)**: http://localhost:8081
- **Backend (Docker)**: http://localhost:8080
- **Test Signup**: http://localhost:8080/auth/signup?username=testuser&email=testuser@gmail.com&password=admin123

## 👥 Contributors

- Developed as part of CI/CD Lab Examination

## 📄 License

This project is for educational purposes.

# hospital-management-system-cicd
# hospital-management-system-cicd
