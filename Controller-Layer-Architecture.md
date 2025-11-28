[Home](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki)


# Controller Layer Architecture

## Overview

Controllers handle HTTP requests/responses and coordinate with Services. They are the "edge" of the application - directly dealing with HTTP concerns.

```
┌──────────────────────────────────────┐
│      HTTP Request from Client        │
│  GET /users?page=1&limit=10          │
│  Authorization: Bearer eyJ...        │
└──────────────────┬───────────────────┘
                   ↓
        ┌──────────────────────────┐
        │   JwtAuthenticationFilter│
        │  (Validates token)       │
        └──────────────┬───────────┘
                       ↓
        ┌──────────────────────────┐
        │   UserController         │ ← YOU ARE HERE
        │  @GetMapping("/users")   │
        │  @PreAuthorize(...)      │
        │  Calls userService...()  │
        └──────────────┬───────────┘
                       ↓
        ┌──────────────────────────┐
        │   UserService            │
        │  (Business Logic)        │
        │  Calls repositories...() │
        └──────────────┬───────────┘
                       ↓
        ┌──────────────────────────┐
        │   HTTP 200 Response      │
        │   Content-Type: JSON     │
        │   Body: { data: ... }    │
        └──────────────────────────┘
```

---

## Controllers Implemented

### 1. AuthController (Authentication)

**Base Path:** `/auth`

**Endpoints:**

```
POST   /auth/login              - User login
POST   /auth/register           - User registration
POST   /auth/refresh            - Refresh JWT token
POST   /auth/logout             - User logout
```

**Key Features:**
- No authentication required for login/register/refresh
- Validates input with @Valid
- Returns appropriate HTTP status codes (200, 201, 400, 401)
- Comprehensive Swagger documentation

**Example Request/Response:**

```bash
# LOGIN
POST /api/auth/login
Content-Type: application/json

{
  "email": "alice@adminportal.com",
  "password": "admin123"
}

# RESPONSE 200 OK
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600000,
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "email": "alice@adminportal.com",
    "firstName": "Alice",
    "lastName": "Admin",
    "role": "ADMIN",
    "status": "ACTIVE"
  }
}
```

**Authorization:**
- `/auth/login` - Public (no auth)
- `/auth/register` - Public (no auth)
- `/auth/refresh` - Public (no auth)
- `/auth/logout` - Requires JWT token

---

### 2. UserController (User Management)

**Base Path:** `/users`

**Endpoints:**

```
GET    /users                   - List all users (admin only)
GET    /users/{id}              - Get single user
GET    /users/{id}/profile      - Get user profile with permissions
GET    /users/search?term=alice - Search users
POST   /users                   - Create user (admin only)
PUT    /users/{id}              - Update user (self or admin)
DELETE /users/{id}              - Delete user (admin only)
POST   /users/bulk-delete       - Delete multiple users (admin only)
```

**Key Features:**
- Pagination, filtering, sorting on list endpoint
- Search by name, email, or username
- Partial updates (only provided fields updated)
- Authorization checks (self vs admin)
- Cascade delete (user deletion removes tokens)

**Example Request/Response:**

```bash
# LIST USERS (paginated, filtered)
GET /api/users?page=1&limit=10&role=MANAGER&sortBy=name&sortOrder=asc
Authorization: Bearer <token>

# RESPONSE 200 OK
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440003",
      "email": "carol@adminportal.com",
      "firstName": "Carol",
      "lastName": "Manager",
      "role": "MANAGER",
      "status": "ACTIVE",
      "department": "Engineering",
      "joinedDate": "2023-09-15T10:30:00Z"
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440004",
      "email": "david@adminportal.com",
      "firstName": "David",
      "lastName": "Manager",
      "role": "MANAGER",
      "status": "ACTIVE",
      "department": "Sales",
      "joinedDate": "2023-10-20T14:45:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 2,
    "totalPages": 1
  }
}
```

