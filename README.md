# FastAPI Advanced ToDo App 🚀

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-green.svg)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An advanced, asynchronous REST API for managing tasks, built with **FastAPI**. This project features secure authentication, database integration, and a modular architecture suitable for scalable applications.

---

## 📑 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Running the Application](#-running-the-application)
- [Docker Support](#-docker-support)
- [API Documentation](#-api-documentation)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- **⚡ High Performance**: Built on Starlette and Pydantic for speed.
- **🔐 Authentication**: Secure JWT (JSON Web Token) based login and registration.
- **🗄️ Database**: Asynchronous database support (PostgreSQL/SQLite) using SQLAlchemy/SQLModel.
- **✅ CRUD Operations**: Create, Read, Update, and Delete tasks efficiently.
- **🐳 Dockerized**: Fully containerized for easy deployment.
- **🧪 Testing**: Includes unit and integration tests (Pytest).
- **📄 Documentation**: Automatic interactive API docs (Swagger UI & ReDoc).

---

## 🛠 Tech Stack

- **Framework:** [FastAPI](https://fastapi.tiangolo.com/)
- **Language:** Python 3.10+
- **Database ORM:** SQLAlchemy / SQLModel
- **Validation:** Pydantic
- **Authentication:** OAuth2 with Password (Bearer), Passlib (Bcrypt)
- **Server:** Uvicorn
- **Containerization:** Docker & Docker Compose

---

## 📂 Project Structure

```bash
FastAPI-ToDo-Advanced/
├── app/
│   ├── api/            # Route handlers
│   ├── core/           # Configs (Settings, Security)
│   ├── db/             # Database connection & models
│   ├── schemas/        # Pydantic models (Request/Response)
│   ├── services/       # Business logic
│   └── main.py         # App entry point
├── tests/              # Pytest tests
├── .env.example        # Environment variables template
├── docker-compose.yml  # Docker services config
├── Dockerfile          # Image build instruction
├── requirements.txt    # Project dependencies
└── README.md
