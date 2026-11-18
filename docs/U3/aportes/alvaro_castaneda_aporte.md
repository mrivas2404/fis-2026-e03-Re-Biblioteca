<!-- Archivo: docs/U3/aportes/alvaro_castaneda_aporte.md -->
# Aporte individual — Alvaro Emiliano Castaneda Saavedra

**Proyecto:** RE: Biblioteca (Equipo 7 — `EQ07 - Pibbles`)  
**Sección del proceso asignada:** Pasos 2 y 3 del TO-BE (Validación de matrícula en la entrada de la biblioteca y resumen semanal de entradas registradas)  
**Rol principal de la U3:** Coordinación  
**Fecha:** 2026-11-12  

## 1. Información que necesito obtener (Preguntas pendientes en B1 y B4)
- **Pregunta 1:** ¿Cómo empieza y termina hoy el registro cuando una persona llega a la entrada de la biblioteca, qué dato le piden para anotarla (matrícula escrita en teclado, código de barras o RFID) y qué hace el encargado cuando alguien escribe mal su número?
- **Pregunta 2:** ¿Qué información necesita ver el personal administrativo cada semana en el resumen de entradas registradas (solo el total de personas por día o también separado por carrera y turno)?
- **Técnica elegida y motivo:** Entrevista breve y observación directa en la entrada de la biblioteca. Elegí estas dos técnicas porque viendo el equipo que usan hoy en la puerta y haciéndole dos preguntas directas al encargado y a administración podemos confirmar rápido qué dato se captura y qué quieren ver en el resumen semanal sin quitarles tiempo.
- **Fuente a consultar:** Personal encargado de la biblioteca y personal administrativo de la biblioteca.
- **Fecha prevista o estado:** Pendiente de realizar en campo (registrada en la tabla `B1. Plan de obtención` de `U3-E01`).

## 2. Información que ya tengo (Fuentes con respaldo en B2)
- **Fuente real:**
  - `F-01`: *Propuesta Inicial del Proyecto v0* (fecha real: `2026-09-08`) y *Acta de organización inicial* (fecha real: `2026-09-10`), respaldadas en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf` y `docs/U1/Acta_Organizacion_Inicial_Equipo_Clase_5_FIS_2026.pdf`.
  - `F-02`: *Expediente del modelo de negocio `U2-E01`* y *Análisis individual `U2-E02`* (fecha real: `2026-10-27`), respaldados en `docs/U2/U2-E01_MarioAlbertoRivasEscobar.pdf` y `docs/U2/U2-E02_AlvaroCastaneda_Analisis.pdf`.
  - `F-04`: Guía técnica de *IBM (2025), ¿Qué es la validación de datos?* (consultada el `2026-10-27`), apartado «Comprobaciones de códigos».
- **Hallazgo comprobable:** En `F-01` y `F-02` está documentado que hoy el registro de entrada es local y no comprueba si la matrícula existe en la lista de matrículas válidas de la escuela antes de guardarla, lo que impide obtener un resumen semanal confiable. Además, con la fuente de IBM (`F-04`) comprobamos que una forma estándar de validar un dato antes de guardarlo es compararlo contra una lista de valores aceptables (como la lista de matrículas de la escuela).
- **Dudas:** Falta confirmar en la biblioteca si ya tienen lector físico o usan teclado, cómo nos darán la lista de matrículas y qué columnas debe llevar la tabla del resumen semanal.

## 3. Necesidades identificadas (B3)
- **Necesidad `N-01`:** Necesitamos que cuando una persona se identifique en la entrada, el sistema compruebe automáticamente que su matrícula esté en la lista de matrículas válidas de la escuela antes de guardar el registro (`F-01, F-02, F-04 → N-01`).
- **Necesidad `N-02`:** Necesitamos que la página web muestre un resumen semanal de las entradas registradas donde solo se cuenten las entradas que sí pasaron la validación de matrícula (`F-01, F-02 → N-02`).

## 4. Dos requisitos propuestos y criterios de aceptación (Dado / Cuando / Entonces)
- **RF-01 (Funcional | Prioridad P1 | Origen: `F-01, F-02, F-04 → N-01` | Estado: Por validar):**
  - *Enunciado:* «El sistema debe comprobar que la matrícula capturada en la entrada exista y esté activa en la lista de matrículas válidas de la escuela antes de guardar el registro de acceso».
  - *Criterio (Éxito):* **Dado** que una alumna inscrita llega a la entrada y su matrícula (`241000164`) está activa en la lista de la escuela, **Cuando** escribe `241000164` en la pantalla (`Vista 02`) y presiona «Validar y Registrar», **Entonces** el sistema encuentra la matrícula, autoriza guardar la entrada y muestra la confirmación (`Vista 03A`).
  - *Criterio (Alternativa):* **Dado** que la persona deja vacío el campo de matrícula, **Cuando** intenta presionar «Validar y Registrar», **Entonces** el sistema no envía la consulta y muestra un texto pidiendo escribir la matrícula.
- **RF-02 (Funcional | Prioridad P2 | Origen: `F-01, F-02 → N-02` | Estado: Por validar):**
  - *Enunciado:* «El sistema debe mostrar en pantalla un resumen semanal con el conteo de las entradas registradas que pasaron la validación de matrícula para consulta del personal administrativo».
  - *Criterio (Éxito):* **Dado** que existen entradas validadas y guardadas en la semana y también intentos rechazados por matrícula mal escrita, **Cuando** administración o el encargado abre «Resumen semanal» (`Vista 04`), **Entonces** el sistema muestra el conteo por día sumando únicamente las entradas válidas y excluyendo las rechazadas.
