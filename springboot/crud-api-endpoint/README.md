# 🧩 Build a read-only API endpoint

A **Spring Boot web API** is usually built in **layers**. Here we wire one entity through the layers to expose two **GET** endpoints, mapping it to a DTO before the response leaves the service. Simple mental model:

```text
HTTP request → Controller → Service → Repository → Database
```

- **Entity** — a Java class mapped to a database table.
- **Repository** — talks to the database (no SQL you write).
- **Service** — holds your logic; calls the repository.
- **Controller** — handles HTTP and returns responses.

> ℹ️ This example is **read-only** ("R" in CRUD): **GET** all + **GET** one. It does **not** yet show **C**reate / **U**pdate / **D**elete (`POST` / `PUT` / `PATCH` / `DELETE`). *(Folder name: `crud-api-endpoint`.)*

---

## 🗃️ SQL Table

**MySQL table + sample rows.** Create the `users` table and seed ten rows; the entity below maps to it and the API reads them. *(`auto_increment` is MySQL syntax.)*

```sql
create table users
(
    id        bigint auto_increment
        primary key,
    first_name varchar(32) not null,
    last_name  varchar(32) not null,
    dob       date        not null
);

INSERT INTO users (first_name, last_name, dob) VALUES
    ('Aarav',  'Sharma', '1990-05-14'),
    ('Priya',  'Patel',  '1985-11-23'),
    ('Rohan',  'Gupta',  '1998-02-08'),
    ('Ananya', 'Iyer',   '1993-07-30'),
    ('Vikram', 'Singh',  '1979-09-17'),
    ('Meera',  'Nair',   '2001-04-05'),
    ('Arjun',  'Reddy',  '1988-12-11'),
    ('Kavya',  'Desai',  '1996-06-21'),
    ('Rahul',  'Verma',  '1982-03-09'),
    ('Sneha',  'Joshi',  '1994-10-26');

```

## 🧱 Entity

**`User.java`** — a JPA `@Entity` mapped to the `users` table (in the `store` schema). **Lombok** generates getters/setters (`@Getter @Setter`) and the **no-arg constructor** JPA needs (`@NoArgsConstructor`). The 3-arg constructor sets `firstName`, `lastName`, and `dob`. `@Id` + `@GeneratedValue(IDENTITY)` auto-generates the `id`. *(Tip: `HashSet` and `Set` are imported in this snippet but not used yet.)*

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import java.time.LocalDate;
import java.util.HashSet;
import java.util.Set;

