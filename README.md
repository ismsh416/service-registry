# service-registry

Eureka server, built with Spring Boot and Groovy, that lets the other services find each other by name.

It is used by:

- [Customer-Service](https://github.com/ismsh416/Customer-Service)
- [Bus-Pass-Service](https://github.com/ismsh416/Bus-Pass-Service)

## Run

Requires Java 17. Start this service before the others.

```bash
./gradlew bootRun
```

The Eureka dashboard is at http://localhost:8761.
