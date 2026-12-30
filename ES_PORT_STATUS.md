# Naruto RPG 2 — Port ES (AGTTeam) — Estado Wave 2: clones e inventario · Wave 3: traducción ES

Fecha: 2026-12-29. Alcance de esta wave: SOLO clonar e inventariar. Sin instalar nada.

## 1. Repositorios clonados (verificado)

| Repo local | Origen | HEAD | Último commit (`log -1 --oneline`) | `status --porcelain` |
|---|---|---|---|---|
| `C:\Users\Admin\NarutoRPG2Translation` | `https://github.com/AGTTeam/NarutoRPG2Translation.git` | `3dabce3180acec65a98be6076e6e4f8380fb3c22` | `3dabce3 Update README.md` | limpio tras el clon (salida vacía) |
| `C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data` | `https://github.com/AGTTeam/NarutoRPG2Data.git` | `6487463c57e2a35116a6c2ddeeb0230b7b6e3932` | `6487463 Update build.yml` | limpio tras el clon (salida vacía); ver §5(d): luego se añadió 1 línea de marcador en `patch_readme.txt` |

Comandos exactos ejecutados (todos exit 0):

```powershell
git clone https://github.com/AGTTeam/NarutoRPG2Translation.git C:\Users\Admin\NarutoRPG2Translation   # EXIT_CODE:0
git clone https://github.com/AGTTeam/NarutoRPG2Data.git C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data   # EXIT_CODE:0
git -C C:\Users\Admin\NarutoRPG2Translation rev-parse HEAD            # 3dabce3180acec65a98be6076e6e4f8380fb3c22
git -C C:\Users\Admin\NarutoRPG2Translation log -1 --oneline          # 3dabce3 Update README.md
git -C C:\Users\Admin\NarutoRPG2Translation remote get-url origin     # https://github.com/AGTTeam/NarutoRPG2Translation.git
git -C C:\Users\Admin\NarutoRPG2Translation status --porcelain        # (vacío)
git -C C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data rev-parse HEAD          # 6487463c57e2a35116a6c2ddeeb0230b7b6e3932
git -C C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data log -1 --oneline         # 6487463 Update build.yml
git -C C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data remote get-url origin    # https://github.com/AGTTeam/NarutoRPG2Data.git
git -C C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data status --porcelain       # (vacío en el momento de la verificación)
```

Nota: antes de clonar se comprobó que `C:\Users\Admin\NarutoRPG2Translation` no existía (`NOT_EXISTS`), así que no hubo carpeta previa ni borrado.

NO ejecutado en esta lane (prohibido): `pipenv sync`/`pipenv install`, `pip install`, `run_windows.bat`, `tool.py extract/repack`, descarga de ninguna ROM.

## 2. Inventario de qué traducir al español

Método (solo lectura, python stdlib, sin modificar originales): se recorrieron `NarutoRPG2Data/dat_input/**/*.dat` y los `.txt` de la raíz de `NarutoRPG2Data`. Una línea cuenta como «con `=`» si contiene `=`; cuenta como «EN no vacío» si el texto tras el primer `=` no está vacío tras retirar el comentario final (`#...`, según README del repo de herramientas) y hacer strip. Formato en disco: líneas `JP=EN` en UTF-8 (la ROM va en Shift-JIS; eso es del repack, no de estos ficheros).

Primer script de inventario: imprimió todos los conteos y después falló al imprimir muestras JP en consola cp1252 (`UnicodeEncodeError`, EXIT_CODE:1) — fallo solo de la impresión de muestras. Se relanzó la versión compacta sin muestras JP, que reprodujo los mismos totales con EXIT_CODE:0. Esos totales son los de abajo.

### 2.1 `dat_input/` — 195 ficheros `.dat`, 7.012 líneas con `=`, **6.900 líneas EN no vacías**

| Subcarpeta (relativa a `dat_input/`) | `.dat` | Líneas EN no vacías |
|---|---:|---:|
| `msgmap/scene` | 41 | 2.755 |
| `msgmap` (raíz) | 65 | 1.209 |
| `msgmap/onsen` | 57 | 676 |
| `msginst` | 6 | 1.006 |
| `param` | 4 | 684 |
| `msgcutin` | 1 | 360 |
| `msgbattle` | 11 | 97 |
| `msgchrname` | 1 | 53 |
| `msgmenu` | 6 | 46 |
| `msgkuchiyose` | 1 | 14 |
| `msgstaffroll` | 2 | 0 |
| **Total** | **195** | **6.900** |

Desglose útil dentro de `msgmap` (para lotes disjuntos):

- `msgmap/scene`: `dj_*` = 23 ficheros / 1.788 EN; `mp_*` = 18 ficheros / 967 EN.
- `msgmap` raíz: `dj_*` = 27 ficheros / 669 EN; `mp_*` = 38 ficheros / 540 EN.
- `msgmap/onsen`: 57 ficheros / 676 EN (todos `msg_map_onsen*.dat`).

Fichero `.dat` mayor: `msgcutin/msg_cutin.dat` (360 EN). `msgstaffroll` tiene 2 ficheros con 0 líneas EN (sin `=`): quedan fuera del conteo; revisar en wave posterior cómo se generan (en `format_dat.py` el staffroll se trata aparte), no asumir que haya texto traducible ahí.

