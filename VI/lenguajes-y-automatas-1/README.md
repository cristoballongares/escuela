# Lenguajes y Autómatas I

## Qué trata

Compiladores, autómatas finitos, máquinas de Turing, análisis léxico y sintáctico. Básicamente cómo funcionan internamente los lenguajes de programación.

## Unidades

1. Teoría de lenguajes formales (alfabetos, cadenas, fases de compilación)
2. Expresiones regulares
3. Autómatas finitos (AFD, AFND, conversión, minimización)
4. Análisis léxico (tokens, Flex)
5. Análisis sintáctico (GLC, árboles, First/Follow, tabla LL(1), Bison)
6. Máquinas de Turing

## Recursos que uso

- Sipser — *Introduction to the Theory of Computation* (el clásico) — [MIT OCW](https://ocw.mit.edu/courses/18-404j-theory-of-computation-fall-2020/)
- [Crafting Interpreters](https://craftinginterpreters.com/) — Bueno para entender cómo se hace de verdad
- [Stanford CS143](https://web.stanford.edu/class/cs143/) — Compiladores
- [JFLAP](https://www.jflap.org/) — Tool para visualizar autómatas, muy útil
- Libro del Dragón (Aho et al.) — Capítulos 3-4 si necesito profundizar

## En el examen

Construir AFD/AFND, minimizar, convertir ER→autómata, tablas LL(1), ambigüedad, máquinas de Turing básicas.

## Proyectos

- **Compilador simple** — Lexer + parser LL(1), genera código. Lexing → parsing → codegen
- **Interpretador** — Variables, funciones, bucles. Stack-based o tree-walking
- **SQL parser** — Parsear y convertir a AST. Útil para entender bases de datos
- **Lenguaje con type checker** — Type inference, mensajes de error claros

## Carpetas

- `practicas/` — Ejercicios
- `examenes-practica/` — Simulacros
- `proyecto/` — Proyectos finales
