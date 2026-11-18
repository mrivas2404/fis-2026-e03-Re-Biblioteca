# Aporte individual — Justin Emmanuel Núñez Díaz

**Proyecto:** RE: Biblioteca (Equipo 7 — `EQ07 - Pibbles`)  
**Sección del proceso asignada:** Paso 3 del TO-BE (Suministro del padrón de matrículas vigentes y continuidad ante caída de red)  
**Rol principal de la U3:** Análisis y apoyo QA  
**Fecha:** 2026-11-12  

## 1. Información que necesito obtener (Preguntas pendientes en B1 y B4)
- **Pregunta 1:** ¿Quién autoriza en Control Escolar la consulta o entrega de la lista de matrículas activas cada semestre y bajo qué formato pueden compartirla sin infringir las políticas de su red?
- **Pregunta 2:** ¿Qué sucede hoy en el mostrador de la biblioteca cuando falla el servicio de internet o la computadora de registro, y cuánto tiempo duran normalmente esas fallas?
- **Técnica elegida y motivo:** Consulta técnica en Control Escolar y entrevista corta con el encargado de la biblioteca, porque permiten conocer directamente las restricciones de red de la escuela y la frecuencia real de cortes de internet en el área de acceso.
- **Fuente a consultar:** Responsable de Control Escolar y personal encargado de la biblioteca.
- **Fecha prevista o estado:** Pendiente (programada en la tabla `B1. Plan de obtención` del documento `U3-E01`).

## 2. Información que ya tengo (Fuentes con respaldo en B2)
- **Fuente real:**
  - `F-01`: *Propuesta Inicial del Proyecto v0* (fecha real: `2026-09-08`, Secciones 8 y 9), en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf`.
  - `F-03`: *Investigación de Herramientas y Dificultad Técnica (`Pibbles_C6-A01_Investigacion.pdf`)* (fecha real: `2026-09-16`, Sección 3), en `docs/U1/Pibbles_C6-A01_Investigacion.pdf`.
  - `F-02`: *Análisis individual de reglas, riesgos y factibilidad (`U2-E02`)* (fecha real: `2026-10-27`, Tabla 1 de riesgos), en `docs/U2/U2-E02_JustinNunez_Analisis.pdf`.
- **Hallazgo comprobable:** En la investigación técnica `F-03` comprobamos que los firewalls institucionales bloquean las conexiones externas directas hacia la base de datos local de la escuela, por lo que una solución viable es actualizar el padrón cargando periódicamente un archivo exportado en formato CSV o JSON. Además, en `F-01` y `F-02` documentamos que el sistema web depende de la red y que una caída de internet detendría la fila de entrada si no cuenta con guardado temporal en caché local.

## 3. Necesidades identificadas (B3)
- **Necesidad `N-05`:** El sistema necesita permitir que el personal autorizado importe y actualice la lista de matrículas vigentes al inicio de cada semestre mediante un archivo estructurado CSV o JSON (`F-01, F-03 → N-05`).
- **Necesidad `N-06`:** El proceso necesita conservar temporalmente en la memoria local del navegador (caché) los registros capturados durante una caída de internet y subirlos automáticamente a la nube al regresar la conexión (`F-01, F-02, F-04 → N-06`).

## 4. Dos requisitos propuestos y criterios de aceptación (Dado / Cuando / Entonces)
- **RF-04 (Funcional | Prioridad P2 | Origen: `F-01, F-03 → N-05` | Estado: Por validar):**
  - *Enunciado:* «El sistema debe permitir al personal autorizado importar y actualizar el padrón de matrículas vigentes mediante la carga de un archivo estructurado en formato CSV o JSON emitido por Control Escolar».
  - *Criterio (Éxito y alternativa):* **Dado** un archivo `padron_semestre.csv` con columnas válidas (`matricula`, `nombre`, `carrera`, `estado`), **Cuando** el encargado lo importa en la `Vista 01`, **Entonces** se actualiza el padrón y muestra el total cargado; si falta la columna `matricula`, rechaza la carga y avisa en texto.
- **RNF-02 (No Funcional - Disponibilidad | Prioridad P2 | Origen: `F-01, F-02, F-04 → N-06` | Estado: Propuesto):**
  - *Enunciado:* «El sistema debe conservar temporalmente en el almacenamiento local del navegador (caché) los registros de acceso capturados durante una interrupción de internet y sincronizarlos con la base de datos en línea al restablecerse la red».
  - *Criterio (Comprobación):* **Dado** que se desconecta la red en la computadora de entrada, **Cuando** se registra un acceso válido y luego vuelve el internet, **Entonces** el registro se guarda en caché local como «Pendiente de sincronizar» y se sube automáticamente al reconectar.