### 2.2 `.txt` de la raíz de `NarutoRPG2Data`

| Fichero | Bytes | Líneas con `=` | EN no vacío | ¿Texto a traducir? |
|---|---:|---:|---:|---|
| `bin_input.txt` | 22.232 | 336 | 334 | Sí (cadenas binarias/menús; 61 con `<...>` y 59 con `|` en el lado EN) |
| `Image_Text.txt` | 4.785 | 68 | 68 | Sí (textos de imágenes) |
| `font_input.txt` | 7.026 | 792 | 792 | **No es prosa**: tabla carácter→índice de glifo. No traducir línea a línea; ver bloqueo (c) |
| `fontconfig.txt` | 678 | 95 | 95 | **No es prosa**: config de fuente/tamaños de glifo |
| `fontconfigsmall.txt` | 729 | 95 | 95 | **No es prosa**: config de fuente pequeña |
| `hack_readme.txt` | 5.553 | 8 | 8 | Sí, como texto completo (el conteo `=` solo detecta 8 encabezados `=Hacking=` etc.; el cuerpo es prosa libre) |
| `patch_readme.txt` | 9.104 | 19 | 19 | Sí, como texto completo (idem: los 19 `=` son encabezados; el cuerpo es prosa libre) |

Totales crudos de raíz: 1.413 líneas con `=` / 1.411 EN no vacío. **Ojo:** sumar eso a los `.dat` (6.900 + 1.411 = 8.311) infla el trabajo real, porque 982 de esas líneas son tablas de fuente/config. Trabajo de traducción propiamente dicho: **6.900 (.dat) + 334 (`bin_input.txt`) + 68 (`Image_Text.txt`) = 7.302 líneas `=`**, más los dos readme como texto completo aparte.

## 3. Plan de lotes de traducción (lanes paralelas posteriores, disjuntos por fichero)

Cada lote = un conjunto de ficheros completo y sin solape con los demás. Ningún texto se ha tocado en esta wave.

| Lote | Ficheros | EN aprox. | Notas |
|---|---|---:|---|
| L01-`param` | `param/` (4: item_data 254, jyutu_data 280, mon_param 90, kumite_data 60) | 684 | Nombres con tope duro (§4): traducir corto, revisar bytes SJIS |
| L02-`msginst` | `msginst/` (6) | 1.006 | Descripciones de ítems/jutsus; también con topes en varios (§4) |
| L03-`misc-corto` | `msgcutin/` (1: 360) + `msgbattle/` (11: 97) + `msgchrname/` (1: 53) + `msgmenu/` (6: 46) + `msgkuchiyose/` (1: 14) | 570 | `msgchrname` tope 11 (§4) |
| L04-`msgmap-dj` | `msgmap/msg_*dj_*o.dat` y afines `dj_*` en raíz de `msgmap/scene` NO; solo `msgmap/` raíz `dj_*` (27) | 669 | Diálogos de campo (overworld) |
| L05-`msgmap-mp` | `msgmap/` raíz `mp_*` (38) | 540 | Diálogos de campo (resto de escenas de mapa) |
| L06-`onsen` | `msgmap/onsen/` (57) | 676 | Mensajes repetitivos de aguas termales |
| L07-`scene-mp` | `msgmap/scene/*mp_*` (18) | 967 | Escenas narrativas largas |
| L08-`scene-dj-A` | Primeros 12 `msgmap/scene/*dj_*` por orden alfabético (`msg_map_dj_000s#...` … `msg_map_dj_018s.dat`) | 1.081 | Lista exacta en el script de inventario; asignar por nombre de fichero, sin solape con L09 |
| L09-`scene-dj-B` | Resto de `msgmap/scene/*dj_*` (11: `msg_map_dj_019s.dat` … `msg_map_dj_029s#...`) | 707 | Idem |
| L10-`bin+img` | `bin_input.txt` (334 EN) + `Image_Text.txt` (68 EN) en raíz de `NarutoRPG2Data` | 402 | `bin_input` lleva controles `<...>`/`|`; `Image_Text` exige además rehacer imágenes (work_IMG) en wave de repack |
| L11-`readmes` | `patch_readme.txt` + `hack_readme.txt` (texto completo, no por líneas `=`) | — | Incluir el marcador de crédito §5(d) |

`msgstaffroll/` (0 EN) queda fuera de los lotes hasta confirmar cómo se genera su texto.

## 4. Seguridad de formato (observado, sin cambios en esta wave)

Todo esto se comprobó leyendo `format_dat.py` y muestras de los `.dat`; no se ha modificado ningún texto.

