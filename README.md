# First Rest API Spring (Task 2)

## Project Description
This is a backend REST API application developed for the Vistula University assignment. It manages a product catalog allowing users to create, read, update, and delete (CRUD) products.

The application is built using a layered architecture (Controller, Service, Repository, Domain) and utilizes an in-memory H2 database with Hibernate/JPA for data persistence.

**Tech Stack:**
* Java 17
* Spring Boot 3.2.1
* Spring Web (REST API)
* Spring Data JPA (Hibernate)
* H2 Database (In-memory)
* SpringDoc OpenAPI (Swagger UI)

---

## How to Run
1.  Ensure you have **Java 17** and **Maven** installed.
2.  Navigate to the project root directory.
3.  Run the application using the command:
    ```bash
    mvn spring-boot:run
    ```
4.  The application will start on port `8080`.

---

## API Documentation (Swagger UI)
The project includes Swagger UI for easy testing and documentation of endpoints.
* **URL:** `http://localhost:8080/swagger-ui/index.html`

![Swagger UI Screenshot](screenshots/swagger_ui.png)
*![img.png](img.png)*

---

## Database Console (H2)
The application uses an H2 in-memory database. You can inspect the raw data directly.
* **URL:** `http://localhost:8080/console`
* **JDBC URL:** `jdbc:h2:mem:testdb`
* **User:** `sa`
* **Password:** (leave empty)

![H2 Console Screenshot](screenshots/h2_console.png)
*![img_1.png](img_1.png)*

---

## Use Cases & Endpoints

### 1. Create a Product (POST)
Creates a new product in the database.
* **URL:** `POST /api/v1/products`
* **Body:**
    ```json
    {
      "name": "New Product"
    }
    ```
* **Response:** `201 Created`

### 2. Get All Products (GET)
Retrieves a list of all available products.
* **URL:** `GET /api/v1/products`
* **Response:** `200 OK`
    ```json
    [
      {
        "id": 1,
        "name": "New Product"
      }
    ]
    ```

### 3. Get Product by ID (GET)
Retrieves a single product details.
* **URL:** `GET /api/v1/products/{id}`
* **Example:** `GET /api/v1/products/1`
* **Response:** `200 OK`

### 4. Update Product (PUT)
Updates the name of an existing product.
* **URL:** `PUT /api/v1/products/{id}`
* **Body:**
    ```json
    {
      "id": 1,
      "name": "Updated Name"
    }
    ```
* **Response:** `200 OK`

### 5. Delete Product (DELETE)
Removes a product from the database.
* **URL:** `DELETE /api/v1/products/{id}`
* **Response:** `204 No Content`

---

## Exception Handling
The application handles errors gracefully. If you try to access a product that does not exist (e.g., ID 999), the API returns a clear JSON error message with a `404 Not Found` status.

* **Example Response:**
    ```json
    {
      "message": "Product with 999 not found"
    }
    ```