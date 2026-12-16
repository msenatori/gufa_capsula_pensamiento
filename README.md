# capsulas-pensamiento · Pensamiento crítico en cápsulas

**Critical thinking in capsules: a free course of [Paths To](https://pathsto.org), one idea a day with spaced review, in Spanish and English.** · **Pensamiento crítico en cápsulas: un curso gratuito de [Paths To](https://pathsto.org), una idea por día con repaso espaciado, en español y en inglés.**

Para sumarte, mirá [CONTRIBUTING.md](CONTRIBUTING.md). Cómo validarlo en tu máquina: [abajo](#cómo-contribuir).

Un curso de [Paths To](https://pathsto.org) en cápsulas: una idea por día, que se lee en 2 o 3 minutos, con una o dos preguntas de memoria al final. En el sitio se lee como un mazo de tarjetas, deslizando hacia abajo, y de cada cápsula leída vuelve una pregunta de repaso al día, a los tres días, a la semana y a las tres semanas (si la errás, vuelve al día siguiente).

Es un **piloto**: todo está en borrador hasta que lo revise una persona.

## Qué hay

- `capsulas.json`: el plan del curso. Las unidades en orden, y en cada una sus cápsulas con número y título. Una cápsula con `carpeta` ya está escrita; sin `carpeta`, está planeada y el sitio la muestra como «en preparación».
- `INICIO.md`: la presentación del curso, que el sitio muestra arriba del programa.
- `recursos.json`: la bibliografía. Cada cápsula cita desde acá sus fuentes, por `id`.
- `unidades/<NN>-<unidad>/<NN>-<nombre>/`: una carpeta por cápsula escrita, con
  - `capsula.json`: título, versión, estado, minutos, fuentes, preguntas y preguntas de repaso;
  - `texto.md`: el texto, en Markdown, partido en secciones que el sitio muestra como tarjetas de una pantalla.
- Cada archivo tiene su traducción al inglés al lado (`capsulas.en.json`, `texto.en.md`, …), con la huella del original del que sale.

Cómo se escribe una cápsula, qué controla el validador y qué mira una persona: [COMO-ESCRIBIR-UNA-CAPSULA.md](COMO-ESCRIBIR-UNA-CAPSULA.md).

## El programa

Nueve unidades. Cada una termina con una pieza de integración: un caso chico, inventado, que obliga a usar juntas las ideas de la unidad.

| # | Unidad | Cápsulas | Estado | Bibliografía |
|---|---|---|---|---|
| 1 | Argumentos | 6 + integración | escrita (es, en) | OpenStax, *Introduction to Philosophy*, §5.3; *forall x: Calgary*, parte I |
| 2 | Deducción e inducción | 5 + integración | escrita (es, en) | OpenStax, *Introduction to Philosophy*, §5.4 y §5.5; *forall x: Calgary*, partes II y III; Wikipedia, *Inductive reasoning* |
| 3 | Falacias | 6 + integración | escrita (es, en) | OpenStax, *Introduction to Philosophy*, §5.5; Wikipedia, *Falacia*, *Pendiente resbaladiza*, *Argumento ad verecundiam* y sus versiones en inglés |
| 4 | Sesgos cognitivos | 5 + integración | escrita (es, en) | Solo efectos que se replicaron (el anclaje, el marco y el costo hundido): Klein y otros, «Investigating Variation in Replicability: A "Many Labs" Replication Project» (*Social Psychology*, 2014); para lo que no replicó, el mismo Many Labs y Doyen y otros, «Behavioral Priming: It's All in the Mind, but Whose Mind?» (*PLoS ONE*, 2012); Wikipedia, *Sesgo cognitivo*, *Efecto de anclaje*, *Efecto marco*, *Costo hundido*, *Crisis de replicación* y sus versiones en inglés |
| 5 | Evidencia y fuentes | 7 + integración | planeada | Caulfield, *Web Literacy for Student Fact-Checkers* (2017, abierto) |
| 6 | Probabilidad básica y tasas base | 7 + integración | planeada | Gigerenzer, *Calculated Risks* (2002); OpenStax, *Introductory Statistics* |
| 7 | Correlación y causa | 6 + integración | planeada | Spiegelhalter, *The Art of Statistics* (2019); OpenStax, *Introductory Statistics* |
| 8 | Cómo leer una noticia | 6 + integración | planeada | Caulfield, *Web Literacy for Student Fact-Checkers* |
| 9 | Cómo leer un estudio | 6 + integración | planeada | Evans, Thornton, Chalmers y Glasziou, *Testing Treatments* (2.ª ed., 2011, libre en línea) |

Los títulos de cada cápsula están en `capsulas.json`. La bibliografía de las unidades 5 a 9 es la prevista: entra a `recursos.json`, con su enlace y licencia, cuando se escriba la unidad, y solo si alguien la consulta y confirma que dice lo que la cápsula le atribuye.

El orden va de lo más general a lo más aplicado: primero qué es un buen argumento y cómo falla, después por qué nos cuesta razonar bien, después cómo pesar evidencia y números, y al final cómo leer noticias y estudios con todo eso junto.

## Cómo contribuir

Cualquiera puede corregir una cápsula, escribir una planeada o mejorar una traducción por pull request. Empezá por [CONTRIBUTING.md](CONTRIBUTING.md) y la [lista de primeras tareas](https://github.com/pathsto/.github/blob/main/docs/primeras-tareas.md). Antes de escribir, leé [COMO-ESCRIBIR-UNA-CAPSULA.md](COMO-ESCRIBIR-UNA-CAPSULA.md). Las reglas de idiomas son las de Paths To: [docs/idiomas.md](https://github.com/pathsto/app/blob/main/docs/idiomas.md).

- **No cambies el `id` del curso, de una unidad ni el número de una cápsula publicada**: el avance de cada persona se guarda con ellos.
- Si cambiás el texto o las preguntas de una cápsula, subí su `version`.
- Si cambiás un original, su traducción queda desactualizada hasta que alguien la ponga al día y le anote la huella nueva.

Antes de abrir el pull request, corré el validador de la app:

```sh
git clone https://github.com/pathsto/app      # al lado de este repo
cd app && npm install
npm run validar -- ../capsulas-pensamiento
npm run traducir -- ../capsulas-pensamiento  # qué falta traducir, con la huella a anotar
```

Tiene que terminar en `Contenido válido`. Hace falta Git y Node 22.23.4 o más nuevo.

Para ver el curso en el sitio, cloná también al lado los repos que nombra `caminos.json` de la app (la app busca cada repo en la carpeta vecina con su nombre) y, desde `app`, `npm run dev -w site`; el curso queda en `/capsulas/pensamiento-critico/`.

## Reglas

- Una idea por cápsula, con un ejemplo concreto.
- El material se arma con fuentes que existen y se citan. Lo que no tiene fuente no va: ni datos, ni cifras, ni citas inventadas.
- Los casos de ejemplo son inventados y lo dicen; no usan personas reales.

## Licencia

El contenido es [CC BY-SA 4.0](LICENSE), igual que el del resto de Paths To. Los recursos externos conservan su propia licencia. Al proponer contenido aceptás publicarlo con esta licencia.
