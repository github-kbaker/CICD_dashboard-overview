# DevOps Lab - CI/CD Pipeline Dashboard

A comprehensive Release Readiness Dashboard for monitoring CI/CD pipelines with GitHub Actions and Argo CD integration. Track builds, deployments, and correlate commit SHAs across environments in real-time.

![Dashboard Preview](https://img.shields.io/badge/Status-Live-brightgreen) ![Version](https://img.shields.io/badge/Version-1.0.0-blue) ![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 🚀 Overview

DevOps Lab provides a unified view of your CI/CD pipeline health, enabling teams to:

- **Monitor CI pipelines** - Track GitHub Actions workflow runs, success rates, and duration trends
- **Track CD deployments** - Monitor Argo CD application health and sync status across environments
- **Correlate commits** - Link commit SHAs to CI results and deployment status (the "killer feature")
- **Manage alerts** - Configure alerting rules for CI/CD events

---

## ✨ Features

### 📊 Release Readiness Dashboard (Overview)
- Key metrics at a glance: CI success rate, average duration, apps healthy, active alerts
- 7-day CI success rate trend chart
- Sync activity visualization
- Quick status cards for CI, CD, and SHA correlation

### 🔄 CI Health (GitHub Actions)
- Real-time workflow run monitoring
- Success rate trends (7-day and 30-day)
- Duration metrics (average, p50, p95)
- Top failing workflows identification
- Filter by repository and branch
- Direct links to GitHub Actions runs

### 🖥️ CD Health (Argo CD)
- Application health status monitoring
- Sync status tracking (Synced/OutOfSync)
- Environment filtering (dev/stage)
- Health distribution pie chart
- Sync activity history
- Deployed revision tracking

### 🔗 SHA Correlation
- **The Killer Feature**: Correlate commit SHAs across CI and CD
- For each deployment, see:
  - Deployed SHA
  - CI result for that exact SHA
  - Sync status
  - Health status
  - CI age (time since CI completed)
- Group view by application
- Filter by environment

### 🔔 Alerts Management
- Create custom alert rules for CI and CD events
- Toggle alerts on/off
- Track last triggered time
- Predefined recommended alert templates:
  - Main branch failing
  - CI success rate low
  - Duration regression
  - App health degraded
  - App out of sync
  - Sync failure

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │
│  │ Overview │ │ CI Health│ │ CD Health│ │   SHA    │ │ Alerts │ │
│  │   Page   │ │   Page   │ │   Page   │ │Correlation│ │  Page  │ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Backend (FastAPI)                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │   Auth   │ │    CI    │ │    CD    │ │  Alerts  │            │
│  │   APIs   │ │   APIs   │ │   APIs   │ │   APIs   │            │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘            │
│                              │                                   │
│              ┌───────────────┴───────────────┐                  │
│              │     Mock Data Generator       │                  │
│              │  (Simulated Prometheus-style) │                  │
│              └───────────────────────────────┘                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        MongoDB                                   │
│              (Users, Sessions, Alert Rules)                      │
└─────────────────────────────────────────────────────────────────┘
```

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Tailwind CSS, Recharts, Shadcn/UI |
| Backend | FastAPI, Python 3.11, Pydantic |
| Database | MongoDB with Motor (async driver) |
| Auth | JWT (JSON Web Tokens) |
| Styling | Dark Obsidian theme, Chivo/Manrope/JetBrains Mono fonts |

---

## 📦 Installation

### Prerequisites

- Python 3.11+
- Node.js 18+
- MongoDB 6.0+
- Yarn package manager

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
cp .env.example .env
# Edit .env with your configuration

# Start the server
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
yarn install

# Set environment variables
cp .env.example .env
# Edit .env with your backend URL

# Start development server
yarn start
```

---

## ⚙️ Configuration

### Backend Environment Variables

```env
# MongoDB Configuration
MONGO_URL=mongodb://localhost:27017
DB_NAME=cicd_dashboard

# JWT Configuration
JWT_SECRET=your-secret-key-here

# CORS Configuration
CORS_ORIGINS=*
```

### Frontend Environment Variables

```env
# Backend API URL
REACT_APP_BACKEND_URL=http://localhost:8001

# WebSocket Port (for development)
WDS_SOCKET_PORT=443
```

---

## 🔐 Authentication

### Demo Credentials

```
Username: devops_user
Password: p@ssw0rd
```

### API Authentication

All API endpoints (except `/api/auth/login` and `/api/auth/register`) require a valid JWT token.

```bash
# Login to get token
curl -X POST "http://localhost:8001/api/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "devops_user", "password": "p@ssw0rd"}'

# Use token in subsequent requests
curl -X GET "http://localhost:8001/api/ci/metrics" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

## 📚 API Reference

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Create new user account |
| POST | `/api/auth/login` | Login and get JWT token |
| GET | `/api/auth/me` | Get current user info |

### CI Health Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/ci/runs` | Get workflow runs (filterable by repo, branch) |
| GET | `/api/ci/metrics` | Get CI metrics summary |
| GET | `/api/ci/duration-trend` | Get duration trend data |
| GET | `/api/ci/success-rate-trend` | Get success rate trend |
| GET | `/api/ci/top-failures` | Get top failing workflows |

### CD Health Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/cd/apps` | Get Argo CD applications (filterable by env) |
| GET | `/api/cd/metrics` | Get CD metrics summary |
| GET | `/api/cd/sync-history` | Get sync history data |

### SHA Correlation Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/correlation/sha` | Get SHA correlation data |

### Alerts Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/alerts` | Get all alerts |
| POST | `/api/alerts` | Create new alert |
| PUT | `/api/alerts/{id}` | Update alert |
| DELETE | `/api/alerts/{id}` | Delete alert |
| PATCH | `/api/alerts/{id}/toggle` | Toggle alert enabled/disabled |

### Dashboard Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboard/summary` | Get combined dashboard summary |
| GET | `/api/repos` | Get list of repositories |
| GET | `/api/workflows` | Get list of workflows |

---

## 📖 User Guide

### 1. Login

1. Navigate to the dashboard URL
2. Enter your credentials (demo: `devops_user` / `p@ssw0rd`)
3. Click "Sign In"

### 2. Release Readiness Dashboard (Overview)

The main dashboard shows:
- **CI Success Rate**: 7-day success percentage
- **Avg Duration**: Average build time with p95
- **Apps Healthy**: Count of healthy vs total apps
- **Active Alerts**: Number of enabled alert rules

Use the quick links to navigate to detailed views.

### 3. CI Health Page

Monitor your GitHub Actions pipelines:

1. **View Metrics**: Check success rates and duration trends
2. **Filter Runs**: Use repo and branch dropdowns to filter
3. **Identify Issues**: Review top failing workflows
4. **Investigate**: Click external link icon to view run in GitHub

### 4. CD Health Page

Monitor your Argo CD deployments:

1. **Check Health**: View health distribution pie chart
2. **Filter by Env**: Switch between dev/stage tabs
3. **Review Apps**: Check sync and health status per app
4. **Track Revisions**: See deployed SHA for each app

### 5. SHA Correlation Page

The "killer feature" for release tracking:

1. **View Correlation Table**: See commit SHA → CI result → deployment status
2. **Filter by Environment**: Focus on dev or stage
3. **Identify Issues**: Rows highlight failures in red, out-of-sync in amber
4. **Group by App**: Use the card view to see all environments per app

### 6. Alerts Page

Manage your alerting rules:

1. **Create Alert**: Click "Create Alert" button
2. **Configure**:
   - Name: Descriptive alert name
   - Type: CI or CD
   - Condition: e.g., `branch=main AND conclusion=failure`
   - Threshold: e.g., `> 10 minutes`
3. **Toggle**: Enable/disable alerts with toggle button
4. **Edit/Delete**: Use action buttons in table row

---

## 🎨 Design System

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Background | `#09090B` | Main background (Obsidian) |
| Surface | `#18181B` | Cards, panels |
| Primary | `#6366F1` | Buttons, accents (Indigo) |
| Success | `#10B981` | Healthy, passed, synced |
| Warning | `#F59E0B` | Progressing, out of sync |
| Error | `#EF4444` | Failed, degraded |

### Typography

| Font | Usage |
|------|-------|
| Chivo | Headings, big metrics |
| Manrope | Body text, UI labels |
| JetBrains Mono | Data, SHAs, timestamps, code |

---

## 🔄 Data Mode

This dashboard currently runs in **Demo Mode** with simulated data:

- **GitHub Actions**: Mock workflow runs with realistic patterns
- **Argo CD**: Simulated app status for 5 services across dev/stage
- **Metrics**: Generated Prometheus-style metrics

### Simulated Repositories

- `payments-service`
- `auth-service`
- `api-gateway`
- `user-service`
- `notification-service`

### Simulated Environments

- `dev` - Development environment
- `stage` - Staging environment

---

## 🚧 Roadmap

### Phase 1 (Current) ✅
- [x] JWT Authentication
- [x] CI Health Dashboard
- [x] CD Health Dashboard
- [x] SHA Correlation
- [x] Alerts Management
- [x] Demo/Mock Data Mode

### Phase 2 (Planned)
- [ ] Real GitHub Actions API integration
- [ ] Real Argo CD API integration
- [ ] Prometheus metrics scraping
- [ ] WebSocket real-time updates

### Phase 3 (Future)
- [ ] Alert notifications (Slack, Email)
- [ ] Team-based access control
- [ ] Custom dashboard views
- [ ] SLA/SLO tracking
- [ ] Incident correlation

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Shadcn/UI](https://ui.shadcn.com/) - Beautiful UI components
- [Recharts](https://recharts.org/) - Charting library
- [Lucide React](https://lucide.dev/) - Icon library
- [FastAPI](https://fastapi.tiangolo.com/) - Modern Python web framework

---

<div align="center">
  <strong>Built with ❤️ by DevOps Lab</strong>
</div>
