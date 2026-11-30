# 🗄️ Database Integration

*Connect your Spring Boot app to a real database — step by step, in plain words.*

Spring Boot makes working with a database easy. In a few short steps you can store and read data
from **MySQL** without writing lots of boilerplate code.

---

## 🧩 How databases fit together

- **JDBC** — plain Java way to talk to a database. Powerful, but lots of manual work.
- **JPA (Jakarta Persistence API)** — a standard way to map Java objects to database tables. Higher level than JDBC.
- **Hibernate** — the popular tool that *implements* JPA. It writes the SQL for you.
- **Spring Data JPA** — Spring's helper on top of JPA/Hibernate. Write a small interface, get ready-made queries.
- **JPA Buddy** — a free IDE plugin that speeds up JPA work (creates entities, repositories, and config).

*Simple mental model:* **JDBC < JPA** (JPA is higher level) and **Hibernate < Spring Data JPA** (Spring Data JPA is higher level). **Hibernate** implements **JPA**. You mostly work with **Spring Data JPA**.

---

## 🚀 Step-by-step: Spring JPA setup

### 1. Install MySQL

Download and install **MySQL**, then make sure the MySQL server is **running**.

### 2. Add the dependencies

Add these to your `pom.xml`. They are the pieces you need:

- `spring-boot-starter-data-jpa` — Spring Data JPA + Hibernate
- `mysql-connector-j` — the MySQL driver
- `spring-boot-starter-flyway` — Spring Boot support for **Flyway** database migrations
- `flyway-mysql` — lets **Flyway** work with **MySQL**
- `lombok` — removes boilerplate code (getters, setters, constructors) with annotations like `@Data` *(not a Spring starter)*

#### ✏️ Add manually

Paste inside the `<dependencies>` section of `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-flyway</artifactId>
</dependency>

<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-mysql</artifactId>
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>provided</scope>
</dependency>
```

#### ⚡ Or add with your IDE (IntelliJ IDEA)

1. Press `Cmd + Shift + O` → open the `pom.xml` file
2. Press `Cmd + N` → open the **Generate** menu
3. Select **Add Starters...** (or **Dependency**)
4. Search & check **Spring Data JPA**
5. Search & check **MySQL Driver**
6. Search & check **Lombok**
7. **Sync Maven artifacts** (refresh the Maven project)

### 3. Add your database settings

Tell Spring where your database is. Add these settings in `application.yaml` **or** `application.properties`.

**`application.yaml`** (YAML style):

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/store?createDatabaseIfNotExist=true
    username: root
    password: dummy_yR27G#mwL@n3
```

**`application.properties`** (properties style):

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/store?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=dummy_yR27G\#mwL@n3
```

> 💡 The values above are **examples**. Use your own username/password, and keep real secrets out of Git.
> In `.properties` files, escape a `#` inside a value as `\#`. `createDatabaseIfNotExist=true` makes MySQL create the `store` database if it is missing.

### 4. Add the Flyway Maven plugin

**Flyway** keeps your database in sync using versioned **migration** scripts. This plugin lets you run Flyway straight from Maven (for example `mvn flyway:migrate`) without starting Spring Boot. Add it inside `<build><plugins>…</plugins></build>` in `pom.xml`:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-maven-plugin</artifactId>
            <configuration>
                <url>jdbc:mysql://localhost:3306/store?createDatabaseIfNotExist=true</url>
                <user>root</user>
                <password>dummy_yR27G#mwL@n3</password>
                <cleanDisabled>false</cleanDisabled>
            </configuration>
        </plugin>
    </plugins>
