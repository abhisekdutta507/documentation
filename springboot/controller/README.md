# Create the First Controller

In Spring MVC, a controller handles web requests. Remember: **request in,
controller handles it, response out**. Here, `@RequestMapping("/")` sends
requests for `/` to `index()`, which returns the view name `index.html`.

`HomeController.java`

```java
package com.abhisekdutta.store;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class HomeController {
    @Value("${spring.application.name}")
    private String appName;

    @RequestMapping("/")
    public String index() {
        return getViewName();
    }

    private String getViewName() {
        return "index.html";
    }
}

```
