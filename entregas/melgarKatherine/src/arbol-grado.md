
# 01. Árbol del Grado de Ingeniería Informática

## 1. Descripción

Este árbol representa la estructura del Grado de Ingeniería Informática.

La jerarquía está formada por cuatro niveles:

- G: Grado.
- C: Curso.
- S: Semestre.
- A: Asignatura.

## 2. Reglas de la estructura

- Cada grado contiene exactamente 4 cursos.
- Cada curso contiene exactamente 2 semestres.
- Cada semestre contiene entre 1 y 8 asignaturas.
- Cada asignatura dispone de nombre, créditos, tipo e idioma.

## 3. Árbol general

```mermaid
flowchart TD
    G["G - Ingeniería Informática"]

    G --> C1["C1 - 1.º Curso"]
    G --> C2["C2 - 2.º Curso"]
    G --> C3["C3 - 3.º Curso"]
    G --> C4["C4 - 4.º Curso"]

    C1 --> S11["S1 - Semestre 1"]
    C1 --> S12["S2 - Semestre 2"]

    C2 --> S21["S1 - Semestre 1"]
    C2 --> S22["S2 - Semestre 2"]

    C3 --> S31["S1 - Semestre 1"]
    C3 --> S32["S2 - Semestre 2"]

    C4 --> S41["S1 - Semestre 1"]
    C4 --> S42["S2 - Semestre 2"]

    classDef grado fill:#1e3a8a,color:#fff
    classDef curso fill:#dbeafe,color:#1e3a8a
    classDef semestre fill:#fef3c7,color:#78350f

    class G grado
    class C1,C2,C3,C4 curso
    class S11,S12,S21,S22,S31,S32,S41,S42 semestre
```

---

# 4. ASIGNATURAS DEL PLAN DE ESTUDIOS

## 1.º CURSO

### Semestre 1

```mermaid
flowchart TD
    S["1.º Curso - Semestre 1"]

    S --> A1["Tecnología y Estructura de Ordenadores - 6 ECTS"]
    S --> A2["Programación I - 6 ECTS"]
    S --> A3["Introducción a la Gestión de Proyectos de Software - 6 ECTS"]
    S --> A4["Matemática I - 6 ECTS"]
    S --> A5["Física - 6 ECTS"]
```

**Total: 30 ECTS**

### Semestre 2

```mermaid
flowchart TD
    S["1.º Curso - Semestre 2"]

    S --> A1["Matemática II - 6 ECTS"]
    S --> A2["Programación II - 6 ECTS"]
    S --> A3["Tecnologías de la Información y Comunicación - 6 ECTS"]
    S --> A4["Matemática Discreta - 6 ECTS"]
    S --> A5["Lógica - 6 ECTS"]
```

**Total: 30 ECTS**

---

## 2.º CURSO

### Semestre 1

```mermaid
flowchart TD
    S["2.º Curso - Semestre 1"]

    S --> A1["Redes de Ordenadores - 6 ECTS"]
    S --> A2["Estadística - 6 ECTS"]
    S --> A3["Bases de Datos I - 6 ECTS"]
    S --> A4["Estructuras de Datos y Algoritmos I - 6 ECTS"]
    S --> A5["Matemática Numérica - 6 ECTS"]
```

**Total: 30 ECTS**

### Semestre 2

```mermaid
flowchart TD
    S["2.º Curso - Semestre 2"]

    S --> A1["Lenguajes de Programación - 6 ECTS"]
    S --> A2["Sistemas Operativos - 6 ECTS"]
    S --> A3["Bases de Datos II - 6 ECTS"]
    S --> A4["Estructuras de Datos y Algoritmos II - 6 ECTS"]
    S --> A5["Inglés II - 6 ECTS"]
```

**Total: 30 ECTS**

---

## 3.º CURSO

### Semestre 1

```mermaid
flowchart TD
    S["3.º Curso - Semestre 1"]

    S --> A1["Ingeniería de Software I - 6 ECTS"]
    S --> A2["Sistemas Distribuidos y Programación en Paralelo - 6 ECTS"]
    S --> A3["Ética y Legislación Informática - 6 ECTS"]
    S --> A4["Inglés III - 6 ECTS"]
    S --> O["Optativa I - 6 ECTS"]

    O --> O1["Organización de Empresas"]
    O --> O2["Investigación de Mercados"]
    O --> O3["Teoría y Práctica de la Comunicación Visual"]
    O --> O4["Contabilidad I"]
    O --> O5["Laboratorio de Nuevas Tendencias en Tecnologías I"]
```

**Total: 30 ECTS**

### Semestre 2

```mermaid
flowchart TD
    S["3.º Curso - Semestre 2"]

    S --> A1["Ingeniería de Software II - 6 ECTS"]
    S --> A2["Dirección de Sistemas de Información - 6 ECTS"]
    S --> A3["Seguridad Informática y Criptografía - 6 ECTS"]
    S --> A4["Inglés IV - 6 ECTS"]
    S --> O["Optativa II - 6 ECTS"]

    O --> O1["Recursos Humanos"]
    O --> O2["Marketing Estratégico y Operativo"]
    O --> O3["Sociedad de la Información y el Conocimiento"]
    O --> O4["Contabilidad II"]
    O --> O5["Laboratorio de Nuevas Tendencias en Tecnologías II"]
```

**Total: 30 ECTS**

---

## 4.º CURSO

### Semestre 1

```mermaid
flowchart TD
    S["4.º Curso - Semestre 1"]

    S --> A1["Practicum - 6 ECTS"]
    S --> A2["Programación Web I - 6 ECTS"]
    S --> A3["Inteligencia Artificial - 6 ECTS"]
    S --> A4["Proyectos - 6 ECTS"]
    S --> O["Optativa III - 6 ECTS"]

    O --> O1["Automática y Control"]
    O --> O2["Marketing Digital y Medios Interactivos"]
    O --> O3["Animación Digital"]
    O --> O4["Matemáticas Financieras"]
    O --> O5["Taller de gestión de proyectos de software I"]
```

**Total: 30 ECTS**

### Semestre 2

```mermaid
flowchart TD
    S["4.º Curso - Semestre 2"]

    S --> A1["Trabajo de Fin de Grado - 12 ECTS"]
    S --> A2["Programación Web II - 6 ECTS"]
    S --> A3["Economía de la Empresa y Emprendedores - 6 ECTS"]
    S --> O["Optativa IV - 6 ECTS"]

    O --> O1["Administración de la Producción y Logística"]
    O --> O2["Comunicación Corporativa e Institucional"]
    O --> O3["Creación de Productos Multimedia"]
    O --> O4["Análisis de Estados Financieros"]
    O --> O5["Taller de gestión de proyectos de software II"]
```

**Total: 30 ECTS**

---

## 5. Datos de los nodos asignatura

Cada asignatura tendrá los siguientes atributos:

| Atributo | Descripción |
|---|---|
| ID | Identificador único |
| Nombre | Nombre de la asignatura |
| Créditos | Créditos ECTS |
| Tipo | Obligatoria, básica u optativa |
| Idioma | Idioma de impartición |

Los tipos e idiomas deberán completarse consultando las guías docentes oficiales.

## 6. Consideraciones

Las asignaturas optativas representan las opciones disponibles en cada semestre.

El alumno seleccionará una opción de las disponibles para cada optativa.
