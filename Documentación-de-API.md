# 📚 Documentación de API – SICAE (Sistema Inteligente de Control de Accesos)

## 🌐 Información General
- **URL base (local):** `http://localhost:8080`
- **Ambiente Frontend Dev:** `http://localhost:5173`
- **Health Check Spring Boot:** `GET http://localhost:8080/actuator/health`
- **Autenticación:** JWT Bearer (generado en `/api/auth/login` o `/api/auth/register`)

> ⚠️ Excepto `/api/auth/**`, `POST /api/credenciales/validar` y `GET /actuator/health`, **todos los endpoints requieren encabezado**  
> `Authorization: Bearer <JWT>`.

---

## 🔐 Autenticación y Usuarios (`/api/auth`)
Endpoints responsables de registrar usuarios, iniciar sesión y listar cuentas (solo ADMIN).

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|----------------|
| POST | `/api/auth/register` | Crear usuario y su persona asociada (rol, correo, contraseña). | No |
| POST | `/api/auth/login` | Iniciar sesión, retorna `token`, `usuarioId`, `personaId` y rol. | No |
| GET | `/api/auth/usuarios` | Listar usuarios inscritos. Restringido a `ADMIN`. | Sí (rol ADMIN) |

---

## 👤 Gestión de Personas (`/api/personas`)
Representa el catálogo de personas que pueden recibir credenciales.

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|----------------|
| POST | `/api/personas` | Registrar persona (nombre, documento, tipo, contacto). | Sí |
| GET | `/api/personas` | Listar personas disponibles en el sistema. | Sí |

---

## 🧾 Credenciales QR (`/api/credenciales`)
Generación, consulta y validación de códigos QR de un solo uso.

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|----------------|
| POST | `/api/credenciales/qr` | Generar QR temporal para una persona (`personaId`, vigencia opcional). | Sí |
| GET | `/api/credenciales` | Listar credenciales emitidas. | Sí |
| POST | `/api/credenciales/validar` | Consumido por lectores; valida el QR y registra el evento. | **No** (expuesto para hardware) |
| POST | `/api/credenciales/revocar/{id}` | Revocar credencial por administrador (opcional `motivo`). | Sí |

---

## 🚪 Puntos de Acceso (`/api/puntos-acceso`)
Administración de puertas, torniquetes o estaciones de acceso.

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|----------------|
| POST | `/api/puntos-acceso` | Registrar punto de acceso (nombre, ubicación, tipo, estado). | Sí |
| GET | `/api/puntos-acceso` | Listar todos los puntos configurados. | Sí |

---

## 📊 Eventos de Acceso (`/api/eventos`)
Consulta del histórico de accesos y validaciones.

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|----------------|
| GET | `/api/eventos` | Listar eventos de acceso (fecha, persona, resultado, lector). | Sí |

---

## ❤️ Health Check
| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|----------------|
| GET | `/actuator/health` | Estado básico del backend Spring Boot. | No |

---

## ⚙️ Flujo típico en Postman

1. **Registrar o iniciar sesión**
   - `POST http://localhost:8080/api/auth/register` (para admin inicial).
   - Guardar `token` y `personaId`.

2. **Emisión de QR**
   - `POST http://localhost:8080/api/credenciales/qr`
   - Headers: `Authorization: Bearer <token>` + `Content-Type: application/json`
   - Body: `{ "personaId": "<id persona>", "vigenciaSegundos": 120 }`

3. **Validación desde lector**
   - `POST http://localhost:8080/api/credenciales/validar`
   - Body: `{ "qrCode": "<token>", "puntoAccesoId": "entrada-1", "ipLector": "10.0.0.21" }`

4. **Consultar eventos o reportes**
   - `GET http://localhost:8080/api/eventos`
   - Header: `Authorization: Bearer <token>`

---

## 🧰 Herramientas recomendadas
- **Postman/REST Client:** para ejercitar los endpoints `GET/POST/DELETE`.
- **MongoDB Compass / Atlas:** inspección de colecciones `usuarios`, `personas`, `credenciales`, `eventos_acceso`, `puntos_acceso`, `lectores`.
- **Front React (Vite dev server):** interfaz para dashboards, emisión de QR y lector QR en tiempo real.

---
## 🗄️ En Base De Datos
- **⛁ Collections**
<img width="839" height="539" alt="Captura de pantalla 2025-11-19 a la(s) 2 34 23 p m" src="https://github.com/user-attachments/assets/e35787d5-d960-47c6-85dc-12fe5cc5675d" />

- **✅ credenciales**
<img width="839" height="777" alt="Captura de pantalla 2025-11-19 a la(s) 2 37 35 p m" src="https://github.com/user-attachments/assets/f3b5f635-c389-4548-8c88-92f44dfb173b" />

- **🎟️ eventos acceso**
<img width="839" height="777" alt="Captura de pantalla 2025-11-19 a la(s) 2 38 45 p m" src="https://github.com/user-attachments/assets/8ddb5c46-fd5e-4be3-b72e-0da8681f0442" />

- **▸ puntos_acceso**
<img width="839" height="777" alt="Captura de pantalla 2025-11-19 a la(s) 2 40 13 p m" src="https://github.com/user-attachments/assets/12231f48-e73c-460f-9a01-e168b3321884" />

- **👤 usuarios**
<img width="839" height="777" alt="Captura de pantalla 2025-11-19 a la(s) 2 40 59 p m" src="https://github.com/user-attachments/assets/79f296cd-baeb-4772-a83e-cc094f040a1f" />

---
✍️ **Autor:** Johnatan Matheu Ruales Galvis  
🎓 **Proyecto académico — Ingeniería de Software, 2025**  
📆 **Estado:** Backend y frontend en desarrollo activo.