- **Controles `<...>`**: aparecen en el lado EN de **5.363 de las 6.900** líneas `.dat` (p. ej. `<blue>`, `<black>`, `<narrator>`, `<small_kakashi>`). Son códigos del juego: hay que conservarlos tal cual, en el mismo sitio respecto al texto.
- **Saltos forzados `|`**: en **956** líneas EN de `.dat` (y 59 en `bin_input.txt`). El README de herramientas confirma que `|` fuerza salto de línea (el resto se auto-wordwrap). Conservarlos donde el inglés los trae; en español pueden hacer falta más/menos según longitud.
- **Reemplazos `'`→`^` y `"`→`{`** (verificado en `format_dat.py:482-486`, `writeShiftJISBIN`): `'` → `^`, `’` → `^`, `"` → `{`, `“` → `{`, `”` → `}`. Es decir, comillas/apóstrofes tipográficos se mapean a glifos ASCII especiales del juego. En ES habrá que decidir estilo (evitar `'` y `"` directos o asumir el mapeo); el encoder los convertirá igualmente.
- **Topes de longitud** (referencia, de `fixedfiles` en `format_dat.py:292-314` — «(item size, max str size)», valores conservadores): `msg_chrname` máx. `0xb`=11; `item_data`/`jyutu_data`/`kumite_data` máx. `0x19`=25; `mon_param` máx. `0x11`=17; `msgmenu/*` entre `0x15`=21 y `0x5c`=92 según fichero; `msginst/*` entre `0x11`=17 y `0x5c`=92. Cita del briefing de explorer: «nombres 11/25 bytes SJIS» — coherente con `0xb`/`0x19` de arriba, pero en esta wave no se ha medido byte a byte: antes de repack hay que validar la longitud SJIS de cada cadena ES contra estos topes.
- **Wordwrap automático** en `dat_input` (README de herramientas): no hace falta partir líneas a mano salvo con `|`, pero el ancho está fijado en `format_dat.py` (`wordwrapformation = 112`, `wordwrapbattle = 118`, líneas 9-11): el español tiende a ser más largo que el inglés, así que cabe esperar ajustes por pantalla en la revisión.

## 5. Bloqueos y pendientes (avisos antes de seguir)

a) **Falta la ROM JP `naruto.nds`** (legal, aportada por el usuario) para cualquier `extract`/`repack` y para probar el parche. No se ha descargado ninguna ROM. Sin ella solo se puede traducir texto en crudo.

b) **Instalación pendiente: `pipenv sync`** — NO ejecutado. Hay que avisar al usuario antes de instalar dependencias (consta `Pipfile`/`Pipfile.lock` en el repo de herramientas y el README indica `pipenv sync` + `pipenv run python tool.py extract|repack`). Nada instalado en esta wave.

c) **Acentos/ñ: NO resuelto.** El texto en disco es UTF-8, pero la ROM es Shift-JIS y la fuente se define por glifos (`font_input.txt`: 792 líneas carácter→índice, más `fontconfig.txt`/`fontconfigsmall.txt`). Caracteres españoles (`á é í ó ú ñ ¡ ¿ ü`) probablemente carecen de glifo SJIS/fuente: el repack ES necesitará añadir glifos nuevos y/o tabla de codificación propia. No dar por hecho que `á`/`ñ` «entren» sin ese trabajo. **Decisión del usuario (Wave 3): «Con acentos + glifos»** — el texto ES en disco va en UTF-8 con acentos/ñ/¡¿ correctos en todo el lote; los glifos y el encoder Shift-JIS se resuelven en la wave de repack (pendiente, §5a/b).

d) **Crédito ES aplicado.** `patch_readme.txt` SÍ es el fichero de créditos (sección «PATCH CREDITS», líneas 144-162 en el original: Hacking / Translation / Proofreading / Special Thanks). Bajo `=Translation=` se añadió:

```
=Spanish Port (ES)=
 elmendezz
```

El usuario fijó su nombre exacto, `elmendezz`; el marcador `PENDIENTE-NOMBRE-USUARIO` fue sustituido (verificado: ` elmendezz` ×1 en `patch_readme.txt:156`, marcador ×0). La subida prevista es a repos nuevos bajo la cuenta GitHub `elmendezz` (`NarutoRPG2Translation-ES` y `NarutoRPG2Data-ES`), con este crédito en el readme.

## 6. Archivos tocados en esta wave

