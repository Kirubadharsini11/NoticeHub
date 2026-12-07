# 📢 NoticeHub – Smart Digital Notice Board

**A Web-Based College Notice Management System**

## 1. Introduction

**NoticeHub** is a web-based digital notice board designed to modernize the traditional college announcement system. It provides a centralized platform where teachers can publish, manage, and share important college announcements digitally.

The system provides two separate roles: **Student and Teacher**. Teachers can create, update, and delete notices, while students can view announcements, search and filter notices, and mark them as read.

NoticeHub helps improve communication between teachers and students by replacing traditional physical notice boards with an organized and accessible digital platform.

## 2. Objectives

- To digitize the traditional college notice board system.
- To provide a centralized platform for college announcements.
- To simplify notice publishing and management for teachers.
- To provide students with easy access to important announcements.
- To organize notices based on categories and priority levels.
- To track whether students have read individual notices.
- To improve communication between teachers and students.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend development server and build tool |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Client-side functionality |
| Node.js | Backend runtime environment |
| Express.js | REST API development |
| SQLite | Default local database |
| MySQL | Alternative database configuration |
| JWT | Authentication and authorization |
| bcrypt.js | Password hashing |

## 4. System Architecture

NoticeHub follows a client-server architecture.

<img width="857" height="346" alt="image" src="https://github.com/user-attachments/assets/d62c66e6-b415-4115-803c-cd87fdc441ff" />

## 5. Key Features

- **Two User Roles:** Separate login and access permissions for Students and Teachers.
- **Teacher Notice Management:** Teachers can create, publish, edit, and delete notices.
- **Student Notice Feed:** Students can view available college announcements.
- **Notice Categories:** Notices can be organized according to their category.
- **Priority Levels:** Notices can be classified as Normal, Important, or Urgent.
- **Search and Filter:** Students can easily find notices using available search and filtering options.
- **Expiry Management:** Notices have expiry dates, and expired notices are excluded from the active notice feed.
- **Read/Unread Tracking:** Students can mark notices as read, and the system stores their reading status.
- **Secure Authentication:** JWT-based authentication and bcrypt.js password hashing.
- **Database Management:** Stores user information, notice details, and student read-status records.

## 6. User Roles

NoticeHub consists of two user roles:

| Role | Permissions |
|---|---|
| Student | Register, log in, view active notices, search and filter announcements, and mark notices as read. |
| Teacher | Log in, create and publish notices, edit existing notices, and delete notices. |

## 7. Working Process

1. Students and teachers register or log in to the NoticeHub platform.
2. The system authenticates users and identifies their roles.
3. Teachers access the teacher dashboard to manage announcements.
4. Teachers create notices by providing a title, description, category, priority, and expiry date.
5. Published notices become available in the student dashboard.
6. Students view, search, and filter the available announcements.
7. After viewing a notice, students can mark it as read.
8. The system stores the read status in the database.
9. Expired notices are automatically excluded from the active notice feed.

## 8. Security Considerations

- JWT-based authentication for secure user sessions.
- Password hashing using bcrypt.js.
- Role-based access control for Students and Teachers.
- Protected backend routes to prevent unauthorized operations.
- Environment variables for sensitive configuration.
- Database credentials and environment files should not be exposed in public repositories.

For production deployment, use a strong JWT secret and keep all database credentials private.

## 9. Future Enhancements

- **Department-Based Targeting:** Deliver notices to specific departments, academic years, and semesters.
- **Email Notifications:** Send email alerts when new notices are published.
- **Push Notifications:** Notify students about important announcements.
- **Deadline Reminders:** Highlight approaching deadlines and send automated reminders.
- **File Attachments:** Allow teachers to attach PDFs and other documents to notices.
- **Advanced Analytics:** Provide insights into student notice engagement and read statistics.
- **Mobile Application:** Develop a mobile application for easier access.
- **Advanced Search:** Introduce more filtering options for faster notice discovery.

## 10. Conclusion

NoticeHub provides a simple, centralized, and efficient solution for managing college announcements. With separate Student and Teacher roles, notice management, priority classification, search and filtering, and read/unread tracking, the system improves communication and makes important announcements more accessible.

