# 📋 Requerimientos Funcionales del Backend — SICAE

Esta sección describe los requerimientos funcionales identificados para el **Sistema Inteligente de Control de Acceso a Edificios (SICAE)**, los cuales definen el comportamiento esperado del backend desde la perspectiva del usuario final y los dispositivos de acceso.

---

| ID | Nombre del Requerimiento | Descripción | Prioridad | Entradas | Salidas |
|----|----------------------------|--------------|------------|-----------|----------|
| **RF-01** | **Registrar usuario administrador** | El sistema debe permitir registrar un nuevo usuario administrador con datos básicos (nombre, correo, contraseña) para gestionar el sistema. | Alta | Datos del usuario (JSON vía POST) | Confirmación de registro / Error de validación |
| **RF-02** | **Iniciar sesión** | El sistema debe permitir que los usuarios se autentiquen mediante correo y contraseña, generando un token JWT de sesión. | Alta | Credenciales (correo, contraseña) | Token JWT / Mensaje de error |
| **RF-03** | **Registrar persona** | El sistema debe permitir al administrador registrar empleados, contratistas o visitantes con sus datos personales y tipo de acceso. | Alta | Datos de la persona (nombre, tipo, documento) | Confirmación de registro / Error |
| **RF-04** | **Generar código QR temporal** | El sistema debe generar un **QR de un solo uso** con tiempo de validez limitado para permitir el ingreso de una persona al edificio. | Alta | ID del usuario autenticado | Código QR en JSON / Imagen del QR / Error |
| **RF-05** | **Validar acceso mediante QR** | El sistema debe validar un código QR recibido desde un lector autorizado, verificando su autenticidad, validez y si ya fue usado. | Alta | Token QR (JSON vía POST desde el lector) | Resultado: “Acceso permitido / denegado” + motivo |
| **RF-06** | **Registrar evento de acceso** | El sistema debe registrar automáticamente cada intento de acceso (permitido o denegado) con fecha, hora, punto y resultado. | Alta | Datos del evento (automático tras validación) | Confirmación de registro |
| **RF-07** | **Listar eventos de acceso** | El sistema debe permitir consultar el historial de accesos filtrado por persona, punto o fecha. | Alta | Parámetros de búsqueda (GET) | Lista de eventos en formato JSON |
| **RF-08** | **Registrar punto de acceso** | El sistema debe permitir registrar nuevos puntos de acceso (puertas, torniquetes, sensores), con su ubicación y tipo. | Media | Datos del punto (nombre, ubicación, tipo) | Confirmación / Error |
| **RF-09** | **Listar puntos de acceso** | El sistema debe permitir consultar todos los puntos de acceso registrados. | Media | Solicitud de listado (GET) | Lista de puntos en JSON |
| **RF-10** | **Revocar credencial** | El sistema debe permitir a un administrador desactivar una credencial activa para impedir futuros accesos. | Media | ID de persona o credencial | Confirmación de revocación / Error |
| **RF-11** | **Generar reporte de actividad** | El sistema debe generar un reporte de accesos (permitidos y denegados) por fecha, persona o punto. | Media | Parámetros de búsqueda (GET) | Reporte en JSON / Exportable |
| **RF-12** | **Cerrar sesión** | El sistema debe permitir cerrar sesión, invalidando el token JWT activo. | Alta | Token de sesión | Confirmación de cierre / Error |

---

## 🧩 Notas adicionales

- Todos los endpoints deben seguir buenas prácticas **RESTful**.  
- Las operaciones críticas (registro, validación, reportes) requieren **autenticación y autorización JWT**.  
- Los lectores o dispositivos de acceso deberán autenticarse mediante **API Keys** para realizar validaciones de QR.  
- Los **QR temporales** tendrán un tiempo de validez máximo configurable (por ejemplo, 60 segundos).  
- Todas las respuestas del sistema deben estar estructuradas en formato **JSON**, garantizando claridad en los mensajes de éxito o error.  
- Cada evento de acceso debe ser **registrado automáticamente** para trazabilidad y auditoría.

---

✍️ **Autor:** Johnatan Matheu Ruales Galvis
🎓 **Proyecto académico — Ingeniería de Software, 2025**