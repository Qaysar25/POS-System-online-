# POS System - Point of Sale

A modern, scalable Point of Sale system built with React.js, Node.js/Express, and MySQL. Designed for academic projects, real-world retail usage, and future Machine Learning integration.

![POS System](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-v20+-green.svg)
![React](https://img.shields.io/badge/React-v18+-blue.svg)
![MySQL](https://img.shields.io/badge/MySQL-v8+-orange.svg)

## 🌟 Features

### Core Modules
- **Products Management**: Full CRUD operations with categories, stock tracking, and search
- **Point of Sale**: Interactive cart interface with real-time calculations
- **Sales Tracking**: Complete transaction history with invoice details
- **Reports & Analytics**: Daily, monthly, and revenue reports with ML-ready data export

### Technical Highlights
- RESTful API architecture
- Real-time stock management
- Tax calculation (10% configurable)
- Multiple payment methods (Cash, Card, Mobile)
- Premium dark theme UI
- Responsive design

## 📁 Project Structure

```
pos system-online/
├── backend/
│   ├── config/
│   │   └── db.js              # MySQL connection pool
│   ├── controllers/
│   │   ├── productController.js
│   │   ├── salesController.js
│   │   └── reportController.js
│   ├── routes/
│   │   ├── productRoutes.js
│   │   ├── salesRoutes.js
│   │   └── reportRoutes.js
│   ├── database/
│   │   ├── schema.sql         # Database schema
│   │   └── seed.sql           # Sample data
│   ├── middleware/
│   │   └── errorHandler.js
│   ├── .env                   # Environment variables
│   ├── package.json
│   └── server.js              # Express server
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── common/
│   │   │       ├── Sidebar.jsx
│   │   │       └── Loading.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── ProductsPage.jsx
│   │   │   ├── POSPage.jsx
│   │   │   ├── SalesPage.jsx
│   │   │   └── ReportsPage.jsx
│   │   ├── services/
│   │   │   └── api.js         # Axios API service
│   │   ├── styles/
│   │   │   └── index.css      # Premium styling
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
│
└── docs/
    ├── README.md
    ├── API_DOCS.md
    └── PROJECT_REPORT.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js v20+ installed
- MySQL 8.0+ installed and running
- Git (optional)

### 1. Database Setup

```bash
# Login to MySQL
mysql -u root -p

# Run schema file
source backend/database/schema.sql

# Run seed data (optional, for testing)
source backend/database/seed.sql
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Configure environment
# Edit .env file with your MySQL credentials:
# DB_USER=root
# DB_PASSWORD=your_password
# DB_NAME=pos_db

# Start server
npm run dev
```

Backend will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend will run on `http://localhost:5173`

## 📡 API Endpoints

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get product by ID |
| POST | `/api/products` | Create product |
| PUT | `/api/products/:id` | Update product |
| DELETE | `/api/products/:id` | Delete product |
| GET | `/api/products/search?q=` | Search products |
| GET | `/api/products/categories` | Get all categories |

### Sales
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/sales` | Get all sales |
| GET | `/api/sales/:id` | Get sale by ID |
| POST | `/api/sales` | Create new sale |
| GET | `/api/sales/invoice/:invoice` | Get by invoice |

### Reports
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reports/daily?date=` | Daily report |
| GET | `/api/reports/monthly?year=&month=` | Monthly report |
| GET | `/api/reports/revenue` | Overall revenue |
| GET | `/api/reports/export-ml` | ML-ready data export |

## 🗄️ Database Schema

### Tables
- **users**: System users with roles (admin, cashier, manager)
- **products**: Product catalog with pricing and stock
- **sales**: Transaction records with totals and payment info
- **sale_items**: Individual items in each sale

### Entity Relationship
```
users (1) ──── (M) sales (1) ──── (M) sale_items (M) ──── (1) products
```

## 🎨 UI Pages

1. **Dashboard**: Revenue overview, payment methods, top customers
2. **Products**: Full CRUD with search and category filter
3. **POS**: Interactive point of sale with cart
4. **Sales History**: Transaction list with detailed view
5. **Reports**: Daily/monthly analytics with charts

## 🔧 Configuration

### Environment Variables (backend/.env)
```
PORT=5000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=pos_db
```

### Frontend API URL
Edit `frontend/src/services/api.js` or set `VITE_API_URL` environment variable.

## 📊 ML Integration Ready

The system provides ML-ready data export via `/api/reports/export-ml`:
- Daily aggregated sales data
- Product-level sales trends
- Time-series features for forecasting
- Day-of-week and seasonal patterns

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js 18, React Router, Axios |
| Backend | Node.js, Express.js |
| Database | MySQL 8 |
| Styling | Custom CSS (Dark Theme) |
| Build Tool | Vite |

## 📝 License

This project is created for academic purposes. Feel free to use and modify.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request
