🧩 Overview

Framework: Spring Boot 3.3.0
Architecture Style: Modular Monolith using Spring Modulith
Application Type: Library Management System
Goal: A scalable, modular backend application designed to manage users, books, and transactions efficiently.

This system follows the modular monolith approach, ensuring that each feature area (users, books, transactions, analytics) functions as an independent module while maintaining simple and fast intra-module communication.

🏗️ Architectural Design
🔹 Main Application

ModuLibApplication serves as the system’s entry point.

Configured with @Modulith to enforce modular boundaries.

Includes explicit declarations for shared modules and configurations.

🔸 Modules Overview
1. User Module

Handles authentication, authorization, and user management.

Responsibilities:

Manage user lifecycle (registration, login, profile)

Role-based access control (Admin, Librarian, Member)

JWT token generation and validation

Integration with Spring Security

Key Components:

AuthController, UserController

UserService, CustomUserDetailsService

JwtUtils, JwtAuthenticationFilter

2. Book Module

Focuses on catalog management and book inventory tracking.

Responsibilities:

Add, update, and categorize books

Maintain book availability

Provide search and filter endpoints

Key Components:

BookController, BookService, BookRepository

Event handling for BookAddedEvent

Integration with the shared module

3. Transaction Module

Manages the borrowing and returning of books.

Responsibilities:

Track lending and return operations

Compute due dates and handle overdue items

Coordinate with user and book modules

Key Components:

TransactionController, TransactionService

Event integration: BookBorrowedEvent, BookReturnedEvent

4. Analytics Module

Provides system-wide analytics and reporting.

Responsibilities:

Generate user and transaction statistics

Aggregate data from all modules

Deliver insights for library administration

Key Components:

AnalyticsController, AnalyticsService

Dashboard data models (AnalyticsDashboardDto)

Module API for analytics queries

5. Shared Module

Provides reusable contracts, DTOs, and event definitions.

Responsibilities:

Define domain events

Maintain cross-module communication models

Share constants and reusable entities

Key Components:

Event definitions (e.g., UserRegisteredEvent, BookBorrowedEvent)

Common data transfer objects

🔁 Communication Between Modules
1. Module API Interfaces

Each module exposes well-defined interfaces (UserModuleAPI, BookModuleAPI, etc.) for cross-module interaction.
This ensures strong type safety and encapsulation.

2. Event-Based Messaging

Uses Spring Modulith’s event framework

Publishes and listens to domain events asynchronously

Improves decoupling and scalability

🔒 Security Design
Authentication

JWT-based stateless authentication

BCrypt password hashing

Authorization

Role-based method-level access (@PreAuthorize)

Separate access paths for admins, librarians, and members

Filters & Config

Custom security filters for JWT

Stateless session policy

Configurable CORS for frontend integration

💾 Data Flow

Controllers receive API requests

Services perform validation and business logic

Repositories manage persistence

Events are published for cross-module updates

Data access is modularized — each feature operates within its boundary and interacts only through defined APIs or events.

🧱 Design Principles & Patterns
Pattern	Description
Modular Design	Each feature is isolated as a module
Repository Pattern	Abstracts persistence logic
Event-Driven Pattern	Enables asynchronous updates
DTO Pattern	Used for clean communication between layers
Dependency Inversion	Modules depend on abstractions, not implementations
⚙️ Tech Stack

Spring Boot 3.3.0

Spring Modulith

Spring Security

Spring Data JPA

Spring Web (REST APIs)

Jackson (JSON serialization)

H2 / PostgreSQL (configurable database)

🔗 Integration Capabilities
Internal

Module-to-module communication via APIs and events

External

Exposed REST APIs for frontend or external services

JWT-based authentication for secure external access

📊 Dependency Diagram
Analytics ← Transactions ← Books
    ↑           ↑          ↑
    └─── Users ←┘          │
         ↑                 │
         └─── Shared ←─────┘

🚀 Future Enhancements

Real-time dashboard with WebSocket integration

Microservice modularization (if scalability demands)

Audit logging and activity tracking

Integration with external book APIs (e.g., Google Books)

📜 License

This project was inspired by open-source architectures under educational fair use.
You are free to modify, distribute, and build upon this version following the applicable open-source license.

👨‍💻 Author

 Alan Raju