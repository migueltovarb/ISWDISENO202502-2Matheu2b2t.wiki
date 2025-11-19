# 🔐 Bienvenido a la Wiki del Backend del **Sistema Inteligente de Control de Acceso a Edificios (SICAE)** 🏢

---

## 📌 Contexto del Proyecto

Esta wiki es el espacio oficial para la documentación del **backend del Sistema Inteligente de Control de Acceso a Edificios (SICAE)**.  
El proyecto forma parte del curso de **Diseño de Software** de la carrera de **Ingeniería de Software**, y tiene como propósito el desarrollo de una aplicación **backend moderna, segura y escalable** para la **gestión automatizada del acceso de personas** a instalaciones controladas.

SICAE busca ofrecer una solución tecnológica que **mejore la seguridad y la trazabilidad de los accesos**, mediante un sistema de **autenticación basado en credenciales digitales temporales**, en especial **códigos QR de un solo uso**, generados desde una plataforma web y validados en tiempo real al momento del ingreso.

La aplicación permitirá supervisar y registrar los movimientos dentro de un edificio, asegurando que cada intento de acceso sea validado conforme a los **roles y permisos definidos por el administrador del sistema**.  
El sistema está diseñado para adaptarse a distintos escenarios, como **instituciones educativas, empresas o entidades públicas**, garantizando confiabilidad y control.

---

## 🎯 Objetivo General

Desarrollar un **API Backend RESTful** que funcione como núcleo del **Sistema Inteligente de Control de Acceso a Edificios (SICAE)**, permitiendo:

- El **registro y administración segura de personas** (empleados, visitantes y contratistas).  
- La **gestión de credenciales temporales de acceso**, principalmente mediante **códigos QR dinámicos de un solo uso** generados por los usuarios autenticados.  
- La **validación en tiempo real** de accesos en puntos físicos del edificio mediante lectores conectados al sistema.  
- El **registro automatizado de eventos de acceso**, incluyendo hora, ubicación, resultado y motivo de autorización o denegación.  
- La **generación de reportes y métricas** que permitan monitorear la actividad de ingreso y salida.  

El backend se fundamenta en principios de **bajo acoplamiento**, **alta cohesión** y **arquitectura limpia**, asegurando un diseño orientado a la **seguridad, mantenibilidad y escalabilidad**.  
Su diseño modular permitirá futuras integraciones con sistemas biométricos, controladores de acceso físicos o aplicaciones móviles complementarias.
--
# 🧠 Historias de Usuario – Sistema Inteligente de Control de Acceso a Edificios (SICAE)

---

## 🧩 Módulo 1: Autenticación y Gestión de Usuario

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| **HU001** | **Registro de usuario administrador** | Como administrador, quiero poder registrarme en el sistema con mis datos personales y credenciales seguras, para gestionar el control de acceso. | - El sistema debe mostrar un formulario con los campos: Nombre completo, Correo institucional y Contraseña. <br> - La contraseña debe tener al menos 8 caracteres, incluyendo una mayúscula, una minúscula y un número. <br> - Si los datos son válidos, el sistema crea la cuenta y redirige al panel de control. <br> - Si el correo ya está registrado, mostrar mensaje de error. | Must Have |
| **HU002** | **Inicio de sesión** | Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder a las funcionalidades del sistema. | - El sistema debe validar las credenciales y generar un token de sesión. <br> - Si las credenciales son incorrectas, mostrar "Correo o contraseña inválidos". <br> - La sesión debe mantenerse activa hasta que el usuario cierre sesión o el token expire. | Must Have |
| **HU003** | **Recuperar contraseña** | Como usuario, quiero recuperar mi contraseña en caso de olvidarla, para volver a acceder a mi cuenta. | - Debe existir la opción "¿Olvidaste tu contraseña?" en la pantalla de login. <br> - El sistema solicitará el correo registrado y enviará un enlace temporal de recuperación. <br> - El enlace permitirá definir una nueva contraseña segura. | Should Have |
| **HU004** | **Cerrar sesión** | Como usuario autenticado, quiero cerrar mi sesión para proteger mi cuenta y datos. | - El sistema debe permitir cerrar sesión desde cualquier pantalla. <br> - Al hacerlo, el token debe invalidarse y redirigir al inicio. | Must Have |

---

