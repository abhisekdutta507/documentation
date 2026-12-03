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

### 5. Add JPA Buddy

1. Press `Cmd + ,` (Mac) / `Ctrl + Alt + S` (Windows/Linux) → open the **Settings** window
2. Go to **Plugins**
3. Search for `JPA Buddy` → install **JPA Buddy**
4. Restart IntelliJ

#### Why use JPA Buddy?

**JPA Buddy** is a free **IntelliJ** plugin that does the boring JPA work for you, so you don't have to type every annotation by hand. With it you can:

- **Generate JPA entities from your database tables** — create an `@Entity` class from an existing table (for example, a `User` class from a `users` table) instead of writing it yourself.
- **Generate Spring Data JPA repositories** for your entities.
- **Generate Flyway migration** scripts from your entities, so schema changes are saved as versioned migrations.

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

### Create a Many-to-Many relationship with `@ManyToMany`, joined by a `user_tags` table

**Many-to-many** means a row on one side can link to many rows on the other side, and rows on that other side can link back to many rows. Here, one **User** can have many **Tag**s, and the same **Tag** can be attached to many **User**s. Neither `users` nor `tags` has room for that link, so the database adds a small extra **join table**. This is a *bidirectional* mapping, and `@ManyToMany` is used on both sides.

- **Join table `user_tags`** — a small link table with two columns, `user_id` and `tag_id`. The pair `(user_id, tag_id)` is the **primary key**, so the same link can't appear twice. Each column is a **foreign key**: `user_id` points at `users.id`, `tag_id` points at `tags.id`. `on delete cascade` removes the link rows automatically when a user or tag is deleted. The table holds **no other data**.
- **No extra column on `users` or `tags`** — unlike one-to-many, neither side needs a foreign-key column; all the linking lives in `user_tags`.
- **JPA `@ManyToMany`** — put `@ManyToMany` on just **one** side (`User.tags`) and add `@JoinTable(name = "user_tags", joinColumns = @JoinColumn(name = "user_id"), inverseJoinColumns = @JoinColumn(name = "tag_id"))`. This side **owns** the relationship. The other side (`Tag.users`) only adds `@ManyToMany(mappedBy = "tags")`, meaning it is the read-only mirror.
- **Keep both sides in sync** — `addTag(...)` adds the tag to `tags` **and** adds this user to `tag.getUsers()`, so the in-memory objects match the database links.
- **Use `Set`, not `List`** — a `Set` avoids duplicate links; give entities `equals`/`hashCode`.
- **Same rules apply** — `@NoArgsConstructor` is still needed for JPA; `@ToString.Exclude` avoids infinite recursion; nothing here changes the code or output below.

table `users`

```sql
create table users
(
    id       bigint auto_increment
        primary key not null,
    name     varchar(60) not null,
    email    varchar(60) not null,
    password varchar(60) not null
);

```

table `tags`

```sql
create table tags
(
    id   bigint auto_increment
        primary key not null,
    name varchar(16) not null
);


```

table `user_tags`

```sql
create table user_tags
(
    user_id bigint not null,
    tag_id  bigint not null,
    primary key (user_id, tag_id),
    constraint user_tags_tags_id_fk
        foreign key (tag_id) references tags (id)
            on delete cascade,
    constraint user_tags_users_id_fk
        foreign key (user_id) references users (id)
            on delete cascade
);

```

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

@Getter
@Setter
@ToString
@NoArgsConstructor
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    private Long id;

    @Column(name = "name", nullable = false)
    private String name;

    @Column(name = "email", nullable = false)
    private String email;

    @Column(name = "password", nullable = false)
    @ToString.Exclude
    private String password;

    @OneToMany(mappedBy = "user")
    private List<Address> addresses = new ArrayList<>();

    @ManyToMany
    @JoinTable(
        name = "user_tags",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private Set<Tag> tags = new HashSet<>();

    public User(Long id, String name, String email, String password) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.password = password;
    }

    public void addAddress(Address address) {
        address.setUser(this);
        addresses.add(address);
    }

    public void addTag(String name) {
        var tag = new Tag(
            1L,
            name
        );
        tag.getUsers().add(this);
        tags.add(tag);
    }
}

```

`Tag.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

import java.util.HashSet;
import java.util.Set;