</build>
```

> 💡 `<version>` is omitted here because **Spring Boot's parent/BOM** manages the `flyway-maven-plugin` version. If you aren't using Spring Boot's parent, add `<version>` with the latest `flyway-maven-plugin` from **Maven Central**. Reuse the same database settings as in step 3, and keep real secrets out of Git.
>
> ⚠️ `<cleanDisabled>false</cleanDisabled>` **enables** `mvn flyway:clean`, which **drops everything** in the schema. Fine for local dev; set `<cleanDisabled>true</cleanDisabled>` (or remove it) in production.

---

## 📚 What you'll learn next

- Mapping Java classes to tables (**entities**)
- Reading and saving data (**repositories**)
- Writing queries
- Relationships between tables

---

## 🔗 Map a table to an entity

**Entity mapping** tells JPA how a Java class matches a database table. In plain words:

- `@Entity` — marks this class as a JPA entity (a table row).
- `@Table(name = "users")` — maps it to the `users` table. *(If the table has the same name as the class, you can skip this.)*
- `@Id` — marks the **primary key** field.
- `@GeneratedValue(strategy = GenerationType.IDENTITY)` — lets the database auto-generate the id (MySQL `AUTO_INCREMENT`).
- `@Column(nullable = false, name = "…")` — maps a field to a column and marks it required. *(The name matches the field here, so it's optional; `nullable = false` adds a not-null rule.)*

Here `User.java` maps the Java class `User` to the table `users`, and each field to a column. You then write normal **getters and setters** so JPA can read/write the fields.

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;

@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, name = "name")
    private String name;

    @Column(nullable = false, name = "email")
    private String email;

    @Column(nullable = false, name = "password")
    private String password;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }
}

```

**Even less code with Lombok.** Since **Lombok** is on your classpath (step 2), let it generate getters & setters for you at **compile time** — you can delete the hand-written ones and add `@Getter` / `@Setter` to the class. In IntelliJ, put the caret on the class name → press `Option + Return` (Mac) / `Alt + Enter` (Windows/Linux) → choose **Add Lombok @Getter / @Setter**, or just type `@Getter @Setter` yourself.

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, name = "name")
    private String name;

    @Column(nullable = false, name = "email")
    private String email;

    @Column(nullable = false, name = "password")
    private String password;
}

```

### Enable Annotation Processing for Lombok

Lombok makes Java methods *while your code compiles*. To make **IntelliJ IDEA** see the generated getters & setters (and stop showing red "cannot find symbol" errors), turn on **annotation processing**:

1. Open **Settings** (`Cmd + ,` on Mac / `Ctrl + Alt + S` on Windows/Linux).
2. Go to **Build, Execution, Deployment → Compiler → Annotation Processors**.
3. Tick **Enable annotation processing**.
4. Click **Apply** / **OK**, then **Rebuild Project** (`Cmd + Shift + F9` / `Ctrl + Shift + F9`).

*(The Lombok plugin is bundled with recent IntelliJ IDEA. Maven itself doesn't need this switch — `mvn clean compile` runs Lombok regardless; this only fixes what the IDE shows.)*


### Generate constructors with Lombok

**Lombok can write constructors for you** at compile time:

- `@NoArgsConstructor` — generates a **no-argument constructor** (`public User() {}`).
- `@AllArgsConstructor` — generates a constructor taking **all fields** (here `id`, `name`, `email`, `password`).

You can combine them: keep a no-arg constructor **and** an all-args one. Below, `User.java` uses `@Getter`, `@Setter`, `@NoArgsConstructor`, and `@AllArgsConstructor`.

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Getter
@Setter
@Entity
@AllArgsConstructor
@NoArgsConstructor
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, name = "name")
    private String name;

    @Column(nullable = false, name = "email")
    private String email;

    @Column(nullable = false, name = "password")
    private String password;
}

```

**Why you need a no-arg constructor.** `@AllArgsConstructor` creates the all-args constructor; it does **not** require `@NoArgsConstructor` by itself. **But** JPA/Hibernate needs a **no-argument constructor**, and once *any* constructor exists, Java no longer adds an implicit one. So for a JPA `@Entity`, add **`@NoArgsConstructor`** *or* a manual no-arg constructor **`public User() {}`** — then `@AllArgsConstructor` is safe. *(Equivalent manual form:)*

```java
public User() {

}
```

### Use `@Builder` with Lombok to apply the Builder design pattern and create objects

**The Builder pattern** lets you create an object step by step with readable, named values instead of one long constructor call. With **Lombok**, `@Builder` generates a `User.builder()…build()` helper for you at compile time.

- `@Builder` — generates a **builder** (`User.builder().name("…").email("…").build()`).
- Only set the fields you need; everything else keeps its default (e.g. `null`, or `0` for `id`).
- It works alongside `@Getter`, `@Setter`, `@NoArgsConstructor`, and `@AllArgsConstructor`. *(For a JPA `@Entity`, keep `@NoArgsConstructor`.)*
- The order of annotations doesn't matter.

