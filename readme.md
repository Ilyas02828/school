🏫 School Management System

School Management System is a web-based application developed for educational institutions such as schools and colleges, built on Laravel 11.

🌐 Live Demo (Online Application)

You can access the live, working version of the application here:

🔗 Online App: https://school.asalat.co/

This demo allows you to explore the system features, user roles, and overall workflow.

### **SCREENSHOTS** 

#### **Dashboard**
<img src="https://i.ibb.co/D4T0z6T/dashboard.png" alt="dashboard" border="0">

#### **Login**
<img src="https://i.ibb.co/Rh1Bfwk/login.png" alt="login" border="0">

#### **Student Marksheet**
<img src="https://i.ibb.co/GCgv5ZR/marksheet.png" alt="marksheet" border="0">

#### **System Settings**
<img src="https://i.ibb.co/Kmrhw69/system-settings.png" alt="system-settings" border="0">

#### **Print Marksheet**
<div style="clear: both"> </div>
<img src="https://i.ibb.co/5c1GHCj/capture-20210530-115521-crop.png" alt="print-marksheet">

#### **Print Tabulation Sheet & Marksheet**
<img src="https://i.ibb.co/QmscPfn/capture-20210530-115802.png" alt="tabulation-sheet" border="0">

---

### **User Accounts**

The system provides seven different types of user accounts, each designed for a specific role within the institution:

- Administrators (Super Admin & Admin)

- Librarian

- Accountant

- Teacher

- Student

- Parent

Each account type has its own set of responsibilities and access permissions to ensure smooth and secure system operation.
---

### **Requirements**

Check Laravel 11 Requirements: [Laravel Documentation](https://laravel.com/docs/11.x)

---



---

Below is a **more detailed, simple, and non-technical explanation**, written so that **school staff, principals, teachers, and parents** can easily understand how the system works.

You can directly use this in your **project documentation / README / user manual**.

---

# 🔐 Login Information (After System Setup)

Once the system is installed and sample data is added (seeding), you can log in using the following **ready-made accounts**.
These accounts are provided only for **testing and demonstration**.

### 🔑 Default Login Accounts

| Role            | Username   | Email                                                         | Password |
| --------------- | ---------- | ------------------------------------------------------------- | -------- |
| **Super Admin** | cj         | [cj@cj.com](mailto:cj@cj.com)                                 | cj       |
| **Admin**       | admin      | [admin@admin.com](mailto:admin@admin.com)                     | cj       |
| **Teacher**     | teacher    | [teacher@teacher.com](mailto:teacher@teacher.com)             | cj       |
| **Parent**      | parent     | [parent@parent.com](mailto:parent@parent.com)                 | cj       |
| **Accountant**  | accountant | [accountant@accountant.com](mailto:accountant@accountant.com) | cj       |
| **Student**     | student    | [student@student.com](mailto:student@student.com)             | cj       |

👉 **Important:**
After first login, it is **strongly recommended** to change the passwords for security reasons.

---

# 👥 User Roles & What Each Can Do

This system is designed for **schools, colleges, and academies**.
Each user role has specific permissions so that everyone can only access what they need.

---

## 👑 SUPER ADMIN (Highest Authority)

The **Super Admin** has full control over the entire system.

### What Super Admin Can Do:

* Delete **any record** in the system (students, teachers, exams, etc.).
* Create **all types of user accounts** (Admin, Teacher, Student, Parent, Accountant, Librarian).
* Oversee and control the complete school management system.

📌 **Note:**
Only the Super Admin has the power to permanently delete records.

---

## 🛠️ ADMIN (School Management Role)

Admins assist the Super Admin in managing daily school operations.

### Admin Can:

* Manage **students, classes, and sections**.
* View and manage **student marksheets**.
* Create, edit, and manage:

  * Students
  * Teachers
  * Parents
  * Other staff accounts
* Create and manage:

  * Exams
  * Grades
  * Subjects
* Manage the **school noticeboard**.
* View notices and events in the **dashboard calendar**.
* Change **system settings**.
* Manage **fees and payments**.

📌 **Admins cannot delete everything** like Super Admin, but can manage most activities.

---

## 💰 ACCOUNTANT

The Accountant focuses only on **financial matters**.

### Accountant Can:

* Manage **student fees and payments**.
* Record paid and pending fees.
* Print **payment receipts** for parents and students.

📌 Accountants **cannot** manage students, teachers, or academic records.

---

## 📚 LIBRARIAN

The Librarian manages the **school library**.

### Librarian Can:

* Add new books to the library.
* Update book details.
* Manage book availability and status.

📌 Librarians do not have access to exams, fees, or student records.

---

## 👨‍🏫 TEACHER

Teachers manage their own academic responsibilities.

### Teacher Can:

* Manage their **assigned class or section**.
* Enter and update **exam marks** for their subjects.
* Manage class timetable **if assigned as Class Teacher**.
* Upload **study materials** (notes, PDFs, files).
* Update their **own profile**.

📌 Teachers can only access **their own subjects and classes**.

---

## 🎓 STUDENT

Students can view their academic and school information.

### Student Can:

* View teacher profiles.
* See their **class subjects**.
* Check their **marks and exam results**.
* View their **class timetable**.
* Check **fee/payment status**.
* View library books and borrowing status.
* View notices and school events in the calendar.
* Update their **own profile**.

📌 Students **cannot edit marks or payments**.

---

## 👨‍👩‍👧 PARENT

Parents can monitor their child’s academic progress.

### Parent Can:

* View teacher profiles.
* View their **child’s marksheet**.
* Download or print **PDF marksheets**.
* View their child’s **class timetable**.
* Check their child’s **fees and payments**.
* View school notices and events in the calendar.
* Update their **own profile**.

📌 Parents can only view data related to **their own child**.

---

# 🤝 Contributing

We welcome:

* Suggestions
* Feature requests
* Improvements
* Bug reports

Your feedback helps improve the system for schools and users.

---

# 📞 Contact Developer

If you need:

* Installation support
* Custom features
* Technical assistance

**Developer Contact:**
📱 Phone: **+92 333 9739504**

---

If you want, I can also:
✔ Rewrite this as a **PDF user manual**
✔ Create a **short training guide** for school staff
✔ Simplify it even more for **parents/students only**

Just tell me 👍
