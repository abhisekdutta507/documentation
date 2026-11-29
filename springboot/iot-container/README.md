# IoC Container

Spring's IoC (Inversion of Control) container creates, configures, and manages
beans and their lifecycles. It also supplies dependencies to objects instead
of requiring application code to create and wire those dependencies itself.

## What is a Bean?

A Spring bean is an object managed by the IoC container. It is an instance of
a Java class registered with Spring, for example through component scanning or
a `@Bean` method.

## Registering and Injecting Spring Beans

With component scanning covering their packages, Spring discovers `@Service`
classes and registers their instances as beans. This example defines two
implementations of `NotificationService`. `@Primary` makes one the default
injection candidate, while `@Qualifier` can select a specific implementation.

### Define the Service Contract

`NotificationService.java`

```java
package com.abhisekdutta.store;

public interface NotificationService {
    public void send(String message);
}

```

### Register the Implementations

`EmailNotificationService.java`

`@Service("Email")` registers this implementation with the bean name `Email`.
`@Primary` makes it the default candidate when Spring injects a
`NotificationService`.

```java
package com.abhisekdutta.store;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Service;

@Service("Email")
@Primary
public class EmailNotificationService implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("Sending email: " + message);
    }
}

```

`SMSNotificationService.java`

`@Service("SMS")` registers the SMS implementation with the bean name `SMS`.

```java
package com.abhisekdutta.store;

import org.springframework.stereotype.Service;

@Service("SMS")
public class SMSNotificationService implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("Sending SMS: " + message);
    }
}

```

### Inject a Service with Constructor Injection

`NotificationManager` is also registered as a bean. Its constructor requests a
`NotificationService`; because the parameter has no qualifier, Spring injects
the primary `EmailNotificationService`.

`NotificationManager.java`

```java
package com.abhisekdutta.store;

import org.springframework.stereotype.Service;

@Service("Notification")
public class NotificationManager {
    private final NotificationService notificationService;

    public NotificationManager(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void sendNotification(String message) {
        notificationService.send(message);
    }
}

```

### Use `@Autowired` for Explicit Constructor Injection

When a class has multiple constructors, `@Autowired` tells Spring which
constructor to use for dependency injection. Spring supplies the
`NotificationService` bean; because `EmailNotificationService` is `@Primary`,
Spring selects it. In this example, the other constructor is a convenient
overload for creating the manager directly. Since Spring 4.3, a class with
only one constructor does not need `@Autowired`.

`NotificationManager.java`

```java
package com.abhisekdutta.store;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service("Notification")
public class NotificationManager {
    private final NotificationService notificationService;
    private final String prefix;

    public NotificationManager(NotificationService notificationService) {
        this(notificationService, "");
    }

    @Autowired
    public NotificationManager(
            NotificationService notificationService,
            @Value("${notification.prefix:}") String prefix) {
        this.notificationService = notificationService;
        this.prefix = prefix;
    }

    public void sendNotification(String message) {
        notificationService.send(prefix + message);
    }
}
```

The annotated constructor receives the service bean and the optional
`notification.prefix` property. If the property is not configured, its value
is an empty string. When the application calls `sendNotification()` without
that property set, the email service produces:

Output:

```txt
Sending email: Hello, this is a test message!
```

### Retrieve the Manager from the Application Context

The application context can retrieve the `NotificationManager` bean. Calling
`sendNotification()` delegates to its injected service.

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

        var notificationService = context.getBean(NotificationManager.class);
        notificationService.sendNotification("Hello, this is a test message!");
    }

}

```

Output:

```txt
Sending email: Hello, this is a test message!
```

### Select a Specific Implementation with `@Qualifier`

To use a particular implementation instead of the primary bean, add
`@Qualifier("SMS")` to the `NotificationService` constructor parameter in
`NotificationManager`.

`NotificationManager.java`

```java
package com.abhisekdutta.store;

import org.springframework.stereotype.Service;

@Service("Notification")
public class NotificationManager {
    private final NotificationService notificationService;

