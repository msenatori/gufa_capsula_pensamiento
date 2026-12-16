# Cómo escribir una cápsula

Una cápsula es **una sola idea**, con **un ejemplo concreto**, que se lee en 2 o 3 minutos, y termina con **una o dos preguntas de memoria**. Quien la lee contesta antes de ver la respuesta y enseguida sabe si estaba bien y por qué. Además, cada cápsula trae **una pregunta de repaso**, distinta de las anteriores, que vuelve días después.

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
      "opciones": [
        "Nada: si no aprobás todo, es señal de que no te interesa.",
        "Deja afuera otras opciones, como aprobar algunas este año.",
        "Ataca a quien estudia en vez de discutir sus razones."
      ],
      "correcta": 1,
      "explicacion": "Entre «todas» y «no es para vos» hay muchas posibilidades."
    },
    {
      "id": "tercera",
      "tipo": "abierta",
      "enunciado": "«O vendemos el auto, o no llegamos a fin de mes.» Escribí una tercera opción.",
      "respuesta_modelo": "Por ejemplo: usarlo menos, o compartir los gastos con alguien.",
      "explicacion": "Basta una opción razonable que no sea ninguna de las dos para que el dilema sea falso."
    }
  ],
  "repaso": [
    {
      "id": "verdadero",
      "tipo": "opcion",
      "enunciado": "¿Cuál de estas frases es un dilema verdadero y no una falacia?",
      "opciones": [
        "«O te gusta todo de esta ciudad, o te tenés que ir a vivir a otra.»",
        "«O aprobás todo en diciembre, o perdés el año entero de estudio.»",
        "«O el número de la rifa es par, o es impar: no hay otra opción.»"
      ],
      "correcta": 2,
      "explicacion": "Un número entero es par o impar. En los otros casos hay opciones intermedias."
    }
  ]
}
```

- `id`: `<unidad>/<NN>`. Con él se guarda el avance: no se cambia.
- `version`: subila cuando cambies el texto o las preguntas.
- `estado`: `borrador`, `revision` o `publicada`. Pasa a `publicada` cuando una persona la revisó.
- `minutos`: lo que tarda en leerse y contestarse; 3 para una cápsula, hasta 6 para una integración.
- `fuentes`: de dónde sale lo que dice, por el `id` de `recursos.json`, y para qué sirve cada una.
- `preguntas`: las mismas que las autoevaluaciones de las clases de Paths To. Una de `opcion` lleva `opciones` y `correcta` (contando desde 0); una `abierta` lleva `respuesta_modelo`, y quien contesta se autoevalúa («la sabía» o «no del todo»). Las dos llevan `explicacion`. Cada pregunta se muestra en su propia tarjeta.
- `repaso`: una o más preguntas, con la misma forma, que solo aparecen en los repasos, días después. Cuando hay varias, se van turnando. Las integraciones no llevan. Los `id` de `preguntas` y `repaso` no se repiten dentro de la cápsula.

### texto.md

- Sin título: el sitio pone el de `capsula.json`.
- **Cada sección es una tarjeta.** El sitio corta el texto en cada `##`: lo que va antes del primero es la primera tarjeta, y cada sección es otra. Cada tarjeta tiene que entrar entera en la pantalla de un teléfono, así que ninguna pasa de 120 palabras; lo cómodo es una primera parte de 50 a 90 palabras y una o dos secciones más. Si la idea no entra en tres tarjetas, probablemente son dos cápsulas.
- Empezá por el ejemplo, no por la definición: una frase, un mensaje o una situación que quien lee reconozca.
- Una idea. Si aparece una segunda, es otra cápsula.
- Terminá con una sección `## Para llevarte {llevarte}`: una o dos frases que se puedan recordar y usar. El sitio la muestra en su propia tarjeta, grande, y no cuenta para el tope de tres tarjetas.
- Resaltá la frase clave, la de la definición, entre `==` y `==`: `es ==un conjunto de afirmaciones donde…==`. Una por cápsula alcanza.
- Si una sección es un ejemplo o una escena, marcala: `## Dos ejemplos {ejemplo}`. Si es un diálogo o un chat, `## El chat del barrio {dialogo}`, con un párrafo `**Nombre:** lo que dice` por mensaje: el sitio los muestra como globos.
- Para mostrar un argumento en forma estándar, o un «si… entonces», usá un diagrama en lugar de una lista. Las premisas (o el «si») van antes de `---`; la conclusión (o el «entonces»), después:

  ````md
  ```argumento
  Muchos estudiantes trabajan de lunes a sábado.
  ---
  La biblioteca debería abrir los domingos.
  ```

  ```condicional
  el lavarropas está desenchufado
  ---
  no arranca
  ```
  ````

  El sitio pone «Por lo tanto», «Si» y «entonces» en el idioma de la página. Las palabras del diagrama cuentan para el tope de la tarjeta.
