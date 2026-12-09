# Revisión de la traducción al español (España) de FINAL FANTASY VII REMAKE

**Fecha:** 9 de diciembre de 2026
**Alcance:** los 21 recursos de texto del mod (35.574 entradas principales), comparados con el japonés original y con el español oficial extraídos de `pakchunk0_s24-WindowsNoEditor.pak`.
**Resultado:** 336 hallazgos únicos: **13 críticos, 37 medios y 283 menores**.

---

## Resumen

La traducción es legible y respeta la estructura del original: no faltan entradas, no queda texto japonés sin traducir, las subentradas gramaticales de los objetos están completas y las etiquetas funcionales se conservan. Pero la calidad no es uniforme: hay dos desincronizaciones masivas que afectan a cientos de líneas, varios casos de personaje cambiado y líneas que no guardan relación con el japonés. No la publicaría como traducción «fiel» sin corregir al menos los críticos y los medios.

## Cobertura y método

1. Extraje del pak del juego los 21 recursos `.uexp` del locale **JP** y del **ES oficial**, los descomprimí con Oodle y los convertí a JSON con FF7R_text_mod_tools. El repositorio solo incluye `herramientas/csv_to_json.py`; el extractor que menciona el README no está en el repo ni en su historial.
2. Crucé cada CSV del mod con el japonés y el español oficial por `id`.
3. Comprobaciones estructurales: IDs presentes, duplicados, filas principales, subentradas, etiquetas, números, kana/kanji, líneas vacías y longitud de línea.
4. Revisión semántica bloque a bloque (unos 1.100-1.500 ids por bloque), comparando **japonés → mod**, con el oficial solo como referencia.
5. Verificación manual de todos los críticos y de una muestra de los medios contra los datos originales.

Cobertura: todos los recursos con texto (000, 010-140, 210, 220, 950, 951, 953 y Resident). `991-LVTST` se excluyó por ser un mapa de pruebas con cadenas técnicas.

## Problemas críticos

### 1. Desincronización masiva en `050-TNNL4`

Desde `$ev_tnnl4_0010_0060_blt_0` hasta `$ev_tnnl4_0230_0100_tif_0` (filas 98-275) la traducción va una o más réplicas por detrás del japonés. Por ejemplo, `$ev_tnnl4_0010_0070_blt_0` («desde la estación, por los callejones del centro») muestra «El objetivo es el reactor de mako n.º 5.», que es la línea anterior. Afecta a unas 178 entradas.

### 2. Desincronización en cadena en `090-UNDG6`

Hay cinco tramos desplazados, en los que cada id lleva el texto del anterior:

- `$ev_undg6_8140_0020_rez_0` → `$pv_und6a_2500_0010_sys_0`
- `$pv_undg6_0090_0030_cld_0` → `$pv_undg6_0158_0010_cld_0`
- `$pv_undg6_0630_0040_art_0` → `$pv_undg6_0632_0090_tif_0`
- `$pv_undg6_0638_0180_cld_0` → `$pv_undg6_0702_0010_art_0`
- `$pv_undg6_0730_0030_tif_0` → `$tk_undg6_0060_0020_tif_0`

Ejemplo: `$pv_undg6_0630_0100_tif_0` («Aeris, ¿me acompañas? Cloud, vigila que no salgan otros errores») muestra «Vale, lo hago yo.».

### 3. Personajes cambiados

- `030-SLUM7` `$ev_slum7_0080_0055_tif_0`: japonés「マリン」→ **«Tifa.»**
- `030-SLUM7` `$ev_slum7_4450_0030_art_0`: japonés「ツォン」→ **«Aeris...»**
- `140-SBIL0` `$tk_sbil0_4355_0020_cld_0`: japonés「ティファたちに報告しておこう」→ **«Vamos a avisar a Cloud y los demás.»** (habla Cloud)
- `210-PSLM7` `$ev_pslm7_0550_0230_blt_0`: japonés「ティファ」→ **«Barret.»**

### 4. Líneas sin relación con el japonés

