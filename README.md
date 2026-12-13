# Núcleo Técnico — Fundamentos Matemáticos, Algoritmia y Lenguajes

Base de conocimiento técnico, formalización matemática y banco de problemas aplicados del ecosistema **NepoPetro**. Este repositorio centraliza los dosieres de ingeniería diseñados bajo una metodología propia que conecta el rigor teórico con la implementación computacional, sirviendo tanto de referencia técnica interna como de entorno de validación práctica dentro del laboratorio.

---

## Arquitectura Metodológica

Cada dosier no es un apunte teórico aislado, sino una unidad de ingeniería estructurada para validar capacidades reales de resolución y diseño de software:

1. **Formalización y Rigor Conceptual**: definiciones exactas, demostraciones, propiedades estructurales y análisis de casos límite (evitando simplificaciones superficiales).
2. **Progresión por Niveles de Complejidad**: baterías extensas de ejercicios graduados (60+ problemas por módulo) que escalan desde la operatoria base hasta la modelación avanzada y el análisis teórico.
3. **Traducción Algorítmica**: paso explícito desde la formulación matemática hacia el pseudocódigo y la implementación de referencia, contemplando precondiciones, validación de dominio y complejidad.
4. **Validación en Laboratorio (Proyectos Aplicados)**: cada módulo cierra con una matriz de proyectos diseñados para ser ejecutados y defendidos dentro del laboratorio, cruzando la base teórica con dominios reales:
   * *Física, simulación numérica y sistemas dinámicos*
   * *Ciencia de datos, Visual Analytics y biotecnología*
   * *Ingeniería de software, estructuras de datos y optimización*
   * *Modelación computacional y desarrollos experimentales*

---

## Dosieres Publicados

| Código | Módulo | Revisión | Cobertura Técnica y Alcance |
| :--- | :--- | :--- | :--- |
| **`GRA-01`** | **Grafos y árboles** | `2026-12-10` | Teoría de grafos y árboles, recorridos en profundidad y amplitud (DFS/BFS), grafos eulerianos y hamiltonianos, algoritmos de coloreo, árboles balanceados y compresión mediante códigos de Huffman. Incluye **65 ejercicios** en 10 niveles y **12 proyectos** de implementación. |
| **`CON-01`** | **Conjuntos** | `2026-12-09` | Álgebra de conjuntos, leyes fundamentales, cardinalidad finita e inclusión-exclusión, teoría de funciones, cardinalidad infinita, relaciones y órdenes parciales/totales, lógica formal y demostración, fundamentos de Cantor/ZFC, estructuras de conjuntos en código y modelación matemática. Incluye **66 ejercicios** en 9 niveles y **12 proyectos**. |
| **`MAT-03`** | **Matrices** | `2026-12-07` | Espacio vectorial y matricial, álgebra de operaciones, potencias, traza y álgebra booleana sobre matrices (conectividad en grafos), traspuesta, inversión y determinantes. Ampliaciones en métodos numéricos y simbólicos (Gauss, Gauss-Jordan, adjunta, Cramer, matrices por bloques, autovalores/autovectores, descomposiciones LU/QR/SVD, matrices dispersas, Hadamard/Kronecker), tensores y aplicaciones computacionales. |

---

## Hoja de Ruta del Repositorio

El repositorio funciona como un archivo vivo en expansión continua dentro del laboratorio:

* **Matemática Discreta y Álgebra Computacional** *(en curso)*: consolidación de los dosieres base (`GRA-01`, `CON-01`, `MAT-03`) y nuevas entregas de estructuras formales.
* **Lenguajes de Programación y Paradigmas** *(próximas entregas)*: dosieres técnicos dedicados a lenguajes específicos, bajo el mismo estándar de profundidad sintáctica, semántica, manejo de memoria, ejercicios de bajo y alto nivel y proyectos de arquitectura.
* **Implementaciones y Resoluciones de Laboratorio**: integración progresiva de los desarrollos, pruebas y soluciones generadas a partir de los proyectos propuestos en cada dosier.

---

## Estándar de Trabajo en el Laboratorio

* **Criterio de código**: toda implementación derivada de los dosieres exige manejo explícito de invariantes, control de dimensiones o dominios de entrada y trazabilidad directa con la definición formal que resuelve.
* **Propósito evaluativo**: los ejercicios y proyectos contenidos en estos documentos constituyen el estándar interno para medir y demostrar dominio técnico real en el ecosistema.
