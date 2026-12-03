# Aporte U4-E01 — Apartados 4 y 5 (Desarrollo)
**Responsable:** Justin Emmanuel Núñez Díaz (Desarrollo)  
**Apoyo:** Mario Alberto Rivas Escobar (Diccionario) y Raúl Hernández García (QA Secuencia).  
**Proyecto:** RE: Biblioteca — Control de Acceso Escolar (Equipo 7 - EQ07 - Pibbles)

---

## 4. Clases y objetos

### 4.1 Diagrama de clases de diseño
*Archivo editable:* `docs/U4/modelos/U4-E01_Clases.drawio`

Se modelan 6 clases de diseño derivadas del dominio con atributos privados (`-`), operaciones públicas (`+`) y multiplicidades coherentes: `PadronEscolar`, `UsuarioEscolar`, `RegistroAcceso`, `ColaOfflineLocal`, `ResumenSemanal` y `ExcepcionManual`. Para respaldar `RNF-01`, `RegistroAcceso` intencionalmente **no incluye** métodos `eliminar()` ni `editar()`.

### 4.2 Objeto concreto (Instancia)
* **Instancia:** `acceso01 : RegistroAcceso`
  * `folio = "ACC-342"`
  * `matricula = "241000164"`
  * `tipoMovimiento = "ENTRADA"`
  * `fechaHoraServidor = "17/11/2026 09:15:22"`
  * `origen = "VALIDADO"`

### 4.3 Diccionario breve de clases (coordinado con Mario Rivas — Documentación)

| Clase | Atributos principales | Operaciones propuestas | Responsabilidad |
| :--- | :--- | :--- | :--- |
| **PadronEscolar** | `- semestre: String`, `- fechaActualizacion: Date`, `- fuenteArchivo: String` | `+ importarArchivo(archivo: File): Int`, `+ buscarMatriculaActiva(mat: String): Bool` | Importa el padrón CSV/JSON (`RF-04`) y comprueba vigencia de matrículas (`RF-01`). |
| **UsuarioEscolar** | `- matricula: String`, `- nombre: String`, `- activo: Boolean` | `+ estaActivo(): Boolean`, `+ obtenerMatricula(): String` | Conserva los datos mínimos del usuario escolar para su validación. |
| **RegistroAcceso** | `- folio: String`, `- matricula: String`, `- tipoMovimiento: String`, `- fechaHoraServidor: DateTime`, `- origen: String` | `+ guardarInmutable(): Boolean`, `+ consultarPorSemana(ini: Date): List` | Registra accesos con hora del servidor (`RF-05`) sin permitir `DELETE` ni `UPDATE` (`RNF-01`). |
| **ColaOfflineLocal** | `- idLocal: String`, `- estadoSync: String`, `- timestampLocal: DateTime` | `+ encolarMovimiento(reg): Boolean`, `+ sincronizarFIFO(): Integer` | Conserva registros en caché local durante cortes de red y los recupera en orden FIFO con deduplicación (`RNF-02`). |
| **ResumenSemanal** | `- semanaInicio: Date`, `- totalEntradasValidas: Integer`, `- desgloseDiario: Map` | `+ calcularConteoSemanal(ini: Date): Int`, `+ excluirRechazos(): Boolean` | Calcula el conteo semanal y diario únicamente sobre accesos validados (`RF-02`). |
| **ExcepcionManual** | `- motivo: String`, `- comprobanteTipo: String`, `- autorizadoPor: String` | `+ validarComprobante(): Boolean`, `+ validarMotivoObligatorio(): Bool` | Valida que todo acceso excepcional tenga comprobante vigente y motivo escrito (`RF-06`). |

---

## 5. Secuencia y responsabilidades

### 5.1 Diagrama de secuencia del escenario prioritario
*Archivo editable:* `docs/U4/modelos/U4-E01_Secuencia.drawio`

1. `UsuarioEscolar` → `:InterfazAcceso`: `1. ingresarMatricula(matricula, "ENTRADA")`
2. `:InterfazAcceso` → `:PadronEscolar`: `2. buscarMatriculaActiva(matricula)`
3. `:PadronEscolar` ⇢ `:InterfazAcceso`: `3. resultado: Boolean`
4. Recuadro **`alt`**:
   * **`[resultado == true]`:** `:InterfazAcceso` → `:RegistroAcceso` (`4a. guardarInmutable(...)`) ⇢ `5a. confirmado (folio, fechaHoraServidor)` ⇢ `6a. confirmar("[OK] ENTRADA REGISTRADA")`.
   * **`[resultado == false]`:** `:InterfazAcceso` ⇢ `UsuarioEscolar` (`4b. mostrarError("MATRICULA NO ENCONTRADA")`, deteniendo la transacción sin insertar fila en BD).

### 5.2 Responsabilidades por módulo
* **Interfaz (`InterfazAcceso`):** Captura de datos, avisos en pantalla (`03A`/`03B`) y detección de estado de red.
* **Validación y padrón (`PadronEscolar`):** Carga de CSV/JSON y comprobación contra padrón activo.
* **Persistencia inmutable (`RegistroAcceso`):** Inserción con hora del servidor y restricción de privilegios `DELETE`/`UPDATE`.
* **Continuidad y reportes (`ColaOfflineLocal` / `ResumenSemanal`):** Resguardo temporal FIFO sin red y cálculo de conteos semanales.
- **Respaldo editable:** Todos los mensajes y operaciones descritos corresponden exactamente con `U4-E01_Clases.drawio` y `U4-E01_Secuencia.drawio`, listos para consolidarse en la rama `integracion`.
