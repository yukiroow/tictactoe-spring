# XOxO Spring API

This repository contains my Spring Boot JDK 25 REST API implementation for the Spring boot training module.

## Getting Started

1. Clone Repository
```shell
git clone https://github.com/yukiroow/tictactoe-spring.git
```

2. Build and Package the project
```shell
mvn clean package
```

3. Deploy to Payara5
```shell
asadmin deploy target/tictactoe-spring-1.0.0.war
```
> Make sure your Payara5 instance is running `asadmin start-domain`

## Postman collection

Import `postman/tictactoe-spring.postman_collection.json` and set `baseUrl` to your test deployment.

## Original Project Specifications

The full specification for this project is maintained in [PROJECT.md](docs/PROJECT.md).
