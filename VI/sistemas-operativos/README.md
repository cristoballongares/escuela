# Sistemas Operativos

## Qué es

Cómo el SO maneja procesos, memoria, archivos y todo lo demás que hace que una computadora funcione sin explotar.

## Temas

1. Intro y núcleo (qué es un SO, tipos, arquitectura)
2. Procesos y scheduling (cómo se intercalan, algoritmos FCFS/SJF/RR)
3. Memoria (paginación, LRU, FIFO, toda esa cosa de virtual memory)
4. I/O (interrupciones, DMA)
5. Sistemas de archivos
6. Seguridad y control de acceso

## Recursos

- [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) — Es el mejor, muy claro
- [MIT 6.1810](https://pdos.csail.mit.edu/6.1810/) — xv6 (SO en C), práctico
- [Berkeley CS162](https://cs162.org/) — Bueno también
- Silberschatz — Libro clásico si necesito referencia

## En examen

Diagramas de Gantt, traducción de direcciones, algoritmos de reemplazo de páginas (FIFO/LRU), sincronización, llamadas al sistema.

## Proyectos

- **Sandbox con limites** — Ejecutar procesos con restricciones de CPU, memoria, I/O. Cgroups + namespaces
- **Implementar schedulers** — FCFS, SJF, Round Robin. Comparar eficiencia
- **Virtual memory** — Paginación con LRU, page replacement, faults
- **Data structure concurrente** — Hash map thread-safe, o lock-free queue

## Carpetas

- `practicas/` — Ejercicios y syscalls
- `examenes-practica/` — Simulacros
- `proyecto/` — Proyectos
