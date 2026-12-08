# Share — Spring Cloud Alibaba Microservices

A resource-sharing platform split into two Spring Boot microservices. Users contribute shares, admins audit them, and an approved share earns its author bonus points. The services find each other through **Nacos**, call each other with **Feign** / **Ribbon**, and hand off the bonus asynchronously through **RocketMQ**.

| Service | Port | Responsibility |
|---|---|---|
| [`content-center`](content-center) | 8089 | Shares, audit workflow, notices, user lookups through Feign |
| [`user-center`](user-center) | 8006 | Users, login, bonus points and the bonus event log |

## How the services work together

1. A user contributes a share (`POST /shares/contribute`); it waits for audit.
2. An admin audits it (`PUT /admin/shares/audit/{id}`).
3. When the share passes, `content-center` sends a `UserAddBonusMsgDTO` to the RocketMQ topic `hello-bonus`.
4. `user-center`'s `AddBonusListener` consumes it, adds the points and writes a `BonusEventLog`.

The audit endpoint also has variants that call `user-center` directly (`auditByFegin`, `auditByAsync`, `auditByAsyncRestTemplate`), to compare synchronous Feign, async and RestTemplate calls with the message-queue version.

## Features

- **Service discovery** with Nacos, plus a custom Ribbon rule (`NacosWeightedRule`) that picks instances by their Nacos weight
- **Declarative HTTP clients** with OpenFeign, with global and per-client configuration
- **Flow control** with Sentinel (`SentinelTest`, `byResource` endpoint)
- **Asynchronous messaging** with RocketMQ for the bonus flow
- **Paging** with PageHelper, generic CRUD with tk.mybatis Mapper, request validation with Hibernate Validator
- **API docs** with Swagger 2 (generated AsciiDoc and HTML in `content-center/src/docs`)
- **Dockerfile** for `content-center`

## Tech Stack

| Layer | Technologies |
|---|---|
| Framework | Spring Boot 2.3, Spring Cloud Hoxton, Spring Cloud Alibaba |
| Cloud | Nacos discovery, OpenFeign, Ribbon, Sentinel, RocketMQ |
| Data | MySQL, tk.mybatis Mapper, PageHelper |
| Other | Swagger 2, Lombok, Actuator, Docker |

## Project Structure

```
content-center/
├── controller/      shares, admin audit, notices, users, test endpoints
├── service/         ShareService (audit + MQ), NoticeService, UserService
├── feignclient/     UserCenterFeignClient and test clients
├── configuration/   Feign, Ribbon, Nacos weighted rule, Swagger
└── domain/          entities, DTOs, VOs, AuditStatusEnum
user-center/
├── controller/      users, login, bonus updates
├── listener/        AddBonusListener (RocketMQ consumer)
└── mapper/          UserMapper, BonusEventLogMapper
```

## Running Locally

1. Start MySQL (databases `content_center` and `user_center`), a Nacos server on port 8848, and a RocketMQ name server on port 9876.
2. Point each service's `src/main/resources/application.yml` at them (datasource, `spring.cloud.nacos.discovery.server-addr`, `rocketmq.name-server`).
3. Start `user-center`, then `content-center`:

```bash
cd user-center && ./mvnw spring-boot:run
cd content-center && ./mvnw spring-boot:run
```
