# C. Proceso actual (AS-IS) y propuesta de mejora (TO-BE)

### 1. Tabla de pasos del proceso actual (AS-IS)

| Paso | Responsable actual | Actividad y dato o documento utilizado |
| :--- | :--- | :--- |
| **1** | Estudiante o docente | Llega a la puerta de la biblioteca para ingresar y proporciona sus datos de identificación (matrícula, nombre y carrera) en la computadora local de la entrada. |
| **2** | Personal encargado de la biblioteca | Verifica si la persona anotó sus datos; si no lo hizo, le solicita que se registre antes de permitirle el acceso. |
| **3** | Sistema / Archivo local | Almacena la hora de entrada en la computadora local sin consultar el padrón escolar para verificar si la matrícula ingresada es real y está activa. |
| **4** | Estudiante o docente | Ingresa a las instalaciones, realiza sus actividades (consulta de material, estudio, uso de mesas) y regresa a la puerta para retirarse. |
| **5** | Personal encargado de la biblioteca | Revisa si el usuario avisa o registra su salida para anotar la hora; si la persona se retira directamente, el registro permanece incompleto en el historial. |
| **6** | Sistema / Archivo local | Guarda el historial de accesos en el equipo local sin mecanismos de bloqueo contra modificaciones o eliminaciones, impidiendo obtener estadísticas confiables. |

---

### 2. Decisiones incluidas en el AS-IS
* **Decisión 1 (`¿Proporcionó datos al entrar?`):** Evaluada por el personal encargado. Si la condición es `[Sí]`, se procede a capturar la entrada en el archivo local. Si es `[No]`, el encargado le indica a la persona que se registre antes de pasar.
* **Decisión 2 (`¿Registra su salida al retirarse?`):** Evaluada al momento del egreso. Si la condición es `[Sí]`, el sistema guarda la hora de salida asociada al registro de entrada. Si es `[No]`, la persona se retira y el registro se queda incompleto en el historial (sin hora de salida).

---

### 3. Regla del negocio
Toda persona (estudiante o docente) que ingrese o salga de las instalaciones de la biblioteca debe contar con una matrícula activa y válida registrada en el padrón oficial de la institución. *(Fuentes: Propuesta Inicial del Proyecto v0, Apartado B; y U2-E01 Parte 1, Apartado A. Pendiente de confirmación presencial en entrevista con el encargado de biblioteca y Control Escolar).*

---

### 4. Dudas pendientes por comprobar en campo
1. ¿Qué software o tipo de archivo utiliza actualmente la computadora de la entrada para guardar los registros (Excel, Access, sistema propio)?
2. ¿Existe algún perfil de usuario en el equipo local que impida editar o eliminar filas del historial?
3. ¿Bajo qué mecanismo o formato (API local, archivo CSV o JSON) el departamento escolar nos permitirá consultar las matrículas vigentes?

---

### 5. Diagrama de Actividades UML del Proceso Actual (AS-IS)

```mermaid
flowchart TD
    subgraph Estudiante_o_Docente ["Estudiante o docente"]
        Inicio(( )) --> P1["1. Llega a la entrada de la biblioteca para ingresar"]
        P1 --> P2["2. Proporciona sus datos de identificación en la entrada"]
        P6["6. Usa las instalaciones y se dirige a la puerta para salir"]
    end

    subgraph Encargado_Biblioteca ["Personal encargado de la biblioteca"]
        P2 --> D1{"3. ¿Proporcionó datos de entrada?"}
        D1 -- "[No]" --> P3a["3a. Solicita a la persona que anote sus datos"]
        P3a --> P2
        D1 -- "[Sí]" --> P4["4. Captura la entrada sin validación estricta de matrícula"]
        P6 --> D2{"7. ¿Registra su salida al retirarse?"}
        D2 -- "[Sí]" --> P8["8. Anota la hora de salida de la persona"]
    end

    subgraph Sistema_Local ["Sistema / Archivo local de la biblioteca"]
        P4 --> P5["5. Guarda entrada en archivo local (sin bloqueo contra borrado)"]
        P5 --> P6
        D2 -- "[No]" --> P7a["7a. El registro queda incompleto en el historial (sin hora de salida)"]
        P8 --> P9["Guarda el registro en el historial local (vulnerable a edición o eliminación)"]
        P7a --> Fin((( )))
        P9 --> Fin
    end
