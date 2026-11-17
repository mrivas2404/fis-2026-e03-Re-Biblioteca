<!-- Archivo: docs/U3/U3-E01_ReBiblioteca_Requisitos.md -->

# U3. Especificación de requisitos — RE: Biblioteca

**Versión:** 1.0 (Especificación integrada A–I)  
**Fecha:** 2026-11-15  
**Equipo:** Equipo 7 (EQ07 - Pibbles)  
**Estado:** En validación final  

---

## A. Identificación, aportaciones y alcance

### A1. Identificación de aportaciones del equipo (Equipo 7 — EQ07 - Pibbles)

| Nombre del integrante | Rol en Unidad 3 | Dos IDs asignados (U3-E02) | Tarjeta Trello y Rama / PR en GitHub |
| :--- | :--- | :--- | :--- |
| Álvaro Emiliano Castañeda Saavedra | Coordinación (y revisión a Documentación) | RF-01 y RF-02 | Tarjetas ACT-24 y ACT-27 / Rama: `docs/u3-alvaro-castaneda` |
| Raúl Hernández García | Documentación (e integración de PRs) | RF-05 y RF-06 | Tarjetas ACT-23 y ACT-30 / Rama: `docs/u3-raul-hernandez` |
| Mario Alberto Rivas Escobar | Desarrollo / Prototipo (wireframes TO-BE) | RF-03 y RNF-01 | Tarjetas ACT-25 y ACT-28 / Rama: `docs/u3-mario-rivas` |
| Justin Emmanuel Núñez Díaz | Análisis y apoyo QA (fuentes, reglas y criterios) | RF-04 y RNF-02 | Tarjetas ACT-26 y ACT-29 / Rama: `docs/u3-justin-nunez` |

### A2. Alcance del proceso TO-BE

- **Proyecto:** RE: Biblioteca (Equipo 7 — EQ07 - Pibbles).
- **Proceso TO-BE seleccionado:** Registro de entrada y salida de estudiantes y docentes en la biblioteca escolar mediante un sistema web en línea que valida la matrícula contra el padrón oficial vigente antes de guardar el acceso, mantiene un historial inmutable sin opción de borrado y muestra un resumen semanal de entradas registradas.
- **Dentro del alcance:**
  - Validar que la matrícula capturada exista y esté activa en la lista escolar antes de guardar el acceso (RF-01).
  - Detener el registro y mostrar un aviso en texto cuando una matrícula no exista o esté inactiva (RF-03).
  - Guardar automáticamente la fecha, hora exacta del servidor y tipo de movimiento en una base de datos en línea sin permisos de borrado ni edición (RF-05, RNF-01).
  - Mostrar en pantalla un resumen semanal de las entradas registradas que pasaron la validación (RF-02).
  - Importar periódicamente el padrón escolar mediante archivo CSV/JSON (RF-04), guardar temporalmente en caché local si se cae el internet (RNF-02) y permitir un registro manual con motivo obligatorio para casos excepcionales (RF-06).
- **Fuera del alcance:**
  - Préstamos y devoluciones de libros, catálogo bibliográfico, control de inventario por folio, cobro de multas y aplicación móvil nativa.

---

## B. Fuentes y necesidades

### B1. Plan de obtención

