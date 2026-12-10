# Aporte Unidad 5 — HERNÁNDEZ GARCÍA Raúl

- **Rol en Unidad 5:** Análisis
- **Rama de trabajo:** `u5-raul-hernandez`
- **Tarjeta Trello individual:** `ACT-44`
- **Apartados asignados:** A (Estado real), C.1 (Seguridad), verificación contra requisitos/fuentes U3, G.2 (Análisis individual `U5-E02`) y H.2 (Bitácora `U5-E04`).

## A. Estado real del proyecto
En la biblioteca escolar el registro actual opera en una computadora local sin validar matrículas activas, sin bloquear borrados ni generar reportes semanales confiables (`docs/U1/U1-E01/Propuesta_Proyecto_FIS_Biblioteca-v2.pdf`). RE: Biblioteca atiende a estudiantes, docentes, encargado de biblioteca y administración para validar accesos en mostrador contra el padrón oficial semestral (`docs/U2/U2-E01/U2-E01_RE_Biblioteca_ModeloNegocio.pdf`). Se diseñaron ocho requisitos verificables (`RF-01` a `RNF-02` en `docs/U3/U3-E01_ReBiblioteca_Requisitos .pdf`), un prototipo exploratorio (`docs/U3/prototipo/U3_Prototipo_ReBiblioteca_Recorrido.png`) y el modelo UML con ocho `.drawio` editables (`docs/U4/U4-E01_ReBiblioteca_ModeloAnalisis.pdf`). No existe software programado ni pruebas ejecutadas; las reglas operativas —incluido el registro manual `RF-06`— siguen como propuestas pendientes de confirmar en campo (B4).

## C.1 Seguridad (`RNF-01` y NIST SP 800-218)
Los activos críticos son el historial en `RegistroAcceso` (con `fechaHoraServidor` asignada exclusivamente en el servidor) y `PadronEscolar`. El riesgo principal es la eliminación o edición indebida de registros desde el mostrador (`F-01`). Como control concreto para la futura implementación (no implementado aún), se propone aplicar mínimo privilegio (NIST SP 800-218): asignar a la aplicación el rol SQL `app_mostrador` con permisos exclusivos `SELECT` e `INSERT`, revocando `DELETE` y `UPDATE` sobre `RegistroAcceso`, y restringir la API a `GET` y `POST` sin botones de edición en pantalla. Su eficacia se comprobaría mediante pruebas de seguridad independientes del flujo de acceso, ejecutando `DELETE`/`UPDATE` con `app_mostrador` y `DELETE /api/accesos/ACC-342`, esperando `permission denied` y HTTP `405`/`403` con el historial intacto.

## G.2 Análisis individual (`U5-E02`)
- **Proyecto propio (`RF-06`):** En `docs/U4/U4-E02_Raul_Hernandez_Escenario.pdf` y `U4-E02_Raul_Hernandez_Secuencia.drawio` (aún propuesta pendiente de validar en campo) no quedaba explícito quién obtiene `fechaHoraServidor` y los parámetros de `guardarInmutable(...)` no coincidían exactamente con el diccionario de `RegistroAcceso`. Si el cliente enviara la hora, podría alterarse o desfasarse el registro. Propongo que `InterfazAcceso` envíe solo `(matricula, tipoMovimiento, origen, excepcion)` y el servidor en `RegistroAcceso` asigne `fechaHoraServidor` devolviendo el folio, además de exigir catálogo cerrado de comprobantes validados en B4 y motivo no vacío; comprobable con pruebas unitarias/aceptación verificando 100 % de bloqueo ante motivos vacíos o comprobantes vencidos y hora asignada únicamente por el servidor.
- **Enfoques (TSP vs. MoProSoft):** TSP organiza roles rotativos y seguimiento compartido del equipo; MoProSoft estructura la trazabilidad y el control de cambios para equipos pequeños. Elijo combinar la trazabilidad requisito-modelo-prueba de MoProSoft con revisiones periódicas por rol de TSP, comprobable en la matriz U3–U5 y en Trello.

## H.2 Bitácora, retrospectiva y transferencia (`U5-E04`)
- **Aportación real:** Audité trazabilidad U3–U4 de Fichados (Bloque 5 en `U5-E03`), redacté Apartado A y Seguridad (`C.1`), verifiqué alineación con fuentes de U3, elaboré `G.2` y revisé/aprobé el PR de Álvaro.
- **Evidencia:** `docs/U5/aportes/U5_Aporte_Raul_Hernandez.md` | Tarjeta Trello `ACT-44` (`[pegar enlace]`) | PR propio: `[pegar enlace]` | Aprobación realizada: `[pegar enlace directo al review en PR de Álvaro]`.
- **Aprendizaje y transferencia:** Entendí la importancia de declarar explícitamente las propuestas pendientes (`RF-06`) y definir qué capa asigna datos críticos como `fechaHoraServidor`; habría gestionado las entrevistas de B4 antes. Quien continúe debe validar el catálogo oficial de comprobantes permitidos para `RF-06`.
