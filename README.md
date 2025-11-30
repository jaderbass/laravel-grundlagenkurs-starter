# Laravel-Grundlagenkurs – Starter-Repo für Teilnehmende

Dieses Repository ist der Startpunkt für den **Laravel-Grundlagenkurs**
mit dem Beispielprojekt **campusmanager**.

🔗 **Trainerpaket:**  
https://github.com/jaderbass/laravel-grundlagenkurs-trainer

---

## 🚀 Voraussetzungen

- Ubuntu-Server-VM (24.04 LTS)  
- VS Code mit „Remote – SSH“  
- PHP, Composer, MariaDB – werden im Kurs eingerichtet  

---

## 🔧 Projekt einrichten

```bash
mkdir -p ~/laravel
cd ~/laravel
git clone <DEINE_REPO_URL> campusmanager
cd campusmanager

composer install
cp .env.example .env
php artisan key:generate
```

`.env` anpassen:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravelkurs
DB_USERNAME=laravel_kurs
DB_PASSWORD=LaraKurs!2025
```

Migrationen:

```bash
php artisan migrate
php artisan serve --host=0.0.0.0 --port=8000
```

---

## 🛠 Wichtige Artisan-Befehle

```bash
php artisan migrate
php artisan migrate:fresh --seed
php artisan config:clear
php artisan serve
```

---

## 🧪 Optional: Git benutzen

```bash
git status
git add .
git commit -m "Stand Tag X"
git push origin main
```

---

## ❓ Hilfe

- Fehlermeldung lesen  
- Trainer fragen  
- Nicht entmutigen lassen – Debugging gehört dazu!  