Here `User.java` adds `@Builder`, and `StoreApplication.java` builds a `User` with named fields and prints it.

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.*;

@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    private Long id;

    @Column(nullable = false, name = "name")
    private String name;

    @Column(nullable = false, name = "email")
    private String email;

    @Column(nullable = false, name = "password")
    private String password;
}

```

`StoreApplication.java`

```java
package com.abhisekdutta.store;

import com.abhisekdutta.store.entities.User;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StoreApplication {
    public static void main(String[] args) {
        var userA = User.builder()
            .id(1L)
            .name("Abhisek Dutta")
            .email("abhisek.dutta.507@gmail.com")
            .password("nsuhs8q3jnd")
            .build();

        System.out.println("Id: " + userA.getId());
        System.out.println("Name: " + userA.getName());
        System.out.println("Email: " + userA.getEmail());
        System.out.println("Password: " + userA.getPassword());
    }
}

```

Output:

```txt
Id: 1
Name: Abhisek Dutta
Email: abhisek.dutta.507@gmail.com
Password: nsuhs8q3jnd
```

### Create a One-to-Many relationship

**One-to-many** means one row in a table links to many rows in another. Here, one **User** has many **Address** rows; each address belongs to one user. This is a *bidirectional* mapping:

- **Parent side (`User`)** — `@OneToMany(mappedBy = "user") private List<Address> addresses`. `mappedBy` says the **child owns the link**; the join column lives on `Address`, not a separate table.
- **Child side (`Address`)** — `@ManyToOne @JoinColumn(name = "user_id") private User user`. The real foreign key is `user_id` on the `addresses` table.
- **Keep both sides in sync** — the helper `addAddress(...)` adds to the list **and** sets `address.setUser(this)`, so in-memory object graphs stay consistent.
- **Lombok helpers** — `@Builder.Default` keeps the empty list under `@Builder`; `@ToString` prints objects, `@ToString.Exclude` hides `password` and the back-reference `user` (avoids infinite recursion).
- **JPA still needs `@NoArgsConstructor`.**

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.*;

import java.util.ArrayList;
import java.util.List;

@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
@ToString
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    private Long id;

    @Column(nullable = false, name = "name")
    private String name;

    @Column(nullable = false, name = "email")
    private String email;

    @Column(nullable = false, name = "password")
    @ToString.Exclude
    private String password;

    @OneToMany(mappedBy = "user")
    @Builder.Default
    private List<Address> addresses = new ArrayList<>();

    public void addAddress(Address address) {
        addresses.add(address);
        address.setUser(this);
    }

    public void removeAddress(Address address) {
        addresses.remove(address);
        address.setUser(null);
    }
}

```

`Address.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.*;

@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
@ToString
@Entity
@Table(name = "addresses")
public class Address {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    private Long id;

    @Column(name = "street", nullable = false)
    private String street;

    @Column(name = "city", nullable = false)
    private String city;

    @Column(name = "zip", nullable = false)
    private String zip;

    @ManyToOne
    @JoinColumn(name = "user_id")
    @ToString.Exclude
    private User user;
}

```

`StoreApplication.java`

```java
package com.abhisekdutta.store;

import com.abhisekdutta.store.entities.Address;
import com.abhisekdutta.store.entities.User;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StoreApplication {
    public static void main(String[] args) {
        var user = User.builder()
            .id(1L)
            .name("Abhisek Dutta")
            .email("abhisek.dutta.507@gmail.com")
            .password("nsuhs8q3jnd")
            .build();

        var address = Address.builder()
            .id(1L)
            .street("78/65 Bhai Sahab Road")
            .city("Kolkata")
            .zip("800000")
            .build();

        user.addAddress(address);

        System.out.println("User: " + user.toString());
    }
}

```

Output:

```txt
User: User(id=1, name=Abhisek Dutta, email=abhisek.dutta.507@gmail.com, addresses=[Address(id=1, street=78/65 Bhai Sahab Road, city=Kolkata, zip=800000)])
```
