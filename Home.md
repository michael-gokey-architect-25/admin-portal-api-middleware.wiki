Welcome to the admin-portal-api-middleware wiki!


* [**AdminPortal Database Data Modeling**](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki/AdminPortal-Database-Data-Modeling)  This will be copied over to the Data Layer repo
* [**Service Layer**](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki/Service-Layer-Architecture) (AuthService, UserService)
* [**Controller Layer**](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki/Controller-Layer-Architecture) (REST endpoints)
* [**Repository Layer**](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki/Repository-Layer)  (Spring Data JPA)
* [Exception Handling](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki/Exception-Handling) (Global error handler)
* [Unit](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki/Unit-Tests "Unit Tests") & [Integration Tests](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki/Integration-Tests "Integration Tests")
* Docker & Deployment

more to come


## 2. API Services Architecture

### **Service Layer Organization**

Based on the OpenAPI spec, organize into **3 core services**:

#### **1. AuthService** (Authentication & Token Management)
- Handles JWT generation, validation, refresh
- Token lifecycle management
- User credential validation

#### **2. UserService** (User Management)
- CRUD operations
- Search functionality
- Bulk operations
- User profile management

#### **3. HealthService** (System Health)
- Health checks
- Operational monitoring

---


## 3. API Methods Summary

### **Total: 11 Endpoints Across 3 Controllers**

#### **AuthController (4 endpoints)**
```
POST   /auth/login          - User login
POST   /auth/register       - User registration  
POST   /auth/refresh        - Refresh JWT token
POST   /auth/logout         - User logout
```

#### **UserController (7 endpoints)**
```
GET    /users               - List all users (paginated, filtered, sorted)
POST   /users               - Create user
GET    /users/search        - Search users
POST   /users/bulk-delete   - Bulk delete users
GET    /users/{id}          - Get user by ID
PUT    /users/{id}          - Update user
DELETE /users/{id}          - Delete user
GET    /users/{id}/profile  - Get user profile
```

#### **HealthController (1 endpoint)**
```
GET    /health              - Health check
```

---


## 4. Spring Boot Project Structure

### **Directory Layout**

```
admin-portal-api/
├── pom.xml                              # Maven configuration
├── src/
│   ├── main/
│   │   ├── java/com/adminportal/
│   │   │   ├── AdminPortalApplication.java
│   │   │   │
│   │   │   ├── config/                  # Configuration classes
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   ├── JwtConfig.java
│   │   │   │   ├── CorsConfig.java
│   │   │   │   └── OpenApiConfig.java
│   │   │   │
│   │   │   ├── controller/              # REST controllers
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── UserController.java
│   │   │   │   └── HealthController.java
│   │   │   │
│   │   │   ├── service/                 # Business logic
│   │   │   │   ├── AuthService.java
│   │   │   │   ├── UserService.java
│   │   │   │   └── HealthService.java
│   │   │   │
│   │   │   ├── repository/              # Data access layer
│   │   │   │   ├── UserRepository.java
│   │   │   │   └── RefreshTokenRepository.java
│   │   │   │
│   │   │   ├── entity/                  # JPA entities
│   │   │   │   ├── User.java
│   │   │   │   └── RefreshToken.java
│   │   │   │
│   │   │   ├── dto/                     # Data Transfer Objects
│   │   │   │   ├── request/
│   │   │   │   │   ├── LoginRequest.java
│   │   │   │   │   ├── RegisterRequest.java
│   │   │   │   │   ├── RefreshTokenRequest.java
│   │   │   │   │   ├── CreateUserRequest.java
│   │   │   │   │   └── UpdateUserRequest.java
│   │   │   │   └── response/
│   │   │   │       ├── LoginResponse.java
│   │   │   │       ├── TokenResponse.java
│   │   │   │       ├── UserListResponse.java
│   │   │   │       ├── BulkDeleteResponse.java
│   │   │   │       └── ErrorResponse.java
│   │   │   │
│   │   │   ├── security/                # Security & JWT
│   │   │   │   ├── JwtTokenProvider.java
│   │   │   │   ├── JwtAuthenticationFilter.java
│   │   │   │   ├── CustomUserDetailsService.java
│   │   │   │   └── AuthenticationController.java
│   │   │   │
│   │   │   ├── exception/               # Custom exceptions
│   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   ├── DuplicateResourceException.java
│   │   │   │   ├── AuthenticationException.java
│   │   │   │   ├── AuthorizationException.java
│   │   │   │   ├── ValidationException.java
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   │
│   │   │   ├── util/                    # Utility classes
│   │   │   │   ├── ValidationUtil.java
│   │   │   │   └── PaginationUtil.java
│   │   │   │
│   │   │   ├── mapper/                  # Entity/DTO mappers
│   │   │   │   └── UserMapper.java
│   │   │   │
│   │   │   └── validator/               # Custom validators
│   │   │       └── EmailValidator.java
│   │   │
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── logback-spring.xml
│   │
│   └── test/
│       └── java/com/adminportal/
│           ├── controller/
│           ├── service/
│           ├── repository/
│           └── security/
│
├── .gitignore
├── README.md
└── Dockerfile
```

