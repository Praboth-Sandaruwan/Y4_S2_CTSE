# Product Microservice

This is a simple RESTful microservice built with Spring Boot for managing products. It uses an in-memory H2 database for persistence and Swagger (OpenAPI) for API documentation.

## Features

- **Product Management**: Create, Read, Update, and Delete (CRUD) operations for Products.
- **In-Memory Database**: Uses H2 database for runtime data storage.
- **API Documentation**: Integrated Swagger UI for interactive API exploration.

## Technologies Used

- Java 17
- Spring Boot 3.4.2
- Spring Web
- Spring Data JPA
- H2 Database
- Springdoc OpenAPI (Swagger)

## Prerequisites

- Java 17 or higher installed.
- Maven (optional, as `mvnw` wrapper is included).

## Getting Started

### 1. Clone the Repository

If you haven't already, clone this repository or extract the project files.

### 2. Build the Project

Open a terminal in the project root directory and run:

```bash
./mvnw clean install
```

### 3. Run the Application

Start the Spring Boot application:

```bash
./mvnw spring-boot:run
```

The application will start on port `8080`.

## API Documentation (Swagger UI)

Once the application is running, you can access the interactive API documentation at:

👉 [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

You can test all endpoints (`GET`, `POST`, `DELETE`) directly from this interface.

## Database Console (H2)

You can access the in-memory database console at:

👉 [http://localhost:8080/h2-console](http://localhost:8080/h2-console)

Use the following credentials:

- **JDBC URL**: `jdbc:h2:mem:testdb`
- **User Name**: `sa`
- **Password**: _(leave empty)_
- **Driver Class**: `org.h2.Driver`

## API Endpoints

| Method   | Endpoint         | Description            |
| :------- | :--------------- | :--------------------- |
| `POST`   | `/products`      | Create a new product   |
| `GET`    | `/products`      | Get all products       |
| `GET`    | `/products/{id}` | Get a product by ID    |
| `DELETE` | `/products/{id}` | Delete a product by ID |

## Project Structure

```
src/main/java/com/sliit/product_service
├── controller
│   └── ProductController.java  # REST Controller
├── model
│   └── Product.java            # JPA Entity
├── repository
│   └── ProductRepository.java  # Data Access Layer
└── ProductServiceApplication.java # Main Entry Point
```
