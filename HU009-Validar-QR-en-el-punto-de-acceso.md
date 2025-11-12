| **ID** | **Historia de Usuario** | **Descripción** |
|---|---|---|
| **[HU009](https://github.com/migueltovarb/ISWDISENO202502-2Matheu2b2t/issues/9)** | **Validar QR en el punto de acceso** | Como **dispositivo lector**, quiero enviar el <b>código QR</b> al backend para validar si la persona tiene <b>permiso de ingreso</b>. |
| **Criterios de Aceptación** | <ul><li>El lector envía <code>code</code> + <b>API Key</b> válida.</li><li>Backend verifica <b>autenticidad</b>, <b>vigencia</b> y <b>uso</b> del token.</li><li>Respuesta: <b>“PERMITIDO”</b> o <b>“DENEGADO”</b> con <b>motivo</b>.</li><li>Registrar <b>EventoAcceso</b> (fecha, punto, resultado).</li></ul> |  |
| **Prioridad** | Must Have |  |