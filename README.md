# TaskFlow Pro ✅

**[English](#english) · [العربية](#arabic)**

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

<a name="english"></a>
## 🇬🇧 English

A personal task manager with user accounts: each user signs up, adds tasks and tracks their progress, with a stats dashboard, dark mode and an Arabic/English interface.

### ✨ Features
- **Sign up & login** with hashed passwords (`password_hash` / `password_verify`)
- **Dashboard** showing completed and pending task counts
- **Task management:** add, toggle between Pending/Completed, and delete
- **Data isolation:** each user only sees their own tasks
- **SQL injection protection** using prepared statements
- **Settings:** change username, password and language
- **Dark mode** and **bilingual UI** (Arabic / English)

### 🚀 Run locally
1. Install [XAMPP](https://www.apachefriends.org/) and start Apache and MySQL.
2. Copy the `taskflow` folder into `htdocs`.
3. Create a database named `taskflow_db` in phpMyAdmin and run the SQL below. Update `db.php` if needed.
4. Open `http://localhost/taskflow/register.php` and create an account.

<a name="arabic"></a>
## 🇸🇦 العربية

مدير مهام شخصي بحسابات مستخدمين: كل مستخدم يسجّل ويضيف مهامه ويتابع إنجازها، مع لوحة إحصائيات ووضع ليلي ودعم العربي والإنجليزي.

### ✨ المميزات
- **تسجيل ودخول** بكلمات مرور مشفّرة
- **لوحة تحكم** فيها عدد المهام المنجزة والمعلقة
- **إدارة المهام:** إضافة، وتبديل الحالة بين معلّقة ومكتملة، وحذف
- **عزل البيانات:** كل مستخدم يشوف مهامه فقط
- **حماية من SQL Injection** باستخدام Prepared Statements
- **الإعدادات:** تغيير اسم المستخدم وكلمة المرور واللغة
- **وضع ليلي** و**واجهة بلغتين**

### 🚀 التشغيل
1. ثبّت [XAMPP](https://www.apachefriends.org/) وشغّل Apache و MySQL.
2. انسخ مجلد `taskflow` إلى `htdocs`.
3. أنشئ قاعدة باسم `taskflow_db` من phpMyAdmin ونفّذ الأوامر تحت، وعدّل `db.php` إذا لزم.
4. افتح `http://localhost/taskflow/register.php` وسجّل حساباً.

---

## 🗄️ Database · قاعدة البيانات

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);

CREATE TABLE tasks (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  task_name VARCHAR(255) NOT NULL,
  status ENUM('Pending','Completed') DEFAULT 'Pending',
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

## 📁 Files · الملفات

| File · الملف | Purpose · الوظيفة |
|---|---|
| `register.php` / `login.php` / `logout.php` | Accounts & sessions · الحسابات والجلسات |
| `index.php` | Dashboard & stats · لوحة التحكم |
| `tasks.php` | Task list · قائمة المهام |
| `settings.php` / `change_lang.php` | Settings & language · الإعدادات واللغة |
| `db.php` | Database connection · الاتصال بقاعدة البيانات |

---
Developed by **Raghad Bandar** · تطوير **رغد بندر** · [GitHub](https://github.com/gpc1rr)
