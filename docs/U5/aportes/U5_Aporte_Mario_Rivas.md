# Aporte Unidad 5 — RIVAS ESCOBAR Mario Alberto

- **Rol en Unidad 5:** Coordinación y QA
- **Rama de trabajo:** `u5-mario-rivas`


## Apartado D · Aseguramiento del proceso y propuesta de CI
En U5 rotamos roles sin repetir U4: Raúl (Análisis) verifica requisitos y fuentes; Álvaro (Desarrollo) arma las pruebas diseñadas, métricas y mantenimiento; Mario (Coordinación y QA, acumulando ambos por ser cuatro) lleva tarjetas individuales en Trello (ACT-42 a ACT-50, sin agrupar tareas), revisa los PR y valida main; y Justin (Documentación) integra el PDF final, el README y el ZIP. Nadie aprueba su propio PR: otro compañero revisa y comenta antes del merge, como se inició en el PR #36 (https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/36). Como propuesta futura de integración continua (GitHub Actions, no configurada aún), sugerimos revisar en automático enlaces Markdown, nombres de archivo y archivos .drawio.

- **Figura de flujo:** `docs/U5/figuras/U5_Flujo_Revision_PR.png` (editable en `docs/U5/figuras/U5_Flujo_Revision_PR.drawio`).

## Apartado E · Observaciones cruzadas recibidas (autocomprobación en `main`)
Al redactar este aporte no recibimos hoja de observaciones de otro equipo, por lo que registramos una autocomprobación real sobre `main` sin inventar comentarios externos:
1. **Modelos U4 y boceto U3:** separar `RespaldoLocalOffline` (decisión técnica) del dominio conceptual, aclarar la responsabilidad de `InterfazAcceso`, emparejar los datos de `guardarInmutable` dejando la hora al servidor y añadir al boceto el estado sin red (`RNF-02`) y el formulario de pase manual (`RF-06`). **Decisión:** se acepta y pasa al Apartado F.
2. **Organización y seguimiento (`README.md`, `docs/U3/`, `gestión/` y Trello):** espacio en `U3-E01_ReBiblioteca_Requisitos .pdf`, archivo vacío `docs/U3/.md`, carpeta `gestión/` con acento y tarjetas cerradas de forma agrupada en U4. **Decisión:** se acepta (sin tocar entregas cerradas de U3, corrigiendo enlaces en `README.md` y usando tarjetas individuales `ACT-42` a `ACT-50` en U5).

## Apartado G.4 · Análisis individual (`U5-E02`)
**Análisis del proyecto propio (`RF-03` y `RNF-01`):** En mi escenario U4-E02_Mario_Rivas_Escenario.pdf (https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U4/U4-E02_Mario_Rivas_Escenario.pdf) y su diagrama (https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U4/modelos/individuales/U4-E02_Mario_Rivas_Secuencia.drawio) mezclé el rechazo de matrícula (RF-03) con las pruebas técnicas de permisos para RNF-01, dejé fuera la entrada normal y el mensaje solo mencionaba matrícula inexistente sin incluir inactivas. Mezclar operaciones diarias con pruebas confunde el diseño, y solo ocultar botones en Vista 04 no impide borrados directos en base de datos. Propongo separar en el modelo y el diccionario el flujo de acceso —mostrando entrada normal y rechazo con aviso para matrículas inexistentes o inactivas— de las pruebas de seguridad, protegiendo RegistroAcceso tanto en la API (solo GET y POST) como en base de datos (quitando DELETE y UPDATE a app_mostrador). Se comprobaría con pruebas funcionales de acceso y pruebas de seguridad aparte verificando el bloqueo.

**Comparación de enfoques (PSP vs. MoProSoft):** Entre PSP y MoProSoft, PSP ayuda a que cada autor detecte sus propios descuidos antes de subir trabajo, mientras que MoProSoft formaliza la verificación contra requisitos antes de aprobar. Conviene juntar ambas cosas: que cada quien pase un checklist corto antes de abrir su PR (PSP) y que QA revise formato y trazabilidad antes del merge (MoProSoft), dejando constancia en los comentarios de GitHub.

## Apartado H.4 · Bitácora, retrospectiva y transferencia (`U5-E04`)
- **Aportación real:** Revisé clases de Fichados (Bloque 3, U5-E03), creé tarjetas individuales en Trello (ACT-42 a ACT-50), redacté Apartados D (con figura editable) y E, escribí G.4 y revisé PRs como PR #36 antes del merge. Verificable en docs/U5/aportes/U5_Aporte_Mario_Rivas.md, docs/U5/figuras/U5_Flujo_Revision_PR.drawio, PR #36 y tarjetas ACT-46, ACT-48 y ACT-50.
- **Aprendizaje y transferencia:** Confirmé que conviene separar operaciones de acceso de pruebas de seguridad y no agrupar tarjetas en Trello; lo habría hecho desde U3. Quien siga debe probar los permisos de app_mostrador al montar el servidor.
