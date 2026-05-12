📘 Employee Management API – AWS Cloud Deployment Project
📌 Project Overview

This project demonstrates how to build and deploy a Spring Boot REST API connected with a PostgreSQL database on AWS Cloud infrastructure.

Students will learn:

Backend API development using Spring Boot
Database integration with PostgreSQL
AWS EC2 deployment
Linux server management
Production workflow concepts
🎯 Project Objective

The main objective of this project is to understand how a real-world backend application is:

Developed
Connected to a database
Deployed on a cloud server
Managed in a production environment
🏗️ Architecture
Client / Postman
        ↓
Spring Boot REST API (EC2)
        ↓
PostgreSQL Database
🧰 Technologies Used
Technology	Purpose
Java 17	Programming Language
Spring Boot	Backend Framework
PostgreSQL	Database
Maven	Build Tool
AWS EC2	Cloud Server
Git & GitHub	Version Control
Linux (Ubuntu)	Operating System
⚙️ Prerequisites

Before starting, ensure:

AWS EC2 instance is running
Java installed
Maven installed
PostgreSQL installed
Git installed
🚀 Step 1: Clone Repository
git clone https://github.com/<your-username>/<repo-name>.git
cd employee-api
☕ Step 2: Install Java & Maven
sudo apt update
sudo apt install openjdk-17-jdk maven -y

Verify installation:

java -version
mvn -version
🗄️ Step 3: Install PostgreSQL
sudo apt install postgresql postgresql-contrib -y

Start PostgreSQL:

sudo systemctl start postgresql
sudo systemctl enable postgresql
🛠️ Step 4: Create Database

Login to PostgreSQL:

sudo -u postgres psql

Create database:

CREATE DATABASE studentdb;

Set password for postgres user:

ALTER USER postgres PASSWORD 'postgres123';

Exit PostgreSQL:

\q
⚙️ Step 5: Configure Application Properties

Open:

nano src/main/resources/application.properties

Add:

spring.datasource.url=jdbc:postgresql://localhost:5432/studentdb
spring.datasource.username=postgres
spring.datasource.password=postgres123

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
▶️ Step 6: Run Spring Boot Application
mvn spring-boot:run

OR

java -jar target/employee-api.jar
✅ Expected Output
Started EmployeeApiApplication

Application runs on:

http://localhost:8080
📡 API Testing
➕ Add Employee
Endpoint
POST /employees
Example Request
curl -X POST http://localhost:8080/employees \
-H "Content-Type: application/json" \
-d '{
  "name":"John",
  "email":"john@example.com",
  "department":"Cloud"
}'
🔐 Common Errors & Solutions
Error	Cause	Solution
Connection refused	PostgreSQL not running	Start PostgreSQL
SCRAM authentication error	Password missing	Configure datasource password
Access denied	Wrong credentials	Verify username/password
Port already in use	Another app using 8080	Change server port
☁️ AWS Deployment Notes
Open Required Ports in Security Group
Port	Purpose
22	SSH
8080	Spring Boot Application
5432	PostgreSQL (if external access needed)
🧠 Learning Outcomes

After completing this project, students will understand:

REST API development
Spring Boot project structure
PostgreSQL integration
Linux server administration
AWS EC2 deployment workflow
Production-level backend setup
📌 Best Practices Learned
Use environment variables for secrets
Avoid hardcoding passwords
Use Git for version control
Understand cloud deployment architecture
Monitor application logs
👨‍🏫 Instructor Note

Students are expected to:

Complete all deployment steps manually
Understand each command used
Practice troubleshooting independently
Push code regularly to GitHub
📚 End of Document
