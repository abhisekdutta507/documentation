# 🧩 Build a read-only API endpoint

A **Spring Boot web API** is usually built in **layers**. Here we wire one entity through four pieces to expose two **GET** endpoints. Simple mental model:

```text
HTTP request → Controller → Service → Repository → Database
```

- **Entity** — a Java class mapped to a database table.
- **Repository** — talks to the database (no SQL you write).
- **Service** — holds your logic; calls the repository.
- **Controller** — handles HTTP and returns responses.

> ℹ️ This example is **read-only** ("R" in CRUD): **GET** all + **GET** one. It does **not** yet show **C**reate / **U**pdate / **D**elete (`POST` / `PUT` / `PATCH` / `DELETE`). *(Folder name: `crud-api-endpoint`.)*

---

## 🧱 Entity

**`User.java`** — a JPA `@Entity` mapped to the `users` table. **Lombok** generates getters/setters (`@Getter @Setter`) and `toString` (`@ToString`). JPA needs a **no-arg constructor**; the second constructor sets all fields. `@Id` + `@GeneratedValue(IDENTITY)` auto-generates the `id`.

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

import java.time.LocalDate;

@Getter
@Setter
@ToString
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    private Long id;

    @Column(name = "phone", nullable = false, length = 16)
    private String phone;

    @Column(name = "email", nullable = false, length = 63)
    private String email;

    @Column(name = "first_name", nullable = false, length = 32)
    private String firstName;

    @Column(name = "last_name", length = 32)
    private String lastName;

    @Column(name = "dob")
    private LocalDate dob;

    public User() {
    }

    public User(String phone, String email, String firstName, String lastName, LocalDate dob) {
        this.phone = phone;
        this.email = email;
        this.firstName = firstName;
        this.lastName = lastName;
        this.dob = dob;
    }
}

```

## 🗄️ Repository

**`UserRepository.java`** — just an interface. **`CrudRepository<User, Long>`** = entity `User`, id type `Long`. Spring Data generates the implementation; no `@Repository` needed. Provides `findAll()` + `findById(id)`. *(You can extend `JpaRepository` for more.)*

`UserRepository.java`

```java
package com.abhisekdutta.store.repositories;

import com.abhisekdutta.store.entities.User;
import org.springframework.data.repository.CrudRepository;

public interface UserRepository extends CrudRepository<User, Long> {
}
```

## ⚙️ Service

**`UserService.java`** — a `@Service`. **Constructor injection** of `UserRepository` (Lombok `@AllArgsConstructor`, `final` field). `findAll()` returns `Iterable<User>`; `findById(id)` returns **`Optional<User>`** (empty if not found). Keep your logic here, not in the controller. *(Tip: this file has two unused imports — see notes.)*

`UserService.java`

```java
package com.abhisekdutta.store.services;

import com.abhisekdutta.store.entities.User;
import com.abhisekdutta.store.repositories.UserRepository;
import lombok.AllArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.PathVariable;

import java.util.List;
import java.util.Optional;

@Service
@AllArgsConstructor
public class UserService {
    private final UserRepository userRepository;

    public Iterable<User> findAll() {
        return userRepository.findAll();
    }

    public Optional<User> findById(Long id) {
        return userRepository.findById(id);
    }
}

```

## 🌐 Controller

**`UserController.java`** — a `@RestController`. **`@RequestMapping("/api/v1/users")`** sets the base path; **constructor injection** of `UserService` (`@AllArgsConstructor`). Two **GET** endpoints, returning **`ResponseEntity`**:

- `@GetMapping` → `GET /api/v1/users` → **200 OK** + list
- `@GetMapping("/{id}")` → `GET /api/v1/users/{id}`; **`@PathVariable Long id`**; returns **200 OK** + user, or **404 Not Found** if missing

`UserController.java`

```java
package com.abhisekdutta.store.controllers;

import com.abhisekdutta.store.entities.User;
import com.abhisekdutta.store.services.UserService;
import lombok.AllArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@AllArgsConstructor
@RequestMapping("/api/v1/users")
class UserController {
    private final UserService userService;

    @GetMapping
    public ResponseEntity<Iterable<User>> findAll() {
        return ResponseEntity.ok(userService.findAll());
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> findById(@PathVariable Long id) {
        var user = userService.findById(id).orElse(null);

        if (user == null) {
            return ResponseEntity.notFound().build();
        }

        return ResponseEntity.ok(user);
    }
}

```