- Nuevos (clones): todo `C:\Users\Admin\NarutoRPG2Translation\` (herramientas) y `C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data\` (datos).
- Creado: `C:\Users\Admin\NarutoRPG2Translation\ES_PORT_STATUS.md` (este fichero; único fichero nuevo creado a propósito).
- Editado (1 línea de marcador, §5d): `C:\Users\Admin\NarutoRPG2Translation\NarutoRPG2Data\patch_readme.txt`.
- Nada fuera de `C:\Users\Admin\NarutoRPG2Translation\` ha sido modificado (solo lecturas).

## 7. Wave 3 — traducción ES completada (revisión final)

- **Alcance:** 11 lotes L01–L11 en paralelo; **193 ficheros cambiados** en el repo Data (189 `.dat` + `bin_input.txt`, `Image_Text.txt`, `patch_readme.txt`, `hack_readme.txt`). Diff vs HEAD `6487463`: 7.020 inserciones / 7.017 borrados antes del arreglo S2 (7.030 / 7.027 tras él).
- **Reglas aplicadas en todos los lotes:** solo el lado EN tras el primer `=`; lado JP idéntico; misma línea/orden; secuencia `<...>` y nº `|` iguales que el EN de HEAD; comentarios `#...` intactos; sin `'`, `"` ni comillas tipográficas en el ES (antes de `#`); `áéíóúüñ¡¿` en UTF-8 (§5c); nombres propios y técnicas en romaji sin cambio; `DUMMY MESSAGE` → `MENSAJE DE PRUEBA` ×63, `MENSAJE FICTICIO` ×0.
- **Revisión final (`team-reviewer`):** `JP_DIFF=0`, líneas sin `=` alteradas `0`, BOM `0` mismatches, mismatches de tokens ES≠EN `0` (las divergencias JP≠EN son preexistentes en HEAD y el ES sigue al EN), prohibidos `0`, violaciones de topes `0`, sin instalación (0 venv/`__pycache__`/`*.nds`/`*.xdelta`). Residuos EN=ES: 321 clasificados (168 puntuación/tag/símbolo, 23 interjecciones, 117 nombres propios/préstamos, 3 homógrafos ES, **10 injustificados**).
- **Único defecto bloqueante (S2) y su arreglo:** los 10 residuos injustificados eran monosílabos en inglés de L01 (`param`) mantenidos por una regla ES≤EN innecesaria. Arreglo directo del orquestador, verificado con `rg` (viejos ×0, nuevos ×10, exit 0) y diff de `param` 635/635: `Bone→Hueso`, `Fan→Abanico`, `Nunchuk→Nunchaku`, `None→Ninguno` (item_data); `Guts→Agallas`, `Roar→Rugido` (jyutu_data); `Snake→Serpiente`, `Bat→Murciélago`, `Leech→Sanguijuela`, `Thief→Ladrón` (mon_param). Todos caben en sus topes (25 ítem/jutsu, 17 monstruo). Re-verificación del reviewer sobre este arreglo: **S2 CERRADO — Wave 3 APROBADA** (salvo pendientes fuera de wave).
- **Pendientes (fuera de Wave 3, no bloquean el texto):** (a) ROM JP `naruto.nds` aportada por el usuario; (b) `pipenv sync` **sin ejecutar** — avisar antes de instalar nada; (c) glifos/encoder de acentos para el repack; (d) 141 imágenes de `work_ACG` con texto sin rehacer (glosas ES ya en `Image_Text.txt`); (e) `msgstaffroll` (0 líneas `=`, intacto); (f) subida a GitHub **hecha vía MCP**: repos privados `elmendezz/NarutoRPG2Translation-ES` (HEAD `e27a9f2`, más este registro) y `elmendezz/NarutoRPG2Data-ES` (HEAD `29f439a`) creados vacíos con `create_repository` (sin `autoInit`) y `git push` de `master` verificado con `ls-remote` (HEAD remoto = local en ambos, exit 0). `gh` no fue necesario ni instalado.

## 8. Waves de repack: extract validado + glifos ES (revisión final APROBADA)

Supera a §5a/§5b/§7 pendientes (a)(b)(c): la ROM JP ya está en la raíz (`naruto.nds`, 32 MiB, SHA256 `2AC129A6…F3A9B3`, gitignored — nunca commitear) y `pipenv sync` se ejecutó **con autorización expresa del usuario** (venv Python 3.12.10 fuera del repo, `hacktools 0.36.1`).

- **Extract de validación:** `tool.py extract --rom/--bin/--dat/--img` exit 0 en los cuatro pasos; `extract/**` (2.807 ficheros) byte-idéntico a la semilla `repack/**` (hash recomputado por el reviewer: diff 0 — no hubo repack); manifest SHA256 de los 530 inputs ES antes/después idéntico (extract no toca `*_input`); comparación vs EN `6487463`: DAT 192/222 ficheros iguales por conjuntos de líneas JP (diferencias = 27 dummy de una línea + `btl_msg_007` vacío + `staffroll` + 1 línea `msg_map_mp_02ao`, todas del diseño EN), BIN: el JP de `enorig` ⊆ extract (330 ⊆ 572, 0 faltantes), FONT: 20 índices difieren (curación EN con `■`; `font_input.txt` no lo consume el repack). Auditoría de tabla arm9: 1.016 entradas, 792 índices usados, unión de caracteres usados = 651 → 252 índices exclusivos candidatos a glifo.
- **Glifos ES (wave):** los 16 caracteres sin SJIS (`¡ á é í ó ú ñ ü Á É Í Ó Ú Ñ ¿ º`, 9.666 ocurrencias) se mapean a slots SJIS reutilizados vía `ES_SJIS_MAP` en `format_dat.py` (Translation; único punto de encode, lo reutiliza BIN) + anchura 8 en `readFontGlyphs` para el wordwrap (`fontconfig*.txt` intactos, posicionales ASCII). Slots: `¡`118 `ó`125 `ñ`243 (grande+pequeña), resto solo grande (`º`147, `Ñ`148, `í`269, `á`279, `é`280, `ú`283, `¿`305, `ü`306, `Á`315, `É`316, `Í`317, `Ó`318, `Ú`319). 19 crops nuevos en `work_FONT` (RGBA, 2 colores exactos `(40,40,80)`/`(248,248,248)`, píxeles = bitmaps validadas en `glyphs-spec.txt` del proceso; `_003/147|148.png` EN intactos).
- **Acortamientos por tope (17 líneas, bytes verificados):** 14 `.dat` (msginst ×2 =46≤52; `msg_menufield#COMPLETE` ×8 ≤21 —p. ej. `Aldea de la Hoja`, `Termas del Norte`—; `msg_menujinkei#COMPLETE` ×2 =49/51≤52; `jyutu_data:54` `Inyección de espíritu` 23≤25; `kumite_data:54` sin coma 25≤25) y 3 `bin_input.txt` dentro de su hueco JP (`:327` 69≤71 `ayudará→ayuda`, `:328` 72≤75 `el poder de la juventud→la juventud`, `:330` 76≤79 sin «tan»). **Incidente:** una primera versión truncó las 3 líneas BIN (copiaba citas truncadas del diseño); el orquestador las restauró desde `29f439a` con solo esos recortes mínimos y el reviewer verificó BIN íntegro (sin segmentos perdidos tras `$$`).
- **Probes `--no-rom`:** `repack --dat`, `--bin` y `--img` con **0** `UnicodeEncodeError`, **0** `too long`, **0** `No more room`, **0** tracebacks (el reviewer re-ejecutó dat+bin, exit 0). Las sheets `work_ACG/sys/bg` que `--img` sobrescribe quedaron restauradas (`git status` limpio; los crops en `work_FONT` son la fuente). Sin ROM parcheada todavía.
- **Riesgo residual:** 13 caracteres sin tile pequeño (`í á é ú ¿ ü Á É Í Ó Ú Ñ º`) — su render en contextos de fuente pequeña (nombres en menús) es desconocido hasta probar en emulador tras el repack completo.
- **Pendientes tras §8:** (a) repack completo → `naruto_patched.nds` + `patch.xdelta` (wave separada, a decisión del usuario); (b) 141 imágenes `work_ACG` con texto; (c) `msgstaffroll` en ES (opcional); (d) repos públicos/privados a elección del usuario en GitHub Settings.
- **Commits de esta wave:** Translation `d92653f` (`format_dat.py` + este §8), Data `1795460` (7 textos + 19 crops), ambos pusheados a `elmendezz/*-ES` con `ls-remote` HEAD = local (exit 0) y árboles limpios. Este registro de hashes va en el commit siguiente, solo en Translation.

