# Orders API - MuleSoft Project

A MuleSoft API project for managing orders with GET, POST, and DELETE endpoints.

## Project Structure

```
orders-api/
├── pom.xml                                 # Maven project configuration
├── mule-artifact.json                      # Mule application artifact descriptor
├── src/
│   ├── main/
│   │   ├── mule/
│   │   │   ├── orders-api.xml             # Main API flows (GET, POST, DELETE)
│   │   │   └── global-config.xml          # Global configurations
│   │   └── resources/
│   │       ├── api/
│   │       │   └── orders-api.raml        # RAML API specification
│   │       ├── config.properties          # Application properties
│   │       └── log4j2.xml                 # Logging configuration
│   └── test/
│       └── munit/                          # MUnit test files (to be added)
└── README.md                               # This file
```

## API Endpoints

### 1. GET /api/orders
**Description:** Retrieve a list of all orders

**Request:**
```
GET http://localhost:8081/api/orders
```

**Response (200 OK):**
```json
[
  {
    "orderId": "ORD001",
    "customerName": "John Doe",
    "product": "Laptop",
    "quantity": 1,
    "totalAmount": 1200.00,
    "status": "Pending",
    "orderDate": "2026-03-12T10:30:00Z"
  },
  {
    "orderId": "ORD002",
    "customerName": "Jane Smith",
    "product": "Mouse",
    "quantity": 2,
    "totalAmount": 50.00,
    "status": "Completed",
    "orderDate": "2026-03-11T14:20:00Z"
  }
]
```

### 2. POST /api/orders
**Description:** Create a new order

**Request:**
```
POST http://localhost:8081/api/orders
Content-Type: application/json

{
  "orderId": "ORD003",
  "customerName": "Bob Johnson",
  "product": "Keyboard",
  "quantity": 1,
  "totalAmount": 75.00,
  "status": "Pending",
  "orderDate": "2026-03-12T12:00:00Z"
}
```

**Response (201 Created):**
```json
{
  "message": "Order created successfully",
  "orderId": "ORD003",
  "status": "Created",
  "timestamp": "2026-03-12T12:00:00Z"
}
```

### 3. DELETE /api/orders/{orderId}
**Description:** Delete an order by ID

**Request:**
```
DELETE http://localhost:8081/api/orders/ORD001
```

**Response (200 OK):**
```json
{
  "message": "Order deleted successfully",
  "orderId": "ORD001",
  "status": "Deleted",
  "timestamp": "2026-03-12T12:00:00Z"
}
```

## Prerequisites

- Java 8 or higher
- Maven 3.x
- Anypoint Studio 7.x (optional, for visual development)
- MuleSoft Runtime 4.4.0

## Configuration

Edit `src/main/resources/config.properties` to configure:

- **http.host**: HTTP listener host (default: 0.0.0.0)
- **http.port**: HTTP listener port (default: 8081)

## Running the Application

### Using Maven
```bash
mvn clean package
mvn mule:run
```

### Using Anypoint Studio
1. Import the project into Anypoint Studio
2. Right-click on the project
3. Select "Run As" > "Mule Application"

## Testing the API

### Using cURL

**Get all orders:**
```bash
curl -X GET http://localhost:8081/api/orders
```

**Create an order:**
```bash
curl -X POST http://localhost:8081/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "ORD004",
    "customerName": "Alice Brown",
    "product": "Monitor",
    "quantity": 1,
    "totalAmount": 300.00,
    "status": "Pending",
    "orderDate": "2026-03-12T12:00:00Z"
  }'
```

**Delete an order:**
```bash
curl -X DELETE http://localhost:8081/api/orders/ORD001
```

### Using Postman
1. Import the RAML file from `src/main/resources/api/orders-api.raml`
2. Generate requests from the RAML specification
3. Test each endpoint

## Features

- ✅ RESTful API design following RAML 1.0 specification
- ✅ APIKit router for automatic request validation
- ✅ Comprehensive error handling
- ✅ Structured logging
- ✅ Configurable properties
- ✅ Maven-based build system

## Future Enhancements

- Add database integration for persistent storage
- Implement authentication and authorization
- Add MUnit tests
- Add API documentation portal
- Implement pagination for GET endpoint
- Add search and filter capabilities

## License

This project is for demonstration purposes.