# Aporte U4-E01 — Apartados 1 y 6 (Coordinación e Integración)

**Responsable:** Raúl Hernández García (Coordinación y apoyo QA)  
**Apoyo:** Álvaro Emiliano Castañeda Saavedra (Alcance) y Equipo 7 (Validación en `u4-integracion`)  
**Proyecto:** RE: Biblioteca — Control de Acceso Escolar (Equipo 7 - EQ07 - Pibbles)  


---

## 1. Antecedentes y alcance

### 1.1 Continuidad del proyecto (U1 a U3)
El presente modelo de análisis da seguimiento directo a los entregables validados en las tres unidades previas del proyecto **RE: Biblioteca** (repositorio `fis-2026-e03-Re-Biblioteca`), evitando duplicar o reelaborar documentación ya cerrada:

- **Unidad 1 (Diagnóstico y objetivo — `docs/U1/`):** En la operación local actual de la biblioteca no se comprueba si la matrícula está vigente, los registros del historial pueden modificarse o eliminarse sin auditoría y administración carece de reportes semanales fidedignos (`F-01`, `F-03`).
- **Unidad 2 (Proceso prioritario TO-BE — `docs/U2/`):** El alcance del sistema se delimitó exclusivamente al **control de entrada y salida de estudiantes y docentes en el mostrador de la biblioteca** mediante una aplicación web en línea que verifica la matrícula contra el padrón escolar vigente antes de almacenar el movimiento (`F-02`).
- **Unidad 3 (Requisitos y prototipo exploratorio — `docs/U3/`):** Se estableció la **Ruta B directa (sin épica)** conformada por 6 requisitos funcionales (`RF-01` a `RF-06`), 2 requisitos no funcionales (`RNF-01` y `RNF-02`), 2 reglas del dominio (`RG-01` y `RG-02`) y el wireframe exploratorio de 4 momentos y 5 estados (`01 Inicio`, `02 Acción`, `03A Éxito`, `03B Error` y `04 Resultado`).

### 1.2 Frontera del análisis y distinción de reglas (Confirmadas vs. Propuestas)
- **Dentro del alcance:** Modelar casos de uso, dominio, clases, una instancia concreta y la secuencia del escenario prioritario en mostrador (`RF-01`, `RF-03`, `RF-05`, `RNF-01`), así como su vinculación con el reporte semanal (`RF-02`), la actualización del padrón (`RF-04`), el acceso manual supervisado (`RF-06`) y el respaldo temporal sin conexión (`RNF-02`).
- **Fuera del alcance:** Préstamos y devoluciones de acervo bibliográfico, catálogo de libros, gestión de multas y aplicación móvil nativa.
- **Transparencia sobre reglas:** A lo largo de todo el expediente se diferencian explícitamente las reglas **respaldadas en documentos previos y estándares técnicos** de las reglas **propuestas por el equipo** que permanecen pendientes de validación en campo con el personal de biblioteca y Control Escolar (B4).

---

## 6. Revisión de la propuesta, trazabilidad y conclusión

### 6.1 Contraste del boceto exploratorio de U3 contra el análisis de U4
- **Elementos confirmados del wireframe:** La bifurcación visual entre `03A Éxito` y `03B Error` corresponde directamente con el fragmento `alt` de `U4-E01_Secuencia.drawio`; asimismo, la etiqueta `[Bloqueado: Sin borrar/editar]` en `03A` y `04` refleja fielmente que la clase `RegistroAcceso` omite operaciones de eliminación y edición (`RNF-01`).
- **Ajustes identificados para el boceto:**
  1. En `01 Inicio` se requiere incorporar un indicador visible del estado de conectividad y cola local (`En línea / Sin conexión: X pendientes`) para sustentar `RNF-02` y su sincronización FIFO.
  2. La acción `Manual (RF-06)` dentro de la vista `03B` debe desplegar un subformulario con selector de comprobante físico vigente y campo obligatorio de motivo validado mediante `ExcepcionManual`.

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
1. Verificar el dispositivo o medio de captura utilizado actualmente en el mostrador (teclado, código de barras o lector de credencial).
2. Validar con el personal administrativo las columnas exactas del resumen semanal y si los accesos manuales (`RF-06`) se contabilizan por separado.
3. Confirmar con Control Escolar quién autoriza la entrega del archivo CSV/JSON semestral y su estructura definitiva de columnas (`RG-02`).
4. Confirmar con el encargado de biblioteca qué documentos físicos autorizan un pase manual excepcional (`RF-06`).

### 6.4 Conclusión de la integración (Unidad 4)
Una vez consolidados y verificados los artefactos desde `u4-raul-hernandez` hacia la rama `u4-integracion`, se concluye que la propuesta de **RE: Biblioteca** es consistente dentro de las fronteras delimitadas: cada requisito vigente de U3 cuenta con respaldo trazable en casos de uso, conceptos del dominio, clases con responsabilidades definidas y mensajes verificables en secuencia. Quedan pendientes de comprobación en campo las 4 definiciones operativas de B4, así como la validación técnica en etapa de implementación respecto al rendimiento en hora pico, la sincronización sin conexión y las restricciones de permisos en base de datos.

### 6.5 Reparto de roles en Unidad 4 y fuentes
- **Raúl Hernández García (Coordinación y apoyo QA):** Redacción de Apartados 1 y 6, seguimiento en Trello (`ACT-32` a `ACT-41`), revisión QA de modelos y validación de integración; entregas individuales `U4-E02` (`RF-06`) y `U4-E04`.
- **Álvaro Emiliano Castañeda Saavedra (Análisis):** Elaboración de Apartados 2 y 3 (`CasosUso.drawio`, `Dominio.drawio`), apoyo en Apartado 1 y validación técnica de Clases y Secuencia; entregas individuales `U4-E02` (`RF-02`) y `U4-E04`.
- **Justin Emmanuel Núñez Díaz (Desarrollo):** Elaboración de Apartados 4 y 5 (`Clases.drawio`, `Secuencia.drawio`), apoyo en Dominio y validación técnica de Casos de Uso; entregas individuales `U4-E02` (`RF-04`/`RNF-02`) y `U4-E04`.
- **Mario Alberto Rivas Escobar (Documentación):** Estructura de carpetas U4, diccionario de clases, revisión documental de PRs e integración del PDF `U4-E01_ReBiblioteca_ModeloAnalisis.pdf`; entregas individuales `U4-E02` (`RF-03`/`RNF-01`) y `U4-E04`.
- **Fuentes:** Entregables U1–U3 del Equipo 7 (`F-01` a `F-04`), OMG UML 2.5.1, diagrams.net, IBM (2025), INCIBE (s. f.) y Cuadernillo U4 de FIS (SCC-1007).
