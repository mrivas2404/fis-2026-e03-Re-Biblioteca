<!-- Archivo: docs/U3/prototipo/Boceto_Recorrido_TO-BE_4Bloques.md -->
# Prototipo de Baja Fidelidad (4 Bloques Numerados) — Recorrido Prioritario TO-BE

**Estado del prototipo:** Borrador — pendiente de validar en campo (`B1`)  
**Proyecto:** RE: Biblioteca (Equipo EQ08 - Pibbles)  
**Responsable (Desarrollo / Prototipado):** Mario Alberto Rivas Escobar  
**Herramienta utilizada:** Excalidraw (`recorrido-principal.png` y `recorrido-principal.excalidraw`)  
**Fecha:** 2026-11-16  

---

## 1. Alcance y trazabilidad del recorrido bocetado

- **Actores participantes:** Estudiante o docente (captura de matrícula en la entrada) y personal encargado / administrativo de la biblioteca (supervisión operativa y consulta del panel semanal).
- **Requisitos funcionales y no funcionales vinculados:** `RF-01`, `RF-02`, `RF-03`, `RF-04`, `RF-05`, `RF-06` y `RNF-01`.
- **Estructura visual (cuadrícula 2x2 de pantallas):**
  - Imagen estática: `docs/U3/prototipo/recorrido-principal.png`
  - Archivo fuente editable: `docs/U3/prototipo/recorrido-principal.excalidraw`

---

## 2. Descripción de los 4 bloques numerados del recorrido TO-BE

| Bloque | Pantalla / Etapa | Elementos de interfaz y flujo operativo | Requisitos vinculados |
| :--- | :--- | :--- | :--- |
| **01** | **Inicio** (`RE: Biblioteca / Inicio`) | Vista inicial del módulo web de control de acceso. Incluye la barra superior de navegación (`Control de Acceso`, `Resumen Semanal`, `Actualizar Padrón CSV`) y la tarjeta central **«Control de Acceso - Biblioteca»** con el selector de movimiento (`Entrada` / `Salida`), el campo vacío **Matrícula Institucional** (`Ej. 241000164`) y el botón **«Validar y Registrar»**. | `RF-01`, `RF-04` |
| **02** | **Acción** (`RE: Biblioteca / Captura de Matrícula`) | El usuario selecciona el tipo de movimiento, captura su matrícula institucional en el campo activo (`241000164`) y ejecuta clic sobre el botón **«Validar y Registrar»**, mostrando debajo el indicador de proceso en curso (*«Consultando padrón escolar vigente...»*). | `RF-01` |
| **03A** | **Respuesta inmediata — Éxito `[Sí]`** (`RE: Biblioteca / Validación en Tiempo Real`) | Tarjeta verde de confirmación (**«Acceso Confirmado»**) cuando la matrícula existe y está activa en el padrón. Muestra el movimiento almacenado de forma permanente (`Entrada \| 15/11/2026 - 10:30 AM`) e indica que el registro queda protegido sin opciones de edición ni borrado. | `RF-01`, `RF-05`, `RNF-01` |
| **03B** | **Respuesta inmediata — Error / Alternativa `[No]`** (`RE: Biblioteca / Validación en Tiempo Real`) | Tarjeta roja de rechazo (**«Error: Matrícula no encontrada en padrón»**) cuando la matrícula no existe o figura inactiva. Detiene la transacción sin insertar filas en el historial y despliega dos botones de salida: **«Reintentar Captura»** y **«Registro Manual con Motivo (RF-06)»**. | `RF-03`, `RF-06` |
| **04** | **Resultado** (`RE: Biblioteca / Resumen Semanal`) | Vista del **Panel de Resumen Semanal** con 3 tarjetas superiores de indicadores (**Entradas Semana**, **Entradas Hoy** y **Rechazadas**) y la tabla inferior **Historial Inmutable de Movimientos**, desplegada en modo de solo lectura sin botones para editar o eliminar registros. | `RF-02`, `RF-03`, `RNF-01` |
