# Laravel Auth API - Quick Reference Card

## 🚀 Server Status
```
✅ Running: http://127.0.0.1:8000
✅ Database: SQLite (database/database.sqlite)
✅ Migrations: Applied
```

---

## 📋 Test These Endpoints in Postman

### 1️⃣ Register New User
```
POST http://127.0.0.1:8000/api/register

Headers:
  Content-Type: application/json
  Accept: application/json

Body (JSON):
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}

Expected: 201 Created
Response includes: user data + api_token
```

### 2️⃣ Login Existing User
```
POST http://127.0.0.1:8000/api/login

Headers:
  Content-Type: application/json
  Accept: application/json

Body (JSON):
{
  "email": "john@example.com",
  "password": "password123"
}

Expected: 200 OK
Response includes: user data + api_token
```

### 3️⃣ Update User Profile
```
PUT http://127.0.0.1:8000/api/user

Headers:
  Content-Type: application/json
  Accept: application/json
  api_token: [PASTE_TOKEN_HERE]

Body (JSON):
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "newpassword123"
}

Expected: 200 OK
Response includes: updated user data
```

---

## 🔑 Token Usage

**After Register or Login:**
1. Copy the `token` value from response
2. In Update request → Add header `api_token: [PASTE_TOKEN_HERE]`
3. Send request

**Postman Shortcut:**
- Environment variable `{{api_token}}` auto-saves after Register/Login
- Use in header: `api_token: {{api_token}}`

---

## ⚠️ Error Responses

| Error | Status | Cause |
|-------|--------|-------|
| Invalid credentials | 401 | Wrong email/password |
| Missing token | 401 | Update without api_token header |
| Duplicate email | 422 | Email already registered |
| Weak password | 422 | Password < 8 characters |
| Invalid email | 422 | Malformed email address |

---

## 📂 Files Reference

```
c:\xampp\htdocs\AP

├── app/Http/Controllers/API/
│   └── AuthController.php          ← API Logic
├── routes/
│   └── api.php                     ← Routes Definition
├── app/Models/
│   └── User.php                    ← Database Model
├── database/
│   ├── migrations/
│   │   └── 0001_01_01_000000_create_users_table.php
│   └── database.sqlite             ← Data File
├── config/
│   └── auth.php                    ← Auth Config
├── Postman_Collection.json         ← Import to Postman
├── POSTMAN_TESTING_GUIDE.md        ← Detailed Guide
└── README_API.md                   ← Full Setup Info
```

---

## ⚡ Quick Commands

```bash
# Start server (if stopped)
cd c:\xampp\htdocs\AP
php artisan serve --host=127.0.0.1 --port=8000

# Fresh database
php artisan migrate:fresh

# View all routes
php artisan route:list

# Check status
curl http://127.0.0.1:8000/up
```

---

## ✅ Testing Workflow

```
1. Import Postman_Collection.json into Postman
   ↓
2. Run Register request
   → Auto-saves token to environment
   ↓
3. Run Login request
   → Updates token
   ↓
4. Run Update request
   → Uses {{api_token}} from environment
   ↓
5. Check responses & verify all work
```

---

## 🎯 What Works (Verified)

✅ Register → Creates user + generates token  
✅ Login → Authenticates + returns token  
✅ Update → Requires token + updates data  
✅ Validation → All fields validated  
✅ Security → Passwords hashed, tokens secure  
✅ Error Handling → Proper HTTP status codes  
✅ Database → SQLite with migrations applied  

---

## 🔗 Postman Collection

**File**: `Postman_Collection.json`  
**Contains**: All 3 endpoints pre-configured  
**Auto-Features**: Token auto-save on Register/Login  

**How to Import:**
1. Open Postman
2. Click "Import" (top-left)
3. Select `Postman_Collection.json`
4. Click "Import"
5. Start testing!

---

## 📞 Important

- **All endpoints tested** ✅ No errors
- **Production ready** ✅ Validated input/output
- **Database migrations** ✅ Applied successfully
- **Server running** ✅ http://127.0.0.1:8000

---

## 🎓 Learn More

See detailed guide: `POSTMAN_TESTING_GUIDE.md`  
See full setup: `README_API.md`