- `070-MAKO5` `$ba_mako5_5010_4130_0010_blt_0`:「しぶといやつだな」→ **«Quinientos años luz.»**
- `210-PSLM7` `$ev_pslm7_0010_0070_yfi_0` y `$ev_pslm7_0250_0040_yfi_0`: el japonés dice que van a arrebatar la materia suprema a Shinra; la traducción habla de «los planes» de Shinra y cambia el sentido.

### Tabla de hallazgos críticos

#### 030-SLUM7 (1)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ev_slum7_0080_0055_tif_0` | nombre/desalineación | Tifa. | Marlene. | El japonés dice 「マリン」; la traducción lo cambia por el nombre de otro personaje. |

#### 050-TNNL4 (4)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ev_tnnl4_0010_0060_blt_0` | DESALINEACIÓN | "La llegada a la estación del sector 4 se producirá con retraso." | "El objetivo es el reactor de mako n.º 5." | Del id 98 al 152 el mod va una o más líneas por detrás del jp: aquí una frase de Barret muestra el aviso de la estación; en el 144 el aviso de la tannoy aparece bajo una frase de Tifa y en el 145 el "まかせろ" de Cloud lleva el "¡Cloud, encárga… |
| `$ev_tnnl4_0090_0008_tif_0` | DESALINEACIÓN | "Déjamelo a mí." | "¡Vamos, huid rápido!" | Del 153 al 202 el mod sigue desplazado: el "ほら 早く逃げて！" de Tifa lleva el "まかせろ" de Cloud; el 176 (Cloud, "駅は包囲されているはずだ / 飛び降りよう") muestra "No hay más remedio." y el 193 (Cloud, "ティファ！") muestra el grito de Barret "¡Allá voy, allá voy, allá v… |
| `$ev_tnnl4_0110_0010_cld_0` | DESALINEACIÓN | "¡Tifa!" | "No puedo." | Del 203 al 275 continúa el desfase: el 203 ("ダメか") repite el "¡Tifa!" del 193; el 217 repite literalmente "No tienen fin." en lugar de traducir "掃討フェイズに移行します"; el 249 (Hojo) muestra "¡Estoy bien!" y el "あっちだね" del 275 queda sin traducir. |
| `$pv_tnnl4_0140_0010_cld_0` | DESALINEACIÓN | "Entonces, primero... ¡Allá voy, allá voy, allá voooy!" | "¡Tifa!" | El mod de esta línea es idéntico al del id $ev_tnnl4_0090_0300_cld_0 (línea 193) y no traduce "ティファ！"; parece un duplicado por desplazamiento. |

#### 070-MAKO5 (1)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ba_mako5_5010_4130_0010_blt_0` | significado | Quinientos años luz. | ¡Es duro de pelar! | El original しぶといやつだな habla de la resistencia del enemigo; la traducción no guarda relación y es un sinsentido. |

#### 090-UNDG6 (5)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ev_undg6_8140_0020_rez_0` | DESALINEACIÓN | ¿Leslie? | ¿Y Corneo? | A partir de aquí la columna mod va una réplica por detrás: 8140_0030 lleva «¿Y Corneo?» (コルネオは？), 8140_0040 «Perdona, se ha escapado.» (すまねえ　逃がしちまった), 8140_0050 «Ya.» (そうか); el desfase llega hasta pv_und6a_2500_0010, donde se repite «Os dir… |
| `$pv_undg6_0090_0030_cld_0` | DESALINEACIÓN | ¿Quieres volver a la superficie? | ¿Qué pasa? | Aquí aparece la traducción de 地上に戻りますか (pv_und6a_2500_0010) y desde ahí cada id lleva la réplica anterior: 0090_0040 «¿Qué pasa?» (どうした), 0090_0050 «Si seguimos el canal...» (水路を辿って...), 0090_0060 las cloacas (六番街と七番街の下水...); el texto de 00… |
| `$pv_undg6_0630_0040_art_0` | DESALINEACIÓN | Desagüe... Es esto. | ¿Ha fallado? | 0630_0040 lleva la traducción de 0620_0050 (排水……これだな), 0630_0050 la de 0630_0040 (失敗？), 0630_0070 la de 0630_0060 (赤いランプは...); 0632_0090 acaba con el texto de 0630_0130 (すぐ　戻るから). |
| `$pv_undg6_0638_0180_cld_0` | DESALINEACIÓN | Desde luego, no es como el del bar. Este es más profesional. | Ha salido bien. | 0638_0180 lleva la traducción de 0632_0090 (店のとはやっぱり違うな...), 0638_0190 la de 0638_0180 (うまくいったな), 0638_0200 la de 0638_0190 (がんばったよね); el desfase sigue hasta 0702_0010. |
| `$pv_undg6_0730_0030_tif_0` | DESALINEACIÓN | ¿Una llave? | ¡Lo he conseguido! | Texto que no corresponde a やった！; 0730_0040 lleva la traducción de 0702_0010 y 0730_0050 (さあ　戻ろう...) aparece en 2029_0010; el desfase continúa por 2030, 2098, 2100, 2120, 2150, 2180, 2210, 2300 y tk_undg6_0005-0010 hasta tk_undg6_0060_0020. |

