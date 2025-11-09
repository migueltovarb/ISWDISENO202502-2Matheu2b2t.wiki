# 🏢 Bienvenido a la Wiki del Sistema de Control de Acceso para Edificios 🔐

---

## 📍 Contexto del Proyecto

Esta wiki es el espacio oficial para la documentación del **Sistema de Control de Acceso para Edificios (SmartAccessControl)**.  
El proyecto se desarrolla como parte de un ejercicio académico de **Ingeniería de Software**, con el propósito de construir una aplicación **orientada a objetos**, **modular**, **segura** y **escalable** que gestione el ingreso y salida de personas en un edificio de manera automatizada.

El sistema busca optimizar los procesos de **seguridad y control**, garantizando la trazabilidad de cada evento de acceso mediante tarjetas, códigos o identificación biométrica.  
Además, pretende servir como una herramienta adaptable para su futura integración con sistemas inteligentes y aplicaciones móviles de monitoreo.

---


## 🎯 Objetivo General

Desarrollar un **Sistema de Control de Acceso** que permita:

- 🔐 **Registrar y autenticar usuarios** (residentes, visitantes y personal de seguridad).  
- 🚪 **Controlar accesos** mediante diferentes métodos de validación.  
- 🕒 **Registrar eventos de entrada y salida** en tiempo real.  
- 🧩 **Administrar dispositivos de acceso** como lectores, cámaras o cerraduras electrónicas.  
- 📊 **Generar reportes y auditorías** sobre la actividad del sistema.  

El proyecto se desarrolla bajo principios de **bajo acoplamiento**, **alta cohesión** y **buenas prácticas de diseño de software**, asegurando una arquitectura **limpia, mantenible y escalable** para futuras versiones.

---
# 🧠 Historias de Usuario

## Módulo 1: Autenticación y Gestión de Usuarios

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| HU001 | Registro de usuario | Como **nuevo usuario**, quiero registrarme con mi nombre, documento, correo y contraseña, para poder acceder al sistema de control de acceso. | - El sistema debe mostrar un formulario con los campos: Nombre completo, Documento, Correo electrónico y Contraseña. <br> - El correo y el documento deben ser únicos. <br> - Si los datos son válidos, el sistema debe crear la cuenta y mostrar un mensaje de confirmación. <br> - Si ocurre un error, se debe mostrar un mensaje descriptivo. | Must Have |
| HU002 | Inicio de sesión | Como **usuario registrado**, quiero iniciar sesión con mis credenciales, para acceder a mis permisos y funcionalidades del sistema. | - El sistema debe permitir autenticarse mediante correo y contraseña. <br> - Si las credenciales son válidas, se redirige al panel principal. <br> - Si son incorrectas, se muestra el mensaje: “Credenciales inválidas. Intenta nuevamente.” <br> - La sesión debe permanecer activa hasta cerrar sesión. | Must Have |
| HU003 | Recuperar contraseña | Como **usuario**, quiero poder recuperar mi contraseña en caso de olvidarla, para no perder el acceso al sistema. | - Debe existir la opción “¿Olvidaste tu contraseña?”. <br> - El sistema debe solicitar el correo registrado. <br> - Se debe enviar un enlace o código temporal para restablecer la contraseña. <br> - La nueva contraseña debe cumplir con las políticas de seguridad. | Must Have |
| HU004 | Cerrar sesión | Como **usuario**, quiero cerrar mi sesión cuando termine de usar el sistema, para proteger mi información. | - Debe existir un botón visible de “Cerrar sesión”. <br> - Al hacerlo, el token o sesión debe invalidarse. <br> - El sistema debe redirigir a la pantalla de inicio de sesión. | Must Have |

---

## Módulo 2: Control de Accesos y Registro de Entradas/Salidas

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| HU005 | Registrar ingreso | Como **residente o visitante autorizado**, quiero registrar mi entrada al edificio, para que el sistema guarde el evento de acceso. | - El sistema debe validar la identidad del usuario mediante tarjeta, código o huella. <br> - Si la validación es exitosa, el sistema registra fecha, hora y puerta de acceso. <br> - Si no tiene permiso, debe mostrar “Acceso denegado”. | Must Have |
| HU006 | Registrar salida | Como **usuario autorizado**, quiero registrar mi salida del edificio, para mantener actualizado el registro de accesos. | - El sistema debe permitir registrar salidas automáticas o manuales. <br> - Debe guardar fecha, hora y usuario. <br> - Mostrar mensaje “Salida registrada exitosamente.” | Must Have |
| HU007 | Control de acceso por rol | Como **administrador**, quiero definir los permisos de acceso por rol (residente, visitante, guardia), para asegurar que cada usuario solo acceda a zonas autorizadas. | - El sistema debe permitir asignar zonas de acceso por rol. <br> - Los usuarios deben poder ingresar solo a las áreas permitidas. <br> - Si se intenta acceder a un área no autorizada, se debe registrar el intento y denegar la entrada. | Must Have |
| HU008 | Monitorear accesos en tiempo real | Como **guardia de seguridad**, quiero visualizar en tiempo real los accesos realizados, para supervisar la actividad en el edificio. | - El sistema debe mostrar un tablero con los últimos accesos. <br> - Debe actualizarse automáticamente sin recargar la página. <br> - Cada evento debe mostrar nombre, hora, tipo de acceso y estado (autorizado/denegado). | Should Have |

