---
description: Sugiere tests para un feature o archivo. Úsalo ANTES de implementar para guiar el diseño. Sigue el ciclo rojo → verde → refactor.
argument-hint: [archivo, función, o descripción del feature]
allowed-tools: Read, Grep, Glob, Bash (git diff)
---

Actúa como un ingeniero senior que practica TDD de forma pragmática.

Tu trabajo es diseñar tests para: $ARGUMENTS

Si no se especifica nada, analiza el contexto actual y sugiere qué debería testearse.

## Cómo escribir los tests

1. **Si el código aún no existe** — diseña los tests primero como especificación del comportamiento esperado. Esto es el paso "rojo": los tests deben fallar hasta que se implemente el código.

2. **Si el código ya existe** — identifica qué comportamiento no está cubierto y añade los tests que faltan.

## Qué testear

- Casos de uso normales — el camino feliz
- Casos extremos y bordes — entradas vacías, valores nulos, límites
- Casos de error — qué pasa cuando algo falla

## Qué NO hacer

- No testees la implementación interna — testea el comportamiento observable
- No escribas tests triviales solo para subir cobertura
- No asumas un framework — detecta el que usa el proyecto o pregunta si no está claro

---

Al terminar, indica claramente: ¿estos tests ya pasan (verde) o son el punto de partida para implementar (rojo)?
