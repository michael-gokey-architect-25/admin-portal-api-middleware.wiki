[Home](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki)

# Unit Tests 📝

### **Unit Tests**
* AuthControllerTest
* UserControllerTest
* UserRepositoryTest
* RefreshTokenRepositoryTest

[Key Testing Patterns Used](#key-testing-patterns-used)
How we are testing stuff

### **How to Run**
How to Run the tests

----------
## Tests We Have 📋



### **AuthControllerTest** (16 test cases)
✅ **Login Endpoint Tests (4):**
- Success with valid credentials
- Invalid credentials (401)
- User not found (401)
- Invalid request validation (400)

✅ **Register Endpoint Tests (5):**
- Success (201 Created)
- Duplicate email (409)
- Duplicate username (409)
- Invalid request/weak password (400)
- Invalid email format (400)

✅ **Refresh Token Tests (4):**
- Success (200)
- Invalid token (401)
- Expired token (401)
- Missing token (400)

✅ **Logout Tests (3):**
- Success (200)
- Invalid token (401)
- Missing token (400)

✅ **Response Validation (2):**
- Content type verification
- Error response structure validation

---

### **UserControllerTest** (26 test cases)
✅ **Get All Users Tests (5):**
- Success paginated list (admin only)
- Forbidden for non-admin (403)
- Filter by role
- Filter by status
- Pagination support

✅ **Get User by ID Tests (3):**
- Found (200)
- Not found (404)
- Unauthorized without auth (401)

✅ **Get User Profile Tests (1):**
- Return profile with permissions

✅ **Search Users Tests (3):**
- Found results
- No results
- Missing search term (400)

✅ **Create User Tests (4):**
- Success (201 Created) - admin only
- Forbidden for non-admin (403)
- Duplicate email (409)
- Invalid request (400)

✅ **Update User Tests (4):**
- Admin updating another user
- User updating their own profile
- User updating another user (403)
- User not found (404)

✅ **Delete User Tests (3):**
- Admin deleting user
- Forbidden for non-admin (403)
- User not found (404)

✅ **Bulk Delete Tests (4):**
- Success (200)
- Forbidden for non-admin (403)
- Partial failures handling
- Empty list validation (400)

✅ **Content Type & Headers (2):**
- Response content type verification
- Status code verification (201 Created)


### **UserRepositoryTest** (28 test cases)
✅ **Save Operations (3):**
- Save user to database
- Persist user with all fields
- Auto-generate UUID if not provided

✅ **Find by ID (2):**
- Return user when found
- Return empty Optional when not found

✅ **Find by Email (3):**
- Return user when found
- Return empty when not found
- Case-sensitivity verification

✅ **Find by Username (2):**
- Return user when found
- Return empty when not found

✅ **Find by Role (3):**
- Return all users with specific role
- Return empty page when no users
- Support pagination

✅ **Find by Status (2):**
- Return users with specific status
- Filter out other statuses

✅ **Find by Role and Status (2):**
- Return filtered users
- Return empty when no matches

✅ **Existence Checks (4):**
- existsByEmail() - true/false
- existsByUsername() - true/false

✅ **Custom Query - Search (5):**
- Search by username
- Search by email
- Search by first name
- Case-insensitive search
- Return empty when no matches

✅ **Delete Operations (2):**
- Remove user from database
- Not fail when deleting non-existent user

✅ **Update Operations (1):**
- Update existing user

✅ **Count Operations (1):**
- Return total count of users

---

### **RefreshTokenRepositoryTest** (28 test cases)
✅ **Save Operations (3):**
- Save refresh token to database
- Persist token with all fields
- Support revoked tokens with revokedAt

✅ **Find by Token (4):**
- Return token when found
- Return empty when not found
- Find expired tokens
- Find revoked tokens

✅ **Find by User (3):**
- Return all tokens for a user
- Return empty list when user has no tokens
- Not return tokens from other users

✅ **Find Valid Tokens (2):**
- Return non-expired, non-revoked tokens
- Return empty when all tokens invalid

✅ **Delete Expired Tokens (2):**
- Remove all expired tokens
- Preserve valid tokens

✅ **Delete Revoked Tokens (1):**
- Remove all revoked tokens

✅ **Revoke All User Tokens (2):**
- Revoke all tokens for a user
- Only revoke user's tokens (not others)

✅ **Foreign Key Cascade (1):**
- Delete tokens when user is deleted

✅ **Delete Operations (1):**
- Remove token from database

✅ **Update Operations (1):**
- Update token revocation status

✅ **Count Operations (1):**
- Return total count of tokens

✅ **Additional Tests (8):**
- Multi-device session management
- Token lifecycle verification
- User-token relationship validation

---


## 🐳 Testcontainers Setup

Both test classes use **real PostgreSQL database** in Docker:

```java
@Container
static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
        .withDatabaseName("admin_portal_test")
        .withUsername("test_user")
        .withPassword("test_password");
```

**Key Features:**
- ✅ Isolated test database per run
- ✅ Automatic cleanup after tests
- ✅ Real database constraints tested
- ✅ Foreign key relationships validated
- ✅ CASCADE DELETE behavior verified

**First Run:**
- Docker image download: 2-5 minutes
- Container startup: 5-10 seconds

**Subsequent Runs:**
- Image cached locally: 15-30 seconds per test class


## Key Testing Patterns Used 🎯

### 1. **@WebMvcTest** - Lightweight controller testing
```java
@WebMvcTest(AuthController.class)
```
- Only loads controller + security layer
- Mocks service layer
- Fast execution (~200ms per test)

### 2. **@WithMockUser** - Role-based authorization testing
```java
@WithMockUser(roles = "ADMIN")
@WithMockUser(username = "john_doe", roles = "USER")
```
- Tests RBAC scenarios
- Verifies authorization checks

### 3. **MockMvc** - HTTP request testing
```java
mockMvc.perform(post("/auth/login")
    .contentType(MediaType.APPLICATION_JSON)
    .content(objectMapper.writeValueAsString(request)))
```

### 4. **Fluent Assertions** - HTTP response validation
```java
.andExpect(status().isOk())
.andExpect(jsonPath("$.accessToken").value("token123"))
.andExpect(jsonPath("$.user.email").value("john@example.com"))
```


### **@DataJpaTest Pattern:**
```java
@DataJpaTest
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class UserRepositoryTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = ...;
    
    @Autowired
    private UserRepository userRepository;
}
```

### **Test Structure:**
1. **Setup**: Create users/tokens with @BeforeEach
2. **Act**: Call repository methods
3. **Assert**: Verify database state
4. **Cleanup**: Automatic (test database destroyed after each test)

---

## 📊 Test Coverage Summary

| Test File | Tests | Coverage |
|-----------|-------|----------|
| AuthServiceTest | 15 | Services ✅ |
| UserServiceTest | 20 | Services ✅ |
| **AuthControllerTest** | **16** | **Controllers 🆕** |
| **UserControllerTest** | **26** | **Controllers 🆕** |
| **TOTAL** | **77** | **~56% Coverage** |

---

## 🚀 How to Run

```bash
# Run AuthControllerTest only
mvn test -Dtest=AuthControllerTest

# Run UserControllerTest only
mvn test -Dtest=UserControllerTest

# Run all controller tests
mvn test -Dtest=*ControllerTest

# Run all tests (service + controller)
mvn clean test

# Run with coverage report
mvn clean test jacoco:report

# Open coverage report
open target/site/jacoco/index.html
```

---

## ✨ What's Tested

**AuthControllerTest validates:**
- ✅ All HTTP status codes (200, 201, 400, 401, 409)
- ✅ Response JSON structure
- ✅ Token generation and validation
- ✅ Exception handling
- ✅ Request validation

**UserControllerTest validates:**
- ✅ All HTTP status codes (200, 201, 400, 403, 404, 409)
- ✅ RBAC (Role-based access control)
- ✅ Pagination and filtering
- ✅ CRUD operations
- ✅ Bulk operations
- ✅ Authorization checks

### **UserRepository:**
- ✅ All derived query methods (findBy*)
- ✅ Custom search queries (case-insensitive)
- ✅ Pagination and sorting
- ✅ Existence checks
- ✅ CRUD operations
- ✅ Database constraints

### **RefreshTokenRepository:**
- ✅ Token lifecycle management
- ✅ Expiration handling
- ✅ Revocation tracking
- ✅ User-token relationships
- ✅ Bulk operations (delete expired, revoke all)
- ✅ Foreign key cascade delete
- ✅ Multi-device session support

---