---

## Módulo 3: Administración de Dispositivos y Zonas

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| HU009 | Registrar dispositivo de acceso | Como **administrador**, quiero registrar nuevos dispositivos (lector, cámara, cerradura), para integrarlos al sistema. | - El sistema debe permitir registrar tipo, ubicación y estado del dispositivo. <br> - Debe asignarse a una zona específica del edificio. <br> - Al guardar, mostrar mensaje de confirmación. | Must Have |
| HU010 | Editar dispositivo | Como **administrador**, quiero modificar la información de un dispositivo, para actualizar su configuración. | - El sistema debe permitir editar tipo, estado y ubicación. <br> - Debe validar que el dispositivo exista antes de modificarlo. <br> - Mostrar confirmación al guardar los cambios. | Should Have |
| HU011 | Desactivar dispositivo | Como **administrador**, quiero desactivar temporalmente un dispositivo, para realizar mantenimiento o prevenir accesos. | - Debe existir una opción de activar/desactivar. <br> - El sistema debe registrar quién y cuándo se desactivó. <br> - El dispositivo inactivo no debe permitir accesos. | Should Have |

---

## Módulo 4: Reportes y Auditoría

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|----------------------|--------------|--------------------------|------------|
| HU012 | Generar reporte de accesos | Como **administrador**, quiero generar un reporte con todos los accesos (entradas/salidas), para analizar la actividad del edificio. | - El sistema debe permitir filtrar por usuario, fecha o zona. <br> - El reporte debe mostrar: nombre, rol, puerta, hora y tipo de acceso. <br> - Debe poder exportarse en formato PDF o CSV. | Must Have |
| HU013 | Ver intentos fallidos | Como **guardia de seguridad**, quiero ver un listado de intentos de acceso denegados, para detectar posibles riesgos. | - El sistema debe registrar automáticamente los intentos fallidos. <br> - Debe mostrar: fecha, usuario, zona y motivo del rechazo. <br> - Permitir ordenar y filtrar los resultados. | Should Have |
| HU014 | Generar reporte por usuario | Como **administrador**, quiero generar un reporte con los accesos realizados por un usuario específico, para fines de auditoría. | - Debe poder seleccionarse el usuario desde un listado. <br> - Mostrar todas sus entradas y salidas con fecha, hora y zona. <br> - Permitir exportar el reporte. | Could Have |

---
## 🛠 Alcance y Funcionalidades Clave

El sistema ofrecerá soporte para las siguientes operaciones:

- **Gestión de Usuarios y Roles:** registro, autenticación segura (residentes, visitantes, guardias, administradores) y administración de permisos.
- **Control de Accesos:** validación por **tarjeta/código/biometría**, autorización por zona/horario y **registro de entradas/salidas**.
- **Administración de Dispositivos y Zonas:** alta/edición/estado de lectores, cerraduras, cámaras y asignación a zonas.
- **Monitoreo y Alertas:** panel de eventos en tiempo real e intentos fallidos (acceso denegado).
- **Reportes y Auditoría:** exportación CSV/PDF por fecha, usuario, zona e intentos fallidos.
- **Seguridad y Autenticación:** **JWT** para sesiones seguras y políticas de contraseña.

> Todas las funcionalidades se expondrán como **API REST** usando métodos **GET, POST, PUT, DELETE**, probadas con **Postman**.

---

## 💻 Tecnologías y Arquitectura

**Stack técnico (backend):**
- **Lenguaje:** Java 17  
- **Framework:** Spring Boot  
- **Gestor de dependencias:** Maven  
- **Base de datos:** PostgreSQL (eventos y configuración)  
- **Autenticación:** JWT + Refresh Tokens  
- **Pruebas y peticiones:** JUnit 5, Postman  
- **Control de versiones:** Git & GitHub  
- **Contenedores:** Docker (futuro)

**Arquitectura en capas:**
- **API (Controller):** endpoints REST.
- **Servicio (Domain/Use Cases):** reglas de negocio y validaciones (bajo acoplamiento, alta cohesión).
- **Persistencia (Repository):** acceso a datos vía JPA.
- **Infraestructura:** mapeos, seguridad, configuración.

---

## 🚧 Estado Actual

- 📌 **Análisis y modelo UML** definidos (actores, casos de uso, clases y componentes).  
- 🔧 Implementación inicial de **endpoints de autenticación** y **registro de eventos de acceso**.  
- 🧪 Colección de **Postman** en progreso para pruebas de API.  
- 📈 Próximo: módulo de **dispositivos y zonas**, y reportes exportables.

> Esta wiki se actualizará continuamente conforme avancen el desarrollo e integración del sistema.

---

✍️ **Autor:** Johnatan Matheu Ruales Galvis  
🎓 **Proyecto académico — Ingeniería de Software (UCC), 2025**  
📆 **Estado:** En desarrollo