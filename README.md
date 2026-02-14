# 💰 Lumina Finance - Gestor Financiero Personal

> Una aplicación moderna para gestionar tus finanzas personales, presupuestos, deudas y transacciones - en Soles Peruanos.

![Status](https://img.shields.io/badge/status-activo-green?style=flat-square)
![Node](https://img.shields.io/badge/node-18%2B-blue?style=flat-square)
![Python](https://img.shields.io/badge/python-3.11-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

## 📋 Contenido

- [Características Principales](#características-principales)
- [Arquitectura](#arquitectura)
- [Stack Tecnológico](#stack-tecnológico)
- [Instalación Rápida](#instalación-rápida)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Primeros Pasos](#primeros-pasos)
- [Documentación Adicional](#documentación-adicional)

## ✨ Características Principales

### 📊 Dashboard

- Resumen de ingresos y gastos actuales
- Visualización de deudas pendientes
- Estado de presupuestos
- Gráficos y estadísticas en tiempo real

### 💳 Gestión de Transacciones

- Registrar ingresos y gastos
- Asignar categorías automáticamente
- Métodos de pago (efectivo, tarjeta de crédito)
- Historial de transacciones

### 📈 Presupuestos

- Crear límites de gastos mensuales
- Seguimiento en tiempo real vs presupuestado
- Alertas cuando se aproxime al límite
- Categorías personalizables

### 💰 Gestión de Deudas

- Registrar deudas con cuotas mensuales
- **Cronograma de pagos automático** (desde fecha inicio hasta vencimiento)
- Marcar cuotas individuales como pagadas
- Visualización de pago pendiente vs pago realizado

### 💳 Tarjetas de Crédito

- Registro de límites de crédito
- Seguimiento de uso vs disponible
- Métodos de pago por tarjeta
- Historial de transacciones

### 📋 Categorías

- Sistema de categorías predefinidas
- Asignación automática para ingresos
- Dropdown selector para gastos
- Gestión intuitiva

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────┐
│         Frontend (React + Vite)         │
│  ├─ Dashboard                           │
│  ├─ Transactions                        │
│  ├─ Debts (con cronograma)              │
│  ├─ Budgets                             │
│  ├─ Credit Cards                        │
│  └─ Reports                             │
└────────────────┬────────────────────────┘
                 │ (REST API)
┌────────────────▼────────────────────────┐
│    Backend (FastAPI + SQLAlchemy)       │
│  ├─ Authentication (JWT)                │
│  ├─ User Management                     │
│  ├─ Transaction APIs                    │
│  ├─ Budget APIs                         │
│  ├─ Debt & Payment Schedule APIs        │
│  ├─ Credit Card APIs                    │
│  └─ Category APIs                       │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│      Database (PostgreSQL)              │
│  ├─ users                               │
│  ├─ categories                          │
│  ├─ transactions                        │
│  ├─ budgets                             │
│  ├─ debts (con start_date)              │
│  ├─ debt_payments (cronograma)          │
│  └─ credit_cards                        │
└─────────────────────────────────────────┘
```

## 🛠️ Stack Tecnológico

### Frontend

- **React 19** - UI library
- **Vite 7.3** - Build tool & dev server
- **TailwindCSS 4** - Styling
- **Recharts 3.7** - Gráficos
- **Axios** - HTTP client
- **Lucide React** - Icons

### Backend

- **FastAPI 0.110** - Framework web
- **SQLAlchemy 2.0** - ORM
- **PostgreSQL 14+** - Base de datos
- **Pydantic v2** - Validación
- **JWT** - Autenticación

### DevOps

- **Docker** - Containerización
- **Docker Compose** - Orquestación

## 📦 Instalación Rápida

### Opción 1: Con Docker (Recomendado)

```bash
# Clonar repositorio
git clone https://github.com/usuario/lumina-finance.git
cd lumina-finance

# Configurar variables de entorno
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Iniciar con Docker
docker-compose up -d
```

Acceder a:

- Frontend: http://localhost:5173
- Backend API: http://localhost:8000/docs

### Opción 2: Instalación Manual

**Backend:**

```bash
cd backend
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
python run.py
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

## 📂 Estructura del Proyecto

```
lumina-finance/
├── backend/
│   ├── app/
│   │   ├── main.py              # Entrada de FastAPI
│   │   ├── core/
│   │   │   ├── config.py        # Configuración
│   │   │   └── security.py      # Autenticación JWT
│   │   ├── database/
│   │   │   ├── database.py      # Conexión BD
│   │   │   └── init_db.py       # Seed inicial
│   │   ├── models/
│   │   │   ├── user.py
│   │   │   ├── debt.py          # Deudas
│   │   │   ├── debt_payment.py  # Cronograma de pagos
│   │   │   ├── expense.py
│   │   │   ├── income.py
│   │   │   ├── budget.py
│   │   │   ├── category.py
│   │   │   └── credit_card.py
│   │   ├── routers/
│   │   │   ├── auth.py
│   │   │   ├── debts.py         # CRUD + cronograma
│   │   │   ├── budgets.py
│   │   │   ├── credit_cards.py
│   │   │   ├── categories.py
│   │   │   └── health.py
│   │   └── schemas.py           # Pydantic models
│   ├── scripts/                  # Scripts auxiliares
│   ├── requirements.txt
│   ├── run.py
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── index.css
│   │   ├── components/          # Componentes reutilizables
│   │   │   └── ui/
│   │   ├── context/
│   │   │   └── AuthContext.jsx  # Auth state
│   │   ├── layouts/
│   │   │   └── DashboardLayout.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Transactions.jsx
│   │   │   ├── Debts.jsx        # Deudas + cronograma
│   │   │   ├── Budgets.jsx
│   │   │   ├── CreditCards.jsx
│   │   │   └── Reports.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   └── hooks/
│   ├── package.json
│   ├── vite.config.js
│   └── README.md
│
├── docker-compose.yml
└── README.md (este archivo)
```

## 🚀 Primeros Pasos

### 1. Registrarse / Login

```
Email: admin@lumina.com
Contraseña: admin123
```

### 2. Agregar Transacciones

- **Ingresos**: Automáticamente asigna categoría "Salario"
- **Gastos**: Selecciona categoría del dropdown
- **Tarjeta de Crédito**: Selecciona método de pago y tarjeta

### 3. Crear Presupuesto

```
1. Ir a Presupuestos
2. "Nueva Categoría"
3. Seleccionar categoría
4. Establecer límite mensual
5. Sistema mostrará % usado vs disponible
```

### 4. Gestionar Deudas

```
1. Ir a Deudas → "Nueva Deuda"
2. Llenar:
   - Acreedor: "Banco XYZ"
   - Monto Total: 5000
   - Pago Mensual: 500 (opcional)
   - Fecha Inicio: 15/03/2026
   - Fecha Vencimiento: 15/12/2026
3. Sistema genera automáticamente:
   - 10 cuotas de S/ 500
   - Cada una con fecha de vencimiento
4. Marcar cada pago como "Pagado"
5. Dashboard actualiza saldo automáticamente
```

### 5. Tarjetas de Crédito

```
1. Ir a Tarjetas → "Nueva Tarjeta"
2. Nombre: "Visa BMI"
3. Límite: 10000
4. Al registrar gasto: Seleccionar método "Tarjeta" y la tarjeta
5. Dashboard muestra: Usado / Disponible
```

## 📊 Features Detalladas

### Cronograma de Deudas 📅

El sistema permite crear deudas con cuotas mensuales automáticas:

- **Parámetros**:
  - Fecha Inicio: Cuándo empieza a pagar
  - Fecha Vencimiento: Hasta cuándo paga
  - Cuota Mensual: Monto fijo mensual
- **Generación Automática**:
  - Crea registro para cada mes
  - Calcula 30 días entre cuotas
  - Ajusta última cuota si es necesario

- **Seguimiento**:
  - Ver todas las cuotas pendientes/pagadas
  - Marcar individualmente como pagadas
  - Sistema actualiza balance de deuda

### Presupuestos 💰

- Crear límites por categoría
- Seguimiento en tiempo real
- Gráfico visual de progreso
- Alerta cuando se acerca al límite

### Tarjetas de Crédito 💳

- Registrar límite disponible
- Asignar transacciones a tarjetas
- Visualizar uso vs disponible
- Historial de transacciones

## 🔐 Seguridad

- JWT tokens para autenticación
- Contraseñas hasheadas con bcrypt
- Validación con Pydantic
- CORS configurado
- Variables de entorno para secretos

## 📝 API Endpoints Principales

### Autenticación

```
POST   /api/v1/auth/login
POST   /api/v1/auth/register
```

### Transacciones

```
GET    /api/v1/transactions
POST   /api/v1/transactions
DELETE /api/v1/transactions/{id}
```

### Deudas

```
GET    /api/v1/debts
POST   /api/v1/debts
PATCH  /api/v1/debts/{id}
DELETE /api/v1/debts/{id}
POST   /api/v1/debts/payments/{payment_id}/mark-paid
```

### Presupuestos

```
GET    /api/v1/budgets
POST   /api/v1/budgets
PATCH  /api/v1/budgets/{id}
DELETE /api/v1/budgets/{id}
```

### Categorías

```
GET    /api/v1/categories
```

### Tarjetas

```
GET    /api/v1/credit-cards
POST   /api/v1/credit-cards
DELETE /api/v1/credit-cards/{id}
```

## 🐛 Troubleshooting

### Error: "Connection to database failed"

- Verificar que PostgreSQL está corriendo
- Ajustar credenciales en `.env`
- Revisar puerto 5432

### Frontend no carga

- Verificar que `npm run dev` está ejecutándose
- Limpiar caché: `npm cache clean --force`
- Puerto 5173 debe estar disponible

### API devuelve 401

- Token expirado: Renovar login
- Headers no incluyen `Authorization: Bearer <token>`

## 📧 Contacto

- Email: contacto@luminafinance.com
- GitHub: @lumina-finance

## 📄 Licencia

MIT License - Ver [LICENSE](LICENSE) para detalles

---

**Última actualización**: Febrero 2026  
**Versión**: 1.0.0
