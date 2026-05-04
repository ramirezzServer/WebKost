# WebKost

WebKost is a web-based application designed to help boarding house (kost) owners manage room data, tenants, and payment records in a more organized and digital way.

This project was developed as a learning and portfolio project, focusing on basic CRUD operations, data management, and simple system design for real-world use cases.

---

## About the Project

Managing a boarding house manually can lead to disorganized records, missed payments, and inefficient tracking of room availability. WebKost aims to simplify this process by providing a centralized system to:

- Manage room availability
- Store tenant data
- Record and monitor payments

This project demonstrates the implementation of a basic management system using web technologies.

---

## Features

- Room management (add, update, delete, and track availability)
- Tenant data management
- Payment recording and tracking
- Simple dashboard overview (if implemented)
- Basic CRUD functionality across core modules

---

## Tech Stack

Based on the current implementation in the repository:

- Frontend: HTML, CSS, JavaScript
- Backend: PHP (if applicable, adjust if needed)
- Database: MySQL
- Tools: Git, GitHub

> Note: Adjust this section to match your actual implementation.

---

## Installation Guide

### Prerequisites

- Web server (XAMPP, Laragon, or similar)
- PHP installed
- MySQL database
- Git

### Steps

1. Clone the repository:
```bash
git clone https://github.com/ramirezzServer/WebKost.git
cd WebKost
```

2. Move the project into your web server directory:
- For XAMPP: htdocs/
- For Laragon: www/

3. Create a database in MySQL:
- Example: webkost_db

4. Import the provided .sql file (if available) into the database

5. Configure database connection in the project (usually in a config file)

6. Run the project in your browser:
```bash
http://localhost/WebKost
```

## Usage

- Access the application through your local server
- Add rooms and define their status
- Register tenants and assign them to rooms
- Record payment transactions manually
This project is intended for basic usage and demonstration purposes.

## Project Structure

```bash
WebKost/
├── assets/          # Static files (CSS, JS, images)
├── config/          # Database configuration
├── controllers/     # Application logic
├── models/          # Database interaction
├── views/           # UI templates
├── database/        # SQL files (if available)
└── index.php        # Entry point
```
Structure may vary depending on your implementation.

## Limitations

- No authentication system (if not implemented)
- No payment gateway integration
- Limited validation and security features
- Designed primarily for learning purposes

## Future Improvements

- Add authentication and user roles
- Implement online payment integration
- Improve UI/UX design
- Add reporting and analytics features
- Enhance validation and security

## Contributing

1. Fork the repository

2. Create a new branch:
```bash
git checkout -b feature/your-feature
```

3. Commit your changes:
```bash
git commit -m "feat: add new feature"
```

4. Push to your branch:
```bash
git push origin feature/your-feature
```

5. Open a pull request

## License

This project is open-source and available under the MIT License.

## Author

ramirezzServer
GitHub: https://github.com/ramirezzServer
Project Link: https://github.com/ramirezzServer/WebKost

