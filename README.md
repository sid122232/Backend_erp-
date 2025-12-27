# ⚙️ ERP Backend – Spring Boot & MongoDB

This repository contains the **backend implementation of an ERP (Enterprise Resource Planning) system**, built using **Spring Boot** and **MongoDB**.

The backend exposes RESTful APIs that are consumed by a **separate frontend application**.  
MongoDB must be **running before starting the server**.

---

## 🌐 Project Overview

The ERP Backend is responsible for:
- Business logic
- Data persistence
- Authentication & authorization
- API communication with frontend

It follows a **layered architecture** for scalability and maintainability.

---

## ✨ Key Features

- RESTful API architecture  
- MongoDB integration for data storage  
- Layered structure (Controller, Service, Repository)  
- Centralized configuration management  
- Filter-based request handling  
- CORS support for frontend integration  

---

## 🛠️ Tech Stack

- **Java**
- **Spring Boot**
- **Spring Data MongoDB**
- **MongoDB**
- **Maven**
- **REST APIs**

---
## 📂 Project Structure
Backend_erp/
├── .mvn/
├── src/
│ └── main/
│ ├── java/com/project/erpSystem/
│ │ ├── Config/ # Configuration classes
│ │ ├── Controller/ # REST controllers
│ │ ├── Service/ # Business logic
│ │ ├── Repository/ # MongoDB repositories
│ │ ├── model/ # Entity / document models
│ │ ├── filter/ # Request filters
│ │ ├── util/ # Utility classes
│ │ └── ErpSystemApplication.java
│ └── resources/
│ ├── application.properties
│ └── application.yml
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md

## 🔐 Authentication & Security

This ERP backend uses **JWT (JSON Web Token)** for authentication and authorization.

### Authentication Flow:
1. User logs in with valid credentials
2. Backend generates a JWT token
3. Token is sent to the frontend
4. Frontend sends the token in the `Authorization` header
5. Backend validates the token for secured endpoints

### Authorization Header Format:

## 📦 Build Tool Requirement

This project uses **Maven** as the build and dependency management tool.

Before running the backend, ensure **Maven is installed** on your system.

## 🟢 Start MongoDB (Required)

### Windows
```bash
mongod
```
### Linux / macOS
```
sudo systemctl start mongod
```
### Clone the repository
```
git clone https://github.com/sid122232/Backend_erp.git
```
### Navigate to project directory
```
cd Backend_erp
```
### Configure MongoDB connection
Edit application.properties:
```
spring.data.mongodb.uri=mongodb://localhost:27017/erp_db
spring.data.mongodb.database=erp_db
server.port=8080
```
## Build the project
```
mvn clean install
```
### Run the application
```
mvn spring-boot:run
```

Backend server runs at:
http://localhost:8080

.

🔐 CORS Configuration

To allow frontend access, ensure CORS is configured.
```
@CrossOrigin(origins = "http://localhost:5173")
@RestController
public class ExampleController {
    // API endpoints
}
```
🔗 Frontend Integration

Frontend runs on a separate repository

Communicates using REST APIs

Only requirement is proper CORS policy

📌 Future Enhancements

JWT-based authentication

Role-based access control (RBAC)

Pagination & filtering

API documentation using Swagger

Production-ready security configuration

📄 License

This project is created for educational and demonstration purposes.

### Check Maven Installation:
```bash
mvn -v
```
## ⚠️ Prerequisites (IMPORTANT)

Before running the backend, ensure the following are installed and configured:

- **Java 17+**
- **Apache Maven**
- **MongoDB (must be running before starting the server)**

Failure to start MongoDB before running the application will result in connection errors.

### The backend implements **stateless authentication** using JWT, making it suitable for scalable and distributed systems.


