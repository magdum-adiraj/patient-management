# 🏥 Patient Management System - Backend (Microservices Architecture)

A **Java Spring Boot–based microservice project** designed to explore and implement modern backend concepts such as **service communication, event streaming, API gateway and integration testing**.  
The system manages patient data, billing and analytics through independently deployable microservices communicating via **gRPC** and **Kafka Streams**.

---

## 🚀 Overview

The project focuses on:
- Understanding **Spring Boot microservice architecture** and inter-service communication.  
- Implementing **secure REST APIs** for patient CRUD operations.  
- Using **gRPC**, **Kafka Streams** and **API Gateway** for service orchestration.  
- Setting up **local AWS resource emulation** with **Localstack** for deployment simulation.

---

## 🧩 Microservices Overview

| Service | Description | Key Technologies |
|----------|--------------|------------------|
| **Patient Service** | Core CRUD operations for patient data. | Spring Boot, JPA, MySQL |
| **Billing Service** | Communicates with Patient Service via **gRPC** for billing requests. | gRPC, Spring Boot |
| **Analytics Service** | Processes data streams from Kafka to generate analytics. | Kafka Streams, Spring Boot |
| **Auth Service** | Provides APIs for authentication and authorization using **JWT tokens**. | Spring Security, JWT |
| **API Gateway** | Centralized entry point for all requests, handles JWT validation and routing. | Spring Boot |

---

## 🧠 Key Features

- **Microservice Architecture** with modular deployment and scalability.
- **REST APIs** for CRUD operations on patient records.
- **gRPC Integration** for low-latency communication between Patient and Billing services.
- **Kafka Streams** for real-time analytics processing.
- **JWT-based Authentication & Authorization** managed via Auth Service and API Gateway.
- **API Gateway Filtering** for centralized token validation and routing.
- **Integration Testing** to verify inter-service communication and system stability.
- **Localstack Integration** to simulate AWS services locally.

---

## 🧰 Tech Stack

| Category | Technology |
|-----------|-------------|
| **Core Framework** | Java Spring Boot |
| **Communication** | gRPC, REST APIs |
| **Event Streaming** | Apache Kafka, Kafka Streams |
| **Security** | Spring Security, JWT |
| **Database** | MySQL (via JPA/Hibernate) |
| **Testing** | JUnit, Spring Boot Test |
| **Cloud Simulation** | Localstack (AWS emulation) |
| **Build Tool** | Maven |
