# Project Plan: Data Marketplace MVP (1-Week Sprint)

## 1. Introduction & Vision

### 1.1. MVP Vision
To build a functional Minimum Viable Product (MVP) of an internal data marketplace in a one-week sprint. This MVP will serve as a proof-of-concept, focusing on core data discovery and cataloging features. We will prioritize rapid development, ease of setup, and a collaborative "AI-vibe coding" approach.

### 1.2. MVP Goals
- **Primary Goal:** Deliver a working, searchable catalog of data products by the end of the week.
- **Key Objectives:**
    - **Core Catalog:** A user can view and search for registered "Data Products."
    - **Basic Metadata:** Each Data Product displays essential information (owner, description, domain).
    - **Simple Setup:** Anyone on the team, regardless of technical skill, can get the project running on their PC with a single command.
    - **Foundation for the Future:** The architecture, while simple, will be a solid foundation for future development.

## 2. MVP Scope

### 2.1. In-Scope (1-Week Sprint)
- **Data Product Model:** A Django model to represent a Data Product with essential fields:
    - `name`: The title of the data product.
    - `description`: A brief explanation of the data.
    - `domain`: The business domain (e.g., "Risk", "Marketing").
    - `owner_email`: Contact email for the data owner.
- **Simple Data Catalog:**
    - A main page (Vue.js) listing all registered data products.
    - A search bar to filter data products by name or description.
- **Manual Data Registration:**
    - Use the standard Django Admin interface to manually add and edit data products. This is the fastest way to enable data registration for the MVP.
- **Basic User Authentication:**
    - Leverage Django's built-in user authentication for access to the admin panel. The main catalog will be publicly viewable internally.

### 2.2. Out-of-Scope (for this MVP)
- **Complex Workflows:** No automated access request/approval flows. The `owner_email` field will facilitate manual, offline requests.
- **Advanced Governance:** No complex lineage, GDPR tagging, or federated features.
- **IAM Integration:** No integration with corporate Single Sign-On (SSO) for now.
- **Automated Metadata Ingestion:** All data products will be registered manually.

## 3. Users & Roles (MVP Focus)

- **Data Consumers:** The primary user. They will use the Vue.js frontend to browse and search for data.
- **Data Curators (Admin Users):** A small group of technical users who will have access to the Django Admin panel to add and manage the data product listings.

## 4. MVP Technology Stack & Tools

All tools are free, open-source, and will be orchestrated with Docker to run on a normal PC.

- **Frontend:** **Vue.js** - A progressive JavaScript framework that is easy to learn and use.
- **Backend:** **Django** - A high-level Python web framework that enables rapid development. We will use **Django REST Framework** to create a simple API for the frontend.
- **Database:** **PostgreSQL** - A powerful, open-source object-relational database system.
- **Containerization:** **Docker & Docker Compose** - To create a consistent, one-command setup for all services (Vue, Django, PostgreSQL). This is essential for enabling all team members to contribute easily.

## 5. Development & Deployment

### 5.1. "AI-Vibe" Development Approach
The team will heavily leverage AI coding assistants to accelerate development. This includes generating boilerplate code for Django models, Vue components, API views, and Docker files, allowing the team to focus on integrating the parts and refining the user experience.

### 5.2. Easy Setup with Docker
- A `docker-compose.yml` file will be the heart of the project, defining and connecting all services.
- A simple `run.sh` or `start.bat` script will be provided. This script will launch all containers with a single command: `docker-compose up --build`.
- This approach ensures that anyone can have the full development environment running in minutes, democratizing contribution.

### 5.3. Project Structure
A simple project structure will be adopted:
```
/data_marketplace/
├── backend/      # Django project
├── frontend/     # Vue.js project
├── docker-compose.yml
└── run.sh
```

## 6. Success Metrics for MVP

- **Functionality:** Is the platform running and searchable by the end of the week?
- **Participation:** Was the team, including less technical members, able to get the project running and contribute ideas?
- **Viability:** Does the MVP serve as a successful proof-of-concept to secure buy-in for future development?