| Pregunta por resolver | Persona o documento a consultar | Técnica | Responsable | Estado |
| :--- | :--- | :--- | :--- | :--- |
| ¿Cómo comienza y termina hoy el registro en la entrada de la biblioteca, qué programa usan y qué dato se pide al ingresar? | Personal encargado de la biblioteca | Entrevista y observación | Álvaro Castañeda | Pendiente de confirmación final |
| ¿Qué información y desgloses específicos necesita consultar la administración cada semana en el resumen de entradas registradas? | Personal administrativo de la biblioteca | Entrevista | Álvaro Castañeda | Pendiente de confirmación final |
| ¿Qué sucede en la entrada cuando una persona proporciona una matrícula inactiva o errónea, y quién tiene hoy permiso para modificar o borrar filas del registro local? | Personal encargado de la biblioteca | Entrevista y observación | Mario Rivas | Pendiente de confirmación final |
| ¿Quién autoriza en la institución el acceso a la lista de matrículas vigentes cada semestre y en qué formato (CSV/JSON) pueden entregarla? | Área de Control Escolar / Sistemas | Consulta técnica | Justin Núñez | Pendiente de confirmación final |
| ¿Qué ocurre actualmente en el mostrador cuando se interrumpe el internet y cuánto duran esos cortes? | Personal encargado de la biblioteca | Entrevista | Justin Núñez | Pendiente de confirmación final |
| ¿Qué documento solicita el encargado cuando un alumno recién inscrito aún no aparece en la lista y cómo registra ese acceso? | Personal encargado de la biblioteca | Entrevista | Raúl Hernández | Pendiente de confirmación final |

### B2. Fuentes realmente consultadas

| ID | Técnica y Fuente | Fecha real de obtención | Objetivo | Hallazgo confirmado (sin inventar) | Dudas o pendientes | Respaldo en repositorio | Responsable | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| F-01 | Documento: Propuesta Inicial del Proyecto v0 y Acta de Organización Inicial (Clase 5) | 2026-09-08 y 2026-09-10 | Identificar el problema del registro local y las funciones requeridas. | El registro de accesos actual es local, no valida la matrícula al ingresar, no tiene bloqueo contra borrado de historial y no genera estadísticas confiables para administración. | Confirmar qué medio de lectura se usará en la puerta y qué métricas exactas pide administración. | `docs/U1/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf` y `docs/U1/Acta_Organizacion_Inicial_Equipo_Clase_5_FIS_2026.pdf` | Álvaro Castañeda y Raúl Hernández | Confirmado |
| F-02 | Documento: Expediente de Modelo de Negocio AS-IS y TO-BE (U2-E01), Tabla `To-Be_software.pdf` y Análisis U2-E02 | 2026-10-13 al 2026-10-27 | Delimitar los pasos del AS-IS y la mejora TO-BE en 3 carriles con su regla y riesgos. | Se acotó el proyecto solo al control de acceso. Se definió la regla de que solo se registra el acceso si la matrícula está en la lista escolar; si es [No], el sistema bloquea el guardado y muestra un aviso de error. | Contrastar en entrevista presencial con el encargado los pasos propuestos del mostrador. | `docs/U2/U2-E01_MarioAlbertoRivasEscobar.pdf`, `docs/U2/To-Be_software.pdf` y `docs/U2/U2-E02_*.pdf` | Mario Rivas y Álvaro Castañeda | Por validar con usuario |
| F-03 | Documento de investigación: Exploración técnica (`Pibbles_C6-A01_Investigacion.pdf`) | 2026-09-16 | Evaluar cómo consultar el padrón escolar sin afectar la red de la escuela. | Los firewalls institucionales suelen bloquear conexiones directas desde la nube a la base de datos local; las opciones viables son importar un archivo CSV/JSON cada semestre o usar una API local de solo lectura. | Confirmar con Control Escolar cuál opción autorizarán y las columnas del archivo. | `docs/U1/Pibbles_C6-A01_Investigacion.pdf` (Sección 3) | Justin Núñez | Confirmado técnicamente |
| F-04 | Sitio web técnico: IBM (2025), *¿Qué es la validación de datos?* e INCIBE (s. f.), *Plan de Continuidad* | 2026-10-27 | Sustentar la validación por lista y la continuidad sin internet. | IBM respalda validar un dato comparándolo contra una lista de valores aceptables antes de guardarlo; INCIBE indica definir un registro alterno cuando se interrumpe la red. | Definir con el encargado cómo operará el resguardo temporal durante cortes de internet. | Referencias en `docs/U2/U2-E02_AlvaroCastaneda_Analisis.pdf` | Álvaro Castañeda y Mario Rivas | Confirmado |

### B3. Necesidades identificadas