- La traducción lleva las mismas marcas en las mismas secciones.
- Uno o dos enlaces a Wikipedia en el idioma del archivo, para el concepto central. El sitio muestra su resumen al pasar por encima.
- Las cápsulas en castellano usan voseo, como el resto de Paths To.

## Las preguntas

- **De memoria, no de búsqueda.** Que se contesten sin volver al texto, con lo que quedó.
- **Que hagan pensar, no repetir.** Mejor «¿cuál de estos mensajes es un argumento?» que «¿cómo se llama…?». Un caso nuevo, parecido al del texto pero no igual, comprueba que se entendió la idea.
- **Con un caso nuevo.** No reuses el ejemplo del texto: si el texto habla de una pizzería, la pregunta habla de otra cosa con la misma estructura. Si no, se contesta reconociendo el ejemplo, sin haber entendido la idea.
- **Las abiertas, para aplicar.** Mejor «escribí una tercera opción para este dilema» que «¿qué te llevás de la cápsula?».
- **Las opciones equivocadas tienen que ser tentadoras**: errores que alguien cometería de verdad, no relleno ni chistes.
- **Que la correcta no se note por la forma.** Las opciones van de largo parecido, y cada una con su razón, no solo la correcta. La posición de la correcta varía de una pregunta a otra.
- **La explicación enseña**, y es corta: dice por qué la correcta es correcta y por qué la tentadora no, y entra con la pregunta en una pantalla.
- **La pregunta de repaso es otra.** Vuelve al día, a los tres días, a la semana y a las tres semanas, suelta y sin el texto: tiene que entenderse sola y no ser la misma que ya se contestó.

## Las integraciones

Cada cinco a siete cápsulas va una pieza de integración (`"tipo": "integracion"` en `capsulas.json`). Es un caso inventado, que lo dice, donde aparecen juntas las ideas de la unidad, con pasos para trabajarlo y hasta cuatro preguntas. Puede ser más larga que una cápsula, sin pasar de unos seis minutos. Las preguntas describen lo que falla en el caso en vez de pedir el nombre de cada error, y las opciones no son una lista de nombres.

## Fuentes y datos

- Todo lo que la cápsula afirma como conocimiento tiene que estar en una fuente de `recursos.json`, que existe y se puede consultar.
- **Nada de datos, cifras, estudios ni citas inventados.** Si un dato no se puede respaldar, se saca. Los ejemplos con números concretos solo van si salen de una fuente citada.
- Los casos de ejemplo son inventados, con nombres comunes, y no hablan de personas reales.
- Una fuente nueva entra a `recursos.json` con su enlace, autor, licencia e idioma. `revisado` queda en `null` hasta que una persona la consulte y confirme que dice lo que la cápsula le atribuye.

## Qué controla el validador

`npm run validar -- ../capsulas-pensamiento`, desde la app, revisa:

- que `capsulas.json`, cada `capsula.json` y `recursos.json` tengan la forma correcta;
- que las unidades y las cápsulas estén numeradas en orden, y que cada carpeta esté nombrada en el plan;
- que el `id` de cada cápsula coincida con su lugar, y su título con el del plan;
- que `texto.md` no pase de 450 palabras (900 en una integración), que ninguna tarjeta pase de 120, y avisa si hay más de tres tarjetas de texto;
- que las marcas de tarjeta existan (`{ejemplo}`, `{dialogo}`, `{llevarte}`), que «para llevarte» sea la última, que cada `==` tenga su par y que los diagramas estén bien armados;
- que haya una o dos preguntas (hasta cuatro en una integración), con ids distintos también entre `preguntas` y `repaso`, y que `correcta` exista;
- y avisa si en una pregunta la opción correcta es mucho más larga que las otras, o si en una unidad la correcta cae demasiadas veces en la misma posición;
- que cada fuente nombre un recurso que existe;
- que los enlaces a Wikipedia lleven a un artículo que existe, en el idioma del archivo;
- el ritmo: cuántas cápsulas hay entre integraciones;
- las traducciones: que estén al día con su original, por la huella.

Lo que no controla, y mira una persona: que haya una sola idea, que el ejemplo se entienda, que las preguntas hagan pensar y que cada afirmación esté en la fuente que cita.

## Traducir

La traducción va al lado del original (`capsula.en.json`, `texto.en.md`), la escribe una persona y anota de qué versión del original sale. `npm run traducir -- --plantilla <archivo>` da el punto de partida con la huella. Los detalles están en [docs/idiomas.md](https://github.com/pathsto/app/blob/main/docs/idiomas.md).
