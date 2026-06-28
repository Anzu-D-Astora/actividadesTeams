# Resultado 7 Resumenes de PDFs (NoteBookLM)

## 1. Ingenieria del Conocimiento (IC): Fundamentos y Adquisicion
**Fuente:** `0-Ingenieria-del-conocimiento(complementaria).pdf`

La Ingenieria del Conocimiento es la disciplina que permite construir Sistemas Expertos (SE) mediante la adquisicion, representacion y procesamiento de informacion compleja que, a diferencia de la informatica tradicional, suele ser inconsistente, incompleta o imprecisa.

### Definicion y Tipos de Conocimiento
El conocimiento se entiende como la combinacion de estructuras de datos y procedimientos interpretativos que modelan el mundo real. Se clasifica en:
**Declarativo:** Hechos o atributos de objetos y sus relaciones.
**Procedural:** Reglas utilizadas por expertos para solucionar problemas.
* **Metaconocimiento:** Conocimiento sobre el propio conocimiento y las capacidades de razonamiento del sistema.

### Actores Principales
* **Ingeniero del Conocimiento (ICO):** Especialista que extrae el saber del experto, debe poseer habilidades de comunicacion y conocimientos basicos de psicologia para interpretar manifestaciones del experto.
* **Experto Humano:** Persona de prestigio que pone su experiencia a disposicion del sistema.

### El Proceso de Adquisicion de Conocimiento (AC) en 5 Etapas
1. **Identificacion:** Se delimita el problema, se identifican subproblemas, participantes y recursos.
2. **Entendimiento:** Se determinan los conceptos y relaciones clave para la toma de decisiones.
3. **Formalizacion:** Se organiza el conocimiento en la Base de Conocimiento (BC) segun la metodologia elegida; es la etapa mas dificil por la interaccion humana.
4. **Implementacion:** Programacion del conocimiento y desarrollo de un prototipo del SE.
5. **Pruebas:** Validacion del sistema mediante ejemplos y revision de reglas con el experto.

### Esquemas de Representacion del Conocimiento (KR)
Para ser eficaz, la representacion debe ser sencilla, transparente, independiente y relacional.
* **Logica Simbolica:** Incluye la logica proposicional (booleana) y la de predicados (que usa variables, funciones y cuantificadores).
* **Redes Semanticas:** Grafos de nodos (objeto) y enlaces (relaciones como "ES-UN").
* **Marcos (Frames):** Estructuras de datos que dividen objetos en componentes o "ranuras" (slots). Permiten la herencia de atributos y pueden estar en estados activo, semiactivo o inactivo.
* **Árboles de Decision:** Representan espacios de bisqueda donde los nodos son metas y las ramas son decisiones.

### Tecnicas de Extraccion de Conocimiento
* **Manuales:** Entrevistas (estructuradas, semiestructuradas, no estructuradas), analisis de protocolos (rastrear la "trayectoria de pensamientos"), lluvia de ideas y analisis de casos.
* **Semiautomatizadas:** Herramientas como el Analisis de Rejilla, basado en la teoria de Kelly, utiles cuando el experto no puede estructurar su razonamiento claramente.
* **Automatizadas:** Buscan eliminar la necesidad del ICO. Destaca el algoritmo ID3, que convierte matrices de conocimiento en arboles de decision eficientes.

---

## 2. Sistemas Expertos Basados en Reglas (SEBR)
**Fuente:** `C-sistemasExpertosBasadosEnReglas(referencia).pdf`

Los SEBR son herramientas eficientes para situaciones regidas por reglas deterministas, como transacciones bancarias o control de trafico.

### Componentes de la Base de Conocimiento
* **Hechos:** Informacion dinamica y temporal sobre una situacion particular, almacenada en la memoria de trabajo.
* **Reglas:** Conocimiento estatico y permanente. Constan de una premisa (antecedente) y una conclusion (consecuente).
* **Sustitucion de Reglas:** Para facilitar la programacion, las reglas compuestas (con operadores "O") pueden reemplazarse por conjuntos de reglas simples equivalentes.

### El Motor de Inferencia: Reglas y Mecanismos
Es el encargado de aplicar la logica para extraer conclusiones. Sus pilares son:
* **Modus Ponens:** Razonamiento hacia adelante; si la premisa es cierta, la conclusion se vuelve un hecho.
* **Modus Tollens:** Razonamiento hacia atras; si la conclusion es falsa, la premisa tambien lo es.
* **Mecanismo de Resolucion:** Sustituye reglas por expresiones logicas equivalentes, las combina y simplifica para obtener conclusiones compuestas.
* **Hipotesis del Mundo Cerrado:** Si algo no puede demostrarse como cierto, se asume falso.

### Estrategias de Inferencia
* **Encadenamiento de Reglas (Hacia adelante):** Los hechos conocidos activan reglas que generan nuevos hechos hasta que no se pueden obtener mas conclusiones.
* **Encadenamiento Orientado a Objetivo (Hacia atras):** El usuario selecciona un nodo objetivo y el sistema busca reglas que lo concluyan. Si falta informacion, pregunta al usuario solo por datos relevantes.
* **Compilacion de Reglas:** Escribe los objetivos como ecuaciones logicas en funcion de los datos para una resolucion inmediata.

### Control de Coherencia y Explicacion
* **Coherencia de Reglas:** Un conjunto es coherente si existe al menos una combinacion de valores que no genere contradicciones. El sistema debe eliminar valores no factibles (aquellos que contradicen cualquier combinacion de otros objetos).
* **Coherencia de Hechos:** El sistema debe actualizarse inmediatamente tras cada nuevo hecho para evitar que evidencias contradictorias convivan en la BC.
* **Subsistema de Explicacion:** Proporciona confianza al usuario detallando los hechos iniciales y las reglas especificas que se activaron para llegar a una conclusion.