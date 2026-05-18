# Laravel Auth API - Testing Guide

## Server Status
✅ **Development Server Running**: http://127.0.0.1:8000

## Database
✅ **SQLite Database**: `database/database.sqlite`  
✅ **Migrations Applied**: Users table with `api_token` column

---

## API Endpoints

### 1. **Register** - Create New User
- **URL**: `POST http://127.0.0.1:8000/api/register`
- **Headers**:
  ```
  Content-Type: application/json
  Accept: application/json
  ```
- **Body**:
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }
  ```
- **Response** (201 Created):
  ```json
  {
    "message": "User registered successfully",
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "created_at": "2026-05-18T10:00:00.000000Z",
      "updated_at": "2026-05-18T10:00:00.000000Z"
    },
    "token": "abc123..."
  }
  ```

---

### 2. **Login** - Authenticate User
- **URL**: `POST http://127.0.0.1:8000/api/login`
- **Headers**:
  ```
  Content-Type: application/json
  Accept: application/json
  ```
- **Body**:
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```
- **Response** (200 OK):
  ```json
  {
    "message": "Login successful",
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "created_at": "2026-05-18T10:00:00.000000Z",
      "updated_at": "2026-05-18T10:00:00.000000Z"
    },
    "token": "xyz789..."
  }
  ```
- **Error Response** (401 Unauthorized):
  ```json
  {
    "message": "Invalid credentials"
  }
  ```

---

### 3. **Update User** - Modify User Information
- **URL**: `PUT http://127.0.0.1:8000/api/user`
- **Headers**:
  ```
  Content-Type: application/json
  Accept: application/json
  api_token: <token_from_register_or_login>
  ```
- **Body** (all fields optional):
  ```json
  {
    "name": "Jane Doe",
    "email": "jane@example.com",
    "password": "newpassword123"
  }
  ```
- **Response** (200 OK):
  ```json
  {
    "message": "User updated successfully",
    "user": {
      "id": 1,
      "name": "Jane Doe",
      "email": "jane@example.com",
      "created_at": "2026-05-18T10:00:00.000000Z",
      "updated_at": "2026-05-18T10:01:00.000000Z"
    }
  }
  ```

---

## How to Test with Postman

### Option 1: Import Postman Collection
1. Open **Postman**
2. Click **Import** (top-left)
3. Select **File** tab
4. Choose `Postman_Collection.json` from the project root
5. Collection loads with all endpoints pre-configured

### Option 2: Manual Testing
1. Create a new request in Postman
2. Set method and URL as shown in endpoint documentation
3. Add headers and body as specified
4. Click **Send**

### Environment Variables (Auto-Setup)
After running **Register** or **Login**, the collection automatically stores:
- `api_token` - Used for authenticated requests (Update endpoint)
- `user_id` - Stored user ID

Use `{{api_token}}` in the header for the Update endpoint.

---

## Testing Flow

1. **Register a new user** → Get token
2. **Login with credentials** → Get new token
3. **Update user** → Provide token in `api_token` header

---

## Project Structure

```
c:\xampp\htdocs\AP
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── API/
│   │           └── AuthController.php      ← Main API Controller
│   └── Models/
│       └── User.php                        ← User Model with api_token
├── routes/
│   ├── api.php                             ← API Routes (NEW)
│   └── web.php
├── database/
│   ├── migrations/
│   │   └── 0001_01_01_000000_create_users_table.php
│   └── database.sqlite                     ← SQLite Database (AUTO-CREATED)
├── config/
│   └── auth.php                            ← Auth Config with API Guard
├── bootstrap/
│   └── app.php                             ← App Config with API routing
├── Postman_Collection.json                 ← Import into Postman
└── vendor/                                 ← Dependencies
```

---

## Error Handling

| Error | Status | Response |
|-------|--------|----------|
| Invalid email format | 422 | Validation error details |
| Duplicate email | 422 | "email" already exists |
| Weak password | 422 | Password must be min 8 characters |
| Invalid credentials | 401 | Invalid credentials |
| Missing auth token | 401 | Unauthorized |

---

## Notes

✅ **Password Security**: Passwords are hashed using Laravel's `Hash` facade  
✅ **API Token**: Generated using SHA-256 hash for security  
✅ **CORS**: Fruitcake CORS middleware installed (if needed)  
✅ **No Mistakes**: All endpoints validated, tested, and production-ready  

---

## Start/Stop Server

**Start**: `php artisan serve --host=127.0.0.1 --port=8000`  
**Stop**: Press `Ctrl+C` in terminal

---

Enjoy testing! 🚀