#### 210-PSLM7 (2)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ev_pslm7_0010_0070_yfi_0` | Significado | Los planes de la codiciosa y tiránica / Compañía Shinra carecen de toda mesura. | Arrebataré la materia suprema / a la malvada y tiránica Compañía Shinra. | El japonés dice 究極マテリア奪取 (arrebatar la materia definitiva a Shinra); la traducción habla de «los planes» de Shinra, significado equivocado. |
| `$ev_pslm7_0250_0040_yfi_0` | Significado | Los planes de la codiciosa y tiránica / Compañía Shinra carecen de toda mesura. | Arrebataré la materia suprema / a la malvada y tiránica Compañía Shinra. | Misma errata que en 86: el original expresa el propósito de arrebatar la materia definitiva. |


## Errores medios

37 hallazgos únicos. Los más relevantes por naturaleza:

- **Sentido invertido:** `080-SLU5B` `$ev_slu5b_3290_0100_soc_0` (「完膚なきまでに» → «Hasta no dejarle ni un rasguño»), `030-SLUM7` `$tk_slum7_6850_0010_da36_0` (「なんか報告できました» → «no tengo nada que reportar»), `140-SBIL0` `$ev_sbil0_7660_0090_blt_0` («Papá, me voy» en vez de «Tu papá se va, cielo»).
- **Referente cambiado:** `080-SLU5B` `$ev_slu5b_3710_0400_art_0` («Empiezo a entenderte» por «empiezas a entenderme»), `030-SLUM7` `$ev_slum7_4180_0140_tif_0` (Tifa pide guiar a Aeris, no a sí misma).
- **Términos y nombres:** `080-SLU5B` `$tk_slu5b_50_0150_0060_blt_0` (「古代種» → «anciana» en vez de «Ancient»), `210-PSLM7` `$ev_pslm7_0710_0030_nay_0` («Han llegado antes» por «Daos prisa»).
- **Textos de menú:** `Resident` `$menu_options_0002_0032` y `$menu_options_0003_0018` (「無効» → «Inmunidad»; el oficial lo rotula como ajuste activado/desactivado).

### Tabla de hallazgos medios

