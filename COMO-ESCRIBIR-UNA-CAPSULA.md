# Cómo escribir una cápsula

Una cápsula es **una sola idea**, con **un ejemplo concreto**, que se lee en 2 o 3 minutos, y termina con **una o dos preguntas de memoria**. Quien la lee contesta antes de ver la respuesta y enseguida sabe si estaba bien y por qué.

## Los dos archivos

Cada cápsula vive en `unidades/<NN>-<unidad>/<NN>-<nombre>/`. El número es el que tiene en `capsulas.json`, y la cápsula se nombra ahí con esa carpeta:

```json
{ "numero": 4, "titulo": "El falso dilema", "carpeta": "04-falso-dilema" }
```

### capsula.json

```json
{
  "id": "falacias/04",
  "titulo": "El falso dilema",
  "version": "0.1.0",
  "estado": "borrador",
  "minutos": 3,
  "fuentes": [
    { "ref": "filosofia", "para_que": "§5.5, entre las falacias informales." }
  ],
  "preguntas": [
    {
      "id": "detectar",
      "tipo": "opcion",
      "enunciado": "«O aprobás todas las materias este año, o la carrera no es para vos.» ¿Qué tiene de falaz?",
      "opciones": ["Nada: son las dos únicas posibilidades.", "Deja afuera otras opciones.", "Ataca a la persona."],
      "correcta": 1,
      "explicacion": "Entre «todas» y «no es para vos» hay muchas posibilidades."
    },
    {
      "id": "preguntas",
      "tipo": "abierta",
      "enunciado": "Nombrá dos preguntas que sirven para desarmar un falso dilema.",
      "respuesta_modelo": "¿Hay una tercera opción? ¿Pueden ser las dos a la vez?",
      "explicacion": "Un dilema es legítimo cuando las opciones de verdad son las únicas."
    }
  ]
}
```

- `id`: `<unidad>/<NN>`. Con él se guarda el avance: no se cambia.
- `version`: subila cuando cambies el texto o las preguntas.
- `estado`: `borrador`, `revision` o `publicada`. Pasa a `publicada` cuando una persona la revisó.
- `minutos`: lo que tarda en leerse y contestarse; 3 para una cápsula, hasta 6 para una integración.
- `fuentes`: de dónde sale lo que dice, por el `id` de `recursos.json`, y para qué sirve cada una.
- `preguntas`: las mismas que las autoevaluaciones de las clases de GUFA. Una de `opcion` lleva `opciones` y `correcta` (contando desde 0); una `abierta` lleva `respuesta_modelo`, y quien contesta se autoevalúa («la sabía» o «no del todo»). Las dos llevan `explicacion`.

### texto.md

- Sin título: el sitio pone el de `capsula.json`. Las secciones van con `##`.
- Empezá por el ejemplo, no por la definición: una frase, un mensaje o una situación que quien lee reconozca.
- Una idea. Si aparece una segunda, es otra cápsula.
- Terminá con `## Para llevarte`: una o dos frases que se puedan recordar y usar.
- Uno o dos enlaces a Wikipedia en el idioma del archivo, para el concepto central. El sitio muestra su resumen al pasar por encima.
- Las cápsulas en castellano usan voseo, como el resto de GUFA.

## Las preguntas

- **De memoria, no de búsqueda.** Que se contesten sin volver al texto, con lo que quedó.
- **Que hagan pensar, no repetir.** Mejor «¿cuál de estos mensajes es un argumento?» que «¿cómo se llama…?». Un caso nuevo, parecido al del texto pero no igual, comprueba que se entendió la idea.
- **Las opciones equivocadas tienen que ser tentadoras**: errores que alguien cometería de verdad, no relleno.
- **La explicación enseña**: dice por qué la correcta es correcta y por qué la tentadora no.
- Estas preguntas vuelven en el repaso, al día, a los tres días y a la semana, sueltas y sin el texto: tienen que entenderse solas.

## Las integraciones

Cada cinco a siete cápsulas va una pieza de integración (`"tipo": "integracion"` en `capsulas.json`). Es un caso inventado, que lo dice, donde aparecen juntas las ideas de la unidad, con pasos para trabajarlo y hasta cuatro preguntas. Puede ser más larga que una cápsula, sin pasar de unos seis minutos.

## Fuentes y datos

- Todo lo que la cápsula afirma como conocimiento tiene que estar en una fuente de `recursos.json`, que existe y se puede consultar.
- **Nada de datos, cifras, estudios ni citas inventados.** Si un dato no se puede respaldar, se saca. Los ejemplos con números concretos solo van si salen de una fuente citada.
- Los casos de ejemplo son inventados, con nombres comunes, y no hablan de personas reales.
- Una fuente nueva entra a `recursos.json` con su enlace, autor, licencia e idioma. `revisado` queda en `null` hasta que una persona la consulte y confirme que dice lo que la cápsula le atribuye.

## Qué controla el validador

`npm run validar -- ../gufa_capsula_pensamiento`, desde la app, revisa:

- que `capsulas.json`, cada `capsula.json` y `recursos.json` tengan la forma correcta;
- que las unidades y las cápsulas estén numeradas en orden, y que cada carpeta esté nombrada en el plan;
- que el `id` de cada cápsula coincida con su lugar, y su título con el del plan;
- que `texto.md` no pase de 450 palabras (900 en una integración);
- que haya una o dos preguntas (hasta cuatro en una integración), con ids distintos, y que `correcta` exista;
- que cada fuente nombre un recurso que existe;
- que los enlaces a Wikipedia lleven a un artículo que existe, en el idioma del archivo;
- el ritmo: cuántas cápsulas hay entre integraciones;
- las traducciones: que estén al día con su original, por la huella.

Lo que no controla, y mira una persona: que haya una sola idea, que el ejemplo se entienda, que las preguntas hagan pensar y que cada afirmación esté en la fuente que cita.

## Traducir

La traducción va al lado del original (`capsula.en.json`, `texto.en.md`), la escribe una persona y anota de qué versión del original sale. `npm run traducir -- --plantilla <archivo>` da el punto de partida con la huella. Los detalles están en [docs/idiomas.md](https://github.com/msenatori/gufa/blob/main/docs/idiomas.md).
