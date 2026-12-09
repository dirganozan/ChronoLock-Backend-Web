# 🌐 ChronoLock — PHP REST API & Admin Dashboard

![PHP](https://img.shields.io/badge/PHP-PDO-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Relational_DB-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![REST API](https://img.shields.io/badge/API-JSON_REST-0F172A?style=flat-square)

Backend layer powering the **ChronoLock** Time Capsule mobile application. Provides a JSON **REST API** for the Android client alongside a responsive **Bootstrap 5 Web Admin Dashboard** (`dashboard.php`) for monitoring users and time capsules.

🔗 **Companion Android App:** [dirganozan/ChronoLock-Android](https://github.com/dirganozan/ChronoLock-Android)

---

## ✨ Key Features

- **Secure Password Hashing:** Passwords are never stored in plain text — all credentials are hashed with PHP's `password_hash()` (bcrypt).
- **SQL Injection & XSS Protection:** Every database query uses **PDO Prepared Statements**, and web dashboard output is escaped via `htmlspecialchars()`.
- **Real-Time Admin Metrics (`dashboard.php`):** Displays total users, total capsules, and unlocked capsule counts calculated dynamically via SQL aggregate queries.
- **Server-Time Unlock Filtering:** Evaluates capsule unlock availability against the live server date (`date('Y-m-d')`) in real time.

---

## 🔌 REST API Endpoints

| Method | Endpoint | Form Parameters (`FormUrlEncoded`) | Description |
| :---: | :--- | :--- | :--- |
| `POST` | `register.php` | `username`, `email`, `password` | Registers a new user account |
| `POST` | `login.php` | `username`, `password` | Authenticates a user and returns session payload |
| `POST` | `get_capsules.php` | `user_id` | Retrieves all time capsules belonging to a user |
| `POST` | `add_capsule.php` | `user_id`, `title`, `message`, `unlock_date` | Creates and stores a new time capsule |
| `GET` | `dashboard.php` | — | Renders the Bootstrap 5 admin dashboard |

---

## 🗄️ Database Schema (MySQL)

Two relational tables store user accounts and time capsules:

- **`users`**: `id`, `username`, `password`, `created_at`
- **`capsules`**: `id`, `user_id` *(Foreign Key → `users.id`)*, `title`, `message`, `unlock_date`, `is_opened`, `created_at`

---

## 🚀 Local Setup

1. **Clone into your web server root** (e.g., XAMPP `htdocs/` or Laragon `www/`):
   ```bash
   git clone https://github.com/dirganozan/ChronoLock-Backend-Web.git
   ```
2. **Create the MySQL database** with the `users` and `capsules` tables described above.
3. **Configure database credentials:**
   Update the host, database name, username, and password in `db.php`.
4. **Start Apache & MySQL** and visit `http://localhost/ChronoLock-Backend-Web/dashboard.php`.

---

## 👨‍💻 Developer

**Dırgan Özan** — [GitHub](https://github.com/dirganozan) · [Portfolio](https://dirganozan-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/d%C4%B1rgan-%C3%B6zan-45082435b)
