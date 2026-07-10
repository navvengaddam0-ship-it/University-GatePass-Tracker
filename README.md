<div align="center">
  <h1>🎓 University GatePass Tracker</h1>
  <p><i>A streamlined, web-based gate pass management system built with Java (JSP) and MySQL.</i></p>

  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img alt="JSP" src="https://img.shields.io/badge/JSP-007396?style=for-the-badge&logo=java&logoColor=white" />
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img alt="Apache Tomcat" src="https://img.shields.io/badge/Apache_Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black" />
</div>

<br />

## 📖 About the Project

The **University GatePass Tracker** is a comprehensive solution designed to digitize and simplify the process of issuing and managing gate passes for university students. It eliminates manual paperwork, speeds up the approval workflow, and provides a clear audit trail for security and administration.

### ✨ Key Features
- **Student Portal:** Students can easily apply for new gate passes and track their approval status in real-time.
- **Rector/Warden Dashboard:** Floor-specific rectors can review, approve, or reject student requests.
- **Admin Control Panel:** Complete oversight over the entire system, managing users, roles, and all pass records.
- **Secure Authentication:** Role-based access control (RBAC) ensures data privacy and security.

---

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing.

### Prerequisites
- **Java Development Kit (JDK)**
- **NetBeans IDE** (or your preferred Java web IDE)
- **Apache Tomcat Server**
- **MySQL Server**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/navvengaddam0-ship-it/University-GatePass-Tracker.git
   ```

2. **Database Setup**
   - Open MySQL and create a new database.
   - Import the provided SQL schema from `database/gatepass_db.sql`.

3. **Configure the Project**
   - Open the project in **NetBeans**.
   - Configure your **Apache Tomcat** server within the IDE.
   - Update the database connection credentials in the project configuration if necessary.

4. **Build and Run**
   - Build the project and deploy it to the Tomcat server.
   - The application will launch in your default web browser!

---

## 🔐 Default Login Credentials

Use the following test accounts to explore the different dashboards:

| Role | Username | Password | Access Level |
|------|-----------|-----------|--------------|
| **Admin** | `admin` | `admin123` | System-wide management |
| **Rector** | `floor3` | `rector123` | Floor-level approvals |
| **Student** | `10002` | `user123` | Personal pass requests |

---

## 📸 System Screenshots

### Login Portal
<img width="100%" alt="Login Page" src="https://github.com/user-attachments/assets/6d6c3909-ccc1-4668-83ff-0f0cfca8e15e" />

### Student Dashboard
<img width="100%" alt="Student Dashboard" src="https://github.com/user-attachments/assets/f5dd6431-3fdc-4e90-b955-b38e8bbcdd7b" />

### Admin Dashboard
<img width="100%" alt="Admin Dashboard" src="https://github.com/user-attachments/assets/d537c12c-b39a-4f34-84f6-881f7430f56a" />

---
<div align="center">
  <i>Developed with ❤️ for better university management.</i>
</div>