#### 030-SLUM7 (12)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ba_slu7_5010_3020_0010_ren_0` | gramática | No pienses que puedes desafiarte / a los TURKS y salir indemne. | No pienses que puedes meterte con los TURKS / y salir indemne. | «desafiarte a los TURKS» usa mal el reflexivo; 喧嘩売る es «meterse con». |
| `$ba_slum7_0010_5650_0010_cld_0` | sentido | No me subestimes. Con cuidado. | No lo subestimes. Ve con cuidado. | みくびるな se refiere al enemigo, no a Cloud. |
| `$ev_slum7_1300_0060_blt_0` | sentido | Marlene, espérame delante de la tienda / con Jessie. | Marlene, espera a Jessie delante de la tienda. | ジェシーを待っててくれ: debe esperar a Jessie; la mod añade «me». |
| `$ev_slum7_4180_0140_tif_0` | sentido | Te pido que me guíes hasta la tienda. | Acompáñala hasta la tienda, por favor. | Tifa pide a Wedge que guíe a Aeris, no a ella misma. |
| `$ev_slum7_4450_0030_art_0` | SIGNIFICADO/NOMBRE | Aeris... | Tseng... | El original dice ツォン (Tseng); el mod atribuye la frase a otro personaje. |
| `$pv_slum7_5116_0010_is7_0` | SENTIDO | La milicia también / ha rechazado a varios. | La milicia también / ha salido malparada. | 返り討ち: los atacantes fueron derrotados, no rechazados por la milicia. |
| `$tk_slum7_5470_0020_cc16_0` | SENTIDO | Tengo un trabajo. | Esa es mi oficina. | 職場があんだけど señala el lugar de trabajo (ardiendo), no que tenga empleo. |
| `$tk_slum7_6850_0010_da36_0` | negación | Sin novedad, informando. / Ah, no tengo nada que reportar. | Sin novedad, informando. / Ah, he podido reportar algo. | なんか報告できました afirma que sí pudo informar. |
| `$tk_slum7_7292_0020_dbk1_0` | significado | Un conocido me ha alabado. | Un conocido te ha alabado. | El original alaba al jugador, no al hablante. |
| `$tk_slum7_7321_0010_dcd1_0` | significado | El dueño de la tienda. Con esto te recuperarás. | El dueño de la tienda se animará con esto. | Revisar: 元気になる parece referirse al dueño, no al oyente. |
| `$tk_slum7_8082_0030_snk_0` | significado | Eso que quede entre mi mujer y nosotros. | Eso no se lo cuentes a mi mujer. | 妻には内緒 significa ocultárselo a la esposa; la mod la incluye en el secreto. |
| `$tk_slum7_8232_0010_mbn_0` | significado | Hoy es el día de las elecciones. | Hoy toca quedarse a la espera. | Revisar: タイキ parece 待機 (espera); no aparece nada de elecciones. |

#### 060-PLAT4 (1)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$tk_plat4_0670_0030_blt_0` | gramática/naturalidad | Menos mal que es grande como una tonta. | Menos mal que es enorme. | La comparación «grande como una tonta» no tiene sentido; el original dice que es ridículamente grande y que eso ayuda. |

#### 070-MAKO5 (1)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$pv_mako5_0352_5230_cld_0` | significado | Así menos. | Así es aún más confuso. | 余計わからない significa «así lo entiendo menos»; «Así menos» es ininteligible. |

#### 080-SLU5B (8)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ev_slu5b_3290_0100_soc_0` | SIGNIFICADO | Hasta no dejarle ni un rasguño. | Hasta no dejarle ni un trozo de piel intacta. | 完膚なきまでに = «hasta no dejarle piel sana»; el mod dice lo contrario (dejarle sin ningún rasguño). |
| `$ev_slu5b_3710_0400_art_0` | significado | Ah, Cloud. / Empiezo a entenderte. | Ah, Cloud. / Vas empezando a entenderme. | El japonés (わたしのこと わかってきた) dice que Cloud empieza a entenderla a ella, no que ella entienda a Cloud. |
| `$pv_slu5b_3660_0010_6m18_0` | significado | ¡Hic...! | ¡Qué gustito...! | きくぅ～ es un gemido de placer ("me funciona"), no un hipo. |
| `$tk_slu5a_80_1230_0040_tif_0` | SIGNIFICADO | Una amiga tuya está preocupada porque le has quitado todos sus bienes. | Nuestro amigo está preocupado porque le has quitado todo lo que tenía. | El amigo es de Tifa y compañía, no de Kyrie; además 全財産 es «todo su dinero/bienes». |
| `$tk_slu5b_11_1225_0010_mbn_0` | SIGNIFICADO | Cuando las recoja, te llevaré a Aeris. | Cuando las recoja, también le llevaré a Aeris. | エアリスにも届ける = llevará verduras a Aeris, no al interlocutor ante ella. |
| `$tk_slu5b_41_5730_0010_6qd1_0` | significado | ¡Adelante! | ¡Está ocupado! | «入ってま～す» indica que hay alguien dentro; «¡Adelante!» invita a entrar. |
| `$tk_slu5b_45_1612_0020_mbn_0` | significado | ¿Por qué no pruebas a ser tú el que mira? | ¿Por qué no pruebas a ser tú el que está en el escenario? | «見られる側» es el que es mirado, no el que mira. |
| `$tk_slu5b_50_0150_0060_blt_0` | TÉRMINO/LORE | Vaya, como era de esperar de una anciana. | Vaya, como era de esperar de una Ancient. | 古代種 es el término "Ancient" (Cetra), no "anciana". |