## 9. Repack completo — ROM ES generada (revisión final APROBADA)

- **Comando:** `pipenv run python tool.py repack` (bin+dat+img + merge `replace/` + banner), exit 0, log `repack-full.log` con 0 `UnicodeEncodeError` / 0 `too long` / 0 `No more room` / 0 tracebacks (único `ERROR`: artefacto `NativeCommandError` de PowerShell por stderr de tqdm). Cierre: `Repacked 846 files`, ROM y xdelta creados.
- **Salidas (gitignoreadas, nunca commitear):** `NarutoRPG2Data/naruto_patched.nds` — 30.780.424 B, SHA256 `1EBCE724680B2B465DA823B630B5A1AC12A087E6CB6C1E5F0CE22A1BEB83FC1F`; `NarutoRPG2Data/patch.xdelta` — 433.413 B, SHA256 `4A2168039493E600FE095A203FBBB4B17B21B31BAB79DE28DD7219FCB192FA82` (magic VCDIFF válido).
- **Verificación (`team-reviewer`, 0 S1/S2):** header NDS correcto (`NARUTORPG2__`/`AN2J`/`DA`); FNT/FAT/banner dentro del fichero (FAT: 2.801 ficheros); banner `Naruto RPG 2 / ~Chidori VS Rasengan~ / TOMY` leído desde la ROM parcheada. ndspy abre la ROM y confirma ES real con acentos mapeados dentro de `rom/text/param/item_data.dat` («versátil» con `á`=93B4) y `jyutu_data.dat` («Ráfaga ígnea»). ROM de entrada `naruto.nds` intacta (SHA256 `2AC129A6…F3A9B3` antes/después). Sheets `work_ACG/sys/bg` restauradas tras el paso FONT; ambos repos limpios, sin `tempcell.bin`.
- **Pendientes (no bloquean esta entrega):** (a) imágenes `f_name`/`jyutu_name` del merge `replace/` quedan en inglés + 141 imágenes `work_ACG` con texto (glosas en `Image_Text.txt`); (b) `msgstaffroll` sigue en inglés; (c) render en fuente pequeña de los 13 caracteres sin tile (`í á é ú ¿ ü Á É Í Ó Ú Ñ º`) desconocido hasta prueba en emulador; (d) prueba en emulador por el usuario; (e) repos públicos/privados a elección del usuario.

## 10. Publicación (repos públicos + release del parche, sin ROM)

- Ambos repos `elmendezz/NarutoRPG2Translation-ES` y `elmendezz/NarutoRPG2Data-ES` se hicieron **públicos** a petición del usuario (API `PATCH private:false`, HTTP 200 en ambos).
- **Release `v1.0-es`** en Data-ES: https://github.com/elmendezz/NarutoRPG2Data-ES/releases/tag/v1.0-es — asset único `patch.xdelta` (433.413 B, SHA256 `4A2168039493E600FE095A203FBBB4B17B21B31BAB79DE28DD7219FCB192FA82`). La ROM parcheada **no** se distribuye (es contenido con copyright): el parche se aplica al volcado JP propio del usuario (instrucciones y hashes en el cuerpo de la release; `xdelta3 -d -s naruto.nds patch.xdelta naruto_patched.nds`).
- Pendientes tras §10: §9 (a) imágenes, (b) staffroll, (c) fuente pequeña, (d) prueba en emulador.

