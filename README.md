# 📢 NoticeHub – Smart Digital Notice Board

A Web-Based Notice Management System

## 1. Introduction

**NoticeHub** is a smart digital notice board developed to modernize the traditional college announcement system. It provides a centralized platform where teachers and administrators can publish, manage, and distribute important college announcements digitally.

Students receive personalized notices based on their department, academic year, and semester. The platform also provides deadline notifications and read/unread tracking to ensure that important announcements are not missed.

NoticeHub reduces dependency on physical notice boards and scattered communication channels by providing a simple, accessible, and organized digital announcement system.

## 2. Objectives

- To digitize the traditional college notice board.
- To provide centralized notice management.
- To deliver personalized announcements to students.
- To enable teachers and administrators to manage notices.
- To highlight notices with approaching deadlines.
- To track student engagement through read/unread status.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Client-side functionality |
| Node.js | Backend runtime environment |
| Express.js | REST API development |
| SQLite | Default local database |
| MySQL | Alternative database support |
| JWT | Authentication and authorization |
| bcrypt.js | Password hashing |
| npm | Package management |

## 4. System Architecture

NoticeHub follows a **three-tier architecture** consisting of the presentation layer, application layer, and database layer.

### Architecture Diagram

<img width="857" height="346" alt="image" src="https://github.com/user-attachments/assets/d62c66e6-b415-4115-803c-cd87fdc441ff" />

## 5. Key Features

- **Role-Based Access:** Separate access for students, teachers, and administrators.
- **Personalized Notice Feed:** Students receive notices according to their department, year, and semester.
- **Notice Management:** Teachers and admins can publish, edit, and delete notices.
- **Targeted Announcements:** Notices can be targeted to specific departments, academic years, and semesters.
- **Deadline Alerts:** Notices with deadlines within the next seven days are highlighted.
- **Read/Unread Tracking:** Students can mark notices as read.
- **Engagement Monitoring:** Administrators can view read and unread reach counts for active notices.
- **Secure Authentication:** JWT-based authentication and password hashing.
- **Flexible Database:** Supports SQLite and MySQL.

## 6. User Roles

| Role | Permissions |
|---|---|
| Student | View personalized notices and mark notices as read |
| Teacher | Publish, edit, and delete notices |
| Admin | Manage notices and monitor read/unread statistics |

## 7. Working Process

1. Users register and log in to the NoticeHub platform.
2. The system authenticates users and identifies their roles.
3. Teachers and administrators publish announcements.
4. Notices are assigned targeting criteria such as department, year, and semester.
5. Students receive notices matching their academic details.
6. Upcoming deadlines are highlighted automatically.
7. Students mark notices as read after viewing them.
8. Administrators monitor notice engagement through read/unread statistics.


## 8. Security Considerations

- JWT-based user authentication.
- Password hashing using bcrypt.js.
- Role-based access control.
- Restricted administrator registration.
- Environment variables for sensitive configuration.
- Database and environment files should not be exposed in public repositories.

For production deployment, configure a strong JWT secret of at least 32 characters and keep credentials private.

## 9. Future Enhancements

- Email and push notifications for new announcements.
- File and document attachments.
- Mobile application integration.
- Notice search and filtering.
- Analytics dashboard for student engagement.
- Automated reminders for approaching deadlines.

## 10. Conclusion

NoticeHub provides a centralized and efficient solution for college announcement management. By combining personalized notice distribution, role-based access, deadline alerts, and read/unread tracking, it improves communication between students, teachers, and administrators.

The project demonstrates the practical application of full-stack web development, REST APIs, authentication, and database management.


**Frontend:** React.js  
**Backend:** Node.js and Express.js  
**Database:** SQLite / MySQL
