# HU002 — Inicio de sesión

**Módulo:** Autenticación y Gestión de Usuario  
**Prioridad:** Must Have

## Historia de Usuario
Como **usuario registrado**, quiero iniciar sesión con mi **correo** y **contraseña**, para acceder a las funcionalidades del sistema.

## Criterios de Aceptación
- Credenciales válidas → **JWT** vigente + datos mínimos del perfil.
- Credenciales inválidas → mensaje **“Correo o contraseña inválidos”**.
- La sesión se mantiene hasta **logout** o **expiración** del token.
- Registro de intentos fallidos (auditoría básica).