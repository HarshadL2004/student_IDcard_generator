# Student ID Card Generator
A PHP and MySQL web application for managing students, teachers, and staff and generating downloadable ID cards. The dashboard supports record creation, editing, deletion, photo uploads, department assignment, and PNG export.
## Features
- User login and session-based authentication
- Separate records for students, teachers, and staff
- Add, edit, and delete member records
- Department management and department-based filtering
- Profile photo uploads
- ID card preview and PNG download using HTML2Canvas
- Responsive Bootstrap interface
## Requirements
- PHP 8.0 or later
- MySQL 5.7+ or MariaDB 10.4+
- Apache or another PHP-compatible web server
- PHP MySQLi extension
- Internet access for Bootstrap and HTML2Canvas CDN resources
## Installation
1. Clone or download this repository into your PHP web server directory:
   ```bash
   git clone https://github.com/HarshadL2004/student_IDcard_generator.git
   cd student_IDcard_generator
   ```
   For XAMPP, place the project inside `htdocs`.
2. Create a MySQL database named `ca3`.
3. Import `databaseConfig.sql` using phpMyAdmin or the MySQL CLI:
   ```bash
   mysql -u root -p ca3 < databaseConfig.sql
   ```
4. Seed the departments required by the application. Run the following SQL in phpMyAdmin or MySQL:
   ```sql
   INSERT INTO Department (DeptName) VALUES
   ('Computer Science and Engineering (CSE)'),
   ('Information Technology (IT)'),
   ('Electronics and Communication Engineering'),
   ('Electrical and Electronics Engineering (EEE)'),
   ('Mechanical Engineering (ME)'),
   ('Civil Engineering (CE)');
   ```
5. Update `database/connection.php` if your MySQL credentials differ:
   ```php
   $servername = "localhost";
   $username = "root";
   $password = "";
   $database = "ca3";
   ```
6. Start Apache and MySQL, then open:
   ```text
   http://localhost/student_IDcard_generator/
   ```
## Login
The SQL dump includes this login for local development:
| Username | Password |
| --- | --- |
| `Harsh` | `test123` |
You can add or update users in the `userTable` table.
## Usage
1. Sign in on the login page.
2. Use the add button to create a student, teacher, or staff record.
3. Enter the member details, select a department, and optionally upload a photo.
4. Edit or delete records from the dashboard actions.
5. Select the download action to open the ID card preview.
6. Choose **Generate Link**, then use the download link to save the card as a PNG.
## Database Tables
- `userTable` - dashboard login accounts
- `Department` - department names
- `Student` - student records
- `Teacher` - teacher records
- `Staff` - staff records
- `studentsDetails` - legacy student records
## Project Structure
```text
.
├── components/       # Shared HTML components and modals
├── database/         # Database connection and CRUD scripts
├── images/
│   ├── icons/        # University logo
│   └── student_images/
├── styles/           # Page and component CSS
├── databaseConfig.sql
├── index.php         # Authenticated dashboard
└── login.php         # Login page
```
## Notes
- Uploaded student photos are stored in `images/student_images/`.
- Teacher and staff update flows currently target role-specific image directories, so create `images/teacher_images/` and `images/staff_images/` if those update features are used.
- This project uses a shared database configuration and plain-text login values for local development. Use prepared statements and password hashing before deploying it to a public server.
