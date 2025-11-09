# 📋 Requerimientos Funcionales del Backend — SmartAccessControl (Proyecto Universitario)

Esta sección define los **requerimientos funcionales** del sistema de Control de Acceso para Edificios, con foco en un backend **simple de implementar** (MVP académico).  
Cada requerimiento incluye **entradas/salidas** pensadas para **API REST** con JSON.

> **Alcance:** Proyecto universitario (no producción).  
> **Autenticación recomendada:** JWT sencillo (access token + expiración corta).

---

## ✅ Requerimientos Funcionales

| ID    | Nombre del Requerimiento                 | Descripción                                                                                         | Prioridad | Entradas (ejemplo)                                                                                  | Salidas (ejemplo)                                  |
|-------|------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------|------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| RF-01 | Registro de usuario                      | Registrar un usuario con rol (residente/guardia/admin).                                             | Alta      | `POST /auth/register` — { nombre, documento, email, password, rol }                                  | 201 Created / {id, nombre, rol} / errores          |
| RF-02 | Inicio de sesión                         | Autenticación con email y password.                                                                 | Alta      | `POST /auth/login` — { email, password }                                                             | 200 OK / { token, exp } / 401 Unauthorized         |
| RF-03 | Cerrar sesión                            | Invalidar token activo (opcional en MVP: lato sensu).                                               | Media     | `POST /auth/logout` — (header Authorization)                                                          | 204 No Content                                     |
| RF-04 | Recuperar/Resetear contraseña            | Generar enlace/código y permitir setear nueva contraseña.                                           | Media     | `POST /auth/forgot` — { email } ; `POST /auth/reset` — { token, newPassword }                        | 200 OK / mensajes de estado                        |
| RF-05 | CRUD Usuarios (admin)                    | Crear/listar/editar/desactivar usuarios.                                                            | Alta      | `POST/GET/PUT/PATCH /users`                                                                           | 200/201/204 / objetos usuario                      |
| RF-06 | CRUD Dispositivos                        | Registrar lectores/cerraduras/cámaras y asociarlos a zonas.                                         | Alta      | `POST/GET/PUT/DELETE /devices` — { tipo, ubicacion, zonaId, estado }                                  | 200/201/204 / objeto dispositivo                   |
| RF-07 | CRUD Zonas                               | Definir zonas/puertas del edificio (lobby, parqueaderos, pisos).                                    | Alta      | `POST/GET/PUT/DELETE /zones` — { nombre, descripcion, horario? }                                      | 200/201/204 / objeto zona                          |
| RF-08 | Reglas de acceso por rol/usuario         | Asignar permisos de acceso por **zona** y **horario** a roles/usuarios.                             | Alta      | `POST/PUT /access-rules` — { subjectType: "ROL|USER", subjectId, zoneId, horario? }                  | 200/201 / objeto regla                             |
| RF-09 | Registrar **entrada**                    | Validar credencial (tarjeta/código/biometría) y registrar evento **ENTRY**.                         | Alta      | `POST /access/entry` — { deviceId, credentialType, credentialValue, timestamp? }                     | 200 OK / { status: "AUTHORIZED|DENIED", reason? }  |
| RF-10 | Registrar **salida**                     | Registrar evento **EXIT** para el mismo usuario (manual o automático).                              | Alta      | `POST /access/exit` — { deviceId, userId? o credentialValue }                                        | 200 OK / confirmación                              |
| RF-11 | Listado de eventos                       | Consultar **entradas/salidas** con filtros (fecha, zona, usuario, estado).                          | Alta      | `GET /events?from&to&zoneId&userId&status`                                                            | 200 OK / lista JSON                                |
| RF-12 | Intentos fallidos                        | Consultar intentos de acceso **denegados** (para auditoría básica).                                 | Media     | `GET /events/denied?from&to&zoneId&userId`                                                            | 200 OK / lista JSON                                |
| RF-13 | Pases de visitante (simple)              | Generar pase temporal (código PIN) con fecha/zonas válidas.                                         | Media     | `POST /visitors/passes` — { nombre, doc, zonasPermitidas[], expiraEn }                               | 201 Created / { passCode, expiraEn }               |
| RF-14 | Reporte resumido                         | Totales de accesos por fecha/zona/usuario (para tablero).                                           | Media     | `GET /reports/summary?from&to&groupBy=(zone|user|day)`                                               | 200 OK / { series: [...] }                         |
| RF-15 | Salud del sistema                        | Endpoint para ver estado básico de API/DB (para pruebas).                                           | Baja      | `GET /health`                                                                                         | 200 OK / { api: "UP", db: "UP" }                   |

---

## 🧩 Notas para un backend fácil (MVP)

- **Autenticación:** JWT en headers (`Authorization: Bearer <token>`).  
- **Roles mínimos:** `ADMIN`, `GUARD`, `RESIDENT` (con `ADMIN` gestionando usuarios/dispositivos/zonas).  
- **Validaciones básicas:** email único, documento único, zonas y dispositivos existentes antes de relacionar.  
- **Estados sugeridos:** `AUTHORIZED`, `DENIED` para eventos; `ACTIVE`, `INACTIVE` para dispositivos/usuarios.  
- **Estructura sugerida (Spring Boot):**
  - `controller/` (REST), `service/` (negocio), `repository/` (JPA), `model/` (entidades/DTOs), `security/` (JWT).
- **Base de datos:** 5 tablas principales para MVP: `users`, `zones`, `devices`, `access_rules`, `events` (+ `visitor_passes` si se usa RF-13).
- **Errores JSON:** `{ "error": "mensaje", "code": "VALIDATION_ERROR" }`.

> **Tip rápido:** empieza por **RF-02 (login)**, **RF-01 (registro)**, **RF-07 (zonas)**, **RF-06 (dispositivos)** y luego **RF-09/10 (eventos)**.  
> Con eso ya puedes **probar fin a fin** el flujo de acceso con Postman.

---