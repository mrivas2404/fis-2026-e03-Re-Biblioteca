# Aporte U4-E01 — Apartados 1 y 6 (Coordinación y apoyo QA)

**Responsable:** Raúl Hernández García (Coordinación y apoyo QA)  
**Apoyo:** Álvaro Emiliano Castañeda Saavedra (Análisis), Justin Emmanuel Núñez Díaz (Desarrollo) y Mario Alberto Rivas Escobar (Documentación)  
**Proyecto:** RE: Biblioteca — Control de Acceso Escolar (Equipo 7 - EQ07 - Pibbles)  
**Repositorio:** `fis-2026-e03-Re-Biblioteca` | **Rama:** `u4-raul-hernandez`

---

## 1. Antecedentes y alcance

### 1.1 Continuidad del proyecto (U1 a U3)
Este modelo de análisis retoma directamente los artefactos validados en las unidades anteriores del proyecto **RE: Biblioteca**, sin repetir ni reelaborar desde cero los documentos cerrados:

* **Unidad 1 (Problema y objetivo — `docs/U1/`):** El registro local actual en el mostrador de la biblioteca no verifica si la matrícula está vigente, permite editar o borrar filas del historial sin control y no genera reportes semanales confiables para administración (`F-01`, `F-03`).
* **Unidad 2 (Proceso prioritario TO-BE — `docs/U2/`):** El alcance se acotó exclusivamente al **registro de entrada y salida de estudiantes y docentes en el mostrador de la biblioteca** mediante una aplicación web en línea que valida la matrícula contra el padrón oficial vigente antes de guardar el acceso (`F-02`).
* **Unidad 3 (Requisitos y boceto exploratorio — `docs/U3/`):** Se adoptó la **Ruta B directa (sin épica)** con 6 requisitos funcionales (`RF-01` a `RF-06`), 2 requisitos no funcionales (`RNF-01` y `RNF-02`), 2 reglas del dominio (`RG-01` y `RG-02`) y el prototipo exploratorio de 4 momentos y 5 estados (`01 Inicio`, `02 Acción`, `03A Éxito`, `03B Error` y `04 Resultado`).

### 1.2 Frontera del análisis y distinción de reglas (Confirmadas vs. Propuestas)
* **Dentro del alcance del análisis (U4):** Modelar casos de uso, dominio, clases, un objeto concreto y la secuencia del escenario prioritario de validación y registro en mostrador (`RF-01`, `RF-03`, `RF-05`, `RNF-01`), junto con su vinculación hacia el resumen semanal (`RF-02`), carga del padrón CSV/JSON (`RF-04`), pase manual supervisado (`RF-06`) y respaldo temporal sin internet (`RNF-02`).
* **Fuera del alcance:** Préstamos y devoluciones de libros a domicilio, catálogo bibliográfico, inventario físico, cobro de multas y aplicación móvil nativa.
* **Transparencia metodológica:** En todo este expediente se distinguen expresamente las reglas respaldadas en nuestros documentos previos y estándares técnicos (`F-01` a `F-04`) de las reglas operativas propuestas por el equipo que permanecen pendientes de confirmar en campo con el personal de biblioteca y Control Escolar (`B4`).

---

## 6. Revisión de propuesta, trazabilidad y pendientes

### 6.1 Contraste del wireframe exploratorio de U3 (Confirmaciones y ajustes detectados)
Al contrastar las 5 vistas del boceto de baja fidelidad de la Unidad 3 (`docs/U3/prototipo/U3_Prototipo_ReBiblioteca_Recorrido.png`) contra nuestros casos de uso, clases y secuencias de la Unidad 4, confirmamos la coherencia del flujo principal y detectamos **dos ajustes puntuales** necesarios antes de implementar:

1. **Elementos confirmados del boceto U3:**
   * Se confirma la transición de 4 momentos y 5 estados (`01 Inicio` $\rightarrow$ `02 Acción` $\rightarrow$ `03A Éxito` o `03B Error` $\rightarrow$ `04 Resultado`) como recorrido válido para el mostrador.
   * Se confirma que la vista `03B - Error` bloquea la inserción en `RegistroAcceso` (`RF-03`) y ofrece las dos salidas correctas: `Reintentar` y `Manual (RF-06)`.
   * Se confirma que las vistas `03A` y `04` omiten controles de borrado/edición y muestran la etiqueta `[Bloqueado: Sin borrar/editar]` en correspondencia con la ausencia de métodos `DELETE`/`UPDATE` en la clase `RegistroAcceso` (`RNF-01`).
2. **Ajuste 1 detectado — Sub-vista o modal de captura para `Manual (RF-06)`:**
   * *Hallazgo:* En la vista `03B` existe el botón `Manual (RF-06)`, pero el boceto de U3 no dibujó el formulario emergente donde el encargado captura el comprobante físico vigente y el motivo obligatorio, ni la alerta cuando dicho motivo se deja en blanco.
   * *Decisión:* Especificar que al presionar `Manual (RF-06)` se despliega un formulario modal con los campos obligatorios (`matrícula`, `tipo de comprobante vigente` y `motivo de excepción`), impidiendo el guardado si el motivo está vacío (`ExcepcionManual`).
3. **Ajuste 2 detectado — Indicador visual de modo sin conexión (`RNF-02`) en `01 - Inicio`:**
   * *Hallazgo:* La vista `01 - Inicio` cita `RNF-02` al pie, pero carece de un indicador visible del estado de red para advertir al encargado cuándo los registros se retienen en la cola local (`RespaldoLocalOffline`).
   * *Decisión:* Incorporar en el encabezado de `01 - Inicio` un indicador de estado (`En línea` / `Sin conexión — respaldo local activo`) sin alterar el flujo de captura.

