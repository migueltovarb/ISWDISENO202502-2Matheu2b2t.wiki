# HU001 — Registro de usuario administrador

**Módulo:** Autenticación y Gestión de Usuario  
**Prioridad:** Must Have

## Historia de Usuario
Como **administrador**, quiero poder registrarme en el sistema con mis datos personales y credenciales seguras, para **gestionar el control de acceso**.

## Criterios de Aceptación
- Se muestra un formulario con: **Nombre completo**, **Correo institucional**, **Contraseña**.
- La contraseña exige **mín. 8** caracteres, **1 mayúscula**, **1 minúscula**, **1 número**.
- El correo **no debe estar registrado** previamente.
- Si los datos son válidos, se **crea la cuenta** y se redirige al **panel de control**.
- Si falla la validación, se muestra **mensaje claro** por campo.

## Datos de Entrada (ejemplo JSON)
```json
{ "nombre": "Ana Pérez", "correo": "ana@institucion.edu", "password": "Clave123" }