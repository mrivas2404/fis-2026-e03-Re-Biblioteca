# Aporte Unidad 5 — HERNÁNDEZ GARCÍA Raúl

- **Rol en Unidad 5:** Análisis
- **Rama de trabajo:** `u5-raul-hernandez`


## Apartado A · Estado real del proyecto
En la biblioteca escolar el registro de entradas y salidas se lleva hoy en una computadora local sin revisar si la matrícula está activa, permitiendo borrar filas y sin reportes semanales confiables (docs/U1/U1-E01/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf). RE: Biblioteca busca atender a estudiantes, docentes, encargado y administración validando accesos contra la lista escolar semestral (docs/U2/U2-E01/U2-E01_RE_Biblioteca_ModeloNegocio.pdf). Diseñamos ocho requisitos (docs/U3/U3-E01_ReBiblioteca_Requisitos .pdf), el boceto de pantallas (docs/U3/prototipo/) y el modelo UML con diagramas .drawio (docs/U4/U4-E01_ReBiblioteca_ModeloAnalisis.pdf). No hay código implementado ni pruebas ejecutadas; las reglas operativas —incluido el pase manual RF-06— siguen como propuestas por confirmar en campo (B4).

## Apartado C.1 · Seguridad (`RNF-01` y NIST SP 800-218)
Los datos a proteger son el historial en RegistroAcceso (matrícula, movimiento y fecha/hora puesta por el servidor) y el padrón escolar (PadronEscolar). El riesgo es que alguien borre o cambie registros desde el mostrador, como pasa hoy en el archivo local (F-01). Con base en RNF-01 y NIST SP 800-218, proponemos (aún sin programar) usar un usuario SQL exclusivo para la aplicación (app_mostrador) solo con permisos SELECT e INSERT, quitándole DELETE y UPDATE, sin botones ni rutas de edición. Su eficacia se probaría aparte del uso diario intentando borrar o editar registros y confirmando que el sistema lo rechaza.

## Apartado G.2 · Análisis individual (`U5-E02`)
**Análisis del proyecto propio (`RF-06`):** Retomé mi escenario del registro manual RF-06 en U4-E02_Raul_Hernandez_Escenario.pdf (https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U4/U4-E02_Raul_Hernandez_Escenario.pdf) y su diagrama (https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U4/modelos/individuales/U4-E02_Raul_Hernandez_Secuencia.drawio), aclarando que este pase sigue como propuesta pendiente de confirmar con el encargado. Con las notas de U4 vi dos riesgos: no quedaba claro quién saca la hora del servidor y los datos de guardarInmutable no coincidían igual entre diagrama y diccionario. Si el mostrador mandara su propia hora, alguien podría alterar el reloj o quedar desfasado, y sin validar ExcepcionManual se guardarían pases sin motivo. Propongo que InterfazAcceso mande solo matrícula, movimiento, origen y excepción, y que RegistroAcceso en el servidor asigne fechaHoraServidor y devuelva el folio. Se comprobaría intentando guardar sin motivo o con comprobante vencido y checando que la hora sea la del servidor.

**Comparación de enfoques (TSP vs. MoProSoft):** Comparando TSP y MoProSoft (Secretaría de Economía), TSP ayuda a que un equipo chico se reparta roles y cuide sus acuerdos, mientras que MoProSoft ofrece prácticas claras para controlar cambios y trazabilidad en grupos pequeños. Para nuestro equipo de cuatro elegiría llevar la trazabilidad requisito-modelo-prueba de MoProSoft junto con revisiones por rol de TSP, verificable en Trello y los PR.

## Apartado H.2 · Bitácora, retrospectiva y transferencia (`U5-E04`)
- **Aportación real:** Audité trazabilidad U3–U4 de Fichados (Bloque 5, U5-E03), redacté Estado real (A) y Seguridad (C.1), chequé coincidencia con fuentes de U3 y escribí G.2 (RF-06). Verificable en docs/U5/aportes/U5_Aporte_Raul_Hernandez.md y los PR en main.
- **Aprendizaje y transferencia:** Aprendí a dejar explícito qué reglas siguen como propuesta y definir qué parte asigna la hora del servidor; habría hecho las entrevistas B4 antes. Quien continúe debe validar los comprobantes de RF-06 con el encargado.
.
