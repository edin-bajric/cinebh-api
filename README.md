# Cinebh API

**REST API for a full-stack cinema booking platform.** Browse movies, search and filter showtimes, pick seats and pay by card.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-payments-635BFF?logo=stripe&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

**Frontend:** [cinebh-ui](https://github.com/edin-bajric/cinebh-ui), built with React + TypeScript

*Built solo during my internship at Atlantbh (Oct 2024 – Feb 2025). CI/CD and deployment were set up by the team's DevOps engineer.*

---

## About

Cinebh is a cinema web application for venues across Bosnia and Herzegovina. This repository holds the backend, a layered Spring Boot service that provides:

- the **movie catalogue**: currently showing, upcoming, featured and similar movies, with pagination
- **advanced search**: by title, city, cinema, genre, date, date range and showtime
- **user accounts**: sign-up, sign-in, logout and an email-based password reset
- **seat booking**: the seat map for each hall, with seat types and live availability
- **card payments** through Stripe, followed by an **email receipt**

## Highlights

- **Stateless JWT authentication** with Spring Security. Passwords are hashed with BCrypt, tokens last 7 days, and logout revokes the token.
- **Dynamic, composable search** built with JPA `Specification`s. Each filter is optional and combines with the others, and title search ignores both case and accents (`"joker folie a deux"` finds *Joker: Folie à Deux*).
- **Stripe PaymentIntents** integration. The card is tokenised in the browser and confirmed on the server.
- **Transactional email** through Mailgun, kept behind a `MailSender` interface so the provider can be swapped.
- **Versioned schema:** 39 Flyway migrations build the schema and seed realistic demo data (5 venues, 10 movies, seat layouts).
- **Clean layering:** controller → service → repository, DTOs at the API boundary, custom exceptions mapped to HTTP status codes.
- **OpenAPI/Swagger UI** documentation generated automatically.
- **Unit tests** with JUnit 5 and Mockito for services, controllers and models.

## Tech stack

| | |
| --- | --- |
| **Language / Framework** | Java 17, Spring Boot 3.3 (Web, Data JPA, Security) |
| **Database** | PostgreSQL 16, Flyway migrations |
| **Auth** | Spring Security, JWT (jjwt), BCrypt |
| **Integrations** | Stripe (payments), Mailgun (email) |
| **Docs** | springdoc-openapi / Swagger UI |
| **Testing** | JUnit 5, Mockito, Spring Security Test |
| **Tooling** | Maven, Lombok, Docker |

## Architecture

```
            ┌──────────────────────────────────────────────┐
 Request ─▶ │ JwtAuthenticationFilter                      │
            ├──────────────────────────────────────────────┤
            │ Controllers   rest/controllers   /api/**     │
            ├──────────────────────────────────────────────┤
            │ Services      core/services      business    │──▶ Stripe
            │                                  logic       │──▶ Mailgun
            ├──────────────────────────────────────────────┤
            │ Repositories  core/repositories  Spring Data │
            │ + Specs       core/spec          dyn. search │
            └──────────────────────────────────────────────┘
                                 │
                                 ▼
                       PostgreSQL (Flyway)
```

```
src/main/java/com/atlantbh/cinebh/
├── rest/        controllers, DTOs, security/CORS/Swagger config, JWT filter
├── core/        models, repositories, services, search specifications, exceptions
└── api/impl/    external integrations (Mailgun sender)
```

## Data model

![Entity-relationship diagram](erd.png)

The main entities are **Movie** (with genres, writers, performers, images and ratings), **Venue → Hall → Seat** (seat types Regular / VIP / Love, each with its own price), **Projection** and its showtimes, **AppUser** and **Ticket**.

## API overview

Full interactive documentation is available at **`/swagger-ui/index.html`** while the app runs.

| Area | Endpoints |
| --- | --- |
| Movies | `GET /api/movies/currently-showing`, `/upcoming`, `/featured`, `/{id}`, `/{id}/similar` |
| Venues, genres, showtimes | `GET /api/venues/`, `/api/venues/all`, `/api/genres/`, `/api/projection-times/` |
| Projections & seats | `GET /api/projections/details/{movieId}`, `GET /api/seats/{hallId}` |
| Auth | `POST /api/auth/sign-up`, `POST /api/auth/sign-in`, `DELETE /api/auth/logout` |
| Password reset | `POST /api/users/send-email`, `PATCH /api/users/validate-code`, `PATCH /api/users/reset-password` |
| Booking | `POST /api/payments/`, `POST /api/tickets/` |

Example search:

```http
GET /api/movies/currently-showing?city=Sarajevo&genres=Action&genres=Drama&projectionTime=18:00:00&date=2025-02-01&page=0&size=4
```

## Getting started

### Run the whole stack with Docker Compose

Clone both repositories into a folder named `cinebh`:

```sh
mkdir cinebh && cd cinebh
git clone https://github.com/edin-bajric/cinebh-api.git cinebh
git clone https://github.com/edin-bajric/cinebh-ui.git cinebh-ui
```

<details>
<summary><b>docker-compose.yml</b> (click to expand)</summary>

```yaml
services:
  postgres:
    image: postgres:16.4
    environment:
      POSTGRES_DB: cinebh
      POSTGRES_USER: cinebh
      POSTGRES_PASSWORD: change-me
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  backend:
    build:
      context: ./cinebh
    environment:
      DB_URL: jdbc:postgresql://postgres:5432/cinebh
      DB_USERNAME: cinebh
      DB_PASSWORD: change-me
      JWT_SECRET:            # openssl rand -base64 32
      MG_DOMAIN:             # https://api.mailgun.net/v3/<your-domain>
      MG_FROM_EMAIL:
      MG_PASSWORD:
      STRIPE_API_KEY:        # sk_test_...
    depends_on:
      - postgres
    ports:
      - "8080:8080"

  frontend:
    build:
      context: ./cinebh-ui
    depends_on:
      - backend
    ports:
      - "80:80"

volumes:
  postgres_data:
```

</details>

```sh
docker compose up --build
```

The UI is at **http://localhost** and the API at **http://localhost:8080**.

### Run the API locally

Requires **JDK 17** and a PostgreSQL database. Create `src/main/resources/application.yml` (it is gitignored because it holds secrets):

<details>
<summary><b>application.yml</b> (click to expand)</summary>

```yaml
spring:
  datasource:
    url: ${DB_URL}                # jdbc:postgresql://localhost:5432/cinebh
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: none
      naming:
        # keep camelCase column names as written in the migrations
        physical-strategy: org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl

security:
  jwt:
    secret: ${JWT_SECRET}         # Base64, at least 256 bits

email:
  mailgun:
    username: api
    password: ${MG_PASSWORD}
    domain: ${MG_DOMAIN}          # https://api.mailgun.net/v3/<your-domain>
    from-email: ${MG_FROM_EMAIL}

STRIPE_API_KEY: ${STRIPE_API_KEY}

configuration:
  swagger:
    app: Cinebh API
    description: REST API for the Cinebh cinema application
    developer: Edin Bajrić
    email: contact@example.com
```

</details>

```sh
./mvnw spring-boot:run
```

Flyway creates the schema and loads the demo data on the first start.

> **Demo data:** the seeded showing dates are in early 2025. To see movies under *Currently Showing* and *Upcoming*, move the dates forward and restart the API:
>
> ```sql
> UPDATE movie SET startdate = CURRENT_DATE - 1, enddate = CURRENT_DATE + 30
> WHERE title IN ('Avatar: The Way of Water','Beetlejuice Beetlejuice','Joker: Folie à Deux','Napoleon','Venom: The Last Dance');
> UPDATE movie SET startdate = CURRENT_DATE + 7, enddate = CURRENT_DATE + 37
> WHERE title IN ('Terrifier 3','Gladiator II','Hellboy: The Crooked Man','Alien: Romulus','The Wild Robot');
> ```

## Testing

```sh
./mvnw test -Dtest='!CinebhApplicationTests'   # unit tests, no database needed
./mvnw test                                     # everything, needs DB + config
```

## Known limitations

- Seat availability is tracked per hall, not per showtime
- The ticket price comes from the client and is not recalculated on the server
- Booking and password-reset endpoints don't require authentication, and reset codes don't expire
- Revoked tokens are kept in memory and are lost on restart
- The Stripe return URL and currency are hardcoded

## Author

**Edin Bajrić**: [GitHub](https://github.com/edin-bajric)
