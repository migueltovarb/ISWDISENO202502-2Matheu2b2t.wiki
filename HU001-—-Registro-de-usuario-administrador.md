# Historia Usuario 001 — Registro de usuario administrador

| **ID** | **Historia de Usuario** | **Descripción** |
|---|---|---|
| **HU001** | **Registro de usuario administrador** | Como **administrador**, quiero poder registrarme en el sistema con mis datos personales y credenciales seguras, para **gestionar el control de acceso**. |

**Criterios de Aceptación**
- Formulario con: **Nombre completo**, **Correo institucional**, **Contraseña**.
- Contraseña con **mín. 8** caracteres, **1 mayúscula**, **1 minúscula**, **1 número**.
- Validar que el **correo no esté registrado** previamente.
- Si es válido: crear cuenta y **redirigir al panel**.
- Si hay error: **mensaje claro** por campo.

**Prioridad:** Must Have