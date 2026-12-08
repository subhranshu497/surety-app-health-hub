# Surety App Health Hub

## Problem Statement

The organization maintains multiple applications across different environments and platforms. Currently, the QA team performs manual checkout workflows to verify that critical application features (authentication, transaction flows, etc.) are functioning as expected. This manual testing process is:

- **Time-consuming**: Each manual verification requires significant human effort
- **Error-prone**: Inconsistent testing procedures across different team members
- **Difficult to scale**: Adding new applications or test scenarios requires proportional increases in manual effort
- **Lacking documentation**: No automated records of test executions, failures, or screenshots for post-mortem analysis
- **Non-repeatable**: Hard to reproduce identical testing conditions across runs

## Proposed Solution

Implement an **automated health monitoring system** using a microservice architecture that enables continuous verification of application features through automated end-to-end checkout workflows. The solution comprises:

1. **React-based UI** - Intuitive dashboard for triggering health checks and viewing results
2. **Checkout Orchestrator Service** - Python backend that manages workflow orchestration and test execution coordination
3. **Checkout Monitor Service** - Python backend that executes automated checkout scenarios using Playwright in headless mode

This system enables automated, repeatable, and documented verification of application health across all services.

## High-Level Design Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│          React UI (Dashboard & Control Interface)               │
│  - Application selection                                         │
│  - Health check trigger                                          │
│  - Results visualization & history                               │
└──────────────────────┬──────────────────────────────────────────┘
                       │ HTTP/REST
┌──────────────────────▼──────────────────────────────────────────┐
│              API GATEWAY / LOAD BALANCER                        │
└──────────────────────┬──────────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
┌───────▼──────────────┐    ┌─────────▼─────────────────────┐
│  CHECKOUT            │    │  CHECKOUT                     │
│  ORCHESTRATOR        │    │  MONITOR                      │
│  SERVICE             │    │  SERVICE                      │
│                      │    │                               │
│ - Request handling   │    │ - Headless browser execution  │
│ - Workflow mgmt      │    │ - Playwright scripts          │
│ - Result aggregation │    │ - Screenshot capture          │
│ - Service discovery  │    │ - Log collection              │
└──────────────────────┘    └─────────▼─────────────────────┘
                                      │
                            ┌─────────┴──────────────┐
                            │                        │
                   ┌────────▼────────┐    ┌─────────▼──────────┐
                   │ TARGET APPS     │    │ STORAGE            │
                   │ (Headless mode) │    │ /results/          │
                   │                 │    │ date_appName/      │
                   │ - App1          │    │ - screenshots/     │
                   │ - App2          │    │ - logs/            │
                   │ - App N         │    │ - reports/         │
                   └─────────────────┘    └────────────────────┘
```

### Data Flow

1. **User Initiates Health Check**: User selects target applications via React UI and triggers a health check
2. **Request Routing**: UI sends request to Checkout Orchestrator Service
3. **Orchestration**: Orchestrator creates execution plan, delegates checkout scenarios to Monitor Service
4. **Execution**: Monitor Service spawns Playwright instances in headless mode for each application
5. **Verification**: Scripts perform login, navigation, and transaction workflows
6. **Capture & Storage**: Screenshots and execution logs are captured and organized by `{date}_{appName}` directory structure
7. **Results Aggregation**: Orchestrator aggregates results and returns status to UI
8. **Visualization**: UI displays health status, execution history, and allows detailed log/screenshot review

### Technology Stack

- **Frontend**: React.js
- **Backend Services**: Python (FastAPI/Flask)
- **Browser Automation**: Playwright
- **Communication**: REST APIs
- **Storage**: Local filesystem / Cloud storage

### Key Features

- Fully automated checkout verification without manual intervention
- Headless mode operation for scalability and CI/CD integration
- Comprehensive screenshot and log capture for debugging
- Organized result storage for audit trails and historical analysis
- Scalable architecture supporting multiple concurrent test executions