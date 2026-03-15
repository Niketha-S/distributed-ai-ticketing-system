# 🧠 AI-First Customer Support Ticketing System

An intelligent, microservices-based customer support platform that uses TF-IDF similarity matching to automatically resolve tickets. When a customer submits an issue, the AI service searches its memory of previously resolved tickets and — if it finds a confident match — resolves the ticket instantly without human intervention. Over time, the system learns from every human resolution, growing smarter with each interaction.

> Built for the **Nokia Hackathon**

---

## ✨ Key Features

- **AI Auto-Resolution** - Incoming tickets are matched against a memory bank of past resolutions using TF-IDF + cosine similarity. High-confidence matches are resolved automatically.
- **Continuous Learning** - Every time a human agent resolves a ticket, the resolution is fed back into the AI memory, improving future predictions.
- **Role-Based Access** - Login as `ADMIN` (full dashboard, resolve/manage tickets) or `USER` (submit tickets, view status).
- **Real-Time Health Monitoring** - Spring Boot Admin dashboard tracks the health of all microservices with Actuator endpoints.
- **Analytics Dashboard** - Visual charts (Chart.js / Recharts) showing ticket categories, resolution rates, and confidence distributions.
- **Dockerized Services** - Each microservice has its own Dockerfile for containerized deployment.

---

## 🏗️ Architecture

The system is composed of four independently deployable microservices:

| Service | Tech | Port | Role |
|---|---|---|---|
| **Frontend** | React 18, Tailwind CSS, Chart.js | `3000` | User & Admin interface |
| **Backend (Ticket Service)** | Spring Boot 3.5, Java 17 | `8080` | Ticket CRUD, orchestrates AI calls |
| **AI Service** | FastAPI, scikit-learn, Pandas | `8000` | TF-IDF memory, similarity search, learning |
| **Auth Service** | Spring Boot 3.5, Java 17 | `8082` | Authentication & role assignment |
| **Admin Dashboard** | Spring Boot Admin | `9090` | Service health monitoring |

**How it works:**

```
User submits ticket → Backend creates ticket → Backend queries AI Service
                                                        ↓
                                              AI searches memory (TF-IDF)
                                                        ↓
                                          High confidence? → Auto-resolve ✅
                                          Low confidence?  → Pending for human 🧑‍💼
                                                        ↓
                                      Human resolves → AI learns the resolution 🔄
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 17+** and **Maven 3.8+**
- **Node.js 18+** and **npm**
- **Python 3.10+** and **pip**
- Docker *(optional, for containerized runs)*

### 1. Clone the Repository

```bash
git clone https://github.com/Aravinth1525/AI-Ticket-Hackathon.git
cd AI-Ticket-Hackathon
```

### 2. Start the AI Service

```bash
cd ai-service/.venv
pip install -r ../requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

### 3. Start the Backend (Ticket Service)

```bash
cd backend
./mvnw spring-boot:run
```

### 4. Start the Auth Service

```bash
cd auth-service
./mvnw spring-boot:run
```

### 5. Start the Admin Dashboard

```bash
cd admin-dashboard
./mvnw spring-boot:run
```

### 6. Start the Frontend

```bash
cd frontend
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 🐳 Docker (per service)

Each service includes a `Dockerfile`. For example:

```bash
cd backend
docker build -t ticket-backend .
docker run -p 8080:8080 ticket-backend
```

---

## 🔑 Default Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| User | `user` | `user123` |

---

## 📡 API Reference

### Ticket Service (`localhost:8080`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/tickets` | Create a new ticket (triggers AI auto-resolve) |
| `GET` | `/tickets` | List all tickets |
| `POST` | `/tickets/{id}/resolve` | Resolve a ticket (bot or human) |
| `POST` | `/tickets/{id}/status` | Update ticket status |
| `DELETE` | `/tickets/{id}` | Delete a ticket |

### AI Service (`localhost:8000`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/ai/query` | Query memory for similar issues (returns best match + confidence) |
| `POST` | `/ai/add` | Add a new resolution to memory |
| `GET` | `/tickets` | List tickets from AI service data |
| `POST` | `/tickets/{id}/remarks` | Update ticket remarks |
| `GET` | `/health` | Health check |

### Auth Service (`localhost:8082`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/login` | Authenticate and receive role |
| `GET` | `/auth/health-check` | Health check |

---

## 📁 Project Structure

```
AI-Ticket-Hackathon/
├── frontend/              # React 18 + Tailwind CSS
│   ├── src/
│   │   ├── components/
│   │   │   ├── Login.js           # Role-based login
│   │   │   ├── CreateTicket.js    # Ticket submission form
│   │   │   ├── TicketTable.js     # Ticket list with actions
│   │   │   ├── AnalyticsChart.js  # Visual analytics
│   │   │   └── HealthPanel.js     # Service health indicators
│   │   ├── api.js                 # Axios API client
│   │   └── App.js                 # Root with role routing
│   └── Dockerfile
├── backend/               # Spring Boot — Ticket CRUD + AI orchestration
│   ├── src/main/java/.../
│   │   ├── model/
│   │   │   ├── Ticket.java
│   │   │   ├── TicketController.java
│   │   │   └── CsvTicketRepo.java # CSV-based persistence
│   │   └── config/                # CORS & OpenAPI config
│   └── Dockerfile
├── ai-service/            # FastAPI — TF-IDF memory engine
│   ├── .venv/
│   │   ├── main.py                # Query, add, auto-resolve endpoints
│   │   └── Dockerfile
│   ├── data/
│   │   ├── memory.csv             # Learned resolutions
│   │   └── tickets.csv
│   └── requirements.txt
├── auth-service/          # Spring Boot — Authentication
│   └── src/main/java/.../
│       └── controller/AuthController.java
├── admin-dashboard/       # Spring Boot Admin — Health monitoring
├── data/                  # Shared CSV data store
│   ├── memory.csv
│   └── tickets.csv
└── README.md
```

---

## 🤖 How the AI Works

1. **Memory Bank** — Past resolutions are stored in `memory.csv` as `(issue_text, auto_reply)` pairs.
2. **TF-IDF Vectorization** — All stored issues are vectorized using TF-IDF with bigrams (`ngram_range=(1,2)`).
3. **Cosine Similarity** — When a new ticket arrives, its text is compared against the memory. The top-k most similar issues are returned.
4. **Confidence Scoring** — Raw similarity scores are mapped to confidence ranges (50–99%) and used to determine resolution status.
5. **Learning Loop** — Human resolutions are pushed to `/ai/add`, which appends to memory and rebuilds the TF-IDF index in real time.

---

## 🛠️ Tech Stack

**Frontend:** React 18, Tailwind CSS, Chart.js, Recharts, Axios, SheetJS (xlsx export)

**Backend:** Java 17, Spring Boot 3.5, Spring Boot Admin, Spring Actuator, OpenAPI/Swagger

**AI Engine:** Python 3.10, FastAPI, scikit-learn (TF-IDF), Pandas

**Infrastructure:** Docker, Maven, npm

---

## 📄 License

This project was built as a hackathon submission. Feel free to fork and extend it.