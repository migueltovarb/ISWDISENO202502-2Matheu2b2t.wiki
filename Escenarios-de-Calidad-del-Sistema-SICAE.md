# ⚙️ Escenarios de Calidad del Sistema SICAE

Esta sección define los **escenarios de calidad** que aseguran que el sistema cumpla con los niveles deseados de **rendimiento, disponibilidad, seguridad, usabilidad, mantenibilidad y escalabilidad**.  
Cada escenario describe una situación concreta, su estímulo, respuesta esperada y medida de éxito, en el contexto del **Sistema Inteligente de Control de Acceso a Edificios (SICAE)**.

---

| Nº | Atributo de calidad | Estímulo | Fuente | Ambiente | Respuesta esperada | Medida de éxito | Prioridad |
|----|----------------------|----------|----------|------------|--------------------|-----------------|------------|
| **1** | **Rendimiento** | Validar un código QR en punto de acceso | Dispositivo lector | Normal (≤ 50 peticiones/minuto) | Validación completada sin error | ≤ 1 segundo | Alta |
| **2** | **Rendimiento** | Generar un nuevo código QR temporal | Usuario autenticado | Normal | QR generado exitosamente | ≤ 2 segundos | Alta |
| **3** | **Disponibilidad** | Fallo de conexión con la base de datos | Aplicación backend | Carga normal | Mostrar mensaje de error sin caída total | Reconexión automática ≤ 30 segundos | Alta |
| **4** | **Seguridad** | Intento de validar un QR sin autenticación del lector | Dispositivo no autorizado | Normal | Solicitud rechazada con código 401 | 100% de intentos no autorizados bloqueados | Alta |
| **5** | **Seguridad** | Intento de reutilizar un QR ya usado o vencido | Usuario malicioso | Normal | Acceso denegado y evento registrado | 100% de reintentos rechazados | Alta |
| **6** | **Seguridad** | Uso de token JWT vencido | Usuario autenticado | Normal | Solicitud rechazada y sesión invalidada | 100% de tokens vencidos rechazados | Alta |
| **7** | **Usabilidad** | Usuario genera su primer código QR | Usuario nuevo | Normal | Tarea completada sin asistencia | ≥ 90% de usuarios completan sin ayuda | Media |
| **8** | **Disponibilidad** | Fallo del servidor backend | Sistema | Alta carga | Reinicio automático sin pérdida de datos | Recuperación ≤ 60 segundos | Alta |
| **9** | **Fiabilidad** | Error inesperado durante registro de evento de acceso | Sistema | Normal | Transacción revertida, log generado | 0 pérdida de datos | Alta |
| **10** | **Mantenibilidad** | Actualización de dependencias en backend | Desarrollador | Entorno de desarrollo | Sistema actualizable sin errores | Tiempo de actualización ≤ 15 minutos | Media |
| **11** | **Escalabilidad** | Duplicación del número de accesos simultáneos | Sistema backend | Alta demanda | Sistema mantiene validaciones estables | Degradación ≤ 10% del rendimiento base | Alta |
| **12** | **Compatibilidad** | Acceso desde diferentes navegadores (Chrome, Edge, Firefox) | Usuario autenticado | Normal | Interfaz y funciones operativas | 100% compatibilidad navegadores soportados | Media |
| **13** | **Portabilidad** | Despliegue del backend en otro entorno (local a nube) | Desarrollador | Migración | Sistema operativo correctamente en nuevo entorno | Tiempo de despliegue ≤ 20 minutos | Media |
| **14** | **Usabilidad** | Administrador consulta historial de accesos | Usuario autenticado | Normal (100 eventos) | Listado mostrado completo y ordenado | ≤ 2 segundos | Alta |
| **15** | **Seguridad** | Intento de acceso concurrente con credenciales inválidas | Usuario externo | Alta carga | Acceso denegado y bloqueado | 100% de intentos fallidos registrados | Alta |

---

## 🧩 Notas adicionales

- Los **tiempos de respuesta** se miden en condiciones controladas dentro de un entorno de pruebas local con carga media.  
- Los **QR de un solo uso** se invalidan inmediatamente tras su validación o expiración.  
- Los **dispositivos lectores** deberán autenticarse mediante **API Keys** únicas por punto de acceso.  
- Los escenarios están diseñados para la **demo funcional del sistema**, enfocándose en la validación de QR, registro de eventos y seguridad en la autenticación.  
- Las **medidas de éxito** podrán ajustarse durante la fase de pruebas de rendimiento y despliegue final.  
- Todos los escenarios contribuyen a garantizar la **estabilidad, seguridad y eficiencia** del sistema frente a distintos estímulos internos y externos.

---

✍️ **Autor:** Johnatan Matheu Ruales Galvis
🎓 **Proyecto académico — Ingeniería de Software, 2025**