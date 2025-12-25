# Smart School/College Management Portal

A complete, production-ready Django-based school management system with features for students, teachers, and administrators.

## 📋 Features

### For Students
- ✅ View and submit assignments
- ✅ Check exam results and grades
- ✅ View attendance records
- ✅ Access notices and announcements
- ✅ Manage personal profile

### For Teachers
- ✅ Create and manage assignments
- ✅ Mark student attendance
- ✅ Enter exam results
- ✅ Post notices and announcements
- ✅ View student performance analytics

### For Administrators
- ✅ User management (students, teachers, staff)
- ✅ Class and subject management
- ✅ Complete system oversight
- ✅ Reports and analytics
- ✅ Database management via Django Admin

## 🚀 Quick Start Guide

### Prerequisites

Before starting, ensure you have:
- **Python 3.10+** (3.11 recommended)
- **pip** (Python package manager)
- **Git** (optional, for cloning)

### Step 1: Install Python

**Windows:**
1. Download Python from https://www.python.org/downloads/
2. Run installer and **check "Add Python to PATH"**
3. Verify installation:
   ```cmd
   python --version
   pip --version
   ```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

**macOS:**
```bash
# Install Homebrew first if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python
brew install python
```

### Step 2: Set Up Virtual Environment

```bash
# Navigate to project directory
cd c:\Users\PALLAVI\OneDrive\Desktop\project2

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows (PowerShell):
.\venv\Scripts\Activate.ps1

# On Windows (CMD):
venv\Scripts\activate.bat

# On Linux/macOS:
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
# Upgrade pip first
pip install --upgrade pip

# Install all required packages
pip install -r requirements.txt
```

**Note for Windows:** If `mysqlclient` installation fails, you can:
1. Use SQLite (default, no action needed)
2. Install from wheel file (see DATABASE_SETUP.md)
3. Skip MySQL and use SQLite for development

### Step 4: Configure Database

The project uses **SQLite by default** (no setup required).

For MySQL or MongoDB setup, see `DATABASE_SETUP.md`

### Step 5: Run Migrations

```bash
# Create database tables
python manage.py makemigrations
python manage.py migrate
```

### Step 6: Create Superuser (Admin)

```bash
python manage.py createsuperuser
```

You'll be prompted to enter:
- Username
- Email
- Password

### Step 7: Run Development Server

```bash
python manage.py runserver
```

The server will start at `http://127.0.0.1:8000/`

### Step 8: Access the Application

1. **Home Page:** http://127.0.0.1:8000/
2. **Admin Panel:** http://127.0.0.1:8000/admin/
3. **Login:** http://127.0.0.1:8000/login/

## 📁 Project Structure

```
smartschool/
├── core/                      # Project configuration
│   ├── settings.py           # Django settings
│   ├── urls.py               # Main URL configuration
│   └── wsgi.py               # WSGI configuration
├── school/                    # Main app
│   ├── models.py             # Database models
│   ├── views.py              # View functions
│   ├── forms.py              # Django forms
│   ├── admin.py              # Admin configuration
│   ├── urls.py               # App URLs
│   ├── api_views.py          # REST API views
│   ├── api_urls.py           # API URLs
│   └── serializers.py        # DRF serializers
├── templates/                 # HTML templates
│   ├── base.html             # Base template
│   └── school/               # App templates
│       ├── home.html
│       ├── login.html
│       ├── dashboard.html
│       └── ...
├── static/                    # Static files
│   └── css/
│       └── style.css
├── media/                     # User uploaded files
├── manage.py                  # Django management script
├── requirements.txt           # Python dependencies
├── DATABASE_SETUP.md          # Database configuration guide
└── README.md                  # This file
```

## 🗄️ Database Models

### User
- Custom user model with role-based access (Admin, Teacher, Student)
- Extends Django's AbstractUser
- Fields: username, email, role, phone, profile_picture, etc.

### ClassRoom
- Represents classes/grades/sections
- Has a class teacher
- Students belong to classrooms

### Subject
- Academic subjects
- Many-to-many relationship with Teachers

