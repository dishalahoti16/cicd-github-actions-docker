# CI/CD Pipeline with GitHub Actions & Docker

An automated, end-to-end DevOps CI/CD pipeline that builds, tests, containerizes, and publishes a Node.js web application to Docker Hub on every push to `main`, with one-command local deployment using Docker Compose—no cloud dependency required.

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    A[Developer\nLocal / EC2] -->|git push| B[GitHub Repository\ncicd-github-actions-docker]
    B -->|Triggers| C[GitHub Actions\nCI/CD Workflow]
    C -->|Build & Push Image| D[Docker Hub\ndishalahoti/nodejs-demo-app:latest]
    D -->|docker compose pull & up -d| E[Local Host / Ubuntu VM\nDocker Compose]
    E -->|Port 3000| F[User Browser\nLive Node.js App]
```

## 🔄 CI/CD Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub (main)
    participant GA as GitHub Actions
    participant DH as Docker Hub
    participant Host as Local VM / Docker Host

    Dev->>GH: Push code changes
    GH->>GA: Trigger build-and-push workflow
    GA->>GA: Checkout code & run build
    GA->>DH: Authenticate & push :latest image
    Host->>DH: docker compose pull
    Host->>Host: docker compose up -d (Port 3000)
```

---

## 🛠️ Tech Stack & Tools

- **Application:** Node.js (HTTP Server with modern responsive dark-themed UI)
- **CI/CD Automation:** GitHub Actions (`.github/workflows/`)
- **Containerization:** Docker & `Dockerfile`
- **Orchestration:** Docker Compose (`docker-compose.yml`)
- **Container Registry:** Docker Hub (`dishalahoti/nodejs-demo-app`)
- **Deployment Environment:** Ubuntu VM / Local Docker Host

---

## 📂 Project Structure

```text
cicd-github-actions-docker/
├── .github/
│   └── workflows/
│       └── build-and-push.yml   # GitHub Actions CI/CD workflow
├── screenshots/                 # Project output screenshots
├── Dockerfile                   # Docker image build instructions
├── docker-compose.yml           # Local deployment configuration
├── index.js                     # Node.js app & UI
├── package.json                 # Node.js dependencies and scripts
└── README.md                    # Project documentation
```

---

## ⚙️ Configuration Files

### `docker-compose.yml`
```yaml
services:
  nodejs-app:
    image: dishalahoti/nodejs-demo-app:latest
    container_name: nodejs-demo-container
    ports:
      - "3000:3000"
    restart: unless-stopped
```

---

## 🚀 Setup & Deployment Steps

### 1. Clone the Repository
```bash
git clone [https://github.com/dishalahoti16/cicd-github-actions-docker.git](https://github.com/dishalahoti16/cicd-github-actions-docker.git)
cd cicd-github-actions-docker
```

### 2. Configure GitHub Secrets (for CI/CD)
Go to **Repository → Settings → Secrets and variables → Actions** and add:
- `DOCKER_USERNAME` → `dishalahoti`
- `DOCKER_PASSWORD` → `<your-dockerhub-access-token>`

### 3. Build & Run Locally with Docker Compose
```bash
docker build -t dishalahoti/nodejs-demo-app:latest .
docker compose up -d
```

### 4. Verify Deployment
```bash
docker ps
```
Open your browser and visit:
```text
http://localhost:3000
```
*(Or `http://<EC2-PUBLIC-IP>:3000` if running on an Ubuntu VM.)*

---

## 📸 Screenshots

*(Will be added after final verification)*

- Live Application (`http://<IP>:3000`)
- Running Container (`docker ps`)
- GitHub Actions Workflow Run
- Docker Hub Repository

---

## 📝 Key Outcomes

- Automated Docker image build and push pipeline using GitHub Actions.
- Reproducible, one-command local deployment using Docker Compose.
- Secure credential handling with GitHub Repository Secrets.
- Clean, responsive Node.js web UI running on port `3000`.
