[Read this page in English](README.en.md)

# Quiz de práctica de Databricks

Una página web que te hace preguntas al azar para practicar análisis de datos con Databricks.

**[Abrir el quiz](https://svn11x.github.io/test_dk_data_analyst/)**

![Una pregunta sobre Databricks con cuatro opciones y botones para pedir otra, comprobar o ver la solución.](docs/images/capture-question.es.svg)

## La idea en un minuto

Estás estudiando Databricks y leer apuntes no te muestra cuánto recuerdas.

Con el quiz te pones a prueba:

1. **🎯 Filtra.** Elige una categoría o deja todas.
2. **❓ Responde.** Marca una de las opciones.
3. **✅ Comprueba.** Mira si acertaste o pide ver la solución.
4. **📚 Aprende.** Lee la explicación y abre las fuentes.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Databricks | Una plataforma en internet para trabajar con muchos datos. |
| JSON | Un archivo de texto que guarda datos ordenados. |
| Categoría | El tema de una pregunta. |
| Fuente | Un enlace donde leer más sobre la respuesta. |

## Inicio rápido

Para practicar basta con [abrir la página](https://svn11x.github.io/test_dk_data_analyst/). No instalas nada.

Para tener tu copia necesitas [Git](https://git-scm.com/downloads), que descarga el proyecto, y [Python](https://www.python.org/downloads/), que aquí sirve la página en tu equipo. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/test_dk_data_analyst
cd test_dk_data_analyst
python -m http.server 8000
```

Después abre `http://localhost:8000` en el navegador. Aparece una pregunta y, abajo, cuántas se cargaron. Abrir `index.html` con doble clic no basta, porque el navegador no deja leer el archivo de preguntas.

## Un paso más: qué pasa por dentro

![La página muestra una pregunta al azar, tú eliges una opción y ves la respuesta con su explicación.](docs/images/how-it-works.es.svg)

La página lee un archivo JSON con las preguntas, elige una al azar y compara tu opción con la respuesta guardada. No hay un servidor propio y tus respuestas no se guardan.

Las preguntas y las explicaciones están en inglés, y los botones en español. Los nombres de las categorías mezclan idiomas. El repositorio no dice de dónde salen las preguntas ni quién las revisó. Confirma las respuestas en la documentación oficial.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver la descripción original | [Referencia](docs/reference.md) |
| Ver o corregir las preguntas | [Archivo de preguntas](assets/data/databricks_exam_QA_english_clean_explicit_sources.json) |
| Leer el código | [index.html](index.html) |

## Contribuir

Puedes abrir un issue, que es un aviso o una pregunta en GitHub, para informar una respuesta errónea.

## Licencia

Todavía no se ha elegido una licencia. Mientras tanto, los derechos son del autor.