| ID | Necesidad identificada | Fuente que la respalda (B2) |
| :--- | :--- | :--- |
| N-01 | Comprobar automáticamente que la matrícula ingresada exista y esté activa en la lista escolar antes de guardar el registro de entrada. | Derivada de F-01, F-02 y F-04 |
| N-02 | Consultar en pantalla un resumen semanal de las entradas registradas que pasaron la validación para apoyar a la administración. | Derivada de F-01 y F-02 |
| N-03 | Detener la transacción de guardado y mostrar un aviso de error en texto cuando una matrícula sea inexistente o inactiva. | Derivada de F-02 y F-04 |
| N-04 | Impedir la eliminación (DELETE) o modificación (UPDATE) de registros pasados en la base de datos en línea para conservar un historial inmutable. | Derivada de F-01 y F-02 |
| N-05 | Actualizar la lista de matrículas vigentes al inicio de cada semestre mediante la carga de un archivo CSV o JSON emitido por Control Escolar. | Derivada de F-01 y F-03 |
| N-06 | Conservar temporalmente en caché local del navegador los accesos capturados durante una caída de internet y sincronizarlos al volver la red. | Derivada de F-01, F-02 y F-04 |
| N-07 | Registrar automáticamente la fecha y la hora exacta del servidor junto con la matrícula validada y el tipo de movimiento en cada acceso. | Derivada de F-01 y F-02 |
| N-08 | Permitir al encargado registrar manualmente un acceso excepcional exigiendo anotar el motivo cuando un alumno inscrito aún no salga en la lista. | Derivada de F-02 |

### B4. Pendientes

| Duda pendiente de resolver | Fuente por consultar (B1) | Responsable |
| :--- | :--- | :--- |
| Confirmar qué medio de captura se usa hoy en la entrada (teclado, código de barras o RFID) y qué métricas pide administración en el resumen semanal. | Encargado y administración de la biblioteca | Álvaro Castañeda |
| Confirmar el protocolo físico ante matrículas rechazadas y quién puede hoy editar o borrar filas en la computadora local. | Encargado de la biblioteca | Mario Rivas |
| Confirmar quién autoriza la entrega del padrón en Control Escolar y qué columnas lleva el archivo CSV/JSON. | Área de Control Escolar | Justin Núñez |
| Confirmar qué documento pide el encargado cuando un alumno recién inscrito todavía no sale en la lista escolar. | Encargado de la biblioteca | Raúl Hernández |

---

## C. Organización del alcance

- **Ruta seleccionada:** B, directa (requisitos directos, sin épica).
- **Motivo:** El proceso TO-BE está delimitado únicamente al control de acceso de la biblioteca (validar la matrícula antes de guardar, conservar el historial inmutable y mostrar el resumen semanal). Al ser un proceso acotado, se especifican directamente los requisitos funcionales y no funcionales sin inventar una épica artificial.

---

## D. Reglas del dominio

**Coordinado por:** Justin Emmanuel Núñez Díaz (Análisis)

| ID | Regla del dominio o política institucional | Quién la establece | Fuente en B2 u origen | Requisitos condicionados | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RG-01 | **Exigencia de matrícula vigente para el registro de acceso:** Ningún movimiento ordinario de entrada o salida se considera válido para las estadísticas de uso si la matrícula no pertenece a un estudiante o docente activo en el padrón oficial del semestre en curso. | Administración de la Biblioteca y Control Escolar | Documentada en F-01 y F-02 | Condiciona a RF-01, RF-02, RF-03 y RF-05 | Por validar en entrevista |
| RG-02 | **Restricción de acceso a datos escolares y definición de métricas:** El suministro del padrón escolar depende de la autorización de Control Escolar sin abrir conexiones externas directas a su red, y los criterios de agrupación del corte semanal los define la administración de la biblioteca. | Área de Control Escolar y Administración de Biblioteca | Documentada en F-03; origen pendiente de confirmar en campo (ver B4) | Condiciona a RF-04, RF-06 y RF-02 | Por validar (ver B4) |

---

## E. Catálogo de requisitos (RF y RNF)

