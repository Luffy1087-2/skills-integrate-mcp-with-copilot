# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Teacher login for signing up and unregistering students
- Public access to activity and participant lists

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Set the teacher credentials in your environment. Do not commit credentials
   to the repository:

   ```
   export TEACHER_USERNAME=teacher
   export TEACHER_PASSWORD='use-a-strong-password'
   ```

3. Run the application from the repository root:

   ```
   uvicorn src.app:app --reload
   ```

4. Open your browser and go to:
   - Activities page: http://localhost:8000/
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

Teacher credentials are provided through environment variables and are not
stored in a checked-in JSON file. The browser keeps them only for the current
page session, so teachers need to log in again after reloading the page. Use
HTTPS whenever the app is accessible beyond local development because HTTP
Basic sends credentials with each authenticated request.

## API Endpoints

| Method | Endpoint                                                          | Description                                                    |
| ------ | ----------------------------------------------------------------- | -------------------------------------------------------------- |
| GET    | `/activities`                                                     | Public list of activities and their current participants       |
| GET    | `/auth/me`                                                        | Validate teacher credentials                                   |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Sign up a student (teacher authentication required)             |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (teacher authentication required)        |

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
