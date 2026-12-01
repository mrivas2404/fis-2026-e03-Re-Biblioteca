# Aporte U4-E01 — Apartados 1 y 6 (Coordinación y Revisión)
**Responsable:** Raúl Hernández García (Coordinación)  
**Apoyo:** Álvaro Emiliano Castañeda Saavedra (Alcance) y Equipo 7 (Validación final)  
**Proyecto:** RE: Biblioteca — Control de Acceso Escolar (Equipo 7 - EQ07 - Pibbles)

---

## 1. Antecedentes y alcance

### 1.1 Continuidad del proyecto (U1 a U3)
Este modelo de análisis retoma directamente el trabajo que construimos en las unidades anteriores del proyecto **RE: Biblioteca** (repositorio `fis-2026-e03-Re-Biblioteca`), sin volver a redactar todo desde cero:

* **Unidad 1 (Problema y objetivo — `docs/U1/`):** En el registro local actual de la biblioteca no se valida si la matrícula está activa, las filas del historial pueden alterarse o borrarse sin control y administración no tiene reportes semanales confiables (`F-01`, `F-03`).
* **Unidad 2 (Proceso prioritario TO-BE — `docs/U2/`):** Acotamos el proyecto únicamente al **registro de entrada y salida de estudiantes y docentes en el mostrador de la biblioteca** con un sistema web en línea que comprueba la matrícula contra el padrón oficial antes de guardar el acceso (`F-02`).
* **Unidad 3 (Requisitos y boceto exploratorio — `docs/U3/`):** Elegimos la **Ruta B directa (sin épica)** con 6 requisitos funcionales (`RF-01` a `RF-06`), 2 requisitos no funcionales (`RNF-01` y `RNF-02`), 2 reglas del dominio (`RG-01` y `RG-02`) y el prototipo exploratorio de 4 momentos y 5 estados (`01 Inicio`, `02 Acción`, `03A Éxito`, `03B Error` y `04 Resultado`).

### 1.2 Frontera del análisis y distinción de reglas (Confirmadas vs. Propuestas)
* **Dentro del alcance:** Modelar casos de uso, dominio, clases, un objeto concreto y la secuencia del escenario prioritario en mostrador (`RF-01`, `RF-03`, `RF-05`, `RNF-01`), junto con su enlace hacia resumen semanal (`RF-02`), actualización del padrón (`RF-04`), pase manual supervisado (`RF-06`) y respaldo sin internet (`RNF-02`).
* **Fuera del alcance:** Préstamos y devoluciones de libros, catálogo bibliográfico, cobro de multas y aplicación móvil nativa.
* **Transparencia sobre reglas:** En todo el documento separamos las reglas **confirmadas en documentos previos/estándares técnicos** de las reglas **propuestas por el equipo** que siguen pendientes de confirmar con el personal de biblioteca y Control Escolar (B4).

---

## 6. Revisión de la propuesta, trazabilidad y conclusión

### 6.1 Contraste del boceto exploratorio de U3 contra el análisis de U4
* **Aspectos confirmados del wireframe:** La bifurcación visual `03A Éxito` / `03B Error` coincide con la rama `alt` de `U4-E01_Secuencia.drawio`; la leyenda `[Bloqueado: Sin borrar/editar]` en `03A` y `04` corresponde directamente a que `RegistroAcceso` no expone operaciones de borrado ni edición (`RNF-01`).
* **Ajustes detectados para el boceto:**
  1. En `01 Inicio` hace falta mostrar un indicador visible de estado de red y cola local (`En línea / Sin conexión: X pendientes`) para respaldar `RNF-02` y su recuperación FIFO.
  2. El botón `Manual (RF-06)` de la vista `03B` debe abrir un subformulario con selector de comprobante vigente verificado y campo obligatorio de motivo validado por `ExcepcionManual`.

### 6.2 Matriz de trazabilidad (`RF → Modelo U4 → Comprobación`)