**Coordinado por:** Justin Emmanuel Núñez Díaz (Análisis) y Raúl Hernández García (Documentación)

| ID | Tipo | Enunciado verificable del requisito | Origen (B2 → B3) | Prioridad y motivo | Autor (U3-E02) | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RF-01 | Funcional | El sistema debe comprobar que la matrícula capturada en la entrada exista y esté activa en la lista de matrículas válidas de la escuela antes de guardar el registro de acceso. | F-01, F-02, F-04 → N-01 | P1 (Alta): Es el filtro principal del proceso TO-BE; sin él seguirían entrando matrículas con errores o inexistentes. | Álvaro Castañeda | Por validar |
| RF-02 | Funcional | El sistema debe mostrar en pantalla un resumen semanal con el conteo de las entradas registradas que pasaron la validación durante la semana seleccionada. | F-01, F-02 → N-02 | P2 (Media): Depende de que primero se guarden las entradas validadas con RF-01 y RF-05 para calcular el conteo. | Álvaro Castañeda | Por validar |
| RF-03 | Funcional | El sistema debe detener la transacción de registro y mostrar un aviso de error en texto cuando la matrícula ingresada no exista o figure como inactiva en el padrón escolar. | F-02, F-04 → N-03 | P1 (Alta): Impide insertar registros inválidos cuando la decisión del TO-BE es [No] e informa el motivo en texto. | Mario Rivas | Propuesto |
| RNF-01 | No Funcional (Integridad) | El sistema debe restringir en la base de datos en línea y en la interfaz los permisos de eliminación (DELETE) y modificación (UPDATE) sobre los registros de acceso almacenados. | F-01, F-02 → N-04 | P1 (Alta): Garantiza que el historial de entradas sea inmutable y no pueda borrarse accidental ni manualmente. | Mario Rivas | Propuesto |
| RF-04 | Funcional | El sistema debe permitir al personal autorizado importar y actualizar el padrón de matrículas vigentes mediante la carga de un archivo estructurado en formato CSV o JSON emitido por Control Escolar. | F-01, F-03 → N-05 | P2 (Media): Permite tener la lista escolar actualizada cada semestre sin ser bloqueado por los firewalls de la institución. | Justin Núñez | Por validar |
| RNF-02 | No Funcional (Continuidad) | Cuando se interrumpa la conexión a internet, el sistema debe conservar temporalmente en el almacenamiento local del navegador los registros capturados (hasta por 24 horas) y sincronizarlos al restablecerse la red. | F-01, F-02, F-04 → N-06 | P2 (Media): Evita que se detenga la fila en la puerta de la biblioteca o se pierdan entradas si falla el internet. | Justin Núñez | Por validar |
| RF-05 | Funcional | El sistema debe registrar automáticamente cada movimiento de entrada y salida que supere la validación, almacenando la matrícula, el tipo de movimiento y la fecha y hora exactas del servidor. | F-01, F-02 → N-07 | P1 (Alta): Asegura que toda entrada validada quede guardada al instante con su marca de tiempo real. | Raúl Hernández | Propuesto |
| RF-06 | Funcional | El sistema debe ofrecer una opción supervisada para que el encargado registre manualmente el acceso de un usuario con credencial o tira de materias física cuya matrícula aún no aparezca en la lista, exigiendo capturar el motivo. | F-02 → N-08 | P3 (Baja): Atiende casos de excepción de alumnos recién inscritos sin frenar la entrada ni mezclarlos con el flujo normal. | Raúl Hernández | Por validar |

---

## F. Criterios de aceptación

**Coordinado y verificado por:** Justin Emmanuel Núñez Díaz (QA / Análisis)

