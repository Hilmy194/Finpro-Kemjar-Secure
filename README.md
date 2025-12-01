# Secure Forum Application

Aplikasi forum yang **aman** dari kerentanan SQL Injection dan IDOR. Versi ini merupakan perbaikan dari aplikasi vulnerable yang dibuat untuk tujuan edukasi keamanan siber.

## 🔒 Fitur Keamanan

- ✅ **SQL Injection Protection** - Parameterized queries
- ✅ **IDOR Protection** - JWT authentication + authorization middleware
- ✅ **Password Security** - Bcrypt hashing dengan salt
- ✅ **Token-based Auth** - JWT dengan expiration
- ✅ **Access Control** - Users hanya bisa akses resource milik sendiri

## 🚀 Quick Start

### Backend
```bash
cd backend
npm install
node setup-database.js
node server.js
```

Server running di: `http://localhost:5001`

### Frontend
```bash
cd frontend
npm install
npm run dev
```

Frontend running di: `http://localhost:3001`

## 🔑 Test Accounts

- hilmy / hilmy123 (admin)
- andi / andi123
- dika / dika123
- aliya / aliya123
- putri / putri123
- reza / reza123

## 📚 Dokumentasi

Lihat **[SECURITY_FIXES.md](SECURITY_FIXES.md)** untuk penjelasan lengkap tentang:
- Perbaikan SQL Injection
- Perbaikan IDOR
- Implementasi JWT Authentication
- Bcrypt Password Hashing
- Perbandingan kode vulnerable vs secure

## 🛡️ Technology Stack

**Backend:**
- Node.js + Express.js
- SQLite3
- JWT (jsonwebtoken)
- Bcrypt
- CORS

**Frontend:**
- React 18
- React Router DOM
- Axios
- Tailwind CSS
- Vite

## ⚠️ Catatan

Aplikasi ini dibuat untuk tujuan edukasi. Secure version ini mendemonstrasikan best practices dalam mengamankan web application.

---

**Developed for:** Network Security Course - Penetration Testing Lab
