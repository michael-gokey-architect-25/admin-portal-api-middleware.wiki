[Home](https://github.com/michael-gokey-architect-25/admin-portal-api-middleware/wiki)



# Spring Data JPA Repository Layer

## Overview

The Repository Layer abstracts database access using Spring Data JPA. It provides:
- **Zero-boilerplate CRUD operations** (inherited from JpaRepository)
- **Automatic SQL generation** from method names (derived queries)
- **Custom JPQL queries** for complex operations (@Query)
- **Pagination, sorting, filtering** built-in
- **Type-safe** queries (compile-time checking)

---

## What is Spring Data JPA?

Spring Data JPA is a layer ON TOP of JPA (Java Persistence API) / Hibernate that:

```
┌────────────────────────────────────────┐
│   Your Repository Interface            │
│   UserRepository extends JpaRepository │
└────────────────────┬───────────────────┘
                     ↓
┌────────────────────────────────────────┐
│   Spring Data JPA                      │
│   (Generates implementation)           │
└────────────────────┬───────────────────┘
                     ↓
┌────────────────────────────────────────┐
│   JPA / Hibernate                      │
│   (ORM, entity mapping)                │
└────────────────────┬───────────────────┘
                     ↓
┌────────────────────────────────────────┐
│   JDBC / Database Driver               │
│   (SQL execution)                      │
└────────────────────┬───────────────────┘
                     ↓
┌────────────────────────────────────────┐
│   PostgreSQL Database                  │
│   (Actual data)                        │
└────────────────────────────────────────┘
```

---

## JpaRepository Interface Hierarchy

```java
// What UserRepository extends:
interface UserRepository extends JpaRepository<User, UUID> {}

// JpaRepository extends:
interface JpaRepository<T, ID> extends PagingAndSortingRepository<T, ID>, QueryByExampleExecutor<T>

// Which extends:
interface PagingAndSortingRepository<T, ID> extends CrudRepository<T, ID>

// Which extends:
interface CrudRepository<T, ID> extends Repository<T, ID>
```


### Inherited Methods

**CrudRepository (Create, Read, Update, Delete):**
```java
save(user)                          // INSERT or UPDATE
saveAll(users)                      // Batch insert/update
findById(id)                        // SELECT by ID
findAll()                           // SELECT all
findAllById(ids)                    // SELECT by ID list
count()                             // SELECT COUNT(*)
exists(id)                          // Check exists
delete(user)                        // DELETE
deleteAll()                         // DELETE all
deleteAllById(ids)                  // Delete by ID list
```

**PagingAndSortingRepository (Pagination & Sorting):**
```java
findAll(Pageable)                   // Returns Page<User>
findAll(Sort)                       // Returns List<User> sorted
```

**QueryByExampleExecutor (Query by Example):**
```java
findOne(Example<User>)              // Find by example object
findAll(Example<User>)              // Find all matching example
```

---



## Derived Query Methods

Spring Data JPA parses method names and generates SQL automatically.

### Naming Convention

```java
// Basic: findBy[FieldName]
findByEmail(String email)               // SELECT * FROM users WHERE email = ?

// Multiple conditions: findBy[Field1]And[Field2]
findByRoleAndStatus(role, status)       // WHERE role = ? AND status = ?

// OR logic: findBy[Field1]Or[Field2]
findByEmailOrUsername(email, username)  // WHERE email = ? OR username = ?

// Negation: findBy[Field]Not
findByStatusNot(status)                 // WHERE status != ?

// Greater/Less than: findBy[Field]GreaterThan, LessThan
findByCreatedAtGreaterThan(date)        // WHERE created_at > ?

// Between: findBy[Field]Between
findByCreatedAtBetween(start, end)      // WHERE created_at BETWEEN ? AND ?

// Like: findBy[Field]Containing, StartingWith, EndingWith
findByFirstNameContaining(name)         // WHERE LOWER(first_name) LIKE LOWER(?)

// In list: findBy[Field]In
findByRoleIn(roles)                     // WHERE role IN (?, ?, ?)

// Null checks: findBy[Field]IsNull, IsNotNull
findByLastLoginDateIsNull()             // WHERE last_login_date IS NULL

// Order: OrderBy[Field]Asc, Desc
findAllByStatusOrderByEmailAsc()        // ORDER BY email ASC
```



### Derived Query Examples

```java
// Single field
Optional<User> findByEmail(String email);
// SELECT * FROM users WHERE email = ?

// Multiple fields with AND
Page<User> findByRoleAndStatus(UserRole role, UserStatus status, Pageable p);
// SELECT * FROM users WHERE role = ? AND status = ?

// Multiple fields with OR (requires @Query, can't use method naming)
// Method naming only supports one OR, use @Query for complex logic

// Containing (LIKE search)
List<User> findByFirstNameContaining(String name);
// SELECT * FROM users WHERE LOWER(first_name) LIKE LOWER(?)

// Boolean field
List<User> findByCanManageUsersTrue();
// SELECT * FROM users WHERE can_manage_users = true

// Ordering
List<User> findAllByStatusOrderByCreatedAtDesc();
// SELECT * FROM users WHERE status = ? ORDER BY created_at DESC

// Counting
long countByRole(UserRole role);
// SELECT COUNT(*) FROM users WHERE role = ?

// Exists
boolean existsByEmail(String email);
// SELECT 1 FROM users WHERE email = ? LIMIT 1
```

---