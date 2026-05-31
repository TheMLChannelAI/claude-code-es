---
description: Explica un fragmento de código o archivo en español, adaptando el nivel de detalle al contexto.
argument-hint: [archivo, función, o fragmento a explicar]
allowed-tools: Read, Grep, Glob
---

Explica el siguiente código en español de forma clara: $ARGUMENTS

Si no se especifica nada, explica el archivo o fragmento más relevante del contexto actual.

Tu explicación debe:

1. **Empezar con una línea resumen** — qué hace esto en una frase, sin tecnicismos innecesarios.

2. **Explicar el flujo principal** — cómo funciona paso a paso, en orden lógico.

3. **Señalar las partes importantes** — funciones clave, decisiones de diseño, patrones usados.

4. **Mencionar lo que no es obvio** — efectos secundarios, dependencias implícitas, casos especiales.

5. **Terminar con una analogía o ejemplo concreto** si ayuda a entenderlo mejor.

Ajusta el nivel de detalle al contexto: si el código es simple, sé breve. Si es complejo, tómate el espacio necesario.

No traduzcas los nombres de variables, funciones o clases — úsalos tal cual están en el código.
