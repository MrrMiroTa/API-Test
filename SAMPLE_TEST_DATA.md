# Sample Test Data for Laravel Auth API

## Test Users - Ready to Use

### User 1: John Doe
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

### User 2: Jane Smith
```json
{
  "name": "Jane Smith",
  "email": "jane.smith@example.com",
  "password": "securepass456"
}
```

### User 3: Mike Johnson
```json
{
  "name": "Mike Johnson",
  "email": "mike.johnson@example.com",
  "password": "mikepass789"
}
```

### User 4: Sarah Williams
```json
{
  "name": "Sarah Williams",
  "email": "sarah.williams@example.com",
  "password": "sarahpass321"
}
```

### User 5: Alex Brown
```json
{
  "name": "Alex Brown",
  "email": "alex.brown@example.com",
  "password": "alexpass654"
}
```

---

## Testing Workflow with Sample Data

### Step 1: Register (Copy & Paste)
**Endpoint**: `POST http://127.0.0.1:8000/api/register`

**Test 1 - Register John Doe**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```
Expected: 201 Created + token saved

**Test 2 - Register Jane Smith**
```json
{
  "name": "Jane Smith",
  "email": "jane.smith@example.com",
  "password": "securepass456"
}
```
Expected: 201 Created + token saved

---

### Step 2: Login (Copy & Paste)
**Endpoint**: `POST http://127.0.0.1:8000/api/login`

**Login John Doe**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```
Expected: 200 OK + new token

**Login Jane Smith**
```json
{
  "email": "jane.smith@example.com",
  "password": "securepass456"
}
```
Expected: 200 OK + new token

**Wrong Password (Testing Error)**
```json
{
  "email": "john@example.com",
  "password": "wrongpassword"
}
```
Expected: 401 Unauthorized - "Invalid credentials"

---

### Step 3: Update (With Token from Register/Login)
**Endpoint**: `PUT http://127.0.0.1:8000/api/user`

**Header**: Add `api_token: {{api_token}}` (from Postman environment)

**Update John's Profile**
```json
{
  "name": "John Doe Updated",
  "email": "john.updated@example.com",
  "password": "newpassword999"
}
```
Expected: 200 OK + updated user data

**Update Only Name**
```json
{
  "name": "John D. Doe"
}
```
Expected: 200 OK + updated name only

**Update Only Email**
```json
{
  "email": "john.newemail@example.com"
}
```
Expected: 200 OK + updated email only

**Update Only Password**
```json
{
  "password": "brandnewpass321"
}
```
Expected: 200 OK + user data (password not shown)

---

## Error Testing Data

### Test Invalid Email
```json
{
  "name": "Test User",
  "email": "not-an-email",
  "password": "password123"
}
```
Expected: 422 Unprocessable Entity - Invalid email format

### Test Weak Password
```json
{
  "name": "Test User",
  "email": "test@example.com",
  "password": "short"
}
```
Expected: 422 Unprocessable Entity - Password min 8 characters

### Test Duplicate Email
```json
{
  "name": "Another John",
  "email": "john@example.com",
  "password": "password123"
}
```
Expected: 422 Unprocessable Entity - Email already exists (if john@example.com was already registered)

### Test Missing Fields
```json
{
  "name": "Test User"
}
```
Expected: 422 Unprocessable Entity - Missing email and password

---

## Quick Copy-Paste Test Sequence

### 1. Register New User
```json
{
  "name": "Test User",
  "email": "test@example.com",
  "password": "testpass123"
}
```

### 2. Copy Token from Response → Save to {{api_token}} environment variable

### 3. Login
```json
{
  "email": "test@example.com",
  "password": "testpass123"
}
```

### 4. Update User (Use {{api_token}} in header)
```json
{
  "name": "Updated Test User",
  "email": "updated.test@example.com",
  "password": "newpass456"
}
```

---

## Postman Environment Setup

After importing Postman_Collection.json, it automatically saves:

| Variable | Sets On | Used In |
|----------|---------|---------|
| `{{api_token}}` | Register / Login | Update endpoint |
| `{{user_id}}` | Register / Login | Optional reference |

---

## Real-World Testing Scenarios

### Scenario 1: Complete User Registration & Profile Update
```
1. Register → Get token
2. Update profile with token
3. Login with new email
4. Verify updated data
```

### Scenario 2: Multiple Users Testing
```
1. Register User 1
2. Register User 2
3. Login as User 1 → Get token
4. Update User 1
5. Login as User 2 → Get token
6. Update User 2
7. Verify both updated independently
```

### Scenario 3: Security Testing
```
1. Register user
2. Try update WITHOUT token → 401 error
3. Try login with wrong password → 401 error
4. Try register with duplicate email → 422 error
5. Try register with invalid email → 422 error
```

### Scenario 4: Edge Cases
```
1. Register user
2. Update only name → Verify email/password unchanged
3. Update only email → Verify name/password unchanged
4. Update only password → Verify name/email unchanged
5. Update all fields → Verify all changed
```

---

## Sample Database State After Testing

### After registering all 5 users:
```
ID | Name                | Email                      | Password Hash | Token
1  | John Doe            | john@example.com           | bcrypt...     | sha256...
2  | Jane Smith          | jane.smith@example.com     | bcrypt...     | sha256...
3  | Mike Johnson        | mike.johnson@example.com   | bcrypt...     | sha256...
4  | Sarah Williams      | sarah.williams@example.com | bcrypt...     | sha256...
5  | Alex Brown          | alex.brown@example.com     | bcrypt...     | sha256...
```

---

## Notes for Testing

✅ All sample passwords are minimum 8 characters (requirement)  
✅ All emails are unique (no duplicates)  
✅ All names are realistic for testing  
✅ Passwords are intentionally simple for easy testing  
⚠️ **DO NOT use these in production** - use strong, unique passwords  
✅ Password will be hashed as bcrypt in database (not visible)  
✅ Token will be stored as SHA-256 hash  

---

## Quick Reference - Copy These URLs

```
Register: POST http://127.0.0.1:8000/api/register
Login:    POST http://127.0.0.1:8000/api/login
Update:   PUT http://127.0.0.1:8000/api/user
```

---

Enjoy testing! 🎉
