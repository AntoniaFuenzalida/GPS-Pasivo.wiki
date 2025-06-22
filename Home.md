# **🐾 Descripción General del Proyecto**

📂 Archivos Relevantes del Código Fuente
Este documento ofrece una visión técnica completa del sistema de rastreo pasivo MascotasID GPS Passive.
El sistema permite a los dueños de mascotas crear perfiles digitales de identificación para sus animales, generar códigos QR para etiquetas físicas y rastrear ubicaciones mediante una plataforma web.

Este resumen abarca la arquitectura del sistema, su funcionalidad principal y la pila tecnológica utilizada.
Para más información sobre subsistemas específicos, consulta las secciones: Arquitectura del Sistema, Aplicación Frontend y API Backend.

**🎯 Propósito y Alcance**

MascotasID es una plataforma web para la identificación y rastreo de mascotas que combina tecnología de códigos QR con servicios de ubicación GPS.
El sistema permite a los dueños:

* Registrar a sus mascotas

* Generar códigos QR descargables para sus placas físicas

* Mostrar información pública de la mascota cuando un tercero escanea el código QR

La plataforma está compuesta por:

* Una aplicación frontend basada en React (tablero2.0)

* Una API backend desarrollada con Node.js y Express que gestiona la autenticación de usuarios, datos de mascotas y el rastreo de ubicaciones, utilizando una base de datos MySQL

**🏗️ Arquitectura del Sistema**

El siguiente diagrama ilustra la arquitectura general del sistema y mapea los componentes principales con sus respectivas entidades en el código fuente:

![image](https://github.com/user-attachments/assets/c05cb5d3-3667-483d-965c-6fa204938d50)

⚙️ Funcionalidades Principales
El sistema ofrece cuatro áreas funcionales clave:

**🐶 Registro y Gestión de Mascotas**
* Los usuarios registran y gestionan los perfiles de sus mascotas a través del componente UserDashboard.

* Los datos de las mascotas se almacenan en la tabla Mascota mediante el mascotaController.

* Operaciones CRUD disponibles para la información de cada mascota: nombre, especie, raza y datos del dueño.

**🔳 Generación y Distribución de Códigos QR**
* El componente QrModal.jsx genera códigos QR usando la librería react-qr-code.

* Cada código QR contiene una URL con el formato:
* https://gpspasivogpt.twilightparadox.com/geolocate.html?id=${mascota.id}

* Los códigos son descargables en formato PNG utilizando la librería html-to-image.

**📍 Rastreo de Ubicación**
* Las coordenadas GPS se almacenan en la tabla Localizacion.

* Las actualizaciones en tiempo real se realizan mediante el protocolo de mensajería MQTT.

* Visualización de ubicaciones con MapBox GL y Leaflet.

* El historial de ubicaciones es gestionado por localizacionController.

**🔐 Autenticación y Seguridad**
* Autenticación basada en JWT implementada en authMiddleware.

* Rutas protegidas usando el componente ProtectedRoute.jsx.

* Manejo automático de validación y expiración de tokens.

* Contraseñas encriptadas con la librería bcrypt.


**🧰 Pila Tecnológica**

Frontend:

React 19.1.0
Utilizado como framework principal para construir la interfaz basada en componentes.

React Router 7.5.3
Maneja la navegación del lado del cliente y el enrutamiento entre vistas.

Axios 1.9.0
Cliente HTTP para realizar solicitudes a la API backend.

JWT Decode 4.0.0
Se utiliza para validar y decodificar los tokens JWT del usuario.

React QR Code 2.0.15
Librería para generar códigos QR dinámicos en la interfaz de usuario.

Mapbox GL, Leaflet y React-Leaflet
Herramientas combinadas para la visualización interactiva de mapas y ubicaciones GPS.

Tailwind CSS 3.4.17
Framework de estilos basado en utilidades para un diseño rápido y responsivo.

Backend:

Node.js + Express 5.1.0
Entorno de ejecución y framework para construir la API REST del sistema.

MySQL 2
Sistema de gestión de bases de datos relacional utilizado para almacenar la información de usuarios, mascotas y ubicaciones.

MQTT 5.12.1
Protocolo de mensajería utilizado para el envío de actualizaciones de ubicación en tiempo real.

bcrypt 5.1.1
Librería para el hasheo seguro de contraseñas y autenticación de usuarios.

**Arquitectura de datos: **

![image](https://github.com/user-attachments/assets/4c789262-60d6-4331-b10e-1fa0fecf7576)

**Arquitectura del proyecto: **

![image](https://github.com/user-attachments/assets/9e3173aa-7f77-42a1-a23b-8c4824ffe8cc)

El sistema emplea una separación estándar entre la aplicación cliente y el servidor:

* La aplicación cliente está construida con React, encargada de la interfaz de usuario y la navegación del lado del cliente.

* La API del servidor está desarrollada con Express, gestionando la lógica de negocio, autenticación y acceso a datos.

* MySQL proporciona el almacenamiento persistente para usuarios, mascotas y registros de ubicación.

* MQTT permite el envío de actualizaciones de ubicación en tiempo real, facilitando el rastreo dinámico de mascotas.


