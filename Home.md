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
# 🛠 Alcance y Funcionalidades Clave

El sistema **SICAE (Sistema Inteligente de Control de Acceso a Edificios)** ofrecerá soporte para las siguientes operaciones principales:

### 👤 Gestión de Usuarios
- Registro y autenticación segura de administradores, personal de seguridad y visitantes.  
- Recuperación y actualización de credenciales personales.  
- Control de roles y permisos de acceso (Administrador, Seguridad, Visitante).

### 🧾 Gestión de Personas y Credenciales
- Registro de personas (empleados, contratistas o visitantes).  
- Generación de **códigos QR temporales de un solo uso** como credenciales digitales de acceso.  
- Revocación o reactivación de credenciales activas.  
- Consulta de credenciales activas y su historial.

### 🚪 Gestión de Puntos de Acceso
- Registro y administración de puntos de acceso (puertas, torniquetes o estaciones de entrada).  
- Configuración de identificadores y ubicación física de cada punto.  
- Validación de autenticidad de los dispositivos lectores mediante API Keys.

### 🔍 Validación de Accesos
- Recepción y validación de códigos QR enviados desde los dispositivos de acceso.  
- Verificación de vigencia, autenticidad y uso del token QR.  
- Registro automático del evento (fecha, hora, resultado, motivo).  
- Respuesta inmediata al lector: **“Acceso permitido”** o **“Acceso denegado”**.

### 📊 Registro y Reportes de Eventos
- Almacenamiento de todos los intentos de acceso (exitosos o fallidos).  
- Filtros por persona, fecha, punto de acceso o resultado.  
- Generación de reportes de actividad y exportación a formatos estándar (CSV o PDF).  
- Tablero visual (dashboard) con métricas de actividad general.

### 🔐 Seguridad y Autenticación
- Implementación de **tokens JWT** para sesiones seguras y comunicación autenticada.  
- Protección de endpoints sensibles según el rol del usuario.  
- Control de expiración y revocación de sesiones activas.  
- Comunicación cifrada entre frontend, backend y dispositivos lectores.

Cada módulo será probado mediante peticiones **GET**, **POST**, **PUT** y **DELETE** desde herramientas como **Postman**, simulando el consumo de la API y validando su comportamiento esperado.

---

# 💻 Tecnologías y Arquitectura

El backend de **SICAE** está construido utilizando tecnologías modernas orientadas a servicios distribuidos y escalables:

| Componente | Tecnología | Descripción |
|-------------|-------------|-------------|
| **Lenguaje** | Java 17 | Lenguaje principal del backend |
| **Framework** | Spring Boot | Framework para desarrollo rápido de APIs REST |
| **Gestor de dependencias** | Maven | Administración de librerías y dependencias |
| **Base de Datos** | PostgreSQL | Almacenamiento relacional de personas, accesos y credenciales |
| **Frontend** | React + TypeScript | Interfaz web de administración y generación de QR |
| **Pruebas y peticiones** | Postman | Validación de endpoints REST y flujo de datos |
| **Control de versiones** | Git & GitHub | Repositorio colaborativo y versionamiento del código |
| **Contenedores (futuro)** | Docker | Despliegue de servicios en entornos portables |
| **Seguridad** | JWT + HTTPS | Autenticación y transporte seguro de información |

El sistema sigue una **arquitectura en capas**:
- **Capa de Controladores (API REST):** recibe y procesa las peticiones HTTP.  
- **Capa de Servicio:** implementa la lógica de negocio y validación de accesos.  
- **Capa de Persistencia:** maneja la interacción con la base de datos a través de JPA/Hibernate.  
- **Capa de Seguridad:** gestiona la autenticación, autorización y emisión de tokens.  

Esta estructura permite mantener **bajo acoplamiento, alta cohesión** y facilita futuras integraciones con dispositivos físicos, aplicaciones móviles o sistemas biométricos.

---

# 🚧 Estado Actual

El proyecto se encuentra actualmente en **fase de desarrollo del backend**.  
Se han definido los **requerimientos funcionales**, las **historias de usuario** y los **diagramas UML base** (Contexto, Componentes y Clases).  
En esta etapa se implementan los endpoints principales para la gestión de usuarios, credenciales QR y registro de eventos de acceso.

La wiki se actualizará constantemente conforme avance el desarrollo, la integración del frontend y la conexión con los dispositivos de validación.

---

✍️ **Autor:** Johnatan Matheu Ruales Galvis  
🎓 **Proyecto académico — Ingeniería de Software, 2025**  
📆 **Estado:** En desarrollo