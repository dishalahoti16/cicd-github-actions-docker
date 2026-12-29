# CI/CD Pipeline with GitHub Actions & Docker (Local Deployment)

An automated, end-to-end DevOps CI/CD pipeline that builds, containerizes, and publishes a Node.js web application with a modern dark-themed UI using GitHub Actions and Docker. It runs seamlessly on a local machine using Docker Desktop and Docker Compose—no cloud VM required.

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    A[Developer\nWindows / PowerShell] -->|git push| B[GitHub Repository\ncicd-github-actions-docker]
    B -->|Triggers| C[GitHub Actions\nCI/CD Workflow]
    C -->|Build & Push Image| D[Docker Hub\nContainer Registry]
    A -->|docker compose up --build| E[Local Machine\nDocker Desktop & Compose]
    E -->|Port 3000| F[Web Browser\nhttp://localhost:3000]
```

## 🔄 CI/CD Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer (Local)
    participant GH as GitHub (main)
    participant GA as GitHub Actions
    participant DH as Docker Hub
    participant Docker as Local Docker Desktop

    Dev->>GH: Push code changes
    GH->>GA: Trigger build-and-push workflow
    GA->>GA: Checkout code & build Docker image
    GA->>DH: Authenticate & push image
    Dev->>Docker: docker compose up -d --build
    Docker-->>Dev: App live on http://localhost:3000
```

---

## 🛠️ Tech Stack & Tools

- **Application:** Node.js (HTTP Server with modern dark-themed card UI)
- **CI/CD Automation:** GitHub Actions (`.github/workflows/`)
- **Containerization:** Docker & `Dockerfile`
- **Orchestration:** Docker Compose (`docker-compose.yml`)
- **Container Registry:** Docker Hub
- **Local Environment:** Windows, PowerShell & Docker Desktop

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
├── index.js                     # Node.js app & dark-themed UI
├── package.json                 # Node.js dependencies and scripts
└── README.md                    # Project documentation
```

---

## ⚙️ Configuration Files

### `Dockerfile`
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### `docker-compose.yml`
```yaml
services:
  nodejs-app:
    build: .
    container_name: nodejs-demo-container
    ports:
      - "3000:3000"
    restart: unless-stopped
```

---

## 🚀 How to Run Locally (No Cloud Needed)

### 1. Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- Git installed

### 2. Clone the Repository
```powershell
git clone [https://github.com/dishalahoti16/cicd-github-actions-docker.git](https://github.com/dishalahoti16/cicd-github-actions-docker.git)
cd cicd-github-actions-docker
```

### 3. Configure GitHub Secrets (for CI/CD)
In your GitHub repository, go to **Settings → Secrets and variables → Actions** and add:
- `DOCKER_USERNAME` → `<your-dockerhub-username>`
- `DOCKER_PASSWORD` → `<your-dockerhub-access-token>`

### 4. Build & Start the Application Locally
Build the Docker image from the local codebase and start the container:
```powershell
docker compose up -d --build
```

### 5. Verify Deployment
Check that the container is running:
```powershell
docker ps
```
Open your browser and visit:
```text
http://localhost:3000
```

---

## 📸 Screenshots

- **Live Application (`http://localhost:3000`):** *<img width="1917" height="872" alt="1-live-app png" src="https://github.com/user-attachments/assets/c04e6355-cd43-4030-bae5-d0cc4f181d0c" />
*
- **GitHub Actions Workflow Run:** *<img width="1187" height="377" alt="github-actions png" src="https://github.com/user-attachments/assets/cab4572f-724d-4a32-bc7f-be7feb1d071e" />
*
*

---

## 📝 Key Learning Outcomes

- Built an automated Docker build-and-push CI/CD pipeline using GitHub Actions.
- Configured reproducible, one-command local deployments using Docker Compose and Docker Desktop.
- Implemented secure credential management using GitHub Repository Secrets.
- Verified container networking and port mapping (`3000:3000`) locally without cloud infrastructure costs.