#### 090-UNDG6 (2)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$tk_undg6_0060_0020_tif_0` | OMISIÓN | Qué peste. | Bueno, no se puede decir que las cloacas de la barriada sean limpias... | Es la traducción de 0060_0010 (におい　すごいね); esta línea (きれいとは言えないスラムの / その下水だからね) queda sin traducir. |
| `$tk_undg6_0095_0010_tif_0` | DESALINEACIÓN | ¿Una llave? | ¡Bien! | No corresponde a やった！; parece un resto del desfase anterior (カギ？ de pv_undg6_0252_0010, que a su vez muestra «Es esta.»). |

#### 140-SBIL0 (2)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ev_sbil0_7660_0090_blt_0` | SIGNIFICADO | Papá, me voy. | Tu papá se va, cielo. | 「父ちゃん 行ってくるぜ」: Barret se llama «papá» ante Marlene; «Papá, me voy» parece dirigido a su propio padre. |
| `$tk_sbil0_4355_0020_cld_0` | NOMBRE | Vamos a avisar a Cloud y los demás. | Vamos a avisar a Tifa y los demás. | El original dice ティファたち; además Cloud es quien habla. |

#### 210-PSLM7 (3)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$ev_pslm7_0200_0040_scr_0` | Significado | cabe la posibilidad de que se trate / de la misma bomba que en el reactor mako número 1. | no cabe duda de que se trata / de la misma bomba que en el reactor mako número 1. | 間違いないでしょう afirma certeza, no posibilidad. |
| `$ev_pslm7_0550_0230_blt_0` | Nombre | Barret. | Tifa. | El original dice ティファ; se ha cambiado el nombre. |
| `$ev_pslm7_0710_0030_nay_0` | Significado | "Cambio de planes. Esperad bajo el pilar. / Han llegado antes. Gigie". | "Cambio de planes. Esperad bajo el pilar. / Daos prisa. Gigie". | 急がれたし indica prisa; «Han llegado antes» no corresponde. |

#### Resident (8)

| ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|
| `$bt_MPraecoG_NShot01` | Significado | Búsqueda abisal | Cuásar abisal | アビスクエーサー = abismo + cuásar (quasar); «búsqueda» confunde クエーサー con el verbo buscar. |
| `$en_StunRay_Standard` | Nombre | Stanley | Cañón aturdidor (o Rayo aturdidor) | スタンレイ es «stun ray», no el nombre propio Stanley. |
| `$menu_BattleReport_SummonBattle_05` | TÉRMINO INCONSISTENTE | Ramuh | Lamú | El mismo ser aparece como «Lamú» en 687, 692 y 1139. |
| `$menu_EquipmentSkill_help_0070_0001` | TERMINOLOGÍA | Aumenta los PA obtenidos al derrotar enemigos. | Aumenta los PH obtenidos al derrotar enemigos. | El original es ＡＰ (experiencia de materias), que el bloque traduce como PH (706, 880, 1245); PA son los puntos de arma (605). |
| `$menu_Loading_Tips_Ability_Text` | SIGNIFICADO | Hay técnicas que infligen un gran daño al enemigo, como "Chakra", que recupera los HP propios | Hay técnicas que infligen un gran daño al enemigo, otras como "Chakra" que recupera tus HP y "Analizar" que revela las capacidades del enemi… | El japonés presenta Chakra como ejemplo de habilidad curativa, no de daño. |
| `$menu_Manual_Base_Controller_Text_01_plus` | SIGNIFICADO | <button=RS,pad> Mover cámara | <button=RS,pad> Seleccionar objetivo | En combate, RS selecciona el objetivo de fijación (así se traduce en 689), no la cámara. |
| `$menu_options_0002_0032` | SIGNIFICADO | Inmunidad | Desactivado | 無効 significa «desactivado»; «Inmunidad» pertenece a otro contexto (resistencia a estados) y describe mal la función del ajuste. |
| `$menu_options_0003_0018` | SIGNIFICADO | Inmunidad | Desactivado | Igual que 0032: 無効 es «desactivado», no «inmunidad». |


