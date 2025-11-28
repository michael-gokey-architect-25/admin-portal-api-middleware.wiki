

[Home](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki)






# Service Layer Architecture

## Overview

The Service Layer contains business logic and orchestrates interactions between Controllers and Repositories. It's where the "intelligence" of the application lives.

```
┌─────────────────────────────────────────────────────────────┐
│                    HTTP REQUEST                              │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
        ┌──────────────────────────────┐
        │   Controller Layer           │
        │  (REST Endpoints)            │
        │  @PreAuthorize checks auth   │
        └──────────────┬───────────────┘
                       ↓
        ┌──────────────────────────────┐
        │   SERVICE LAYER              │
        │  (Business Logic)            │ ← YOU ARE HERE
        │  • Validation                │
        │  • Transactions              │
        │  • Orchestration             │
        └──────────────┬───────────────┘
                       ↓
        ┌──────────────────────────────┐
        │   Repository Layer           │
        │  (Data Access)               │
        │  @Repository interfaces      │
        └──────────────┬───────────────┘
                       ↓
        ┌──────────────────────────────┐
        │   Database                   │
        │  (PostgreSQL)                │
        └──────────────────────────────┘
```

---

## Services Implemented

### 1. AuthService (Authentication)

**Responsibilities:**
- User login with email + password
- User registration
- Token generation and validation
- Token refresh without re-login
- Account logout (token revocation)

**Key Methods:**

```
login(LoginRequest)
├─ Find user by email
├─ Check account status (ACTIVE required)
├─ Authenticate password (Spring AuthenticationManager)
├─ Generate JWT tokens
├─ Store refresh token in DB
├─ Update last_login_date
└─ Return LoginResponse with tokens + user

register(RegisterRequest)
├─ Validate input
├─ Check email uniqueness
├─ Hash password (bcrypt)
├─ Create user with USER role
├─ Auto-login (generate tokens)
└─ Return LoginResponse

refreshToken(RefreshTokenRequest)
├─ Find refresh token in DB
├─ Verify not expired/revoked
├─ Generate new access token
└─ Return TokenResponse

logout(userId, refreshToken)
├─ Find refresh token
├─ Verify ownership
└─ Mark as revoked (set revoked_at)

validateRefreshToken(token)
├─ Check token exists in DB
├─ Check not expired/revoked
└─ Return User entity
```

**Transaction Management:**
- All methods use `@Transactional`
- Ensures data consistency
- Automatic rollback on exceptions

**Example Flow - Login:**
```
1. Client: POST /auth/login {email: "alice@x.com", password: "secret"}
2. Controller receives request, calls AuthService.login()
3. AuthService:
   a. Load user from database
   b. Check if ACTIVE status
   c. Validate password against hash
   d. Generate JWT tokens
   e. Store refresh token in DB
   f. Update last_login_date
4. Return LoginResponse with accessToken, refreshToken, user data
5. Client stores tokens in localStorage/sessionStorage
6. Client includes accessToken in future requests
```

---

### 2. UserService (User Management)

**Responsibilities:**
- List all users (paginated, filtered, sorted)
- Get single user by ID
- Create new user (admin only)
- Update user information
- Delete user
- Search users by name/email
- Bulk delete multiple users

**Key Methods:**

```
getAllUsers(page, limit, role, status, sortBy, sortOrder)
├─ Convert 1-indexed page to 0-indexed
├─ Build Sort object
├─ Build Pageable
├─ Query repository with filters
└─ Map to DTOs + return with pagination metadata

getUserById(userId)
├─ Find user in DB
├─ Map to DTO
└─ Return

searchUsers(searchTerm, limit)
├─ Validate search term
├─ Query repository (LIKE search)
└─ Map results to DTOs

createUser(CreateUserRequest)
├─ Validate input
├─ Check email uniqueness
├─ Check username uniqueness
├─ Hash password
├─ Create and save User entity
└─ Return UserResponse

updateUser(userId, UpdateUserRequest, currentUserId, isAdmin)
├─ Verify authorization (can only update self or if admin)
├─ Find user
├─ Conditionally update fields (null = skip)
├─ Check uniqueness for email changes
├─ Allow role/permission changes only if admin
├─ Update timestamp
└─ Save and return

deleteUser(userId)
├─ Find user
├─ Delete (cascade deletes tokens)
└─ Log deletion

bulkDeleteUsers(userIds)
├─ Iterate each ID
├─ Try to delete each
├─ Track successes/failures
└─ Return summary response
```

**Filtering & Pagination:**
- Page: 1-indexed (1, 2, 3...) converted to 0-indexed for Spring
- Limit: 1-100 items per page (default 10)
- Role filter: ADMIN, MANAGER, USER
- Status filter: ACTIVE, INACTIVE, SUSPENDED
- Sort options: name, email, role, joinedDate

