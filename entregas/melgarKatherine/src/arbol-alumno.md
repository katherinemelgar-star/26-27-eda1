
# 02. Árbol del Alumno

## 1. Descripción

El árbol del alumno representa su trayectoria académica individual dentro del Grado de Ingeniería Informática.

Cada alumno tendrá su propio árbol, independiente del resto de estudiantes, pero conectado con el plan de estudios oficial.

## 2. Reglas del árbol

- Cada alumno pertenece a un grado.
- Cada alumno tiene una trayectoria académica.
- La trayectoria contiene hasta 4 cursos.
- Cada curso contiene 2 semestres.
- Cada semestre contiene entre 1 y 8 asignaturas matriculadas.
- El alumno puede comenzar en septiembre o febrero.
- Una asignatura puede repetirse en diferentes matrículas.
- Cada asignatura conserva su historial de convocatorias.
- Se registran hasta tres suspensos antes de requerir revisión de la situación académica.

## 3. Estructura general

```mermaid
flowchart TD
    A["ALUMNO"]

    A --> D["Datos del alumno"]
    A --> G["Grado de Ingeniería Informática"]
    A --> T["Trayectoria académica"]

    D --> D1["ID del alumno"]
    D --> D2["Nombre"]
    D --> D3["Año de inicio"]
    D --> D4["Semestre de incorporación"]

    T --> C1["1.º Curso"]
    T --> C2["2.º Curso"]
    T --> C3["3.º Curso"]
    T --> C4["4.º Curso"]

    C1 --> S11["Semestre 1"]
    C1 --> S12["Semestre 2"]

    C2 --> S21["Semestre 1"]
    C2 --> S22["Semestre 2"]

    C3 --> S31["Semestre 1"]
    C3 --> S32["Semestre 2"]

    C4 --> S41["Semestre 1"]
    C4 --> S42["Semestre 2"]

    classDef root fill:#166534,color:#fff
    classDef data fill:#dcfce7,color:#166534
    classDef course fill:#dbeafe,color:#1e3a8a
    classDef semester fill:#fef3c7,color:#78350f

    class A root
    class D,D1,D2,D3,D4,G data
    class T,C1,C2,C3,C4 course
    class S11,S12,S21,S22,S31,S32,S41,S42 semester
```

## 4. Incorporación del alumno

El sistema debe permitir que un estudiante comience sus estudios en cualquiera de los dos semestres.

```mermaid
flowchart TD
    A["Nuevo alumno"] --> B{"¿Cuándo comienza?"}

    B -->|"Septiembre"| C["Primer semestre"]
    B -->|"Febrero"| D["Segundo semestre"]

    C --> E["Comienza su trayectoria"]
    D --> E

    E --> F["Se crea su matrícula"]
    F --> G["Se incorporan las asignaturas elegidas"]
```

El semestre de incorporación determina dónde comienza la trayectoria del alumno.

No es obligatorio que todos los alumnos tengan asignaturas matriculadas en el primer semestre.

## 5. Estructura de cada semestre

Cada semestre tendrá una lista de asignaturas matriculadas.

```mermaid
flowchart TD
    S["Semestre del alumno"]

    S --> L["Lista de asignaturas"]

    L --> A1["Asignatura 1"]
    L --> A2["Asignatura 2"]
    L --> A3["Asignatura 3"]
    L --> A4["..."]
    L --> A8["Asignatura 8"]

    R["Restricciones de matrícula"]
    R --> R1["Mínimo: 1 asignatura"]
    R --> R2["Máximo: 8 asignaturas"]
```

La cantidad de asignaturas puede variar en función de las necesidades académicas del estudiante.

## 6. Estructura de una asignatura matriculada

Cada asignatura matriculada tendrá una referencia a la asignatura oficial del grado y un historial de convocatorias.

```mermaid
flowchart TD
    A["Asignatura matriculada"]

    A --> D["Datos de la asignatura"]
    A --> H["Historial de convocatorias"]

    D --> D1["ID de asignatura"]
    D --> D2["Nombre"]
    D --> D3["Créditos"]
    D --> D4["Tipo"]

    H --> C1["Convocatoria 1"]
    H --> C2["Convocatoria 2"]
    H --> C3["Convocatoria 3"]
    H --> C4["Intento posterior, si está autorizado"]

    C1 --> E1["Calificación y estado"]
    C2 --> E2["Calificación y estado"]
    C3 --> E3["Calificación y estado"]
    C4 --> E4["Calificación y estado"]
```

## 7. Ejemplo de asignatura repetida

El siguiente ejemplo representa a un alumno que suspende Programación I en tres ocasiones.

```mermaid
flowchart TD
    A["Programación I"]

    A --> C1["Primera convocatoria"]
    C1 --> S1["Suspensa"]

    S1 --> C2["Segunda convocatoria"]
    C2 --> S2["Suspensa"]

    S2 --> C3["Tercera convocatoria"]
    C3 --> S3["Suspensa"]

    S3 --> R["Tres suspensos registrados"]
    R --> X["Revisión de la situación académica"]
    X --> N["Nuevo intento, si está autorizado"]
    N --> F["Resultado: aprobada o suspensa"]

    classDef failed fill:#fee2e2,color:#991b1b
    classDef review fill:#fef3c7,color:#78350f
    classDef passed fill:#dcfce7,color:#166534

    class S1,S2,S3 failed
    class R,X review
    class F passed
```

Una asignatura puede tener varias matrículas a lo largo de la trayectoria del alumno.

El historial de convocatorias permite consultar los intentos realizados y sus resultados.

## 8. Estados de las asignaturas

Cada asignatura puede encontrarse en alguno de estos estados:

| Estado | Significado |
|---|---|
| Pendiente | Todavía no se ha evaluado |
| Aprobada | El alumno ha superado la asignatura |
| Suspensa | El alumno no ha superado la convocatoria |
| No presentada | El alumno no se ha presentado |

## 9. Datos de cada convocatoria

Cada convocatoria almacenará:

- Identificador de convocatoria.
- Número de convocatoria.
- Fecha de evaluación.
- Calificación obtenida.
- Estado de la convocatoria.

## 10. Reglas de funcionamiento

1. Cada alumno tendrá su propio árbol.
2. El alumno podrá comenzar en septiembre o febrero.
3. Cada curso tendrá dos semestres.
4. Cada semestre tendrá entre 1 y 8 asignaturas.
5. Las asignaturas matriculadas estarán vinculadas al plan de estudios oficial.
6. Las asignaturas podrán repetirse.
7. Cada asignatura conservará su historial de convocatorias.
8. Se contabilizarán los suspensos.
9. Al alcanzar tres suspensos se contemplará una revisión de la situación académica.
10. Los intentos posteriores dependerán de la autorización y normativa correspondiente.
