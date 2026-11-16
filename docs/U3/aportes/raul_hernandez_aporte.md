# Aporte individual — Raúl Hernández García

**Proyecto:** RE: Biblioteca (Equipo 7 — EQ07 - Pibbles)  
**Sección del proceso asignada:** Pasos 5 y 4b del TO-BE (Guardado automático con fecha y hora de entrada/salida y atención de casos excepcionales con el encargado)  
**Rol principal de la U3:** Documentación  
**Fecha:** 2026-11-12  

---

## 1. Información que necesito obtener (Preguntas pendientes en B1 y B4)

- **Pregunta 1:** ¿Qué información exacta se guarda hoy cuando un estudiante o docente entra o sale de la biblioteca, y qué ocurre con el registro cuando alguien se retira sin avisar en la entrada?
- **Pregunta 2:** Cuando se presenta un estudiante que sí está inscrito en el semestre pero su matrícula todavía no aparece en la lista o tiene algún problema con su credencial, ¿qué comprobante le pide el encargado y cómo registra su entrada?
- **Técnica elegida y motivo:** Entrevista con el encargado de la biblioteca y observación del proceso en la entrada, porque el encargado conoce de primera mano los casos especiales que pasan a diario con los alumnos y nos puede confirmar cómo los atiende hoy.
- **Fuente a consultar:** Personal encargado de la biblioteca escolar.
- **Fecha prevista o estado:** Pendiente de realizar en campo (registrada en el apartado B1. Plan de obtención de U3-E01).

---

## 2. Información que ya tengo (Fuentes con respaldo en B2)

- **Fuente real:**
  - **F-01:** Propuesta Inicial del Proyecto v0 (fecha real: 2026-09-08) y Acta de Organización Inicial (fecha real: 2026-09-10), respaldadas en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf` y `docs/U1/Acta_Organizacion_Inicial_Equipo_Clase_5_FIS_2026.pdf`.
  - **F-02:** Tabla del proceso propuesto (`To-Be_software.pdf`) y Análisis individuales U2-E02 (fecha real: 2026-10-27), respaldados en `docs/U2/To-Be_software.pdf` y `docs/U2/U2-E02_RaulHernandez_Analisis.pdf`.
- **Hallazgo comprobable:** Al revisar F-01 y F-02 vimos que el cuello de botella central del registro actual es que depende de anotaciones manuales que dejan movimientos sin hora exacta cuando las personas entran o salen, y que en el paso 5 del TO-BE el sistema debe guardar automáticamente la fecha, la hora y el tipo de movimiento tras validar la matrícula.

---

## 3. Necesidades identificadas (B3)

- **Necesidad N-07:** Se necesita que cada vez que el sistema confirme que una matrícula es válida, registre automáticamente el movimiento asociando la matrícula, el tipo de movimiento y la fecha y hora exacta del servidor (F-01, F-02 → N-07).
- **Necesidad N-08:** Se necesita que el encargado cuente con una función controlada para registrar manualmente el acceso de un alumno válido cuando haya un problema con su credencial o con la actualización de la lista, exigiendo escribir el motivo antes de guardar (F-02 → N-08).

---

## 4. Dos requisitos propuestos y criterios de aceptación (Dado / Cuando / Entonces)

- **RF-05 (Funcional | Prioridad P1 | Origen: F-01, F-02 → N-07 | Estado: Por validar):**
  - **Enunciado:** «El sistema debe registrar cada movimiento de entrada y salida que supere la validación, almacenando la matrícula, el tipo de movimiento y la fecha y hora exactas del servidor».
  - **Criterio (Éxito):** Dado que un estudiante proporciona una matrícula que acaba de ser comprobada como válida por RF-01, Cuando el sistema procesa el guardado del movimiento, Entonces se guarda una fila nueva en la base de datos en línea con folio, matrícula, movimiento y fecha/hora del servidor (Vista 03A y Vista 04).

- **RF-06 (Funcional | Prioridad P3 | Origen: F-02 → N-08 | Estado: Propuesto):**
  - **Enunciado:** «El sistema debe permitir al encargado de la biblioteca registrar manualmente un acceso excepcional cuando un alumno inscrito presente un problema con su credencial o lista, exigiendo anotar el motivo antes de guardar».
  - **Criterio (Éxito y alternativa):** Dado que el encargado abre «Registro manual con motivo» (Vista 03B), Cuando escribe la matrícula y el motivo «Presenta horario oficial vigente», Entonces se guarda la entrada marcada como manual; pero si deja el motivo vacío, el sistema impide guardar y pide escribirlo.