@Getter
@Setter
@NoArgsConstructor
@Entity
@Table(name = "users", schema = "store")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    private Long id;

    @Column(name = "first_name", nullable = false, length = 32)
    private String firstName;

    @Column(name = "last_name", nullable = false, length = 32)
    private String lastName;

    @Column(name = "dob", nullable = false)
    private LocalDate dob;

    public User(String firstName, String lastName, LocalDate dob) {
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

## 📦 DTOs

**`UserDto.java`** — the response shape: a `record` carrying only the fields the API should expose, so entities never leak out of the service. Records generate the constructor, accessors, `equals`, `hashCode`, and `toString`; `Serializable` marks it safe to cross boundaries. `addresses` is a `Set<AddressDto>` for the user's addresses. *(`AddressDto` is the matching DTO for `Address`; it is not shown here.)*

`UserDto.java`

```java
package com.abhisekdutta.store.dtos;

import com.abhisekdutta.store.entities.User;

import java.io.Serializable;
import java.time.LocalDate;
import java.util.Set;
import java.util.stream.Collectors;

/**
 * DTO for {@link com.abhisekdutta.store.entities.User}
 */
public record UserDto(Long id, String firstName, String lastName, LocalDate dob,
                      Set<AddressDto> addresses) implements Serializable {}

```

## 🗺️ MapStruct Mapper

**`UserMapper.java`** — a MapStruct mapper interface. `@Mapper(componentModel = "spring")` registers the generated implementation as a Spring bean, and `from(User user)` converts a `User` entity into a `UserDto`. See [MapStruct Mapper](../mapper/README.md) for setup and installation.

`UserMapper.java`

```java
package com.abhisekdutta.store.mappers;

import com.abhisekdutta.store.dtos.UserDto;
import com.abhisekdutta.store.entities.User;
import org.mapstruct.Mapper;

@Mapper(componentModel = "spring")
public interface UserMapper {
    UserDto from(User user);
}

```

## ⚙️ Service

**`UserService.java`** — a `@Service`. **Constructor injection** of `UserRepository` and `UserMapper` (Lombok `@AllArgsConstructor`, `final` fields). `findAll()` maps every entity to a `UserDto`; `findById(id)` returns the matching `UserDto`, or `null` when the id is not found. Keep your logic here, not in the controller.

`UserService.java`

```java
package com.abhisekdutta.store.services;

import com.abhisekdutta.store.dtos.UserDto;
import com.abhisekdutta.store.mappers.UserMapper;
import com.abhisekdutta.store.repositories.UserRepository;
import lombok.AllArgsConstructor;
import org.springframework.stereotype.Service;

@AllArgsConstructor
@Service
public class UserService {
    private final UserRepository userRepository;
    private final UserMapper userMapper;

    public Iterable<UserDto> findAll() {
        return userRepository.findAll()
            .stream()
            .map(userMapper::from)
            .toList();
    }

    public UserDto findById(Long id) {
        return userRepository.findById(id)
            .map(userMapper::from)
            .orElse(null);
    }
}


```

## 🌐 Controller

**`UserController.java`** — a `@RestController`. **`@RequestMapping("/api/v1/users")`** sets the base path; **constructor injection** of `UserService` (`@AllArgsConstructor`). Two **GET** endpoints, returning **`ResponseEntity`** with `UserDto` bodies:

- `@GetMapping` → `GET /api/v1/users` → **200 OK** + list
- `@GetMapping("/{id}")` → `GET /api/v1/users/{id}`; **`@PathVariable Long id`**; returns **200 OK** + user, or **404 Not Found** if missing

`UserController.java`

```java
package com.abhisekdutta.store.controllers;

import com.abhisekdutta.store.dtos.UserDto;
import com.abhisekdutta.store.entities.User;
import com.abhisekdutta.store.services.UserService;
import lombok.AllArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.bind.annotation.RequestMapping;

@AllArgsConstructor
@RestController
@RequestMapping("/api/v1/users")
class UserController {
    private final UserService userService;

    @GetMapping
    public ResponseEntity<Iterable<UserDto>> findAll() {
        return ResponseEntity.ok(userService.findAll());
    }

    @GetMapping("/{id}")
    public ResponseEntity<UserDto> findById(@PathVariable Long id) {
        var user = userService.findById(id);
        if (user == null) {
            return ResponseEntity.notFound().build();
        }

        return ResponseEntity.ok(user);
    }
}


```

## 🚀 Bootstrap

**`StoreApplication.java`** boots the app. `@SpringBootApplication` enables auto-configuration; `main` starts Spring and prints the configured port.

`StoreApplication.java`

```java
package com.abhisekdutta.store;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;

@SpringBootApplication
public class StoreApplication {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(StoreApplication.class, args);

        System.out.println("Application is running on port: " + context.getEnvironment().getProperty("server.port"));
    }
}

```

## 🖥️ Output

Console output after startup (`server.port=3001` in `application.properties`):

```txt
Application is running on port: 3001
```

## 📡 API Response

`GET /api/v1/users` returns the seeded rows as JSON:

```json
[
    {
        "id": 1,
        "firstName": "Aarav",
        "lastName": "Sharma",
        "dob": "1990-05-14"
    },
    {
        "id": 2,
        "firstName": "Priya",
        "lastName": "Patel",
        "dob": "1985-11-23"
    },
    {
        "id": 3,
        "firstName": "Rohan",
        "lastName": "Gupta",
        "dob": "1998-02-08"
    },
    {
        "id": 4,
        "firstName": "Ananya",
        "lastName": "Iyer",
        "dob": "1993-07-30"
    },
    {
        "id": 5,
        "firstName": "Vikram",
        "lastName": "Singh",
        "dob": "1979-09-17"
    },
    {
        "id": 6,
        "firstName": "Meera",
        "lastName": "Nair",
        "dob": "2001-04-05"
    },
    {
        "id": 7,
        "firstName": "Arjun",
        "lastName": "Reddy",
        "dob": "1988-12-11"
    },
    {
        "id": 8,
        "firstName": "Kavya",
        "lastName": "Desai",
        "dob": "1996-06-21"
    },
    {
        "id": 9,
        "firstName": "Rahul",
        "lastName": "Verma",
        "dob": "1982-03-09"
    },
    {
        "id": 10,
        "firstName": "Sneha",
        "lastName": "Joshi",
        "dob": "1994-10-26"
    }
]
```
