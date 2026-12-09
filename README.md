# Full Stack Blog Application

A full-stack blog application built using **Java Spring Boot, React.js, and MySQL**. It allows users to register, log in, and manage their blog posts securely.

## Features

- User registration and login
- JWT-based authentication
- Secure password hashing using BCrypt
- Create, view, edit, and delete blog posts
- User-specific post access
- RESTful API integration
- Protected endpoints using Spring Security
- React-based user interface

## Technologies Used

**Frontend**
- React.js
- JavaScript
- HTML5
- CSS3
- Axios
- Vite

**Backend**
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- JWT

**Database**
- MySQL

**Tools**
- VS Code
- Git and GitHub
- Maven

## Project Structure

```text
Full-Stack-Blog-Application/
│
├── blog-frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
│
├── src/
│   ├── main/
│   │   ├── java/com/rishi/blog/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   ├── entity/
│   │   │   ├── exception/
│   │   │   ├── repository/
│   │   │   ├── security/
│   │   │   └── service/
│   │   └── resources/
│   │       └── application.yaml
│   └── test/
│
├── pom.xml
├── mvnw
└── test-api.http
```

## Setup and Installation

### Prerequisites

- Java 21
- Node.js and npm
- MySQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/rishitha-spec/Full-Stack-Blog-Application.git
cd Full-Stack-Blog-Application
```

### 2. Create the MySQL database

```sql
CREATE DATABASE blogdb;
```

### 3. Configure environment variables

Configure the following environment variables before starting the backend:

| Variable | Purpose |
|---|---|
| DB_URL | MySQL database URL |
| DB_USERNAME | MySQL username |
| DB_PASSWORD | MySQL password |
| JWT_SECRET | Secret key for JWT signing |
| PORT | Backend port (default 8080) |
| FRONTEND_URL | Frontend origin (default localhost:5173) |

Never commit actual passwords or JWT secrets to GitHub.

### 4. Start the backend

From the project root:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend URL: `http://localhost:8080`

### 5. Start the frontend

Open another terminal:

```bash
cd blog-frontend
npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/posts` | Retrieve authenticated user's posts |
| POST | `/api/posts` | Create a post |
| PUT | `/api/posts/{id}` | Update a post |
| DELETE | `/api/posts/{id}` | Delete a post |

Protected endpoints require a valid JWT token in the Authorization header.

## Security

- JWT-based authentication
- BCrypt password encryption
- Spring Security authorization
- Stateless session management
- CORS configuration
- User ownership validation for blog post operations

## Author

**Rishi**

GitHub: https://github.com/rishitha-spec

## License

This project was developed for learning and demonstration purposes.