@Getter
@Setter
@ToString
@NoArgsConstructor
@Entity
@Table(name = "tags")
public class Tag {
    @Id
    @Column(name = "id", nullable = false)
    private Long id;

    @Column(name = "name", nullable = false)
    private String name;

    @ManyToMany(mappedBy = "tags")
    @ToString.Exclude
    private Set<User> users = new HashSet<>();

    public Tag(Long id, String name) {
        this.id = id;
        this.name = name;
    }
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
        var user = new User(
            1L,
            "Abhisek Dutta",
            "abhisekdutta@gmail.com",
            "gdcgsh2zsct"
        );
        user.addTag("temp");

        System.out.println(user.toString());
    }
}

```

Output

```txt
User(id=1, name=Abhisek Dutta, email=abhisekdutta@gmail.com, addresses=[], tags=[Tag(id=1, name=temp)])
```

### Create a One-to-One relationship

**One-to-one** means one row in a table is linked to at most one row in another table, and the other way around. Here, each **User** has one **Profile**, and each profile belongs to one user. This is a *bidirectional* mapping.

- **One row, one match** — unlike one-to-many, each side can point to at most one row on the other side; here `users` and `profiles` pair up one for one.
- **Owning side (`Profile`)** — `@OneToOne @JoinColumn(name = "id") private User user`. The owning side stores the link; `@JoinColumn(name = "id")` uses the profile's own `id`.
- **Shared primary key with `@MapsId`** — `@MapsId` reuses the user's `id` as the profile's `id`, so no separate `profile_id` column is added; the profile's key **is** the link to the user.
- **Other side (`User`)** — `@OneToOne(mappedBy = "user") private Profile profile`. `mappedBy` says `Profile` owns the link; nothing extra is added to `users`.
- **Same rules apply** — `@NoArgsConstructor` for JPA; `@ToString.Exclude` on the back-reference avoids infinite recursion.

`Profile.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;
import org.hibernate.annotations.ColumnDefault;

import java.time.LocalDate;

@Getter
@Setter
@NoArgsConstructor
@ToString
@Entity
@Table(name = "profiles")
public class Profile {
    @Id
    @Column(name = "id", nullable = false)
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "bio", nullable = false)
    private String bio;

    @Column(name = "phone_number", nullable = false)
    private String phone;

    @Column(name = "date_of_birth")
    private LocalDate dateOfBirth;

    @ColumnDefault("0")
    @Column(name = "loyalty_points", columnDefinition = "int UNSIGNED")
    private Long loyaltyPoints;

    // Owner
    @OneToOne
    @JoinColumn(name = "id")
    @MapsId
    @ToString.Exclude
    private User user;

    public Profile(Long id, String bio, String phone, LocalDate dateOfBirth, Long loyaltyPoints) {
        this.id = id;
        this.bio = bio;
        this.phone = phone;
        this.dateOfBirth = dateOfBirth;
        this.loyaltyPoints = loyaltyPoints;
    }
}

```

`User.java`

```java
package com.abhisekdutta.store.entities;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

@Getter
@Setter
@ToString
@NoArgsConstructor
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    private Long id;

    @Column(name = "name", nullable = false)
    private String name;

    @Column(name = "email", nullable = false)
    private String email;

    @Column(name = "password", nullable = false)
    @ToString.Exclude
    private String password;

    @OneToMany(mappedBy = "user")
    private List<Address> addresses = new ArrayList<>();

    @ManyToMany
    @JoinTable(
        name = "user_tags",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private Set<Tag> tags = new HashSet<>();

    @OneToOne(mappedBy = "user")
    private Profile profile;

    public User(Long id, String name, String email, String password) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.password = password;
    }
}

```

`StoreApplication.java`

```java
package com.abhisekdutta.store;

import com.abhisekdutta.store.entities.Profile;
import com.abhisekdutta.store.entities.User;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.time.LocalDate;

@SpringBootApplication
public class StoreApplication {
    public static void main(String[] args) {
        var user = new User(
            1L,
            "Abhisek Dutta",
            "abhisekdutta@gmail.com",
            "gdcgsh2zsct"
        );

        var profile = new Profile(
            user.getId(),
            "Software Engineer",
            "+91 8697902140",
            LocalDate.of(1996, 7, 18),
            100L
        );
        user.setProfile(profile);

        System.out.println(user.toString());
    }
}

```
