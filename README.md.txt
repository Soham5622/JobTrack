# JobTrack – Smart Job Application Tracker

A responsive web application that helps students and job seekers manage their job and internship applications in one place.

## About the Project

JobTrack is designed to simplify job application management.

Users can register, log in, add job applications, track application statuses, edit records and view application statistics through a dashboard.

## Features

- User registration and login
- Secure authentication
- Add job applications
- Edit job application details
- Delete applications
- Track application status
- Search companies and job roles
- Filter applications by status
- Dashboard statistics
- Application analytics chart
- Responsive user interface
- Cloud database integration

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript | Application functionality |
| Supabase | Authentication and backend |
| PostgreSQL | Database |
| Chart.js | Data visualization |
| Git | Version control |
| GitHub | Project hosting |

## Project Structure

```text
JobTrack/
│
├── index.html
├── style.css
├── app.js
├── README.md
├── .gitignore
│
└── database/
    └── schema.sql
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/JobTrack.git
```

### 2. Open the project

Open the JobTrack folder in Visual Studio Code.

### 3. Configure Supabase

- Create a Supabase project.
- Open SQL Editor.
- Run database/schema.sql.
- Copy the Project URL.
- Copy the Publishable Key.

### 4. Configure JavaScript

Open app.js and replace:

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";

const SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";
```

with your actual Supabase project details.

### 5. Run the project

Open index.html using VS Code Live Server.

## Database Design

The applications table stores:

- Application ID
- User ID
- Company name
- Job role
- Job link
- Location
- Salary
- Application status
- Application date
- Notes
- Created date

Row Level Security ensures users can access only their own application records.

## Application Status

- Applied
- Assessment
- Interview
- Selected
- Rejected

## Future Enhancements

- Interview date reminders
- Resume upload
- Export applications to CSV
- Dark mode
- Email notifications
- Job recommendation system
- Advanced analytics

## Author

Soham Takalkar

Computer Engineering Student

## License

This project is licensed under the MIT License.