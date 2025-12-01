# Panduan Perbaikan Keamanan - SQL Injection & IDOR

Dokumen ini menjelaskan **perubahan dan penambahan** yang dilakukan pada versi secure (`finprokemjar-secure`) untuk melindungi aplikasi dari kerentanan **SQL Injection** dan **IDOR (Insecure Direct Object Reference)**.

---

## Daftar Isi
1. [SQL Injection - Perbaikan](#1-sql-injection---perbaikan)
2. [IDOR - Perbaikan](#2-idor---perbaikan)
3. [Dependencies Tambahan](#3-dependencies-tambahan)
4. [Struktur File Baru](#4-struktur-file-baru)
5. [Cara Testing](#5-cara-testing)

---

## 1. SQL Injection - Perbaikan

### Kode Vulnerable (Versi Lama)

**File: `backend/controllers/authController.js`**

```javascript
exports.login = async (req, res) => {
  const { username, password } = req.body;

  try {
    // VULNERABLE: String concatenation - SQL Injection!
    const query = `SELECT * FROM users WHERE username = '${username}' AND password = '${password}'`;
    
    const result = await pool.query(query);

    if (result.rows.length > 0) {
      const user = result.rows[0];
      res.json({
        success: true,
        message: 'Login successful',
        user: {
          id: user.id,
          username: user.username,
          email: user.email,
          role: user.role
        }
      });
    } else {
      res.status(401).json({
        success: false,
        message: 'Invalid credentials'
      });
    }
  } catch (error) {
    console.error('Login error:', error);
    res.status(500).json({
      success: false,
      message: 'Server error'
    });
  }
};
```

**Masalah:**
- Input username dan password langsung digabungkan ke dalam query string
- Attacker bisa memasukkan: `admin' OR '1'='1` untuk bypass authentication
- Tidak ada validasi atau sanitasi input

---

### Kode Secure (Setelah Diperbaiki)

**File: `finprokemjar-secure/backend/controllers/authController.js`**

```javascript
const pool = require('../config/database');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

exports.login = async (req, res) => {
  const { username, password } = req.body;

  try {
    // SECURE: Parameterized query mencegah SQL Injection
    const query = `SELECT * FROM users WHERE username = $1`;
    const result = await pool.query(query, [username]);

    if (result.rows.length === 0) {
      return res.status(401).json({
        success: false,
        message: 'Invalid credentials'
      });
    }

    const user = result.rows[0];

    // SECURE: Bcrypt password comparison
    const isPasswordValid = await bcrypt.compare(password, user.password);

    if (!isPasswordValid) {
      return res.status(401).json({
        success: false,
        message: 'Invalid credentials'
      });
    }

    // SECURE: Generate JWT token untuk authentication
    const token = jwt.sign(
      { 
        id: user.id, 
        username: user.username,
        role: user.role 
      },
      process.env.JWT_SECRET || 'your-secret-key-change-in-production',
      { expiresIn: '24h' }
    );

    res.json({
      success: true,
      message: 'Login successful',
      token: token,  // Return JWT token
      user: {
        id: user.id,
        username: user.username,
        email: user.email,
        role: user.role
      }
    });
  } catch (error) {
    console.error('Login error:', error);
    res.status(500).json({
      success: false,
      message: 'Server error'
    });
  }
};
```

**Perubahan:**
1. **Parameterized Query**: Menggunakan `$1` placeholder untuk mencegah SQL injection
2. **Bcrypt**: Password di-hash dengan bcrypt, tidak plain text
3. **JWT Token**: Generate token untuk autentikasi yang aman
4. **Separation of Concerns**: Username check dan password check terpisah

---

## 2. IDOR - Perbaikan

### Kode Vulnerable (Versi Lama)

**File: `backend/controllers/userController.js`**

```javascript
// VULNERABLE: Tidak ada authorization check
exports.getUserById = async (req, res) => {
  const { id } = req.params;

  try {
    const query = `SELECT id, username, email, role, created_at FROM users WHERE id = $1`;
    const result = await pool.query(query, [id]);

    if (result.rows.length > 0) {
      // Siapa saja bisa akses data user lain!
      res.json({
        success: true,
        user: result.rows[0]
      });
    } else {
      res.status(404).json({
        success: false,
        message: 'User not found'
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Server error'
    });
  }
};

// VULNERABLE: Tidak ada authorization check
exports.updateUser = async (req, res) => {
  const { id } = req.params;
  const { email, password } = req.body;

  try {
    let query;
    let params;

    if (password) {
      // Password tidak di-hash!
      query = `UPDATE users SET email = $1, password = $2 WHERE id = $3 RETURNING id, username, email, role`;
      params = [email, password, id];
    } else {
      query = `UPDATE users SET email = $1 WHERE id = $2 RETURNING id, username, email, role`;
      params = [email, id];
    }

    const result = await pool.query(query, params);

    if (result.rows && result.rows.length > 0) {
      // Siapa saja bisa update user lain!
      res.json({
        success: true,
        message: 'Profile updated successfully',
        user: result.rows[0]
      });
    } else {
      res.status(404).json({
        success: false,
        message: 'User not found'
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Failed to update profile'
    });
  }
};
```

**Masalah:**
- User bisa akses profile user lain dengan mengganti ID di URL
- User bisa edit profile user lain
- Tidak ada pengecekan ownership
- Password tidak di-hash saat update

---

### Kode Secure (Setelah Diperbaiki)

**File: `finprokemjar-secure/backend/middleware/auth.js` (FILE BARU)**

```javascript
const jwt = require('jsonwebtoken');

// Middleware untuk verify JWT token
exports.authenticateToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN

  if (!token) {
    return res.status(401).json({
      success: false,
      message: 'Access token required'
    });
  }

  jwt.verify(token, process.env.JWT_SECRET || 'your-secret-key-change-in-production', (err, user) => {
    if (err) {
      return res.status(403).json({
        success: false,
        message: 'Invalid or expired token'
      });
    }

    req.user = user; // Simpan user info dari token
    next();
  });
};

// Middleware untuk check resource ownership (IDOR protection)
exports.authorizeUser = (req, res, next) => {
  const requestedUserId = parseInt(req.params.id);
  const authenticatedUserId = req.user.id;

  // Check apakah user mencoba akses resource milik sendiri
  if (requestedUserId !== authenticatedUserId) {
    return res.status(403).json({
      success: false,
      message: 'Access denied: You can only access your own profile'
    });
  }

  next();
};
```

**File: `finprokemjar-secure/backend/controllers/userController.js`**

```javascript
const pool = require('../config/database');
const bcrypt = require('bcrypt');

// SECURE: Dengan authentication & authorization middleware
exports.getUserById = async (req, res) => {
  const { id } = req.params;

  try {
    const query = `SELECT id, username, email, role, created_at FROM users WHERE id = $1`;
    const result = await pool.query(query, [id]);

    if (result.rows.length > 0) {
      // Hanya bisa diakses kalau sudah lolos middleware authorization
      res.json({
        success: true,
        user: result.rows[0]
      });
    } else {
      res.status(404).json({
        success: false,
        message: 'User not found'
      });
    }
  } catch (error) {
    console.error('Error fetching user:', error);
    res.status(500).json({
      success: false,
      message: 'Server error'
    });
  }
};

// SECURE: Password di-hash dengan bcrypt
exports.updateUser = async (req, res) => {
  const { id } = req.params;
  const { email, password } = req.body;

  try {
    let query;
    let params;

    if (password) {
      // Hash password dengan bcrypt sebelum disimpan
      const hashedPassword = await bcrypt.hash(password, 10);
      query = `UPDATE users SET email = $1, password = $2 WHERE id = $3 RETURNING id, username, email, role`;
      params = [email, hashedPassword, id];
    } else {
      query = `UPDATE users SET email = $1 WHERE id = $2 RETURNING id, username, email, role`;
      params = [email, id];
    }

    const result = await pool.query(query, params);

    if (result.rows && result.rows.length > 0) {
      res.json({
        success: true,
        message: 'Profile updated successfully',
        user: result.rows[0]
      });
    } else {
      res.status(404).json({
        success: false,
        message: 'User not found'
      });
    }
  } catch (error) {
    console.error('Error updating user:', error);
    res.status(500).json({
      success: false,
      message: 'Failed to update profile'
    });
  }
};
```

**File: `finprokemjar-secure/backend/routes/userRoutes.js`**

```javascript
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');
const { authenticateToken, authorizeUser } = require('../middleware/auth');

router.get('/', userController.getAllUsers);

// Protected routes dengan middleware
router.get('/:id', authenticateToken, authorizeUser, userController.getUserById);
router.put('/:id', authenticateToken, authorizeUser, userController.updateUser);

module.exports = router;
```

**Perubahan:**
1. **Middleware Authentication**: Verify JWT token sebelum akses resource
2. **Middleware Authorization**: Check ownership - user hanya bisa akses data sendiri
3. **Bcrypt Password Hash**: Password di-hash sebelum disimpan ke database
4. **Protected Routes**: Semua routes sensitif dilindungi middleware

---

## 3. Dependencies Tambahan

**File: `finprokemjar-secure/backend/package.json`**

Tambahan package yang diperlukan:

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "pg": "^8.11.3",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "bcrypt": "^5.1.1",        // BARU: Untuk hashing password
    "jsonwebtoken": "^9.0.2"   // BARU: Untuk JWT authentication
  }
}
```

**Install dependencies:**
```bash
cd finprokemjar-secure/backend
npm install bcrypt jsonwebtoken
```

---

## 4. Struktur File Baru

Perbandingan struktur file:

### Vulnerable Version
```
backend/
  ├── config/
  │   └── database.js
  ├── controllers/
  │   ├── authController.js
  │   ├── postController.js
  │   └── userController.js
  ├── routes/
  │   ├── authRoutes.js
  │   ├── postRoutes.js
  │   └── userRoutes.js
  ├── .env
  ├── package.json
  ├── server.js
  └── setup-database.js
```

### Secure Version
```
backend/
  ├── config/
  │   └── database.js
  ├── controllers/
  │   ├── authController.js      ← MODIFIED (bcrypt, JWT)
  │   ├── postController.js
  │   └── userController.js      ← MODIFIED (bcrypt)
  ├── middleware/               ← FOLDER BARU
  │   └── auth.js               ← FILE BARU (JWT verification, IDOR protection)
  ├── routes/
  │   ├── authRoutes.js
  │   ├── postRoutes.js
  │   └── userRoutes.js         ← MODIFIED (add middleware)
  ├── .env
  ├── package.json              ← MODIFIED (add bcrypt, jsonwebtoken)
  ├── server.js
  └── setup-database.js
```

---

## 5. Cara Testing

### Testing SQL Injection

**Vulnerable Version (Port 5000):**
```bash
# Login dengan SQL Injection
# Username: admin' OR '1'='1
# Password: anything

curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin'\'' OR '\''1'\''='\''1","password":"anything"}'

# Berhasil login tanpa password yang benar!
```

**Secure Version (Port 5001):**
```bash
# Coba SQL Injection yang sama
curl -X POST http://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin'\'' OR '\''1'\''='\''1","password":"anything"}'

# Gagal! Parameterized query mencegah injection
# Response: {"success":false,"message":"Invalid credentials"}
```

### Testing IDOR

**Vulnerable Version (Port 5000):**
```bash
# Login sebagai user biasa (ID 2)
# Kemudian akses profile admin (ID 1)
curl http://localhost:5000/api/users/1

# Berhasil! User biasa bisa lihat data admin
```

**Secure Version (Port 5001):**
```bash
# Login sebagai user biasa (ID 2) - dapat JWT token
TOKEN="your-jwt-token-here"

# Coba akses profile admin (ID 1) dengan token user (ID 2)
curl http://localhost:5001/api/users/1 \
  -H "Authorization: Bearer $TOKEN"

# Gagal! Middleware authorizeUser mencegah akses
# Response: {"success":false,"message":"Access denied: You can only access your own profile"}
```

### Testing Password Hashing

**Vulnerable Version:**
- Password disimpan plain text di database
- Bisa dilihat langsung di database

**Secure Version:**
- Password di-hash dengan bcrypt
- Di database terlihat: `$2b$10$abcdef...` (hash)
- Tidak bisa di-reverse engineer

---

## Ringkasan Perubahan

| Aspek | Vulnerable | Secure | File yang Diubah |
|-------|-----------|--------|------------------|
| **SQL Injection** | String concatenation | Parameterized query ($1, $2) | `authController.js` |
| **Password Storage** | Plain text | Bcrypt hash | `authController.js`, `userController.js` |
| **Authentication** | LocalStorage user object | JWT token | `authController.js` + middleware baru |
| **Authorization** | Tidak ada check | Middleware check ownership | `middleware/auth.js` (BARU) |
| **IDOR Protection** | Tidak ada | `authorizeUser` middleware | `userRoutes.js`, `middleware/auth.js` |
| **Dependencies** | Basic packages | + bcrypt, jsonwebtoken | `package.json` |

---

## Best Practices yang Diterapkan

1. **Never trust user input** - Selalu gunakan parameterized queries
2. **Hash passwords** - Gunakan bcrypt dengan salt
3. **Use JWT for authentication** - Stateless, secure, scalable
4. **Implement authorization** - Check resource ownership
5. **Principle of least privilege** - User hanya akses data sendiri
6. **Separation of concerns** - Middleware terpisah untuk auth logic
7. **Error handling** - Jangan expose error details ke client

---

## Resources

- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [OWASP IDOR](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [Bcrypt Documentation](https://www.npmjs.com/package/bcrypt)

---

**Catatan Penting:** 
- Kedua aplikasi (vulnerable dan secure) memiliki UI yang **IDENTIK**
- Perbedaan hanya di backend security implementation
- Port vulnerable: 5000 (backend), 3000 (frontend)
- Port secure: 5001 (backend), 3001 (frontend)
