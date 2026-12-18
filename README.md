# Student Course Management and Learning Progress Tracking System

A web-based platform designed to manage student enrollments, courses, assignments, assessments, and learning progress in one centralized system.

## 1. Problem Statement

Educational institutions often manage student records, course enrollments, assignments, attendance, and grades using spreadsheets or paper records. This creates several problems:

- Scattered and duplicated data.
- Difficulty maintaining accurate student records.
- No real-time tracking of student learning progress.
- Manual calculation of grades and attendance.
- Difficulty identifying students who need academic support.
- Limited visibility into overall student performance.

**Goal:** To develop a centralized web application that allows administrators to manage students and courses, instructors to monitor academic performance, and students to track their own learning progress.

## 2. Features

### Admin Module
- Add, update, delete, and view student details.
- Manage instructor accounts.
- Create and manage courses.
- Assign instructors to courses.
- Generate student performance reports.

### Instructor Module
- Create and update courses.
- Add course modules and learning materials.
- Create and manage assignments.
- Record student marks and attendance.
- Monitor student performance.
- Identify students with low academic performance.

### Student Module
- Register and log in securely.
- View and update profile details.
- Browse available courses.
- Enroll in courses.
- View assignments and marks.
- Check attendance records.
- Track course completion percentage.
- View learning progress through dashboards and charts.

### Common Features
- Role-based authentication and authorization.
- Search and filter courses and students.
- Course progress analytics.
- Average score calculation.
- Responsive user interface.

## 3. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, HTML5, CSS3 |
| CSS Framework | Bootstrap / Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT, bcrypt |
| Data Visualization | Chart.js / Recharts |
| Version Control | Git, GitHub |
| Development Tools | VS Code, Postman |

## 4. Project Structure

```text
student-course-management-system/
│
├── frontend/
│   ├── public/
│   └── src/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
├── docs/
│
├── .gitignore
└── README.md
```

## 5. Project Roadmap
Week	Milestone
1	Repository setup, problem statement, features, tech stack
2+	To be updated as the course progresses

## 6. Getting Started

### Step 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/student-course-management-system.git
```

### Step 2: Navigate to the Project Folder

```bash
cd student-course-management-system
```

## 7. Future Enhancements

- Email notifications for assignments and grades.
- Downloadable student performance reports.
- Advanced learning analytics.
- Course completion certificates.
- Improved dashboard visualizations.

## 8. Author

**Akash Raj T**

Full Stack Development Student