**Authorization:**
- `GET /users` - Requires ADMIN role
- `GET /users/{id}` - Requires authentication
- `GET /users/search` - Requires authentication
- `POST /users` - Requires ADMIN role
- `PUT /users/{id}` - Self or ADMIN
- `DELETE /users/{id}` - Requires ADMIN role
- `POST /users/bulk-delete` - Requires ADMIN role

---

### 3. HealthController (Health Check)

**Base Path:** `/health`

**Endpoints:**

```
GET /health - System health status
```

**Key Features:**
- No authentication required
- Used by Docker health checks
- Used by Kubernetes probes
- Used by load balancers
- Always returns 200 (status in response body)

**Example Request/Response:**

```bash
# HEALTH CHECK
GET /api/health

# RESPONSE 200 OK
{
  "status": "ok",
  "timestamp": "2024-01-15T10:30:00Z",
  "version": "1.0.0"
}
```

---

## Spring Web Annotations

### HTTP Method Annotations

```java
@GetMapping("/users")          // GET /users
@PostMapping("/users")         // POST /users
@PutMapping("/users/{id}")     // PUT /users/{id}
@DeleteMapping("/users/{id}")  // DELETE /users/{id}
@PatchMapping("/users/{id}")   // PATCH /users/{id}
```

### Request/Response Annotations

```java
@RequestBody              // Parse request body (JSON to object)
@RequestParam             // Query parameter (?page=1)
@PathVariable             // URL path parameter (/users/{id})
@RequestHeader            // HTTP header (Authorization: ...)
@ResponseBody             // Serialize response object to JSON
```

### Validation Annotations

```java
@Valid                    // Trigger validation on request body
@NotNull                  // Field cannot be null
@NotBlank                 // String cannot be blank
@Email                    // Must be valid email
@Size(min=2, max=50)      // String length constraints
```

### Security Annotations

```java
@PreAuthorize("hasRole('ADMIN')")        // Require ADMIN role
@PreAuthorize("hasAnyRole('ADMIN','MANAGER')")  // Multiple roles
@PreAuthorize("hasAuthority('MANAGE_USERS')")   // Permission-based
@SecurityRequirement(name = "BearerAuth")       // Swagger documentation
```

---

## HTTP Status Codes Reference

### Success Responses

```
200 OK                  - Request successful, returning data
201 Created             - Resource created successfully
204 No Content          - Request successful, no data to return
```

### Client Errors

```
400 Bad Request         - Invalid input validation failed
401 Unauthorized        - Missing or invalid authentication
403 Forbidden           - Authenticated but lacking permissions
404 Not Found           - Resource doesn't exist
409 Conflict            - Resource already exists (email duplicate)
422 Unprocessable Entity - Validation error on fields
```

### Server Errors

```
500 Internal Server Error  - Unexpected server error
503 Service Unavailable    - Server temporarily down
```

---

## Response Format Consistency

### Success Response

All successful responses follow this structure:

```json
{
  "data": { /* response payload */ },
  "pagination": { /* optional */ },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Examples:**

```json
// Single user
{
  "id": "550e8400-...",
  "email": "alice@x.com",
  "firstName": "Alice"
}

// List with pagination
{
  "data": [
    { user1 },
    { user2 }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 50,
    "totalPages": 5
  }
}

// Bulk operation
{
  "deletedCount": 2,
  "failedCount": 0,
  "message": "2 users deleted successfully"
}
```

### Error Response

All error responses follow this structure:

```json
{
  "code": "ERROR_CODE",
  "message": "Human-readable error message",
  "timestamp": "2024-01-15T10:30:00Z",
  "details": [ /* validation errors */ ]
}
```

**Examples:**

```json
// Authentication error
{
  "code": "AUTHENTICATION_ERROR",
  "message": "Invalid email or password",
  "timestamp": "2024-01-15T10:30:00Z"
}

