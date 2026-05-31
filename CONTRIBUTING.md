# Cómo contribuir

¡Gracias por querer contribuir! Este repo es para la comunidad hispanohablante del Canal de ML.

## ¿Qué tipo de contribuciones buscamos?

- Nuevos comandos slash útiles
- Hooks para casos de uso comunes
- Mejoras a la documentación
- Correcciones de errores o mejores prácticas

## Convenciones

- **Las explicaciones y los prompts van en español**
- **El código (variables, funciones, scripts) va en inglés**
- Los nombres de archivo pueden estar en español si son comandos slash (ej. `revisar.md`)
- Cada comando o hook debe tener una descripción clara de cuándo usarlo

## Proceso

1. Abre un issue describiendo lo que quieres añadir
2. Haz fork del repo y crea una rama con nombre descriptivo
3. Añade tu contribución siguiendo la estructura existente
4. Abre un PR con una descripción de qué hace y por qué es útil

## Estructura de un comando slash

```markdown
---
description: Descripción corta. Úsalo cuando [situación concreta].
argument-hint: [argumentos opcionales]
allowed-tools: Read, Bash, etc.
---

[Instrucciones en español para Claude]
```

La descripción en el frontmatter es lo que aparece en el autocompletado de `/` — que sea clara y accionable.
