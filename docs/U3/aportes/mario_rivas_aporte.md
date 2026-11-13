# Aporte individual — Mario Alberto Rivas Escobar

**Proyecto:** RE: Biblioteca (Equipo EQ08 - Pibbles)  
**Sección del proceso asignada:** Pasos 4 y 4a del TO-BE (Manejo de excepción en salida `[No]` ante matrículas inválidas, inmutabilidad del historial y diseño del prototipo TO-BE)  
**Rol principal de la U3:** Desarrollo / Prototipo  
**Fecha:** 2026-11-05  

## 1. Información que necesito obtener (Preguntas pendientes en B1 y B4)
- **Pregunta 1:** ¿Qué sucede actualmente en la entrada de la biblioteca cuando una persona proporciona un dato incorrecto o no válido, y qué información necesita revisar el encargado para verificar su credencial física?
- **Pregunta 2:** ¿Quiénes tienen acceso hoy a la computadora o archivo local donde se almacena el historial de la biblioteca y quién autoriza o realiza modificaciones o borrados de registros?
- **Técnica y fuente a consultar:** Entrevista estructurada y observación directa con el encargado de la biblioteca escolar.
- **Estado:** Pendiente de aplicación presencial.

## 2. Información que ya tengo (Fuentes con respaldo en B2)
- **Fuente real:**
  - `F-01`: *Propuesta Inicial del Proyecto v0* (2026-09-08, Apartados A.2 y B.6), en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf`.
  - `F-02`: *Expediente de Modelo de Negocio AS-IS y TO-BE (`U2-E01`)* y *Tabla `To-Be_software.pdf`* (2026-10-27), en `docs/U2/U2-E01_MarioAlbertoRivasEscobar.pdf` y `docs/U2/To-Be_software.pdf`.
- **Hallazgo comprobable:** En `F-01` y `F-02` se estableció que el archivo local actual permite guardar accesos sin verificar la vigencia de la matrícula en el padrón oficial y carece de restricciones contra la eliminación o edición de filas históricas. En el diagrama TO-BE (`F-02`) se determinó que cuando el rombo de decisión evalúa `[No]`, el sistema debe detener la transacción y desplegar un aviso de error en pantalla.

## 3. Necesidad identificada (B3)
- **Necesidad `N-03`:** Se requiere que el sistema web detenga automáticamente el guardado y muestre un aviso de error en pantalla cuando la matrícula ingresada no exista o figure como inactiva en el padrón escolar, evitando almacenar registros inválidos en el historial.

## 4. Requisito provisional y comprobación propuesta
- **RF-03 propuesto:** «El sistema debe detener la transacción de registro y mostrar un aviso de error en pantalla cuando la matrícula ingresada no exista o se encuentre inactiva en el padrón escolar vigente».
- **Comprobación propuesta:**
  - **Situación:** Se intenta registrar un acceso con una matrícula inexistente (`00000000`) o con estatus «Inactivo/Baja» en el padrón escolar.
  - **Acción:** El usuario o encargado presiona el botón de confirmación de acceso en la interfaz web.
  - **Resultado esperado:** El sistema detiene la transacción, no inserta ninguna fila en el historial de la base de datos y muestra en pantalla el aviso: «Error: Matrícula no encontrada en el padrón escolar activo».
