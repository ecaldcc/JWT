# API REST con Autenticación JWT - Sistema de Votación

## Descripción

API REST desarrollada con Node.js, Express.js y MongoDB que implementa autenticación mediante JSON Web Tokens (JWT). El sistema permite gestionar usuarios, campañas de votación y emisión de votos de forma segura.

**Características principales:**
-  Autenticación JWT con expiración de 30 segundos
-  Protección de endpoints mediante middleware
-  Roles de usuario (admin/voter)
-  Sistema de votación con candidatos
-  Gestión de campañas electorales

---

## URL de la API Desplegada

```
https://votacion-backend-w7t6.onrender.com
```

**Health Check:**
```
GET https://votacion-backend-w7t6.onrender.com/health
```

---

## Instalación y Ejecución Local

### Pre-requisitos

- Node.js v18 o superior
- MongoDB (local o Atlas)
- npm o yarn

### Pasos de Instalación

```bash
# 1. Clonar el repositorio
git clone <tu-repositorio>
cd backend

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales

# 4. Ejecutar seed (opcional - crear datos de prueba)
npm run seed

# 5. Iniciar servidor en modo desarrollo
npm run dev

# O en modo producción
npm start
```

El servidor estará disponible en `http://localhost:5000`

---

## Autenticación JWT

### Login

Obtener token JWT para acceder a rutas protegidas.

**Endpoint:**
```
POST /api/auth/login
```

**Headers:**
```json
{
  "Content-Type": "application/json"
}
```

**Body:**
```json
{
  "numeroColegiado": "ADMIN001",
  "dpi": "1234567890101",
  "fechaNacimiento": "1990-01-01",
  "password": "Admin123"
}
```

**Respuesta Exitosa (200):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "role": "admin",
  "name": "Administrador Sistema",
  "numeroColegiado": "ADMIN001",
  "message": "Inicio de sesión exitoso."
}
```

**Respuesta Error (401):**
```json
{
  "success": false,
  "message": "Credenciales inválidas."
}
```

**Ejemplo con cURL:**
```bash
curl -X POST https://votacion-backend-w7t6.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "numeroColegiado": "ADMIN001",
    "dpi": "1234567890101",
    "fechaNacimiento": "1990-01-01",
    "password": "Admin123"
  }'
```

**Credenciales de Prueba:**

Administrador:
- Número de Colegiado: `ADMIN001`
- DPI: `1234567890101`
- Fecha Nacimiento: `1990-01-01`
- Password: `Admin123`

Votante:
- Número de Colegiado: `ING001`
- DPI: `2345678901234`
- Fecha Nacimiento: `1995-03-15`
- Password: `Voter123`

---

## 🛡️ Rutas Protegidas (Requieren JWT)

### Middleware de Autenticación

Todas las rutas protegidas requieren un token JWT válido en el header:

```
Authorization: <token>
```

 **IMPORTANTE:** El token expira en 30 segundos. Debes obtener uno nuevo después de ese tiempo.

---

##  Endpoints de la API

### 1. Listar Todos los Usuarios (PROTEGIDO)

**Endpoint:**
```
GET /api/admin/users/voters
```

**Headers:**
```json
{
  "Authorization": "Bearer <tu_token_jwt>",
  "Content-Type": "application/json"
}
```

**Respuesta Exitosa (200):**
```json
{
  "success": true,
  "voters": [
    {
      "_id": "65abc123...",
      "numeroColegiado": "ING001",
      "nombreCompleto": "Henry Cabrera",
      "correo": "hcabrera@example.com",
      "role": "voter",
      "isActive": true,
      "createdAt": "2024-01-15T10:30:00.000Z"
    },
    {
      "_id": "65abc456...",
      "numeroColegiado": "ING002",
      "nombreCompleto": "Alvaro Gonzalez",
      "correo": "agonzalez@example.com",
      "role": "voter",
      "isActive": true,
      "createdAt": "2024-01-15T10:35:00.000Z"
    }
  ]
}
```

**Respuesta Error sin Token (401):**
```json
{
  "success": false,
  "message": "Acceso denegado. No se proporcionó token."
}
```

**Respuesta Error Token Expirado (401):**
```json
{
  "success": false,
  "message": "Token expirado. Por favor, inicia sesión nuevamente.",
  "expired": true
}
```

### 2. Actualizar Usuario por ID (PROTEGIDO)

**Endpoint:**
```
PATCH /api/admin/users/:id/toggle
```

**Headers:**
```json
{
  "Authorization": "Bearer <tu_token_jwt>",
  "Content-Type": "application/json"
}
```

**Parámetros de Ruta:**
- `id` (string): ID del usuario en MongoDB

**Body:**
```json
{
  "isActive": false
}
```

**Respuesta Exitosa (200):**
```json
{
  "success": true,
  "message": "Usuario desactivado exitosamente.",
  "user": {
    "_id": "65abc123...",
    "numeroColegiado": "ING001",
    "nombreCompleto": "Henry Cabrera",
    "correo": "hcabrera@example.com",
    "isActive": false,
    "role": "voter"
  }
}
```

**Respuesta Error Usuario No Encontrado (404):**
```json
{
  "success": false,
  "message": "Usuario no encontrado."
}
```

**Ejemplo con cURL:**
```bash
# Desactivar usuario
curl -X PATCH https://votacion-backend-w7t6.onrender.com/api/admin/users/65abc123.../toggle \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"isActive": false}'

# Activar usuario
curl -X PATCH https://votacion-backend-w7t6.onrender.com/api/admin/users/65abc123.../toggle \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"isActive": true}'
```

---

### 3. Eliminar Usuario por ID (PROTEGIDO)


**Endpoint:**
```
DELETE /api/admin/users/:id
```

**Headers:**
```json
{
  "Authorization": "Bearer <tu_token_jwt>",
  "Content-Type": "application/json"
}
```

**Parámetros de Ruta:**
- `id` (string): ID del usuario en MongoDB

**Respuesta Exitosa (200):**
```json
{
  "success": true,
  "message": "Usuario eliminado exitosamente."
}
```

---

## Verificar Token JWT

**Endpoint:**
```
GET /api/auth/verify
```

**Headers:**
```json
{
  "Authorization": "Bearer <tu_token_jwt>"
}
```

**Respuesta Exitosa (200):**
```json
{
  "success": true,
  "user": {
    "id": "65abc123...",
    "numeroColegiado": "ADMIN001",
    "nombreCompleto": "Administrador Sistema",
    "correo": "admin@colegio.gt",
    "role": "admin"
  }
}
```

---

## Otros Endpoints Disponibles

### Campañas (Requieren autenticación de votante o admin)

```
GET    /api/campaigns              - Listar todas las campañas
GET    /api/campaigns/:id          - Obtener una campaña por ID
GET    /api/campaigns/:id/voted    - Verificar si usuario ya votó
```

### Votos (Requieren autenticación de votante)

```
POST   /api/votes                  - Emitir un voto
GET    /api/votes/campaign/:id     - Obtener votos de una campaña
```

### Admin - Gestión de Campañas (Requieren autenticación de admin)

```
POST   /api/admin/campaigns                     - Crear campaña
GET    /api/admin/campaigns                     - Listar todas las campañas
PUT    /api/admin/campaigns/:id                 - Actualizar campaña
DELETE /api/admin/campaigns/:id                 - Eliminar campaña
PATCH  /api/admin/campaigns/:id/toggle          - Habilitar/deshabilitar
```

### Reportes (Requieren autenticación de admin)

```
GET    /api/admin/reports/general               - Reporte general
GET    /api/admin/reports/campaign/:id          - Reporte por campaña
```

-