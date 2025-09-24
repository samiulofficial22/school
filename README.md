# School Management System

A comprehensive school management system built with Laravel and Bootstrap, featuring modern UI design and responsive layout.

## Features

### 🎓 Core Modules
- **Student Management**: Complete student profiles, enrollment tracking, and academic records
- **Teacher Management**: Teacher profiles, qualifications, schedules, and performance tracking
- **Course Management**: Create and manage courses, curriculum, and academic programs
- **Grade Management**: Track student performance, generate reports, and analyze academic progress
- **Announcements**: Communicate with students, teachers, and parents
- **Analytics & Reports**: Comprehensive reporting tools for data-driven decisions

### 🎨 Design Features
- **Modern Bootstrap 5 UI**: Clean, professional interface with gradient designs
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Role-based Access Control**: Different access levels for admin, teachers, and students
- **Interactive Dashboard**: Real-time statistics and quick actions
- **Beautiful Landing Page**: Professional marketing website with feature highlights

## Technology Stack

- **Backend**: Laravel 11.x
- **Frontend**: Bootstrap 5.3, Font Awesome 6.0
- **Database**: MySQL/PostgreSQL
- **Authentication**: Laravel Auth with role-based permissions
- **UI Framework**: Blade templates with Bootstrap components

## Installation

### Prerequisites
- PHP 8.1 or higher
- Composer
- Node.js & NPM
- MySQL/PostgreSQL
- Web server (Apache/Nginx)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd school-management-system
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install Node.js dependencies**
   ```bash
   npm install
   ```

4. **Environment setup**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Configure database**
   Update your `.env` file with database credentials:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=school_management
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

6. **Run database migrations**
   ```bash
   php artisan migrate
   ```

7. **Seed the database (optional)**
   ```bash
   php artisan db:seed
   ```

8. **Start the development server**
   ```bash
   php artisan serve
   ```

9. **Access the application**
   Open your browser and navigate to `http://localhost:8000`

## Database Schema

### Core Tables
- `users` - System users (admin, teachers, students)
- `roles` - User roles and permissions
- `students` - Student information and profiles
- `teachers` - Teacher information and qualifications
- `courses` - Course details and curriculum
- `enrollments` - Student course enrollments
- `grades` - Student grades and assessments
- `announcements` - School announcements and notices

### Key Relationships
- Users can have multiple roles (many-to-many)
- Students can enroll in multiple courses (many-to-many)
- Teachers can teach multiple courses (one-to-many)
- Grades belong to students and courses (many-to-one)

## Usage

### Admin Features
- Dashboard with statistics and recent activity
- Manage students, teachers, and courses
- View and create announcements
- Access comprehensive reports

### Teacher Features
- View assigned courses and students
- Record grades and assessments
- Create announcements for students
- Access teaching resources

### Student Features
- View enrolled courses and grades
- Access announcements and notices
- Track academic progress
- Download reports and certificates

## API Endpoints

The system provides RESTful API endpoints for all major operations:

- `GET /api/students` - List all students
- `POST /api/students` - Create new student
- `GET /api/students/{id}` - Get student details
- `PUT /api/students/{id}` - Update student
- `DELETE /api/students/{id}` - Delete student

Similar endpoints available for teachers, courses, and grades.

## Customization

### Styling
- Modify `resources/css/app.css` for custom styles
- Update Bootstrap variables in `resources/sass/_variables.scss`
- Customize the gradient colors in the CSS

### Features
- Add new modules by creating controllers, models, and views
- Extend the role system by adding new roles and permissions
- Customize the dashboard by modifying `resources/views/dashboard.blade.php`

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support and questions:
- Email: support@schoolmanagement.com
- Documentation: [Link to documentation]
- Issues: [GitHub Issues](https://github.com/your-repo/issues)

## Screenshots

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Student Management
![Student Management](screenshots/students.png)

### Public Website
![Public Website](screenshots/homepage.png)

---

**Built with ❤️ using Laravel and Bootstrap**