---



## 5. Core Technologies & Dependencies

### **Spring Boot 3.1.x Stack**
- **Spring Boot**: 3.1.x (Latest stable, Java 17+ compatible)
- **Spring Security**: 6.1.x (JWT, RBAC, OAuth2 ready)
- **Spring Data JPA**: ORM abstraction
- **Spring Validation**: Bean Validation (JSR-303/JSR-380)
- **Spring OpenAPI 3**: Swagger/OpenAPI documentation

### **Database**
- **PostgreSQL**: Production-grade RDBMS
- **H2**: In-memory for testing

### **Security & JWT**
- **jjwt (JSON Web Token)**: 0.12.x for JWT handling
- **bcrypt**: Password hashing via Spring Security

### **Utilities**
- **Lombok**: Reduce boilerplate (annotations for getters/setters)
- **MapStruct**: Entity/DTO mapping
- **Validation**: jakarta.validation:jakarta.validation-api

### **Testing**
- **JUnit 5**: Test framework
- **Mockito**: Mocking
- **Spring Boot Test**: Integration testing
- **Testcontainers**: PostgreSQL in Docker for tests

---



## 6. Key Design Patterns

### **Layered Architecture**
```
Controller Layer
    ↓ (Request/Response)
Service Layer
    ↓ (Business Logic)
Repository Layer
    ↓ (Data Access)
Database
```


### **Security Flow**
```
Request with JWT
    ↓
JwtAuthenticationFilter
    ↓
JwtTokenProvider (Validates)
    ↓
CustomUserDetailsService (Loads User)
    ↓
SecurityContext (Sets Principal)
    ↓
Controller Method (with @PreAuthorize)
```

### **Exception Handling**
- Global `@ControllerAdvice` for centralized exception handling
- Consistent `ErrorResponse` format for all errors
- Proper HTTP status codes (400, 401, 403, 404, 409)

---



## 7. API Response Consistency

### **Success Response**
```json
{
  "data": { /* entity or list */ },
  "pagination": { /* optional */ },
  "timestamp": "2024-01-15T10:30:00Z",
  "status": "success"
}
```

### **Error Response**
```json
{
  "code": "ERROR_CODE",
  "message": "Human-readable message",
  "timestamp": "2024-01-15T10:30:00Z",
  "details": [ /* validation errors */ ]
}
```

---



## 8. Security Implementation

### **Authentication**
- JWT with RS256 (RSA) or HS256 (HMAC) signing
- Access token: 15-60 minutes
- Refresh token: 7 days stored in DB

### **Authorization**
- Role-based access control (RBAC): ADMIN, MANAGER, USER
- Permission-based checks via `@PreAuthorize` on methods
- Method-level security annotations

### **Endpoint Protection**
```
/auth/login      → Public (no auth)
/auth/register   → Public (no auth)
/auth/refresh    → Public (no auth required, but JWT validated)
/auth/logout     → Protected (requires JWT)
/users/**        → Protected (requires JWT + ADMIN role)
/health          → Public
```

---

## XX. Deployment Architecture?

### **Docker Compose**


## XYZ. CI/CD Pipeline

### **GitHub Actions Workflow**