    public NotificationManager(@Qualifier("SMS") NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void sendNotification(String message) {
        notificationService.send(message);
    }
}

```

Output:

```txt
Sending SMS: Hello, this is a test message!
```

### Reading Configuration with `@Value`

Spring Boot makes externalized configuration available to Spring beans through
its `Environment`. `@Value` injects a property using a `${property.name}`
placeholder. The examples below show the supported properties and YAML formats.

#### `application.properties`

In `src/main/resources/application.properties`, use dotted property names:

```sh
spring.application.name=store
server.port=3001
mail.server.url=https://api.sendgrid.com
mail.server.apiKey=7uief9k04g
```

#### `application.yaml`

YAML expresses the mail settings with nested keys:

```yaml
spring:
  application:
    name: store

server:
  port: 3001

mail:
  server:
    url: https://api.sendgrid.com
    apiKey: 7uief9k04h
```

#### Injecting Values into a Bean

The placeholders in `EmailNotificationService` match the configured property
names. Spring resolves them when it creates the bean. Treat API keys as secrets:
use environment variables or a secret manager in real deployments, and never
print real credentials to application logs.

`EmailNotificationService.java`

```java
package com.abhisekdutta.store;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Service;

@Service("Email")
@Primary
public class EmailNotificationService implements NotificationService {
    @Value("${mail.server.url}")
    private String url;

    @Value("${mail.server.apiKey}")
    private String apiKey;

    @Value("${mail.server.apiSecret:48eddahIwd033}")
    private String apiSecret;

    @Override
    public void send(String message) {
        System.out.println("URL: " + url);
        System.out.println("API Key: " + apiKey);
        System.out.println("API Secret: " + apiSecret);
        System.out.println("Sending email: " + message);
    }
}

```

Output:

```txt
URL: https://api.sendgrid.com
API Key: 7uief9k04h
API Secret: 48eddahIwd033
Sending email: Hello, this is a test message!
```

### Provide a Default Value with `@Value`

In a placeholder such as `${property.name:default-value}`, Spring uses the
value after `:` only when the property is not configured. The example uses
this fallback for `mail.server.apiSecret`. Keep defaults non-sensitive: never
hard-code real credentials or print them to logs. Load secrets from environment
variables or a secrets manager instead.

```java
@Value("${mail.server.apiSecret:48eddahIwd033}")
```

## Configuring Spring Beans with Java Configuration

This example defines a `PaymentService` contract with two implementations.
`OrderService` depends on the interface, while `AppConfig` registers the
implementations and selects which one to inject based on configuration.

### Define the Payment Service

`PaymentService.java`

```java
package com.abhisekdutta.store;

public interface PaymentService {
    void processPayment(double amount);
}

```

### Implement the Payment Providers

Each provider implements the same interface with its own payment behavior.

`PayUMoneyPaymentService.java`

```java
package com.abhisekdutta.store;

public class PayUMoneyPaymentService implements PaymentService {
    @Override
    public void processPayment(double amount) {
        System.out.println("\nGateway: Pay U Money");
        System.out.println("Amount: " + amount);
    }
}

```

`RazorpayPaymentService.java`

```java
package com.abhisekdutta.store;

public class RazorpayPaymentService implements PaymentService {
    @Override
    public void processPayment(double amount) {
        System.out.println("\nGateway: Razorpay");
        System.out.println("Amount: " + amount);
    }
}

```

### Inject the Selected Provider into `OrderService`

`OrderService` depends on `PaymentService`, so it can work with either
implementation without depending on a specific payment provider.

`OrderService.java`

```java
package com.abhisekdutta.store;

public class OrderService {
    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    public void placeOrder() {
        paymentService.processPayment(20);
    }
}

```

### Select a Provider with Configuration

The provider setting in `application.yaml` is read by `AppConfig` to decide
which implementation to supply to `OrderService`.

`application.yaml`

```sh
mail:
  server:
    url: https://api.sendgrid.com
    apiKey: 7uief9k04h

payment:
  service:
    type: payumoney
```

`AppConfig` uses `@Configuration` and `@Bean` methods to register the
implementations and create an `OrderService` with the selected provider.

`AppConfig.java`

```java
package com.abhisekdutta.store;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {
    @Value("${payment.service.type}")
    private String paymentServiceType;

    @Bean
    public PaymentService payumoney() {
        return new PayUMoneyPaymentService();
    }

    @Bean
    public PaymentService razorpay() {
        return new RazorpayPaymentService();
    }

    @Bean
    public OrderService orderService() {
        if (paymentServiceType.equals("razorpay"))
            return new OrderService(razorpay());
        return new OrderService(payumoney());
    }
}

```

### Retrieve and Use the Bean

The application context provides the configured `OrderService` bean, which
delegates payment processing to the selected provider.

`Main.java`

```java
package com.abhisekdutta.store;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;

@SpringBootApplication
public class StoreApplication {

    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(StoreApplication.class, args);

