# Golang-todo

# Go Todo API - Documentation

## Overview

A RESTful Todo API built with Go, using the Chi router for HTTP routing and MongoDB (via mgo driver) for data persistence. The application provides a simple task management system with full CRUD (Create, Read, Update, Delete) operations and graceful shutdown capabilities.

## Technology Stack

- **Language**: Go (Golang)
- **Web Framework**: Chi Router
- **Database**: MongoDB
- **Database Driver**: mgo.v2
- **Renderer**: thedevsaddam/renderer
- **Architecture**: RESTful API

## Features

- ✅ Create new todo items
- ✅ Retrieve all todos
- ✅ Update existing todos (title and completion status)
- ✅ Delete todos by ID
- ✅ Graceful server shutdown
- ✅ Request logging middleware
- ✅ JSON API responses
- ✅ Home page template rendering

## Installation & Setup

### Prerequisites

```bash
# Go 1.13+ required
go version

# MongoDB installation
# Ensure MongoDB is running on localhost:27017
mongod --version
```

### Dependencies

```bash
# Install required packages
go get github.com/go-chi/chi
go get github.com/go-chi/chi/middleware
go get github.com/thedevsaddam/renderer
go get gopkg.in/mgo.v2
go get gopkg.in/mgo.v2/bson
```

### Configuration

Default configuration constants in `main.go`:

```go
hostName   = "localhost:27017"  // MongoDB connection
dbName     = "demo_todo"        // Database name
collection = "todo"             // Collection name
port       = "9000"             // Server port
```

### Running the Application

```bash
# Run the application
go run main.go

# Or build and run
go build -o todo-api main.go
./todo-api
```

Server will start on: `http://localhost:9000`

## Database Schema

### MongoDB Collection: `todo`

| Field | Type | Description | Required |
|-------|------|-------------|----------|
| _id | ObjectId | Unique identifier (auto-generated) | Yes |
| title | string | Todo item title | Yes |
| completed | boolean | Completion status | Yes |
| createdAt | timestamp | Creation timestamp | Yes |

### Example Document

```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "title": "Complete project documentation",
  "completed": false,
  "createdAt": ISODate("2024-11-27T10:30:00Z")
}
```

## API Endpoints

### Base URL
```
http://localhost:9000
```

### 1. Home Page (Web Interface)

**Endpoint**: `GET /`

**Description**: Renders the home page template

**Response**: HTML page

**cURL Example**:
```bash
curl http://localhost:9000/
```

---

### 2. Get All Todos

**Endpoint**: `GET /`

**Description**: Retrieves all todo items from the database

**Response Format**: JSON

**Status Codes**:
- `200 OK`: Success
- `102 Processing`: Database error

**Success Response**:
```json
{
  "data": [
    {
      "ID": "507f1f77bcf86cd799439011",
      "title": "Complete documentation",
      "completed": false,
      "created_at": "2024-11-27T10:30:00Z"
    },
    {
      "ID": "507f1f77bcf86cd799439012",
      "title": "Review pull requests",
      "completed": true,
      "created_at": "2024-11-27T11:00:00Z"
    }
  ]
}
```

**Error Response**:
```json
{
  "Message": "Failed to fetch todo",
  "error": "error details"
}
```

**cURL Example**:
```bash
curl -X GET http://localhost:9000/
```

---

### 3. Create Todo

**Endpoint**: `POST /`

**Description**: Creates a new todo item

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**:
```json
{
  "title": "New todo item"
}
```

**Status Codes**:
- `201 Created`: Todo created successfully
- `400 Bad Request`: Missing or invalid title
- `102 Processing`: Database error

**Success Response**:
```json
{
  "message": "Todo created succesfully",
  "todo_id": "507f1f77bcf86cd799439011"
}
```

**Error Response** (Missing Title):
```json
{
  "message": "The title is required"
}
```

**cURL Example**:
```bash
curl -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries"}'
```

---

### 4. Update Todo

**Endpoint**: `PUT /{id}`

**Description**: Updates an existing todo's title and completion status

**URL Parameters**:
- `id`: MongoDB ObjectId (24-character hex string)

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**:
```json
{
  "title": "Updated title",
  "completed": true
}
```

**Status Codes**:
- `200 OK`: Todo updated successfully
- `400 Bad Request`: Invalid ID or missing title
- `102 Processing`: Database error

**Success Response**:
```json
{
  "message": "todo updated successfully"
}
```

**Error Response** (Invalid ID):
```json
{
  "message": "The id is invalid"
}
```

**Error Response** (Missing Title):
```json
{
  "message": "the title field id rrequired"
}
```

**cURL Example**:
```bash
curl -X PUT http://localhost:9000/507f1f77bcf86cd799439011 \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated todo", "completed": true}'
```

---

### 5. Delete Todo

**Endpoint**: `DELETE /{id}`

**Description**: Deletes a todo item by ID

**URL Parameters**:
- `id`: MongoDB ObjectId (24-character hex string)

**Status Codes**:
- `200 OK`: Todo deleted successfully
- `400 Bad Request`: Invalid ID format
- `102 Processing`: Database error

**Success Response**:
```json
{
  "message": "todo delete Successfully"
}
```

**Error Response** (Invalid ID):
```json
{
  "message": "The id is invalid"
}
```

**cURL Example**:
```bash
curl -X DELETE http://localhost:9000/507f1f77bcf86cd799439011
```

---