**Example Flow - List Users:**
```
1. Client: GET /users?page=1&limit=10&role=MANAGER&sortBy=name&sortOrder=asc
2. Spring Security validates JWT token
3. @PreAuthorize("hasRole('ADMIN')") checks authorization
4. Controller calls UserService.getAllUsers(1, 10, "MANAGER", null, "name", "asc")
5. UserService:
   a. Convert page 1 → 0 (Spring uses 0-indexed)
   b. Create Sort: Sort.by(ASC, "firstName")
   c. Create Pageable: PageRequest.of(0, 10, sort)
   d. Query: userRepository.findByRole(MANAGER, pageable)
   e. Get Page<User> result
   f. Map each User → UserResponse via UserMapper
   g. Build UserListResponse with pagination metadata
6. Return JSON with users + pagination info
```

---

### 3. HealthService (System Health)

**Responsibilities:**
- Provide API health status
- Used by Docker health checks
- Used by Kubernetes probes
- Used by load balancers

**Key Methods:**

```
checkHealth()
├─ Try to execute simple query (proves DB works)
├─ Return status "ok" if successful
└─ Return status "error" if fails
```

**Usage:**
- Docker: `docker run --health-cmd="curl http://localhost:8080/api/health"`
- Kubernetes readinessProbe: Can route traffic?
- Kubernetes livenessProbe: Is pod alive?
- Load Balancer: Is this instance healthy?

---

## Repository Layer

### Purpose
Repositories abstract database access using Spring Data JPA.

### Advantages
- **No SQL**: Method names generate SQL automatically
- **Type-Safe**: Compile errors if columns don't exist
- **Testable**: Easy to mock for unit tests
- **Pagination**: Built-in support
- **Transactions**: Automatic management

### Key Repositories

**UserRepository:**
```java
findByEmail(email)              // Find by email
findByUsername(username)         // Find by username
findByRole(role, pageable)      // Filter + paginate
findByStatus(status, pageable)  // Filter + paginate
findByRoleAndStatus(...)        // Multiple filters
findBySearchTerm(term, limit)   // Full-text search
existsByEmail(email)            // Check if exists
existsByUsername(username)      // Check if exists
```

**RefreshTokenRepository:**
```java
findByToken(token)              // Find token by string
findByUser(user)                // All tokens for user
findValidTokensByUserId(userId) // Active sessions only
deleteExpiredTokens()           // Cleanup job
deleteRevokedTokens()           // Cleanup job
revokeAllUserTokens(...)        // Logout all devices
```

---

## Data Flow Patterns

### Pattern 1: Login Flow

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Client sends POST /auth/login with email + password      │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. AuthController receives request                           │
│    - Validates @Valid @RequestBody LoginRequest             │
│    - Calls authService.login(loginRequest)                  │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. AuthService.login() executes:                            │
│    a) Load user: userRepository.findByEmail(email)          │
│    b) Check status: if (!user.isActive()) throw Exception   │
│    c) Validate password: authenticationManager.authenticate │
│    d) Generate tokens: jwtTokenProvider.generate...         │
│    e) Store token: refreshTokenRepository.save(...)         │
│    f) Update user: user.setLastLoginDate(...); save()       │
│    g) Map to DTO: userMapper.toUserResponse(user)           │
│    h) Build response: LoginResponse.builder().build()       │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. AuthController returns HTTP 200 with response            │
│    {                                                         │
│      "accessToken": "eyJ...",                               │
│      "refreshToken": "eyJ...",                              │
│      "expiresIn": 3600000,                                  │
│      "user": {                                              │
│        "id": "550e8400-...",                                │
│        "email": "alice@x.com",                              │
│        "firstName": "Alice",                                │
│        "role": "ADMIN",                                     │
│        "status": "ACTIVE"                                   │
│      }                                                       │
│    }                                                         │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. Client stores tokens:                                    │
│    - localStorage.setItem('accessToken', response...)       │
│    - localStorage.setItem('refreshToken', response...)      │
└─────────────────────────────────────────────────────────────┘
```

### Pattern 2: Protected Request Flow

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Client sends GET /users with Authorization header        │
│    Header: Authorization: Bearer eyJ...                     │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. JwtAuthenticationFilter intercepts request               │
│    a) Extract token from "Authorization: Bearer ..."        │
│    b) Validate: jwtTokenProvider.validateToken(token)       │
│    c) Load user: userDetailsService.loadUserByUsername(...) │
│    d) Set SecurityContext: SecurityContextHolder.set(...)   │
│    e) Pass to next filter                                   │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. UserController receives request                          │
│    @PreAuthorize("hasRole('ADMIN')") checks:                │
│    - Is user authenticated? ✓                               │
│    - Does user have ADMIN role? ✓                           │
│    - If yes: proceed; if no: return 403 Forbidden           │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. UserController calls userService.getAllUsers(...)        │
│    - Service executes business logic                        │
│    - Calls repositories                                     │
│    - Maps results to DTOs                                   │
│    - Returns response                                       │
└─────────────────────┬───────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. Controller returns HTTP 200 with user list               │
│    {                                                         │
│      "data": [ { user1 }, { user2 }, ... ],                │
│      "pagination": {                                        │
│        "page": 1,                                           │
│        "limit": 10,                                         │
│        "total": 50,                                         │
│        "totalPages": 5                                      │
│      }                                                       │
│    }                                                         │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Design Patterns Used

### 1. Dependency Injection
```java
@Service
@RequiredArgsConstructor  // Lombok generates constructor
public class AuthService {
    private final UserRepository userRepository;  // @Autowired automatically
}
```

### 2. Repository Pattern
```java
@Repository
public interface UserRepository extends JpaRepository<User, UUID> {
    Optional<User> findByEmail(String email);  // Spring generates SQL
}
```

### 3. DTO Pattern
```java
// Entity (JPA)
@Entity public class User { ... }

