
# Course Registration Management System

## Project Description
A Django web application developed using Object Relational Mapping (ORM) to store and retrieve course registration details.

## Technologies Used
- Python
- Django
- SQLite
- HTML
- CSS

## Database Model
Table Name: CourseRegistration

Fields:
1. ID (Primary Key)
2. Student Name
3. Email
4. Course Name
5. Registration Date
6. Phone Number

## Features
- Student registration
- Display all registered students
- Search and retrieve records using Django ORM
- Django Admin management
- Store student details in SQLite database

## Installation

1. Clone the repository.
2. Create a virtual environment.
3. Install dependencies:

   pip install -r requirements.txt

4. Run migrations:

   python manage.py migrate

5. Load sample student records:

   python manage.py loaddata courses/data.json

6. Start the server:

   python manage.py runserver

7. Open http://127.0.0.1:8000/
