# pr-ready

Una [skill para Claude](https://claude.com/skills) que deja tu cambio de código listo para entregar: mensaje de commit, auto-revisión de código, chequeo de documentación y descripción del pull request, todo en una sola pasada.

> English: see [README.md](README.md)

## Por qué

Los buenos cambios se estancan en revisión cuando nadie entiende qué hacen o por qué. `pr-ready` hace que Claude mire tu diff real y produzca lo que un mantenedor quiere ver, para que las revisiones sean más rápidas.

## Qué hace

Dado un diff (o acceso a tu repo), Claude:

1. Escribe un mensaje de commit siguiendo el estilo de tu repo, o Conventional Commits por defecto.
2. Revisa el diff como un mantenedor escéptico, con hallazgos agrupados en Blocker, Should fix y Nit.
3. Revisa si el README, la documentación, los docstrings o el CHANGELOG necesitan actualización.
4. Redacta una descripción de PR clara: qué, por qué, cómo, pruebas y notas para quien revisa.

Es honesta: no afirma que las pruebas pasan si no se ejecutaron, y pregunta cuando el "por qué" no está claro.

## Instalación

**Claude.ai / app de Claude:** descarga el archivo `.skill` desde [Releases](../../releases), o comprime la carpeta `skills/pr-ready`, y agrégala en Configuración > Capacidades > Skills.

**Claude Code:** copia la carpeta de la skill a tu directorio de skills:

```bash
cp -r skills/pr-ready ~/.claude/skills/
```

## Uso

Pídelo con naturalidad:

- "Escribe el mensaje de commit de mis cambios"
- "Revisa este diff y dime si está listo para mergear"
- "Prepara un PR con lo que acabo de hacer"

Mira [examples/](examples/) para ver resultados de ejemplo.

## Contribuir

Las ideas y correcciones son bienvenidas. Lee [CONTRIBUTING.md](CONTRIBUTING.md). Buenas primeras contribuciones: soporte para otras convenciones de commits, checklists de revisión por lenguaje (Python, Go, Rust, TypeScript) y nuevos ejemplos.

## Licencia

MIT. Ver [LICENSE](LICENSE).