// DTO (API)
public record LoginResponse(...) { }

// Mapper (conversion)
@Mapper public interface UserMapper {
    UserResponse toUserResponse(User user);  // Automatic mapping
}
```

### 4. Transaction Management
```java
@Service
public class AuthService {
    @Transactional  // Begin transaction, auto-commit/rollback
    public LoginResponse login(LoginRequest request) {
        // Multiple DB operations
        // All succeed or all rollback
    }
}
```

### 5. Exception Handling
```java
@Service
public class UserService {
    public UserResponse getUserById(UUID userId) {
        return userRepository.findById(userId)
            .orElseThrow(() -> new ResourceNotFoundException("User not found"));
        // GlobalExceptionHandler catches and converts to HTTP response
    }
}
```

---

## Transaction Boundaries

### When to Use @Transactional

**USE @Transactional when:**
- Modifying data (INSERT, UPDATE, DELETE)
- Multiple database operations must succeed together
- Need automatic rollback on exception

```java
@Transactional  // ← Use here
public LoginResponse login(LoginRequest request) {
    User user = userRepository.findByEmail(request.email()).orElseThrow(...);
    RefreshToken token = new RefreshToken(...);
    refreshTokenRepository.save(token);  // Both succeed or both rollback
    user.setLastLoginDate(...);
    userRepository.save(user);
}
```

**Use readOnly = true for queries only:**
```java
@Transactional(readOnly = true)  // ← Optimization hint
public UserResponse getUserById(UUID userId) {
    return userRepository.findById(userId)
        .map(userMapper::toUserResponse)
        .orElseThrow(...);
}
```

---

## Testing Services

### Unit Test Template

```java
@ExtendWith(MockitoExtension.class)
public class AuthServiceTest {
    
    @Mock private UserRepository userRepository;
    @Mock private JwtTokenProvider jwtTokenProvider;
    @Mock private PasswordEncoder passwordEncoder;
    @InjectMocks private AuthService authService;
    
