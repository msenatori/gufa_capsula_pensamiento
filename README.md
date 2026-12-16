# gufa_capsula_pensamiento · Pensamiento crítico en cápsulas

Un curso de GUFA (Guía Universal de Formación Abierta) en cápsulas: una idea por día, que se lee en 2 o 3 minutos, con una o dos preguntas de memoria al final. En el sitio se lee como un mazo de tarjetas, deslizando hacia abajo, y las preguntas de cápsulas anteriores vuelven a aparecer al día, a los tres días y a la semana.

Es un **piloto**: todo está en borrador hasta que lo revise una persona.

## Qué hay

- `capsulas.json`: el plan del curso. Las unidades en orden, y en cada una sus cápsulas con número y título. Una cápsula con `carpeta` ya está escrita; sin `carpeta`, está planeada y el sitio la muestra como «en preparación».
- `INICIO.md`: la presentación del curso, que el sitio muestra arriba del programa.
- `recursos.json`: la bibliografía. Cada cápsula cita desde acá sus fuentes, por `id`.
- `unidades/<NN>-<unidad>/<NN>-<nombre>/`: una carpeta por cápsula escrita, con
  - `capsula.json`: título, versión, estado, minutos, fuentes y preguntas;
  - `texto.md`: el texto, en Markdown.
- Cada archivo tiene su traducción al inglés al lado (`capsulas.en.json`, `texto.en.md`, …), con la huella del original del que sale.

Cómo se escribe una cápsula, qué controla el validador y qué mira una persona: [COMO-ESCRIBIR-UNA-CAPSULA.md](COMO-ESCRIBIR-UNA-CAPSULA.md).

## El programa

Ocho unidades. Cada una termina con una pieza de integración: un caso chico, inventado, que obliga a usar juntas las ideas de la unidad.

| # | Unidad | Cápsulas | Estado | Bibliografía |
|---|---|---|---|---|
| 1 | Argumentos | 7 + integración | escrita (es, en) | OpenStax, *Introduction to Philosophy*, cap. 5 (§5.3, §5.4); *forall x: Calgary*, parte I |
| 2 | Falacias | 7 + integración | escrita (es, en) | OpenStax, *Introduction to Philosophy*, §5.5; Wikipedia, *Falacia* y *List of fallacies* |
| 3 | Sesgos cognitivos | 7 + integración | planeada | Tversky y Kahneman, «Judgment under Uncertainty: Heuristics and Biases» (*Science*, 1974); Kahneman, *Thinking, Fast and Slow* (2011) |
| 4 | Evidencia y fuentes | 7 + integración | planeada | Caulfield, *Web Literacy for Student Fact-Checkers* (2017, abierto) |
| 5 | Probabilidad básica y tasas base | 7 + integración | planeada | Gigerenzer, *Calculated Risks* (2002); OpenStax, *Introductory Statistics* |
| 6 | Correlación y causa | 6 + integración | planeada | Spiegelhalter, *The Art of Statistics* (2019); OpenStax, *Introductory Statistics* |
| 7 | Cómo leer una noticia | 6 + integración | planeada | Caulfield, *Web Literacy for Student Fact-Checkers* |
| 8 | Cómo leer un estudio | 6 + integración | planeada | Evans, Thornton, Chalmers y Glasziou, *Testing Treatments* (2.ª ed., 2011, libre en línea) |

Los títulos de cada cápsula están en `capsulas.json`. La bibliografía de las unidades 3 a 8 es la prevista: entra a `recursos.json`, con su enlace y licencia, cuando se escriba la unidad, y solo si alguien la consulta y confirma que dice lo que la cápsula le atribuye.

El orden va de lo más general a lo más aplicado: primero qué es un buen argumento y cómo falla, después por qué nos cuesta razonar bien, después cómo pesar evidencia y números, y al final cómo leer noticias y estudios con todo eso junto.

## Cómo contribuir

Cualquiera puede corregir una cápsula, escribir una planeada o mejorar una traducción por pull request. Antes de escribir, leé [COMO-ESCRIBIR-UNA-CAPSULA.md](COMO-ESCRIBIR-UNA-CAPSULA.md). Las reglas de idiomas son las de todo GUFA: [docs/idiomas.md](https://github.com/msenatori/gufa/blob/main/docs/idiomas.md).

- **No cambies el `id` del curso, de una unidad ni el número de una cápsula publicada**: el avance de cada persona se guarda con ellos.
- Si cambiás el texto o las preguntas de una cápsula, subí su `version`.
- Si cambiás un original, su traducción queda desactualizada hasta que alguien la ponga al día y le anote la huella nueva.

Antes de abrir el pull request, corré el validador de la app:

```sh
git clone https://github.com/msenatori/gufa      # al lado de este repo
cd gufa && npm install
npm run validar -- ../gufa_capsula_pensamiento
npm run traducir -- ../gufa_capsula_pensamiento  # qué falta traducir, con la huella a anotar
```

Tiene que terminar en `Contenido válido`. Por ahora el repo de la app es privado: si no tenés acceso, abrí el pull request igual y avisalo, y el validador lo corre quien mantiene el curso.

Para ver el curso en el sitio, cloná también al lado los repos que nombra `carreras.json` de la app (la app busca cada repo en la carpeta vecina con su nombre) y, desde `gufa`, `npm run dev -w site`; el curso queda en `/capsulas/pensamiento-critico/`.

## Reglas

- Una idea por cápsula, con un ejemplo concreto.
- El material se arma con fuentes que existen y se citan. Lo que no tiene fuente no va: ni datos, ni cifras, ni citas inventadas.
- Los casos de ejemplo son inventados y lo dicen; no usan personas reales.

## Licencia

El contenido es [CC BY-SA 4.0](LICENSE), igual que el del resto de GUFA. Los recursos externos conservan su propia licencia. Al proponer contenido aceptás publicarlo con esta licencia.
