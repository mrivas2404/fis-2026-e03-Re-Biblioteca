<!-- Archivo: docs/U3/aportes/Alvaro_Castaneda_Aporte.md -->
# Aporte individual — Álvaro Emiliano Castañeda Saavedra

**Proyecto:** RE: Biblioteca (Equipo EQ08 - Pibbles)  
**Sección del proceso asignada:** Pasos 2 y 3 del TO-BE (Validación de matrícula en la entrada de la biblioteca y resumen semanal de entradas)  
**Rol principal de la U3:** Coordinación  
**Fecha:** 2026-11-05  

## 1. Información que necesito obtener (Preguntas pendientes en B1 y B4)
- **Pregunta 1:** ¿Cómo empieza y termina hoy el registro cuando una persona llega a la entrada de la biblioteca, qué dato le piden para anotarla (matrícula en teclado, código de barras o RFID) y qué hace el encargado cuando alguien escribe mal su número?
- **Pregunta 2:** ¿Qué información necesita ver el personal administrativo cada semana en el resumen de entradas registradas (solo el total de personas por día o también separado por carrera y turno)?
- **Técnica y fuente a consultar:** Entrevista breve y observación directa con el encargado y con el personal administrativo de la biblioteca.
- **Estado:** Pendiente de realizar en campo.

## 2. Información que ya tengo (Fuentes con respaldo en B2)
- **Fuente real:**
  - `F-01`: *Propuesta Inicial del Proyecto v0* (2026-09-08) y *Acta de organización inicial* (2026-09-10), en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf` y `docs/U1/Acta_Organizacion_Inicial_Equipo_Clase_5_FIS_2026.pdf`.
  - `F-02`: *Expediente U2-E01* y *Análisis individual U2-E02* (2026-10-27), en `docs/U2/U2-E02_AlvaroCastaneda_Analisis.pdf`.
  - `F-04`: Guía técnica de *IBM (2025), ¿Qué es la validación de datos?* (apartado «Comprobaciones de códigos»).
- **Hallazgo comprobable:** En `F-01` y `F-02` está documentado que hoy el registro de entrada es local y no comprueba si la matrícula existe en la lista de la escuela antes de guardarla, lo que impide obtener un resumen semanal confiable. Con `F-04` (IBM) se respalda validar el dato comparándolo contra una lista de valores aceptables.

## 3. Necesidad identificada (B3)
- **Necesidad `N-01`:** Necesitamos que cuando una persona se identifique en la entrada, el sistema compruebe automáticamente que su matrícula esté en la lista de matrículas válidas de la escuela antes de guardar el registro, para que solo cuenten entradas reales en el resumen semanal.

## 4. Requisito provisional y comprobación propuesta
- **RF-01 propuesto:** «El sistema debe comprobar que la matrícula capturada en la entrada exista y esté activa en la lista de matrículas válidas de la escuela antes de guardar el registro de acceso».
- **Comprobación propuesta:**
  - **Situación:** Existe una alumna inscrita cuya matrícula (`241000164`) aparece como activa en la lista de matrículas válidas de la escuela.
  - **Acción:** La alumna escribe la matrícula `241000164` en la pantalla de entrada y presiona el botón para registrar su acceso.
  - **Resultado esperado:** El sistema comprueba que la matrícula está en la lista, guarda la entrada con fecha y hora y muestra en pantalla la confirmación de entrada registrada.
