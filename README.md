# RentOrbit | Intelligent Property Management ERP

### 🚀 Project Overview
RentOrbit is a high-performance **Property ERP** designed to solve the "Double Booking" concurrency problem and automate tenant onboarding using AI. Built for scale with a Micro-Modular architecture.

### ⚡ Key Features (Techno-Functional)
* **Atomic Booking Engine:** Implements `transaction.atomic()` with **Row-Level Database Locking** (`select_for_update`) to handle high-concurrency room reservations without race conditions.
* **Zero-Touch Onboarding (AI):** Integrated **EasyOCR (PyTorch)** pipeline to extract tenant metadata from ID Cards automatically, reducing check-in time by 85%.
* **Role-Based Access Control (RBAC):** Custom security layer distinguishing between "Property Managers" (Admin) and "Tenants" with granular permission scopes.

### 🛠️ Tech Stack
* **Core:** Python 3.10, Django 5.0, Django REST Framework (DRF)
* **Database:** PostgreSQL / SQLite (Dev)
* **AI/ML:** EasyOCR, PyTorch, NumPy
* **Architecture:** Modular Monolith (Scalable to Microservices)

### 💻 Installation
1. Clone the repo
2. `pip install -r requirements.txt`
3. `python manage.py runserver`
