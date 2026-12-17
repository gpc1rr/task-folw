# TaskFlow Pro ✅

مدير مهام شخصي بحسابات مستخدمين: كل مستخدم يسجّل ويضيف مهامه ويتابع إنجازها، مع لوحة إحصائيات ووضع ليلي ودعم العربي والإنجليزي.

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

## ✨ المميزات

- **تسجيل ودخول** بكلمات مرور مشفّرة (`password_hash` / `password_verify`)
- **لوحة تحكم** فيها عدد المهام المنجزة والمعلقة
- **إدارة المهام:** إضافة، وتبديل الحالة بين معلّقة ومكتملة، وحذف
- **عزل البيانات:** كل مستخدم يشوف مهامه فقط
- **حماية من SQL Injection** باستخدام Prepared Statements
- **الإعدادات:** تغيير اسم المستخدم وكلمة المرور واللغة
- **وضع ليلي** و**واجهة بلغتين** (العربية / English)

## 🗄️ قاعدة البيانات

أنشئ قاعدة باسم `taskflow_db` ونفّذ:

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

## 🚀 التشغيل

1. ثبّت [XAMPP](https://www.apachefriends.org/) وشغّل Apache و MySQL.
2. انسخ مجلد `taskflow` إلى `htdocs`.
3. أنشئ قاعدة البيانات من phpMyAdmin بالأوامر أعلاه، وعدّل بيانات الاتصال في `db.php` إذا لزم.
4. افتح `http://localhost/taskflow/register.php` وسجّل حساباً.

## 📁 الملفات

| الملف | الوظيفة |
|---|---|
| `register.php` / `login.php` / `logout.php` | الحسابات والجلسات |
| `index.php` | لوحة التحكم والإحصائيات |
| `tasks.php` | قائمة المهام وإدارتها |
| `settings.php` / `change_lang.php` | الإعدادات واللغة |
| `db.php` | الاتصال بقاعدة البيانات |

---
تطوير **رغد بندر** · [GitHub](https://github.com/gpc1rr)