## 🧱 Módulo 2: Gestión de Personas y Credenciales

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| **HU005** | **Registrar persona** | Como administrador, quiero registrar a empleados, contratistas o visitantes con su información básica, para gestionar sus permisos de acceso. | - El formulario debe incluir: Nombre, Tipo de persona (Empleado, Visitante, Contratista) y Documento. <br> - Validar campos obligatorios antes de guardar. <br> - Mostrar confirmación "Persona registrada correctamente." | Must Have |
| **HU006** | **Asignar credencial QR** | Como usuario autenticado, quiero generar un **código QR de un solo uso** para acceder al edificio, de manera segura y temporal. | - El usuario debe poder generar el QR desde su panel personal. <br> - El QR debe tener tiempo de validez limitado (ej. 1 minuto). <br> - El token debe invalidarse automáticamente al ser usado o expirar. <br> - Mostrar mensaje "Código QR generado exitosamente." | Must Have |
| **HU007** | **Revocar credencial** | Como administrador, quiero revocar la credencial de una persona, para impedir su acceso al edificio. | - El sistema debe permitir cambiar el estado de la credencial a "Inactiva". <br> - Una credencial revocada no debe ser validada. <br> - Registrar evento de revocación en la bitácora. | Should Have |
| **HU008** | **Visualizar credenciales activas** | Como administrador, quiero ver una lista de las credenciales activas, para tener control sobre los accesos permitidos. | - El sistema debe mostrar un listado filtrable por tipo de persona o estado. <br> - Mostrar datos básicos: nombre, tipo, fecha de creación y estado de la credencial. | Could Have |

---

## 🚪 Módulo 3: Validación de Acceso

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| **HU009** | **Validar QR en el punto de acceso** | Como dispositivo lector, quiero enviar el código QR escaneado al backend, para validar si la persona tiene permiso de ingreso **o salida**. | - El lector debe enviar el QR al endpoint de validación. <br> - El backend verifica autenticidad, expiración y uso del token. <br> - Devuelve respuesta: "Acceso permitido" o "Acceso denegado" con motivo. <br> - **Registrar automáticamente evento de entrada o salida con timestamp**. <br> - **Para salidas, calcular y registrar tiempo de permanencia**. | Must Have |

---

## 📊 Módulo 4: Registro y Monitoreo de Eventos

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| **HU010** | **Registrar evento de acceso** | Como sistema, quiero almacenar cada intento de **entrada y salida** (permitido o denegado), para mantener trazabilidad completa. | - Cada evento debe registrar: **Tipo (Entrada/Salida/Intento)**, Fecha y hora, Persona, Punto de acceso, Resultado, Motivo. <br> - **Los eventos de salida deben calcular automáticamente el tiempo de permanencia**. <br> - Los datos deben almacenarse automáticamente tras la validación. | Must Have |
| **HU011** | **Visualizar historial de accesos** | Como administrador, quiero consultar un historial filtrado por persona, fecha, **tipo de evento** o punto de acceso, para realizar auditorías. | - El sistema debe mostrar un listado con filtros por fecha, usuario, **tipo de evento** y resultado. <br> - **Debe incluir información de tiempos de permanencia**. <br> - Debe incluir exportación a CSV o PDF. | Should Have |
| **HU012** | **Dashboard de actividad** | Como administrador, quiero visualizar un tablero con métricas (accesos por hora, intentos fallidos, usuarios más frecuentes, **tiempos promedio de permanencia**), para monitorear el sistema. | - Debe mostrar gráficos básicos de actividad. <br> - **Incluir métricas de entrada/salida y ocupación en tiempo real**. <br> - Los datos deben actualizarse automáticamente cada cierto intervalo. | Could Have |

---

## 🧮 Módulo 5: Reportes y Administración

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| **HU013** | **Generar reporte de accesos** | Como administrador, quiero generar reportes detallados de accesos por día, semana o mes, **incluyendo análisis de entradas/salidas**, para análisis y control. | - Permitir seleccionar rango de fechas. <br> - Mostrar totales de accesos permitidos y denegados **separados por entrada/salida**. <br> - **Incluir estadísticas de tiempos de permanencia**. <br> - Opción para exportar el reporte. | Should Have |
| **HU014** | **Gestión de roles y permisos** | Como administrador, quiero definir los roles del sistema (Administrador, Seguridad, Visitante), para controlar qué acciones puede realizar cada usuario. | - El sistema debe restringir funciones según el rol. <br> - Solo los administradores pueden modificar roles o permisos. | Must Have |
| **HU015** | **Notificaciones de seguridad** | Como administrador, quiero recibir notificaciones en caso de múltiples accesos denegados, **entradas sin salida registrada**, para tomar medidas preventivas. | - El sistema debe enviar una alerta (email o notificación en pantalla). <br> - **Alertar sobre personas con mucho tiempo de permanencia o entradas sin salida**. <br> - Registrar la alerta como evento crítico. | Could Have |

