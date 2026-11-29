# Youssef Saleh

**ASP.NET Core Backend Developer**  
📍 Cairo, Egypt

I build backend services with C#, ASP.NET Core, Entity Framework Core, and PostgreSQL, and ship them with Docker and GitHub Actions.

✉️ [Email](mailto:youssefsaleh690@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/youssefmsaleh/)

## 🛠️ Stack

C# · ASP.NET Core · Entity Framework Core · PostgreSQL · REST APIs · Docker · Python · FastAPI

## 📌 Selected work

### 🧳 Memgeto

Graduation project. Social travel platform: a .NET 8 API with 75 REST endpoints, 2 SignalR hubs, and 4 background workers, plus a Python FastAPI recommendation service (TF-IDF, FAISS, and ALS collaborative filtering). Feed scoring p95 was 86 ms at 20 concurrent users. Real-time chat uses SignalR and Firebase Cloud Messaging. GitHub Actions deploys the API and both Python services with Docker Compose to a Linux VPS on DigitalOcean. A k6 run at 100 concurrent users held read-endpoint p95 at 130 ms against a 500 ms target, with a 0% HTTP failure rate.

### 🐳 [Homely](https://github.com/youssefsaleh61/homely)

Docker operations dashboard. A React and TypeScript UI shows one card per container, with start and stop actions and a live log view. The .NET API streams container logs and resource stats over two Server-Sent Events endpoints and computes CPU and memory from Docker CLI counters.

### ✏️ [Virtuoso](https://github.com/youssefsaleh61/virtuoso)

Android stylus bridge. A Kotlin and Jetpack Compose app streams pen and eraser input over UDP to a Rust server, which drives absolute mouse movement on a desktop, including click mapping and screen-bound coordinates.
