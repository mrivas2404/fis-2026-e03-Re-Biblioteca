<!-- Archivo: docs/U3/prototipo/Boceto_Recorrido_TO-BE_4Bloques.md -->
# Prototipo de Baja Fidelidad (4 Bloques Numerados) — Recorrido Prioritario TO-BE

**Estado del prototipo:** Borrador — pendiente de validar en campo (`B1`)  
**Proyecto:** RE: Biblioteca (Equipo EQ08 - Pibbles)  
**Responsable (Desarrollo / Prototipado):** Mario Alberto Rivas Escobar  
**Herramienta utilizada:** Excalidraw (`recorrido-principal.png` y `recorrido-principal.excalidraw`)  
**Fecha:** 2026-11-12  

---

## 1. Alcance y trazabilidad del recorrido bocetado

- **Actores participantes:** Estudiante o docente (captura de matrícula en la entrada) y personal encargado / administrativo de la biblioteca (supervisión operativa y consulta del resumen semanal).
- **Requisitos funcionales y no funcionales vinculados:** `RF-01`, `RF-02`, `RF-03`, `RF-05`, `RF-06` y `RNF-01`.
- **Archivos gráficos adjuntos en esta carpeta:**
  - Imagen estática: `docs/U3/prototipo/recorrido-principal.png`
  - Archivo fuente editable: `docs/U3/prototipo/recorrido-principal.excalidraw`

---

## 2. Descripción de los 4 bloques numerados del recorrido TO-BE

| Bloque | Nombre de etapa | Descripción operativa y elementos en pantalla | Requisitos vinculados |
| :--- | :--- | :--- | :--- |
| **01** | **Inicio** | Pantalla principal del módulo web de control de acceso en la computadora de la entrada. Muestra el título del sistema, el selector de tipo de movimiento (`Entrada` / `Salida`), el indicador de estado de conexión y los accesos superiores para el personal autorizado («Actualizar padrón CSV» y «Ver Resumen Semanal»). | `RF-01`, `RF-04` |
| **02** | **Acción** | El usuario selecciona el tipo de movimiento, introduce su matrícula institucional en el campo de captura (ej. `241000164` o `00000000`) y presiona el botón principal **«Validar y Registrar»** para disparar la consulta contra el padrón escolar vigente. | `RF-01` |
| **03A** | **Respuesta inmediata (Éxito — `[Sí]`)** | Si la matrícula existe y figura como activa en el padrón, el sistema registra de inmediato el movimiento con la fecha y hora exactas del servidor y muestra un mensaje verde de confirmación en pantalla indicando que el acceso quedó almacenado de forma permanente (sin botones de eliminación ni edición). | `RF-01`, `RF-05`, `RNF-01` |
| **03B** | **Respuesta inmediata (Error / Alternativa — `[No]`)** | Si la matrícula no existe o aparece inactiva, el sistema detiene la transacción sin insertar filas en la base de datos y despliega una alerta roja explicativa: *«Error: Matrícula no encontrada en el padrón escolar activo»*. Ofrece dos salidas: botón para reintentar la captura tras verificar la credencial física o el acceso supervisado para el encargado («Registro manual con motivo obligatorio»). | `RF-03`, `RF-06` |
| **04** | **Resultado** | Vista de consulta administrativa (**Resumen Semanal e Historial**), donde se visualiza el conteo total y diario de entradas válidas registradas en la semana (excluyendo los intentos rechazados) junto con la tabla del historial inmutable de movimientos. | `RF-02`, `RF-05`, `RNF-01` |
