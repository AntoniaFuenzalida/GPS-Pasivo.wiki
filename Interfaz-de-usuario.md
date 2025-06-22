## 🧑‍💻 Interfaz de Usuario

### 📂 Archivos Fuente Relevantes

Este documento ofrece una visión general de los principales componentes de React orientados al usuario en el sistema de rastreo de mascotas **MascotasID**.  
Incluye la interfaz del panel para gestión de mascotas, la visualización de ubicaciones en el mapa y patrones comunes de UI usados en toda la aplicación.

- Para información sobre estructura de rutas → ver *Routing and Navigation*
- Para detalles sobre autenticación → ver *Authentication System*
- Para implementación específica de componentes → ver *UI Components*

---

### 🧩 Componentes Principales de la Interfaz

El frontend de MascotasID está compuesto por varias áreas clave de interfaz de usuario que proporcionan funcionalidades distintas para usuarios y administradores.  
Estas interfaces están construidas como **componentes funcionales de React**, utilizando hooks para el manejo de estado.

---

### 🧱 Estructura de Componentes

- **Librerías Externas**
- **Capa de Servicios**
- **Componentes Compartidos**
- **Componentes UI Principales**:
  - `UserDashboard`
  - `MapPage`
  - `AdminDashboard`
  - `Landing`
  - `AddOrEditPetModal`
  - `QrModal`
  - `CommentModal`
  - `ProtectedRoute`
  - `mascotaServices`
  - API endpoints
  - `maplibre-gl`
  - `react-icons`
  - `react-router-dom`

📄 Fuente:
- `frontend/src/pages/UserDashboard.jsx` (líneas 1–233)  
- `frontend/src/pages/MapPage.jsx` (líneas 1–425)

---

### 🖥️ Interfaz del Panel (UserDashboard)

El componente `UserDashboard` actúa como interfaz principal para los dueños de mascotas, permitiéndoles gestionar sus registros con operaciones CRUD y generación de códigos QR.

#### 🧩 Estructura del Componente

| Función               | Implementación                    | Variables de Estado                |
|----------------------|-----------------------------------|------------------------------------|
| Listado de Mascotas  | Grid con filtro de búsqueda       | `mascotas`, `busqueda`             |
| Gestión de Mascotas  | Modal para agregar/editar/borrar  | `modalVisible`, `mascotaEditando`  |
| Generación de QR     | Modal con botón de descarga       | `qrModalVisible`, `mascotaQR`      |
| Búsqueda en tiempo real | Filtro en vivo sobre resultados | `mascotasFiltradas`                |

#### 🧩 Funciones de Servicio Integradas

- `obtenerMascotasPorDueno()`
- `crearMascota()`
- `editarMascota()`
- `eliminarMascota()`

#### 🧩 Componentes Relacionados

- `AddOrEditPetModal`
- `QrModal`

El componente carga las mascotas del usuario en el mount usando:  
`obtenerMascotasPorDueno(idDueno)`  
📄 `frontend/src/pages/UserDashboard.jsx` (líneas 28–41)

Filtra las mascotas según la búsqueda:  
📄 `frontend/src/pages/UserDashboard.jsx` (líneas 44–48)

📄 Otras fuentes:
- `frontend/src/pages/UserDashboard.jsx` (líneas 14–58, 125–168)

---

### 🗺️ Interfaz de Mapa (MapPage)

El componente `MapPage` visualiza las ubicaciones de las mascotas utilizando **MapLibre GL**, mostrando el historial con marcadores interactivos y filtros.