### 6.2 Matriz de trazabilidad completa de la Unidad 4 (U3 $\rightarrow$ Modelos U4)

| ID Requisito (U3) | Caso de Uso (Ap. 2) | Conceptos / Clases (Ap. 3 y 4) | Secuencia y Mecanismo de Comprobación (Ap. 5 y E02) | Estado de Regla |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** (Validar matrícula) | `CU-01 Registrar acceso` `«include»` `CU-02 Validar matrícula` | `PadronEscolar`, `UsuarioEscolar`, `ControladorAcceso` | Secuencia principal U4-E01: consulta `esActiva()` en `PadronEscolar` antes de crear `RegistroAcceso`. | Propuesta del equipo (`F-01`, `F-02`, `F-04`) |
| **RF-02** (Resumen semanal) | `CU-04 Consultar resumen semanal` | `ResumenSemanal`, `RegistroAcceso` | Secuencia individual `U4-E02` (Álvaro): filtra `origen="VALIDADO"` y distingue `0 accesos` de error (`alt`). | Propuesta del equipo (columnas por confirmar en `B4`) |
| **RF-03** (Bloqueo y alerta) | `CU-01` (Flujo alternativo `A1`) | `PadronEscolar`, `InterfazMostrador` | Secuencia principal U4-E01 y `U4-E02` (Mario): rama `alt [matrícula inválida]` detiene guardado y alerta en `03B`. | Propuesta del equipo (`F-02`; protocolo físico en `B4`) |
| **RF-04** (Carga CSV/JSON) | `CU-05 Actualizar padrón escolar` | `PadronEscolar`, `UsuarioEscolar` | Secuencia individual `U4-E02` (Justin): valida columnas obligatorias antes de reemplazar el padrón vigente. | Viabilidad técnica (`F-03`; formato final en `B4`) |
| **RF-05** (Hora exacta servidor) | `CU-01 Registrar acceso` | `RegistroAcceso`, `ControladorAcceso` | Secuencia principal U4-E01: asigna marca de tiempo del servidor al confirmar estado activo (`03A`). | Propuesta del equipo (`F-01`, `F-02`) |
| **RF-06** (Pase manual supervisado) | `CU-03 Registrar acceso manual` (`«extend»` `CU-01`) | `ExcepcionManual`, `RegistroAcceso` | Secuencia individual `U4-E02` (Raúl): rama `alt` exige comprobante vigente y motivo no vacío antes de guardar. | Propuesta del equipo (comprobantes en `B4`) |
| **RNF-01** (Historial inmutable) | Transversal en `CU-01`, `CU-03`, `CU-04` | `RegistroAcceso` (sin métodos `DELETE`/`UPDATE`) | Diseño de clases U4-E01 y `U4-E02` (Mario): permisos revocados en BD y vistas en modo solo lectura. | Propuesta técnica (por verificar en servidor BD) |
| **RNF-02** (Caché sin internet) | `CU-01` (Flujo alternativo `A3`) | `RespaldoLocalOffline`, `RegistroAcceso` | Secuencia individual `U4-E02` (Justin): cola local FIFO hasta 24 h / 500 registros con deduplicación por `idLocal`. | Propuesta técnica (`F-04` INCIBE; límites en `B4`) |

### 6.3 Pendientes de confirmación en campo (`B4`) y conclusión preliminar
* **Pendientes externos (`B4` — sin inventar datos):** (1) Medio físico de captura en puerta (teclado, código de barras o credencial); (2) desglose exacto del reporte semanal para administración (`RF-02`); (3) estructura y columnas del archivo CSV/JSON emitido por Control Escolar (`RF-04`); y (4) comprobantes físicos autorizados para alumnos de nuevo ingreso fuera de padrón (`RF-06`).
* **Conclusión de la revisión de análisis:** *La propuesta de análisis del sistema RE: Biblioteca es coherente entre los artefactos de U1–U3 y los cuatro modelos UML de U4 bajo las condiciones de ruta delimitada al mostrador; queda por comprobar en campo con el personal de biblioteca y Control Escolar las cuatro definiciones operativas pendientes (`B4`) y validar en implementación la exactitud de sincronización offline y restricciones en base de datos.*

### 6.4 Reparto de roles y revisión cruzada del Equipo 7 (Unidad 4)

| Integrante | Rol en Unidad 4 (Rotación respecto a U3) | Apartados U4-E01 y Entregables | Revisor Independiente |
| :--- | :--- | :--- | :--- |
| **Raúl Hernández García** | **Coordinación y apoyo QA** (U3: Documentación) | Ap. 1 (Alcance), Ap. 6 (Revisión/Trazabilidad), apoyo Secuencia, `U4-E02` (`RF-06`) y `U4-E04` | Álvaro Castañeda y Mario Rivas |
| **Álvaro Emiliano Castañeda Saavedra** | **Análisis** (U3: Coordinación) | Ap. 1 (apoyo), Ap. 2 (Casos de Uso + Ficha), Ap. 3 (Dominio), `U4-E02` (`RF-02`) y `U4-E04` | Justin Núñez y Raúl Hernández |
| **Justin Emmanuel Núñez Díaz** | **Desarrollo** (U3: Análisis/QA) | Ap. 3 (Dominio `.drawio`), Ap. 4 (Clases + Objeto), Ap. 5 (Secuencia), `U4-E02` (`RF-04`/`RNF-02`) y `U4-E04` | Álvaro Castañeda y Raúl Hernández |
| **Mario Alberto Rivas Escobar** | **Documentación** (U3: Desarrollo/Prototipo) | Estructura carpetas, Ap. 4 (Diccionario), integración PDF final `U4-E01`, `README.md`, `U4-E02` (`RF-03`/`RNF-01`) y `U4-E04` | Raúl Hernández y Álvaro Castañeda |
