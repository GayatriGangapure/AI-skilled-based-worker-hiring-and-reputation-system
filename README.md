# AI-skilled-based-worker-hiring-and-reputation-system
# KaushalSetu – Worker-Client Service Platform

## About the Project

KaushalSetu is a full-stack web application designed to connect skilled workers with clients who need various services.

The platform provides an easy way for clients to find workers based on their skills and requirements. It also helps workers showcase their profiles and connect with potential customers.

The main aim of KaushalSetu is to create a digital platform that bridges the gap between skilled workers and people looking for reliable services.

## Key Features

- **User Registration:** Separate registration for Workers and Clients.
- **Login & Authentication:** Secure login using JWT authentication.
- **Worker Profiles:** Workers can manage their personal details, skills and professional information.
- **Worker Listing:** Clients can browse available workers.
- **Job Management:** Manage service requests and job statuses.
- **Reviews & Ratings:** Clients can provide feedback about workers.
- **Worker Verification:** Supports worker verification and approval.
- **Recommendations:** Helps clients discover suitable workers.
- **Admin Dashboard:** Provides an overview of users and platform activities.

## Technologies Used

### Frontend
- React.js
- Vite
- HTML
- CSS
- JavaScript

### Backend
- Python
- FastAPI
- REST API
- JWT Authentication

### Database
- MongoDB

### Development Tools
- Visual Studio Code
- Git
- GitHub
- MongoDB Compass

## Project Structure

```text
KaushalSetu/
│
├── KaushalSetu-Frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── KaushalSetu-Backend/
│   ├── app/
│   ├── seed_demo_data.py
│   ├── requirements.txt
│   └── ...
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd KaushalSetu
```

### 2. Backend Setup

Open the backend folder:

```bash
cd KaushalSetu-Backend
```

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure MongoDB and the required environment variables in the `.env` file.

Run the backend:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### 3. Frontend Setup

Open another terminal:

```bash
cd KaushalSetu-Frontend
```

Install dependencies:

```bash
npm install
```

Configure the API URL in the frontend environment file:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the frontend:

```bash
npm run dev
```

## Database

KaushalSetu uses MongoDB to store application data.

Database name: `kaushalsetu`

Main collections include:
- users
- workers
- clients

## Future Enhancements

- AI-powered worker recommendations.
- Advanced worker search and filtering.
- Improved booking and service management.
- Enhanced user experience and dashboard features.

## Project Objective

To provide a digital platform that connects skilled workers with clients, promotes employment opportunities and makes finding local services easier.

## Developed By

Final Year Computer Engineering Project

