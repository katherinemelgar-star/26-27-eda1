
# 03. Grafo de relaciones entre el grado y los alumnos

## 1. Descripción

Este grafo representa la conexión entre el árbol del grado de Ingeniería Informática y los árboles individuales de sus estudiantes.

El árbol del grado contiene las asignaturas oficiales y cada árbol de alumno contiene sus matrículas.

Las matrículas mantienen una referencia al identificador de la asignatura correspondiente del plan de estudios.

## 2. Diagrama general

```mermaid
flowchart TD
    G["Grado de Ingeniería Informática"]

    G --> P["Plan de estudios"]
    P --> A["Asignaturas oficiales"]

    A --> A1["ASG001 - Programación I"]
    A --> A2["ASG002 - Matemática I"]
    A --> A3["ASG003 - Física"]
    A --> A4["ASG004 - Programación II"]

    A1 --> R1["Referencia oficial"]
    A2 --> R2["Referencia oficial"]

    E1["Alumno 1"] --> M1["Matrícula de Programación I"]
    E1 --> M2["Matrícula de Matemática I"]

    E2["Alumno 2"] --> M3["Matrícula de Programación I"]
    E2 --> M4["Matrícula de Física"]

    M1 -.-> A1
    M2 -.-> A2
    M3 -.-> A1
    M4 -.-> A3

    M1 --> C1["Historial de convocatorias"]
    M3 --> C2["Historial de convocatorias"]

    C1 --> S1["Aprobada"]
    C2 --> S2["Suspensa"]

    classDef degree fill:#1e3a8a,color:#fff
    classDef subject fill:#dbeafe,color:#1e3a8a
    classDef student fill:#dcfce7,color:#166534
    classDef enrollment fill:#fef3c7,color:#78350f

    class G,P degree
    class A,A1,A2,A3,A4,R1,R2 subject
    class E1,E2 student
    class M1,M2,M3,M4,C1,C2,S1,S2 enrollment
```

## 3. Relaciones existentes

| Origen | Relación | Destino |
|---|---|---|
| Grado | Contiene | Plan de estudios |
| Plan de estudios | Contiene | Cursos |
| Curso | Contiene | Semestres |
| Semestre | Contiene | Asignaturas |
| Alumno | Tiene | Trayectoria académica |
| Trayectoria | Contiene | Matrículas |
| Matrícula | Referencia | Asignatura oficial |
| Matrícula | Registra | Convocatorias |
| Convocatoria | Tiene | Calificación y estado |

## 4. Identificación de las asignaturas

Para conectar correctamente los dos árboles, cada asignatura oficial tendrá un identificador único.

Ejemplo:

| ID | Asignatura |
|---|---|
| ASG001 | Tecnología y Estructura de Ordenadores |
| ASG002 | Programación I |
| ASG003 | Introducción a la Gestión de Proyectos de Software |
| ASG004 | Matemática I |
| ASG005 | Física |
| ASG006 | Matemática II |
| ASG007 | Programación II |

Los alumnos utilizarán estos identificadores cuando se matriculen de las asignaturas.

## 5. Ejemplo de conexión

Si dos alumnos se matriculan de Programación I:

- Ambos tendrán una matrícula propia.
- Ambas matrículas apuntarán a ASG002.
- Cada alumno tendrá su propio historial de convocatorias.
- Los resultados académicos de un alumno no modificarán los del otro.

## 6. Ventajas de utilizar el grafo

- Conecta los dos árboles.
- Evita duplicar la información oficial de las asignaturas.
- Permite conocer qué alumnos están matriculados en una asignatura.
- Permite consultar las matrículas de cada alumno.
- Facilita el seguimiento académico.
- Permite relacionar diferentes trayectorias con el mismo plan de estudios.

## 7. Estructuras de datos complementarias

Además de árboles y grafos, el sistema contempla otras estructuras:

| Estructura | Aplicación |
|---|---|
| Listas | Asignaturas de cada semestre |
| Pilas | Historial de operaciones de matrícula y deshacer cambios |
| Colas | Solicitudes de matrícula pendientes |
| Árboles | Plan de estudios y trayectoria del alumno |
| Grafos | Conexiones entre asignaturas oficiales y matrículas |
