# ⚡ VoltGo Location Platform

<div align="center">

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Singapore-FF9900?logo=amazonaws&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-PostGIS-336791?logo=postgresql&logoColor=white)

**EV rental platform by charging station – Web & Mobile**

</div>

---

## 📖 Overview

**VoltGo** is an electric vehicle (EV) rental platform integrated with charging station locations. Users can search for vehicles, make bookings, pay via MoMo, and manage trips through web or mobile apps. The system supports three roles: **Customer**, **Staff**, and **Admin**.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🗺️ **Geo search** | PostGIS + AWS Location Service – find nearby vehicles and charging stations |
| 🔐 **Authentication** | AWS Cognito, OAuth2, JWT – Google sign-in, registration, forgot password |
| 💳 **Payment** | MoMo integration – secure online payments |
| 📍 **Maps** | MapLibre GL – display stations, vehicles, routes |
| 🚗 **Vehicle & station management** | CRUD for EVs, charging stations, rental history |
| 📱 **Web & Mobile** | React Web + React Native (Expo) – unified experience |
| 🤖 **AI/ML** | Textract (OCR), Rekognition (face verification), Bedrock (chat) |
| 📊 **Dashboard** | Statistics, reports, booking management |

---

## 🛠️ Tech Stack

### Backend (BE)

| Component | Technology |
|-----------|------------|
| Framework | Spring Boot 3.4, Java 21 |
| Database | PostgreSQL + PostGIS (Hibernate Spatial) |
| Cache | Redis |
| Auth | AWS Cognito, OAuth2 Resource Server, JWT |
| Cloud | AWS S3, Location Service, STS |
| Payment | MoMo API |
| API Docs | SpringDoc OpenAPI (Swagger UI) |

### Frontend Web (FE/aws-project)

| Component | Technology |
|-----------|------------|
| Framework | React 18, Vite 7 |
| UI | Ant Design, Radix UI, TailwindCSS |
| Maps | MapLibre GL |
| State | TanStack Query |
| Animation | GSAP, Framer Motion |

### Frontend Mobile (FE/mobile)

| Component | Technology |
|-----------|------------|
| Framework | React Native, Expo 54 |
| Router | Expo Router (file-based) |
| Styling | NativeWind (Tailwind) |
| Camera/Scan | expo-camera, expo-barcode-scanner |

---

## 📁 Project Structure

```
voltgo-location-platform/
├── BE/                     # Backend Spring Boot
│   ├── src/main/java/      # Controllers, Services, Repositories
│   ├── docker-compose.yml  # PostgreSQL + Redis
│   └── Dockerfile
├── FE/
│   ├── aws-project/        # Web app (React + Vite)
│   │   └── client/         # Pages, Components, Services
│   └── mobile/             # Mobile app (React Native + Expo)
├── DOCKER_GUIDE.md         # Build & deploy Docker guide
├── voltgo-architecture.png # AWS architecture diagram
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 21**, **Maven 3.9+**
- **Node.js 18+**, **pnpm** (web) or **npm** (mobile)
- **PostgreSQL** with PostGIS extension
- **Redis**
- **AWS account** (Cognito, S3, Location Service)

### 1. Backend

```bash
cd BE

# Run PostgreSQL + Redis
docker-compose up -d

# Configure env vars (copy .vscode/launch.json.example → launch.json or use .env)
# Run application
./mvnw spring-boot:run
```

API runs at: **http://localhost:8080**  
Swagger UI: **http://localhost:8080/swagger-ui.html**

### 2. Frontend Web

```bash
cd FE/aws-project
pnpm install
pnpm dev
```

Web runs at: **http://localhost:5173**

### 3. Frontend Mobile

```bash
cd FE/mobile
npm install
npm start
```

---

## 🐳 Docker

See **[DOCKER_GUIDE.md](./DOCKER_GUIDE.md)** for detailed instructions – build images, push to AWS ECR, run in production.

```bash
# Backend
cd BE && docker build -t evrental-backend:latest .

# Frontend Web
cd FE/aws-project && docker build -t evrental-frontend:latest .
```

---

## ☁️ AWS Architecture

The system is deployed on AWS (Singapore) with:

| Component | AWS Service |
|-----------|-------------|
| CDN & Security | CloudFront, WAF, ACM |
| Auth | Cognito |
| API | API Gateway, Private Link |
| Compute | ECS Fargate, Lambda |
| Database | Aurora RDS, ElastiCache (Valkey) |
| Storage | S3 (web-static, uploads) |
| AI/ML | Textract, Rekognition, Bedrock |
| Location | AWS Location Service |

![VoltGo Architecture](./voltgo-architecture.png)

---

## ⚙️ Environment Variables (Backend)

| Variable | Description |
|----------|-------------|
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB_NAME` | PostgreSQL |
| `REDIS_HOST`, `REDIS_PORT` | Redis |
| `AWS_COGNITO_*` | Cognito User Pool |
| `AWS_ACCESS_KEY`, `AWS_SECRET_KEY` | AWS IAM |
| `AWS_S3_BUCKET_NAME` | S3 bucket |
| `MOMO_*` | MoMo payment config |

See sample file: `.vscode/launch.json.example`

---

## 📄 API Documentation

- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON**: `http://localhost:8080/v3/api-docs`

---

## 📜 License

This project is for educational and research purposes.

---

<div align="center">

**VoltGo** – EV rental, modern experience ⚡

</div>