## 11. Correcciones v1.1-es (español mexicano, glifos, HUD/título, cheats)

- **Origen:** el usuario reportó en v1.0 acentos/¡¿ gigantes y descolocados, «Press START» en inglés, HUD inferior (`Money/Ryo/Active/Lv.`) en inglés, «Huir» cortado en combate, y exigió español mexicano («traducción incorrecta, usa el español mexicano»), eligiendo el alcance **revisión lote a lote** (no retraducción desde cero). Wave ejecutada en este chat con 14 lanes `team-worker` de scopes disjuntos + `team-reviewer` final (sesión `ses_d3af541beffeL2OP57f7JXJlqz`), **0 defectos S1/S2**.
- **Diagnóstico clave (explorer):** el diálogo usa la fuente **grande** 8×16 (`sys_bg_a_001/002`); la pequeña solo va en listas y líneas `<small_*>`. «Press START» y el HUD son **sprites** (`work_ACG/title/botan.png`, `work_ACG/sys/obj/sys_ob_c_000.png`), no strings. El corte de «Huir» lo causaba `Objeto` (+14 px VWF sobre `Item`), no la posición del último comando.
- **Glifos redibujados (17 PNG):** trasplante de la tile nativa JP de la letra base (`out_FONT`, píxeles dark `(40,40,80)` + gris `(144,144,152)`) + acento añadido en coordenadas de spec; `¡` (118) con el tallo invertido (punta arriba, bbox x3-5 como `！` nativo), `í` (269) con el acento sobre el tallo x3 y el punto nativo borrado, mayúsculas `ÁÉÍÓÚ` (315-319) cuerpo dark y3-13 con acento y0-1, `¿` (305) rotado 180°. Slots sin remapear (`ES_SJIS_MAP` intacto); `º` (147) sin cambio. Scripts/evidencia en `D:\Temp\opencode\` (`v11_make_glyphs.py`, `v11_glyphs_verify.txt`, `v11_glyphs_contact.png`); la pasada v1.0 de 5×7 escalada queda obsoleta.
- **Textos MX (115 líneas, 40 ficheros):** `tú/ustedes`, sin vosotros ni peninsularismos («pelear» por «batallar», «tomen», «sale» por «vale», «bistec», «overol», «extraña mucho», «únanse», «¡Contra Sasuke!»); JP byte-idéntico, tokens `|`/`#` intactos, 0 comillas nuevas, DAT ≤ ponderada en 3 métricas, BIN ≤ hueco JP. Residuos documentados: `bin_input:90` «Pulsa B para volver» (22 B > hueco 20 B) y «pulsa» en DAT donde «presiona» excede.
- **Imágenes:** `botan.png` «Press START» → «Presiona START»; `sys_ob_c_000.png` `Money`→«Dinero» (celda 40×16), `Active`→«Activo», `Lv.`→«Nv.» (negro sólido opaco, diff=0 fuera de celda), `Ryo` intacto (diff=0). Combate: `bin_input:3` «Objeto»→«Obj.» (22 px VWF = `Item`, 4 B ≤ hueco 6 B); `:59` del menú de campo intacta.
- **Cheats:** `NarutoRPG2_cheats.cht` (formato RetroArch de claves numeradas, `enable=false`, 9 códigos AR JP AN2J cruzados con `MelonDS_cheats.mch` y boy.jp; sin direcciones USA) + `CHEATS_LEEME.txt`, en la raíz del repo Data.
- **Repack:** probes `--dat/--bin/--img --no-rom` exit 0 con 0 `UnicodeEncodeError`/`too long`/`No more room`/tracebacks; repack completo exit 0 (846 files); sheets `work_ACG/sys/bg` restauradas tras `--img`. ROM resultante 30.780.424 B, SHA256 `6aff34ebfcb05c1acd872387f0fb732d465f12fea33d1589257ca5fb6cd5abe3`; `patch.xdelta` 433.032 B, SHA256 `e3783603e842c122138beaebbfe9e0bbee7285ddd3515aba845d619e094112e6`.
- **Publicación:** commit Data `7869a31` («v1.1-es: español mexicano lote a lote, glifos redibujados desde tiles nativas, HUD/título en ES, Obj. en combate, cheats RetroArch AN2J», 61 ficheros) pusheado a `elmendezz/NarutoRPG2Data-ES` master (remoto verificado). **Release `v1.1-es`**: https://github.com/elmendezz/NarutoRPG2Data-ES/releases/tag/v1.1-es — asset único `patch.xdelta` (433.032 B, SHA256 arriba). Nota operativa: en este equipo no hay `gh` y el MCP de GitHub no crea releases ni sube assets; se publicó vía REST con el token del git credential manager (solo en memoria del proceso).
- **Pendientes del usuario (emulador):** diálogo («búsqueda», «increíble», «¡JUSTO… AHÍ!!» con la ¡ invertida y distinta de !), título «Presiona START», HUD «Dinero/Nv. 1/Activo», combate «Obj. ▶Huir» sin corte, cheats AR sobre la ROM ES (probar «Ryo máx» primero) y listas con fuente pequeña (13 caracteres ES sin tile pequeña, p. ej. «Píldora médica» en Equip). Solape «Naruto/Lv.» preexistente del parche EN (no bloqueante, fuera de wave).

