# Student Management System

A Java-based Student Management System built with **Spring Boot 4**, **Spring Data JPA**, **Hibernate**, **MySQL**, **Spring Security**, and **Thymeleaf**. The project is designed to manage student information and course enrolments through a server-rendered web application.

<p align="center">
  <a href="https://managestudent-java.onrender.com"><strong>🚀 Open Live Application</strong></a>
</p>

> **Live demo:** https://managestudent-java.onrender.com  
> The application is hosted on Render and uses a MySQL database hosted on Railway. The first request after inactivity may take some time while a free instance starts.

---

## ✨ Features

- **Student management** — create, view, edit, and manage student records.
- **Course management** — organize courses used by the application.
- **Course enrolment** — assign students to one or more courses.
- **Authentication and security** — Spring Security-based login and protected application routes.
- **Server-side validation** — validate submitted form data.
- **Persistence** — store application data in MySQL through Spring Data JPA and Hibernate.
- **Layered backend structure** — separate application responsibilities across controllers, services, repositories, entities, and DTOs.
- **Centralized configuration** — configure database credentials and server port through environment variables.
- **Cloud deployment** — containerized Spring Boot application deployed on Render.

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot 4.1.0 | Application framework |
| Spring MVC | Web and request handling |
| Spring Data JPA | Data access |
| Hibernate | ORM |
| MySQL | Relational database |
| Spring Security | Authentication and authorization |
| Thymeleaf | Server-side HTML templates |
| Bean Validation | Input validation |
| ModelMapper | Object mapping |
| Maven | Build and dependency management |
| Docker | Containerization |
| Render | Application hosting |
| Railway | Managed MySQL hosting |

## 🏗️ Application Architecture

The application follows a layered architecture:

```text
Browser
   |
   v
Thymeleaf Views
   |
   v
Controller Layer
   |
   v
Service Layer
   |
   v
Repository Layer
   |
   v
Spring Data JPA / Hibernate
   |
   v
MySQL Database
```

## 🚀 Live Deployment

- **Application:** https://managestudent-java.onrender.com
- **Application hosting:** Render
- **Database hosting:** Railway MySQL
- **Container build:** Docker

The deployed application reads its database configuration from environment variables. Do not commit database passwords or other secrets to GitHub.

### Render environment variables

Configure these values in the Render service's **Environment** settings:

| Variable | Description |
|---|---|
| `DB_URL` | JDBC URL of the Railway MySQL database, using the Railway TCP proxy host and port |
| `DB_USERNAME` | Railway MySQL username |
| `DB_PASSWORD` | Railway MySQL password |

The application also uses Render's `PORT` environment variable when provided by the platform.

## 💻 Run Locally

### Prerequisites

- JDK 17
- Maven 3.9+ (or use the included Maven Wrapper if available)
- MySQL 8+

### 1. Clone the repository

```bash
git clone https://github.com/Gaurav-71-suthar/managestudent.git
cd managestudent/managestudent
```

### 2. Create the database

Create a MySQL database named:

```sql
CREATE DATABASE manage_student;
```

### 3. Configure database credentials

The application reads these environment variables:

- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`

For a local MySQL instance, the JDBC URL can be:

```text
jdbc:mysql://localhost:3306/manage_student?useSSL=false&serverTimezone=UTC
```

Set the username and password to match your local MySQL account. Alternatively, update the local defaults in `src/main/resources/application.properties`. Never commit real credentials.

### 4. Run the application

Using Maven:

```bash
mvn spring-boot:run
```

Or package and run:

```bash
mvn clean package
java -jar target/managestudent-0.0.1-SNAPSHOT.jar
```

Open:

```text
http://localhost:8080
```

## 🐳 Docker

The project includes a Dockerfile for building and running the Spring Boot application.

From the application directory:

```bash
docker build -t managestudent .
docker run -p 8080:8080 \
  -e DB_URL="jdbc:mysql://<host>:<port>/manage_student?sslMode=REQUIRED" \
  -e DB_USERNAME="<username>" \
  -e DB_PASSWORD="<password>" \
  managestudent
```

Replace the placeholders with your own database connection details. Keep secrets out of source control and terminal screenshots.

## 📁 Project Structure

The Spring Boot application is located in the `managestudent/` directory of this repository.

```text
managestudent/
├── src/
│   └── main/
│       ├── java/                 # Spring Boot application source
│       └── resources/
│           ├── templates/        # Thymeleaf views
│           └── application.properties
├── Dockerfile
└── pom.xml
```

## 🔐 Security Notes

- Database credentials are supplied through environment variables.
- Do not upload `.env` files, passwords, private keys, or production secrets.
- Use strong passwords for application and database accounts.
- Review authentication and authorization rules before exposing the application publicly.

## 📚 What This Project Demonstrates

- Building a Java web application with Spring Boot
- Implementing MVC-based request handling
- Using Spring Data JPA and Hibernate for persistence
- Designing a layered service/repository architecture
- Integrating Spring Security
- Working with Thymeleaf templates and validation
- Mapping objects with DTOs and ModelMapper
- Connecting an application to a cloud-hosted MySQL database
- Containerizing and deploying a Spring Boot application

## 👨‍💻 Author

**Gaurav Suthar**

- GitHub: [@Gaurav-71-suthar](https://github.com/Gaurav-71-suthar)
- Repository: [managestudent](https://github.com/Gaurav-71-suthar/managestudent)

---

If you find this project useful, consider giving the repository a ⭐.
