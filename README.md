  # Trustworthy Model Registry 

   A comprehensive model registry system for managing, evaluating, and distributing ML/AI models with security-focused access controls and quality metrics.

   ## Project Overview

   This project implements a Trustworthy Model Registry. It provides:

   - **Model Ingestion**: Automated ingestion from HuggingFace and GitHub
   - **Quality Metrics**: 11 automated metrics for model evaluation
   - **Security Track**: Token-based authentication, sensitive model protection
   - **Browser Interface**: React-based frontend for model management
   - **RESTful API**: OpenAPI-compliant endpoints for programmatic access

   ## Table of Contents

   - [Architecture](#architecture)
   - [Quick Start](#quick-start)
   - [Configuration](#configuration)
   - [API Endpoints](#api-endpoints)
   - [Security Features](#security-features)
   - [LLM Integration](#llm-integration)
   - [Testing](#testing)
   - [Deployment](#deployment)
   - [Project Structure](#project-structure)

   ## Architecture

   ```
   +------------------+     +------------------+     +------------------+
   |   React Frontend |---->|   FastAPI Backend|---->|   PostgreSQL DB  |
   |   (Vite + TS)    |     |   (Python 3.11)  |     |                  |
   +------------------+     +------------------+     +------------------+
                                     |
                                     v
                            +------------------+
                            |   AWS S3 Storage |
                            |   (Model Files)  |
                            +------------------+
   ```

   ### Tech Stack

   **Backend:**
   - FastAPI (REST API framework)
   - SQLAlchemy 2.0+ (ORM)
   - PostgreSQL 15 (Database)
   - bcrypt (Password hashing)
   - boto3 (AWS S3 integration)

   **Frontend:**
   - React 19 with TypeScript
   - Vite (Build tool)
   - Axios (HTTP client)
   - Recharts (Data visualization)

   **Infrastructure:**
   - Docker & Docker Compose (Local development)
   - AWS ECS Fargate (Production deployment)
   - AWS RDS PostgreSQL (Production database)
   - AWS S3 (Model storage)
   - AWS ALB (Load balancing)

   ## Quick Start

   ### Prerequisites

   - Python 3.11+
   - Node.js 20+
   - Docker & Docker Compose
   - AWS CLI (for deployment)

   ### Local Development

   Clone and setup:

   ```bash
   git clone https://github.com/mauricio-slzr/Model-Registry.git
   cd Model-Registry

   # Create virtual environment
   python -m venv .venv
   source .venv/bin/activate  # Linux/Mac
   # or .venv\Scripts\activate on Windows

   # Install dependencies
   pip install -r requirements.txt
   ```

   Start with Docker Compose:

   ```bash
   docker-compose up -d
   ```

   This starts:
   - PostgreSQL database (port 5432)
   - MinIO S3-compatible storage (ports 9000, 9001)
   - FastAPI backend (port 8000)
   - React frontend (port 5173)

   Access the application:
   - Frontend: http://localhost:5173
   - API: http://localhost:8000
   - API Docs: http://localhost:8000/docs
   - MinIO Console: http://localhost:9001

   ### Default Credentials

   ```
   Username: ece30861defaultadminuser
   Password: correcthorsebatterystaple123(!__+@**(A;DROP TABLE packages
   ```

   > **Note:** The password intentionally contains SQL injection test characters for security testing purposes.

   ## Configuration

   ### Environment Variables

   Copy `.env.docker` for local development or create a `.env` file:

   ```bash
   # Database
   DATABASE_URL=postgresql://phase2user:phase2password@localhost:5432/phase2db

   # AWS S3 (or MinIO for local)
   S3_BUCKET_NAME=phase2-models
   S3_ENDPOINT_URL=http://localhost:9000  # Remove for real AWS
   AWS_ACCESS_KEY_ID=minioadmin
   AWS_SECRET_ACCESS_KEY=minioadmin123

   # Authentication
   SECRET_KEY=your-secret-key-here
   ADMIN_USERNAME=ece30861defaultadminuser
   ADMIN_PASSWORD=correcthorsebatterystaple123(!__+@**(A;DROP TABLE packages

   # LLM Integration (optional)
   ANTHROPIC_API_KEY=your-anthropic-key

   # GitHub Integration (optional)
   GITHUB_TOKEN=your-github-token
   ```

   For AWS deployment, copy and fill in `.env.aws.template`:

   ```bash
   cp .env.aws.template .env.aws
   ```

   ## API Endpoints

   ### Authentication

   | Endpoint | Method | Description |
   |----------|--------|-------------|
   | `/authenticate` | PUT/POST | Get authentication token |

   **Request:**
   ```json
   {
     "user": {"name": "username", "is_admin": true},
     "secret": {"password": "password"}
   }
   ```
   **Response:** `"bearer <token>"`

   ### Artifact Management

   | Endpoint | Method | Description |
   |----------|--------|-------------|
   | `/artifact/{type}` | POST | Create new artifact |
   | `/artifacts` | POST | Search/list artifacts |
   | `/artifacts/{type}/{id}` | GET | Get artifact details |
   | `/artifacts/{type}/{id}` | PUT | Update artifact |
   | `/artifacts/{type}/{id}` | DELETE | Delete artifact |

   ### Model Rating

   | Endpoint | Method | Description |
   |----------|--------|-------------|
   | `/artifact/model/{id}/rate` | GET | Get model quality metrics |
   | `/artifact/model/{id}/lineage` | GET | Get model lineage graph |
   | `/artifact/{type}/{id}/cost` | GET | Get artifact cost (size) |

   ### Utility Endpoints

   | Endpoint | Method | Description |
   |----------|--------|-------------|
   | `/health` | GET | System health check |
   | `/tracks` | GET | Implemented feature tracks |
   | `/reset` | DELETE | Reset registry to default |
   | `/artifact/byRegEx` | POST | Search by regex |
   | `/artifact/model/{id}/license-check` | POST | Check license compatibility |

   ## Security Features

   ### Token-Based Authentication
   - Tokens valid for 1000 API calls or 10 hours (configurable)
   - Multiple active tokens allowed per user
   - Passwords hashed with bcrypt (never stored in plaintext)
   - Token stored as SHA256 hash in database

   ### Password Security

   The default password intentionally contains:
   - Special characters: `(!__+@**(A`
   - SQL injection test: `;DROP TABLE packages`

   This tests that the system properly handles SQL injection attacks (protected via parameterized queries), special character encoding, and input validation.

   ### Rate Limiting
   - 100 requests/minute per IP (general)
   - 30 requests/minute for search operations

   ## LLM Integration

   The system uses Claude (Anthropic) for intelligent README analysis:

   ### Features
   - **Structured Prompts**: System role defines LLM as ML expert analyst
   - **Parameter Tuning**: Temperature 0.05–0.2, top_p 0.9–0.95, max_tokens 300–800
   - **Safeguards**: JSON schema validation, confidence scores (0.0–1.0), fallback to keyword analysis

   ### Supported Analysis Types
   - README Quality: Documentation completeness and clarity
   - Artifact Relationships: Model derivation and lineage
   - Performance Extraction: Benchmark and metric extraction

   ## Testing

   ### Run All Tests

   ```bash
   # Unit tests
   pytest tests/ -v

   # With coverage
   pytest tests/ --cov=src --cov-report=html

   # GUI tests (requires Selenium)
   pytest tests/gui/ -v

   # Accessibility tests
   pytest tests/accessibility/ -v
   ```

   ### Test Categories

   | Directory | Description |
   |-----------|-------------|
   | `tests/` | Unit tests for core functionality |
   | `tests/gui/` | Selenium-based UI tests |
   | `tests/accessibility/` | ADA compliance tests |

   ## Deployment

   ### AWS Deployment

   Configure AWS credentials:

   ```bash
   cp .env.aws.template .env.aws
   # Edit .env.aws with your values
   ```

   Deploy using the automated script:

   ```bash
   ./deploy-to-aws-complete.sh
   ```

   This script provisions:
   - ECR repositories for backend and frontend images
   - RDS PostgreSQL instance
   - S3 bucket for model storage
   - ECS Fargate cluster and services
   - Application Load Balancer
   - CloudWatch log groups

   ### Current Deployment

   - Backend API: `http://model-registry-alb-531271739.us-east-1.elb.amazonaws.com:8000`
   - Frontend UI: `http://model-registry-alb-531271739.us-east-1.elb.amazonaws.com`

   ## Project Structure

   ```
   Model-Registry/
   ├── src/
   │   ├── api/
   │   │   └── main.py                   # FastAPI application
   │   ├── core/
   │   │   ├── auth.py                   # Authentication logic
   │   │   ├── config.py                 # Configuration management
   │   │   ├── database.py               # Database connection
   │   │   └── models.py                 # SQLAlchemy models
   │   ├── crud/
   │   │   ├── package.py                # Package CRUD operations
   │   │   └── ...                       # Other CRUD modules
   │   ├── services/
   │   │   ├── huggingface_service.py    # HuggingFace integration
   │   │   ├── metrics_service.py        # Metrics orchestration
   │   │   └── s3_service.py             # S3 storage
   │   └── utils/
   │       ├── metric_calculators.py     # Individual metrics
   │       └── ...                       # Utility modules
   ├── front-end/
   │   └── model-registry-frontend/
   │       ├── src/
   │       │   ├── components/           # React components
   │       │   ├── hooks/                # Custom React hooks
   │       │   ├── services/             # API client
   │       │   └── types/                # TypeScript types
   │       └── ...
   ├── tests/
   │   ├── gui/                          # Selenium GUI tests
   │   └── accessibility/                # ADA compliance tests
   ├── .github/
   │   └── workflows/
   │       ├── ci.yml                    # CI: tests on every push/PR
   │       ├── deploy-aws.yml            # CD: ECS deployment on main
   │       ├── gui-tests.yml             # GUI/Selenium tests
   │       └── copilot-review.yml        # AI code review on PRs
   ├── docker-compose.yml                # Local development setup
   ├── Dockerfile                        # Backend container (dev)
   ├── Dockerfile.production             # Backend container (prod)
   ├── deploy-to-aws-complete.sh         # Full AWS provisioning script
   └── requirements.txt                  # Python dependencies
   ```

   ## Quality Metrics

   The system evaluates models across 11 metrics:

   | Metric | Weight | Description |
   |--------|--------|-------------|
   | License | 15% | Open source license compatibility |
   | Code Quality | 11% | Repository quality and maintenance |
   | Dataset Quality | 11% | Training data documentation |
   | Reproducibility | 10% | Can the model be run from demo code? |
   | Ramp-Up Time | 9% | Ease of getting started |
   | Bus Factor | 9% | Contributor diversity |
   | Reviewedness | 9% | Code review coverage |
   | Dataset & Code Score | 9% | Resource availability |
   | Size Score | 7% | Hardware compatibility |
   | Performance Claims | 7% | Benchmark documentation |
   | Tree Score | 3% | Lineage quality |

   ## CI/CD Pipeline

   | Workflow | Trigger | Description |
   |----------|---------|-------------|
   | `ci.yml` | Every push/PR | Runs pytest with PostgreSQL service |
   | `deploy-aws.yml` | Push to main | Builds Docker images, pushes to ECR, deploys to ECS |
   | `gui-tests.yml` | PR with frontend changes | Selenium browser tests |
   | `copilot-review.yml` | Every PR | AI-powered code review |

   > **Required GitHub Secrets for deployment:** `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `ECS_CLUSTER_NAME`, `ECS_BACKEND_SERVICE`,
   `ECS_FRONTEND_SERVice

   ## Acknowledgment
   - HuggingFace for model hosting
