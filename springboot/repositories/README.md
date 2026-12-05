# 🗄️ Spring Data JPA Repositories

**A repository is just an interface.** Spring Data JPA **implements it for you at runtime**, so you get database access without writing SQL or boilerplate classes.

- `Repository` — marker base interface (no methods).
- `CrudRepository` — adds **CRUD**: `save`, `saveAll`, `findById`, `existsById`, `findAll`, `findAllById`, `count`, `delete…`.
- `PagingAndSortingRepository` — adds **sorting & paging**: `findAll(Sort)`, `findAll(Pageable)`.
- `JpaRepository` — **most used**; everything above **plus** JPA extras (`flush`, `saveAndFlush`, `getReferenceById`, batch deletes, Query by Example).

Simple rule: **extend `JpaRepository<Entity, IdType>` unless you want to expose less.** *(See the full list below.)*

## Create your first repository

`UserRepository.java`

```java
package com.abhisekdutta.store.repositories;

import com.abhisekdutta.store.entities.User;
import org.springframework.data.repository.CrudRepository;

public interface UserRepository extends CrudRepository<User, Long> {
}

```

**What this means:** `UserRepository` maps to the `User` entity whose id is a `Long`. No `@Repository` annotation and no implementation class are needed — Spring Data **finds this interface and generates the implementation** automatically. (Shown here with `CrudRepository`; `JpaRepository` is the usual choice.)

## Commonly used repository interfaces

- `CrudRepository`
- `PagingAndSortingRepository`
- `ListCrudRepository`
- `ListPagingAndSortingRepository`
- `JpaRepository`

## Good to know

- **`List*` variants** return a `List` instead of `Iterable`. **`JpaRepository` already extends `ListCrudRepository` + `ListPagingAndSortingRepository`**, so you don't need to add those too.
- **Custom queries:** derived names (`findByEmail`, `findByNameContaining`, …), **`@Query`**, and **`@Modifying`** (with `@Transactional`).
- **Sorting & paging:** accept `Sort` / `Pageable`. 
- **Writes are transactional** (Spring Data applies sensible defaults); add your own `@Transactional`.
- **`save(...)`** inserts **or** updates (an *upsert*).
- **`@NoRepositoryBean`** marks your own base interface so Spring Data doesn't try to instantiate it.
- **Careful** exposing destructive methods (`deleteAll`, `deleteInBatch`, `deleteAllInBatch`).

## Create a repository with the JPA Buddy plugin

**JPA Buddy** can scaffold the interface for you. In IntelliJ IDEA:

1. **Right-click** your `repositories` directory → the context menu appears.
2. Select **Spring Component**.
3. Type the name (e.g. `UserRepository`), select **Repository**, press **Enter** → the *New Spring Data Repository* window appears.
4. **Select the Entity** → the name is pre-filled → choose a **parent** from the available repository interfaces (e.g. `JpaRepository`).
5. Press **OK**.
