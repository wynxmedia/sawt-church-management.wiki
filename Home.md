Welcome to the sawt-church-management wiki!
SAWT Church Management System
A comprehensive web-based church management application built with Flask, SQLAlchemy, and Bootstrap, designed to help church administrators manage members, events, finances, prayer requests, volunteer opportunities, sermons, and communications.

Features
Member Management
Comprehensive member directory with profiles
Member search and filtering
Contact information and spiritual milestone tracking
Profile management for members
Event Management
Create and manage church events
Calendar view of upcoming events
Event registration and attendance tracking
Event categorization (services, bible studies, etc.)
Financial Management
Track tithes, offerings, and donations
Record and categorize expenses
Financial reporting and summaries
Transaction history and filtering
Prayer Ministry
Prayer wall for sharing and responding to prayer requests
Private prayer request management
Prayer response tracking
Follow-up system for prayer requests
Volunteer Coordination
Create volunteer opportunities
Manage volunteer sign-ups
Volunteer scheduling and reminders
Skill-based volunteer matching
Sermon Library
Upload and organize sermon recordings
Categorize sermons by speaker, date, or series
Attach sermon notes and scripture references
Search functionality for sermon archives
Communication Tools
Church announcements management
Newsletter functionality
Bulk email capabilities (coming soon)
Important notifications for members
Administration
User management with role-based permissions
System settings configuration
Database backup functionality
Activity logging and monitoring
Technical Architecture
Backend
Framework: Flask (Python web framework)
Database: PostgreSQL with SQLAlchemy ORM
Authentication: Flask-Login for user authentication
Form Handling: Flask-WTF for form creation and validation
Data Validation: WTForms for robust data validation
Frontend
Framework: Bootstrap 5 for responsive design
JavaScript: Vanilla JS with some Bootstrap components
Data Visualization: Chart.js for analytics and reporting
Icons: Font Awesome for icon elements
Project Structure
├── app.py                   # Application configuration
├── main.py                  # Application entry point
├── models.py                # Database models
├── config.py                # Configuration settings
├── forms.py                 # Form definitions
├── utils.py                 # Utility functions
├── routes/                  # Route modules
│   ├── __init__.py
│   ├── admin.py             # Admin routes
│   ├── auth.py              # Authentication routes
│   ├── communication.py     # Communication routes
│   ├── events.py            # Event management routes
│   ├── finance.py           # Financial routes
│   ├── members.py           # Member management routes
│   ├── prayer.py            # Prayer ministry routes
│   ├── sermons.py           # Sermon library routes
│   └── volunteers.py        # Volunteer coordination routes
├── static/                  # Static assets
│   ├── css/                 # Stylesheets
│   ├── js/                  # JavaScript files
│   └── img/                 # Images
├── templates/               # HTML templates
│   ├── admin/               # Admin templates
│   ├── auth/                # Authentication templates
│   ├── communication/       # Communication templates
│   ├── events/              # Event templates
│   ├── finance/             # Financial templates
│   ├── members/             # Member templates
│   ├── prayer/              # Prayer templates
│   ├── sermons/             # Sermon templates
│   └── volunteers/          # Volunteer templates
├── utils/                   # Utility modules
│   ├── __init__.py
│   ├── helpers.py           # Helper functions
│   └── logger.py            # Logging configuration
└── tests/                   # Unit tests
    ├── __init__.py
    ├── test_auth.py         # Authentication tests
    ├── test_communication.py # Communication tests
    ├── test_events.py       # Event tests
    ├── test_finance.py      # Financial tests
    ├── test_members.py      # Member tests
    ├── test_models.py       # Model tests
    ├── test_prayer.py       # Prayer tests
    ├── test_sermons.py      # Sermon tests
    └── test_volunteers.py   # Volunteer tests
Database Schema
The application uses a relational database with the following key models:

User: System users with authentication details
Member: Church member information
Event: Church events and services
EventAttendance: Tracking member attendance at events
Announcement: Church-wide announcements
FinanceTransaction: Financial transactions (tithes, offerings, expenses)
VolunteerOpportunity: Volunteer roles and opportunities
VolunteerSignup: Member signups for volunteer opportunities
Sermon: Recorded sermons and associated content
PrayerRequest: Prayer requests from members
PrayerResponse: Responses to prayer requests
Application Flow
User Authentication Flow
Users access the login page
Authentication credentials are validated
Upon successful login, users are redirected to the dashboard
Administrators have access to additional functionality
Password reset functionality is available for forgotten passwords
Member Management Flow
Administrators can add new members through the directory
Member profiles store contact information, family relationships, and spiritual milestones
Members can be searched and filtered by various criteria
Member profiles can be updated or archived as needed
Member data can be exported for reporting purposes
Event Management Flow
Church events are created with details including date, time, location, and type
Members can register to attend events
Attendance is tracked through check-in functionality
Event attendance reports can be generated
Calendar view provides a visual representation of upcoming events
Prayer Ministry Flow
Members can submit prayer requests through the prayer wall
Private prayer requests are only visible to administrators
Other members can respond to prayer requests
Prayer requests can be categorized and tracked
Answers to prayers can be documented
Financial Management Flow
Tithes, offerings, and donations are recorded with appropriate categories
Expenses are tracked with detailed descriptions and categories
Financial reports can be generated by category or date range
Transaction history provides a comprehensive record of financial activity
Budget tracking functionality helps monitor financial health
Installation and Setup
Prerequisites
Python 3.11 or higher
PostgreSQL database
Installation Steps
Clone the repository
git clone https://github.com/wynxmedia/sawt-church-management.git
cd sawt-church-management
Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Install dependencies
pip install -r requirements.txt
Set up environment variables
export DATABASE_URL="postgresql://username:password@localhost/sawt_church"
export SESSION_SECRET="your-secret-key"  # Replace with a secure key
Initialize the database
flask db init
flask db migrate
flask db upgrade
Run the application
python main.py
Navigate to http://localhost:5000 in your web browser
Testing
The application includes comprehensive test coverage for all modules:

# Run all tests
python -m unittest discover

# Run specific test module
python -m unittest tests.test_prayer
Deployment
The application can be deployed using a WSGI server like Gunicorn:

gunicorn --bind 0.0.0.0:5000 main:app
Future Enhancements
Group management functionality
Mobile application integration
SMS notifications and reminders
Online giving integration
Attendance tracking with QR codes
Ministry team management
Resource reservation system
API for third-party integrations
License
This project is licensed under the MIT License - see the LICENSE file for details.

Contact
For support or questions, please contact GitHub user [@wynxmedia](https://github.com/wynxmedia).