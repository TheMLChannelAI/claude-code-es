# claude-code-es 🤖

Ejemplos y configuraciones para [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) en español, por la comunidad de [Canal de ML](https://github.com/TheMLChannelAI).

> Este repo acompaña la serie de contenido sobre Claude Code en español. El código siempre está en inglés; las explicaciones y comandos, en español.

---

## ¿Qué es Claude Code?

Claude Code es una herramienta de línea de comandos (CLI) que te permite trabajar con Claude directamente desde tu terminal. 
Puedes pedirle que lea tu código, escriba archivos, ejecute comandos, y mucho más — todo desde una conversación en texto.

Además de la terminal, Claude Code puede usarse como una extensión de tu editor favorito como VS Code o productos de Jetbrains.

Con el uso de agentes, Claude Code puede actuar de forma autónoma sobre tu proyecto.

---

## Contenido

| Recurso | Qué encontrarás |
|---|---|
| [`comandos/`](./.claude/commands/) | Comandos slash personalizados en español |
| [`CLAUDE.md.ejemplo`](./CLAUDE.md.ejemplo) | Plantilla de `CLAUDE.md` para tu proyecto |
| [`settings.json.ejemplo`](./.claude/settings.json.ejemplo) | Plantilla de configuración de Claude Code |

> **Destacado:** [`/cuestiona-tdd`](./.claude/commands/cuestiona-tdd.md) — antes de escribir código, 
> es importante asegurarte que Claude y tú estén alineados en los objetivos, incluyendo los tests desde el diseño. 
> Con esto conseguirás planes más detallados y listos para implementar. 
> Adaptado de [grill-me](https://github.com/mattpocock/skills) de Matt Pocock (MIT).

---

## Inicio rápido

### 1. Instalar Claude Code
Actualizado el 30 de Mayo del 2026, recuerda revisar la página oficial de anthropic para actualizaciones.

En MacOS, Linux o WSL:
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

o en Windows PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

o en Windows CMD:

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### 2. Iniciar sesión

```bash
claude
```

La primera vez te pedirá autenticación con tu cuenta de Anthropic.

### 3. Usar en tu proyecto

```bash
cd tu-proyecto
claude
```

---

## Comandos slash incluidos

Los [comandos slash](./.claude/commands/) son atajos personalizados que puedes invocar con `/nombre` dentro de Claude Code.

| Comando | Descripción |
|---|---|
| `/cuestiona` | Te entrevista antes de escribir código — adaptado de [grill-me](https://github.com/mattpocock/skills) de Matt Pocock |
| `/cuestiona-tdd` | Como `/cuestiona` pero incorpora los tests desde el diseño |
| `/revisa` | Revisión crítica del código ya escrito |
| `/explica` | Explica un fragmento de código en español |
| `/prueba` | Sugiere tests para un feature o archivo |

---

## Estructura del repo

```
claude-code-es/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── CLAUDE.md.ejemplo           ← plantilla de CLAUDE.md para tu proyecto
└── .claude/
    ├── settings.json.ejemplo   ← plantilla de configuración de Claude Code
    └── commands/               ← comandos slash en español
        ├── cuestiona.md
        ├── cuestiona-tdd.md
        ├── revisa.md
        ├── explica.md
        └── prueba.md
```

---

## ¿Cómo usar los comandos?

Copia la carpeta `.claude/commands/` a tu proyecto:

```bash
mkdir -p tu-proyecto/.claude/commands
cp .claude/commands/*.md tu-proyecto/.claude/commands/
```

O instálalos globalmente (disponibles en todos tus proyectos):

```bash
mkdir -p ~/.claude/commands
cp .claude/commands/*.md ~/.claude/commands/
```

---

## Contribuir

¿Tienes un comando útil, un hook interesante, o una configuración que te ha funcionado bien? Abre un PR. Las contribuciones en español son bienvenidas.

Ver [CONTRIBUTING.md](./CONTRIBUTING.md) para más detalles.

---

## Recursos

- [Documentación oficial de Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Canal de ML](https://canaldeml.com)
