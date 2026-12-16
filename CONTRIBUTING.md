# Contribuir al curso en cápsulas · Contributing

[English below](#english)

Este repo sigue la [guía general de Paths To](https://github.com/pathsto/.github/blob/main/CONTRIBUTING.md#español): cómo elegir una tarea, trabajar en tu máquina, abrir el pull request y qué reglas sigue el contenido. Acá está lo propio del curso.

## Las guías

- [COMO-ESCRIBIR-UNA-CAPSULA.md](COMO-ESCRIBIR-UNA-CAPSULA.md): los dos archivos de una cápsula, las tarjetas, cómo escribir las preguntas, las integraciones, las fuentes, qué controla el validador y cómo se traduce.
- [Cursos en cápsulas](https://github.com/pathsto/app/blob/main/docs/capsulas.md) e [idiomas](https://github.com/pathsto/app/blob/main/docs/idiomas.md), en el repo de la app.
- El [programa](README.md#el-programa), en el README: qué unidades están escritas, cuáles planeadas y con qué bibliografía.

## Qué se puede hacer

- **Escribir una cápsula planeada.** En `capsulas.json`, las cápsulas sin `carpeta` están planeadas. Avisá en un issue cuál tomás. Antes de escribir, consultá la bibliografía prevista y confirmá que dice lo que vas a afirmar: entra a `recursos.json` solo si es así.
- **Revisar una cápsula.** Todas están en borrador hasta que las revise una persona: que haya una sola idea, que el ejemplo se entienda, que las preguntas hagan pensar y que cada afirmación esté en la fuente que cita.
- **Traducir o verificar una traducción**, con la huella del original.

## Lo propio del curso

- **No cambies el `id` del curso, de una unidad ni el número de una cápsula publicada**: el avance y los repasos de cada persona se guardan con ellos.
- Si cambiás el texto o las preguntas de una cápsula, subí su `version`.
- Nada de datos, cifras, estudios ni citas inventados. Los casos de ejemplo son inventados, lo dicen y no usan personas reales.

## Antes de abrir el pull request

Con la app clonada al lado de este repo:

```sh
cd app && npm ci
npm run validar -- ../capsulas-pensamiento     # tiene que terminar en «Contenido válido»
npm run traducir -- ../capsulas-pensamiento    # qué falta traducir, con la huella a anotar
```

Para ver el curso en el sitio sin clonar los caminos, desde `app`: `CAMINOS=tools/ejemplo BASES=tools/ejemplo-base CAPSULAS=../capsulas-pensamiento npm run dev -w site`, y abrí `http://localhost:4321/capsulas/pensamiento-critico/`.

---

## English

This repository follows the [Paths To contribution guide](https://github.com/pathsto/.github/blob/main/CONTRIBUTING.md#english). The writing guide is in Spanish: [COMO-ESCRIBIR-UNA-CAPSULA.md](COMO-ESCRIBIR-UNA-CAPSULA.md). You can write a planned capsule (those without `carpeta` in `capsulas.json`), review a draft against its sources, or translate or check a translation. Never change a published course, unit or capsule id, and bump `version` when you change a capsule's text or questions.

Before opening a pull request, run `npm run validar -- ../capsulas-pensamiento` from the app (cloned next to this repository): it must end with `Contenido válido`.
