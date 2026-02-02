# 🎓 College ERP System

<div align="center">

![Django](https://img.shields.io/badge/Django-3.1.1-green.svg)
![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

_A comprehensive Enterprise Resource Planning system for educational institutions built with Django_

[Live Demo](https://syncx.pythonanywhere.com) • [Features](#features) • [Installation](#installation) • [Documentation](#documentation)

</div>

---

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Demo Credentials](#demo-credentials)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)
- [Support](#support)

---

## 🎯 About

The **College ERP System** is a comprehensive web-based Enterprise Resource Planning solution designed specifically for educational institutions. Built with Django and Python, this system streamlines administrative tasks, enhances communication between stakeholders, and provides detailed analytics for better decision-making.

### 🌟 Key Highlights

- **Multi-role Management**: Separate dashboards for Admin, Staff, and Students
- **Real-time Analytics**: Interactive charts and performance metrics
- **Attendance Management**: Digital attendance tracking and reporting
- **Leave Management**: Streamlined leave application and approval process
- **Result Management**: Grade entry and student performance tracking
- **Responsive Design**: Mobile-friendly interface for all devices

---

## ✨ Features

### 👨‍💼 Administrator Features

- 📊 **Dashboard Analytics**: Comprehensive overview with performance charts
- 👥 **Staff Management**: Add, update, and manage staff profiles
- 🎓 **Student Management**: Complete student lifecycle management
- 📚 **Course Management**: Create and manage academic courses
- 📖 **Subject Management**: Subject allocation and management
- 🗓️ **Session Management**: Academic year and session handling
- 📈 **Attendance Reports**: Detailed attendance analytics
- 💬 **Feedback System**: Review and respond to stakeholder feedback
- ✅ **Leave Approval**: Approve or reject leave applications

### 👨‍🏫 Staff/Teacher Features

- 📊 **Personal Dashboard**: Staff-specific analytics and insights
- ✅ **Attendance Management**: Mark and update student attendance
- 📝 **Result Entry**: Add and update student examination results
- 🏖️ **Leave Applications**: Apply for personal leave
- 💬 **Feedback Portal**: Send feedback to administration
- 👨‍🎓 **Student Progress**: Track individual student performance

### 🎓 Student Features

- 📊 **Student Dashboard**: Personal academic overview
- 📅 **Attendance Tracking**: View personal attendance records
- 🎯 **Result Viewing**: Access examination results and grades
- 🏖️ **Leave Applications**: Submit leave requests
- 💬 **Feedback System**: Communicate with administration
- 📈 **Performance Analytics**: Track academic progress

---

## 🔐 Demo Credentials

| Role          | Email                 | Password      |
| ------------- | --------------------- | ------------- |
| **Admin/HOD** | `admin@gmail.com`     | `admin@erp`   |
| **Staff**     | `staff@staff.com`     | `staff@erp`   |
| **Student**   | `student@student.com` | `student@erp` |

> **Note**: You can also create additional admin accounts using Django's `createsuperuser` command

---

## 🛠️ Technology Stack

- **Backend**: Django 3.1.1, Python 3.8+
- **Database**: SQLite (default), MySQL compatible
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap
- **Authentication**: Django's built-in authentication system
- **File Storage**: Django's file handling system
- **Charts**: Chart.js for analytics
- **Deployment**: Gunicorn, WhiteNoise for static files

---

## 🚀 Installation

### Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8+** - [Download Python](https://www.python.org/downloads/)
- **Git** - [Download Git](https://git-scm.com/)
- **pip** - Python package installer (comes with Python)

### Quick Start

#### 1. Clone the Repository

```bash
git clone https://github.com/Ansarimajid/College-ERP.git
cd College-ERP
```

#### 2. Set Up Virtual Environment

**Option A: Using Conda** (Recommended)

```bash
# Create environment from yml file
conda env create -f college-erp.yml

# Activate environment
conda activate Django-env
```

**Option B: Using venv**

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

#### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

#### 4. Database Setup

```bash
# Apply database migrations
python manage.py makemigrations
python manage.py migrate
```

#### 5. Create Superuser

```bash
python manage.py createsuperuser
```

Follow the prompts to create an admin account.

#### 6. Configure Settings

Edit `college_management_system/settings.py`:

```python
# For development, use:
ALLOWED_HOSTS = ['127.0.0.1', 'localhost']

# For production, add your domain:
# ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']
```

#### 7. Run the Development Server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000` in your browser to access the application.

### 🐳 Docker Installation (Optional)

```bash
# Build and run with Docker Compose
docker-compose up --build

# Access the application at http://localhost:8000
```

---

## 📖 Usage

### First Time Setup

1. **Access Admin Panel**: Visit `/admin` and login with your superuser credentials
2. **Create Sessions**: Add academic sessions (e.g., 2023-2024)
3. **Add Courses**: Create degree programs and courses
4. **Add Subjects**: Define subjects for each course
5. **Register Staff**: Add teaching staff to the system
6. **Register Students**: Enroll students in courses

### Daily Operations

- **Staff**: Take attendance, enter grades, apply for leave
- **Students**: View attendance, check results, submit feedback
- **Admin**: Monitor system-wide metrics, manage users, approve leaves

---

## 📱 Screenshots

<div align="center">

### Admin Dashboard

![Admin Dashboard](https://via.placeholder.com/800x400/2196F3/FFFFFF?text=Admin+Dashboard)

### Student Portal

![Student Portal](https://via.placeholder.com/800x400/4CAF50/FFFFFF?text=Student+Portal)

### Staff Interface

![Staff Interface](https://via.placeholder.com/800x400/FF9800/FFFFFF?text=Staff+Interface)

</div>

---

## 🗂️ Project Structure

```
College-ERP-System/
├── college_management_system/    # Django project settings
│   ├── settings.py              # Configuration settings
│   ├── urls.py                  # URL routing
│   └── wsgi.py                  # WSGI configuration
├── main_app/                    # Main application
│   ├── models.py                # Database models
│   ├── views.py                 # View controllers
│   ├── admin.py                 # Admin panel configuration
│   ├── forms.py                 # Django forms
│   └── templates/               # HTML templates
├── static/                      # Static files (CSS, JS, images)
├── media/                       # User uploaded files
├── requirements.txt             # Python dependencies
├── manage.py                    # Django management script
└── README.md                    # Project documentation
```

---

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
DEBUG=True
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///db.sqlite3
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
```

### Production Deployment

For production deployment:

1. Set `DEBUG = False` in settings.py
2. Configure a production database (PostgreSQL/MySQL)
3. Set up static file serving with WhiteNoise
4. Use environment variables for sensitive data
5. Configure HTTPS and security headers

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### How to Contribute

1. **Fork the Repository**

   ```bash
   git fork https://github.com/Ansarimajid/College-ERP.git
   ```

2. **Create a Feature Branch**

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Your Changes**

   - Write clean, documented code
   - Follow PEP 8 style guidelines
   - Add tests for new features

4. **Commit Your Changes**

   ```bash
   git commit -m "Add: your feature description"
   ```

5. **Push to Your Fork**

   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Provide a clear description of your changes
   - Reference any related issues

### Development Guidelines

- Follow Django best practices
- Write meaningful commit messages
- Update documentation for new features
- Ensure all tests pass before submitting

### Areas for Contribution

- 🐛 Bug fixes and improvements
- ✨ New features and enhancements
- 📚 Documentation improvements
- 🧪 Test coverage expansion
- 🎨 UI/UX enhancements

---

## 🚦 Development Roadmap

### ✅ Completed Features

- [x] Multi-role authentication system
- [x] Responsive dashboard design
- [x] Complete CRUD operations for all entities
- [x] File upload functionality
- [x] Permission-based access control
- [x] Attendance management system
- [x] Email-based password reset
- [x] Leave management system
- [x] Feedback and communication system
- [x] Result management
- [x] Google reCAPTCHA integration
- [x] Dynamic URL routing
- [x] Class-based views implementation

### 📋 Future Enhancements

- [ ] Online examination system
- [ ] Fee management module
- [ ] Library management integration
- [ ] Hostel management system
- [ ] Alumni tracking system
- [ ] Parent portal
- [ ] SMS notifications
- [ ] Multi-language support

---

---

### Troubleshooting

**Common Issues:**

1. **Migration Errors**: Run `python manage.py makemigrations` then `python manage.py migrate`
2. **Static Files Not Loading**: Run `python manage.py collectstatic`
3. **Permission Denied**: Check file permissions and virtual environment activation
4. **Database Connection**: Verify database settings in `settings.py`

### Show Your Support

If this project helped you, please consider:

- ⭐ **Star this repository**
- 🐛 **Report bugs** and suggest features
- 💡 **Share your ideas** for improvement
- 🤝 **Contribute** to the codebase
- 📢 **Spread the word** about this project

---

## 👥 Contributors

<div align="center">

Made with ❤️ by [Krunal rajpura](https://github.com/krunalrajpura).

</div>

---

<div align="center">

**[⬆ Back to Top](#-college-erp-system)**

---

_Built with Django 🎯 | Designed for Education 🎓 | Made with ❤️_

</div>