// Validation error
{
  "code": "VALIDATION_ERROR",
  "message": "Email already registered",
  "timestamp": "2024-01-15T10:30:00Z",
  "details": [
    {
      "field": "email",
      "message": "must be unique"
    }
  ]
}

// Not found
{
  "code": "RESOURCE_NOT_FOUND",
  "message": "User not found",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## Authorization Patterns

### Pattern 1: Public Endpoint (No Auth)

```java
@PostMapping("/login")
// @PreAuthorize NOT used
// Can be called by anyone
public ResponseEntity<LoginResponse> login(@RequestBody LoginRequest request) {
    return ResponseEntity.ok(authService.login(request));
}
```

### Pattern 2: Authenticated Only

```java
@GetMapping("/{id}")
// @PreAuthorize("isAuthenticated()") implied by default
// No @PreAuthorize = requires authentication
public ResponseEntity<UserResponse> getUserById(@PathVariable UUID id) {
    return ResponseEntity.ok(userService.getUserById(id));
}
```

### Pattern 3: Role-Based (Admin Only)

```java
@GetMapping
@PreAuthorize("hasRole('ADMIN')")  // Check for ADMIN role
// Only ADMIN users can call this
public ResponseEntity<UserListResponse> getAllUsers(...) {
    return ResponseEntity.ok(userService.getAllUsers(...));
}
```

### Pattern 4: Multiple Roles

```java
@PutMapping("/{id}")
@PreAuthorize("hasAnyRole('ADMIN','MANAGER')")  // Multiple roles
// ADMIN or MANAGER can call
public ResponseEntity<UserResponse> updateUser(...) {
    ...
}
```

### Pattern 5: Complex Authorization (Custom Logic)

```java
@PutMapping("/{id}")
// Multiple roles OR own profile
@PreAuthorize("hasRole('ADMIN') OR @authService.isOwnProfile(#id)")
// Service method checks if user owns profile
public ResponseEntity<UserResponse> updateUser(@PathVariable UUID id, ...) {
    ...
}
```

---

## Request/Response Flow Examples

### Example 1: GET List (Paginated & Filtered)

```
REQUEST:
GET /api/users?page=1&limit=20&role=MANAGER&sortBy=name&sortOrder=asc
Authorization: Bearer eyJ...

FLOW:
1. JwtAuthenticationFilter validates token
2. SecurityContextHolder set with user principal
3. UserController.getAllUsers() called
4. @PreAuthorize("hasRole('ADMIN')") checks authorization
   - Get authentication from SecurityContextHolder
   - Check authorities for ROLE_ADMIN
   - If no ADMIN: return 403 Forbidden
   - If yes ADMIN: proceed
5. Service method executes:
   - Convert page 1 → index 0
   - Build Sort by name ASC
   - Create Pageable(0, 20, sort)
   - Query: findByRole(MANAGER, pageable)
   - Map results to DTOs
6. Build UserListResponse with pagination
7. Return ResponseEntity.ok(response)
8. Spring converts to JSON
9. Client receives 200 OK with JSON body

RESPONSE:
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    { "id": "...", "email": "...", ... },
    { "id": "...", "email": "...", ... }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 5,
    "totalPages": 1
  }
}
```

### Example 2: POST Create (with Validation)

```
REQUEST:
POST /api/users
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "username": "john.doe",
  "password": "SecureP@ss1",
  "role": "USER"
}

FLOW:
1. Spring binds JSON to CreateUserRequest
2. @Valid triggers JSR-303 validation:
   - firstName: @NotBlank, @Size(min=2,max=50) ✓
   - lastName: @NotBlank, @Size(min=2,max=50) ✓
   - email: @NotBlank, @Email ✓
   - username: @NotBlank, @Size(min=3,max=20) ✓
   - password: @NotBlank, @Size(min=8) ✓
3. If validation fails: return 400 Bad Request with errors
4. If validation passes: proceed to controller
5. JwtAuthenticationFilter validates token
6. UserController.createUser() called
7. @PreAuthorize("hasRole('ADMIN')") checks authorization
   - If not ADMIN: return 403 Forbidden
   - If ADMIN: proceed
8. Service method executes:
   - Validate input again (defense in depth)
   - Check email uniqueness
   - Hash password with bcrypt
   - Create User entity
   - Save to database
   - Map to DTO
9. Return ResponseEntity.status(HttpStatus.CREATED).body(response)
10. Spring adds Location header with new resource URL
11. Client receives 201 Created with user data

RESPONSE:
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/550e8400-...

{
  "id": "550e8400-...",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "role": "USER",
  "status": "ACTIVE"
}
```

### Example 3: PUT Update (Partial Update with Authorization)

```
REQUEST:
PUT /api/users/550e8400-e29b-41d4-a716-446655440006
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "firstName": "Frank",
  "phone": "+1-555-0105",
  "department": "Sales"  // Only update these fields
}

FLOW:
1. Spring binds JSON to UpdateUserRequest
2. @Valid validates provided fields
3. JwtAuthenticationFilter validates token + gets user
4. UserController.updateUser() called with:
   - id = 550e8400-... (path)
   - updateRequest = { firstName, phone, department }
   - currentUserId = extracted from token
   - isAdmin = checked from authorities
5. Service executes:
   a) Authorization check:
      - If !isAdmin AND id != currentUserId: return 403
      - Else: proceed
   b) Load user from database
   c) Update only provided fields:
      - firstName != null → update
      - phone != null → update
      - department != null → update
   d) Timestamp updated automatically
   e) Save to database
   f) Map to DTO
6. Return ResponseEntity.ok(response)
7. Client receives 200 OK with updated user

RESPONSE:
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "550e8400-...",
  "email": "frank@adminportal.com",
  "firstName": "Frank",  // Updated
  "phone": "+1-555-0105",  // Updated
  "department": "Sales",  // Updated
  "status": "ACTIVE",
  "role": "USER"
}
```

---

## Testing Controllers

### Unit Test Template

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class UserControllerTest {
    
    @LocalServerPort
    private int port;
    
    @MockBean
    private UserService userService;
    
    private TestRestTemplate restTemplate;
    
    @BeforeEach
    public void setup() {
        restTemplate = new TestRestTemplate();
    }
    
    @Test
    public void testGetAllUsers_Success() {
        // Arrange
        UserResponse user1 = new UserResponse();
        UserListResponse response = UserListResponse.builder()
            .data(List.of(user1))
            .pagination(...)
            .build();
        when(userService.getAllUsers(...))
            .thenReturn(response);
        
        // Act
        ResponseEntity<UserListResponse> result = restTemplate.getForEntity(
            "http://localhost:" + port + "/api/users",
            UserListResponse.class
        );
        
        // Assert
        assertEquals(HttpStatus.OK, result.getStatusCode());
        assertNotNull(result.getBody().getData());
    }
}
```

---

## Common Patterns & Best Practices

### Pattern: Extract Current User

```java
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
UUID currentUserId = UUID.fromString(authentication.getName());
boolean isAdmin = authentication.getAuthorities().stream()
    .anyMatch(auth -> auth.getAuthority().equals("ROLE_ADMIN"));
```

### Pattern: Return Different Status Codes

```java
return ResponseEntity.ok(response);                    // 200 OK
return ResponseEntity.status(HttpStatus.CREATED)      // 201 Created
return ResponseEntity.notFound().build();             // 404 Not Found
return ResponseEntity.badRequest().build();           // 400 Bad Request
return ResponseEntity.status(HttpStatus.CONFLICT)     // 409 Conflict
```

### Pattern: Validate then Call Service

```java
if (invalid) {
    throw new ValidationException("Invalid input");
}
// Service will re-validate (defense in depth)
return service.doSomething(...);
```

### Pattern: Log Request Details

```java
log.info("Creating user: {}", request.getEmail());
log.debug("User details: {}", request);  // Include details
// Don't log passwords!
```
