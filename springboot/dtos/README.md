# 📦 Data Transfer Objects

*A DTO is a small, read-only object that carries only the data you want to expose.*

A **Data Transfer Object (DTO)** is a plain object used to move data between layers or over the network. Instead of returning a JPA **entity** directly, you copy the fields you need into a DTO. This keeps the API shape stable, hides database details (passwords, lazy relationships), and avoids serialization surprises like infinite recursion in bidirectional mappings.

- **`record`** — Java's shorthand for an immutable DTO: the compiler generates the constructor, accessors, `equals`, `hashCode`, and `toString`.
- **`Serializable`** — marks the DTO as safe to send across boundaries (network, cache, session).
- **Static factory `from(...)`** — one clear place to convert an entity into its DTO.

---

## 🧩 Map an entity to a DTO

**`UserDto.java`** — flattens a `User` and its `Address` entities into a simple shape. `from(User user)` copies the basic fields, then maps every address through `AddressDto::from` into a `Set`.

`UserDto.java`

```java
package com.abhisekdutta.store.dtos;

import com.abhisekdutta.store.entities.Address;
import com.abhisekdutta.store.entities.User;

import java.io.Serializable;
import java.time.LocalDate;
import java.util.Set;
import java.util.stream.Collectors;

/**
 * DTO for {@link com.abhisekdutta.store.entities.User}
 */
public record UserDto(Long id, String firstName, String lastName, LocalDate dob,
                      Set<AddressDto> addresses) implements Serializable {

    public static UserDto from(User user) {
        return new UserDto(user.getId(), user.getFirstName(), user.getLastName(), user.getDob(),
            user.getAddresses().stream()
                .map(AddressDto::from)
                .collect(Collectors.toSet()));
    }

}

```

---

## 🔗 Using DTOs in a One-to-Many join

In a **one-to-many** relationship, one `User` has many `Address` rows. Mapping each address to an `AddressDto` keeps the response flat and avoids exposing the back-reference (`address.user`), which would otherwise recurse during JSON serialization. *(`AddressDto` is the matching DTO for `Address`; it is not shown here.)*

Read the full working example: [springboot-one-to-many-joins](https://github.com/abhisekdutta507/springboot-one-to-many-joins/tree/feat/one-to-many-join).