        var orderService = context.getBean(OrderService.class);
        orderService.placeOrder();
    }

}

```

Output:

```txt

Gateway: Pay U Money
Amount: 20.0
```

### Change the Selected Provider

Changing the provider setting in `application.yaml` selects a different
implementation, so the resulting output changes as well.

```sh
mail:
  server:
    url: https://api.sendgrid.com
    apiKey: 7uief9k04h

payment:
  service:
    type: razorpay
```


```txt

Gateway: Razorpay
Amount: 20.0
```

## Lazy Initialization

### Default Singleton Initialization

By default, Spring eagerly creates singleton beans while starting the
application context. The previous configuration declares these three beans:

- `PayUMoneyPaymentService`
- `RazorpayPaymentService`
- `OrderService`

Spring creates both payment-provider beans, including the provider that is not
selected by `OrderService`. Apply `@Lazy` to a bean declaration to defer that
bean's creation until it is first requested.

### Defer Bean Creation with `@Lazy`

In this configuration, `@Lazy` is applied to all three `@Bean` methods, so
Spring does not create these beans during application-context startup unless
another eager bean requires one.

`AppConfig.java`

```java
package com.abhisekdutta.store;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Lazy;

@Configuration
public class AppConfig {
    @Value("${payment.service.type}")
    private String paymentServiceType;

    @Bean
    @Lazy
    public PaymentService payumoney() {
        return new PayUMoneyPaymentService();
    }

    @Bean
    @Lazy
    public PaymentService razorpay() {
        return new RazorpayPaymentService();
    }

    @Bean
    @Lazy
    public OrderService orderService() {
        if (paymentServiceType.equals("razorpay"))
            return new OrderService(razorpay());
        return new OrderService(payumoney());
    }
}

```

It will only create the instances that we use,

`StoreApplication.java`

```java
package com.abhisekdutta.store;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StoreApplication {

    public static void main(String[] args) {
        SpringApplication.run(StoreApplication.class, args);
    }

}

```

### When Are Lazy Beans Created?

This `main` method starts the application context but does not request these
beans, so they remain uninitialized in this example. If `OrderService` is
requested, Spring creates it and the selected payment provider; the other
provider remains uninitialized. Lazy initialization can reduce startup work,
but it defers bean creation and related errors until the bean is first needed.

With Razorpay selected, requesting `OrderService` creates only these two bean
instances:

- OrderService
- RazorpayPaymentService

```txt
Instance: RazorpayPaymentService
Instance: OrderService

Gateway: Razorpay
Amount: 20.0
```

Because this [example](#defer-bean-creation-with-lazy) only starts the application context and doesn't request
these lazy beans, no `OrderService` or `RazorpayPaymentService` instance is
created.

## Bean Scopes

- Singleton
- Prototype
- Request
- Session

### Singleton Scope: One Shared Instance

`singleton` is Spring's default scope. The container creates one instance of
each bean definition per application context and returns that same instance
for every lookup. In this example, `@Lazy` delays creation but does not change
the singleton scope. Because singleton beans can be shared across threads,
avoid storing request-specific mutable state in them.

`AppConfig.java`

```java
package com.abhisekdutta.store;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Lazy;

@Configuration
public class AppConfig {
    @Value("${payment.service.type}")
    private String paymentServiceType;

    @Bean
    @Lazy
    @Scope("singleton")
    public PaymentService payumoney() {
        return new PayUMoneyPaymentService();
    }

    @Bean
    @Lazy
    @Scope("singleton")
    public PaymentService razorpay() {
        return new RazorpayPaymentService();
    }

    @Bean
    @Lazy
    @Scope("singleton")
    public OrderService orderService() {
        if (paymentServiceType.equals("razorpay"))
            return new OrderService(razorpay());
        return new OrderService(payumoney());
    }
}

```

Output:

```txt
Instance: RazorpayPaymentService
Instance: OrderService

Gateway: Razorpay
Amount: 20.0