## Cohesión y terminología

Estos problemas no impiden entender el texto, pero rompen la unidad del mod:

| Concepto | Usos en el mod | Referencia oficial | Comentario |
|---|---|---|---|
| プレート (la plataforma sobre la barriada) | `placa` 225, `plataforma` 31, `plate` 1 | `plataforma` 293 | Hay que unificar. `$ev_town8_0760_0080_jec_1` deja literalmente «llamada "plate"». |
| MP | `MP` 17, `PM` 56 | `PM` 67 | Mezcla dentro de la misma interfaz. |
| ATB | `ATB` 202 | `BTC` 191 | Decisión de glosario: el README dice seguir la terminología oficial del menú. |
| HP | `HP` 174 | `VIT` 6 / vitalidad | Igual: decidir y aplicar en todo el juego. |
| Barriada | `Suburbio` 332 | `barriada` 441 | El mod es coherente consigo mismo, pero se aparta del término oficial que dice usar como referencia. |
| Kyrie | `Kyrie` 24, `Kylie` 1 | `Kyrie` 27 | `$ev_slu5b_4600_0060_kre_1` (actor) usa «Kylie». |
| Madame M | `Madame M` | `Madame M` | Aparece también «señora Mam». |
| Actores | — | — | `$ev_town8_0130_0010_jec_0` tiene el actor «Jessie.» con punto final. |

También quedan cadenas en inglés en contextos que no son títulos ni latiguillos: «BUY NOW» (`$menu_TrialVersion_BuyNow`), «SHINRA CRUSH BOX» (`$level_psbl0_clashbox_openhard_1l`), «SOLDIER MODE UNLOCKED!» (`$level_psbl0_clashbox_openhard_3l`), «Action Tactical Battle» (`$menu_Tutorial_Btl_0020_01`), «CONDOR FORT» y «RANK UP!» (`$level_PSLM7_CondorRankup_lineA/B`).

## Hallazgos menores

- **Total:** 286 hallazgos menores.

- Por recurso: `Resident` 69, `030-SLUM7` 62, `080-SLU5B` 60, `210-PSLM7` 21, `140-SBIL0` 16, `020-TOWN8` 12, `050-TNNL4` 12, `040-TOWN7` 10, `010-MAKO1` 6, `220-PSBL0` 6, `090-UNDG6` 4, `130-PLAT7` 3, `100-GRAV7` 2, `120-UNDG7` 2, `070-MAKO5` 1.
- Por tipo: signific 86, natural 43, gramát 41, término 24, sentido 16, termino 13, registro 9, adici 7, nombre 7, concordancia 5, matiz 4, omisi 3.

Los 25 con mayor impacto potencial:

