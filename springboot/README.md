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

### Force Restart

Press `Ctrl + R` to force a restart.

## Configure the Application Port

1. Press `Cmd + Shift + O` to open the File Explorer.
2. Search for `properties` and open `application.properties`.
3. Add or update `server.port=3001`.
4. Restart the application using `Ctrl + R`.

## Create the First Controller

See the [Create the First Controller guide](./controller/README.md) for a
minimal Spring MVC controller example.

## IoC Container

See the [Spring IoC Container guide](./iot-container/README.md) for bean
registration, dependency injection, configuration, lazy initialization, and
bean scopes.
