# Lootopia

**A treasure-hunt platform: create hunts on a map, join them from the web, and scan the world around you from a mobile app.**

Lootopia is a full stack project made of three apps that share one API:

| App | Folder | Stack |
| --- | --- | --- |
| REST API | [`server/`](server) | Java 21, Spring Boot, Spring Security, JPA, Liquibase, SQL Server |
| Web app | [`client/`](client) | Remix, React, TanStack Query, Tailwind CSS, shadcn/ui, Leaflet |
| Mobile app | [`mobile-cli/`](mobile-cli) | React Native, Expo Router, ViroReact (AR) |

Built by a team of two as a school project at Sup de Vinci (2025).

## Features

**Hunts**
- Create, edit and publish treasure hunts: name, description, start and end dates, location picked on a map (Leaflet)
- Public or private hunts, drafts, and a page per hunt
- Browse all hunts or the hunts created by a given player

**Accounts and security**
- Sign up with email verification, login, logout
- Two-factor authentication with a one-time code sent by email
- JWT authentication, sessions stored in the database
- Account page: update profile and password, deactivate or delete the account

**Back office**
- Admin dashboard to manage users, hunts and contact messages

**Mobile**
- Login, sign-up and 2FA screens, profile
- Augmented-reality scanner built with ViroReact (prototype)

## Architecture

```
          ┌──────────────┐        ┌──────────────┐
          │   Web app    │        │  Mobile app  │
          │ Remix (SSR)  │        │ Expo + Viro  │
          └──────┬───────┘        └──────┬───────┘
                 │      REST + JWT       │
                 └──────────┬────────────┘
                     ┌──────▼───────┐
                     │ Spring Boot  │──── SMTP (verification & 2FA emails)
                     │     API      │
                     └──────┬───────┘
                     ┌──────▼───────┐
                     │  SQL Server  │  schema managed by Liquibase
                     └──────────────┘
```

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- [Java JDK 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html) and [Maven](https://maven.apache.org/) 3.9 or later
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- [Xcode](https://developer.apple.com/xcode/), only to run the iOS app

```bash
git clone https://github.com/DjibrilNaji/lootopia.git
cd lootopia
```

### 1. Database

Start SQL Server with Docker:

```bash
cd server
docker compose up -d
```

> If the `lootopia` database does not exist yet, create it once with a SQL client (DBeaver, Azure Data Studio…). Liquibase creates the tables on the first API start.

### 2. API (Spring Boot)

The configuration is read from environment variables (see [`application-remote.yml`](server/src/main/resources/application-remote.yml)):

| Variable | Purpose |
| --- | --- |
| `DATASOURCE_URL` | JDBC URL of the SQL Server database |
| `SECURITY_NAME`, `SECURITY_PASSWORD` | Spring Security credentials |
| `CORS_ORIGINS`, `CORS_METHODS`, `CORS_HEADERS`, `CORS_CREDENTIALS` | CORS rules for the web app |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP account used for verification and 2FA emails |

The database credentials and the JWT secret also go in this file. Never commit real values.

Then start the API, from IntelliJ IDEA (import `server/` as a Maven project) or from the terminal:

```bash
cd server
./mvnw spring-boot:run
```

<details>
<summary>IntelliJ run configuration</summary>

![Maven clean install](img/clean-install.png)
![API run configuration](img/api-config.png)

</details>

The API runs on `http://localhost:8080/api`.

### 3. Web app

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:3000`. End-to-end tests run with Cypress (`npx cypress open`).

### 4. Mobile app (iOS)

The app uses Expo in native mode, so it runs on a real iPhone plugged in over USB (unlocked and trusted).

```bash
cd mobile-cli
npm install
cd ios && pod install && cd ..
npx expo run:ios --device
```

Point the app to your API in `mobile-cli/.env`, using your computer's local IP (phone and computer on the same Wi-Fi):

```bash
EXPO_PUBLIC_API_URL=http://192.168.1.xx:8080/api
```

## Team

- [Djibril Naji](https://github.com/DjibrilNaji)
- [Marvin Sabin](https://github.com/MarvinSABIN)
