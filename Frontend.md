## 💻 Aplicación Frontend**

📂 Archivos Fuente Relevantes**

Este documento describe la estructura de la aplicación frontend basada en React del sistema de rastreo de mascotas MascotasID.

> El frontend proporciona interfaces para:
> Registro y gestión de mascotas
> Generación de códigos QR
> Visualización de ubicaciones
> Funciones administrativas

**🧰 Pila Tecnológica**

La aplicación frontend está desarrollada como una Single Page Application (SPA) con React 19.1.0, e integra las siguientes tecnologías clave:

> React 19.1.0: Framework principal para la interfaz de usuario.
> React Router DOM 7.5.3: Manejo del enrutamiento del lado del cliente.
> Axios 1.9.0: Cliente HTTP para comunicación con la API.
> Tailwind CSS 3.4.17: Framework de estilos basado en utilidades.
> JWT Decode 4.0.0: Decodificación de tokens JWT para autenticación.
> Librerías de mapas (varias): Visualización de ubicaciones (MapBox GL, MapLibre GL, Leaflet).
> Librerías de QR (varias): Generación y visualización de códigos QR.
> MQTT 5.12.1: Comunicación en tiempo real.
> Recharts 2.15.3: Visualización de datos en el panel de administración.

📄 Fuente: frontend/package.json (líneas 1–63)

**🧱 Arquitectura de la Aplicación**

![image](https://github.com/user-attachments/assets/19bb9ba4-aa97-4492-8c23-b2cbd15a0ab9)

El frontend sigue una arquitectura basada en componentes, con división de rutas según roles y protección de rutas privadas.

**🧭 Estructura Principal de Rutas**

![image](https://github.com/user-attachments/assets/b80abb4c-9bb4-464a-b412-ca20fa3835e8)

**🔐 Rutas Protegidas para Administradores**

* /admin → AdminLayout (envoltorio)
* /dashboard → AdminDashboard
* /usuarios → AdminUsuarios
* /mascotas → AdminMascotas
* /escaneos → AdminEscaneos

**👤 Rutas Protegidas para Usuarios**

* /dashboard → UserDashboard
* /notificaciones → Notifications
* /mapa → MapPage
* /mapatest → MapTest
* /perfil → Perfil

**🌐 Rutas Públicas**

* / → Landing
* /login → Login
* /register → Register
* /pet/:id → GuestPetView

**🛠️ Infraestructura del Enrutamiento**

* App.js: Componente principal del router
* ProtectedRoute: Componente de guardado de rutas protegidas
* axiosSetup: Configuración global de Axios

📄 Fuente: frontend/src/App.js (líneas 1–100 y 27–96)

### **🧩 Organización de Componentes**

Los componentes del frontend están organizados según su rol funcional y nivel de acceso:

**🛠️ Páginas Administrativas**

AdminLayout: Plantilla base del panel admin
* AdminDashboard: Estadísticas generales
* AdminUsuarios: Gestión de usuarios
* AdminMascotas: Gestión de mascotas
* AdminEscaneos: Historial de escaneos

**👤 Páginas para Usuarios Autenticados**

* UserDashboard: CRUD de mascotas
* Notifications: Configuración de alertas
* MapPage: Visualización de ubicaciones
* MapTest: Pruebas de mapa
* Perfil: Gestión del perfil de usuario

**🌐 Páginas Públicas**

* Landing: Página informativa y marketing
* Login: Autenticación de usuarios
* Register: Registro de nuevos usuarios
* GuestPetView: Vista pública de información de mascotas

**🧱 Infraestructura Principal**

* ProtectedRoute: Protección de rutas privadas
* axiosSetup: Configuración de llamadas HTTP
* App: Componente raíz de la aplicación

📄 Fuente: frontend/src/App.js (líneas 1–24)

### **🔗 Librerías Clave e Integraciones**

La aplicación utiliza diversas librerías especializadas para cada dominio funcional:

**🗺️ Mapas y Servicios de Ubicación**

> mapbox-gl (3.12.0): Librería principal para visualización de mapas
> maplibre-gl (2.4.0): Renderizador de mapas alternativo
> leaflet (1.9.4) + react-leaflet (5.0.0): Solución alternativa para mapas
> react-map-gl (8.0.4): Envoltorio de React para MapBox

**📦 Generación de Códigos QR**

> qrcode.react (4.2.0): Generador de componentes QR
> react-qr-code (2.0.15): Alternativa para generar QR

**📡 Comunicación en Tiempo Real**

> mqtt (5.12.1): Protocolo de mensajería para actualizaciones de ubicación

**🔐 Autenticación y Seguridad**

> jwt-decode (4.0.0): Decodificación y validación de JWT

Integración con interceptores Axios para manejar tokens automáticamente

**🎨 UI y Estilos**

> tailwindcss (3.4.17): Estilado mediante clases utilitarias
> react-icons (5.5.0) y lucide-react (0.507.0): Librerías de íconos
> react-toastify (11.0.5): Notificaciones tipo toast
> recharts (2.15.3): Gráficas para el panel administrativo

📄 Fuente: frontend/package.json (líneas 5–32)

**⚙️ Configuración de Desarrollo y Compilación**

La aplicación utiliza Create React App (react-scripts 5.0.1) para su configuración base de desarrollo y build, junto con configuración adicional de PostCSS para procesar Tailwind CSS.

El sistema de build soporta:

* Servidor de desarrollo con recarga en caliente
* Compilaciones optimizadas para producción
* Integración con test runner
* ESLint configurado para mantener calidad de código
* Compatibilidad con navegadores modernos