### Teacher
- One-to-one with User
- Linked to multiple subjects
- Creates assignments and marks attendance

### Student
- One-to-one with User
- Belongs to a classroom
- Has attendance, results, and submissions

### Attendance
- Daily attendance tracking
- Status: Present, Absent, Leave
- Can be subject-specific

### Notice
- Announcements and notices
- Target specific roles (All, Teachers, Students)
- Publish and expiry dates

### Assignment
- Teacher-created assignments
- Attached to subject and classroom
- Has due dates and total marks

### Submission
- Student submissions for assignments
- File upload support
- Grading and feedback

### Result
- Exam results and marks
- Automatic grade calculation
- Subject-wise results

## 🔌 REST API Endpoints

The project includes a complete REST API built with Django REST Framework.

### API Base URL: `http://127.0.0.1:8000/api/`

### Endpoints:

- `GET /api/students/` - List all students
- `GET /api/students/{id}/` - Get student details
- `GET /api/students/{id}/attendance/` - Get student attendance
- `GET /api/students/{id}/results/` - Get student results
- `GET /api/teachers/` - List all teachers
- `GET /api/subjects/` - List all subjects
- `GET /api/classrooms/` - List all classrooms
- `GET /api/classrooms/{id}/students/` - Get classroom students
- `GET /api/attendance/` - List attendance records
- `GET /api/notices/` - List notices
- `GET /api/assignments/` - List assignments
- `GET /api/assignments/{id}/submissions/` - Get assignment submissions
- `GET /api/submissions/` - List submissions
- `GET /api/results/` - List results

**Authentication Required:** All API endpoints require authentication (Session-based by default)

### Testing API with cURL:

```bash
# Get authentication token (if using token auth)
curl -X POST http://127.0.0.1:8000/api-auth/login/ -d "username=admin&password=yourpassword"

# Get students list
curl http://127.0.0.1:8000/api/students/ -H "Authorization: Token YOUR_TOKEN"
```

## 💻 Usage Examples

### Creating Sample Data via Django Shell

```bash
python manage.py shell
```

```python
from school.models import User, Teacher, Student, ClassRoom, Subject

# Create a classroom
classroom = ClassRoom.objects.create(name="10th Grade", section="A")

# Create a subject
math = Subject.objects.create(name="Mathematics", code="MATH101")

# Create a teacher user
teacher_user = User.objects.create_user(
    username="john_teacher",
    email="john@school.com",
    password="password123",
    role="teacher",
    first_name="John",
    last_name="Doe"
)

# Create teacher profile
teacher = Teacher.objects.create(
    user=teacher_user,
    qualification="M.Sc Mathematics",
    experience_years=5
)
teacher.subjects.add(math)

# Create a student user
student_user = User.objects.create_user(
    username="jane_student",
    email="jane@school.com",
    password="password123",
    role="student",
    first_name="Jane",
    last_name="Smith"
)

# Create student profile
student = Student.objects.create(
    user=student_user,
    roll_no="2024001",
    classroom=classroom
)
```

### Database Queries

```python
# Get all students in a class
students = Student.objects.filter(classroom__name="10th Grade")

# Get student attendance percentage
from django.db.models import Count, Q, Case, When, FloatField, F

student = Student.objects.get(roll_no="2024001")
attendance_stats = student.attendance_records.aggregate(
    total=Count('id'),
    present=Count('id', filter=Q(status='present')),
)
percentage = (attendance_stats['present'] / attendance_stats['total'] * 100) if attendance_stats['total'] > 0 else 0

# Get top students by average marks
from django.db.models import Avg

top_students = Student.objects.annotate(
    avg_marks=Avg('results__marks')
).order_by('-avg_marks')[:10]
```

See `DATABASE_SETUP.md` for more query examples.

## 🎨 Customization

### Changing Colors/Theme

Edit `static/css/style.css`:

```css
:root {
    --primary-color: #0d6efd;  /* Change to your color */
    --secondary-color: #6c757d;
    /* ... */
}
```

### Adding New Features

