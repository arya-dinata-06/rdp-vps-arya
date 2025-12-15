# 💰 MoneyTracker – Personal Finance Management App

![Docker](https://img.shields.io/badge/Docker-Enabled-blue)
![PWA](https://img.shields.io/badge/PWA-Installable-success)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-teal)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**MoneyTracker** adalah aplikasi **manajemen keuangan pribadi** berbasis **Full‑Stack Web + Progressive Web App (PWA)** untuk mencatat pemasukan, pengeluaran, dan memantau kondisi keuangan secara real‑time.

Aplikasi ini mendukung **multi‑user**, aman menggunakan **JWT Authentication + Role Based Access**, dapat di‑install sebagai **aplikasi Android & Desktop (PWA)**, serta dapat dijalankan **dengan Docker maupun tanpa Docker (manual)**.

---

## ✨ Fitur Utama

### 👤 User
- Login menggunakan JWT Authentication
- Dashboard ringkasan keuangan (income, expense, balance)
- Manajemen transaksi (Create, Read, Update, Delete)
- Kategori default & kategori custom
- Statistik transaksi & breakdown per kategori
- Responsive UI (mobile & desktop)
- Progressive Web App (installable)

### 🔐 Superadmin
- Membuat user baru
- Melihat seluruh user
- Akses endpoint admin

---

## 🛠️ Teknologi

### Frontend
- React.js
- React Router
- Axios
- Tailwind CSS + shadcn/ui
- Sonner (toast notification)
- Progressive Web App (Manifest + Service Worker)
- Nginx (production static server)

### Backend
- Python FastAPI
- MongoDB (Motor Async)
- JWT Authentication
- Role‑based access control
- Password hashing (bcrypt)

### Infrastruktur
- Docker & Docker Compose
- Nginx
- Environment‑based configuration (.env)

---

## 📂 Struktur Project

```
.
├── backend
│   ├── Dockerfile
│   ├── requirements.txt
│   └── server.py
│
├── frontend
│   ├── Dockerfile
│   ├── Dockerfile.dev
│   ├── nginx.conf
│   ├── package.json
│   ├── yarn.lock
│   ├── public
│   │   ├── index.html
│   │   ├── manifest.json
│   │   ├── service-worker.js
│   │   └── icons
│   └── src
│       ├── App.js
│       ├── App.css
│       ├── index.js
│       ├── components
│       ├── pages
│       ├── hooks
│       └── lib
│
├── docker-compose.yml
├── README.md
└── tests
```

### Penjelasan Struktur
- **backend/** → Seluruh logic API (auth, users, categories, transactions)
- **frontend/** → Aplikasi React + konfigurasi PWA & Nginx
- **docker-compose.yml** → Orkestrasi frontend, backend, dan MongoDB
- **tests/** → Testing backend

---

## 🗄️ Database Schema (MongoDB)

### users
```js
{
  id: string,
  username: string,
  password_hash: string,
  role: "user" | "superadmin",
  created_at: ISODate
}
```

### categories
```js
{
  id: string,
  name: string,
  type: "income" | "expense",
  is_custom: boolean,
  user_id: string | null,
  created_at: ISODate
}
```

### transactions
```js
{
  id: string,
  user_id: string,
  type: "income" | "expense",
  category_id: string,
  category_name: string,
  amount: number,
  description: string | null,
  date: "YYYY-MM-DD",
  created_at: ISODate
}
```

---

## 🔌 API Endpoints

### 🔐 Authentication
| Method | Endpoint | Deskripsi |
|------|---------|-----------|
| POST | /api/auth/login | Login user & generate JWT |
| POST | /api/auth/register | Membuat user baru (superadmin only) |

### 👤 Users
| Method | Endpoint | Deskripsi |
|------|---------|-----------|
| GET | /api/users/me | Mengambil data user login |
| GET | /api/users | Mengambil semua user (superadmin) |

### 🗂️ Categories
| Method | Endpoint | Deskripsi |
|------|---------|-----------|
| GET | /api/categories | Ambil kategori default & custom |
| POST | /api/categories | Tambah kategori custom |

### 💸 Transactions
| Method | Endpoint | Deskripsi |
|------|---------|-----------|
| GET | /api/transactions | Ambil semua transaksi user |
| POST | /api/transactions | Tambah transaksi |
| PUT | /api/transactions/{id} | Update transaksi |
| DELETE | /api/transactions/{id} | Hapus transaksi |
| GET | /api/transactions/stats | Statistik transaksi |

### ⚙️ Utility
| Method | Endpoint | Deskripsi |
|------|---------|-----------|
| GET | /api/health | Health check API |
| GET | /api/download/source-code | Download source code (login required) |

---

## 🚀 Cara Menjalankan Aplikasi

Aplikasi dapat dijalankan **dengan Docker (disarankan)** atau **tanpa Docker (manual)**.

---

### 🐳 Menjalankan dengan Docker (Disarankan)

#### 1️⃣ Clone Repository
```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd money-app
```

#### 2️⃣ Buat file `.env` di root project
```env
MONGO_URL=mongodb://mongodb:27017
DB_NAME=money_tracker_db-up
JWT_SECRET_KEY=supersecret_change_in_prod
CORS_ORIGINS=*
REACT_APP_BACKEND_URL=http://localhost:8001
```

#### 3️⃣ Build & Run
```bash
docker compose build --no-cache
docker compose up -d
```

#### 4️⃣ Akses Aplikasi
- Frontend: http://localhost
- Backend API: http://localhost/api
- Swagger Docs: http://localhost/api/docs

**Akun Default Superadmin**
```
username: superadmin
password: admin123
```

---

### 🧑‍💻 Menjalankan Tanpa Docker (Manual)

#### Backend (FastAPI)
Buat file `backend/.env`
```env
MONGO_URL=mongodb://localhost:27017
DB_NAME=money_tracker_db
CORS_ORIGINS=*
JWT_SECRET_KEY=your-secret-key-change-in-production-use-strong-random-key
```

Jalankan backend:
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\\Scripts\\activate
pip install -r requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

Backend berjalan di:
```
http://localhost:8001
```

#### Frontend (React)
Buat file `frontend/.env`
```env
REACT_APP_BACKEND_URL=http://localhost:8001
```

Jalankan frontend:
```bash
cd frontend
npm install
npm start
```

Frontend berjalan di:
```
http://localhost:3000
```

---

## 📱 Progressive Web App (PWA)
- Installable di Android & Desktop
- Custom install button
- Service Worker auto‑update
- Online‑only (tanpa offline cache)

---

## 🔐 Keamanan
- Password hashing menggunakan bcrypt
- JWT token (expired 7 hari)
- Role‑based authorization
- CSP & PWA hardening
- Tidak menyimpan data sensitif di frontend

---

## 👨‍💻 Author
**Arya Dinata**  
🌐 https://aryadinata.my.id

---

## 📄 License
MIT License  
Copyright © 2025 Arya Dinata

