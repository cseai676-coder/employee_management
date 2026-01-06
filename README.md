# Student Management System

This project is a Django-based Student Management System designed to manage student records efficiently. It provides functionalities for adding, updating, and viewing student information through a user-friendly interface.

## Features

- User authentication and authorization
- CRUD operations for student records
- Admin interface for managing students
- Responsive design for various devices

## Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```
   cd student-management-system
   ```

3. Create a virtual environment:
   ```
   python -m venv venv
   ```

4. Activate the virtual environment:
   - On Windows:
     ```
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```
     source venv/bin/activate
     ```

5. Install the required packages:
   ```
   pip install -r requirements.txt
   ```

## Usage

1. Run the migrations to set up the database:
   ```
   python manage.py migrate
   ```

2. Create a superuser to access the admin interface:
   ```
   python manage.py createsuperuser
   ```

3. Start the development server:
   ```
   python manage.py runserver
   ```

4. Access the application at `http://127.0.0.1:8000/`.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.