| ID | Condición (Dado) | Acción (Cuando) | Resultado comprobable (Entonces) |
| :--- | :--- | :--- | :--- |
| RF-01 (éxito) | Una alumna inscrita tiene su matrícula (`241000164`) activa en la lista de matrículas válidas cargada en el sistema (01 Inicio). | Ingresa `241000164` en la pantalla de acceso y presiona `[ VALIDAR Y REGISTRAR -> ]` (02 Acción). | El sistema comprueba que la matrícula está activa, guarda la entrada y pasa al estado 03A mostrando `[OK] ENTRADA REGISTRADA`. |
| RF-01 (alternativa) | Se escribe una matrícula con formato incompleto o que no aparece en la lista escolar. | Se presiona el botón `[ VALIDAR Y REGISTRAR -> ]` (02 Acción). | El sistema rechaza la validación, no guarda la entrada y pasa al estado 03B indicando revisar el dato. |
| RF-02 (éxito) | Existen 342 entradas válidas guardadas entre el lunes y el viernes de la semana actual. | El encargado o administrador abre la vista `[Resumen semanal (RF-02)]` (04 Resultado). | Aparece el total semanal (342) desglosado por día (`Lun:78`). |
| RF-02 (alternativa) | Se consulta una semana en la que no hubo actividad ni registros en la biblioteca. | El encargado selecciona esa semana en el resumen. | El sistema muestra el conteo en 0 y el texto informativo: «No existen entradas registradas en el periodo seleccionado». |
| RF-03 (éxito de bloqueo) | Se captura una matrícula inexistente (`00000000`) o dada de baja en el padrón escolar. | Se presiona `[ VALIDAR Y REGISTRAR -> ]` (02 Acción). | El sistema detiene la transacción sin insertar fila en la base de datos y muestra el estado 03B: `[!] MATRICULA NO ENCONTRADA. Transaccion detenida (no se guardo)` con opción `[Reintentar]`. |
| RNF-01 (comprobación) | Existen registros históricos almacenados (ej. `241000164 | Entrada | 15/11/2026 09:15`). | *(Comprobación de integridad en interfaz y base de datos)* | *(Los registros históricos permanecen inmutables sin opción de eliminación o edición)* |
| RF-04 (éxito) | El encargado cuenta con el archivo `padron_semestre.csv` con las columnas requeridas. | Presiona `[Actualizar padron CSV (RF-04)]` en 01 Inicio y sube el archivo. | El sistema valida las columnas, actualiza la lista de matrículas y muestra el total de registros cargados. |
| RF-04 (error) | El encargado selecciona un archivo dañado o sin la columna de matrícula. | Intenta confirmar la carga del archivo. | El sistema cancela la carga sin alterar el padrón anterior y explica en texto qué columna falta. |
| RNF-02 (comprobación) | El indicador de red en 01 Inicio cambia a sin conexión durante el horario de atención. | Se registra el acceso de una matrícula válida en la entrada. | El registro se conserva temporalmente en el almacenamiento local del navegador y se sincroniza al volver la conexión a internet. |
| RF-05 (éxito) | La matrícula `241000164` supera la validación con el movimiento `(o) Entrada` seleccionado en 01 Inicio. | El sistema confirma la operación al pasar de 02 a 03A. | Se almacena el registro asociando `241000164`, Entrada y la hora exacta del servidor (`15/11/2026 09:15`), visible en 03A y en 04. |
| RF-06 (éxito) | Un alumno recién inscrito es rechazado en 03B, pero muestra su tira de materias física vigente al encargado. | El encargado selecciona `[Registro manual RF-06]` desde 03B, captura los datos y escribe el motivo «Recién inscrito con tira de materias física». | El sistema guarda el acceso marcado como «Excepcional» junto con el motivo capturado. |
| RF-06 (error) | El encargado abre `[Registro manual RF-06]` pero deja vacío el campo de motivo. | Intenta guardar el registro manual. | El sistema impide guardar y muestra un aviso en texto indicando que el motivo es obligatorio. |

---

## G. Backlog y recorrido del usuario mediante wireframes de baja fidelidad

**Coordinado por:** Álvaro Emiliano Castañeda Saavedra (Backlog) y Mario Alberto Rivas Escobar (Desarrollo / Prototipo)

### G1. Orden de trabajo en el Backlog

