# Student Management System

A complete, clean, and responsive **Student Management System** web application. This project features a robust REST API backend built with **Python FastAPI** and a modern, high-end dashboard frontend constructed with **HTML5, CSS3, and Vanilla JavaScript**.

This application stores data in memory using Python dictionaries and does not require an external database setup. All CRUD operations (Create, Read, Update, Delete) are fully functional out of the box.

---

## Key Features

1. **Modern Admin Dashboard**: Clean statistics overview displaying Total Students count, Active/Inactive counts, and a chronological listing of the most recently registered students.
2. **Interactive Student Directory**: An attractive table view of all student records with pagination (5 records per page), multi-column search, department filters, year filters, and column header sorting.
3. **Unified Registration & Update Portal**: A dynamic form that changes mode automatically. Features thorough client-side validation (for required fields, email formatting, and 10-digit mobile numbers) and backend duplicate ID check and email uniqueness validation.
4. **Detailed Profiles**: Individual profile cards rendering a custom initials-based avatar badge, academic particulars, and contact information.
5. **In-Memory CRUD Actions**: Real-time CRUD capabilities where all updates, listings, deletions (using custom confirmation modal overlays), and registrations take place instantly via REST APIs.
6. **Dual Serving Support**: The application runs seamlessly by serving frontend static pages directly from FastAPI (on a single port) or by opening files locally from the filesystem, thanks to pre-configured CORS middlewares.

---

## Project Folder Structure

```
student-management-system/
│
├── backend/
│   ├── main.py                  # App entry point, CORS middleware, static mount
│   ├── models.py                # Pydantic schemas & field validators
│   ├── routes/
│   │   ├── __init__.py
│   │   └── student.py           # FastAPI endpoint declarations
│   ├── services/
│   │   ├── __init__.py
│   │   └── student_service.py   # In-memory storage engine & CRUD logic
│   └── requirements.txt         # Project package dependencies
│
├── frontend/
│   ├── index.html               # Admin Dashboard
│   ├── students.html            # Directory listing, search, pagination, sort
│   ├── add-student.html         # Add/Edit Student form
│   ├── profile.html             # Profile Details view
│   ├── css/
│   │   └── style.css            # Responsive styles, toasts, modal CSS
│   ├── js/
│   │   ├── app.js               # Toast animations, mobile navbar toggles, modal controller
│   │   ├── api.js               # Fetch API wrapper layer
│   │   └── validation.js        # Input validation helpers
│   └── assets/                  # Empty placeholder folder
│
└── README.md                    # System guide and documentation
```

---

## API Endpoints List

The backend exposes the following REST routes under `/api/students`:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/students/stats` | Fetches dashboard statistics (totals and recent list). |
| **GET** | `/api/students` | Get paginated, sorted, and filtered students. |
| **GET** | `/api/students/{id}` | Get complete student profile by ID. |
| **POST** | `/api/students` | Create new student record (with duplicate ID & email validations). |
| **PUT** | `/api/students/{id}` | Update existing student record by ID. |
| **DELETE** | `/api/students/{id}` | Delete student record by ID. |

---

## How to Run Locally

### Prerequisites
Make sure you have **Python 3.8+** installed on your system.

### Step 1: Install Dependencies
Open a command terminal in the project directory and install the python dependencies:
```bash
pip install -r backend/requirements.txt
```

### Step 2: Launch the Backend Server
Run the Uvicorn dev server from the project root:
```bash
python -m uvicorn backend.main:app --reload
```
You will see output indicating the server is running, usually at `http://127.0.0.1:8000`.

### Step 3: Access the Web App
You have two options for accessing the application:

#### Option A: Access via Single Port (Recommended)
Since the frontend files are mounted in `main.py`, you can access the full app directly from the FastAPI server:
* Open your browser and navigate to: **`http://localhost:8000/`** (or `http://localhost:8000/index.html`).

#### Option B: Standalone Frontend
Because CORS is enabled on the backend, you can run the frontend independently:
* Open `frontend/index.html` directly in your browser by double-clicking the file or using VS Code's **Live Server** extension. It will successfully communicate with the backend running on port `8000`.
