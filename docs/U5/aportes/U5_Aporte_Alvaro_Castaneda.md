# Aporte Unidad 5 — CASTAÑEDA SAAVEDRA Álvaro Emiliano

- **Rol en Unidad 5:** Desarrollo
- **Rama de trabajo:** `u5-alvaro-castaneda`

## Apartado B · Plan de calidad

### Cadena 1 · `RF-03` (Bloqueo ante matrícula inexistente o inactiva)
- **Requisito y criterio:** `RF-03` (P1, Propuesto) — Si la matrícula ingresada no existe o está inactiva en la lista escolar, detener el registro sin insertar filas en `RegistroAcceso` y mostrar un aviso claro en la Vista `03B` con botón *Reintentar*. Respaldo: [`U3-E01_ReBiblioteca_Requisitos .pdf`](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U3/U3-E01_ReBiblioteca_Requisitos%20.pdf) y [`U4-E02_Mario_Rivas_Escenario.pdf`](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U4/U4-E02_Mario_Rivas_Escenario.pdf).
- **Factor y motivo (ISO/IEC 25010:2023):** Adecuación funcional (corrección funcional), para cumplir `RG-01` y evitar que entren datos erróneos que descompongan el resumen semanal (`RF-02`).
- **Riesgo concreto:** Guardar accesos con matrículas inventadas, mal escritas o dadas de baja, alterando el conteo semanal y perdiendo el control real de quién entra a la biblioteca.
- **Prueba diseñada (Aceptación e Integración — ISTQB CTFL):** Situación: padrón del semestre cargado en `PadronEscolar` y conteo previo conocido en `RegistroAcceso`. Acción: capturar `00000000` (inexistente) y luego una matrícula inactiva en la Vista `02`, y presionar *Validar y Registrar*. Resultado esperado: `PadronEscolar` devuelve falso, no se invoca `guardarInmutable()`, se agregan 0 filas nuevas y la Vista `03B` muestra «Matrícula no encontrada o inactiva en el padrón escolar vigente» con botón *Reintentar*.
- **Métrica y meta propuesta:** `(intentos inválidos bloqueados sin guardar y con aviso claro / total de intentos inválidos probados) × 100` (`%`). **Meta propuesta:** 100 %.

### Cadena 2 · `RNF-02` (Continuidad y resguardo local sin conexión)
- **Requisito y criterio:** `RNF-02` (P2, Propuesto) — Si se corta el internet en el mostrador, guardar los accesos en el navegador (`ColaOfflineLocal` hasta por 24 horas) y subirlos en orden FIFO sin duplicados al volver la red (proceso aparte de `RF-04`). Respaldo: [`U3-E01_ReBiblioteca_Requisitos .pdf`](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U3/U3-E01_ReBiblioteca_Requisitos%20.pdf) y [`U4-E02_Justin_Nunez_Escenario.pdf`](https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U4/U4-E02_Justin_Nunez_Escenario.pdf).
- **Factor y motivo (ISO/IEC 25010:2023):** Fiabilidad (disponibilidad, tolerancia a fallos y recuperabilidad), para no frenar la fila en puerta y recuperar los movimientos completos al reconectar.
- **Riesgo concreto:** Perder los accesos capturados durante una caída de internet o guardar entradas repetidas si la red vuelve de forma intermitente.
- **Prueba diseñada (Sistema e Integración — ISTQB CTFL):** Situación: copia local de solo lectura del padrón activa y conexión desconectada. Acción: registrar tres entradas válidas (`241000164`, `241000219`, `241000305`), reconectar la red y disparar un segundo envío de `ColaOfflineLocal.sincronizarFIFO()`. Resultado esperado: los tres accesos quedan como `PENDIENTE` y, al reconectar, el servidor guarda exactamente tres filas únicas en orden FIFO con llave `(idLocal + matricula + timestampLocal)`, sin duplicados.
- **Métrica y meta propuesta:** `(registros subidos correctamente sin repetirse / total de registros guardados sin red) × 100` (`%`). **Meta propuesta:** 100 % dentro del límite propuesto de 24 horas o 500 movimientos.

## Apartado C.2 · Mantenimiento
Un cambio probable es que Control Escolar cambie las columnas del archivo CSV o JSON del padrón (RF-04 / RG-02) o que biblioteca ajuste los comprobantes aceptados para el pase manual (RF-06, propuesta por confirmar). Lo notaríamos al validar en campo (B4) o si falla la carga al iniciar el semestre. Control Escolar y el encargado confirmarían la regla por escrito; actualizaríamos los requisitos de U3, el documento U4-E01, las clases PadronEscolar o ExcepcionManual (.drawio) y las secuencias afectadas, revisando todo en un Pull Request aprobado por Análisis y QA antes de pasarlo a main.

## Apartado G.1 · Análisis individual (`U5-E02`)
**Análisis del proyecto propio (`RF-02`):** Al revisar mi escenario de U4 sobre el resumen semanal RF-02 en U4-E02_Alvaro_Castaneda_Escenario.pdf (https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/blob/main/docs/U4/U4-E02_Alvaro_Castaneda_Escenario.pdf) y mi secuencia del PR #22 (https://github.com/mrivas2404/fis-2026-e03-Re-Biblioteca/pull/22), noté dos errores que nos marcó la maestra: en el diagrama junté en un mismo bloque una semana normal sin visitas (0 accesos) con una falla al consultar la base de datos, y los datos de consultarPorSemana no coincidían igual con el diccionario. Si esto se programara así, un fallo de conexión saldría como «0 accesos» y administración sacaría mal sus cuentas. Propongo separar ambos caminos en el diagrama y emparejar los datos exactos entre ResumenSemanal y RegistroAcceso. Se comprobaría con pruebas de integración simulando una semana vacía y una caída de base de datos para confirmar que ante error salga un aviso y no un cero.

**Comparación de enfoques (PSP vs. TSP):** Entre PSP y TSP (Carnegie Mellon SEI), PSP sirve para revisar el trabajo propio con listas de chequeo antes de subir cambios, mientras que TSP ordena roles y revisiones del equipo. Para evitar desfases entre diagramas y diccionarios como en el PR #22, elijo combinar una revisión personal rápida antes del commit (PSP) con la revisión cruzada obligatoria en Pull Request (TSP), comprobable en GitHub.

## Apartado H.1 · Bitácora, retrospectiva y transferencia (`U5-E04`)
- **Aportación real:** Revisé calidad documental de Fichados (Bloque 1, U5-E03), armé las dos cadenas de calidad (RF-03 y RNF-02 en B), Mantenimiento (C.2) y mi análisis de RF-02 (G.1). Verificable en docs/U5/aportes/U5_Aporte_Alvaro_Castaneda.md, tarjeta ACT-45 y los PR en main.
- **Aprendizaje y transferencia:** Me quedó clara la diferencia entre pruebas diseñadas con metas y pruebas ejecutadas, y revisar que diagramas y diccionario coincidan; lo habría hecho desde U4. Quien siga debe confirmar el desglose de RF-02 con administración.
