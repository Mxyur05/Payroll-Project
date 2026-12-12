Employee Attendance & Payroll Management System
A web-based application for managing employee records, recording daily
attendance, processing payroll, and reviewing reports.
Overview
This internship project provides a centralized interface for employee
administration. It is built with Python, Flask, HTML, CSS, and
MySQL, and is deployed on Render with a cloud-hosted MySQL
database on Aiven.
Features
- User login and session-based access
- Employee record management
- Daily attendance recording and review
- Attendance details including date, time, status, and hours worked
- Payroll calculations and monthly payroll records
- Payslip access
- Monthly attendance and payroll reports
- Work-hour performance summaries
- Cloud deployment
Technology Stack
  Layer                Technology
  Backend              Python, Flask
Frontend             HTML, CSS, Jinja templates
Database             MySQL
Database connector   MySQL Connector/Python
Configuration        python-dotenv, environment variables
Version control      Git, GitHub
Deployment           Render
Cloud database       Aiven MySQL
Production server    Gunicorn
Main Modules
Authentication
Users sign in through the login page. Submitted credentials are checked
against user records stored in the database, and a session is maintained
after successful login.
Employee Management
Maintains employee information used by the attendance and payroll
modules.
Attendance Management
Stores employee attendance details, including date, time, status, and
hours worked. Attendance recording uses India Standard Time (IST,
UTC+05:30).
Payroll Management
Handles monthly payroll information, including: - Basic pay - Overtime
hours - Overtime pay - Total pay - Payroll month
Reports and Performance
Provides monthly attendance and payroll information. The current
performance summary is based on total recorded working hours against a
200-hour monthly benchmark.
Database Tables
  Table          Purpose
  users        Login account information and roles
employees    Employee details, pay, type, and status
attendance   Daily attendance, time, status, and hours
payroll      Monthly payroll calculations and totals

The payroll table uses an employee-and-month uniqueness rule to prevent
duplicate payroll entries for the same employee in a month.
Local Setup
Prerequisites
- Python
- MySQL Server
- Git (optional)
1. Clone the repository
git clone https://github.com/Mxyur05/Payroll-Project.git
cd Payroll-Project
2. Create and activate a virtual environment
Windows PowerShell:
python -m venv .venv
.\.venv\Scripts\Activate.ps1
3. Install dependencies
python -m pip install -r requirements.txt
4. Configure environment variables
Create a .env file in the project root:
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=your_database_name
Replace the sample values with your local MySQL settings. Do not commit
.env or publish database credentials.
5. Prepare the database
Create the database and tables required by the application. Use the
project's SQL schema or database export.
6. Run the application
python app.py
Open the local URL shown in the terminal, commonly
http://127.0.0.1:5000.
Deployment
The application is deployed on Render.

Build command:
pip install -r requirements.txt
Start command:
gunicorn app:app
The deployed application connects to Aiven MySQL using environment
variables configured in the Render service settings.
Production environment variables
Configure these in Render:
DB_HOST
DB_PORT
DB_USER
DB_PASSWORD
DB_NAME
DB_SSL_MODE
Use the actual values from your Aiven service. Never include production
credentials in this README or source control.
Dependencies
The project's requirements.txt includes:
Flask
gunicorn
mysql-connector-python
python-dotenv
Links
- GitHub: https://github.com/Mxyur05/Payroll-Project
- Live application: https://payroll-project-1-rxb1.onrender.com
The live service's availability depends on the hosting and database
services.
Security Notes
- Keep .env out of version control.
- Store database credentials in environment variables.
- Never publish database passwords, secret keys, or private connection
  details.
- Use secure password hashing before using the application with real
  employee accounts.
- Restrict employee and payroll information to authorized users.
Project Purpose
This project provided practical experience in full-stack web
development, relational database integration, authentication, attendance
tracking, payroll processing, reporting, debugging, version control, and
cloud deployment.
