# StudyTrack-AI-based-Student-Study-Habit-Recommender


Project Overview
----------------
StudyTrack is a Django-based web application designed to help students improve their study habits with AI-powered personalized course recommendations, progress tracking, and notifications. Admins can manage students, courses, and send automated reminders.

Features
--------
- User registration and authentication
- Course enrollment and management
- Progress tracking with video and quiz completion
- AI-based course recommendations
- Personalized insights on strengths, weaknesses, and best study times
- Automated email notifications and course reminders
- Admin dashboard for student and course management

Installation
------------
Prerequisites
- Python 3.8+
- Django 4.2+
- SQLite (default) or another supported database (Postgres/MySQL)

Setup Steps
-----------
1. Clone the repository:

	git clone https://github.com/chaitanya337/StudyTrack-AI-based-Student-Study-Habit-Recommender-.git

2. Create and activate a virtual environment

	Linux / macOS:

	python3 -m venv venv
	source venv/bin/activate

	Windows (PowerShell):

	python -m venv venv
	.\venv\Scripts\Activate.ps1

	Windows (cmd.exe):

	python -m venv venv
	venv\Scripts\activate.bat

3. Install dependencies:

	pip install -r requirements.txt

4. Configure email settings

	Open `sample/settings.py` (or your project's `settings.py`) and set SMTP/email configuration. For example, to use Gmail SMTP with an app password:

	EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
	EMAIL_HOST = 'smtp.gmail.com'
	EMAIL_PORT = 587
	EMAIL_USE_TLS = True
	EMAIL_HOST_USER = 'your-email@gmail.com'
	EMAIL_HOST_PASSWORD = 'your-app-password'

	Note: Use environment variables (recommended) to avoid committing credentials.

	If you enable the tutor/chatbot feature, set your OpenAI API key in the environment (e.g. `OPENAI_API_KEY`) or a local `.env` file — do not commit the key to source control.

5. Apply migrations:

	python manage.py migrate

6. Create a superuser (optional, for admin access):

	python manage.py createsuperuser

7. Run the development server:

	python manage.py runserver

8. Open your browser at http://127.0.0.1:8000/

Usage
-----
Students can register, enroll in courses, watch videos, take quizzes, and view personalized AI insights on their dashboard.

Admins can view all student progress, send email reminders, and manage courses from the admin panel.

AI Features
-----------
- Course Recommendation: Suggests next best courses based on progress and quiz scores.
- Study Time Insight: Analyzes quiz attempt timestamps to suggest users' optimal study hours.
- Strengths & Weaknesses: Highlights student's performance across courses.
- Automated Email Reminders: Admin-triggered course completion reminders sent via email.

Contact
-------
Name: Chaitanya Vardhineedi

Email: chaitanyavardhineedi@gmail.com




