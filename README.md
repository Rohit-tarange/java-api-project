# Simple Employee Management API

## Description

This project is a lightweight RESTful backend API developed using Java Servlets and Core Java. It demonstrates how to create and retrieve employee records without using a database. Employee data is stored temporarily in memory using Java Collections (`ArrayList`), making it an ideal project for learning Java Servlets, REST APIs, HTTP methods, and Postman testing.

## Key Features

* In-Memory Data Storage: Uses Java Collections (`ArrayList`) to temporarily store employee records.
* RESTful API Design: Implements REST principles using the `/employee` endpoint.
* Create Employee: Add new employee records using the **POST** method.
* Retrieve Employees: Fetch all employee records using the **GET** method.
* JSON Response: Uses the Gson library to send employee data in JSON format.
* Postman Compatible: APIs can be easily tested using Postman.
* Lightweight Backend: No database or frontend framework required.

---

# Technical Stack

* Language: Java (Core Java)
* Backend: Javax Servlet API
* Server: Apache Tomcat 9.x
* JSON Library: Gson
* Data Storage: Java Collections (`ArrayList`)
* Testing Tool: Postman
* IDE: Eclipse IDE / IntelliJ IDEA

---

# API Endpoints

## Get All Employees

http
GET /employee

## Add Employee

http
POST /employee


# HTTP Status Codes

| Status Code               | Description                                          |
| ------------------------- | ---------------------------------------------------- |
| 200 OK                    | Employee data retrieved successfully                 |
| 201 Created               | Employee added successfully *(recommended for POST)* |
| 400 Bad Request           | Invalid request data                                 |
| 500 Internal Server Error | Unexpected server error                              |

---

# How to Run

## Prerequisites

* Java JDK 17 or higher
* Eclipse IDE for Enterprise Java Developers or IntelliJ IDEA
* Apache Tomcat 10.x
* Gson Library
* Postman

## Setup and Execution Steps

1. Clone or download the project.
2. Import it as a Dynamic Web Project.
3. Configure Apache Tomcat in your IDE.
4. Run the project using **Run As → Run on Server**.
5. Open Postman and test the API.

### Base URL

text
http://localhost:8080/YourProjectName/employee

# Testing Using Postman

### POST Request

text
POST http://localhost:8080/YourProjectName/employee

### GET Request

text
GET http://localhost:8080/YourProjectName/employee