Gateway: Razorpay
Amount: 20.0
```

### Prototype Scope: A New Instance per Lookup

`prototype` scope tells Spring to create a new bean instance each time the
container is asked for it. Here, each lookup of `OrderService` returns a new
instance, while its payment-service dependencies retain the singleton scope
defined in the previous example. Injecting a prototype directly into a
singleton only supplies one instance when that singleton is created; use a
provider such as `ObjectProvider<T>` when a new instance is needed on demand.

`AppConfig.java`

```java
@Bean
@Lazy
@Scope("prototype")
public OrderService orderService() {
    if (paymentServiceType.equals("razorpay"))
        return new OrderService(razorpay());
    return new OrderService(payumoney());
}
```

Output:

```txt
Instance: RazorpayPaymentService
Instance: OrderService

Gateway: Razorpay
Amount: 20.0

Gateway: Razorpay
Amount: 20.0
```

## Spring Bean Lifecycle: Initialization and Destruction

Spring calls lifecycle callbacks at specific points in a bean's life. A
`@PostConstruct` method runs after dependency injection, before the bean is
used. A `@PreDestroy` method runs when the application context closes. In this
example, `OrderService` demonstrates both callbacks.

`Razorpay.java`

```java
package com.abhisekdutta.store;

import java.text.NumberFormat;

public class Razorpay implements PaymentService {
    public Razorpay() {
        System.out.println("Instance: Razorpay");
    }

    @Override
    public void processPayment(double amount) {
        System.out.println("Gateway: Razorpay");
        System.out.println("Processing Payment: " + NumberFormat.getCurrencyInstance().format(amount));
    }
}

```

`PayU.java`

```java
package com.abhisekdutta.store;

import java.text.NumberFormat;

public class PayU implements PaymentService {
    public PayU() {
        System.out.println("Instance: PayU");
    }

    @Override
    public void processPayment(double amount) {
        System.out.println("Gateway: PayU");
        System.out.println("Processing Payment: " + NumberFormat.getCurrencyInstance().format(amount));
    }
}

```

`OrderService.java`

```java
package com.abhisekdutta.store;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;

public class OrderService {
    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        System.out.println("Instance: OrderService");
        this.paymentService = paymentService;
    }

    @PostConstruct
    private void init() {
        System.out.println("LifeCycle: OrderService Initialized");
    }

    @PreDestroy
    private void willDestroy() {
        System.out.println("LifeCycle: OrderService Will Be Destroyed");
    }

    public void placeOrder(double amount) {
        paymentService.processPayment(amount);
    }
}

```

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

        var orderServiceA = context.getBean(OrderService.class);
        orderServiceA.placeOrder(100);

        var orderServiceB = context.getBean(OrderService.class);
        orderServiceB.placeOrder(300);

        var orderServiceC = context.getBean(OrderService.class);
        orderServiceC.placeOrder(50);
    }
}

```

Output:

```txt
Instance: PayU
Instance: OrderService
LifeCycle: OrderService Initialized

Gateway: PayU
Processing Payment: ₹100.00
Gateway: PayU
Processing Payment: ₹300.00
Gateway: PayU
Processing Payment: ₹50.00

```

The output shows `OrderService` initialization. Its `@PreDestroy` method has
not run because the application context is still open.

### Trigger `@PreDestroy` by Closing the Context

To run destruction callbacks explicitly, use
`ConfigurableApplicationContext`, which provides a `close()` method.

`StoreApplication.java`

```java
package com.abhisekdutta.store;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;

@SpringBootApplication
public class StoreApplication {
    public static void main(String[] args) {
        ConfigurableApplicationContext context = SpringApplication.run(StoreApplication.class, args);

        var orderServiceA = context.getBean(OrderService.class);
        orderServiceA.placeOrder(100);

        var orderServiceB = context.getBean(OrderService.class);
        orderServiceB.placeOrder(300);

        var orderServiceC = context.getBean(OrderService.class);
        orderServiceC.placeOrder(50);

        context.close();
    }
}

```

Calling `close()` shuts down the context and runs `OrderService`'s
`@PreDestroy` method. Spring Boot also closes its context during application
shutdown; calling `close()` explicitly makes the callback run before the
`main` method finishes.

```java
ConfigurableApplicationContext context = SpringApplication.run(StoreApplication.class, args);
context.close();
```

Output:

```txt
Instance: PayU
Instance: OrderService
LifeCycle: OrderService Initialized

Gateway: PayU
Processing Payment: ₹100.00
Gateway: PayU
Processing Payment: ₹300.00
Gateway: PayU
Processing Payment: ₹50.00

LifeCycle: OrderService Will Be Destroyed
```
