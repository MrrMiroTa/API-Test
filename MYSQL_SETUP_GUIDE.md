# MySQL Setup Guide for Laravel API with XAMPP

## Step 1: Start XAMPP MySQL Service

**Option A: Using XAMPP Control Panel (Recommended)**
1. Open **XAMPP Control Panel** (`C:\xampp\xampp-control.exe`)
2. Find **MySQL** in the list
3. Click **Start** button next to MySQL
4. Wait until status shows "Running" (green indicator)

**Option B: Using Command Line**
```bash
cd C:\xampp\mysql\bin
mysqld --console
```

---

## Step 2: Create Database

Run this command to create the Laravel database:

```bash
C:\xampp\mysql\bin\mysql -u root -e "CREATE DATABASE laravelap DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

**To verify database was created:**
```bash
C:\xampp\mysql\bin\mysql -u root -e "SHOW DATABASES;"
```

You should see `laravelap` in the list.

---

## Step 3: Update .env File

Update your `.env` file with MySQL credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravelap
DB_USERNAME=root
DB_PASSWORD=
```

**Current values in your .env:**
- **DB_HOST**: 127.0.0.1 ✅
- **DB_PORT**: 3306 ✅
- **DB_DATABASE**: laravelap ✅
- **DB_USERNAME**: root ✅
- **DB_PASSWORD**: (empty - default) ✅

---

## Step 4: Run Migrations

```bash
cd C:\xampp\htdocs\AP
php artisan migrate
```

Expected output:
```
INFO  Running migrations.

0001_01_01_000000_create_users_table .......................... 15.23ms DONE
0001_01_01_000001_create_cache_table .......................... 8.10ms DONE
0001_01_01_000002_create_jobs_table ........................... 12.45ms DONE
```

---

## Step 5: Test MySQL Connection

```bash
cd C:\xampp\htdocs\AP
php artisan tinker
> DB::connection()->getPdo();
=> PDOConnection {...}
```

If you see `PDOConnection`, MySQL is connected! ✅

---

## Troubleshooting

### Error: "Can't connect to MySQL server on 'localhost' (10061)"
**Solution**: MySQL is not running
1. Open XAMPP Control Panel
2. Click **Start** for MySQL
3. Wait 5-10 seconds for it to fully start
4. Try migrations again

### Error: "Access denied for user 'root'@'localhost'"
**Solution**: MySQL password is set (you left it empty, so this shouldn't happen)
1. Update `.env` with correct password
2. Or reset MySQL root password (see Reset Password section below)

### Error: "Unknown database 'laravelap'"
**Solution**: Database not created yet
1. Run: `mysql -u root -e "CREATE DATABASE laravelap;"`
2. Then run migrations again

### Error: "Table 'laravelap.migrations' doesn't exist"
**Solution**: Normal - just run migrations
```bash
php artisan migrate
```

---

## Verify MySQL Connection

### Using Command Line
```bash
C:\xampp\mysql\bin\mysql -u root
```
You should see the MySQL prompt: `mysql>`

### Using Laravel Tinker
```bash
php artisan tinker
> DB::connection()->getPdo();
```

### Check Database Contents
```bash
C:\xampp\mysql\bin\mysql -u root laravelap -e "SHOW TABLES;"
```

---

## Reset MySQL Root Password (If Needed)

1. Stop MySQL (XAMPP Control Panel → Stop MySQL)
2. Run:
```bash
C:\xampp\mysql\bin\mysqld --skip-grant-tables
```
3. In another terminal:
```bash
C:\xampp\mysql\bin\mysql -u root mysql -e "FLUSH PRIVILEGES; ALTER USER 'root'@'localhost' IDENTIFIED BY '';"
```
4. Kill the mysqld process and restart normally

---

## phpMyAdmin (GUI for MySQL)

Access via browser after starting MySQL and Apache:
```
http://localhost/phpmyadmin
```

**Login:**
- Username: `root`
- Password: (leave empty)

---

## API Testing with MySQL

Once MySQL is connected:

1. **Test Register**: `POST http://127.0.0.1:8000/api/register`
2. **Test Login**: `POST http://127.0.0.1:8000/api/login`
3. **Test Update**: `PUT http://127.0.0.1:8000/api/user`

All data will be stored in MySQL database!

---

## Verify Data in MySQL

```bash
C:\xampp\mysql\bin\mysql -u root laravelap -e "SELECT id, name, email, created_at FROM users;"
```

---

## Useful Commands

```bash
# View all databases
mysql -u root -e "SHOW DATABASES;"

# View all tables in laravelap
mysql -u root laravelap -e "SHOW TABLES;"

# View users table structure
mysql -u root laravelap -e "DESC users;"

# View all users
mysql -u root laravelap -e "SELECT * FROM users;"

# Fresh migrations (WARNING: Deletes all data)
php artisan migrate:fresh

# Rollback last migration
php artisan migrate:rollback

# Check migration status
php artisan migrate:status
```

---

## Final Checklist

- [ ] MySQL started in XAMPP Control Panel
- [ ] Database `laravelap` created
- [ ] .env updated with MySQL settings
- [ ] Migrations ran successfully
- [ ] Data showing in phpMyAdmin
- [ ] API responding on http://127.0.0.1:8000

---

## Quick Start (Summary)

```bash
# 1. Start MySQL in XAMPP Control Panel

# 2. Create database
mysql -u root -e "CREATE DATABASE laravelap DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# 3. Go to Laravel project
cd C:\xampp\htdocs\AP

# 4. Run migrations
php artisan migrate

# 5. Start Laravel server (if not running)
php artisan serve --host=127.0.0.1 --port=8000
```

Done! 🎉