    @Test
    public void testLogin_Success() {
        // Arrange
        LoginRequest request = new LoginRequest("alice@x.com", "password");
        User mockUser = User.builder().email("alice@x.com").build();
        when(userRepository.findByEmail("alice@x.com"))
            .thenReturn(Optional.of(mockUser));
        
        // Act
        LoginResponse response = authService.login(request);
        
        // Assert
        assertNotNull(response.getAccessToken());
    }
}
```

---

## Next Steps

1. ✅ **Complete:** Service Layer implementation
2. **Next:** Controller Layer (REST endpoints)
3. **Next:** Exception Handling (GlobalExceptionHandler)
4. **Next:** Unit & Integration Tests
5. **Next:** Docker & Deployment

---

## Quick Reference

### AuthService Methods
| Method | Purpose | Auth Required |
|--------|---------|---------------|
| login() | Authenticate user | No |
| register() | Create account | No |
| refreshToken() | Get new access token | No |
| logout() | Revoke token | Yes (current user only) |
| validateRefreshToken() | Check token validity | No |

### UserService Methods
| Method | Purpose | Auth Required | Admin Only |
|--------|---------|---------------|-----------|
| getAllUsers() | List users (paginated) | Yes | Yes |
| getUserById() | Get single user | Yes | No |
| searchUsers() | Search users | Yes | No |
| createUser() | Create new user | Yes | Yes |
| updateUser() | Update user | Yes | Self or Admin |
| deleteUser() | Delete user | Yes | Yes |
| bulkDeleteUsers() | Delete multiple | Yes | Yes |
| getUserProfile() | Get profile + permissions | Yes | Self or Admin |

### HealthService Methods
| Method | Purpose | Auth Required |
|--------|---------|---------------|
| checkHealth() | Check API health | No |







## 📦 Complete Service Layer Package

### **Artifact 1: AuthService & UserService (Main Implementation)**

**AuthService (Authentication)** - 5 core methods:
1. `login(LoginRequest)` - Authenticate with email/password, generate JWT tokens
2. `register(RegisterRequest)` - Create new account, auto-login
3. `refreshToken(RefreshTokenRequest)` - Get new access token without re-login
4. `logout(userId, refreshToken)` - Revoke refresh token
5. `validateRefreshToken(token)` - Check token validity


**UserService (Management)** - 8 core methods:
1. `getAllUsers()` - Paginated, filtered, sortable user list
2. `getUserById()` - Get single user
3. `searchUsers()` - Full-text search by name/email
4. `createUser()` - Admin creates new user
5. `updateUser()` - Update with authorization checks
6. `deleteUser()` - Single user deletion
7. `bulkDeleteUsers()` - Batch delete with error handling
8. `getUserProfile()` - Get user with permissions

**HealthService** - 1 method:
1. `checkHealth()` - System health status (Docker/K8s friendly)

---



### **Artifact 2: Repository Layer & UserMapper**

**UserRepository (Spring Data JPA)**
- Auto-generates SQL from method names
- Custom @Query for complex searches
- Methods like: `findByEmail()`, `findByRole()`, `findBySearchTerm()`, etc.

**RefreshTokenRepository**
- Manage JWT token lifecycle
- Cleanup methods for expired/revoked tokens
- Revoke all user tokens (logout all devices)

**UserMapper (MapStruct)**
- Automatic entity ↔ DTO conversion
- Compile-time code generation (no reflection)
- Secure (never maps passwords)

---



### **Artifact 3: Implementation Guide & Architecture**

Comprehensive reference covering:
- Service layer architecture diagram
- All method flows with step-by-step logic
- Data flow patterns (login, protected requests)
- Design patterns used (DI, Repository, DTO, Transactions)
- Transaction boundaries
- Testing templates
- Quick reference tables

---



## 🎯 Key Features Implemented

✅ **Proper Transaction Management**
- `@Transactional` on write operations
- `@Transactional(readOnly=true)` on queries
- Automatic rollback on exceptions

✅ **Security**
- Passwords never logged or returned in DTOs
- Authorization checks in services
- Ownership verification (users can't modify others)

✅ **Error Handling**
- Custom exceptions (ResourceNotFoundException, DuplicateResourceException, etc.)
- Meaningful error messages
- Proper HTTP status codes

✅ **Pagination & Filtering**
- 1-indexed pages (user-friendly) converted to 0-indexed (Spring)
- Multiple filter options (role, status)
- Sortable by name, email, role, joinedDate

✅ **Complete Business Logic**
- Password hashing with bcrypt (strength 12)
- JWT token generation and validation
- Token refresh lifecycle
- Last login tracking
- Account status enforcement (ACTIVE required for login)

✅ **Extensive Comments**
- File path and purpose at top
- Step-by-step flow explanations
- SQL generated by queries
- Example usage patterns
- Teaching notes for each concept

---

## 🔄 Service Layer Workflow

```
Request from Client
    ↓
Controller receives + validates
    ↓
@PreAuthorize checks authorization
    ↓
Service business logic executes
    ├─ Input validation
    ├─ Repository queries
    ├─ Data transformation
    └─ DTOs mapped
    ↓
Repository operations (JPA)
    ├─ SQL generated & executed
    └─ Data persisted
    ↓
Service returns DTO
    ↓
Controller returns HTTP response
    ↓
Client receives JSON
```

---


## ✨ What Makes This Production-Ready

1. **Layered Architecture** - Clear separation of concerns
2. **Dependency Injection** - Loose coupling, easy testing
3. **Transaction Management** - Data consistency guaranteed
4. **Error Handling** - Proper exception hierarchy
5. **Security** - Authorization, password hashing, ownership checks
6. **Performance** - Pagination, indexes, readOnly transactions
7. **Maintainability** - Extensive comments, clear naming
8. **Testability** - Constructor injection, interfaces, mocks

---




## 📝 Ready for Next Steps

You now have:
- ✅ Data Model & SQL
- ✅ Entity Models (JPA)
- ✅ DTOs (Request/Response)
- ✅ Security Layer (JWT)
- ✅ **Service Layer (Business Logic)**
- ⏳ Controllers (REST endpoints) - NEXT
- ⏳ Exception Handling - NEXT
- ⏳ Tests - NEXT

