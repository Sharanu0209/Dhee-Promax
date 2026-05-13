# Prodhee Student Management Application

A comprehensive student management system built with Java, JSP, Servlets, and MySQL.

## Features
- Student registration and login
- Course management
- Payment processing
- Admin dashboard
- Student dashboard
- Transaction history

## Prerequisites
- Java 11 or higher
- Maven 3.6+
- MySQL 5.7+
- Tomcat 9+ (for running the application)

## Setup Instructions

### 1. Database Setup
Import the database schema:
```bash
mysql -u root -p < student_db.sql
```

Update the database connection in `src/main/java/in/ps/studentapp/connection/Connector.java`:
```java
String url = "jdbc:mysql://localhost:3306/student_db";
String user = "root";
String password = "your_password";
```

### 2. Build the Project
```bash
mvn clean install
```

This will create a WAR file at `target/studentapp.war`

### 3. Deploy to Tomcat
- Copy `target/studentapp.war` to your Tomcat `webapps/` directory
- Start Tomcat: `catalina.bat run` (Windows) or `./catalina.sh run` (Linux/Mac)
- Access the application at `http://localhost:8080/studentapp`

## Project Structure
```
src/
├── main/
│   ├── java/in/ps/studentapp/
│   │   ├── admin/       - Admin classes
│   │   ├── connection/  - Database connection
│   │   ├── dao/         - Data Access Objects
│   │   ├── dto/         - Data Transfer Objects
│   │   ├── servlet/     - Servlet controllers
│   │   └── test/        - Test classes
│   └── webapp/
│       ├── *.jsp        - JSP pages
│       ├── CSS/         - Stylesheets
│       ├── WEB-INF/     - Web configuration
│       └── META-INF/    - Application metadata
```

## Available Maven Commands
```bash
mvn clean              # Clean build artifacts
mvn compile            # Compile the project
mvn test               # Run tests
mvn package            # Build WAR package
mvn install            # Install to local repository
```

## Technologies Used
- **Backend**: Java, Servlets, JDBC
- **Frontend**: JSP, HTML, CSS, JavaScript
- **Database**: MySQL
- **Build Tool**: Maven
- **Server**: Apache Tomcat

## License
MIT