| Requisito (U3) | Estado de regla | Caso de uso (Ap. 2) | Dominio / Clases (Ap. 3 y 4) | Secuencia / Comprobación (Ap. 5 / E02) |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Propuesta (por validar en campo) | CU-01 (`«include»` CU-02) | `PadronEscolar`, `UsuarioEscolar` | Secuencia E01 (`buscarMatriculaActiva() == true`) |
| **RF-02** | Propuesta (desglose por confirmar) | CU-04 Consultar resumen semanal | `ResumenSemanal`, `RegistroAcceso` | Secuencia E02 Álvaro (`calcularConteoSemanal()`) |
| **RF-03** | Propuesta (protocolo en puerta B4) | CU-01 (Alternativa A1) | `PadronEscolar` | Secuencia E01 (rama `alt false`) y E02 Mario |
| **RF-04** | Confirmada técnicamente (`F-03`); columnas B4 | CU-05 Actualizar padrón escolar | `PadronEscolar` | Secuencia E02 Justin (`importarArchivo()`) |
| **RF-05** | Propuesta (datos extra por confirmar) | CU-01 (Flujo principal) | `RegistroAcceso` | Secuencia E01 (`guardarInmutable()` + `fechaHoraServidor`) |
| **RF-06** | Propuesta (comprobantes por confirmar B4) | CU-03 (`«extend»` CU-01) | `ExcepcionManual`, `RegistroAcceso` | Secuencia E02 Raúl (tabla permitido vs. rechazado) |
| **RNF-01** | Propuesta técnica (permisos BD) | CU-01 / CU-04 | `RegistroAcceso` (sin `DELETE`/`UPDATE`) | Protocolo SQL `REVOKE` en E02 Mario y Vista 04 |
| **RNF-02** | Propuesta técnica (`F-04` INCIBE) | CU-01 (Alternativa A3) | `ColaOfflineLocal`, `RegistroAcceso` | Regla FIFO y ejemplo de corte en E02 Justin |

### 6.3 Pendientes de confirmación en campo (B4 — sin inventar datos)
1. Confirmar el medio de captura usado hoy en la entrada (teclado, código de barras o lector de credencial).
2. Confirmar con administración las columnas exactas del resumen semanal y si los pases manuales (`RF-06`) se cuentan aparte.
3. Confirmar con Control Escolar quién autoriza el archivo CSV/JSON semestral y sus columnas exactas (`RG-02`).
4. Confirmar con el encargado qué comprobante físico autoriza un acceso manual excepcional (`RF-06`).

### 6.4 Conclusión preliminar
La propuesta de **RE: Biblioteca** es coherente bajo las condiciones delimitadas: cada requisito de U3 tiene respaldo en casos de uso, conceptos de dominio, clases con responsabilidades separadas y mensajes comprobables en secuencia. Queda por verificar en campo las 4 dudas de B4, así como comprobar en implementación real el desempeño en hora pico, la sincronización offline y la aplicación de permisos en base de datos.

### 6.5 Reparto de roles en Unidad 4 y fuentes
* **Raúl Hernández García (Coordinación y apoyo QA):** Apartados 1 y 6, gestión de Trello (`ACT-32` a `ACT-41`), revisión QA del Dominio y aprobación final del PR de `U4-E01`; individual `U4-E02` (`RF-06`) y `U4-E04`.
* **Álvaro Emiliano Castañeda Saavedra (Análisis):** Apartados 2 y 3 (`CasosUso.drawio`, `Dominio.drawio`), apoyo en Apartado 1 y revisión técnica de Clases y Secuencia; individual `U4-E02` (`RF-02`) y `U4-E04`.
* **Justin Emmanuel Núñez Díaz (Desarrollo):** Apartados 4 y 5 (`Clases.drawio`, `Secuencia.drawio`), apoyo en Dominio y revisión técnica de Casos de Uso; individual `U4-E02` (`RF-04`/`RNF-02`) y `U4-E04`.
* **Mario Alberto Rivas Escobar (Documentación):** Estructura GitHub U4, diccionario de clases, verificación documental de PRs e integración del PDF `U4-E01_ReBiblioteca_ModeloAnalisis.pdf`; individual `U4-E02` (`RF-03`/`RNF-01`) y `U4-E04`.
* **Fuentes:** Artefactos U1–U3 del Equipo 7 (`F-01` a `F-04`), OMG UML 2.5.1, diagrams.net, IBM (2025), INCIBE (s. f.) y Cuadernillo U4 de FIS (SCC-1007).
