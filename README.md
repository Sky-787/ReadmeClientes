# TC-CLI-01 — Agendar cita en taller (desde la perspectiva del Cliente)

## Descripción
Como **cliente**, quiero **agendar una cita en el taller** seleccionando una fecha y franja horaria, indicar el modelo y los síntomas de mi equipo y adjuntar una foto, para **recibir la confirmación** de la cita.

---

## Precondiciones
- El cliente tiene **cuenta registrada** y **sesión iniciada**.
- La sección **"Agendar Cita"** está visible en la interfaz del cliente.
- Existen **franjas horarias disponibles** para la fecha seleccionada.
- El cliente cuenta con la información del **modelo del equipo** y una **foto** en formato JPG o PNG (máx. 5 MB).

---

## Datos de entrada
| Campo | Valor de ejemplo |
|--------|------------------|
| Usuario / Email | cliente.test@ejemplo.com |
| Fecha solicitada | 2025-11-05 |
| Franja horaria | 10:00 – 11:00 |
| Tipo de cita | Cita en taller |
| Modelo | Dell Inspiron 15 |
| Síntomas | No enciende |
| Archivo adjunto | foto_equipo.jpg (2 MB, JPG) |

---

## Proceso (paso a paso)
1. Iniciar sesión con el usuario `cliente.test@ejemplo.com`.
2. En el menú principal, seleccionar **“Agendar Cita”**.
3. Escoger la opción **“Cita en taller”**.
4. En el calendario, elegir la fecha **2025-11-05**.
5. Seleccionar la franja horaria **10:00 – 11:00**.
6. Completar el formulario con:
   - Modelo: `Dell Inspiron 15`
   - Síntomas: `No enciende`
7. Adjuntar la imagen **foto_equipo.jpg**.
8. Revisar los datos y pulsar **“Confirmar Cita”**.
9. Verificar el mensaje de confirmación en pantalla.
10. Ir a la sección **“Mis Citas”** y comprobar que la cita aparece registrada.
11. Revisar el correo electrónico para confirmar la recepción del mensaje de confirmación.

---

## Resultado Obtenido (RO)
- El sistema muestra el mensaje:  
  **“Tu cita ha sido agendada con éxito.”**
- La cita aparece listada en **Mis Citas** con la fecha y franja correctas.
- El cliente recibe un **correo de confirmación** con los detalles de la cita (fecha, franja, modelo, síntomas, e ID de cita).

---

## Resultado Esperado (RE)
- Confirmación en pantalla y registro correcto de la cita.  
- La cita visible en el módulo **“Mis Citas”**.  
- El correo de confirmación enviado correctamente, con los detalles completos.  
- La imagen adjunta almacenada y accesible desde el panel técnico.

---

## Contraste (RO – RE)
| Comparación | Resultado |
|--------------|------------|
| Coinciden todos los elementos esperados | **OK** |
| Falla en algún punto (mensaje, registro, correo, imagen) | **Error** — Documentar evidencia (capturas, logs, hora, usuario) |

> En caso de error: adjuntar capturas de pantalla de la UI, comprobante de “Mis Citas” y verificación del correo recibido o ausente.

---

## Estado de ejecución
| Estado | Ejecutado por | Fecha | Observaciones |
|---------|----------------|--------|----------------|
| Pendiente | _QA Team / Cliente tester_ | _–_ | Listo para ejecutar en ambiente de pruebas (staging). |

---
