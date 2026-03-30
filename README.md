Java Login System

Overview

This project is a secure, web-based Login System developed to demonstrate full-stack Java capabilities. It features a clean frontend and a backend that authenticates users against a MySQL database.

The application follows the MVC (Model-View-Controller) pattern and is deployed on an Apache Tomcat web server.

Features

Modern UI: Clean, responsive login form with proper alignment and CSS styling.

Show/Hide Password: Interactive JavaScript toggle for better user experience.

Database Authentication: Secure credential verification using MySQL and JDBC.

Error Handling: Graceful redirection to success or error pages based on login results.

Deployment Ready: Configured for Apache Tomcat 10.x.

Technologies Used

Frontend: HTML5, CSS3, JavaScript

Backend: Java (Servlets API)

Database: MySQL 8.0

Server: Apache Tomcat 10.1.53

Tools: Git, JDK 25

Application Flow

User Input: User enters userId and password on the login page.

Request: Data is sent to the LoginServlet via a POST request.

Processing: Servlet establishes a JDBC connection to the MySQL database.

Validation: A SQL query checks if the credentials exist in the Users table.

Response:

Success: Redirects to success.jsp.

Failure: Displays an error message or redirects to error.jsp.

Project Structure

Login-System/
│
├── src/
│   └── main/
│       └── java/
│           └── LoginServlet.java  # Core authentication logic
│
├── webapp/
│   ├── index.html               # Main login page
│   ├── css/
│   │   └── style.css            # Custom styling
│   ├── success.jsp              # Success landing page
│   └── WEB-INF/
│       ├── web.xml              # Deployment descriptor
│       └── lib/                 # MySQL Connector JAR
│
├── README.md                    # Project documentation
└── database_setup.sql           # SQL script for table creation


Database Setup

Execute the following commands in your MySQL terminal:

CREATE DATABASE internship_db;
USE internship_db;

CREATE TABLE Users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    userId VARCHAR(50) NOT NULL,
    password VARCHAR(50) NOT NULL
);

-- Sample Data
INSERT INTO Users (userId, password) VALUES ('admin@example.com', 'admin123');


How to Run

Environment Setup: Ensure JAVA_HOME and CATALINA_HOME are set in your environment variables.

Database: Start MySQL and run the script above.

Connector: Place the mysql-connector-j-x.x.x.jar in your Tomcat lib folder.

Deploy: Copy the project folder into the webapps directory of your Tomcat installation.

Start Server: Run startup.bat from the Tomcat bin folder.

Access: Open http://localhost:8080/LoginApp/ in your browser.

Learnings

Implementation of JDBC for database connectivity.

Handling HTTP requests and responses using Java Servlets.

Managing Apache Tomcat server environments and deployment flows.

Structuring a web project for scalability and readability.

Author

Kiranmai Meghana
B.Tech, ANITS
