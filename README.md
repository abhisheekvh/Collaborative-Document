Collaborative Document Editor: 
A real-time collaborative document editing platform built using Angular, ASP.NET Core .NET 8, SignalR, SQL Server, Redis and RabbitMQ.
The project follows Clean Architecture principles and is designed to support secure authentication, document management, real-time collaboration and scalable backend services.
Key Features
Authentication and Security
•	User registration and email verification.
•	JWT authentication using RSA (RS256).
•	Secure refresh-token storage using HttpOnly cookies.
•	Refresh-token rotation and reuse detection.
•	Angular session restoration and logout.
•	Redis-backed distributed IP login rate limiting.
Document Management
•	Document creation and retrieval.
•	Backend API using Clean Architecture and CQRS.
•	EF Core persistence with SQL Server.
•	Planned organization-based document isolation and access control.
Real-Time Collaboration
•	SignalR-based document communication.
•	Authenticated document hub connections.
•	Document group management.
•	Redis-based collaborator presence.
•	Multiple connections per user supported by connection-level tracking.
•	Atomic Redis Lua scripts for presence management.
Messaging and Background Processing
•	RabbitMQ event-driven registration workflow.
•	Outbox-based event publishing.
•	Background worker services.
•	Email processing with retry and dead-letter handling.
Architecture
The application consists of two backend solutions:
1.	AuthService — responsible for authentication, registration, JWT issuance, refresh tokens and email verification.
2.	CollaborativeDocs API — responsible for document operations and real-time collaboration through SignalR.
Redis supports distributed login rate limiting and collaborator presence. RabbitMQ handles asynchronous registration and email workflows.
<img width="2398" height="2836" alt="CollaborativeDoc-diagram" src="https://github.com/user-attachments/assets/3e90a4d0-eb03-4e45-84ae-ef40f12d29ea" />

<img width="3554" height="2098" alt="Operational Transformation (OT)-Diagram" src="https://github.com/user-attachments/assets/ca61cbf6-429c-420f-baad-0715d1c814ca" />

<img width="2394" height="1336" alt="AI-diagram" src="https://github.com/user-attachments/assets/0ca2d065-ba92-4418-8298-6f065cc01167" />

Planned Features
Operational Transformation
Implement server-authoritative Operational Transformation to resolve concurrent document edits, maintain document consistency and support multiple simultaneous editors.
AI-Powered Document Assistance
Integrate Retrieval-Augmented Generation (RAG), semantic search and LLM-based document assistance to support document Q&A, summarization and context-aware writing assistance.
Further Improvements
•	Organization and membership management.
•	Document-level role-based access control.
•	SignalR Redis backplane for multi-instance deployments.
•	Reconnection and document session recovery.
•	Improved observability, logging and performance testing.
Technology Stack
•	Angular and TypeScript
•	ASP.NET Core Web API (.NET 8)
•	Clean Architecture and CQRS
•	MediatR
•	Entity Framework Core
•	Microsoft SQL Server
•	SignalR
•	Redis and StackExchange.Redis
•	RabbitMQ
•	Docker and Docker Compose
•	JWT / RS256
Project Status
This is an actively developed project. Authentication, refresh-token security, email verification, core document API functionality and backend collaboration infrastructure have been implemented. Angular presence integration, organization-level access control, Operational Transformation and AI capabilities are planned or in progress.




