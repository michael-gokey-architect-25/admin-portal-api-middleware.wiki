[Home](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki)

# Unit Tests 📝

### **Unit Tests**
* AuthControllerTest
* UserControllerTest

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

---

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

---