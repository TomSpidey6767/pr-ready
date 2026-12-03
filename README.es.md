# pr-ready

Una [skill para Claude](https://claude.com/skills) que deja tu cambio de código listo para entregar: veredicto, auto-revisión de código, mensaje de commit, chequeo de documentación y descripción del pull request, todo en una sola pasada.

> English: see [README.md](README.md)

## Por qué

Los buenos cambios se estancan en revisión cuando nadie entiende qué hacen o por qué. `pr-ready` hace que Claude mire tu diff real y produzca lo que un mantenedor quiere ver, para que las revisiones sean más rápidas.

## Qué hace

Dado un diff (o acceso a tu repo), Claude:

1. Abre con un **veredicto** de una línea: Ready, Ready after small fixes o Not ready.
2. Revisa el diff como un mantenedor escéptico. Los hallazgos se agrupan en **Blocker**, **Should fix**, **Design question** y **Nit**, con un máximo de 5 ordenados por importancia. Un Blocker es solo algo que está mal con certeza en el propio diff.
3. Escribe un mensaje de commit siguiendo el estilo de tu repo, o Conventional Commits por defecto.
4. Revisa si el README, la documentación, los docstrings o el CHANGELOG necesitan actualización.
5. Redacta una descripción de PR clara: qué, por qué, cómo, pruebas y notas para quien revisa.

Es honesta: no afirma que las pruebas pasan si no se ejecutaron, no inventa *por qué* se hizo un cambio (deja un marcador y pregunta), y cuando un cambio no debería entregarse, escribe el commit y el PR solo para la versión corregida.

Otros comportamientos:

- Sugiere dividir un cambio que mezcla cosas sin relación.
- Avisa de daños accidentales en un diff, como caracteres escapados o cambios de formato no relacionados.
- Responde en el idioma en que le escribes. Los commits siguen el idioma del `git log` de tu repo cuando lo ve; si no, usa el tuyo y lo avisa.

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

Para sacarle más provecho, pega la salida completa de `git diff` (o `git diff --staged`). Mira [examples/](examples/) para ver resultados de ejemplo.

## Estado

Versión temprana, probada a mano con diffs pequeños y medianos. Lo más útil ahora es que reportes resultados malos o poco útiles: abre un issue con el diff, lo que produjo la skill y lo que esperabas.

## Contribuir

Las ideas y correcciones son bienvenidas. Lee [CONTRIBUTING.md](CONTRIBUTING.md). Buenas primeras contribuciones: soporte para otras convenciones de commits, checklists de revisión por lenguaje (Python, Go, Rust, TypeScript) y nuevos ejemplos.

## Licencia

MIT. Ver [LICENSE](LICENSE).
