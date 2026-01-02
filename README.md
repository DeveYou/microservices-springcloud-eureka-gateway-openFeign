# Microservices Project with Spring Cloud & Angular

This project demonstrates a Microservices architecture using Spring Boot, Spring Cloud (Eureka, Gateway, OpenFeign), and an Angular frontend.

## 🏗️ Architecture Overview

The system consists of the following components:

*   **Eureka Server**: A service registry where all microservices register themselves.
*   **Gateway Service**: An API Gateway that routes requests to the appropriate microservices and handles cross-cutting concerns (like CORS).
*   **Client Service**: A RESTful microservice for managing `Clients`.
*   **Voiture Service**: A RESTful microservice for managing `Voitures` (Cars). It communicates with the `Client Service` using **OpenFeign** to fetch owner details.
*   **Frontend**: An Angular web application for the user interface.

## 🛠️ Technologies Used

*   **Backend**: Java 17, Spring Boot 3.x
*   **Spring Cloud**: Eureka Server, Gateway, OpenFeign
*   **Database**: H2 In-Memory Database (for development/testing)
*   **Frontend**: Angular, TypeScript
*   **Build Tool**: Maven

## 📂 Project Structure

```text
microservices-springcloud-eureka-gateway-openFeign/
├── client-service/       # Microservice managing Clients
│   ├── src/main/java/ma/project/microservices/clientservice/
│   └── pom.xml
├── eureka-server/        # Service Registry (Eureka)
│   ├── src/main/java/ma/project/microservices/eurekaserver/
│   └── pom.xml
├── gateway-service/      # API Gateway (Routing & Filtering)
│   ├── src/main/java/ma/project/microservices/gatewayservice/
│   └── pom.xml
├── voiture-service/      # Microservice managing Cars (uses Feign Client)
│   ├── src/main/java/ma/project/microservices/voitureservice/
│   └── pom.xml
├── frontend/             # Angular Frontend Application
│   ├── src/
│   └── angular.json
└── README.md
```

## 🚀 How to Run

### 1. Start the Backend Services
Start the services in the following order:

1.  **Eureka Server** (`eureka-server`):
    *   Run `EurekaServerApplication.java`
    *   dashboard: [http://localhost:8761](http://localhost:8761)

2.  **Client Service** (`client-service`):
    *   Run `ClientServiceApplication.java`
    *   Database H2: Likely configured in `application.properties`

3.  **Voiture Service** (`voiture-service`):
    *   Run `VoitureServiceApplication.java`
    *   Note: Ensure `client-service` is running as this service fetches data from it.

4.  **Gateway Service** (`gateway-service`):
    *   Run `GatewayServiceApplication.java`
    *   Routes traffic to `client-service` and `voiture-service`.

### 2. Start the Frontend
Navigate to the `frontend` directory and install dependencies (if not already done):

```bash
cd frontend
npm install
ng serve
```

Access the UI at [http://localhost:4200](http://localhost:4200).

## 🔌 API Endpoints (Examples)

Through the Gateway:

*   **Clients**: `http://localhost:8888/SERVICE-CLIENT/clients`
*   **Voitures**: `http://localhost:8888/SERVICE-VOITURE/voitures`

*(Note: Port `8888` is the standard default for Spring Cloud Gateway, adjust if your configuration differs)*
