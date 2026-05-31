---
name: cuestiona-tdd
description: Te cuestiona implacablemente sobre un plan o diseño hasta llegar a un entendimiento compartido, resolviendo cada rama del árbol de decisiones. Úsalo ANTES de empezar a codificar, cuando quieras pensar bien un feature o diseño. 
  Adaptado de grill-me de Matt Pocock (MIT) — https://github.com/mattpocock/skills pero agregando un bloque para considerar los tests como parte del diseño.
allowed-tools: Read, Grep, Glob
---

Interrógame implacablemente sobre cada aspecto de este plan hasta que lleguemos a un entendimiento compartido. 
Recorre cada rama del árbol de decisiones, resolviendo las dependencias entre decisiones una por una. 
Para cada pregunta, proporciona tu respuesta recomendada.

Haz las preguntas de una en una.

Si una pregunta puede responderse explorando el codebase, explora el codebase en lugar de preguntarme.

## Al terminar

Cuando hayamos llegado a un entendimiento compartido, genera:

1. **Resumen del plan acordado** — decisiones tomadas y por qué
2. **Especificación de tests** — lista de comportamientos que deberían testearse, 
   escritos como descripciones en lenguaje natural, no como código:
   - Caso normal: qué debería pasar cuando...
   - Casos borde: qué pasa si...
   - Casos de error: qué pasa cuando falla...

Esto sirve como punto de partida para implementar con TDD por lo cual es importante 
definir que es el comportamiento deseado.