## Data Models

### Internal Model (todoModel)

Used for MongoDB operations with BSON tags:

```go
type todoModel struct {
    ID        bson.ObjectId `bson:"_id,omitempty"`
    Title     string        `bson:"title"`
    Completed bool          `bson:"completed"`
    CreatedAt time.Time     `bson:"createdAt"`
}
```

### API Response Model (todo)

Used for JSON responses with JSON tags:

```go
type todo struct {
    ID        string    `json:"ID"`
    Title     string    `json:"title"`
    Completed bool      `json:"completed"`
    CreatedAt time.Time `json:"created_at"`
}
```

## Application Flow

### Initialization Process

```
1. Initialize Renderer
2. Connect to MongoDB (localhost:27017)
3. Set MongoDB session mode to Monotonic
4. Select database (demo_todo)
```

### Request Lifecycle

```
HTTP Request → Chi Router → Middleware (Logger) → 
Handler Function → Database Operation → JSON Response
```

### Graceful Shutdown Process

```
1. Receive Interrupt Signal (Ctrl+C)
2. Stop accepting new requests
3. Wait for existing requests (max 5 seconds)
4. Close server connections
5. Log shutdown completion
```

## Error Handling

### HTTP Status Codes Used

| Status Code | Meaning | Used For |
|-------------|---------|----------|
| 200 | OK | Successful GET, PUT, DELETE operations |
| 201 | Created | Successful POST operation |
| 400 | Bad Request | Invalid input, missing required fields |
| 102 | Processing | Database operation errors |

### Common Error Scenarios

#### Invalid ObjectId
```json
{
  "message": "The id is invalid"
}
```
**Cause**: ID parameter is not a valid 24-character hex string

#### Missing Title
```json
{
  "message": "The title is required"
}
```
**Cause**: POST/PUT request without title field

#### Database Connection Error
**Cause**: MongoDB not running or unreachable
**Effect**: Application fails to start with fatal error

## Middleware

### Logger Middleware

Automatically logs all HTTP requests:
```
- Request method
- Request path
- Response status code
- Response time
```

Provided by: `github.com/go-chi/chi/middleware`

## Code Structure

### Main Components

```
main.go
├── Constants (hostName, dbName, collection, port)
├── Data Models (todoModel, todo)
├── init() - Initialize renderer and database
├── HTTP Handlers
│   ├── homeHandler()
│   ├── fetchTodos()
│   ├── createTodo()
│   ├── updateTodo()
│   └── deleteTodo()
├── main() - Server setup and graceful shutdown
├── todoHandler() - Route group configuration
└── checkErr() - Error checking utility
```

### Router Configuration

```go
r := chi.NewRouter()
r.Use(middleware.Logger)        // Apply logging middleware
r.Get("/", homeHandler)          // Home page
r.Mount("/", todoHandler())      // Mount todo routes

todoHandler routes:
├── GET /       → fetchTodos
├── POST /      → createTodo
├── PUT /{id}   → updateTodo
└── DELETE /{id} → deleteTodo
```

## Security Considerations

### Current Implementation
⚠️ **Note**: This is a basic implementation without authentication/authorization

### Recommended Enhancements
1. Add JWT or session-based authentication
2. Implement input validation and sanitization
3. Add rate limiting middleware
4. Use environment variables for configuration
5. Add CORS middleware for web clients
6. Implement proper error logging (not just console)
7. Use secure MongoDB connection with authentication

## Testing the API

### Using cURL

**Create a Todo**:
```bash
curl -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Go"}'
```

**Get All Todos**:
```bash
curl -X GET http://localhost:9000/
```

**Update a Todo**:
```bash
curl -X PUT http://localhost:9000/507f1f77bcf86cd799439011 \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Go Advanced", "completed": true}'
```

**Delete a Todo**:
```bash
curl -X DELETE http://localhost:9000/507f1f77bcf86cd799439011
```

### Using Postman

1. Import the following endpoints
2. Set Content-Type header to `application/json` for POST/PUT requests
3. Use the response `todo_id` from POST for UPDATE/DELETE operations

## Troubleshooting

### Cannot Connect to MongoDB
```
Error: no reachable servers
```
**Solution**: Ensure MongoDB is running on localhost:27017

### Port Already in Use
```
Error: listen tcp :9000: bind: address already in use
```
**Solution**: Change the `port` constant or kill the process using port 9000

### Database Not Found
The application will create the database and collection automatically on first use.

### Fatal Error on Startup
Check MongoDB connection and ensure all dependencies are installed.

## Known Issues / Typos in Code

1. **Line 95**: "Failed to save too" → should be "Failed to save todo"
2. **Line 147**: "the title field id rrequired" → should be "the title field is required"
3. **Line 152**: "failed to upadte todo" → should be "failed to update todo"
4. **Line 187**: "Serevr Gracefully Stop" → should be "Server Gracefully Stopped"

## Future Enhancements

- [ ] Add user authentication
- [ ] Implement pagination for todo list
- [ ] Add search and filter capabilities
- [ ] Add due dates and priorities
- [ ] Implement todo categories/tags
- [ ] Add unit and integration tests
- [ ] Use environment variables for configuration
- [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Implement soft delete functionality
- [ ] Add audit logging

## License

Not specified in code. Add appropriate license information for your project.

---

**Version**: 1.0  
**Last Updated**: November 2024  
**Author**: Not specified  
**API Type**: RESTful JSON API