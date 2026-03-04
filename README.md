# ⚡ VoltGo Location Platform

<div align="center">

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Singapore-FF9900?logo=amazonaws&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-PostGIS-336791?logo=postgresql&logoColor=white)

**Nền tảng thuê xe điện (EV) theo trạm sạc – Web & Mobile**

</div>

---

## 📖 Giới thiệu

**VoltGo** là hệ thống cho thuê xe điện tích hợp theo vị trí trạm sạc. Người dùng có thể tìm xe, đặt thuê, thanh toán qua MoMo và quản lý chuyến đi qua web hoặc ứng dụng di động. Hệ thống hỗ trợ 3 vai trò: **Khách hàng**, **Nhân viên** và **Admin**.

---

## ✨ Tính năng chính

| Tính năng | Mô tả |
|-----------|-------|
| 🗺️ **Tìm kiếm theo địa lý** | PostGIS + AWS Location Service – tìm xe và trạm sạc gần nhất |
| 🔐 **Xác thực** | AWS Cognito, OAuth2, JWT – đăng nhập Google, đăng ký, quên mật khẩu |
| 💳 **Thanh toán** | Tích hợp MoMo – thanh toán online an toàn |
| 📍 **Bản đồ** | MapLibre GL – hiển thị trạm sạc, xe, tuyến đường |
| 🚗 **Quản lý xe & trạm** | CRUD xe điện, trạm sạc, lịch sử thuê |
| 📱 **Web & Mobile** | React Web + React Native (Expo) – trải nghiệm đồng nhất |
| 🤖 **AI/ML** | Textract (OCR), Rekognition (nhận diện), Bedrock (chat) |
| 📊 **Dashboard** | Thống kê, báo cáo, quản lý đơn đặt |

---

## 🛠️ Công nghệ sử dụng

### Backend (BE)

| Thành phần | Công nghệ |
|------------|-----------|
| Framework | Spring Boot 3.4, Java 21 |
| Database | PostgreSQL + PostGIS (Hibernate Spatial) |
| Cache | Redis |
| Auth | AWS Cognito, OAuth2 Resource Server, JWT |
| Cloud | AWS S3, Location Service, STS |
| Payment | MoMo API |
| API Docs | SpringDoc OpenAPI (Swagger UI) |

### Frontend Web (FE/aws-project)

| Thành phần | Công nghệ |
|------------|-----------|
| Framework | React 18, Vite 7 |
| UI | Ant Design, Radix UI, TailwindCSS |
| Bản đồ | MapLibre GL |
| State | TanStack Query |
| Animation | GSAP, Framer Motion |

### Frontend Mobile (FE/mobile)

| Thành phần | Công nghệ |
|------------|-----------|
| Framework | React Native, Expo 54 |
| Router | Expo Router (file-based) |
| Styling | NativeWind (Tailwind) |
| Camera/Scan | expo-camera, expo-barcode-scanner |

---

## 📁 Cấu trúc dự án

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
├── DOCKER_GUIDE.md         # Hướng dẫn build & deploy Docker
├── voltgo-architecture.png # Sơ đồ kiến trúc AWS
└── README.md
```

---

## 🚀 Bắt đầu

### Yêu cầu

- **Java 21**, **Maven 3.9+**
- **Node.js 18+**, **pnpm** (cho web) hoặc **npm** (cho mobile)
- **PostgreSQL** với extension PostGIS
- **Redis**
- **Tài khoản AWS** (Cognito, S3, Location Service)

### 1. Backend

```bash
cd BE

# Chạy PostgreSQL + Redis
docker-compose up -d

# Cấu hình biến môi trường (copy .vscode/launch.json.example → launch.json hoặc dùng .env)
# Chạy ứng dụng
./mvnw spring-boot:run
```

API chạy tại: **http://localhost:8080**  
Swagger UI: **http://localhost:8080/swagger-ui.html**

### 2. Frontend Web

```bash
cd FE/aws-project
pnpm install
pnpm dev
```

Web chạy tại: **http://localhost:5173**

### 3. Frontend Mobile

```bash
cd FE/mobile
npm install
npm start
```

---

## 🐳 Docker

Xem hướng dẫn chi tiết tại **[DOCKER_GUIDE.md](./DOCKER_GUIDE.md)** – build image, push lên AWS ECR, chạy production.

```bash
# Backend
cd BE && docker build -t evrental-backend:latest .

# Frontend Web
cd FE/aws-project && docker build -t evrental-frontend:latest .
```

---

## ☁️ Kiến trúc AWS

Hệ thống triển khai trên AWS (Singapore) với các thành phần:

| Thành phần | Dịch vụ AWS |
|------------|-------------|
| CDN & Bảo mật | CloudFront, WAF, ACM |
| Auth | Cognito |
| API | API Gateway, Private Link |
| Compute | ECS Fargate, Lambda |
| Database | Aurora RDS, ElastiCache (Valkey) |
| Storage | S3 (web-static, uploads) |
| AI/ML | Textract, Rekognition, Bedrock |
| Location | AWS Location Service |

![VoltGo Architecture](./voltgo-architecture.png)

---

## ⚙️ Biến môi trường (Backend)

| Biến | Mô tả |
|------|-------|
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB_NAME` | PostgreSQL |
| `REDIS_HOST`, `REDIS_PORT` | Redis |
| `AWS_COGNITO_*` | Cognito User Pool |
| `AWS_ACCESS_KEY`, `AWS_SECRET_KEY` | AWS IAM |
| `AWS_S3_BUCKET_NAME` | S3 bucket |
| `MOMO_*` | MoMo payment config |

Xem thêm file mẫu: `.vscode/launch.json.example`

---

## 📄 API Documentation

- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON**: `http://localhost:8080/v3/api-docs`

---

## 📜 License

Dự án này phục vụ mục đích học tập và nghiên cứu.

---

<div align="center">

**VoltGo** – Thuê xe điện, trải nghiệm hiện đại ⚡

</div>