1. Add model in `school/models.py`
2. Create form in `school/forms.py`
3. Add view in `school/views.py`
4. Create template in `templates/school/`
5. Add URL in `school/urls.py`
6. Run migrations

## 🔒 Security Notes

### For Production:

1. **Change SECRET_KEY** in `core/settings.py`:
   ```python
   SECRET_KEY = 'your-very-long-random-secret-key-here'
   ```

2. **Set DEBUG to False**:
   ```python
   DEBUG = False
   ```

3. **Configure ALLOWED_HOSTS**:
   ```python
   ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']
   ```

4. **Use environment variables** (recommended):
   ```bash
   pip install python-decouple
   ```
   
   Create `.env` file:
   ```
   SECRET_KEY=your-secret-key
   DEBUG=False
   DATABASE_URL=mysql://user:password@localhost/dbname
   ```

5. **Set up HTTPS** with SSL certificate

6. **Configure email backend** for production

## 🚀 Deployment

### Using Gunicorn + Nginx (Linux)

1. Install Gunicorn:
   ```bash
   pip install gunicorn
   ```

2. Run with Gunicorn:
   ```bash
   gunicorn core.wsgi:application --bind 0.0.0.0:8000
   ```

3. Configure Nginx as reverse proxy

4. Set up Supervisor for process management

### Using PythonAnywhere (Easy Deployment)

1. Sign up at https://www.pythonanywhere.com/
2. Upload your project files
3. Create a virtual environment
4. Configure WSGI file
5. Set up static files
6. Reload web app

### Using Heroku

1. Install Heroku CLI
2. Create `Procfile`:
   ```
   web: gunicorn core.wsgi
   ```
3. Create `runtime.txt`:
   ```
   python-3.11.0
   ```
4. Deploy:
   ```bash
   heroku login
   heroku create your-app-name
   git push heroku main
   heroku run python manage.py migrate
   heroku run python manage.py createsuperuser
   ```

## 📚 Additional Resources

- **Django Documentation:** https://docs.djangoproject.com/
- **Django REST Framework:** https://www.django-rest-framework.org/
- **Bootstrap Documentation:** https://getbootstrap.com/docs/
- **MySQL Documentation:** https://dev.mysql.com/doc/
- **MongoDB Documentation:** https://www.mongodb.com/docs/

## 🐛 Troubleshooting

### Problem: Python not found
**Solution:** Make sure Python is installed and added to PATH

### Problem: pip not recognized
**Solution:** Use `python -m pip` instead of `pip`

### Problem: mysqlclient installation fails
**Solution:** Use SQLite for development or install from wheel file

### Problem: Port 8000 already in use
**Solution:** Use a different port:
```bash
python manage.py runserver 8080
```

### Problem: Static files not loading
**Solution:** Run:
```bash
python manage.py collectstatic
```

### Problem: Migration errors
**Solution:** Delete migrations and db.sqlite3, then:
```bash
python manage.py makemigrations school
python manage.py migrate
```

## 📝 Common Commands Reference

```bash
# Create superuser
python manage.py createsuperuser

# Make migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Run development server
python manage.py runserver

# Collect static files
python manage.py collectstatic

# Open Django shell
python manage.py shell

# Create new app
python manage.py startapp appname

# Check for errors
python manage.py check

# Show migrations
python manage.py showmigrations

# Create database backup
python manage.py dumpdata > backup.json

# Load database backup
python manage.py loaddata backup.json
```

## 🤝 Contributing

This is a tutorial project. Feel free to:
- Fork the repository
- Add new features
- Fix bugs
- Improve documentation
- Share with others

## 📄 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 👨‍💻 Author

Created as a comprehensive Django tutorial for building school management systems.

## 🙏 Acknowledgments

- Django Software Foundation
- Bootstrap Team
- Font Awesome
- All open-source contributors

---

## 📞 Support

If you encounter issues:
1. Check this README thoroughly
2. Review `DATABASE_SETUP.md` for database issues
3. Check Django documentation
4. Review error messages carefully

---

**Happy Coding! 🎉**
