# Spring Boot: Setup and Fundamentals

This guide covers running a Spring Boot application, configuring common
development settings, adding dependencies, creating a controller, and
understanding the IoC container.

## Run a Spring Boot Application

1. Go to project directory
2. Run `./mvnw spring-boot:run` in terminal
3. Visit [http://localhost:8080/](http://localhost:8080/) on Chrome

## Useful URLs

- [Spring Initializr](https://start.spring.io/)
- [Maven Central](https://central.sonatype.com/)

## Dependencies

- `spring-boot-starter-web`
- `spring-boot-devtools`

### Add a Dependency in the IDE

1. Press `Cmd + Shift + O` to open the File Explorer.
2. Search for and open `pom.xml`.
3. Press `Cmd + N` to open the Generate palette.
4. Select **Dependency** to open the Maven Artifact Search window.
5. Search for the dependency, for example, `spring-boot-devtools`.
6. Select the required artifact. Hold `Cmd` to select multiple artifacts.
7. Click **Add**.
8. Remove the artifact's version tag.
9. Sync the Maven artifacts.

## Configure the IDE

### Enable Automatic Builds

1. Open Settings.
2. Go to **Build, Execution, Deployment** > **Compiler**.
3. Enable **Build project automatically**.
4. Open **Advanced Settings** and find the **Compiler** section.
5. Enable **Allow auto-make to start even if developed application is currently running**.

### Enable Annotation Processing for Lombok

Lets **Lombok** generate getters, setters, constructors, and more at compile time, so you write **less boilerplate code**. *(Requires the `lombok` dependency.)*

1. Open **Settings**.
2. Go to **Build, Execution, Deployment** > **Compiler** > **Annotation Processors**.
3. Enable **Enable annotation processing**.
4. Click **Apply** / **OK**, then **Rebuild Project**.

### Force Restart

Press `Ctrl + R` to force a restart.

## Configure the Application Port

1. Press `Cmd + Shift + O` to open the File Explorer.
2. Search for `properties` and open `application.properties`.
3. Add or update `server.port=3001`.
4. Restart the application using `Ctrl + R`.

## What You'll Learn

### Controllers

- [Create the First Controller](./controller/README.md)

### Spring IoC Container

- [Spring IoC Container](./iot-container/README.md#what-is-a-bean)

- [Register and Inject Spring Beans](./iot-container/README.md#registering-and-injecting-spring-beans)

- [Configure Spring Beans with Java Configuration](./iot-container/README.md#configuring-spring-beans-with-java-configuration)

- [Use Lazy Initialization](./iot-container/README.md#lazy-initialization)

- [Understand Bean Scopes](./iot-container/README.md#bean-scopes)

- [Manage the Spring Bean Lifecycle](./iot-container/README.md#spring-bean-lifecycle-initialization-and-destruction)

### Database Integration

- [Database Integration](./database-integration/README.md)

### Spring Data JPA Repositories

- [Repositories](./repositories/README.md)

### Data Transfer Objects

- [Data Transfer Objects](./dtos/README.md) - Keep API responses stable with small, read-only objects.

### MapStruct Mapper

- [MapStruct Mapper](./mapper/README.md) - Generate entity-to-DTO mapping code with MapStruct.

### CRUD API Endpoint

- [Build a read-only API endpoint](./crud-api-endpoint/README.md)
- [Build a complete CRUD API with one-to-many joins](https://github.com/abhisekdutta507/springboot-one-to-many-joins/tree/feat/one-to-many-join) - Full working example of the DTO and entity-mapping patterns.
