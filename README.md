
# 🏥 CarePoint – Doctor Appointment Booking System

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![AngularJS](https://img.shields.io/badge/AngularJS-Frontend-DD0031?logo=angularjs)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs)
![Express.js](https://img.shields.io/badge/Express.js-REST_API-black?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)
![JWT](https://img.shields.io/badge/JWT-Authentication-orange)

## 📌 Project Overview

CarePoint is a full-stack healthcare appointment booking system designed to simplify the process of finding doctors, scheduling consultations and managing medical appointments.

The platform integrates React.js and AngularJS frontend applications with a centralized Node.js and Express.js backend, MongoDB database and JWT-based authentication.

The primary objective is to improve healthcare accessibility through a convenient and user-friendly digital appointment management platform.

## 🎯 Objectives

- Simplify the doctor appointment booking process.
- Reduce manual appointment management.
- Provide authenticated access to patient appointments.
- Improve accessibility to healthcare services.
- Prevent duplicate appointment bookings.
- Demonstrate full-stack web development.

## ✨ Key Features

### User Authentication
- User registration and login.
- JWT-based authentication.
- Password hashing.
- Protected API routes.
- User logout.

### Doctor Discovery
- Browse available doctors.
- Search doctors by name.
- Filter doctors by medical specialty.
- View doctor profiles.
- View consultation fees and experience.

### Appointment Management
- Schedule doctor appointments.
- Select appointment dates and time slots.
- View booked appointments.
- Cancel existing appointments.
- Prevent duplicate bookings.

### Frontend Applications
- React.js frontend.
- AngularJS alternative frontend.
- Responsive user interface.
- Centralized backend integration.

## 🛠️ Technology Stack

| Category | Technology |
|----------|------------|
| Frontend | React.js, AngularJS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT, bcryptjs |
| Styling | HTML5, CSS3 |
| Build Tool | Vite |
| API | REST API |
| Version Control | Git, GitHub |
| IDE | Visual Studio Code |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Patient / User] --> B[React Frontend]
    A --> C[AngularJS Frontend]
    B --> D[Node.js and Express.js]
    C --> D
    D --> E[Authentication Module]
    D --> F[Doctor Discovery Module]
    D --> G[Appointment Management]
    E --> H[(MongoDB)]
    G --> H
    F --> I[Doctor Data]
```

## 📂 Project Structure

```text
CarePoint-Doctor-Booking-System/
│
├── backend/
│   ├── config/
│   ├── data/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── .env.example
│   └── package.json
│
├── react-app/
│   ├── src/
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── angular-app/
│   ├── app.js
│   ├── index.html
│   └── style.css
│
├── README.md
├── .gitignore
└── LICENSE
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CarePoint-Doctor-Booking-System.git
```

Navigate to the project directory.

```bash
cd CarePoint-Doctor-Booking-System
```

### Step 2: Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file using the provided `.env.example` template.

Configure the MongoDB connection string, JWT secret and server port according to the template.

Start the backend server:

```bash
npm run dev
```

### Step 3: React Frontend Setup

Open a new terminal from the project root.

```bash
cd react-app
npm install
npm run dev
```

Open the local URL displayed in the terminal.

### Step 4: AngularJS Frontend Setup

Open another terminal from the project root.

```bash
cd angular-app
npx live-server --port=3001
```

## 🔄 Application Workflow

1. The user registers or logs into the platform.
2. The backend validates the user credentials.
3. The user searches for available doctors.
4. The user selects a doctor and appointment slot.
5. The backend validates the booking request.
6. Appointment information is stored in MongoDB.
7. The user can view or cancel appointments.

## 🔐 Security Features

- JWT-based user authentication.
- Password hashing using bcryptjs.
- Protected backend routes.
- Server-side appointment validation.
- Environment-based credential management.
- User-specific appointment access.
- Duplicate appointment prevention.

Private environment variables, database credentials and authentication secrets must never be uploaded to GitHub.

## 🌍 Applications

- Hospital appointment management.
- Clinic appointment scheduling.
- Digital healthcare booking platforms.
- Patient appointment management.
- Academic full-stack development projects.

## 🚀 Future Enhancements

- AI-powered doctor recommendations.
- Online video consultations.
- Online payment integration.
- Email and SMS appointment reminders.
- Doctor and administrator dashboards.
- Electronic medical records.
- Multilingual support.
- Healthcare analytics dashboard.
- Mobile application integration.
- Cloud deployment.

## 📊 Project Status

- Frontend implementation available.
- Backend implementation available.
- Database integration implemented.
- Authentication functionality implemented.
- End-to-end runtime testing pending.
- Production deployment pending.

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make the necessary changes.
4. Commit your changes.
5. Push to your branch.
6. Submit a pull request.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes. It is not intended for production medical services or emergency healthcare.

Use fictional patient information during testing and demonstrations.

AngularJS is included for academic purposes and is no longer officially supported.

## 📄 License and Attribution

Refer to the LICENSE file for applicable licensing terms.

Original copyright notices and developer credits must be preserved when redistributing or modifying the project.

---

## ⭐ Support

If you find this project useful, consider giving the repository a star.

**CarePoint — Simplifying Healthcare Through Technology.**
