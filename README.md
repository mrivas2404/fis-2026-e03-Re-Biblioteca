# RE: Biblioteca — Control de Acceso Escolar

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 12 de diciembre de 2026.
**Última actualización:** 10 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** En la biblioteca escolar el registro de entradas y salidas se realiza en una computadora local sin verificar si la matrícula existe o sigue vigente, permite borrar filas del historial y no genera reportes semanales confiables; esto afecta a estudiantes, docentes, encargado de biblioteca y personal administrativo.
- **Objetivo:** Proponer una aplicación web de control de acceso que valide cada matrícula contra el padrón oficial semestral, proteja el historial contra borrados o ediciones y muestre un resumen semanal confiable de entradas válidas.
- **Alcance:** Incluye validación de matrícula al entrar o salir (`RF-01`), bloqueo con aviso ante matrícula inexistente o inactiva (`RF-03`), registro automático con fecha y hora del servidor (`RF-05`), historial inmutable (`RNF-01`), resumen semanal (`RF-02`), carga semestral del padrón CSV/JSON (`RF-04`), resguardo local sin conexión (`RNF-02`) y propuesta de registro manual supervisado (`RF-06`). Quedan fuera préstamos y devoluciones de libros, catálogo bibliográfico, multas y aplicación móvil nativa.
- **Logros del proyecto (puntos fuertes):** Se construyó trazabilidad completa de U1 a U5 sobre ocho requisitos verificables con su boceto exploratorio (`docs/U3/prototipo/U3_Prototipo_ReBiblioteca_Recorrido.png`) y ocho diagramas UML editables (`docs/U4/modelos/`), además de dos cadenas completas de calidad bajo ISO/IEC 25010:2023 con pruebas diseñadas y metas propuestas en el informe final (`docs/U5/U5-E01_ReBiblioteca_CalidadYCierre.pdf`).

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| CASTAÑEDA SAAVEDRA Álvaro Emiliano | Desarrollo | Calidad y documentación | Coordinación | Análisis | Desarrollo |
| HERNÁNDEZ GARCÍA Raúl | Análisis | Desarrollo | Documentación | Coordinación y apoyo QA | Análisis |
| NÚÑEZ DÍAZ Justin Emmanuel | Calidad y documentación | Coordinación | Análisis y QA | Desarrollo | Documentación |
| RIVAS ESCOBAR Mario Alberto | Coordinación | Análisis | Desarrollo / Prototipo | Documentación | Coordinación y QA |

**Cambios de integrantes o proyecto:** Sin cambios.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Problema, propuesta inicial, acta de organización, investigación técnica y análisis individuales. | [Evidencias U1](docs/U1/) |
| U2 | Delimitación del proceso, modelado AS-IS y TO-BE y análisis de reglas, riesgos y factibilidad. | [Evidencias U2](docs/U2/) |
| U3 | Especificación de ocho requisitos verificables, criterios de aceptación y prototipo de baja fidelidad. | [Evidencias U3](docs/U3/) |
| U4 | Modelo de análisis integrado (casos de uso, dominio, clases, secuencia) y escenarios individuales. | [Informe U4](docs/U4/U4-E01_ReBiblioteca_ModeloAnalisis.pdf) |
| U5 | Plan de calidad, seguridad, mantenimiento, aseguramiento del proceso, análisis individuales (G), bitácoras (H) y continuidad. | [Informe U5](docs/U5/U5-E01_ReBiblioteca_CalidadYCierre.pdf) |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | No disponible (diagramas integrados en [U2-E01](docs/U2/U2-E01/U2-E01_RE_Biblioteca_ModeloNegocio.pdf)) |
| U3: prototipo o wireframes | [Abrir diseño](docs/U3/prototipo/recorrido-principal.excalidraw) |
| U4: casos de uso, dominio, clases y secuencia del proyecto | [Abrir editables](docs/U4/modelos/) |
| U5: flujo de revisión por Pull Requests | [Abrir editable](docs/U5/figuras/U5_Flujo_Revision_PR.drawio) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto](https://trello.com/b/UyXPVS5U/rebiblioteca-tablero).
- **Actividad principal de U5:** [ACT-50: U5 Verificación final en main, registro de commit final y cierre](https://trello.com/c/M2DV9XGz/60-act-50-u5-verificaci%C3%B3n-final-en-main-registro-de-commit-final-y-cierre). — Consolidación del informe final A–I, homologación del repositorio, actualización del README, revisión cruzada de PRs e integración en `main`.
- **PR individuales U5:** [Raúl Hernández (#37)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/37) · [Raúl Hernández (#44)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/44) · [Álvaro Castañeda (#38)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/38) · [Mario Rivas (#39)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/39) · [Justin Núñez (#40)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/40) · [Justin Núñez (#42)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/42) · [Justin Núñez (#43)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/43) · [Justin Núñez (#46)](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/46).
- **Trello:** [Tablero del proyecto](https://trello.com/b/UyXPVS5U).
- **Actividad principal de U5:** [ACT-50: U5 Verificación final en main, registro de commit final y cierre](https://trello.com/c/M2DV9XGz/60-act-50-u5-verificaci%C3%B3n-final-en-main-registro-de-commit-final-y-cierre). — Consolidación del informe final A–I, actualización del README, revisión cruzada de PRs e integración en `main`.
- **PR individuales U5:** [Raúl Hernández](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/37) · [Álvaro Castañeda](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/38) · [Mario Rivas](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/39) · [Justin Núñez](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/40).
- **Rama de integración U5:** [u5-integracion](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/tree/u5-integracion).
- **PR general hacia main:** [Consultar PR del repositorio](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pulls?q=is%3Apr+is%3Aclosed).

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** Fichados.
- **Proyecto que nos revisó:** InscribeTec se documentó autocomprobación en el apartado E).
- **Proyecto que nos revisó:** No se recibió revisión.
- **Observaciones y decisiones:** consultar el apartado E del [informe U5](docs/U5/U5-E01_ReBiblioteca_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo informe.
- **Siguiente paso prioritario:** Confirmar en entrevista con el encargado de biblioteca el medio de captura en puerta y si se aprueba la propuesta de registro manual excepcional (`RF-01`, `RF-03` y `RF-06`), porque estas reglas condicionan directamente la interfaz de mostrador, el flujo principal de validación y las pruebas de aceptación antes de iniciar cualquier programación.