---
---
# 🛠 Alcance y Funcionalidades Clave

El sistema **SICAE (Sistema Inteligente de Control de Acceso a Edificios)** permite controlar los accesos mediante credenciales QR de un solo uso.

### 👤 Gestión de Usuarios
- Registro y autenticación de administradores, personal de seguridad y visitantes mediante la API `/api/auth`.
- Actualización de datos personales y gestión de roles (`ADMIN`, `SEGURIDAD`, `VISITANTE`).
- Sesiones seguras con tokens **JWT**, emitidos y validados desde Spring Security.

### 🧾 Gestión de Personas y Credenciales
- Alta de personas (empleados, contratistas, visitantes) con sus datos y tipo (empleado/visitante/contratista).
- Emisión de **credenciales QR temporales** (vigencia configurable, uso único).
- Revocación o expiración de credenciales y consulta del historial en MongoDB.

### 🚪 Gestión de Puntos de Acceso
- Registro de puertas, torniquetes o puntos de control (nombre, ubicación, tipo).
- Asignación de API keys o identificadores para validar lectores físicos.

### 🔍 Validación de Accesos
- Endpoint público `/api/credenciales/validar` que recibe el QR, valida vigencia y marca un solo uso.
- Registro automático del evento con resultado (PERMITIDO/DENEGADO), motivo, lector e IP.

### 📊 Eventos y Reportes
- Persistencia de todos los intentos en `eventos_acceso`.
- Filtros por persona, fecha, resultado y punto de acceso desde el frontend React.
- Dashboard con métricas y listado exportable (CSV/PDF planificado).

### 🔐 Seguridad End-to-End
- JWT + Spring Security para autorización basada en rol.
- Cifrado TLS/HTTPS entre front (React/Vite), backend (Spring Boot) y MongoDB Atlas/local.
- Control de expiración de sesiones y renovación de tokens.

---

# 💻 Tecnologías y Arquitectura

| Componente | Tecnología | Descripción |
|------------|------------|-------------|
| **Lenguaje backend** | Java 17 | Base del proyecto SICAE-back |
| **Framework** | Spring Boot 3, Spring Security, Spring Data MongoDB | API REST, seguridad y persistencia |
| **Base de datos** | MongoDB 6.x (Atlas / Docker) | Colecciones: `usuarios`, `personas`, `credenciales`, `eventos_acceso`, `puntos_acceso` |
| **Frontend** | React 19 + TypeScript + Vite | SPA para administración, lector y reportes |
| **Estilos** | CSS modular (App.css) | Diseño inspirado en dashboard moderno |
| **Gestor de dependencias** | Maven (backend) · npm (frontend) | Construcción y scripts |
| **Pruebas de API** | Postman / REST Client | Validación manual de endpoints |
| **Control de versiones** | Git (GitHub) | Repositorio académico |
| **Seguridad** | JWT, HTTPS, filtros CORS | Autenticación y transporte seguro |
| **Infraestructura actual** | Dev Server local (Node/Vite) + Spring Boot + MongoDB local/Atlas | Ambiente de desarrollo |

### Arquitectura en capas del backend

1. **Controladores (`controller`)**: exponen endpoints `/api/auth`, `/api/credenciales`, `/api/puntos-acceso`, etc.
2. **Servicios (`service`)**: lógica de negocio (AuthService, CredencialService, PuntoAccesoService…).
3. **Persistencia (`repository`)**: interfaces MongoRepository para cada colección.
4. **Seguridad**: filtros JWT, `SecurityConfig`, `AuthenticationManager`.

El frontend consume el contexto `SicaeContext` que orquesta todos los servicios REST y mantiene estado compartido (usuarios, personas, credenciales, eventos, puntos).

---

# 🚧 Estado Actual

- **Backend**: endpoints principales implementados (auth, persona, credencial, lector, eventos, puntos). Validación QR con control de ENTRADA/SALIDA y registro automático de eventos.
- **Frontend**: SPA funcional (dashboard, lector QR con `@zxing/browser`, gestión de usuarios/personas, emisión de QR, reportería básica).
- **Documentación UML**: diagramas de clases, desarrollo (back y front) y despliegue actualizados.
- **Pendiente**: refinamiento de reportes (exportación), automatización de pruebas e integración final con hardware de lectores.

---

✍️ **Autor:** Johnatan Matheu Ruales Galvis  
🎓 **Proyecto académico — Ingeniería de Software, 2025**  
📆 **Estado:** En desarrollo activo (frontend + backend + diseño de despliegue)
