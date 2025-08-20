# Warehouse Management System

This is a comprehensive Warehouse Management System built with Spring Boot. It is designed to be deployed for college warehouses, as it was a graduation project for the faculty dean.

## Features

*   **User Roles**: The system supports multiple user roles with different permissions, including:
    *   Admin
    *   Dean
    *   Department Member
    *   Warehouse Keeper
*   **Inventory Management**: Manage items, stock levels, and warehouse information.
*   **Request and Transaction Handling**: Create and manage requests for items, and track all transactions.
*   **Examination and Auditing**: Conduct examinations of warehouse inventory and maintain records.
*   **Database Agnostic**: The system can be configured to work with multiple databases, including MySQL, PostgreSQL, H2, and SQL Server.

## Technology Stack

*   **Backend**:
    *   Java 8
    *   Spring Boot 2.6.6
    *   Spring Data JPA
    *   Spring Web
    *   Jersey (for JAX-RS implementation)
    *   Maven (for dependency management)
*   **Databases Supported**:
    *   MySQL
    *   PostgreSQL
    *   H2 (for in-memory testing)
    *   Microsoft SQL Server
*   **Tooling**:
    *   Lombok

## Prerequisites

Before you begin, ensure you have the following installed on your local machine:

*   JDK 1.8 or later
*   Maven 3.2+
*   Your preferred SQL database (e.g., MySQL, PostgreSQL)

## Getting Started

Follow these instructions to get the project up and running on your local machine for development and testing purposes.

### 1. Clone the repository

```bash
git clone <repository-url>
cd WarehouseManagementSystem
```

### 2. Configure the database

1.  Open the `src/main/resources/application.properties` file.
2.  Update the `spring.datasource.url`, `spring.datasource.username`, and `spring.datasource.password` properties to match your local database configuration.

    **Example for MySQL:**
    ```properties
    spring.datasource.url=jdbc:mysql://localhost:3306/sci_warehouse_management_system?createDatabaseIfNotExist=true&useSSL=false
    spring.datasource.username=your_username
    spring.datasource.password=your_password
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect
    ```

    **Example for PostgreSQL:**
    ```properties
    spring.datasource.url=jdbc:postgresql://localhost:5432/your_database_name
    spring.datasource.username=your_username
    spring.datasource.password=your_password
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
    ```
3.  The application uses `spring.jpa.hibernate.ddl-auto=update`, which means Hibernate will automatically update the database schema based on your entities.

### 3. Build the project

Use Maven to build the project and install dependencies:

```bash
mvn clean install
```

### 4. Run the application

You can run the application using the Spring Boot Maven plugin:

```bash
mvn spring-boot:run
```

The application will start on the default port `8080`.

## API Endpoints Overview

The application exposes RESTful APIs for managing the warehouse. The endpoints are organized by user roles. Here are some examples:

*   **Admin Controller**: `/admin/...`
*   **Dean Controller**: `/dean/...`
*   **Department Member Controller**: `/department-member/...`
*   **Warehouse Keeper Controller**: `/fw-keeper/...`

You can explore the `src/main/java/com/example/demo/controller` package to see all available endpoints.

## Database Schema Overview

The core database entities are located in the `src/main/java/com/example/demo/entity` package. They include:

*   `User`: Stores user information and their assigned `Role`.
*   `Warehouse`: Represents a warehouse.
*   `Item`: Represents an item that can be stored in a warehouse.
*   `Stock`: Represents the quantity of a specific `Item` in a `Warehouse`.
*   `Request`: Represents a request for items made by a user.
*   `Transaction`: Records the movement of items.
*   `Examination`: Represents an audit or examination of the warehouse stock.
