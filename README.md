# LegacyLens - Cloud-Native Microservice

**LegacyLens** is a cloud-native RESTful API designed to demonstrate modernizing legacy .NET workflows into scalable, containerized microservices. 

It features a robust **.NET 8** backend running on **Linux (Ubuntu)** containers, securely connected to a live **Azure SQL Database**.

## 🚀 Key Features

* **Cloud-Native Architecture:** Fully containerized application using **Docker**, migrated from local Windows development to a production-ready Linux environment.
* **Cross-Platform Engineering:** Resolved complex globalization/ICU library dependencies to ensure seamless execution on **Ubuntu Jammy** (fixing the common "Exit 139" segmentation faults).
* **Zero-Trust Security:** Implemented **Environment Variable** injection for sensitive credentials (Connection Strings), ensuring no secrets are hardcoded in the image.
* **Hybrid Connectivity:** Established secure networking between a containerized environment and managed Cloud Database (Azure SQL).

## 🛠 Tech Stack

* **Framework:** .NET 8 (C#) Minimal APIs
* **Containerization:** Docker (Multi-stage build)
* **OS:** Linux (Ubuntu 22.04 Jammy Chiseled)
* **Database:** Azure SQL (via Entity Framework Core)
* **ORM:** Entity Framework Core with Dependency Injection

## 🏗 Architecture

The application follows a microservice pattern:
1.  **API Layer:** .NET 8 Web API handles HTTP requests.
2.  **Service Layer:** Dependency Injection manages database contexts (`AppDbContext`).
3.  **Data Layer:** Connects to Azure SQL using secure, encrypted TCP connections.

  -e "ConnectionStrings__DefaultConnection=Server=tcp:YOUR_SERVER.database.windows.net,1433;Initial Catalog=LegacyLensDB;User Id=YOUR_USER;Password=YOUR_PASSWORD;Encrypt=True;TrustServerCertificate=True;" \
  --name legacylens-live \
  legacylens-api
