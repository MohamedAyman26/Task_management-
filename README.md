# Task Management System

A modern, full-stack task management application built with **React TypeScript** and **PHP**, featuring role-based access control and real-time task management.

## 🚀 Quick Start

```bash
docker-compose up -d
```

**Access the application:**

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000

## ✨ Features

### 👥 **Role-Based System**

- **Team Members**: View and manage assigned tasks
- **Managers**: Create, assign, and oversee all tasks

### 📋 **Task Management**

- Create tasks with title, description, due date, and priority
- Assign tasks to team members by email
- Dynamic status calculation (Done, Missed/Late, Due Today, Upcoming)
- Priority levels (Low, Medium, High) with color-coded badges
- Task completion tracking and statistics

### 🔐 **Security & Authentication**

- Secure user registration and login
- JWT-like token authentication
- Role-based access control
- Password hashing and input validation

### 🎨 **Modern UI/UX**

- Responsive Bootstrap 5 design
- Mobile-first approach
- Clean, professional interface
- Real-time updates and smooth animations

## 🏗️ **Architecture**

### **Frontend (React + TypeScript + Vite)**

```
frontend/
├── src/
│   ├── components/     # React components
│   ├── hooks/         # Custom React hooks
│   ├── services/      # API service layer
│   ├── types/         # TypeScript interfaces
│   └── index.css      # Custom styles
```

### **Backend (PHP + MySQL)**

```
backend/
├── app/
│   ├── Controllers/   # HTTP request handlers
│   ├── Models/       # Data models
│   ├── Services/     # Business logic
│   └── Middleware/   # Authentication middleware
├── public/           # Web entry point
├── routes/           # API route definitions
└── config/           # Configuration files
```

## 🎯 **User Roles**

### **Team Member Dashboard**

- View tasks assigned to them
- Mark tasks as complete/incomplete
- Filter tasks by status and priority
- Clean, focused interface

### **Manager Dashboard**

- Create and assign tasks to team members
- View comprehensive task statistics
- Monitor all tasks across the organization
- Filter and manage team workload

## 📊 **Task Status System**

Tasks automatically calculate their status based on completion and due date:

- **🟢 Done**: Task is marked as completed
- **🔴 Missed/Late**: Not completed and past due date
- **🟡 Due Today**: Not completed and due today
- **🔵 Upcoming**: Not completed and due in the future

## 🛠️ **Technology Stack**

### **Frontend**

- **React 18** with TypeScript
- **Vite** for fast development and building
- **Bootstrap 5** for responsive UI
- **Custom hooks** for state management
- **Axios** for API communication

### **Backend**

- **PHP 8.2** with modern architecture
- **MySQL 8.0** database
- **PSR-4 autoloading** and namespaces
- **RESTful API** design
- **Custom routing** and middleware

### **Infrastructure**

- **Docker Compose** for containerization
- **Multi-container** setup (Frontend, Backend, Database)
- **Development-ready** with hot reload
- **Production-ready** architecture

## 📡 **API Endpoints**

### **Authentication**

- `POST /api/auth/register` - User registration with role
- `POST /api/auth/login` - User authentication
- `GET /api/user` - Get current user profile

### **Task Management**

- `GET /api/tasks` - Get assigned tasks (Team Members)
- `GET /api/tasks/all` - Get all tasks (Managers only)
- `POST /api/tasks` - Create new task (Managers only)
- `PATCH /api/tasks/{id}/toggle-complete` - Toggle completion
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task

### **User Management**

- `GET /api/users` - Get all users (Managers only)

## 🔧 **Development**

### **Requirements**

- Docker and Docker Compose
- Node.js 22+ (for local development)
- PHP 8.2+ (for local development)

### **Local Development**

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### **Manual Setup (Without Docker)**

**Backend:**

```bash
cd backend
php -S localhost:8000 -t public public/router.php
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

**Database:**

- MySQL 8.0 with database `taskmanager`
- Tables are created automatically on first run

## 🎨 **Screenshots & Demo**

### **Registration with Role Selection**

Choose between Team Member or Manager role during signup.

### **Manager Dashboard**

- Task creation form with assignee selection
- Comprehensive statistics (Total, Pending, Completed, Overdue)
- All tasks overview with filtering options

### **Team Member Dashboard**

- Personal task list with status badges
- Clean, focused interface for task completion
- Priority-based organization

## 🔒 **Security Features**

- **Password Hashing**: PHP's `password_hash()` function
- **Token Authentication**: Custom JWT-like tokens with expiration
- **SQL Injection Prevention**: PDO prepared statements
- **Input Validation**: Comprehensive request validation
- **Role-based Authorization**: Middleware-enforced permissions
- **CORS Configuration**: Secure cross-origin requests

## 📈 **Scalability & Future**

The system is designed for easy extension:

- **Modular Architecture**: Easy to add new features
- **Role System**: Expandable for additional user types
- **API-First**: Ready for mobile apps or integrations
- **Database Design**: Optimized for performance
- **Clean Code**: Well-documented and maintainable

### **Potential Integrations**

- WhatsApp notifications for task assignments
- CRM system integration for customer tasks
- HR system integration for employee management
- LMS integration for training tasks

## 🤝 **Contributing**

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 **License**

This project is built as an assessment for a Full Stack Developer position, demonstrating modern web development practices and clean architecture principles.

---

**Built with ❤️ using React TypeScript and PHP**
