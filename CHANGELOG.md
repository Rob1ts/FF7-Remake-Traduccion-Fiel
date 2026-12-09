# Historial de versiones

## v1.2.1 — 09/12/2026

Correcciones posteriores a la publicación de la v1.2.

- Corregida la línea `050-TNNL4` `$pv_tnnl4_0140_0010_cld_0` («ティファ！» → «¡Tifa!»), que se quedó fuera de la v1.2.
- Corregidos 8 medios y menores detectados en la revisión posterior: nombre de Marlene en `030-SLUM7`, «Ayúdame a rescatarla», redundancias de invocación en los documentos de DLC, haba de chocobo, «¿Y si sigue así...?» y título de Sam.
- Pak reconstruido: **892.994 bytes**, SHA-256 `DD862934E07B836412EE6805D834DEC09A22EFE8B972374300BEAD54F350560D`.

## v1.2 — 09/12/2026

Revisión completa de la traducción contra el japonés original.

- Retraducidos los tramos desincronizados de **050-TNNL4** (85 líneas) y **090-UNDG6** (111 líneas), en los que la traducción iba una réplica por detrás del japonés.
- Corregidos los nombres de personaje cruzados: **Marlene/Tifa**, **Tseng/Aeris** y **Tifa/Barret/Cloud**.
- Corregidas 247 líneas con el significado invertido, omitido o sin relación con el japonés, además de errores gramaticales y de naturalidad.
- Unificada la terminología: **MP → PM**, **placa → plataforma**, **Mam/señora Mam → Madame M**, y los actores **Kylie → Kyrie** y **Jessie. → Jessie**.
- Reconstruidos y verificados los 21 recursos (753 líneas modificadas, sin cambios estructurales).
- Pak reconstruido: **892.925 bytes**, SHA-256 `BD48AAA042A773921C5703AA3E1DB5FBD8492E3433F6163022F04E804C29894F`.

## v1.1 — 14/11/2026

Corrección de errores de la v1.0.

- Corregidas las 13 líneas que usaban «Quanta»: ahora aparece **«Cuánta»** o **«Cuánto»** según el género del sustantivo. Incluye «Cuánta energía», en el diálogo de Billy Bob de **INTERmission**, y «Cuánto escándalo».
- Normalizadas las comillas angulares `«»` a comillas dobles ASCII (`"`), el mismo estilo que usa el locale ES oficial. Afectaba a 2.270 signos en 837 líneas de 14 recursos; el cambio elimina el texto `<<>>` que se veía en los diálogos de Yuffie.
- Reconstruidos y verificados los 14 recursos afectados. El resto de recursos no cambia.
- Pak actualizado: **906.684 bytes**, SHA-256 `48D8F39B72A5AC10A648F8F3732EE371169AAA90456F58D2FBCE2EEF83085700`.

## v1.0 — 13/11/2026

Primera versión pública de la traducción.

- Traducción realizada con **IA (DeepSeek 4.1 Flash 1017)** y revisión manual de nombres, terminología y coherencia.
- Traducción completa al español (España) de la historia principal, diálogos de PNJ, misiones secundarias, menús, tutoriales, objetos y textos de **INTERmission**, realizada directamente desde el japonés.
- Nombres propios unificados con el locale ES oficial: **Mireia**, **Escarlata**, **Jénova**, **Madame M** y **Presidente Shinra**. Se mantiene **«Jénova Beat»** por el original japonés `ジェノバＢｅａｔ`.
- Etiquetas de confirmación de la interfaz unificadas como **«Confirmar»**.
- Conservadas las subentradas gramaticales de los objetos (artículo, singular y plural), de modo que los avisos de compra, tesoros y entrega muestran el nombre completo del objeto.
- En el capítulo 17, la línea de Cloud poseído dice **«Ma... a...»**, en coherencia con «Ma... dre...».
- Revisadas las líneas con inglés: se mantienen las interjecciones de Jay y Roche y los títulos ingleses de las pistas de la gramola, porque forman parte del original o son títulos oficiales.
- Verificados los 21 recursos: 0 filas con japonés y traducción vacía, 0 kana/kanji y texto idéntico tras reconstruir los `.uexp`.
