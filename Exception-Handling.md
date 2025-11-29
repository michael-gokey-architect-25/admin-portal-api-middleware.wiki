
[Home](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki)



## ✅ Custom Exceptions (5 classes):

1. **ResourceNotFoundException** → HTTP 404
   - User not found
   - Token not found

2. **DuplicateResourceException** → HTTP 409
   - Email already exists
   - Username already taken

3. **ValidationException** → HTTP 400
   - Custom validation logic fails
   - Business rule violations

4. **AuthenticationException** → HTTP 401
   - Invalid credentials
   - Token expired
   - Account inactive

5. **ForbiddenException** → HTTP 403
   - Insufficient permissions
   - Trying to access unauthorized resource




## ✅ GlobalExceptionHandler:

Catches all exceptions and converts to consistent HTTP responses:

- **@ControllerAdvice** - Applies to all controllers
- **@ExceptionHandler** - Maps exceptions to handler methods
- **Consistent ErrorResponse format** - All errors have: code, message, timestamp, details
- **Proper HTTP status codes** - 400, 401, 403, 404, 409, 500
- **Logging** - All errors logged for debugging
- **Field-level validation errors** - Extracts @Valid errors with field names
- **Generic catch-all** - Handles unexpected exceptions

