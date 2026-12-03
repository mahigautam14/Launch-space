# LaunchSpace

A serverless cloud deployment platform that deploys any public GitHub repository to a live URL in minutes — no configuration required.

Paste a GitHub repo URL → LaunchSpace spins up an EC2 instance, auto-detects your stack, builds a Docker container, and gives you a live URL with real-time logs.

---

## Live Demo

> Paste any public GitHub repo → get a live URL in ~3 minutes

**Supported stacks (auto-detected, no Dockerfile needed):**

| Stack | Detection | Port |
|---|---|---|
| React / Vite | `react` in package.json | 3000 |
| Node.js / Express | package.json | 3000 |
| Python / Flask | requirements.txt | 5000 |
| Python / FastAPI | requirements.txt | 8000 |
| Python / Django | requirements.txt | 8000 |
| Streamlit | requirements.txt | 8501 |
| Go | go.mod | 8080 |
| Java (Maven) | pom.xml | 8080 |
| Java (Gradle) | build.gradle | 8080 |
| Ruby / Rails | Gemfile | 3000 |
| Any repo with Dockerfile | Dockerfile | auto |
| docker-compose | docker-compose.yml | auto |

---

## Architecture

```
User pastes GitHub URL
        │
        ▼
  React + Vite (Frontend)
        │
        ▼
  AWS API Gateway
        │
        ▼
  AWS Lambda (Deploy_Hub)
  ├── Validates GitHub URL
  ├── Launches EC2 t3.micro
  ├── Injects UserData script
  └── Returns public IP
        │
        ▼
  EC2 Instance (Ubuntu)
  UserData script runs:
  ├── Installs Git + Docker
  ├── git clone <repo>
  ├── Detects stack (Node/Python/Go/Java/Ruby)
  ├── Auto-generates Dockerfile if missing
  ├── docker build -t app .
  ├── docker run -d -p 80:<PORT> app
  └── Writes status to /tmp/deploy_status
        │
        ▼
  AWS SSM (Real-time logs)
  ├── Lambda (get-logs) polls EC2 every 3s
  ├── SSM runs: cat /var/log/deploy.log
  └── Logs streamed to frontend
        │
        ▼
  Frontend polls → App live → Success screen
        │
        ▼
  EventBridge / shutdown
  └── EC2 auto-terminates after 1 hour
```

---

## Tech Stack

**Frontend**
- React + Vite
- Hosted locally / deployable to S3 + CloudFront

**Backend**
- AWS Lambda (Node.js 20.x) — deploy orchestration
- AWS Lambda (Node.js 20.x) — real-time log fetching
- AWS API Gateway (HTTP API)

**Infrastructure**
- EC2 t3.micro (Ubuntu 22.04) — per-deployment ephemeral instance
- Docker — containerization
- AWS SSM — remote command execution for log streaming
- IAM roles — least-privilege access
- Auto-terminate via `shutdown -h now` + `InstanceInitiatedShutdownBehavior: terminate`

---

## How It Works

1. User pastes a public GitHub repo URL on the frontend
2. Frontend sends `POST /deploy` to API Gateway
3. Lambda launches an EC2 instance with a UserData bash script
4. UserData script:
   - Waits for network + apt lock
   - Clones the repo
   - Detects stack from file signatures (`package.json`, `requirements.txt`, `go.mod`, etc.)
   - Auto-generates a Dockerfile if none exists
   - Builds and runs the Docker container
   - Writes deploy status to `/tmp/deploy_status`
5. Lambda returns EC2 public IP to frontend
6. Frontend polls `POST /logs` every 3 seconds
7. `get-logs` Lambda uses SSM to run `cat /var/log/deploy.log` on EC2
8. Real-time logs stream to the frontend terminal UI
9. On `DEPLOY_SUCCESS` → frontend shows live URL
10. EC2 auto-terminates after 1 hour (no manual cleanup needed)

---

## Project Structure

```
LaunchSpace/
├── UI/                          ← React + Vite frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── Home.jsx         ← URL input screen
│   │   │   ├── Deploying.jsx    ← Real-time logs + step progress
│   │   │   ├── Success.jsx      ← Live URL + 1hr countdown
│   │   │   └── Error.jsx        ← Error state + retry
│   │   ├── App.jsx              ← Screen routing
│   │   └── index.css            ← All styles
│   └── .env                     ← API URLs (not committed)
│
└── lambda-ec2/
    └── index.mjs                ← Deploy Lambda (EC2 launch + UserData)
```

---

## Environment Variables

Create `UI/.env`:

```
VITE_API_URL=https://<your-api-id>.execute-api.eu-north-1.amazonaws.com/dev/deploy
VITE_LOGS_URL=https://<your-api-id>.execute-api.eu-north-1.amazonaws.com/dev/logs
```

---

## Running Locally

```bash
cd UI
npm install
npm run dev
```

Open `http://localhost:5173`

---

## AWS Setup Required

| Resource | Purpose |
|---|---|
| Lambda — `Deploy_Hub` | Launches EC2, returns IP |
| Lambda — `get-logs` | SSM log fetching |
| API Gateway | `POST /deploy`, `POST /logs` |
| EC2 Security Group | Port 80 open to 0.0.0.0/0 |
| IAM Role — `lambda_execution_role` | EC2, SSM, IAM PassRole permissions |
| IAM Role — `ec2-self-terminate-role` | EC2 self-terminate via shutdown |

---

## Key Design Decisions

**Why EC2 instead of Lambda/Fargate?**
EC2 gives full control over the build environment — Docker-in-Docker issues are avoided, and any stack can be built without Lambda's 15-min timeout or container size limits.

**Why SSM for logs instead of CloudWatch?**
SSM requires zero additional agent setup on Ubuntu AMIs and gives direct command execution — simpler than streaming CloudWatch log groups and faster to implement.

**Why auto-generated Dockerfiles?**
Most tutorial/portfolio repos don't include Dockerfiles. Auto-detection makes LaunchSpace useful for real repos without any configuration from the user.

**Why 1-hour auto-termination?**
Keeps AWS costs near zero — each deployment costs ~$0.01 on t3.micro. No orphaned instances, no surprise bills.

---
