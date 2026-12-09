# 🌐 ChronoLock — PHP REST API & Admin Dashboard

![PHP](https://img.shields.io/badge/PHP-PDO-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Relational_DB-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![REST API](https://img.shields.io/badge/API-JSON_REST-0F172A?style=flat-square)

> **EN:** PHP (PDO) REST API backend and Bootstrap 5 web admin dashboard powering the [ChronoLock Android](https://github.com/dirganozan/ChronoLock-Android) Time Capsule app, featuring bcrypt authentication, prepared-statement SQLi protection, and real-time capsule metrics.

**ChronoLock** mobil uygulamasının tüm veri akışını, kimlik doğrulamasını ve yönetimini sağlayan arka plan (backend) katmanıdır. Proje, Android istemcisi için JSON tabanlı bir **REST API** sunarken sistem yöneticileri için de **Bootstrap 5** tabanlı bir **Web Yönetim Paneli** (`dashboard.php`) içerir.

🔗 **Android Uygulama Reposu:** [dirganozan/ChronoLock-Android](https://github.com/dirganozan/ChronoLock-Android)

---

## 📌 Öne Çıkan Özellikler / Key Features

- **Güvenli Şifreleme:** Kullanıcı parolaları düz metin olarak saklanmaz; PHP `password_hash()` (bcrypt) ile güvenli biçimde şifrelenir.
- **SQL Injection & XSS Koruması:** Tüm veritabanı sorguları **PDO Prepared Statements** ile çalıştırılır; yönetim paneli çıktıları `htmlspecialchars()` ile filtrelenir.
- **Dinamik Yönetim Paneli (`dashboard.php`):** Toplam kullanıcı, toplam kapsül ve açılma zamanı gelmiş kapsül sayıları SQL toplama (aggregate) sorgularıyla anlık hesaplanır.
- **Sunucu Saati Bazlı Zaman Süzgeci:** Kapsüllerin açılma durumu sunucu tarihi (`date('Y-m-d')`) ile eş zamanlı değerlendirilir.

---

## 🔌 REST API Uç Noktaları / Endpoints

| Yöntem | Uç Nokta | Parametreler (`FormUrlEncoded`) | Açıklama |
| :---: | :--- | :--- | :--- |
| `POST` | `register.php` | `username`, `email`, `password` | Yeni kullanıcı kaydı oluşturur |
| `POST` | `login.php` | `username`, `password` | Kullanıcı girişi yapar ve kimlik doğrulama yanıtı döner |
| `POST` | `get_capsules.php` | `user_id` | Kullanıcıya ait tüm zaman kapsüllerini listeler |
| `POST` | `add_capsule.php` | `user_id`, `title`, `message`, `unlock_date` | Yeni bir zaman kapsülü kaydeder |
| `GET` | `dashboard.php` | — | Bootstrap 5 tabanlı web yönetim paneli |

---

## 🗄️ Veritabanı Şeması / Database Schema (MySQL)

Proje birbiriyle ilişkili iki temel tablodan oluşur:

- **`users`**: `id`, `username`, `password`, `created_at`
- **`capsules`**: `id`, `user_id` *(Foreign Key → `users.id`)*, `title`, `message`, `unlock_date`, `is_opened`, `created_at`

---

## 🚀 Kurulum / Local Setup

1. **Depoyu sunucu kök dizinine klonlayın** (örn. XAMPP `htdocs/` veya Laragon `www/`):
   ```bash
   git clone https://github.com/dirganozan/ChronoLock-Backend-Web.git
   ```
2. **MySQL veritabanını oluşturun** ve yukarıdaki `users` ile `capsules` tablolarını tanımlayın.
3. **Veritabanı bağlantısını yapılandırın:**
   `db.php` dosyasında sunucu adı, veritabanı adı, kullanıcı adı ve şifre bilgilerinizi güncelleyin.
4. **Çalıştırın:**
   Apache & MySQL servislerini başlatın; admin paneline `http://localhost/ChronoLock-Backend-Web/dashboard.php` üzerinden erişebilirsiniz.

---

## 👨‍💻 Geliştirici / Developer

**Dırgan Özan** — [GitHub](https://github.com/dirganozan) · [Portfolio](https://dirganozan-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/d%C4%B1rgan-%C3%B6zan-45082435b)
