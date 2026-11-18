<!-- Archivo: docs/U3/aportes/Mario_Rivas_Aporte.md -->
# Aporte individual — Mario Alberto Rivas Escobar

**Proyecto:** RE: Biblioteca (Equipo 7 — `EQ07 - Pibbles`)  
**Sección del proceso asignada:** Pasos 4 y 4a del TO-BE (Manejo de excepción en salida `[No]` ante matrículas inválidas, inmutabilidad del historial en la nube y diseño del prototipo TO-BE en 4 bloques)  
**Rol principal de la U3:** Desarrollo / Prototipo  
**Fecha:** 2026-11-14  

## 1. Información que necesito obtener (Preguntas pendientes en B1 y B4)
- **Pregunta 1:** ¿Qué sucede actualmente en la entrada de la biblioteca cuando una persona proporciona un dato incorrecto o no válido, y qué información necesita revisar el encargado para verificar su credencial física?
- **Pregunta 2:** ¿Quiénes tienen acceso hoy a la computadora o archivo local donde se almacena el historial de la biblioteca y quién autoriza o realiza modificaciones o borrados de registros?
- **Técnica elegida y motivo:** Entrevista estructurada con el encargado y observación directa del archivo local en el módulo de entrada, ya que permite confirmar cómo se manejan los errores de identificación en mostrador y comprobar si el archivo actual permite editar o suprimir filas sin dejar rastro.
- **Fuente a consultar:** Personal encargado de la biblioteca escolar.
- **Fecha prevista o estado:** Pendiente de aplicación presencial (registrada en `B1. Plan de obtención` y `B4. Pendientes` de `U3-E01`).

## 2. Información que ya tengo (Fuentes con respaldo en B2)
- **Fuente real:**
  - `F-01`: *Propuesta Inicial del Proyecto v0* (fecha real: `2026-09-08`, Apartados A.2 y B.6), en `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf`.
  - `F-02`: *Expediente de Modelo de Negocio AS-IS y TO-BE (`U2-E01`)* y *Tabla `To-Be_software.pdf`* (fecha real: `2026-10-27`), en `docs/U2/U2-E01_MarioAlbertoRivasEscobar.pdf` y `docs/U2/To-Be_software.pdf`.
  - `F-04`: Documentación técnica de *IBM (2025), Validación de datos* (consultada el `2026-10-27`).
- **Hallazgo comprobable:** En `F-01` y `F-02` se estableció que el archivo local actual permite guardar accesos sin verificar la vigencia de la matrícula en el padrón oficial y carece de restricciones contra la eliminación o edición de filas históricas. En el diagrama TO-BE (`F-02`) se determinó que cuando el rombo de decisión evalúa `[No]`, el sistema debe detener la transacción y desplegar un aviso de error en pantalla mediante texto explicativo.

## 3. Necesidades identificadas (B3)
- **Necesidad `N-03`:** Se requiere que el sistema web detenga automáticamente el guardado y muestre un aviso de error en texto cuando la matrícula ingresada no exista o figure como inactiva en el padrón escolar (`F-02, F-04 → N-03`).
- **Necesidad `N-04`:** Se requiere que los registros confirmados se almacenen en la base de datos relacional en la nube eliminando los privilegios de borrado (`DELETE`) y modificación (`UPDATE`) sobre filas pasadas (`F-01, F-02 → N-04`).

## 4. Dos requisitos propuestos y criterios de aceptación (Dado / Cuando / Entonces)
- **RF-03 (Funcional | Prioridad P1 | Origen: `F-02, F-04 → N-03` | Estado: Por validar):**
  - *Enunciado:* «El sistema debe detener la transacción de registro y mostrar un aviso de error mediante texto en pantalla cuando la matrícula ingresada no exista o se encuentre inactiva en el padrón escolar vigente».
  - *Criterio de aceptación (Caso de rechazo / bloqueo):* **Dado** que un usuario introduce una matrícula inexistente (`00000000`) o con estatus «Inactivo/Baja» en el padrón escolar, **Cuando** presiona el botón «Validar y Registrar», **Entonces** el sistema detiene la transacción sin insertar filas en el historial y muestra en texto: «Error: La matrícula ingresada no se encuentra activa en la lista oficial de la escuela».
  - *Criterio de aceptación (Alternativa de reintento):* **Dado** que se mostró el aviso de error en pantalla (`03B`), **Cuando** el encargado verifica la credencial física y el usuario selecciona «Reintentar captura», **Entonces** el sistema limpia el campo de matrícula y regresa al estado de captura (`02`).
- **RNF-01 (No Funcional - Seguridad/Integridad | Prioridad P1 | Origen: `F-01, F-02 → N-04` | Estado: Propuesto):**
  - *Enunciado:* «El sistema debe restringir en la base de datos en la nube los permisos de eliminación (`DELETE`) y modificación (`UPDATE`) sobre los registros de acceso ya guardados y omitir controles de borrado en la interfaz operativa».
  - *Criterio de aceptación:* **Dado** que existe un registro de acceso previamente guardado en el historial, **Cuando** el operador consulta la vista de registros (`04`) o el usuario de aplicación intenta ejecutar `DELETE`/`UPDATE`, **Entonces** la pantalla no muestra botones de eliminar/editar filas y el motor de base de datos rechaza la instrucción por falta de privilegios.