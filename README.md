# Palabros Word Corpus

[English](#palabros-word-corpus) · [Español](#corpus-de-palabros)

*The Spanish spelling game · [palabros.org](https://palabros.org/)*  
Data as of 5 December 2026.

These are the words from Palabros, ready to use outside the game. Use them in a Spanish language class, with learners of Spanish as a foreign language, or for independent study.

**[Download the complete corpus (ZIP)](https://github.com/JonCoca/corpus_palabros/raw/refs/heads/main/palabros-corpus.zip)**

| Folder in the ZIP | Contents |
| --- | --- |
| `listas/` | Complete word lists for four game modes. |
| `palabros-de-papel/` | Printable weekly worksheets. |

The [Palabros corpus](https://palabros.org/corpus) is available under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The full text is in [LICENSE](LICENSE).

## Word lists

Each game mode comes in three files containing the same words.

- **PDF with answers.** For reading or printing.
- **PDF without answers.** The file ending in `-sin-soluciones.pdf` is the exercise sheet. It uses the same entries, order and numbering as the answer key, so you can work on one sheet and check your answers against the other.
- **CSV.** The same data in a table you can sort, filter or process in a program.

The other game modes draw on these lists. *¡Vaya racha!* uses the *¡A pelo!* list, and each harder variant uses the list for its own mode.

### Clásico · 571 entries

The game gives you a definition and two words to choose from. Often both words exist but are easily confused in writing, as with *baca* (a roof rack) and *vaca* (a cow). In other entries, one option is a misspelling.

| File | Contents |
| --- | --- |
| `palabros-clasico.pdf` | Answer key for reading or printing. Each entry gives the correct word, its definition, the other option shown in the game and an explanation where available. |
| `palabros-clasico-sin-soluciones.pdf` | Worksheet with the definition and both options. Circle the word that matches the definition. |
| `palabros-clasico.csv` | The columns are `Correcta` (correct word), `La otra opción` (other option), `Definición` (definition), `Explicación` (explanation) and `Dificultad (0 a 5)` (difficulty from 0 to 5). |

### ¡A pelo! · 1,047 pairs

You see two spellings of the same word, without a definition or any context. Only one spelling is correct. The *¡Vaya racha!* mode uses these words too.

| File | Contents |
| --- | --- |
| `palabros-a-pelo.pdf` | Answer key for reading or printing. Each pair includes the correct spelling, the incorrect spelling and the rule or reason. |
| `palabros-a-pelo-sin-soluciones.pdf` | Worksheet with both spellings unmarked. Circle the correct one. |
| `palabros-a-pelo.csv` | The columns are `Correcta` (correct spelling), `Incorrecta` (incorrect spelling), `Explicación` (explanation) and `Dificultad (0 a 5)` (difficulty from 0 to 5). |

### ¡Todo o nada! · 196 pairs

You see two forms and have four possible answers. Choose whether only the first is correct, only the second is correct, both are correct or neither is correct.

| File | Contents |
| --- | --- |
| `palabros-todo-o-nada.pdf` | Answer key for reading or printing. Each pair comes with its answer and, where available, a definition and an explanation. |
| `palabros-todo-o-nada-sin-soluciones.pdf` | Worksheet with a checkbox beside each form. Tick every form that is spelled correctly. |
| `palabros-todo-o-nada.csv` | The columns are `Opción A` (option A), `Opción B` (option B), `Respuesta` (answer), `Definición` (definition), `Explicación` (explanation) and `Dificultad (0 a 5)` (difficulty from 0 to 5). |

### Doblaje latino · 65 items

What do people in different countries call the same thing? Each word is paired with the country assigned to it in the game. All the words are valid, and many are also used in other countries.

| File | Contents |
| --- | --- |
| `palabros-doblaje-latino.pdf` | Answer key for reading or printing. Each item appears with its different names and the country associated with each name. |
| `palabros-doblaje-latino-sin-soluciones.pdf` | Worksheet listing each item, its names and the countries. Write the matching name next to each country. |
| `palabros-doblaje-latino.csv` | One row per name, for a total of 206 rows. The three columns are `Qué es` (what it is), `País` (country) and `Palabra` (word). |

### All the lists in one workbook

**`palabros-todas-las-palabras.xlsx`**

The Excel workbook has one sheet per mode, with the same columns as the CSV files. You can sort the entries, look up a word or filter by difficulty. It is the easiest way to browse the lists.

### Reading the files

- The difficulty scale runs from 0 (easiest) to 5 (hardest), just as it does in the game. *Doblaje latino* has no difficulty ratings.
- In the PDFs with answers, the correct form is marked and shown in **bold**.
- The CSV files use UTF-8 encoding and a semicolon as the delimiter. If Excel opens a file in a single column, as can happen with English-language settings, import it with the delimiter set to semicolon. You can also open the Excel workbook (`palabros-todas-las-palabras.xlsx`) directly.

## Palabros de papel · Printable worksheets

This folder contains the 14 weekly [Palabros de papel](https://palabros.org/papel) worksheets published between 31 August and 3 December 2026, from oldest to newest.

- **Page 1 is the exercise.** Each entry gives a definition and spelling options from *Clásico*. Circle the correct word.
- **Page 2 is the answer key.**
- Some worksheets include a third page of examples to read. It features pairs in which both spellings are valid and items from *Doblaje latino*. The table shows which extras each worksheet includes.

You can also read the worksheets online at [palabros.org/papel](https://palabros.org/papel).

| Weekly worksheet (PDF) | Clásico words | Pairs with two valid spellings | Doblaje latino items |
| --- | --- | --- | --- |
| `01_semana-1-septiembre.pdf` | 25 | — | — |
| `02_semana-2-septiembre.pdf` | 25 | — | 5 |
| `03_semana-3-septiembre.pdf` | 25 | — | 5 |
| `04_semana-4-septiembre.pdf` | 25 | — | 5 |
| `05_semana-5-septiembre.pdf` | 25 | — | 5 |
| `06_semana-1-octubre.pdf` | 25 | 5 | 5 |
| `07_semana-2-octubre.pdf` | 25 | 5 | 5 |
| `08_semana-3-octubre.pdf` | 25 | 5 | 5 |
| `09_semana-4-octubre.pdf` | 25 | 5 | 5 |
| `10_semana-1-noviembre.pdf` | 25 | 5 | 5 |
| `11_semana-2-noviembre.pdf` | 25 | 5 | 5 |
| `12_semana-3-noviembre.pdf` | 25 | 5 | 5 |
| `13_semana-4-noviembre.pdf` | 25 | 5 | 5 |
| `14_semana-5-noviembre.pdf` | 25 | 5 | 5 |

## What is left out

- Sentences from *Al hueco*, which are quotations from other authors.
- Words from the current week’s game while it is still open.

## Corrections and contact

We have checked the lists, but errors and inaccuracies may remain. For an authoritative reference, consult the *Diccionario de la lengua española* or the *Diccionario panhispánico de dudas*. If you spot an error, email [hola@palabros.org](mailto:hola@palabros.org).

Palabros is a project by [Un óbolo para Belisario](https://palabros.org/acerca-de).

Play at [palabros.org](https://palabros.org/).

---

# Corpus de Palabros

*El juego de ortografía en español · [palabros.org](https://palabros.org/)*  
Datos del 5 de diciembre de 2026.

Aquí están las palabras de Palabros para usarlas fuera del juego: en clase de Lengua o de español para extranjeros, o para estudiar por tu cuenta.

**[Descargar el corpus completo (ZIP)](https://github.com/JonCoca/corpus_palabros/raw/refs/heads/main/palabros-corpus.zip)**

| Carpeta dentro del ZIP | Contenido |
| --- | --- |
| `listas/` | Las palabras de cuatro modos del juego, enteras. |
| `palabros-de-papel/` | Las fichas semanales para imprimir. |

El [corpus de Palabros](https://palabros.org/corpus) se distribuye bajo la licencia [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es). El texto completo está en [LICENSE](LICENSE).

## Listas

De cada modo hay tres ficheros con las mismas palabras.

- **PDF con soluciones.** Para leer o imprimir.
- **PDF sin soluciones.** El fichero acabado en `-sin-soluciones.pdf` sirve de ejercicio. Lleva las mismas entradas que el otro, en el mismo orden y con el mismo número. Se contesta en una hoja y se corrige con la otra.
- **CSV.** Los mismos datos en una tabla, para quien quiera ordenarlos, filtrarlos o tratarlos con un programa.

Los demás modos del juego usan estas mismas palabras: ¡Vaya racha! juega con las de ¡A pelo!, y las variantes difíciles, con las de su modo.

### Clásico · 571 entradas

En el juego se enseña una definición y dos palabras, y hay que elegir la que le corresponde. Muchas son parejas de palabras que existen las dos y se confunden al escribir, como «baca» y «vaca»; en las demás, la otra opción es una grafía que no existe.

| Archivo | Contenido |
| --- | --- |
| `palabros-clasico.pdf` | Para leer o imprimir, con las soluciones: cada palabra con su definición, la otra opción que da el juego y, cuando la hay, una explicación. |
| `palabros-clasico-sin-soluciones.pdf` | La hoja de ejercicio: la definición y las dos palabras, sin marcar. Hay que rodear la que corresponde a la definición. |
| `palabros-clasico.csv` | Los mismos datos en una tabla. Columnas: Correcta; La otra opción; Definición; Explicación; Dificultad (0 a 5). |

### ¡A pelo! · 1047 parejas

Dos grafías de una misma palabra, sin definición ni contexto: solo una está bien escrita. Son también las palabras de ¡Vaya racha!, otro modo del juego.

| Archivo | Contenido |
| --- | --- |
| `palabros-a-pelo.pdf` | Para leer o imprimir, con las soluciones: de cada pareja, la forma correcta, la incorrecta y la regla o el motivo. |
| `palabros-a-pelo-sin-soluciones.pdf` | La hoja de ejercicio: las dos formas de cada pareja, sin marcar. Hay que rodear la correcta. |
| `palabros-a-pelo.csv` | Los mismos datos en una tabla. Columnas: Correcta; Incorrecta; Explicación; Dificultad (0 a 5). |

### ¡Todo o nada! · 196 parejas

Dos formas y cuatro respuestas posibles: que esté bien escrita solo la primera, solo la segunda, las dos o ninguna.

| Archivo | Contenido |
| --- | --- |
| `palabros-todo-o-nada.pdf` | Para leer o imprimir, con las soluciones: cada pareja con su respuesta y, cuando las tiene, la definición y la explicación. |
| `palabros-todo-o-nada-sin-soluciones.pdf` | La hoja de ejercicio: las dos formas de cada pareja, cada una con su casilla. Hay que marcar cuáles están bien escritas. |
| `palabros-todo-o-nada.csv` | Los mismos datos en una tabla. Columnas: Opción A; Opción B; Respuesta; Definición; Explicación; Dificultad (0 a 5). |

### Doblaje latino · 65 cosas

Una misma cosa y cómo se llama en distintos países. El país es el que el juego le pone a cada palabra: ninguna es incorrecta, y muchas se usan también en otros países.

| Archivo | Contenido |
| --- | --- |
| `palabros-doblaje-latino.pdf` | Para leer o imprimir, con las soluciones: cada cosa con sus nombres y el país de cada uno. |
| `palabros-doblaje-latino-sin-soluciones.pdf` | La hoja de ejercicio: cada cosa, sus nombres y los países. Hay que escribir junto a cada país el nombre que le toca. |
| `palabros-doblaje-latino.csv` | Los mismos datos en una tabla, con una fila por cada nombre (206 filas). Columnas: Qué es; País; Palabra. |

### Las listas, juntas

**`palabros-todas-las-palabras.xlsx`**

Un libro de Excel con una hoja por modo y las mismas columnas que los CSV, con filtros para ordenar, buscar una palabra o quedarse con una dificultad. Es lo más cómodo para consultar.

### Para leerlas

- La dificultad va de 0 (las más fáciles) a 5 (las más difíciles) y es la que usa el juego. Doblaje latino no tiene dificultad.
- En los PDF con soluciones, la forma correcta va en negrita y con una marca.
- Los CSV están en UTF-8 y separados por punto y coma. Si al abrir uno con Excel sale todo en una sola columna (pasa cuando Excel está configurado en inglés), hay que importarlo eligiendo ese separador, o usar el libro de Excel (`palabros-todas-las-palabras.xlsx`), que no tiene ese problema.

## Palabros de papel

Las fichas semanales de [Palabros de papel](https://palabros.org/papel), para imprimir: las 14 publicadas entre el 31 de agosto y el 3 de diciembre de 2026, de la más antigua a la más reciente. Cada PDF trae las siguientes páginas.

- **Página 1, el ejercicio.** Palabras del modo Clásico con su definición. Hay que rodear la que está bien escrita.
- **Página 2, las soluciones.**
- Cuando la ficha las lleva, una tercera página que no es ejercicio: parejas en las que valen las dos grafías y cosas de Doblaje latino. Lo que lleva cada ficha está en la tabla de abajo.

Las mismas fichas se pueden leer en pantalla en [palabros.org/papel](https://palabros.org/papel).

| Ficha semanal (PDF) | Palabras de Clásico | Parejas con dos grafías válidas | Cosas de Doblaje latino |
| --- | --- | --- | --- |
| `01_semana-1-septiembre.pdf` | 25 | — | — |
| `02_semana-2-septiembre.pdf` | 25 | — | 5 |
| `03_semana-3-septiembre.pdf` | 25 | — | 5 |
| `04_semana-4-septiembre.pdf` | 25 | — | 5 |
| `05_semana-5-septiembre.pdf` | 25 | — | 5 |
| `06_semana-1-octubre.pdf` | 25 | 5 | 5 |
| `07_semana-2-octubre.pdf` | 25 | 5 | 5 |
| `08_semana-3-octubre.pdf` | 25 | 5 | 5 |
| `09_semana-4-octubre.pdf` | 25 | 5 | 5 |
| `10_semana-1-noviembre.pdf` | 25 | 5 | 5 |
| `11_semana-2-noviembre.pdf` | 25 | 5 | 5 |
| `12_semana-3-noviembre.pdf` | 25 | 5 | 5 |
| `13_semana-4-noviembre.pdf` | 25 | 5 | 5 |
| `14_semana-5-noviembre.pdf` | 25 | 5 | 5 |

## Qué no hay

- Las frases del modo «Al hueco»: son citas de otros autores.
- Las palabras del juego de la semana que está abierto ahora.

## Aviso y contacto

Se ha puesto cuidado en que todo esté bien, pero puede haber erratas o imprecisiones. Estas listas no sustituyen al *Diccionario de la lengua española* ni al *Diccionario panhispánico de dudas*. Si encuentras un error, escribe a [hola@palabros.org](mailto:hola@palabros.org).

Palabros es un proyecto de [Un óbolo para Belisario](https://palabros.org/acerca-de).

Se juega en [palabros.org](https://palabros.org/).
