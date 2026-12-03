# WayPoint 🧭
### Campus Guide – Rajalakshmi Engineering College

🌐 **Live Website:** https://waypoint-campus-guide.onrender.com/

WayPoint is a campus guide web application developed to help students access campus information, explore locations, participate in discussions, share queries, and interact with the campus community.

## ✨ Features

- **User Authentication** – User registration and login.
- **Campus Directory** – Explore campus locations.
- **Location Search** – Search locations using keywords and categories.
- **Community Discussions** – Create and share campus-related posts.
- **Comments** – Interact with community posts.
- **Issue Reporting** – Submit campus-related issues.
- **Location Management** – Admin-controlled creation, updating, and deletion of campus locations.
- **Responsive Interface** – Accessible web interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java 21 | Backend |
| Javalin 6.7.0 | Web Framework |
| MySQL | Database |
| HTML5 | Frontend Structure |
| CSS3 | Styling |
| JavaScript | Frontend Functionality |
| Maven | Build and Dependency Management |
| BCrypt | Password Hashing |

## 📂 Project Structure

```text
WayPoint-Campus-Guide/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/waypoint/
│       │       ├── Main.java
│       │       ├── Database.java
│       │       ├── AuthController.java
│       │       ├── PostController.java
│       │       ├── CommentController.java
│       │       ├── SearchController.java
│       │       ├── IssueController.java
│       │       └── DAO Classes
│       │
│       └── resources/
│           └── public/
│               ├── index.html
│               ├── directory.html
│               ├── login.html
│               ├── issues.html
│               ├── style.css
│               └── JavaScript files
│
├── pom.xml
├── Dockerfile
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Java JDK 21
- Apache Maven
- MySQL Server

### 1. Clone the Repository

```bash
git clone https://github.com/nareshkumar01062007-rgb/WayPoint-Campus-Guide.git
```

### 2. Navigate to the Project

```bash
cd WayPoint-Campus-Guide
```

### 3. Configure Database

Create a MySQL database:

```sql
CREATE DATABASE waypoint;
```

Configure these environment variables:

```text
WAYPOINT_DB_URL=jdbc:mysql://localhost:3306/waypoint
WAYPOINT_DB_USER=root
WAYPOINT_DB_PASSWORD=your_password
```

Make sure the required database tables are created before running the application.

### 4. Build the Project

```bash
mvn clean compile
```

### 5. Run the Application

```bash
mvn exec:java
```

### 6. Access the Application

Open your browser:

```text
http://localhost:7070
```

## 🔌 API Endpoints

| Endpoint | Description |
|---|---|
| `/api/health` | Application health check |
| `/api/db-test` | Database connectivity check |
| `/api/locations` | Retrieve campus locations |
| `/api/locations/{id}` | Retrieve a specific location |

## 🎯 Project Objective

The objective of WayPoint is to create a connected campus environment where students can easily discover campus locations, share information, participate in discussions, and report issues through a single platform.

## 👨‍💻 Project Information

**Project Name:** WayPoint – Campus Guide

**Institution:** Rajalakshmi Engineering College

**Live Website:** https://waypoint-campus-guide.onrender.com/

---

⭐ If you find this project useful, consider giving it a star!

**Built with ❤️ for a smarter campus experience.**