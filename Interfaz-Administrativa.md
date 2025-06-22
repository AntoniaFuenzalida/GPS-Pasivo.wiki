## 🛠️ Interfaz Administrativa

### 🎯 Propósito y Alcance

La interfaz administrativa proporciona a los administradores del sistema herramientas completas para gestionar usuarios, mascotas y estadísticas del sistema dentro de la plataforma **MascotasID**.  
Incluye paneles para el monitoreo de actividad, gestión de cuentas de usuario y administración de registros de mascotas.

- Para las funcionalidades dirigidas al usuario final, consulta *Interfaz de Usuario*.  
- Para los detalles de implementación del backend, revisa *API Controllers*.

---

### 🧩 Componentes Principales de la Interfaz Admin

| Componente        | Propósito                                         | Ruta                |
|-------------------|---------------------------------------------------|---------------------|
| `AdminDashboard`  | Visualización de estadísticas del sistema         | `/admin/dashboard`  |
| `AdminUsuarios`   | Gestión y CRUD de cuentas de usuario              | `/admin/usuarios`   |
| `AdminMascotas`   | Administración de registros de mascotas           | `/admin/mascotas`   |

#### Arquitectura de Componentes

- **Componentes UI**
- **Visualización de Datos**
- **Conexión con API Backend**

Componentes involucrados:

- `AdminDashboard.jsx`
- `AdminUsuarios.jsx`
- `AdminMascotas.jsx`

Endpoints utilizados:

- `/api/estadisticas/totales`
- `/api/users`
- `/api/update`
- `/api/mascotas`
- `/api/mascotas/dueno/:id`

Librerías clave:

- `recharts`  
- `BarChart`, `PieChart`  
- Filtros de búsqueda  
- Modales  
- Tablas de datos

📄 Fuentes:
- `frontend/src/pages/AdminDashboard.jsx` (1–154)  
- `frontend/src/pages/AdminUsuarios.jsx` (1–366)  
- `frontend/src/pages/AdminMascotas.jsx` (1–114)

---

### 📊 Panel de Estadísticas (AdminDashboard)

El componente `AdminDashboard` ofrece visualizaciones y métricas generales sobre la actividad en la plataforma.

#### 🧪 Flujo de Gestión de Datos

- Endpoints del backend utilizados:
  - `/api/users`
  - `/api/users/:id`
  - `/api/update`
  - `/api/mascotas/dueno/:id`

- Estado del componente `AdminUsuarios`:
  - `usuarios[]`: lista de usuarios
  - `busqueda`: texto del filtro de búsqueda
  - `selectedUser`: usuario seleccionado para edición o eliminación
  - `editForm`: estructura del formulario editable

📄 Fuentes adicionales:
- `frontend/src/pages/AdminUsuarios.jsx`  
  - Líneas 8–12: estado inicial
  - Líneas 24–35: búsqueda y selección
  - Líneas 166–194: funciones de edición
  - Líneas 267–333: modales

---

#### 🔍 Operaciones de Gestión

- Filtro por nombre, tipo, raza o nombre del dueño
- Visualización de mascotas en tabla con acciones
- Funcionalidades implementadas:
  - `obtenerMascotas()` → carga inicial
  - `eliminarMascota(id)` → elimina mascota
  - Visualización del QR (pendiente)
  - Edición (pendiente)

#### 📋 Estructura Visual de la Tabla

| Columna         | Fuente de Datos    | Lógica de Visualización             |
|------------------|--------------------|--------------------------------------|
| Nombre           | `m.nombre`         | Directo                             |
| Tipo             | `m.tipo`           | "-" si es null                      |
| Raza             | `m.raza`           | "-" si es null                      |
| Dueño            | `m.nombre_dueno`   | Directo                             |
| Fecha Registro   | `m.fecha_registro` | Formato: `toLocaleDateString()`     |

📄 Fuentes adicionales:
- `frontend/src/pages/AdminMascotas.jsx`
  - Líneas 12–22: definición de estado
  - Líneas 24–28: filtros
  - Líneas 30–38: lógica de renderizado
  - Líneas 73–106: acciones por fila

---

### 🔗 Integración con API (detallado)

#### Endpoints utilizados por componente:

- **AdminDashboard**
  - `GET /api/estadisticas/totales` → estadísticas generales

- **AdminUsuarios**
  - `GET /api/users` → obtener todos los usuarios
  - `DELETE /api/users/:id` → eliminar usuario
  - `PUT /api/update` → editar usuario
  - `GET /api/mascotas/dueno/:id` → obtener mascotas de un usuario

- **AdminMascotas**
  - Servicios encapsulados en `mascotaServices` para CRUD completo

---

### ⚠️ Manejo de Errores (común a toda la interfaz admin)

Todos los componentes utilizan `react-toastify` para mostrar mensajes amigables al usuario:

```js
import { toast } from "react-toastify";

// Éxito
toast.success("Usuario eliminado correctamente");

// Error
toast.error(err?.response?.data?.error || "Error al eliminar usuario");