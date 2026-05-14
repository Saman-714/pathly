# Pathly

Pathly is a Flask-based career counseling platform with separate portals for students, counselors, ambassadors, and admins. It supports student aggregate calculation, university suggestions, chat between students and counselors, counselor and ambassador approvals, and admin moderation for users, universities, and announcements.

## Features

- Student registration and login
- Counselor registration with CV upload and admin approval
- Ambassador registration and admin approval
- Admin dashboard for approving counselors, ambassadors, and universities
- Student aggregate calculator
- University suggestions based on student preferences and aggregate
- Student-counselor chat and complaint filing
- Ambassador university submission
- Admin announcements shown on the home page

## Tech Stack

- Flask
- Flask-SQLAlchemy
- Flask-Login
- SQLite for local development
- Werkzeug for password hashing and file handling

## Project Structure

- `app.py` - main Flask application, models, routes, and startup setup
- `templates/` - Jinja templates for the home page and role-based dashboards
- `static/` - CSS, JavaScript, and uploaded CV files
- `requirements.txt` - Python dependencies

## Getting Started

### Prerequisites

- Python 3.10+ recommended
- `pip`

### Installation

1. Create and activate a virtual environment if you want one.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the app:

   ```bash
   python app.py
   ```

4. Open the app in your browser:

   ```text
   http://127.0.0.1:5000
   ```

On first run, the app creates the SQLite database and seeds a default admin account if one does not already exist.

## Default Admin

The app seeds a development admin account automatically:

- Email: `admin@pathly.com`
- Password: `Admin@1234`

Change these credentials before using the project in any real environment.

## Roles And Flows

### Student

- Register and log in
- Update city and degree preferences
- Calculate aggregate using SSC, HSSC, and test scores
- View university suggestions
- Chat with approved counselors
- File complaints against counselors
- View merit list summary page

### Counselor

- Register with a CV upload
- Wait for admin approval before accessing the dashboard and chat
- Chat with students after approval

### Ambassador

- Register with pending approval
- Submit university entries for admin review

### Admin

- Review pending counselors and ambassadors
- Download counselor CVs
- Approve or reject universities
- Post announcements to the home page

## Configuration Notes

- The app uses `SECRET_KEY` from the environment when available.
- Local development uses SQLite at `pathly.db`.
- Uploaded counselor CVs are stored under `static/uploads/cvs`.
- For Vercel or similar deployments, set `DATABASE_URL` and `SECRET_KEY`, and use external storage for uploads because local filesystem storage is not persistent.

## Deployment Notes

The Flask app entry point is `app.py`. For platform deployments, ensure the environment has the required Python packages installed and the database is configured appropriately for the target platform.

## License

No license file is included in this repository.