📘 Spring Boot Microservices – Quiz Application

A simple microservices-based Quiz Application built using Spring Boot, PostgreSQL, Eureka Service Registry, and an API Gateway.
This project demonstrates the basic microservices architecture with service discovery, inter-service communication, and database interaction.

🚀 Architecture Overview

This project consists of 4 microservices:

1️⃣ Question Service

Manages question data

CRUD operations for questions

Exposes REST APIs

Uses PostgreSQL as the database

2️⃣ Quiz Service

Creates quizzes using questions fetched from Question Service

Business logic for quiz generation and evaluation

Communicates with Question Service using RESTTemplate or WebClient

3️⃣ Service Registry (Eureka Server)

Registers all microservices

Enables service discovery

Helps services communicate without hard-coded URLs

4️⃣ API Gateway

Single entry point for all requests

Routes external traffic to internal microservices

Helps with load balancing & centralized configuration

🧰 Tech Stack
Component	Technology
Backend	Spring Boot
Database	PostgreSQL
Service Discovery	Eureka Server
API Gateway	Spring Cloud Gateway
Communication	REST
Build Tool	Maven
Language	Java 21
📊 Project Structure
springboot-microservices-quiz-app/
│
├── api-gateway/
│── quiz-service/
│── question-service/
│── service-registry/
└── README.md