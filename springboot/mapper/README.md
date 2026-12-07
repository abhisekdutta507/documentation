# 🗺️ MapStruct Mapper

*Generate entity-to-DTO mappers instead of writing the conversion by hand.*

**MapStruct** is an annotation processor: you declare a mapper interface, and at compile time it generates the implementation that copies matching fields from the entity to the DTO. With `componentModel = "spring"`, the generated mapper is registered as a Spring bean, ready to be injected anywhere.

- **`@Mapper(componentModel = "spring")`** makes the generated mapper a Spring bean.
- **One mapper per entity** keeps each conversion small, testable, and easy to find.
- **`userMapper::from`** is a method reference that plugs the mapper into a stream.

---

## ⚙️ Add MapStruct to the project

Official setup guide: [MapStruct Installation](https://mapstruct.org/documentation/installation/).

**Maven** is the build tool used by the Spring Boot project in this guide. Add the `mapstruct` dependency and register `mapstruct-processor` as an annotation processor, so the mapper implementations are generated at compile time:

`pom.xml`

```xml
<properties>
    <org.mapstruct.version>1.6.3</org.mapstruct.version>
    <lombok-mapstruct-binding.version>0.2.0</lombok-mapstruct-binding.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>${org.mapstruct.version}</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>${lombok.version}</version>
                    </path>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${org.mapstruct.version}</version>
                    </path>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok-mapstruct-binding</artifactId>
                        <version>${lombok-mapstruct-binding.version}</version>
                    </path>
                    <!-- other annotation processors -->
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

The Spring Boot parent POM already manages the compiler plugin version, the Java `source`/`target` level, and the Lombok version, so the snippet only declares the processor paths. The Lombok processor is listed first so it runs before MapStruct, and `lombok-mapstruct-binding` lets MapStruct see the getters, setters, and constructors Lombok generates. Drop both Lombok paths if the project does not use Lombok.

**Gradle** alternative:

```groovy
dependencies {
    implementation 'org.mapstruct:mapstruct:1.6.3'
    annotationProcessor 'org.mapstruct:mapstruct-processor:1.6.3'
}
```

After changing the build file, reload the project and make sure annotation processing is enabled in the IDE (see [Enable Annotation Processing for Lombok](../README.md#enable-annotation-processing-for-lombok)).

---

## 🧩 Create the mappers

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

`AddressMapper.java`

```java
package com.abhisekdutta.store.mappers;

import com.abhisekdutta.store.dtos.AddressDto;
import com.abhisekdutta.store.entities.Address;
import org.mapstruct.Mapper;

@Mapper(componentModel = "spring")
public interface AddressMapper {
    AddressDto from(Address address);
}

```

---

## 🔌 Use a mapper in a service

Inject the mapper through the constructor (`@AllArgsConstructor` generates it for the `final` fields). In `findAll()` every entity in the stream is mapped; in `findById()` the `Optional` result is mapped, or `null` is returned when the row is missing.

`UserService.java`

```java
// ...

import com.abhisekdutta.store.mappers.UserMapper;

@AllArgsConstructor
@Service
public class UserService {
    // ...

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

`AddressService.java`

```java
// ...

import com.abhisekdutta.store.mappers.AddressMapper;

@AllArgsConstructor
@Service
public class AddressService {
    // ...

    private final AddressMapper addressMapper;

    public Iterable<AddressDto> findAll() {
        return addressRepository.findAll()
            .stream()
            .map(addressMapper::from)
            .toList();
    }

    public AddressDto findById(Long id) {
        return addressRepository.findById(id)
            .map(addressMapper::from)
            .orElse(null);
    }
}

```
