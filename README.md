# Health Whiz Hub - Django Backend

A comprehensive Django REST API backend for the Health Whiz Hub healthcare management system.

## Features

- **User Authentication**: JWT-based authentication with registration and login
- **Clinic Management**: CRUD operations for clinics and doctors
- **Appointment Booking**: Full appointment management system with conflict prevention
- **Feedback System**: User feedback and ratings for clinics
- **Admin Panel**: Django admin interface for content management
- **CORS Support**: Configured for React frontend integration

## Tech Stack

- **Django 4.2**: Web framework
- **Django REST Framework**: API development
- **JWT Authentication**: Secure token-based auth
- **SQLite/PostgreSQL**: Database support
- **Pillow**: Image handling
- **CORS Headers**: Cross-origin resource sharing

## Project Structure

```
health_whiz_hub_backend/
├── health_whiz_hub/          # Main Django project
│   ├── settings.py          # Django settings
│   ├── urls.py             # Main URL configuration
│   ├── wsgi.py             # WSGI configuration
│   └── asgi.py             # ASGI configuration
├── users/                   # User management app
│   ├── models.py           # Custom user model
│   ├── views.py            # Authentication views
│   ├── serializers.py      # User serializers
│   └── urls.py             # User URLs
├── clinics/                 # Clinic management app
│   ├── models.py           # Clinic and Doctor models
│   ├── views.py            # Clinic CRUD views
│   ├── serializers.py      # Clinic serializers
│   └── urls.py             # Clinic URLs
├── appointments/            # Appointment management app
│   ├── models.py           # Appointment model
│   ├── views.py            # Appointment CRUD views
│   ├── serializers.py      # Appointment serializers
│   └── urls.py             # Appointment URLs
├── feedback/                # Feedback system app
│   ├── models.py           # Feedback model
│   ├── views.py            # Feedback CRUD views
│   ├── serializers.py      # Feedback serializers
│   └── urls.py             # Feedback URLs
├── manage.py               # Django management script
├── requirements.txt        # Python dependencies
├── .env.example           # Environment variables template
└── README.md              # This file
```

## Quick Start

### 1. Clone and Setup

```bash
# Navigate to the backend directory
cd Health_Whiz_Hub_Project_Backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Database Setup

**Option A: MySQL Database (Recommended for Production)**

**Install MySQL:**
- Download and install MySQL from https://dev.mysql.com/downloads/mysql/
- Or use XAMPP/WAMP for Windows which includes MySQL
- Start the MySQL service

**Create Database and User:**
```sql
-- Login to MySQL as root
mysql -u root -p

-- Create database
CREATE DATABASE health_whiz_hub CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Create user (replace 'your_password' with a secure password)
CREATE USER 'healthwhiz'@'localhost' IDENTIFIED BY 'your_password';

-- Grant privileges
GRANT ALL PRIVILEGES ON health_whiz_hub.* TO 'healthwhiz'@'localhost';
FLUSH PRIVILEGES;

-- Exit MySQL
EXIT;
```

**Update Environment Variables:**
Copy `.env.example` to `.env` and update the database settings:
```bash
DB_NAME=health_whiz_hub
DB_USER=healthwhiz
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=3306
```

**Option B: SQLite Database (For Development/Testing)**

If you prefer to use SQLite instead of MySQL, update your `.env` file:
```bash
DB_NAME=db.sqlite3
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=
```

And change the database engine in `settings.py`:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / config('DB_NAME', default='db.sqlite3'),
    }
}
```

### 3. Database Setup

**Test Database Connection:**
```bash
python test_db.py
```

**Run Migrations:**
```bash
python manage.py makemigrations
python manage.py migrate
```

**Create Superuser:**
```bash
python manage.py createsuperuser
```

### 4. Load Sample Data (Optional)