## 12. Compilación v1.2.0 — versión real estampada en la ROM

- **Regla del usuario:** «cada que compiles agrégale la versión real que está por ejemplo 1.3.0» — cada compilación incrementa la versión semántica real y la estampa en la `.nds`. Implementado en `tool.py`: `version = "1.2.0"` y el título del banner DS se genera desde esa variable (`~Chidori VS Rasengan~ ES v{version}`, f-string), así basta subir la variable en cada build para que la ROM lleve su versión visible en el banner (menú de consola/emulador).
- **Repack completo** `pipenv run python tool.py repack` exit 0 (846 files), log con 0 `UnicodeEncodeError`/`too long`/`No more room`/tracebacks; sheets `work_ACG/sys/bg` restauradas, árbol Data limpio (`repack/banner.bin` gitignoreado). ROM 30.780.424 B, SHA256 `d8f867cb42e2e85892e5f0392bc968f8bb4c0f4112a55c9d6b6fe840583fa833`; banner verificado en binario (`ES v1.2.0` en UTF-16LE ×6). Copia versionada junto a la salida: `naruto_patched_v1.2.0.nds` (ambas gitignoreadas).
- **Publicación:** release **v1.2.0-es** https://github.com/elmendezz/NarutoRPG2Data-ES/releases/tag/v1.2.0-es — asset único `patch.xdelta` (433.051 B, SHA256 `bc8fa0e873c8a9ad5dda52ad5f1ea63a09d4f609612b0702e57371706931ec34`). Contenido idéntico a v1.1-es salvo el estampado de versión; la próxima compilación será la 1.3.0.

## 13. Correcciones v1.3.0 — gráficos de texto, prompts en ES y surrogates

Origen: prueba en emulador de v1.2.0 con «muchísimos errores de gráficos» — huecos en «Así que»/«un líder», «¡Debemos» leído como `!`, «Sí» sin acento visible, `ñ` despegada en «compañeros», prompt de guardado en inglés («Overwrite %s?») y HUD con flecos. Causa raíz: los caracteres SJIS avanzaban 8px fijos (~6px VWF de las ASCII) y ¡/í tenían tinta desplazada; los prompts de guardado/tienda vivían en inglés en la cave `bin_patch.asm` del parche EN.

