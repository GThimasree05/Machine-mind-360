# 🏭 Machine360
### MachineMind 360 — Explainable AI Factory Health and Maintenance Intelligence

**From Machine Data to Smarter Maintenance Decisions.**

## 📌 Overview

Machine360 is an AI-powered industrial predictive maintenance platform designed to transform raw factory sensor data into intelligent maintenance decisions.

The platform uses Machine Learning to predict potential machine failures, identify their probable causes, visualize machine health through interactive digital twins, and streamline maintenance operations.

Built using the UCI AI4I 2020 Predictive Maintenance Dataset, the system provides explainable failure predictions, real-time machine health monitoring, fault diagnosis, and maintenance planning capabilities.

The primary objective is to minimize unexpected machine breakdowns, reduce maintenance costs, improve operational efficiency, and support smarter industrial decision-making.

## ✨ Key Features

### 1. Factory Health Dashboard
- Centralized factory monitoring dashboard.
- Machine health indicators and KPI cards.
- Active failure alerts.
- Fault distribution visualizations.
- Recent machine telemetry monitoring.

### 2. Machine Asset Registry
- Complete machine and equipment management.
- Add, update, and delete machine records.
- Machine criticality ratings.
- QR-based inspection codes.
- Department-wise machine filtering.

### 3. AI-Powered Predictive Maintenance
- Predicts potential machine failures using Machine Learning.
- Analyzes machine operating conditions.
- Evaluates:
  - Machine Type (L, M, H).
  - Air Temperature.
  - Process Temperature.
  - Rotational Speed.
  - Torque.
  - Tool Wear.
- Generates failure probabilities and predictions.

### 4. Explainable Fault Diagnosis
Identifies and analyzes five major industrial failure categories:

- TWF – Tool Wear Failure.
- HDF – Heat Dissipation Failure.
- PWF – Power Failure.
- OSF – Overstrain Failure.
- RNF – Random Failure.

Provides physics-informed root-cause explanations and maintenance checklists.

### 5. Interactive 2D Digital Twin
- Interactive visualization of machine components.
- Motor drive representation.
- Rotating spindle and bearings.
- Tool insert wear visualization.
- Thermal coolant jacket representation.

### 6. What-If Scenario Simulator
- Adjust machine operating parameters using interactive sliders.
- Simulate different operating conditions.
- Compare baseline and simulated failure probabilities.
- Understand how parameter changes affect machine health.

### 7. CSV Telemetry Batch Analysis
- Upload machine sensor datasets in CSV format.
- Perform batch failure predictions.
- Download prediction results.
- Export analyzed data for further inspection.

### 8. Maintenance Work Order Management
- Create and manage maintenance tickets.
- Assign technicians to maintenance tasks.
- Track work order progress.
- Maintain technician activity logs.

Work order lifecycle:

`Open → Assigned → In Progress → Completed → Closed`

### 9. Maintenance Cost Simulator
- Compare preventive and corrective maintenance costs.
- Estimate potential financial losses from unexpected breakdowns.
- Support cost-effective maintenance planning.

### 10. AI Maintenance Copilot
- Assists with machine troubleshooting.
- Interprets sensor readings.
- Provides physics-guided recommendations.
- Generates technician maintenance checklists.

### 11. ML Analytics and Performance
- Model evaluation metrics.
- Confusion matrix visualization.
- Feature importance analysis.
- Predictive model performance monitoring.

### 12. Factory Audit Reports
- Generate executive and technical audit reports.
- Printable PDF reports.
- Maintenance verification sign-offs.
- CSV report exports.

## 🤖 Machine Learning Model

The platform uses the **UCI AI4I 2020 Predictive Maintenance Dataset**, containing 10,000 industrial operating observations.

A Random Forest classification pipeline is trained to predict machine failures.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 98.20% |
| Precision | 78.57% |
| Recall | 64.71% |
| F1 Score | 0.7097 |
| ROC-AUC | 0.9620 |
| PR-AUC | 0.7198 |
| 5-Fold CV ROC-AUC | 0.9706 ± 0.0104 |

### Confusion Matrix

| Classification | Count |
|---|---:|
| True Negative | 1920 |
| False Positive | 12 |
| False Negative | 24 |
| True Positive | 44 |

The model is evaluated on a held-out test dataset using an 80:20 stratified train-test split.

## ⚙️ Physics-Based Calculations

The platform incorporates engineering principles to support machine diagnostics.

**Mechanical Spindle Power**

\[
P=\frac{T\times 2\pi\times RPM}{60}
\]

Where:
- P = Mechanical power (Watts).
- T = Torque (Nm).
- RPM = Rotational speed.

**Temperature Difference**

\[
\Delta T=T_{process}-T_{air}
\]

These calculations help interpret machine operating conditions and support explainable failure analysis.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| React | Frontend interface |
| TypeScript | Type-safe frontend development |
| Vite | Frontend build tooling |
| Python 3.12+ | Backend and ML development |
| FastAPI | REST API development |
| Scikit-learn | Machine Learning |
| Random Forest | Failure prediction |
| SQLAlchemy | Database ORM |
| PostgreSQL | Database management |
| Pydantic | Data validation |
| Three.js / visualization tools | Interactive visualization where applicable |
| Docker Compose | Container orchestration |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
Machine360/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── db/
│   │   ├── ml/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── main.py
│   ├── alembic/
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── tests/
│   │   ├── types/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.ts
│
├── ml/
│   ├── data/
│   ├── scripts/
│   ├── artifacts/
│   └── reports/
│
├── docs/
├── scripts/
├── docker-compose.yml
├── render.yaml
├── .env.example
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.12 or above.
- Node.js 18 or above.
- npm 9 or above.
- Git.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/JanitaHaasiniGelivi/Machine360.git
```

**2. Navigate to the project directory**

```bash
cd Machine360
```

**3. Set up the environment**

For Windows PowerShell:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
.\scripts\setup_windows.ps1
```

For macOS/Linux:

```bash
./scripts/setup_mac.sh
```

**4. Run the application**

For Windows:

```powershell
.\scripts\run_windows.ps1
```

For macOS/Linux:

```bash
./scripts/run_mac.sh
```

### Access the Application

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://127.0.0.1:8000 |
| Swagger API Documentation | http://127.0.0.1:8000/docs |

## 🧪 Testing

The project includes automated testing for backend and frontend components.

Testing covers:

- Backend API functionality.
- Authentication and authorization.
- Machine CRUD operations.
- Machine failure predictions.
- Input validation.
- Maintenance ticket management.
- Cost simulation.
- Frontend unit tests.
- Production build verification.

Run the test suite:

```bash
./scripts/test_all.sh
```

For Windows, use:

```powershell
.\scripts\test_all.ps1
```

## 🌍 Live Demo

Explore the deployed application:

**[Machine360 – Live Application](https://machine360.vercel.app/)**

## 🎯 Project Objectives

- Predict machine failures before they occur.
- Reduce unexpected industrial downtime.
- Improve factory equipment reliability.
- Provide explainable AI-based fault diagnosis.
- Optimize preventive maintenance schedules.
- Reduce operational and maintenance expenses.
- Enable data-driven industrial decisions.

## 🔮 Future Enhancements

- Integration with real-time IoT sensors.
- Live industrial equipment monitoring.
- Advanced deep learning failure prediction.
- More sophisticated digital twin environments.
- Predictive maintenance scheduling automation.
- Advanced AI-based technician assistance.
- Integration with industrial SCADA and PLC systems.

## 📜 License

This project is licensed under the MIT License.

---

**Machine360 — Turning Industrial Data into Intelligent Decisions.** 🏭🤖
