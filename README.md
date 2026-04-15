# 🏦 BancoApp — Sistema Bancario Web

Aplicación bancaria full-stack con diseño minimalista.

## Stack

- **Frontend:** React 18 + Vite + React Router
- **Backend:** Node.js + Express + JWT + bcryptjs
- **Base de datos:** MySQL/MariaDB (proporcionada por el usuario)

---

## Estructura del Proyecto

```
banco-app/
├── backend/
│   ├── config/
│   │   └── db.js              # Conexión a MySQL
│   ├── controllers/
│   │   ├── authController.js   # Login, registro, perfil
│   │   ├── cuentasController.js # Consultar cuentas
│   │   └── transaccionesController.js # Depósitos, retiros, transferencias
│   ├── middleware/
│   │   └── auth.js             # JWT middleware
│   ├── models/
│   │   ├── Usuario.js
│   │   ├── Cliente.js
│   │   ├── Cuenta.js
│   │   └── Transaccion.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── cuentas.js
│   │   └── transacciones.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/         # Sidebar, Layout, Modal
│   │   ├── context/            # AuthContext
│   │   ├── pages/              # Login, Dashboard, Depositar, etc.
│   │   ├── services/           # api.js (fetch wrapper)
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css           # Sistema de diseño completo
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
└── README.md
```

---

## Cómo Correr el Proyecto

### 1. Base de datos

Importa el archivo `banco_avanzado.sql` en tu MySQL/MariaDB:

```bash
mysql -u root -p < banco_avanzado.sql
```

### 2. Backend

```bash
cd backend

# Copiar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales de BD

# Instalar dependencias
npm install

# Iniciar servidor (desarrollo)
npm run dev

# O en producción
npm start
```

El backend correrá en `http://localhost:5000`.

### 3. Frontend

```bash
cd frontend

# Instalar dependencias
npm install

# Iniciar en desarrollo
npm run dev
```

El frontend correrá en `http://localhost:3000` con proxy al backend.

---

## API Endpoints

### Auth
| Método | Ruta              | Descripción      |
|--------|-------------------|------------------|
| POST   | /api/auth/login   | Iniciar sesión   |
| POST   | /api/auth/register| Crear cuenta     |
| GET    | /api/auth/me      | Perfil actual    |

### Cuentas
| Método | Ruta              | Descripción             |
|--------|-------------------|-------------------------|
| GET    | /api/cuentas      | Listar mis cuentas      |
| GET    | /api/cuentas/:id  | Detalle de una cuenta   |

### Transacciones
| Método | Ruta                          | Descripción       |
|--------|-------------------------------|--------------------|
| POST   | /api/transacciones/depositar  | Hacer depósito     |
| POST   | /api/transacciones/retirar    | Hacer retiro       |
| POST   | /api/transacciones/transferir | Hacer transferencia|
| GET    | /api/transacciones/historial  | Ver historial      |

---

## Credenciales de Prueba

| Email                    | Password | Rol     |
|--------------------------|----------|---------|
| admin@banco.com          | password | Admin   |
| juan.perez@email.com     | password | Cliente |
| maria.garcia@email.com   | password | Cliente |
| carlos.lopez@email.com   | password | Cliente |

> Las contraseñas en la BD usan el hash bcrypt de "password".

---

## Seguridad Implementada

- Autenticación JWT con expiración configurable
- Contraseñas hasheadas con bcrypt (salt 10)
- Validación de propiedad de cuentas en cada operación
- Transacciones SQL con rollback en caso de error
- Verificación de saldo antes de retiros/transferencias
- Verificación de estado de cuenta (Activa/Bloqueada)
- CORS habilitado
- Variables de entorno para datos sensibles