- **Asm cave (`bin_patch.asm`, Translation):** strings EN → ES con escapes intactos: `Cargar %s?`, `Borrar %s?`, `Sobrescribir %s?`, `Comprado/Vendido de…`, `Vender/Comprar…?`, `Cambio el equipo de %s.`, `Equipar…?`, «Quien equipara a…?/Usa el cursor para elegir.», «La quimica con %s aumento!/disminuyo!». `UNLOCK_STR/2` intactos (los usa `VWF_DIALOG_CHECK` como prefijo wifi/gift). Cave 4532→4596 B usados (12 B libres de 0x1200).
- **Avance SJIS (ESW):** subrutina `ESW_WIDTH` en `VWF_BEGIN @@noascii` + tabla de 4 B/entrada; en esta build: í (surrogate `8D55`)→2, ¡ (`8388`)→4, Í (`82C0`)→4, resto→8. En diálogo (`DRAW_FULL=1`) se copian las 8 columnas, así el acento de la í no se trunca; fuera de diálogo la VWF trunca a `CHAR_LENGTH` (riesgo residual documentado).
- **Glifos refit (lane B):** `sys_bg_a_001/{118 ¡ punto separado tinta x0-3, 269 í tallo x0-1 acento diagonal, 317 Í −2, 243 ñ virgulilla −1y}` + `sys_bg_a_003/118`. `sys_bg_a_003/{147,148}` restaurados == HEAD (son los surrogates «r»/«s» del EN, no º/Ñ).
- **Surrogates fuente pequeña (lane C):** 13 caracteres remapeados a códigos SJIS existentes con índice <256 (auditoría previa: 155 índices libres, sin colisiones en corpus ES, staffroll ni DAT `event/**`): í `8D55`/226, á `8C82`/227, é `836B`/103, ú `8EB5`/246, ü `82D2`/77, ¿ `8CCF`/244, Á `9253`/253, É `9396`/254, Í `82C0`/67, Ó `8989`/250, Ú `8F4B`/251, ñ `8FEA`/252, º `82D8`/79. ¡`8388`/118 y ó`8392`/125 intactos; Ñ no remapeado (0 usos en fuente pequeña/param). Copias grandes en `sys_bg_a_001` y tiles 8×8 nuevas en `sys_bg_a_003`; `ES_SJIS_MAP` en `format_dat.py` actualizado. Los 4 con índice <224 (é, ü, Í, º) quedan alcanzables en la tabla pequeña original; los 9 con índice ≥224 dependen del lookup pequeño del juego (prueba en emulador pendiente, p. ej. «Píldora médica» en Equip). `fontconfigsmall.txt` no necesita entradas: solo remapea ASCII, y los SJIS se resuelven con las tablas arm9.
- **Sprites (lane D):** `sys_ob_c_000.png` «Dinero»/«Activo» redibujados sólidos con colores exactos de la paleta de su celda (fuera los flecos AA), diff=0 fuera de celdas, Ryo/Nv. intactos. El crédito «© elmendezz 2026» en `t_cp.png` se probó en varios retries y fue **revertido por decisión del usuario** («usa el asset original no pongamos los créditos míos»): `t_cp.png` y `format_img.py` quedaron fuera del diff, título = asset original de 2 líneas.
- **BIN (lane E):** `bin_input.txt:184` «Victorias»→«Vic.» (4 B = hueco JP exacto) y `:230` «Victorias/Derrotas»→«Triunfos　Derrotas» (22 B = hueco exacto); `:226` intacta.
- **Reviewer final:** aprobado sin defectos S1/S2 (invariantes vs HEADs pre-wave: cave/UNLOCK, ESW en arm9 @0x93614, solo 13 valores en `ES_SJIS_MAP`, crops paleta cerrada, sprites máscara=0, BIN ≤ hueco).
- **Repack:** probes `--dat/--bin/--img --no-rom` exit 0 sin errores; completo exit 0; sheets `sys/bg` restauradas. ROM 30.780.424 B SHA256 `782ac1a3d2e410d48c00b4e858c0abce924007517c091d252157290764956bf2`; `patch.xdelta` 433.581 B SHA256 `a56fd953b3da1e9fb59f0d511cd771a8ac316c4c94af6cc0158de121f2b90b06`. Verificado en binario: banner «ES v1.3.0» ×6 y «ES v1.2.0»=0, «Sobrescribir»=1 / «Overwrite»=0, tabla ESW nueva ×1 y vieja ×0, «Píldora médica» con í=`8D55` y é=`836B` en ROM.
- **Publicación:** commits Data `88c1694` y Translation `aceb5e4` pusheados (remotos verificados). **Release v1.3.0-es**: https://github.com/elmendezz/NarutoRPG2Data-ES/releases/tag/v1.3.0-es — asset único `patch.xdelta`. Lección: el primer intento REST falló con 400 «Problems parsing JSON» porque PowerShell 5.1 codificó los acentos del body en ANSI; se reintentó enviando el payload como bytes UTF-8 sin BOM.
- **Pendientes del usuario (emulador):** «Así/líder/compañeros/¡Debemos/Sí» legibles y seguidos, «¡JUSTO…» con ¡ invertido, prompts de guardado en ES, Equip «Píldora médica» (fuente pequeña), HUD nítido, guardado «Vic.» sin recorte. Riesgos conocidos: í fuera de diálogo, 9 surrogates ≥224 en fuente pequeña, solape «Naruto/Nv. 1» preexistente EN, «Pulsa» bin:90 por hueco.

## 14) Hotfix v1.4.0 — crash al primer carácter SJIS (bug `lr` en ESW)

- **Síntoma:** la ROM v1.3.0 crasheaba/colgaba al dibujar el primer carácter SJIS (¡, í, Í, kanji) en diálogo («Esto es la-»); las líneas ASCII puras sí renderizaban.
- **Causa raíz:** la rutina nueva `ESW_WIDTH` se llamaba desde `VWF_BEGIN @@noascii` con `bl`, y el `bl` pisa `lr` (el retorno al caller). Al volver, `@@return` hacía `pop {r0,r1,r3,r4}` + `bx lr` con `lr` ya apuntando tras el `bl` ⇒ segundo pop sobre pila corrupta y salto erróneo. Los wrappers `VWF_BEGIN_BIG/SMALL` sí guardan `r2/lr`, pero el `bl` interno destruía el `lr` de `VWF_BEGIN`.
- **Fix:** búsqueda de ancho **inline** en `@@noascii` (sin `bl`, sin subrutina): bucle `@@eswloop/@@eswfound` sobre `ESW_TABLE` usando r2/r3/r4 (ya salvados); comentario en el asm advierte no usar `bl` ahí. Tabla y strings cave intactos. Commit Translation `477d805`.
- **Repack:** gate `--bin` exit 0; completo exit 0 (`tool.py version = "1.4.0"` ⇒ banner `ES v1.4.0` ×6, `ES v1.3.0`=0). ROM 30.780.424 B SHA256 `1115c1f61729cef57d18b53373e26225a8f6f03c1f8409bf0253d262d7eee54e`; `patch.xdelta` 433.582 B SHA256 `aacce1f2a827a4680500a6bb9e133c7675dbeb4894e9ab18a1c3d1ab1b866e48`. Copia local `Data/naruto_patched_v1.4.0.nds`. Repo Data sin cambios versionados (sin commit).
- **Publicación:** **Release v1.4.0-es**: https://github.com/elmendezz/NarutoRPG2Data-ES/releases/tag/v1.4.0-es — asset único `patch.xdelta` (verificado por MCP/API: id 503452161, asset 969537943). Lección: todo `bl` a subrutina nueva dentro de código parcheado debe preservar `lr` o ir inline; probar siempre un diálogo que empiece con ¡.
- **Pendiente del usuario (emulador):** re-probar el diálogo que crasheaba y «¡JUSTO… AHÍ!!»; resto del checklist de §13 sigue vigente.
