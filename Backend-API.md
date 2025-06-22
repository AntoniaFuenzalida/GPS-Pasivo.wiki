## 🧠 API Backend

### 📂 Archivos Fuente Relevantes

Este documento describe la API backend desarrollada con **Node.js/Express** que impulsa el sistema de rastreo de mascotas **MascotasID**.  
El backend proporciona endpoints RESTful para:

- Autenticación de usuarios
- Gestión de mascotas
- Rastreo de ubicaciones GPS
- Estadísticas administrativas

- Para detalles del frontend, consulta *Frontend Application*.  
- Para detalles del esquema de base de datos, consulta *Database Integration*.

---

### 🏗️ Arquitectura de la API

El backend está construido con **Express.js** y sigue una arquitectura modular basada en rutas, con controladores dedicados por dominio funcional.

#### 🧩 Componentes del Sistema

- **Express Server**
- **Capa de Base de Datos** (`db/index.js`)  
  Conexión pool con MySQL
- **Controladores** (`controllers/*`)
- **Rutas** (`routes/*`)
- **Middleware**

#### 🔧 Configuración General

- `app.js`: Archivo principal de la aplicación
- `cors()`: Habilita CORS globalmente
- `express.json()`: Parser de cuerpo de solicitud JSON

#### 📁 Estructura de Rutas

| Prefijo de Ruta         | Módulo de Ruta       | Propósito                                     |
|--------------------------|----------------------|-----------------------------------------------|
| `/api`                   | `usuarios.js`        | Autenticación y gestión de usuarios           |
| `/api/mascotas`          | `mascotas.js`        | Operaciones CRUD de mascotas                  |
| `/api/localizaciones`    | `localizacion.js`    | Rastreo de ubicaciones GPS                   |
| `/api/estadisticas`      | `estadisticas.js`    | Estadísticas y análisis administrativos       |

#### 📦 Controladores

- `usuariosController`: Lógica de usuarios
- `mascotaController`: CRUD de mascotas
- `localizacionController`: Lógica de rastreo GPS
- `estadisticasController`: Cálculo y consulta de estadísticas

#### 🗃️ Base de Datos

- Tablas principales: `Usuario`, `Mascota`, `Localizacion`  
- Conectadas a través del pool en `db/index.js`

📄 Fuentes:  
- `backend/app.js` (líneas 1–22)


### 🔁 Flujo de Procesamiento de Solicitudes

El siguiente diagrama describe cómo las solicitudes HTTP atraviesan la pila de middleware hasta llegar al controlador correspondiente. 

![image](https://github.com/user-attachments/assets/941dc3d7-8ed7-45a6-b4f3-a258d1c17b44)

### Tecnologías del Backend

- **express** 5.1.0
- **mysql2** 3.14.1
- **jsonwebtoken** 9.0.2
- **bcrypt** 5.1.1
- **cors** 2.8.5
- **dotenv** 16.5.0
- **mqtt** 5.11.1

---

### Organización de Módulos

- `app.js` → punto de entrada
- `routes/*.js` → rutas por dominio
- `controllers/*.js` → lógica de negocio
- `db/index.js` → conexión MySQL
- `middleware/authMiddleware.js` → JWT
