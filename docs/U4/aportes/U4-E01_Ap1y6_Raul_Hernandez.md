# Aporte U4-E01 — Apartado 1 (Coordinación y Análisis)

**Responsable:** Raúl Hernández García (Coordinación)  
**Apoyo:** Álvaro Emiliano Castañeda Saavedra (Análisis)  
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
