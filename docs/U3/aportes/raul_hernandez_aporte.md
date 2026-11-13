<!-- Archivo: docs/U3/aportes/Raul_Hernandez_Aporte.md -->
# Aporte individual — Raúl Hernández García

**Proyecto:** RE: Biblioteca (Equipo EQ08 - Pibbles)  
**Sección del proceso asignada:** Pasos 5 y 4b del TO-BE (Guardado automático con fecha y hora de entrada/salida y atención de casos excepcionales con el encargado)  
**Rol principal de la U3:** Documentación  
**Fecha:** 2026-11-05  

## 1. Información que necesito obtener (Preguntas pendientes en B1 y B4)
- **Pregunta 1:** ¿Qué información exacta se guarda hoy cuando un estudiante o docente entra o sale de la biblioteca, y qué ocurre con el registro cuando alguien se retira sin avisar en la entrada?
- **Pregunta 2:** Cuando se presenta un estudiante que sí está inscrito en el semestre pero su matrícula todavía no aparece en la lista o tiene algún problema con su credencial, ¿qué comprobante le pide el encargado y cómo registra su entrada?
- **Técnica y fuente a consultar:** Entrevista con el encargado de la biblioteca y observación del proceso en la entrada.
- **Estado:** Pendiente de realizar en campo.

## 2. Información que ya tengo (Fuentes con respaldo en B2)
- **Fuente real:**
  - `F-01`: *Propuesta Inicial del Proyecto v0* (2026-09-08) y *Acta de Organización Inicial* (2026-09-10), en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf` y `docs/U1/Acta_Organizacion_Inicial_Equipo_Clase_5_FIS_2026.pdf`.
  - `F-02`: *Tabla del proceso propuesto (`To-Be_software.pdf`)* y *Análisis individuales `U2-E02`* (2026-10-27), en `docs/U2/To-Be_software.pdf` y `docs/U2/U2-E02_RaulHernandez_Analisis.pdf`.
- **Hallazgo comprobable:** Al revisar `F-01` y `F-02` vimos que el cuello de botella central del registro actual es que depende de anotaciones manuales que dejan movimientos sin hora exacta cuando las personas entran o salen, y que en el paso 5 del TO-BE el sistema debe guardar automáticamente la fecha, la hora y el tipo de movimiento tras validar la matrícula.

## 3. Necesidad identificada (B3)
- **Necesidad `N-07`:** Se necesita que cada vez que el sistema confirme que una matrícula es válida, registre automáticamente el movimiento asociando la matrícula, el tipo de movimiento y la fecha y hora exacta del servidor para contar con historiales completos y fidedignos.

## 4. Requisito provisional y comprobación propuesta
- **RF-05 propuesto:** «El sistema debe registrar cada movimiento de entrada y salida que supere la validación, almacenando la matrícula, el tipo de movimiento y la fecha y hora exactas del servidor».
- **Comprobación propuesta:**
  - **Situación:** Un estudiante proporciona en la entrada una matrícula que acaba de ser comprobada como válida y activa en la lista escolar.
  - **Acción:** El sistema procesa la confirmación del movimiento de acceso.
  - **Resultado esperado:** Se guarda un registro en la base de datos en línea con la matrícula, el tipo de movimiento (`Entrada` o `Salida`) y la fecha y hora exactas del servidor, mostrando en pantalla el aviso de acceso confirmado.