| Orden | ID | Prioridad | Dependencia real | Motivo del orden en el backlog | Tarjeta en Trello |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | RF-04 | P2 | Ninguna | Primero se requiere cargar la lista de matrículas válidas del semestre para tener contra qué comparar en la entrada. | ACT-26 |
| 2 | RF-01 | P1 | Depende de RF-04 | Es el paso principal del proceso TO-BE: validar que la matrícula capturada esté activa en la lista escolar. | ACT-24 |
| 3 | RF-03 | P1 | Depende de RF-01 | Maneja la salida [No] de la validación, deteniendo el guardado y mostrando el aviso de error en texto (03B). | ACT-25 |
| 4 | RF-05 | P1 | Depende de RF-01 | Maneja la salida [Sí] de la validación, guardando la matrícula, tipo de movimiento y fecha/hora del servidor (03A). | ACT-23 |
| 5 | RNF-01 | P1 | Depende de RF-05 | Protege los registros guardados por RF-05 impidiendo borrar o modificar filas del historial (03A y 04). | ACT-28 |
| 6 | RF-02 | P2 | Depende de RF-05 | Calcula y muestra en pantalla (04) el resumen semanal a partir de las entradas válidas almacenadas. | ACT-27 |
| 7 | RNF-02 | P2 | Depende de RF-01 y RF-05 | Mantiene operando la captura en caché local si se interrumpe el internet en la biblioteca (01). | ACT-29 |
| 8 | RF-06 | P3 | Depende de RF-03 | Permite al encargado registrar manualmente con motivo obligatorio los casos excepcionales detectados en 03B. | ACT-30 |

### G2. Recorrido del usuario mediante wireframes de baja fidelidad (Cuatro momentos, cinco estados)

- **Archivo de imagen del recorrido completo (Opción A):** [docs/U3/prototipo/U3_Prototipo_ReBiblioteca_Recorrido.png](prototipo/U3_Prototipo_ReBiblioteca_Recorrido.png)
- **Documentación detallada del boceto:** [docs/U3/prototipo/Boceto_Recorrido_TO-BE_4Bloques.md](prototipo/Boceto_Recorrido_TO-BE_4Bloques.md)

![Recorrido](prototipo/U3_Prototipo_ReBiblioteca_Recorrido.png)

**Explicación de las flechas y conexión entre estados:**

1. **De 01 Inicio a 02 Acción (Flecha azul):** El usuario o encargado verifica en 01 el estado `Red: [En linea]`, selecciona el movimiento `(o) Entrada` y pasa a 02 para capturar la matrícula. En 01 también están disponibles los accesos `[Actualizar padron CSV (RF-04)]` y `[Resumen semanal (RF-02)]`.
2. **De 02 Acción a 03A Respuesta Éxito [Sí] (Flecha verde):** Al ingresar la matrícula `241000164` y presionar `[ VALIDAR Y REGISTRAR -> ]`, si la matrícula está activa en el padrón escolar (RF-01), pasa a 03A mostrando `[OK] ENTRADA REGISTRADA` con la hora del servidor `15/11/2026 09:15` (RF-05) y sin opción de borrado (RNF-01).
3. **De 02 Acción a 03B Respuesta Error [No] (Flecha roja):** Si la matrícula capturada no existe o está inactiva, pasa a 03B mostrando en texto `[!] MATRICULA NO ENCONTRADA. Transaccion detenida (no se guardo)` (RF-03).
4. **¿A dónde regresa desde 03B?:** Desde 03B el usuario puede volver al estado 02 mediante `[Reintentar]` para corregir la matrícula, o el encargado puede usar `[Registro manual RF-06]` si es un alumno recién inscrito con comprobante físico.
5. **De 03A a 04 Resultado:** Solo las entradas confirmadas en 03A se reflejan en el estado `04. RESULTADO - Resumen Semanal e Historial Inmutable`, donde se consulta el conteo semanal (`Total entradas validas: 342`) y la fila guardada (`241000164 | Entrada | 15/11/2026 09:15 | [Sin borrar/editar - RNF-01]`) (RF-02, RF-05, RNF-01).

**Tabla de relación entre vistas del wireframe, requisitos y revisión visual:**

