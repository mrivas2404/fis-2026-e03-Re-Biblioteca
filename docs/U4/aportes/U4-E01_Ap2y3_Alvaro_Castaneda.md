# Aporte U4-E01 — Apartados 2 y 3 (Análisis)
**Responsable:** Álvaro Emiliano Castañeda Saavedra (Análisis)  
**Apoyo en Dominio:** Justin Emmanuel Núñez Díaz (Desarrollo)  
**Proyecto:** RE: Biblioteca — Control de Acceso Escolar (Equipo 7 - EQ07 - Pibbles)

---

## 2. Modelo de requisitos y casos de uso

### 2.1 Requisitos vigentes del proceso prioritario y estado de validación
Partimos de los 8 requisitos de la Unidad 3 acotados al control de acceso en mostrador (Ruta B directa), distinguiendo expresamente qué proviene de documentos/estándares previos y qué reglas siguen como propuesta del equipo hasta confirmarse con la biblioteca y Control Escolar:

| ID | Tipo / Prioridad | Enunciado resumido | Estado de validación de regla |
| :--- | :--- | :--- | :--- |
| **RF-01** | Funcional · P1 | Comprobar que la matrícula exista y esté activa en el padrón escolar antes de guardar. | Propuesta del equipo (respaldada en `F-01`, `F-02`, `F-04`; por confirmar captura en puerta). |
| **RF-02** | Funcional · P2 | Mostrar resumen semanal contando únicamente entradas que pasaron la validación. | Propuesta del equipo (por confirmar con administración desglose y conteo de manuales). |
| **RF-03** | Funcional · P1 | Detener la transacción y mostrar alerta en texto si la matrícula no existe o está inactiva. | Propuesta del equipo (respaldada en `F-02`; por validar protocolo físico en puerta). |
| **RF-04** | Funcional · P2 | Importar y actualizar el padrón escolar mediante archivo CSV o JSON de Control Escolar. | Viabilidad técnica confirmada (`F-03`); columnas y autorización pendientes en Control Escolar. |
| **RF-05** | Funcional · P1 | Guardar automáticamente matrícula, tipo de movimiento y fecha/hora exacta del servidor. | Propuesta del equipo (respaldada en `F-01` y `F-02`). |
| **RF-06** | Funcional · P3 | Registrar acceso manual supervisado con comprobante vigente y motivo obligatorio. | Propuesta del equipo (comprobantes aceptados pendientes de confirmar con encargado). |
| **RNF-01** | No Funcional · P1 | Restringir permisos `DELETE` y `UPDATE` en BD y ocultar edición/borrado en pantalla. | Propuesta técnica (pendiente de verificar configuración real en servidor de BD). |
| **RNF-02** | No Funcional · P2 | Guardar temporalmente en caché local si cae internet y sincronizar en orden FIFO al volver red. | Propuesta técnica (`F-04` INCIBE; límite de 24 h / 500 registros por confirmar). |

### 2.2 Diagrama de casos de uso
*Archivo editable:* `docs/U4/modelos/U4-E01_CasosUso.drawio`
* **Límite:** `Sistema RE: Biblioteca (Control de Acceso Escolar)`.
* **Actores:** `Usuario escolar`, `Encargado de biblioteca`, `Personal administrativo`, `Control Escolar`.
* **Relaciones:** `CU-01 Registrar acceso` **`«include»`** `CU-02 Validar matrícula` (siempre obligatoria en acceso ordinario); `CU-03 Registrar acceso manual` **`«extend»`** `CU-01 Registrar acceso` bajo la condición `[matrícula no encontrada y comprobante vigente]`.

### 2.3 Ficha del caso de uso principal (CU-01)
* **Objetivo:** Registrar una entrada o salida en el mostrador comprobando antes que la matrícula esté activa en la lista escolar.
* **Actores:** Usuario escolar (principal) y Encargado de biblioteca (supervisión).
* **Precondición:** Existe un padrón vigente cargado (`RF-04`) y el módulo de mostrador está abierto (Vista 01).
* **Camino principal:** 1) Selecciona `Entrada`/`Salida` y captura matrícula; 2) Solicita validar y registrar; 3) El sistema ejecuta `CU-02 Validar matrícula` (`«include»`); 4) Al confirmar estado activo, guarda matrícula, movimiento y hora del servidor en modo inmutable (`RF-05`, `RNF-01`); 5) Confirma en Vista 03A.
* **Alternativas / Errores:** A1) Matrícula inexistente/inactiva → detiene el guardado sin insertar fila y muestra alerta con opción de reintentar (Vista 03B, `RF-03`); A2) Comprobante vigente fuera de lista → el encargado abre `CU-03 Registrar acceso manual` (`«extend»`, `RF-06`); A3) Corte de internet → guarda en cola local FIFO hasta reconexión (`RNF-02`).
* **Postcondición:** Movimiento válido almacenado de forma inmutable para alimentar `CU-04`, o rechazo limpio sin ensuciar el historial.

---

## 3. Modelo de dominio
*Archivo editable:* `docs/U4/modelos/U4-E01_Dominio.drawio`

### 3.1 Conceptos definidos (sin métodos ni botones)
* **PadronEscolar:** Lista oficial semestral de matrículas emitida por Control Escolar (`RG-02`).
* **UsuarioEscolar:** Estudiante o docente identificado por matrícula y estado (`activo`/`inactivo`).
* **RegistroAcceso:** Evento inmutable de entrada o salida con marca de tiempo del servidor.
* **ResumenSemanal:** Corte administrativo que contabiliza las entradas validadas de una semana.
* **ExcepcionManual:** Justificación y comprobante verificado para un acceso manual supervisado.
* **RespaldoLocalOffline:** Cola local temporal (FIFO) que retiene movimientos durante un corte de red.

### 3.2 Multiplicidades justificadas
* `PadronEscolar (1)` — `contiene` — `(1..*) UsuarioEscolar` (`RG-02`, `RF-04`).
* `UsuarioEscolar (1)` — `realiza` — `(0..*) RegistroAcceso` (`RG-01`, `RF-01`).
* `RegistroAcceso (0..*)` — `integra` — `(1) ResumenSemanal` (`RF-02`, admite semanas con 0 accesos).
* `RegistroAcceso (1)` — `justifica` — `(0..1) ExcepcionManual` (`RF-06`, solo existe en excepciones).
* `RespaldoLocalOffline (0..1)` — `resguarda temporalmente` — `(0..*) RegistroAcceso` (`RNF-02`).