```bash
# Create sample clinics and doctors
python manage.py shell -c "
from clinics.models import Clinic, Doctor

# Create sample clinics
clinics_data = [
    {'name': 'City Health Clinic', 'location': 'Downtown', 'address': '123 Main St', 'phone': '+1234567890', 'latitude': 40.7128, 'longitude': -74.0060},
    {'name': 'Care Plus Medical Center', 'location': 'Midtown', 'address': '456 Health Ave', 'phone': '+1234567891', 'latitude': 40.7589, 'longitude': -73.9851},
    {'name': 'Wellness Hospital', 'location': 'Uptown', 'address': '789 Care Blvd', 'phone': '+1234567892', 'latitude': 40.7831, 'longitude': -73.9712},
    {'name': 'Advanced Diagnostics', 'location': 'Brooklyn', 'address': '321 Medical Dr', 'phone': '+1234567893', 'latitude': 40.6782, 'longitude': -73.9442},
    {'name': 'Prime Health Solutions', 'location': 'Queens', 'address': '654 Wellness St', 'phone': '+1234567894', 'latitude': 40.7282, 'longitude': -73.7949},
    {'name': 'Metro Medical Services', 'location': 'Bronx', 'address': '987 Hospital Rd', 'phone': '+1234567895', 'latitude': 40.8448, 'longitude': -73.8648},
    {'name': 'Healing Hearts Clinic', 'location': 'Staten Island', 'address': '147 Care Ln', 'phone': '+1234567896', 'latitude': 40.5795, 'longitude': -74.1502},
    {'name': 'Innovate Medical Center', 'location': 'Manhattan', 'address': '258 Health Pl', 'phone': '+1234567897', 'latitude': 40.7505, 'longitude': -73.9934},
    {'name': 'Sunrise Health Hub', 'location': 'Brooklyn', 'address': '369 Wellness Ave', 'phone': '+1234567898', 'latitude': 40.6501, 'longitude': -73.9496},
    {'name': 'Harmony Medical Group', 'location': 'Queens', 'address': '741 Medical Blvd', 'phone': '+1234567899', 'latitude': 40.7282, 'longitude': -73.7949},
]

for clinic_data in clinics_data:
    clinic = Clinic.objects.create(**clinic_data)
    # Create sample doctors for each clinic
    Doctor.objects.create(
        clinic=clinic,
        name=f'Dr. Smith {clinic.name[:10]}',
        specialization='General Medicine',
        experience_years=5
    )
    Doctor.objects.create(
        clinic=clinic,
        name=f'Dr. Johnson {clinic.name[:10]}',
        specialization='Cardiology',
        experience_years=8
    )
"
```

### 5. Run Development Server

```bash
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`

## API Endpoints

### Authentication
- `POST /api/auth/register/` - User registration
- `POST /api/auth/login/` - User login
- `GET /api/auth/profile/` - Get user profile

### Clinics
- `GET /api/clinics/` - List all clinics
- `POST /api/clinics/` - Create new clinic (admin only)
- `GET /api/clinics/{id}/` - Get clinic details
- `GET /api/clinics/{id}/doctors/` - Get doctors for a clinic
- `GET /api/clinics/doctors/` - List all doctors

### Appointments
- `GET /api/appointments/` - List user's appointments
- `POST /api/appointments/` - Create new appointment
- `GET /api/appointments/{id}/` - Get appointment details
- `PUT /api/appointments/{id}/` - Update appointment
- `DELETE /api/appointments/{id}/` - Cancel appointment

### Feedback
- `GET /api/feedback/` - List all approved feedback
- `POST /api/feedback/` - Submit new feedback
- `GET /api/feedback/my-feedback/` - Get user's feedback

## API Usage Examples

### User Registration
```bash
curl -X POST http://127.0.0.1:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "phone": "+1234567890",
    "password": "securepassword123",
    "password_confirm": "securepassword123"
  }'
```

### Get Clinics
```bash
curl -X GET http://127.0.0.1:8000/api/clinics/ \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Book Appointment
```bash
curl -X POST http://127.0.0.1:8000/api/appointments/ \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "clinic": 1,
    "doctor": 1,
    "patient_name": "John Doe",
    "appointment_date": "2024-12-25",
    "appointment_time": "10:00",
    "am_pm": "AM",
    "notes": "Regular checkup"
  }'
```

## Admin Panel

Access the Django admin panel at `http://127.0.0.1:8000/admin/` using your superuser credentials.

## Testing

```bash
# Run tests
python manage.py test

# Run specific app tests
python manage.py test users
python manage.py test clinics
python manage.py test appointments
python manage.py test feedback
```

## Deployment

### Production Settings

1. Set `DEBUG=False` in settings.py
2. Configure ALLOWED_HOSTS
3. Use a production database (PostgreSQL recommended)
4. Set up proper static/media file serving
5. Configure email settings
6. Use environment variables for sensitive data

### Docker Deployment (Optional)

Create a `Dockerfile` and `docker-compose.yml` for containerized deployment.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

This project is licensed under the MIT License.