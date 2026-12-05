# DolonChanpa Hall Management System

A web-based hall management system developed for **DolonChanpa Hall** at **Jatiya Kabi Kazi Nazrul Islam University (JKKNIU)** to digitize and streamline the day-to-day administrative operations of a university residential hall.

---

## 🏠 Overview

The DolonChanpa Hall Management System is a full-stack PHP/MySQL web application designed to replace the manual, paper-based hall administration process. It covers student seat management, room allocation, monthly fee tracking, employee records, hall accounts (income, expenses, donations), and resource inventory — all within a single secure admin panel.

---

## ✨ Features

### Admin Panel
- Secure admin login with MD5-hashed credentials and session management
- **Student Management** — add, update, delete student profiles with photo upload; track active and passed-out students
- **Room Allocation** — manage rooms, assign students, track seat occupancy
- **Student Fees & Payments** — record monthly hall fees, mark dues as cleared, view monthly and date-wise payment details; download payment receipts as PDF
- **Employee Management** — maintain provost, house tutors, and staff records with photos, designations, and contact information
- **Daily Accounts** — log and manage daily income and expenditure with date-wise breakdown
- **Expense Management** — add, update, delete expenses; view monthly and year-wise expense summaries
- **Donation Management** — record donations by source, month, and year; view monthly and year-wise donation summaries
- **Resource Management** — track hall inventory with incoming and outgoing resource records; view total resource stock
- **Department Management** — add, update, delete university department records
- **Account Settings** — change admin username and password

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.3+ |
| Database | MySQL (MariaDB) |
| Frontend | HTML, CSS, Bootstrap 4 |
| JavaScript | jQuery, Popper.js |
| PDF | html2pdf.js |
| Icons | Font Awesome 5 |

---

## 📁 Project Structure

```
hall_management/
├── index.php                        # Entry point / redirect
├── login.php                        # Admin login
├── home.php                         # Admin dashboard
├── database_connection.php          # DB configuration
├── header.php / footer.php          # Shared layout components
├── hall_management.sql              # Full database dump
│
├── add_student.php                  # Student registration
├── student_information.php          # Student list
├── view_student_details.php         # Student profile view
├── passed_out_student.php           # Passed-out student list
└── ...                              # Update, delete, status change
│
├── student_fees.php                 # Fee entry
├── student_payment_information.php  # Payment records
├── view_payment_details.php         # PDF-ready payment detail
├── student_monthly_due.php          # Monthly due report
└── ...                              # Due clearance, monthly summary
│
├── total_room.php                   # Room list and allocation view
└── ...                              # Add, update, delete rooms
│
├── employee_information.php         # Staff list
├── view_employee_details.php        # Staff profile
└── ...                              # Add, update, delete staff
│
├── daily_account.php                # Daily account overview
├── expense_information.php          # Expense list
├── donation_information.php         # Donation list
└── ...                              # Monthly and year-wise summaries
│
├── total_resource.php               # Inventory overview
├── incoming_resource_information.php  # Incoming resource records
├── outgoing_resource_information.php  # Outgoing resource records
└── ...                              # Add, update, delete resources
│
├── view_department_information.php  # Department list
└── ...                              # Add, update, delete departments
│
├── css/                             # Stylesheets (Bootstrap, Font Awesome)
├── js/                              # JavaScript libraries
├── images/                          # Static images
├── student_image/                   # Uploaded student photos
└── employee_image/                  # Uploaded employee photos
```

---

## ⚙️ Local Setup

### Prerequisites
- PHP 7.3+ (tested on PHP 7.3 / MariaDB 10.4)
- MySQL or MariaDB
- Apache (XAMPP/WAMP/LAMP) or PHP's built-in server

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/RejwanAhmed/hall_management.git
cd hall_management
```

**2. Set up the database**

Import `hall_management.sql` into your MySQL server:

```bash
mysql -u root -p < hall_management.sql
```

**3. Configure database connection**

Update `database_connection.php`:

```php
<?php
    $conn = mysqli_connect("localhost", "your_db_user", "your_db_password", "hall_management");
?>
```

**4. Run the project**

```bash
php -S localhost:8080
```

**5. Open in browser**

| Panel | URL |
|---|---|
| Admin Login | http://localhost:8080/login.php |
| Dashboard | http://localhost:8080/home.php |

**Default Admin Credentials**

| Field | Value |
|---|---|
| Username | `jkkniu` |
| Password | `12345` |

---

## 👨‍💻 Developer

**Rejwan Ahmed**
- GitHub: [@RejwanAhmed](https://github.com/RejwanAhmed)

---

## 📄 License

This project is intended for academic and institutional use. All rights reserved.
