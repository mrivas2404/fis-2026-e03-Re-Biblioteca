<!-- Archivo: docs/U3/prototipo/Boceto_Recorrido_TO-BE_4Bloques.md -->
# Prototipo de Baja Fidelidad (4 Bloques Numerados) — Recorrido Prioritario TO-BE

**Estado del prototipo:** Borrador — pendiente de validar en campo (`B1`)  
**Proyecto:** RE: Biblioteca (Equipo EQ07 - Pibbles)  
**Responsable (Desarrollo / Prototipado):** Mario Alberto Rivas Escobar  
**Herramienta utilizada:** Excalidraw (`recorrido-principal.png` y `recorrido-principal.excalidraw`)  
**Fecha:** 2026-11-17  

---

## 1. Alcance y trazabilidad del recorrido bocetado

- **Actores participantes:** Estudiante o docente (captura de matrícula en la entrada) y personal encargado / administrativo de la biblioteca (supervisión operativa y consulta del panel semanal)[cite: 59].
- **Requisitos funcionales y no funcionales vinculados:** `RF-01`, `RF-02`, `RF-03`, `RF-04`, `RF-05`, `RF-06`, `RNF-01` y `RNF-02`[cite: 59].
- **Archivos del prototipo:**
  - Imagen estática: `docs/U3/prototipo/recorrido-principal.png`[cite: 59]
  - Archivo fuente editable: `docs/U3/prototipo/recorrido-principal.excalidraw`[cite: 59]
- **Secuencia de navegación (flechas de recorrido):**
  1. **`01 - Inicio` $\rightarrow$ `02 - Acción` (`Paso 1`):** El usuario selecciona el tipo de movimiento e ingresa su matrícula en el formulario principal.
  2. **`02 - Acción` $\rightarrow$ `03A - Respuesta Inmediata (Éxito)` (`[Sí] Activa`):** Al pulsar **«Validar y Registrar»**, si la matrícula existe y está activa en el padrón, el sistema confirma y guarda el acceso.
  3. **`02 - Acción` $\rightarrow$ `03B - Respuesta Inmediata (Error / Alternativa)` (`[No] Inválida / Inexistente`):** Si la matrícula no existe o figura inactiva, se bloquea la inserción en el historial y se muestran opciones de recuperación.
  4. **`03A - Respuesta Inmediata (Éxito)` $\rightarrow$ `04 - Resultado` (`Consulta posterior en Resumen Semanal`):** El encargado consulta los conteos semanales y la bitácora inmutable de accesos válidos.

---

## 2. Descripción de los 4 bloques numerados del recorrido TO-BE

| Bloque | Pantalla / Etapa | Elementos de interfaz y flujo operativo | Requisitos vinculados |
| :--- | :--- | :--- | :--- |
| **01** | **Inicio** (`RE: Biblioteca / Inicio`) | Vista inicial del módulo web de control de acceso[cite: 59]. Incluye la barra superior de navegación (`Control de Acceso`, `Resumen Semanal`, `Actualizar Padrón CSV`) y la tarjeta central **«Control de Acceso - Biblioteca»** con el selector de movimiento (`Entrada` / `Salida`), el campo vacío **Matrícula Institucional** (`Ej. 241000164`) y el botón **«Validar y Registrar»**[cite: 59]. | `RF-01`, `RF-04`, `RNF-02` |
| **02** | **Acción** (`RE: Biblioteca / Captura de Matrícula`) | El usuario mantiene seleccionado el tipo de movimiento, captura su matrícula institucional en el campo enfocado (`241000164`) y ejecuta clic sobre el botón **«Validar y Registrar [Clic]»** para disparar la consulta contra el padrón vigente[cite: 59]. | `RF-01` |
| **03A** | **Respuesta inmediata — Éxito `[Sí]`** (`RE: Biblioteca / Acceso Confirmado`) | Tarjeta verde de confirmación (**«[OK] ENTRADA REGISTRADA»**) cuando la matrícula existe y está activa en el padrón[cite: 59]. Muestra la matrícula validada, el tipo de movimiento, la fecha y hora exacta del servidor (`17/11/2026 09:15:22`), el aviso de historial protegido sin borrado y el botón **«Ir a Resumen Semanal (04)»**. | `RF-01`, `RF-05`, `RNF-01`[cite: 59] |
| **03B** | **Respuesta inmediata — Error / Alternativa `[No]`** (`RE: Biblioteca / Matrícula Rechazada`) | Tarjeta roja de rechazo (**«[!] ERROR: MATRÍCULA NO ENCONTRADA»**) cuando la matrícula no existe o figura inactiva[cite: 59]. Detiene la transacción sin insertar filas en el historial, indica acudir con el encargado y despliega dos botones de salida: **«Reintentar»** y **«Manual (RF-06)»**. | `RF-03`, `RF-06`[cite: 59] |
| **04** | **Resultado** (`RE: Biblioteca / Resumen Semanal e Historial Inmutable`) | Vista de consulta posterior con los indicadores superiores (**Total Entradas Válidas** y **Desglose diario**, excluyendo intentos rechazados por `RF-03`) y la tabla inferior de registros con matrícula, movimiento, fecha/hora del servidor (`RF-05`) y estado bloqueado de solo lectura (`[Bloqueado: Sin borrar/editar]`) sin botones para editar ni eliminar registros[cite: 59]. | `RF-02`, `RF-03`, `RF-05`, `RNF-01` |