| Vista o estado | Requisito vinculado | ¿Qué permite revisar visualmente en el boceto? |
| :--- | :--- | :--- |
| 01 Inicio | RF-01, RF-02, RF-04, RNF-02 | Existe una pantalla de entrada clara con indicador `Red: [En linea]`, selector `(o) Entrada ( ) Salida` y botones para actualizar el padrón CSV o ir al resumen semanal. |
| 02 Acción | RF-01 | Muestra el campo de captura con la matrícula `241000164` y el botón principal `[ VALIDAR Y REGISTRAR -> ]` que dispara la comprobación. |
| 03A Éxito | RF-01, RF-05, RNF-01 | Presenta la confirmación `[OK] ENTRADA REGISTRADA`, la matrícula activa, la hora exacta del servidor (`15/11/2026 09:15`) y la indicación de registro inmutable. |
| 03B Error | RF-03, RF-06 | Informa del error mediante texto claro (`[!] MATRICULA NO ENCONTRADA. Transaccion detenida`), confirma que no se guardó y ofrece `[Reintentar]` o `[Registro manual RF-06]`. |
| 04 Resultado | RF-02, RF-05, RNF-01 | Muestra dónde se consulta después el conteo semanal (342 entradas desglosadas de lunes a viernes) y el historial guardado sin botones de edición ni borrado. |

---

## H. Matriz de trazabilidad y control de cambios

**Coordinado por:** Raúl Hernández García (Documentación) y verificado por Justin Emmanuel Núñez Díaz (QA)

### H1. Trazabilidad completa (8 filas — 1 por cada requisito del catálogo E)

| Fuente (B2) | Necesidad (B3) | ID (E) | Criterio de aceptación (F) | Vista del boceto o comprobación (G) |
| :--- | :--- | :--- | :--- | :--- |
| F-01, F-02, F-04 | N-01 | RF-01 | F. RF-01 (éxito) y F. RF-01 (alternativa) | Vistas 01 Inicio, 02 Acción y 03A Éxito |
| F-01, F-02 | N-02 | RF-02 | F. RF-02 (éxito) y F. RF-02 (alternativa) | Vista 04 Resultado (Resumen semanal: 342 entradas) |
| F-02, F-04 | N-03 | RF-03 | F. RF-03 (éxito de bloqueo) | Vista 03B Respuesta Error [No] (texto de rechazo) |
| F-01, F-02 | N-04 | RNF-01 | F. RNF-01 (comprobación) | Vistas 03A y 04 (`[Sin borrar/editar - RNF-01]`) + prueba de permisos en BD |
| F-01, F-03 | N-05 | RF-04 | F. RF-04 (éxito) y F. RF-04 (error) | Vista 01 Inicio (botón `[Actualizar padron CSV (RF-04)]`) |
| F-01, F-02, F-04 | N-06 | RNF-02 | F. RNF-02 (comprobación) | Vista 01 Inicio (indicador `Red: [En linea]`) + prueba desconectando red |
| F-01, F-02 | N-07 | RF-05 | F. RF-05 (éxito) | Vistas 03A Éxito y 04 Resultado (Hora servidor: `15/11/2026 09:15`) |
| F-02 | N-08 | RF-06 | F. RF-06 (éxito) y F. RF-06 (error) | Vista 03B Respuesta Error [No] (botón `[Registro manual RF-06]`) |

### H2. Registro de cambios de la especificación

