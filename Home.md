# Project Documentation
## 1. Project Overview
This project is a REST API built with Node.js, TypeScript, and Express. It supports basic CRUD operations (Create, Read, Update, and Delete) for managing Products, which are objects that contain details such as name, category, and metadata about their creation and updates (createdBy, updatedBy). The project uses a service-controller pattern to organize code, enhancing maintainability and separation of concerns. API documentation is provided with Swagger, allowing easy interaction and testing of the endpoints.

## 2. System Requirements
* Node.js: v20.10.0
* Yarn: Yarn is the package manager used for this project. If you do not have Yarn installed, install it globally using:

`npm install --global yarn`

## 3. Installation of Node.js and Yarn
To ensure the project works correctly, make sure that you have the following versions installed:

* Node.js v20.10.0: You can check your version by running:

`node -v`

If you're using nvm (Node Version Manager), you can install this specific version using:

`nvm install 20.10.0`
`nvm use 20.10.0`

* Yarn: To check if Yarn is installed, run:

`yarn -v`

If you don’t have Yarn, install it using:

`npm install --global yarn`

## 4. Installation Steps

### 4.1. Clone the Project
To start working on this project, clone the repository from the source:

`git clone <repository-url>`


`cd my-node-project`

### 4.2. Install Dependencies
Use Yarn to install all the necessary dependencies:

`yarn install`

### 4.3. Set Up Environment Variables
Create a .env file in the root directory of the project and define the PORT environment variable:

`PORT=5000`

### 4.4. Start the Project
To start the project in development mode with automatic reload using nodemon, run:

`yarn run dev`

This will start the server on port 5000 (or any port defined in your .env file).

### 4.5. Folder Structure

![image](https://github.com/user-attachments/assets/62c09bc1-1ffd-4aef-b591-0e346ad1e08b)

## 5. API Endpoints
* **GET** `/api/products` – Get all products with pagination support.
* **GET** `/api/products/:id` – Retrieve a specific product by ID.
* **POST** `/api/products` – Create a new product.
* **PUT** `/api/products/:id` – Update an existing product by ID
* **DELETE** `/api/products/:id` – Delete a product by ID

## 6. Design Pattern

This project follows the Service-Controller Pattern, a common design pattern used in REST APIs to organize code for scalability, maintainability, and testability. Here's a breakdown:

### 6.1 Controller Layer

The controller layer manages HTTP requests and responses. It does not contain any business logic; instead, it delegates this to the service layer.

* **File**: `src/controllers/productController.ts`
* **Responsibilities:**
   * Receive HTTP requests from the routes.
   * Delegate business logic to the service layer.
   * Send the appropriate HTTP response back to the client.

### 6.2 Service Layer

The service layer contains the business logic, handling CRUD operations and interacting with the database. This separation ensures the controller remains focused solely on request management.

* **File**: `src/services/productService.ts`
* **Responsibilities:**
    * Manage the in-memory data store.
    * Perform CRUD operations (create, read, update, delete).
    * Abstract away the complexities of data manipulation from the controller.

### 6.3 Routing Layer
The routing layer defines the available API endpoints and maps them to the respective controller functions.

* **File**: `src/routes/productRoutes.ts`
* **Responsibilities**:
    * Define the HTTP routes for CRUD operations.
    * Delegate the actual execution of the routes to the controller functions.

### 6.4 Routing Layer
The validation layer ensures data integrity by validating input data before it reaches the service layer. It uses Joi or similar validation libraries.

* **File**: `src/validators/productValidator.ts`
* **Responsibilities**:
    * Validate incoming data for each route.
    * Prevent invalid data from reaching the service layer.

### 7 Swagger Documentation

The API is documented with Swagger, accessible at /api-docs. The documentation provides detailed descriptions, including available routes, request parameters, request/response examples, and error codes.

To access the Swagger documentation:
    * Start the server.
    * Open your browser and navigate to http://localhost:5000/api-docs.

### 8 Swagger Documentation

### 8.1 Unit Tests
Unit tests focus on testing individual components in isolation, particularly the service layer where the business logic is implemented. These tests ensure that each function behaves as expected without requiring a running server or database connection.

* Test Framework: Jest
* Testing Files: Located in src/tests/productService.test.ts
* Responsibilities:
   * Test each CRUD operation in ProductService.
   * Mock database interactions to isolate logic.


### 8.2 Integration Tests
Integration tests validate the full stack of the application, testing API endpoints to ensure they behave correctly when interacting with the database and other services. These tests verify that data flows correctly through the layers (routing, controller, service, database).

* Testing Tool: Supertest
* Testing Files: Located in src/tests/productApi.test.ts
* Responsibilities:
   * Test API endpoints for CRUD operations.
   * Verify correct HTTP status codes and response structures.
   * Ensure that endpoints handle errors as expected.
   
### 8.3 Running the Tests
To run the tests, execute the following command:

`npm test`


### 9. Summary
This project is designed with modularity and maintainability in mind, using TypeScript and a well-organized structure with controllers, services, routes, and validation layers. The Swagger documentation and comprehensive testing strategy ensure that the API is robust, maintainable, and easy to understand for future development or onboarding.