| Recurso | ID | Tipo | Texto actual | Propuesta | Motivo |
|---|---|---|---|---|---|
| 010-MAKO1 | `$ba_mako1_0090_0070_0010_cld_0` | gramática | No te acerques demasiado y explotes. | No te acerques demasiado, no vayas a explotar. | La negación con «y explotes» queda ambigua; parece que solo niega el primer verbo. |
| 010-MAKO1 | `$ba_mako1_5010_3060_0010_cld_0` | naturalidad | Está preparando el disparo. No falles al escapar. | Está preparando el disparo. No te quedes sin escapar. | «逃げ損なうな» es no fallar en el intento de huir; «no falles al escapar» suena forzado. |
| 010-MAKO1 | `$ba_mako1_5010_4010_0030_blt_0` | naturalidad | ¡Eso es! ¡Me estoy encendiendo! | ¡Eso es! ¡Me estoy viniendo arriba! | «Me estoy encendiendo» suena a encender un aparato o a excitación física; no expresa «燃えてきた». |
| 010-MAKO1 | `$ev_mako1_0250_0090_cld_1` | significado | Me encantaría oírte gritar. | Me daría escalofríos oírte gritar. | El japonés «ゾッとする» expresa escalofrío, no gusto; revisar el matiz. |
| 010-MAKO1 | `$ev_mako1_0340_0050_cld_0` | significado | No me lo repitas. / Solo me han contratado. | No me hagas repetirlo. / Solo me han contratado. | «何度も言わせるな» es «no me hagas repetirlo»; la versión actual invierte quién repite. |
| 010-MAKO1 | `$pv_mako1_8011_0010_jec_0` | naturalidad | Tienes margen. | Vas sobrado. | «余裕だね» indica que va sobrado o relajado; «tienes margen» no es idiomático aquí. |
| 020-TOWN8 | `$ev_town8_0010_0120_big_0` | SIGNIFICADO | La ciudad no importa. ¿Y el planeta? | ¿Más que la ciudad, el planeta, no? | Añade «no importa» y convierte la afirmación en pregunta. |
| 020-TOWN8 | `$ev_town8_0090_0020_big_0` | OMISIÓN | Vaya, qué puerta... | Está abierta, está abierta... | Omite que la puerta está abierta. |
| 020-TOWN8 | `$ev_town8_0380_0210_ath_1` | SIGNIFICADO | ¡Estás intentando quitártela de encima! ¡Y por cinco guiles! | ¡Estás intentando librarte de mí! ¡Y encima por cinco guiles! | En japonés intenta ahuyentarla a ella, no deshacerse de la flor. |
| 020-TOWN8 | `$ev_town8_0380_0220_ath_0` | SIGNIFICADO | Así no te vas a salvar, ¿eh? | Así no te vas a salir con la tuya, ¿eh? | そうは行きません = no saldrá como quiere. |
| 020-TOWN8 | `$ev_town8_0550_0380_cld_0` | ADICIÓN | ...Supongo que fue al tocarla. | ...Supongo que el contacto fue lo que lo provocó. | El japonés no especifica un referente femenino; revisar. |
| 020-TOWN8 | `$ev_town8_0760_0030_jec_0` | NATURALIDAD | A los nuevos miembros les explico esto con esto. | A los nuevos les explico esto con ayuda de esto. | Repetición torpe «esto con esto». |
| 020-TOWN8 | `$ev_town8_0760_0060_jec_0` | FRASE INACABADA | Tanto negar y negar, y lo buen mozo que eres... | Tanto decir que no y vas a echar a perder lo buen mozo que eres. | Queda incompleta y no cierra la idea. |
| 020-TOWN8 | `$ev_town8_0760_0080_jec_1` | TÉRMINO INCONSISTENTE | Una plataforma de acero llamada "plate" elevada a 300 metros sobre el suelo. | Una plataforma de acero elevada a 300 metros sobre el suelo. | «plate» solo aparece aquí; en el resto del archivo プレート se traduce como «plataforma». |
| 020-TOWN8 | `$pv_town8_0200_0010_cld_0` | PREGUNTA ALTERADA | La estación está intacta. | ¿Estará bien la estación? | El original es una duda, no una afirmación. |
| 020-TOWN8 | `$pv_town8_0690_0020_jec_0` | NATURALIDAD | No me deja de latir el corazón. | Me late el corazón a mil. | «No me deja de latir» resulta antinatural. |
| 020-TOWN8 | `$tk_town8_3176_0030_mn21_0` | SIGNIFICADO | Sí. Jamás. | Sí. Sin duda. | 絶対に = sin falta; «jamás» contradice la afirmación. |
| 020-TOWN8 | `$tk_town8_3222_0020_mn26_0` | SIGNIFICADO | No tienes que fingir. | No hace falta que lo entiendas. | 無理にする = forzarse, no fingir. |
| 030-SLUM7 | `$ba_slu7p_0070_0010_0050_ren_0` | sentido | ¿Eh? / ¿Qué haces con los matones? | ¿Eh? / ¿Qué haces peleando con cuatro don nadie? | ザコ son mindundis, no «matones»; なにやってんだ es «qué estás haciendo». |
| 030-SLUM7 | `$ba_slum7_0010_5640_0000_tif_0` | sentido (revisar) | ¿No es el de siempre? | ¿No es distinto del de siempre? | いつものと様子が違う? pregunta si difiere de lo habitual; la mod parece invertirlo. |
| 030-SLUM7 | `$ba_slum7_5010_0410_0010_tif_0` | sentido (revisar) | No ofrece resistencia. | No noto que le haga efecto. | 手ごたえがない = no hay sensación de que el ataque funcione; «revisar». |
| 030-SLUM7 | `$ev_slum7_0010_0210_blt_0` | concordancia | ¿Lo habéis olvidado? | ¿Lo has olvidado? | Barret habla a Cloud en singular (la línea siguiente también). |
| 030-SLUM7 | `$ev_slum7_1020_0060_cld_0` | sentido | Perdona. | Déjame en paz. | 勘弁してくれ es «dame un respiro», no una disculpa. |
| 030-SLUM7 | `$ev_slum7_1090_0010_tif_0` | sentido (revisar) | Hoy estamos de servicio nosotros dos. | Hoy los dos estáis de servicio. | ふたりが当番 se refiere a Biggs y Wedge; Tifa no está de servicio. «revisar». |
| 030-SLUM7 | `$ev_slum7_1090_0090_big_1` | naturalidad | No podemos pagarte, pero te daremos nuestra gratitud. | No podemos pagarte, pero te lo agradeceremos a nuestra manera. | «te daremos nuestra gratitud» no es natural en español. |

