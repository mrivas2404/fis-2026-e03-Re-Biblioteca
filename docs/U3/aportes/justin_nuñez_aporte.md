<!-- Archivo: docs/U3/aportes/Justin_Nunez_Aporte.md -->
# Aporte individual — Justin Emmanuel Núñez Díaz

**Proyecto:** RE: Biblioteca (Equipo EQ08/07? - Pibbles)  
**Sección del proceso asignada:** Paso 3 del TO-BE 
**Rol principal de la U3:** Análisis  
**Fecha:** 2026-11-05  

## 1. Información que necesito obtener 
- **Pregunta 1:** ¿Quién autoriza en Control Escolar la consulta o entrega de la lista de matrículas activas cada semestre y bajo qué formato pueden compartirla sin infringir las políticas de su red?
- **Pregunta 2:** ¿Qué sucede en el mostrador de la biblioteca cuando falla el servicio de internet o la computadora de registro, y cuánto tiempo duran normalmente esas fallas?
- **Técnica y fuente a consultar:** Consulta en **Control Escolar** y entrevista corta con el encargado de la biblioteca.
- **Estado:** Pendiente

## 2. Información que ya tengo 
- **Fuentes:**
  - `F-01`: *Propuesta Inicial del Proyecto v0* (2026-09-08, Secciones 8 y 9), en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf`.
  - `F-03`: *Investigación de Herramientas y Dificultad Técnica (`Pibbles_C6-A01_Investigacion.pdf`)*, en `docs/U1/Pibbles_C6-A01_Investigacion.pdf`.
- **Hallazgo comprobable:** En la investigación técnica `F-03` comprobamos que los firewalls institucionales bloquean las conexiones externas directas hacia la base de datos local de la escuela, por lo que una solución viable es actualizar el padrón cargando periódicamente un archivo exportado en formato CSV o JSON.

## 3. Necesidad identificada
- **Necesidad `N-05`:** El sistema necesita permitir que el personal autorizado importe y actualice la lista de matrículas vigentes al inicio de cada semestre mediante un archivo estructurado CSV o JSON, sin depender de una conexión directa bloqueada por firewalls.

## 4. Requisito provisional y comprobación propuesta
- **RF-04 propuesto:** El sistema debe permitir al personal autorizado importar y actualizar el padrón de matrículas vigentes mediante la carga de un archivo estructurado en formato CSV o JSON emitido por Control Escolar.
- **Comprobación propuesta:**
  - **Situación:** El encargado cuenta con un archivo `padron_semestre.csv` emitido por Control Escolar con las columnas de matrícula, nombre, carrera y estado.
  - **Acción:** El encargado selecciona el archivo en la opción: Actualizar lista de matrículas» y confirma la importación.
  - **Resultado esperado:** El sistema comprueba las columnas del archivo, actualiza el padrón de consulta y muestra un aviso con el total de matrículas cargadas.