| Fecha | Solicitud o motivo del cambio | IDs afectados | Decisión tomada | Responsable / Revisor de PR |
| :--- | :--- | :--- | :--- | :--- |
| 2026-11-04 | Creación de la estructura base `docs/U3/` y apartados iniciales A, B y C de U3-E01. | Apartados A, B, C | Se eligió la Ruta B directa (sin épica) y se separaron consultas pendientes (B1) de fuentes documentales (B2). | Autor: Raúl Hernández / Revisor: Álvaro Castañeda |
| 2026-11-06 | Registro de aportes individuales con el primer requisito provisional de cada integrante. | RF-01, RF-03, RF-04, RF-05 | Cada integrante subió su borrador en `docs/U3/aportes/` dentro de su rama personal. | Autores: Equipo 7 / Revisores: Raúl Hernández y Álvaro Castañeda |
| 2026-11-15 | Creación del recorrido en Excalidraw con 4 momentos y 5 estados (01, 02, 03A, 03B, 04) e integración de los 8 requisitos finales. | RF-01 a RF-06, RNF-01, RNF-02, Apartados D–I | Mario subió el prototipo en `docs/U3/prototipo/` y Raúl revisó el PR e integró las secciones D a la I en U3-E01. | Autor: Mario Rivas y Raúl Hernández / Revisores: Raúl Hernández, Álvaro Castañeda y Justin Núñez |

---

## I. Referencias y herramientas utilizadas

**Coordinado por:** Raúl Hernández García (Documentación)

### I1. Fuentes documentales y técnicas consultadas

1. Equipo 7 — EQ07 - Pibbles (2026). *Propuesta Inicial del Proyecto (v0) — RE: Biblioteca* (08 de septiembre de 2026) y *Acta de Organización Inicial de Equipo — Clase 5* (10 de septiembre de 2026). Repositorio GitHub en `docs/U1/`.
2. Equipo 7 — EQ07 - Pibbles (2026). *Investigación de Herramientas, Metodologías y Dificultad Técnica (`Pibbles_C6-A01_Investigacion.pdf`)* (16 de septiembre de 2026). Repositorio GitHub en `docs/U1/`.
3. Equipo 7 — EQ07 - Pibbles (2026). *Expediente de Modelo de Negocio AS-IS y TO-BE (U2-E01), Tabla `To-Be_software.pdf` y Análisis individuales U2-E02* (13 al 27 de octubre de 2026). Repositorio GitHub en `docs/U2/`.
4. IBM (2025). *¿Qué es la validación de datos?* Documentación técnica de IBM (apartado «Comprobaciones de códigos»). Disponible en: https://www.ibm.com/mx-es/think/topics/data-validation (Consultado el 27 de octubre y 05 de noviembre de 2026).
5. Instituto Nacional de Ciberseguridad — INCIBE (s. f.). *Plan de continuidad de negocio y respaldo operativo*. Disponible en: https://www.incibe.es/empresas/tematicas/plan-continuidad-negocio (Consultado el 27 de octubre y 07 de noviembre de 2026).
6. International Requirements Engineering Board — IREB (2025). *CPRE Online Glossary* (Términos «Prototype» y «Wireframe» como prototipos exploratorios de baja fidelidad). Disponible en: https://www.ireb.org/en/cpre/glossary/ (Consultado el 15 de noviembre de 2026).
7. Yale University (s. f.). *Usability & Web Accessibility — Wireframes and Prototypes*. Disponible en: https://usability.yale.edu/ (Consultado el 15 de noviembre de 2026).

### I2. Herramientas y recursos empleados

- **GitHub** (https://github.com): Alojamiento del repositorio `fis-2026-e03-Re-Biblioteca`, trabajo por ramas (`docs/u3-...`), commits bajo Conventional Commits y revisión por Pull Requests.
- **Trello** (https://trello.com/b/UyXPVS5U): Gestión del flujo Scrumban (Pendiente, En Proceso, Revisión, Finalizado) para las actividades ACT-23 a ACT-31.
- **Excalidraw** (https://excalidraw.com): Elaboración y exportación del recorrido de wireframes de baja fidelidad (`docs/U3/prototipo/U3_Prototipo_ReBiblioteca_Recorrido.png`).
- **Declaración de uso de IA:** Se utilizó asistencia de inteligencia artificial como apoyo para revisar la ortografía, el formato de tablas en Markdown y la estructura de los criterios Dado / Cuando / Entonces. Todo el contenido fue verificado por los integrantes del Equipo 7 contra las fuentes reales de las Unidades 1 y 2 (F-01 a F-04) sin inventar entrevistas ni datos no confirmados.