La lista completa está en `REVISION_ES_hallazgos.tsv`.

## Recomendaciones

1. **Corregir primero las desincronizaciones de 050 y 090.** No basta con desplazar las líneas: hay huecos y líneas vacías intercaladas, así que lo seguro es volver a traducir esos tramos desde el japonés y comparar id a id.
2. **Revisar todos los nombres propios y de personaje** con una lista cerrada (Cloud, Tifa, Aeris, Barret, Marlene, Tseng, Kyrie, Madame M…). Los cuatro cambios de personaje detectados son el tipo de error que más rompe la experiencia.
3. **Fijar un glosario** y aplicarlo de forma automática: `plataforma`, `PM`, `BTC`/`ATB`, `VIT`/`HP`, `barriada`/`suburbio`, `Ancient`, `Kyrie`, `Madame M`.
4. **Usar el fichero consolidado** para ir marcando correcciones y volver a empaquetar solo cuando los críticos y medios estén cerrados.
5. Añadir al QA una comprobación de secuencia: si la traducción de un id coincide con la del id anterior o siguiente, marcar la línea como sospechosa. Habría detectado los dos desfases grandes.

## Estado de la aplicación de correcciones

Aplicadas el 9 de diciembre de 2026 sobre los CSV de `traduccion/csv/`:

- **196 líneas retraducidas** desde el japonés en los tramos desincronizados: 85 en `050-TNNL4` y 111 en `090-UNDG6`.
- **247 hallazgos puntuales** corregidos (4 críticos, 32 medios y 211 menores).
- **Terminología unificada:** `MP` → `PM` (17), `placa` → `plataforma` (234), `Mam`/`señora Mam` → `Madame M` (33), y los actores `Kylie` → `Kyrie` y `Jessie.` → `Jessie`.
- **37 correcciones adicionales** de fragmentos que no coincidían literalmente con la línea.

Total: **762 líneas** de los CSV modificadas (753 en la 1.2 y 9 ajustes posteriores en la 1.2.1), sin cambios en el número de filas, IDs, subentradas ni etiquetas, y sin caracteres japoneses restantes.

Quedan sin aplicar unas 43 propuestas marcadas como dudosas (`revisar`) o sin texto de reemplazo concreto. `ATB`/`BTC`, `HP`/`VIT` y `Suburbio`/`Barriada` se dejan como decisión de estilo: el mod es coherente consigo mismo y el japonés usa ATB y HP.

El `.pak` se ha reconstruido y validado entrada por entrada: **892.994 bytes**, SHA-256 `DD862934E07B836412EE6805D834DEC09A22EFE8B972374300BEAD54F350560D`.

## Anexo

- `REVISION_ES_hallazgos.tsv`: todos los hallazgos únicos con gravedad, id, tipo, texto actual, propuesta y motivo.
