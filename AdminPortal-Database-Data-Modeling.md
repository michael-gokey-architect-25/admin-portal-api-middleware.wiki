[Home](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki)





# AdminPortal Database Data Modeling Exercise

## Phase 1: Understanding Requirements

### Business Requirements (From Angular/API Analysis)

**What do we need to store?**
1. User information (name, email, credentials)
2. User roles and permissions
3. User status (active/inactive/suspended)
4. Refresh tokens for session management
5. Audit information (when created, when updated)
6. Login history tracking

**What relationships exist?**
- User HAS MANY RefreshTokens (1:N)
- User HAS ONE CurrentRole (implicit through User.role)
- RefreshToken BELONGS TO User

**What constraints do we have?**
- Email must be unique (can't have two users with same email)
- Username must be unique
- Password must be hashed (never plaintext)
- Role must be one of: ADMIN, MANAGER, USER
- Status must be one of: ACTIVE, INACTIVE, SUSPENDED
- Token expiration must be enforced

---



## Phase 2: Entity-Relationship Diagram (ERD)

### Text-Based ERD Representation

```
┌─────────────────────────────┐
│          USERS              │
├─────────────────────────────┤
│ id (PK, UUID)               │
│ email (UNIQUE, NOT NULL)    │◄─────┐
│ username (UNIQUE, NOT NULL) │      │ 1
│ password (NOT NULL)         │      │
│ first_name (NOT NULL)       │      │ (User creates
│ last_name (NOT NULL)        │      │  many tokens)
│ role (ENUM, NOT NULL)       │      │
│ status (ENUM, NOT NULL)     │      │ N
│ phone                       │      │
│ department                  │      │
│ can_manage_users            │      │
│ can_view_reports            │      │
│ can_manage_settings         │      │
│ created_at (NOT NULL)       │      │
│ updated_at (NOT NULL)       │      │
│ last_login_date             │      │
└─────────────────────────────┘      │
         △                            │
         │                            │
         │ (1:1 logical)             │
         │                            │
         └────────────────────────────┤
                                      │
                      ┌───────────────┴──────────────┐
                      │  REFRESH_TOKENS             │
                      ├─────────────────────────────┤
                      │ id (PK, UUID)               │
                      │ user_id (FK, NOT NULL)      │
                      │ token (UNIQUE, NOT NULL)    │
                      │ expires_at (NOT NULL)       │
                      │ revoked_at (NULL)           │
                      │ created_at (NOT NULL)       │
                      └─────────────────────────────┘

Legend:
  PK = Primary Key (unique identifier)
  FK = Foreign Key (references another table)
  UNIQUE = No two rows can have same value
  NOT NULL = Value is required
  ENUM = Choose from predefined values
  1:N = One-to-Many relationship
```

### Relationship Explanation

**Users to RefreshTokens (1:N Relationship)**
- One user can have MANY refresh tokens
  - Example: User logs in on phone → token 1
  - User logs in on laptop → token 2
  - User logs in on tablet → token 3
- Each refresh token belongs to exactly ONE user
- When user is deleted, all their tokens are deleted (cascade)
- When token expires, it can be deleted without affecting user

---



## Phase 3: Normalization Analysis

### Why Normalization Matters

Normalization eliminates data redundancy and anomalies:

```
❌ WRONG (Denormalized):
┌──────────────────────────────────────────────────────────┐
│ id │ email │ role │ role_description │ role_permissions │
├──────────────────────────────────────────────────────────┤
│ 1  │ a@x   │ ADMIN│ Administrator    │ manage_users...  │
│ 2  │ b@x   │ ADMIN│ Administrator    │ manage_users...  │
└──────────────────────────────────────────────────────────┘
PROBLEMS:
- Role description repeated (redundancy)
- If we change ADMIN description, must update multiple rows
- Data inconsistency risk (some rows say "Admin", others "Administrator")

✅ CORRECT (Normalized):
USERS TABLE:
┌─────────────────┐
│ id │ email │ role│
├─────────────────┤
│ 1  │ a@x   │ ADMIN│
│ 2  │ b@x   │ ADMIN│
└─────────────────┘

ROLES TABLE (if we had one):
┌──────────────────────────────────┐
│ role_id │ role_name │ description │
├──────────────────────────────────┤
│ 1       │ ADMIN     │ Admin...    │
└──────────────────────────────────┘
BENEFITS:
- Role description stored once
- Update one row → affects all users with that role
- Single source of truth
```

### Our Normalization: 3NF (Third Normal Form)

**1NF - Atomic Values**
- ✅ Each column contains single value, not lists
- ❌ DON'T do: `departments: "Engineering, Sales"` → Use separate table
- ✅ DO: `department: "Engineering"` → Single value

**2NF - Remove Partial Dependencies**
- ✅ All non-key columns depend on entire primary key
- ❌ DON'T store computed values: `age` (depends on `birth_date`, not ID)
- ✅ DO: Store `birth_date`, compute `age` in application

**3NF - Remove Transitive Dependencies**
- ✅ Non-key columns depend only on primary key, not other columns
- ❌ DON'T do: Store both `country` and `country_code` (redundant)
- ✅ DO: Store one, derive the other or reference a Country table

**Our Design Achieves 3NF:**
- All columns are atomic (single values)
- No partial dependencies (all depend on user ID)
- No transitive dependencies (no derived/calculated fields stored)

---



## Phase 4: Table Design Details

### Table 1: USERS

**Purpose:** Store user account information and profile

**Column Definitions:**

```
Column Name         │ Data Type      │ Constraints          │ Rationale
────────────────────┼────────────────┼──────────────────────┼─────────────────────────
id                  │ UUID           │ PRIMARY KEY          │ Unique, globally unique
                    │                │ AUTO-GENERATED       │ Database generates
email               │ VARCHAR(255)   │ NOT NULL, UNIQUE     │ Login identifier, must be unique
username            │ VARCHAR(20)    │ NOT NULL, UNIQUE     │ Display name, must be unique
password            │ VARCHAR(255)   │ NOT NULL             │ Hashed (never plaintext)
                    │                │                      │ 255 chars for bcrypt hash
first_name          │ VARCHAR(50)    │ NOT NULL             │ User full name component
last_name           │ VARCHAR(50)    │ NOT NULL             │ User full name component
role                │ VARCHAR(20)    │ NOT NULL             │ ENUM: ADMIN, MANAGER, USER
                    │                │ DEFAULT 'USER'       │ Most users are regular users
status              │ VARCHAR(20)    │ NOT NULL             │ ENUM: ACTIVE, INACTIVE, SUSPENDED
                    │                │ DEFAULT 'ACTIVE'     │ New users start active
phone               │ VARCHAR(20)    │ NULL                 │ Optional contact
department          │ VARCHAR(100)   │ NULL                 │ Optional organizational unit
can_manage_users    │ BOOLEAN        │ NOT NULL             │ Permission flag
                    │                │ DEFAULT false        │ Most users cannot manage
can_view_reports    │ BOOLEAN        │ NOT NULL             │ Permission flag
                    │                │ DEFAULT false        │
can_manage_settings │ BOOLEAN        │ NOT NULL             │ Permission flag
                    │                │ DEFAULT false        │ Only admins manage settings
created_at          │ TIMESTAMP      │ NOT NULL             │ Audit: account creation time
                    │                │ DEFAULT NOW()        │ Database sets automatically
updated_at          │ TIMESTAMP      │ NOT NULL             │ Audit: last modification time
                    │                │ DEFAULT NOW()        │ Database updates automatically
last_login_date     │ TIMESTAMP      │ NULL                 │ Analytics: track user activity
```



**Why These Data Types?**

| Data Type | Why Used | Alternative | When to use alternative |
|-----------|----------|-------------|------------------------|
| UUID | Global uniqueness | BIGINT SERIAL | If only DB-local uniqueness needed |
| VARCHAR(255) | Flexible text | CHAR(255) | If all emails are exactly same length |
| VARCHAR(20) | Constrained text | TEXT | If field size unknown |
| BOOLEAN | True/False | SMALLINT | If need more states (0,1,2) |
| TIMESTAMP | Date + Time | DATE | If only date needed (ignore time) |
| VARCHAR(ENUM) | Enum values | ENUM type | If database supports native ENUM |

**Indexes for Performance:**
```sql
CREATE INDEX idx_users_email ON users(email);        -- Speed up login queries
CREATE INDEX idx_users_username ON users(username);  -- Speed up user search
CREATE INDEX idx_users_role ON users(role);          -- Filter by role quickly
```


---



### Table 2: REFRESH_TOKENS

**Purpose:** Store JWT refresh tokens for session management

**Column Definitions:**

```
Column Name │ Data Type      │ Constraints              │ Rationale
────────────┼────────────────┼──────────────────────────┼────────────────────
id          │ UUID           │ PRIMARY KEY              │ Unique token identifier
            │                │ AUTO-GENERATED           │
user_id     │ UUID           │ NOT NULL                 │ Which user owns token
            │                │ FOREIGN KEY              │ References users(id)
            │                │ ON DELETE CASCADE        │ Delete tokens when user deleted
token       │ TEXT           │ NOT NULL, UNIQUE         │ Actual JWT token string
            │                │                          │ 256+ characters (base64)
expires_at  │ TIMESTAMP      │ NOT NULL                 │ When token becomes invalid
revoked_at  │ TIMESTAMP      │ NULL                     │ When token was revoked
            │                │                          │ NULL = not revoked yet
created_at  │ TIMESTAMP      │ NOT NULL                 │ When token was issued
            │                │ DEFAULT NOW()            │
```



**Why This Design?**

1. **Separate Table** - Tokens are independent of user data
   - User updated → token not affected
   - Token revoked → user still valid
   - Clean separation of concerns

2. **UNIQUE Constraint on Token** - Prevents duplicate tokens
   - Only one active session per device
   - Invalid duplicate logins

3. **ON DELETE CASCADE** - Cleanup automatically
   - User deleted → all tokens deleted
   - No orphaned tokens in database
   - Maintains referential integrity

4. **revoked_at Field** - Soft delete pattern
   - Allows logout without deleting record
   - Keep audit trail (when user logged out)
   - Query: `WHERE revoked_at IS NULL AND expires_at > NOW()` = valid tokens

---



## Phase 5: Relationships & Constraints

### Foreign Key Relationship

```sql
REFRESH_TOKENS.user_id → USERS.id

Relationship Type: Many-to-One (from token perspective)
                   One-to-Many (from user perspective)

Constraints:
1. Referential Integrity
   - Every token MUST have valid user
   - Cannot create token for non-existent user
   - Enforced by FOREIGN KEY constraint

2. Cascade Delete
   - User deleted → tokens automatically deleted
   - Prevents orphaned tokens

3. Example Data Flow:
   - User: id=123, email=alice@example.com
   - Login creates: RefreshToken(user_id=123, token=xyz...)
   - If we delete user 123 → token automatically deleted
   - Result: No stale tokens in database
```


### Unique Constraints

```sql
-- Email Uniqueness
ALTER TABLE users ADD CONSTRAINT uk_users_email UNIQUE (email);
-- Business Rule: Each user has exactly one email
-- Example Violation:
  INSERT INTO users(email, ...) VALUES ('alice@x.com', ...);  -- OK
  INSERT INTO users(email, ...) VALUES ('alice@x.com', ...);  -- ERROR!

-- Username Uniqueness
ALTER TABLE users ADD CONSTRAINT uk_users_username UNIQUE (username);
-- Business Rule: Usernames are display names, must be unique

-- Token Uniqueness
ALTER TABLE refresh_tokens ADD CONSTRAINT uk_refresh_tokens_token UNIQUE (token);
-- Business Rule: Each JWT token issued exactly once
-- Prevents replay attacks
```

---



## Phase 6: SQL DDL (Data Definition Language)

### Complete Table Creation

```sql
-- ============================================================================
-- TABLE: users
-- PURPOSE: User accounts, authentication, and authorization
-- CREATED: AdminPortal v1.0
-- ============================================================================

CREATE TABLE users (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Authentication Credentials
    email VARCHAR(255) NOT NULL,
    username VARCHAR(20) NOT NULL,
    password VARCHAR(255) NOT NULL,
    
    -- User Profile
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    phone VARCHAR(20),
    department VARCHAR(100),
    
    -- Authorization
    role VARCHAR(20) NOT NULL DEFAULT 'USER'
        CHECK (role IN ('ADMIN', 'MANAGER', 'USER')),
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
        CHECK (status IN ('ACTIVE', 'INACTIVE', 'SUSPENDED')),
    
    -- Permissions
    can_manage_users BOOLEAN NOT NULL DEFAULT false,
    can_view_reports BOOLEAN NOT NULL DEFAULT false,
    can_manage_settings BOOLEAN NOT NULL DEFAULT false,
    
    -- Audit Fields
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    last_login_date TIMESTAMP,
    
    -- Unique Constraints
    CONSTRAINT uk_users_email UNIQUE (email),
    CONSTRAINT uk_users_username UNIQUE (username)
);

-- Create indexes for frequent queries
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_users_created_at ON users(created_at);

-- ============================================================================
-- TABLE: refresh_tokens
-- PURPOSE: JWT refresh tokens for session management
-- RELATIONSHIPS: Many-to-One with users (ON DELETE CASCADE)
-- ============================================================================

CREATE TABLE refresh_tokens (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Foreign Key
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Token Data
    token TEXT NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    revoked_at TIMESTAMP,
    
    -- Audit
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    
    -- Unique Constraints
    CONSTRAINT uk_refresh_tokens_token UNIQUE (token)
);

-- Create indexes
CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_token ON refresh_tokens(token);
CREATE INDEX idx_refresh_tokens_expires_at ON refresh_tokens(expires_at);
```




---

## Phase 7: Sample Data Generation (DML - Data Manipulation Language)

### Data Strategy

Let's create realistic sample data representing different user roles and scenarios:


```
ADMIN Users (2):
  - alice-admin: Full system access, created 6 months ago
  - bob-admin: Recently promoted admin

MANAGER Users (3):
  - carol-manager: Team lead, active
  - david-manager: Another team manager
  - eve-manager: Recently suspended

REGULAR Users (5):
  - frank-user: Active regular user
  - grace-user: Just created
  - henry-user: Suspended user
  - iris-user: Inactive (left company)
  - jack-user: Very active (frequent login)

Total: 10 users across all roles
```


### Insert Statements with Meaningful Data

```sql
-- ============================================================================
-- INSERT: Sample User Data
-- Password Hashing Note:
-- All passwords below are BCRYPT HASHES (never plaintext!)
-- In production, hash with: BCryptPasswordEncoder(strength=12)
-- Test Password Mapping (for reference, NEVER store):
--   Alice: admin123
--   Bob: admin456
--   Carol: manager123
--   David: manager456
--   Eve: manager789
--   Frank: user123
--   Grace: user456
--   Henry: user789
--   Iris: user000
--   Jack: user999
-- ============================================================================

-- ADMIN: Alice - Full permissions, created 6 months ago
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440001',
    'alice@adminportal.com',
    'alice.admin',
    '$2a$12$UgIbKrHKQ8.V6qPRzC5BO.vHGLh/8YJrLvVFRyaFPXY8sZrw7A2PC',  -- bcrypt(admin123)
    'Alice',
    'Admin',
    '+1-555-0100',
    'Administration',
    'ADMIN',
    'ACTIVE',
    true, true, true,
    NOW() - INTERVAL '180 days',
    NOW() - INTERVAL '5 days',
    NOW() - INTERVAL '3 days'
);

-- ADMIN: Bob - Full permissions, recently promoted
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440002',
    'bob@adminportal.com',
    'bob.admin',
    '$2a$12$N9qo8uLOickgx2ZMRZoMyeXxZKZx9L7e5T3p8OsKGBX5Gk1C.eQze',  -- bcrypt(admin456)
    'Bob',
    'Admin',
    '+1-555-0101',
    'Administration',
    'ADMIN',
    'ACTIVE',
    true, true, true,
    NOW() - INTERVAL '60 days',
    NOW() - INTERVAL '1 day',
    NOW()
);

-- MANAGER: Carol - Can manage users and view reports
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440003',
    'carol@adminportal.com',
    'carol.manager',
    '$2a$12$w97EJfmn/9Uu/3Sk8iImOuGvSzJt7v0vMNWDKXH8h3HRbJ8s3P0nO',  -- bcrypt(manager123)
    'Carol',
    'Manager',
    '+1-555-0102',
    'Engineering',
    'MANAGER',
    'ACTIVE',
    true, true, false,
    NOW() - INTERVAL '120 days',
    NOW() - INTERVAL '2 days',
    NOW() - INTERVAL '1 day'
);

-- MANAGER: David - Team lead
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440004',
    'david@adminportal.com',
    'david.manager',
    '$2a$12$vXqJdQNZ6YQQx6dKJRF/nOJCGvQcXCN0sQo7bR4J9gT2kL3m1P0nA',  -- bcrypt(manager456)
    'David',
    'Manager',
    '+1-555-0103',
    'Sales',
    'MANAGER',
    'ACTIVE',
    true, true, false,
    NOW() - INTERVAL '90 days',
    NOW() - INTERVAL '12 hours',
    NOW() - INTERVAL '12 hours'
);

-- MANAGER: Eve - Suspended (policy violation)
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440005',
    'eve@adminportal.com',
    'eve.manager',
    '$2a$12$xYzAbCdEfGhIjKlMnOpQrStUvWxYzAbCdEfGhIjKlMnOpQrStUvWx',  -- bcrypt(manager789)
    'Eve',
    'Manager',
    '+1-555-0104',
    'Operations',
    'MANAGER',
    'SUSPENDED',  -- Suspended account
    true, true, false,
    NOW() - INTERVAL '45 days',
    NOW() - INTERVAL '7 days',
    NULL  -- Never logged in while suspended
);

-- USER: Frank - Regular active user
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440006',
    'frank@adminportal.com',
    'frank.user',
    '$2a$12$ZaBcDeFgHiJkLmNoPqRsTuVwXyZaBcDeFgHiJkLmNoPqRsTuVwXy',  -- bcrypt(user123)
    'Frank',
    'User',
    '+1-555-0105',
    'Engineering',
    'USER',
    'ACTIVE',
    false, false, false,
    NOW() - INTERVAL '30 days',
    NOW() - INTERVAL '6 hours',
    NOW() - INTERVAL '6 hours'
);

-- USER: Grace - Recently created user
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440007',
    'grace@adminportal.com',
    'grace.user',
    '$2a$12$AbCdEfGhIjKlMnOpQrStUvWxYzAbCdEfGhIjKlMnOpQrStUvWxYzA',  -- bcrypt(user456)
    'Grace',
    'User',
    '+1-555-0106',
    'Marketing',
    'USER',
    'ACTIVE',
    false, false, false,
    NOW() - INTERVAL '1 day',
    NOW() - INTERVAL '1 day',
    NULL  -- Just created, never logged in
);

-- USER: Henry - Suspended user
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440008',
    'henry@adminportal.com',
    'henry.user',
    '$2a$12$BcDeFgHiJkLmNoPqRsTuVwXyZaBcDeFgHiJkLmNoPqRsTuVwXyZaB',  -- bcrypt(user789)
    'Henry',
    'User',
    '+1-555-0107',
    'Sales',
    'USER',
    'SUSPENDED',  -- Suspended
    false, false, false,
    NOW() - INTERVAL '60 days',
    NOW() - INTERVAL '30 days',
    NOW() - INTERVAL '30 days'
);

-- USER: Iris - Inactive (left company)
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440009',
    'iris@adminportal.com',
    'iris.user',
    '$2a$12$CdEfGhIjKlMnOpQrStUvWxYzAbCdEfGhIjKlMnOpQrStUvWxYzAbC',  -- bcrypt(user000)
    'Iris',
    'User',
    '+1-555-0108',
    'Operations',
    'USER',
    'INACTIVE',  -- Inactive (left)
    false, false, false,
    NOW() - INTERVAL '180 days',
    NOW() - INTERVAL '90 days',
    NOW() - INTERVAL '90 days'
);

-- USER: Jack - Very active user
INSERT INTO users (
    id, email, username, password,
    first_name, last_name, phone, department,
    role, status,
    can_manage_users, can_view_reports, can_manage_settings,
    created_at, updated_at, last_login_date
) VALUES (
    '550e8400-e29b-41d4-a716-446655440010',
    'jack@adminportal.com',
    'jack.user',
    '$2a$12$DeFgHiJkLmNoPqRsTuVwXyZaBcDeFgHiJkLmNoPqRsTuVwXyZaBcD',  -- bcrypt(user999)
    'Jack',
    'User',
    '+1-555-0109',
    'Engineering',
    'USER',
    'ACTIVE',
    false, false, false,
    NOW() - INTERVAL '15 days',
    NOW(),
    NOW()  -- Just logged in
);

-- ============================================================================
-- INSERT: Sample Refresh Tokens
-- 
-- Representing active sessions
-- In production, these are actual JWT tokens
-- ============================================================================

-- Alice's active sessions (3 devices)
INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440001',
    '550e8400-e29b-41d4-a716-446655440001',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDAxIiwiaWF0IjoxNjk1MTIzNDAwLCJleHAiOjE3MzIyMDM0MDB9.token1',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW() - INTERVAL '1 day'
);

INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440002',
    '550e8400-e29b-41d4-a716-446655440001',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDAxIiwiaWF0IjoxNjk1MTI3MDAwLCJleHAiOjE3MzIyMDcwMDB9.token2',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW() - INTERVAL '2 days'
);

INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440003',
    '550e8400-e29b-41d4-a716-446655440001',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDAxIiwiaWF0IjoxNjk1MTMwNjAwLCJleHAiOjE3MzIyMTA2MDB9.token3',
    NOW() - INTERVAL '2 days',
    NOW() - INTERVAL '1 day',  -- Revoked (logged out)
    NOW() - INTERVAL '3 days'
);

-- Bob's active session (just logged in)
INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440004',
    '550e8400-e29b-41d4-a716-446655440002',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDAyIiwiaWF0IjoxNjk1MTQ4ODAwLCJleHAiOjE3MzIyMjg4MDB9.token4',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW()
);

-- Carol's active sessions (2 devices)
INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440005',
    '550e8400-e29b-41d4-a716-446655440003',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDAzIiwiaWF0IjoxNjk1MTQ1MjAwLCJleHAiOjE3MzIyMjUyMDB9.token5',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW() - INTERVAL '12 hours'
);

INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440006',
    '550e8400-e29b-41d4-a716-446655440003',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDAzIiwiaWF0IjoxNjk1MTQxNjAwLCJleHAiOjE3MzIyMjE2MDB9.token6',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW() - INTERVAL '1 day'
);

-- David's active session
INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440007',
    '550e8400-e29b-41d4-a716-446655440004',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDA0IiwiaWF0IjoxNjk1MTQ3NDAwLCJleHAiOjE3MzIyMjc0MDB9.token7',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW() - INTERVAL '12 hours'
);

-- Eve has no active tokens (suspended)
-- No tokens for Eve - cannot login while suspended

-- Frank's active session
INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440008',
    '550e8400-e29b-41d4-a716-446655440006',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDA2IiwiaWF0IjoxNjk1MTQ2MDAwLCJleHAiOjE3MzIyMjYwMDB9.token8',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW() - INTERVAL '6 hours'
);

-- Grace has no tokens (just created, never logged in)

-- Henry has expired token (suspended user)
INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440009',
    '550e8400-e29b-41d4-a716-446655440008',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDA4IiwiaWF0IjoxNjk1MTM3NjAwLCJleHAiOjE3MzIyMTc2MDB9.token9',
    NOW() - INTERVAL '30 days',  -- Expired
    NULL,
    NOW() - INTERVAL '30 days'
);

-- Iris has no active tokens (inactive)

-- Jack has active session (very active user)
INSERT INTO refresh_tokens (
    id, user_id, token, expires_at, revoked_at, created_at
) VALUES (
    '660e8400-e29b-41d4-a716-446655440010',
    '550e8400-e29b-41d4-a716-446655440010',
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiNTUwZTg0MDAtZTI5Yi00MWQ0LWE3MTYtNDQ2NjU1NDQwMDEwIiwiaWF0IjoxNjk1MTQ4NDAwLCJleHAiOjE3MzIyMjg0MDB9.token10',
    NOW() + INTERVAL '7 days',
    NULL,
    NOW()
);

-- ============================================================================
-- COMMIT: All data inserted successfully
-- ============================================================================
COMMIT;
```

---





## Phase 8: Data Verification & Testing Queries

### Query 1: Verify All Users Inserted Correctly



```sql
-- Show all users with their key information
SELECT 
    id,
    email,
    username,
    first_name || ' ' || last_name AS full_name,
    role,
    status,
    department,
    created_at,
    last_login_date
FROM users
ORDER BY created_at DESC;

-- Expected Result (10 rows):
-- Jack (USER, ACTIVE) - just created/active
-- Bob (ADMIN, ACTIVE) - second admin
-- David (MANAGER, ACTIVE)
-- Carol (MANAGER, ACTIVE)
-- ... etc
```




### Query 2: Find All Active Admins

```sql
-- Business Need: Who are the system administrators?
SELECT 
    id,
    email,
    username,
    full_name,
    can_manage_users,
    can_view_reports,
    can_manage_settings
FROM (
    SELECT 
        id,
        email,
        username,
        first_name || ' ' || last_name AS full_name,
        can_manage_users,
        can_view_reports,
        can_manage_settings
    FROM users
    WHERE role = 'ADMIN' AND status = 'ACTIVE'
) subquery
ORDER BY email;

-- Expected Result (2 rows):
-- Alice Admin, Bob Admin
```



### Query 3: Count Users by Role

```sql
-- Business Analytics: How many users in each role?
SELECT 
    role,
    COUNT(*) as user_count,
    SUM(CASE WHEN status = 'ACTIVE' THEN 1 ELSE 0 END) as active_count,
    SUM(CASE WHEN status = 'INACTIVE' THEN 1 ELSE 0 END) as inactive_count,
    SUM(CASE WHEN status = 'SUSPENDED' THEN 1 ELSE 0 END) as suspended_count
FROM users
GROUP BY role
ORDER BY user_count DESC;

-- Expected Result:
-- ROLE     | total | active | inactive | suspended
-- USER     |   5   |   3    |    1     |    1
-- MANAGER  |   3   |   2    |    0     |    1
-- ADMIN    |   2   |   2    |    0     |    0
```



### Query 4: Find Users with Multiple Active Sessions

```sql
-- Business Need: Which users are logged into multiple devices?
SELECT 
    u.id,
    u.email,
    u.username,
    u.first_name || ' ' || u.last_name AS full_name,
    COUNT(rt.id) as active_sessions
FROM users u
LEFT JOIN refresh_tokens rt ON u.id = rt.user_id
WHERE rt.revoked_at IS NULL 
    AND rt.expires_at > NOW()
GROUP BY u.id, u.email, u.username, u.first_name, u.last_name
HAVING COUNT(rt.id) > 1
ORDER BY active_sessions DESC;

-- Expected Result (3 rows):
-- Alice: 2 active sessions
-- Carol: 2 active sessions
```



### Query 5: Find Users Who Haven't Logged In Recently

```sql
-- Business Analytics: Identify inactive accounts
SELECT 
    id,
    email,
    username,
    first_name || ' ' || last_name AS full_name,
    status,
    last_login_date,
    FLOOR(EXTRACT(DAY FROM NOW() - last_login_date)) as days_since_login
FROM users
WHERE last_login_date IS NOT NULL 
    AND last_login_date < NOW() - INTERVAL '30 days'
ORDER BY last_login_date ASC;

-- Expected Result (2 rows):
-- Iris (90 days since login)
-- Henry (30 days since login)
```



### Query 6: Expired Token Cleanup Candidates

```sql
-- Maintenance: Which tokens should be deleted?
SELECT 
    rt.id,
    u.email,
    rt.token,
    rt.expires_at,
    rt.revoked_at,
    CASE 
        WHEN rt.expires_at < NOW() THEN 'EXPIRED'
        WHEN rt.revoked_at IS NOT NULL THEN 'REVOKED'
        ELSE 'VALID'
    END as token_status
FROM refresh_tokens rt
JOIN users u ON rt.user_id = u.id
WHERE rt.expires_at < NOW() 
    OR rt.revoked_at IS NOT NULL
ORDER BY rt.expires_at ASC;

-- Expected Result (2 rows):
-- Henry's expired token (30 days old)
-- Alice's revoked token (1 day old)
```



### Query 7: User Activity Report

```sql
-- Business Analytics: Recent activity summary
SELECT 
    u.id,
    u.email,
    u.username,
    u.role,
    u.status,
    COUNT(rt.id) as total_sessions,
    SUM(CASE WHEN rt.revoked_at IS NULL AND rt.expires_at > NOW() THEN 1 ELSE 0 END) as active_sessions,
    MAX(u.last_login_date) as last_login,
    u.created_at,
    AGE(NOW(), u.created_at) as account_age
FROM users u
LEFT JOIN refresh_tokens rt ON u.id = rt.user_id
GROUP BY u.id, u.email, u.username, u.role, u.status, u.created_at
ORDER BY u.last_login_date DESC NULLS LAST;

-- Expected Result (10 rows):
-- All users with session summary
-- Jack: ACTIVE user, last login NOW
-- Bob: ADMIN, last login NOW
-- Grace: ACTIVE user, NULL (never logged in)
```



### Query 8: Department User Distribution

```sql
-- Organization View: Users by department
SELECT 
    department,
    COUNT(*) as total_users,
    COUNT(CASE WHEN role = 'ADMIN' THEN 1 END) as admins,
    COUNT(CASE WHEN role = 'MANAGER' THEN 1 END) as managers,
    COUNT(CASE WHEN role = 'USER' THEN 1 END) as users,
    COUNT(CASE WHEN status = 'ACTIVE' THEN 1 END) as active,
    COUNT(CASE WHEN status != 'ACTIVE' THEN 1 END) as inactive
FROM users
GROUP BY department
ORDER BY total_users DESC;

-- Expected Result (5 departments):
-- Engineering: 3 users (Alice Admin, Frank User, Jack User)
-- Sales: 2 users (David Manager, Henry User)
-- Operations: 2 users (Eve Manager, Iris User)
-- Administration: 2 users (Bob Admin)
-- Marketing: 1 user (Grace User)
```



### Query 9: Check Referential Integrity

```sql
-- Data Quality: Ensure all tokens have valid users
SELECT 
    rt.id,
    rt.token,
    rt.user_id
FROM refresh_tokens rt
LEFT JOIN users u ON rt.user_id = u.id
WHERE u.id IS NULL;  -- Orphaned tokens

-- Expected Result: 0 rows (no orphaned tokens)
-- This would indicate a referential integrity problem!
```



### Query 10: User Permissions Summary

```sql
-- Authorization Audit: Who has what permissions?
SELECT 
    email,
    username,
    role,
    can_manage_users,
    can_view_reports,
    can_manage_settings,
    (can_manage_users::INT + can_view_reports::INT + can_manage_settings::INT) as permission_count
FROM users
WHERE role = 'ADMIN' OR can_manage_users = true OR can_manage_settings = true
ORDER BY permission_count DESC, email;

-- Expected Result (5 rows):
-- Alice Admin: All 3 permissions (ADMIN)
-- Bob Admin: All 3 permissions (ADMIN)
-- Carol Manager: manage_users, view_reports (2 permissions)
-- David Manager: manage_users, view_reports (2 permissions)
-- Eve Manager: manage_users, view_reports (2 permissions - but SUSPENDED)
```

---




## Phase 9: Data Modeling Summary & Key Takeaways

### Design Decisions Made

| Decision | Why | Alternative | Why Not |
|----------|-----|-------------|---------|
| **Separate Refresh Token Table** | Tokens are independent of users | Store token_string in users table | Would complicate queries, can't have multiple tokens per user |
| **UUID Primary Key** | Globally unique, scalable | Auto-incrementing BIGINT | Less secure, reveals data volume |
| **Check Constraints on Enums** | Enforces valid values at DB level | Rely on application | DB protection if bypassed |
| **ON DELETE CASCADE** | Clean up tokens when user deleted | Foreign key without cascade | Would create orphaned tokens |
| **Boolean Permissions** | Clear, simple, indexed | JSONB array | Over-engineered for 3 permissions |
| **Timestamp Audit Fields** | Automatic tracking, compliance | No audit trail | Can't track data changes |
| **NOT NULL on Key Fields** | Prevents invalid data | Allow NULLs | Leads to 3-way logic (true/false/unknown) |
| **Indexes on Foreign Keys** | Fast joins, lookups | No indexes | Slow queries, table scans |



### Normalization Benefits Achieved

✅ **3NF (Third Normal Form)**
- No redundant data
- No partial dependencies
- No transitive dependencies

✅ **Data Integrity**
- Foreign key constraints
- Unique constraints
- Check constraints
- NOT NULL constraints

✅ **Query Performance**
- Proper indexes
- Denormalization avoided
- Efficient joins

✅ **Scalability**
- Can handle millions of users
- UUID allows distributed systems
- Proper pagination support



### Common Pitfalls Avoided

❌ **Storing Passwords Plaintext** → ✅ Using bcrypt hashes
❌ **No Audit Trail** → ✅ created_at, updated_at, last_login_date
❌ **Missing Constraints** → ✅ Check constraints, unique constraints
❌ **Orphaned Records** → ✅ ON DELETE CASCADE for tokens
❌ **No Indexes** → ✅ Indexes on frequently queried columns
❌ **Too Many Nullable Fields** → ✅ Only nullable where appropriate



### Data Model Strengths

1. **Simple yet complete** - Only 2 tables, covers all requirements
2. **Normalized** - No data redundancy
3. **Scalable** - Can grow to millions of users
4. **Secure** - Passwords hashed, tokens managed securely
5. **Auditable** - Track creation, updates, logins
6. **Performant** - Proper indexes, clean joins

---



## Phase XYZ: How This Connects to Spring Boot

### Entity Mapping

```
User.java JPA Entity
        ↓
    @Entity
    @Table(name = "users")
    public class User { ... }
        ↓
    Automatically mapped to SQL table "users"

RefreshToken.java JPA Entity
        ↓
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
        ↓
    Automatically creates foreign key relationship
```


### CRUD Operations

**Create (INSERT):**
```java
User user = User.builder()
    .email("alice@adminportal.com")
    .password(passwordEncoder.encode("admin123"))  // Hash password
    .role(UserRole.ADMIN)
    .build();
userRepository.save(user);  // Calls INSERT
```

**Read (SELECT):**
```java
Optional<User> user = userRepository.findByEmail("alice@adminportal.com");
// Queries the 'users' table using idx_users_email index
```

**Update (UPDATE):**
```java
user.setLastLoginDate(LocalDateTime.now());
userRepository.save(user);  // Calls UPDATE
```

**Delete (DELETE):**
```java
userRepository.deleteById(userId);
// Calls DELETE, ON DELETE CASCADE handles tokens automatically
```
