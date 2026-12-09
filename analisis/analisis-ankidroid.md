# Análisis de AnkiDroid para un posible fork

**Repo analizado:** `~/workspace/ankidroid` (clon de `ankidroid/Anki-Android`)
**HEAD:** `7694d95` — "Bumped version to 2.26.0alpha17"
**Fecha del análisis:** 2026-12-08
**Objetivo:** saber con qué trabajaríamos si hacemos un fork y lo mejoramos para Alain
(estudiante cubano de 1er año de Lenguas Extranjeras, aprende inglés, solo Android
sin PC, offline-first, datos caros e intermitentes).

**Tamaño real:** 127 MB en disco, 2.010 archivos Kotlin (~297.000 líneas con tests;
~141.000 líneas de código principal), 5 archivos Java residuales, 13 módulos Gradle.

---

## 1. Stack y build

- **Lenguaje:** Kotlin casi al 100% (2.010 `.kt`, 5 `.java`). UI mixta: Views/XML
  clásicas + Jetpack Compose en las pantallas nuevas (DeckPicker, opciones, etc.).
- **Build:** Gradle 9.8.0 (wrapper incluido), Android Gradle Plugin 9.4.1,
  Kotlin 2.4.20. Toolchain del demonio Gradle: **JDK 21**; el código compila
  con source/target **Java 17**.
- **Android:** `compileSdk 37`, `targetSdk 36`, `minSdk 24` (Android 7.0+).
  `applicationId = com.ichi2.anki`, versión `2.26.0alpha17` (versionCode 22600117).
- **Sabores y APKs:** dimensión `appStore` (play, etc.); APK por ABI
  (armeabi-v7a, arm64-v8a, x86, x86_64). Tipos debug/release/benchmark.
- **Qué se necesita para compilar:** Android SDK (API 37) + JDK 21 + Gradle
  (lo trae el wrapper). **No hace falta NDK ni Rust** para una compilación normal.
- **Comando típico:** `./gradlew :AnkiDroid:assemblePlayDebug`
  (o `assemblePlayRelease` con keystore propio).
- **Rebrand integrado:** el build ya acepta
  `./gradlew assembleRelease -PcustomSuffix="..." -PcustomName="Nombre nuevo"`
  para cambiar el nombre y el applicationId sin tocar código.
- **Primera compilación pesada:** descarga el Gradle, el SDK y las dependencias
  de Maven (incluye jars grandes de Robolectric). En Cuba eso es caro en datos:
  compilar en la VM, nunca en el teléfono.
- **Calidad:** ktlint, lint propio (`lint-rules`), tests unitarios (JUnit 5/6,
  Robolectric, MockK/Mockito) y tests de UI (Espresso). `AGENTS.md` exige test
  de regresión antes del fix y no crear merge commits.

## 2. Arquitectura: dónde vive cada cosa

Módulos Gradle (ver `settings.gradle.kts`):

| Módulo | Papel |
|---|---|
| `:AnkiDroid` | La app: pantallas, revisor, sincronización, importación |
| `:libanki` | Puerto Kotlin de `pylib` (Anki Desktop) + envoltorio del backend Rust |
| `:anki-common` | Tipos comunes entre módulos (rompe dependencias circulares) |
| `:common` / `:common:android` | Utilidades JVM puras / con APIs Android |
| `:compat` | Compatibilidad entre versiones de Android |
| `:api` | API pública (ContentProvider) para que otras apps añadan tarjetas |
| `:feature:browse` | El buscador de tarjetas (Card Browser) |
| `:note-editor` | El editor de notas |
| `:vbpd` | Delegado de ViewBinding (evita leaks) |
| `:widgets` | Widgets de pantalla de inicio |
| `:baselineprofile` | Perfil de arranque (ART precompila al instalar) |
| `:lint-rules`, `:buildSrc` | Reglas de lint y plugins de convención Gradle |

Piezas clave dentro de `:AnkiDroid` (`AnkiDroid/src/main/java/com/ichi2/anki/`):

- **Pantalla principal:** `DeckPicker.kt` (+ `deckpicker/`, `StudyOptionsActivity.kt`).
- **Revisor:** `Reviewer.kt` + `cardviewer/` — la tarjeta se renderiza en un
  **WebView** con plantillas HTML/CSS/JS (`assets/card_template.html`,
  `assets/ankidroid.css`, MathJax en `assets/`). Gestos, sonido, vídeo,
  pizarra (`Whiteboard.kt`), respuesta escrita (`TypeAnswer*.kt`).
- **Colección:** `anki-common/.../CollectionManager.kt` — abre la colección,
  gestiona el backend y la ruta de datos. La colección es un SQLite
  `collection.anki2` en el almacenamiento de la app.
- **Editor de notas:** módulo `:note-editor` + `NoteEditorActivity.kt`;
  incluye grabación de audio en la tarjeta (`InlineAudioRecorderCard.kt`).
- **Importación:** `BackendImporting.kt`, `Import.kt`,
  `pages/AnkiPackageImporterFragment.kt`, `pages/CsvImporter.kt`.
- **Exportación:** `BackendExporting.kt`, `export/ExportDialogFragment.kt`.
- **Sincronización:** `Sync.kt`, `sync/`, `worker/SyncWorker.kt`,
  `worker/SyncMediaWorker.kt`, `SyncActionProvider.kt`. Política de datos
  medidos (`sync/MeteredSyncPolicy.kt`): no sincroniza con datos móviles
  salvo que se permita.
- **Copias de seguridad:** `BackendBackups.kt`, `BackupManager.kt`
  (copias automáticas locales de la colección).
- **TTS (voz):** `AndroidTtsPlayer.kt` (usa `android.speech.tts.TextToSpeech`
  del sistema, varios motores), `cardviewer/TTS.kt` (lee los lados de la
  tarjeta, etiquetas `[tts]`), `TtsVoices.kt`, `JavaScriptTTS.kt`.
- **Multimedia:** `MediaRegistration.kt`, `multimedia/`, recorte de imágenes.
- **Primer arranque:** `IntroductionActivity.kt` +
  `introduction/SetupCollectionFragment.kt` — ofrece "Empezar con colección
  nueva" o "Sincronizar desde AnkiWeb". Es el punto ideal para añadir una
  tercera opción ("Empezar con mi mazo de inglés").
- **Base de datos auxiliar:** `MetaDB.kt` — un SQLite aparte solo para estado
  de widgets/idiomas, no para las tarjetas.
- **Telemetría:** ACRA (reporte de fallos) y Google Analytics
  (`google-analytics-kt`); se puede desactivar/quitar en el fork.

## 3. El algoritmo de repetición

**Es FSRS (Free Spaced Repetition Scheduler, de open-spaced-repetition), no SM-2.**
(La descripción vieja de Play Store aún dice SM-2; el código ya es FSRS.)

- **Dónde está implementado: en Rust, no en Kotlin.** Vive en `rslib` del repo
  `ankitects/anki` (el Anki de escritorio), dentro de su programador
  (`scheduler/fsrs`). AnkiDroid **no contiene ni una línea de Rust**
  (cero archivos `.rs` en el repo).
- **Cómo llega a Android:** el proyecto `ankidroid/Anki-Android-Backend`
  compila ese Rust y lo empaqueta como librerías Android (rsdroid). AnkiDroid
  lo consume como artefacto Maven ya compilado:
  `io.github.david-allison:anki-backend-android`, versión
  `0.1.77-anki26.09.4` (ver `gradle/libs.versions.toml`).
  Opcionalmente, con `local_backend=true` en `local.properties`, se puede
  compilar contra un checkout hermano de Anki-Android-Backend.
- **Lado Kotlin (fino):**
  - `AnkiDroid/.../scheduling/Fsrs.kt` — solo traduce la versión de la
    librería FSRS del backend a un texto visible ("FSRS 4.5 / 5 / 6").
  - `libanki/.../sched/Scheduler.kt` — envoltorio que delega todo al backend:
    `answerCard`, `counts`, `describeNextStates`, `computeOptimalRetentionRaw`,
    `buryCards`, `suspendCards`, etc.
  - Los parámetros FSRS (retención deseada, pesos, pasos de aprendizaje)
    viven en la **configuración del mazo** y los gestiona el backend
    (`DeckConfig.kt`, `Collection.kt`, `Config.fsrsEnabled`).
- **Consecuencia:** cambiar los *parámetros* de FSRS (p. ej. retención deseada
  0,9 para un principiante) es fácil — es configuración del mazo. Cambiar el
  *algoritmo* en sí exigiría bifurcar el Rust de ankitects/anki o de
  Anki-Android-Backend, recompilar las librerías nativas para 4 ABIs y
  publicar los AAR: **no conviene**.

## 4. Modelo de datos

- **Colección local:** un archivo SQLite `collection.anki2` en el directorio
  de la app. El esquema lo posee el backend Rust (en este repo no hay ningún
  `CREATE TABLE` de la colección; solo los de `MetaDB`). Hay un diagrama
  entidad-relación en `docs/anki-entity-relationships.mwb` y `.png`.
- **Tablas principales:** `notes`, `cards`, `revlog` (historial de repasos),
  `graves`, `decks`, `notetypes`, `tags`, `config`. La tabla `col` guarda la
  configuración global en JSON.
- **Nota → tarjetas:** una nota tiene un *tipo de nota* (campos + plantillas).
  Cada plantilla genera una tarjeta (anverso/reverso en HTML+CSS+JS, con
  MathJax y etiquetas de sonido/TTS). Soporta **cloze** (huecos).
- **Clases del modelo en Kotlin** (`libanki/.../libanki/`): `Note.kt`,
  `Card.kt`, `Deck.kt`, `Decks.kt`, `NotetypeJson.kt`, `Notetypes.kt`,
  `Field.kt`, `CardTemplate.kt`, `CardTemplates.kt`, `Collection.kt`,
  `Media.kt`, `Sound.kt`, `Tts.kt`, `Tags.kt`, `Sync.kt`, `Storage.kt`.
- **Importación** (todo pasa por el backend vía protobuf):
  - `.apkg` — zip con `collection.anki21b` (SQLite) + archivos multimedia +
    mapeo de medios. Es el formato para compartir mazos.
  - `.colpkg` — colección completa.
  - **Texto TSV/CSV** — `importCsvRaw` (`BackendImporting.kt` + `pages/CsvImporter.kt`):
    columnas separadas por tabulador o coma que se mapean a los campos de un
    tipo de nota. Es la vía para meter nuestras listas.
  - La app trae `.apkg` de prueba en `AnkiDroid/src/androidTest/assets/` y
    `tools/test-decks/`, pero **ningún mazo preinstalado en `assets/`**.
- **Exportación:** `.apkg`, `.colpkg` y texto, vía `BackendExporting.kt`.

## 5. Qué sería fácil y qué difícil de cambiar (para el uso de Alain)

Ordenado de menor a mayor esfuerzo:

### Fácil (horas, sin tocar el backend)

1. **Renombrar y cambiar el icono** — ya soportado por Gradle
   (`-PcustomSuffix` / `-PcustomName`) + cambiar `applicationId` para que
   conviva con el AnkiDroid original instalado.
2. **Mazo de inglés preinstalado** — meter un `.apkg` nuestro en `assets/` e
   importarlo en el primer arranque: añadir una tercera opción en
   `SetupCollectionFragment.kt` junto a "Empezar" y "Sincronizar desde AnkiWeb".
   El mazo lo generaríamos nosotros (vocabulario de sus guías, preguntas,
   present simple vs continuous).
3. **Importar nuestras listas `.tsv` / `.txt`** — `importCsvRaw` ya existe.
   Solo hay que añadir un botón "Importar mi lista" que lea un TSV incluido
   en la app y lo mapee a un tipo de nota inglés→español.
4. **Interfaz en español** — ya está casi completa: la traducción
   `values-es-rES` tiene 1.172 de 1.190 cadenas (98,5%). Solo faltaría
   revisar las que falten y poner español como idioma por defecto.
5. **Modo simple** — ocultar pantallas avanzadas (mazos filtrados, estadísticas
   a fondo, opciones de programador) con un ajuste "modo sencillo": es solo
   UI, sin tocar la lógica.
6. **Audio "repite después de mí"** — el TTS ya está integrado. Un tipo de
   nota con etiqueta `[tts]` en el campo inglés + auto-reproducción al mostrar
   el anverso es un cambio de plantilla, no de código. La grabación de la voz
   del usuario ya existe en el editor de notas.
7. **Quitar/ocultar AnkiWeb** — la sincronización es opcional (opt-in). Basta
   con ocultar el login y desactivar la sincronización automática en ajustes.
   El backend compila igual sin cuenta. La política de datos medidos ya evita
   gastar datos móviles.
8. **Quitar telemetría** — desactivar ACRA y Google Analytics (ajuste/flag).

### Medio (días)

9. **Ejercicios de formar preguntas** — hay dos vías:
   - *Fácil-media:* tarjetas de **respuesta escrita** (`{{type:Campo}}`,
     `TypeAnswer.kt` ya existe): el usuario escribe la pregunta y se corrige
     contra la respuesta. Sirve tal cual.
   - *Media:* ejercicio de **ordenar palabras** (tocar palabras desordenadas):
     requiere una plantilla HTML+JS propia en `assets/scripts/` y un tipo de
     nota nuevo. No toca el backend, pero hay que diseñar la plantilla.
10. **Ajustes FSRS para principiante** — retención deseada y pasos de
    aprendizaje por defecto en la configuración del mazo preinstalado
    (vía `DeckConfig` / opciones del mazo). Fácil de poner, pero hay que
    probarlo con repasos reales para no dejarlo ni muy fácil ni muy duro.

### Difícil (no conviene)

11. **Cambiar el algoritmo de repaso** — está en Rust (ver §3). Bifurcar el
    backend, recompilar 4 ABIs y publicar AARs propios es mucho trabajo para
    poco beneficio.
12. **Repaso por lecciones / ruta guiada** (en vez de mazos libres) — el
    modelo nota→tarjeta→mazo no está pensado para lecciones secuenciales;
    habría que añadir una capa nueva de "lección" por encima.
13. **Quitar el backend por completo** — imposible sin reescribir la app: todo
    (programar, importar, base de datos) pasa por él.

## 6. Riesgos

1. **Licencia GPLv3 — el mayor riesgo legal, no técnico.** El código lleva
   cabecera `SPDX-License-Identifier: GPL-3.0-or-later` (616 archivos Kotlin
   la llevan) y la licencia completa está en `COPYING`. El fork debe seguir
   siendo GPLv3: si se distribuye el APK (aunque sea gratis, a amigos o por
   un enlace), hay que **ofrecer el código fuente modificado** con los mismos
   derechos, mantener los avisos de copyright y la licencia. Uso privado sin
   distribuir no obliga a nada. El backend Rust de ankitects/anki es AGPLv3,
   pero se consume como librería ya compilada; el fork de AnkiDroid como tal
   sigue bajo GPLv3.
2. **Tamaño y complejidad del repo** — ~300.000 líneas, 13 módulos, build
   moderno (AGP 9.4.1, Gradle 9.8, JDK 21, SDK 37). La primera compilación
   descarga mucho; hay que compilar en la VM, no en el teléfono. Cada cambio
   pequeño compila rápido después, pero entender dónde tocar cada cosa lleva
   tiempo al principio.
3. **Deriva respecto a upstream** — AnkiDroid publica alphas con frecuencia
   (esta es la 2.26.0alpha17). Un fork se aleja de `main` y traer mejoras o
   arreglos de seguridad de upstream se vuelve trabajo de fusión manual.
4. **Quitar AnkiWeb no rompe nada por sí solo** — la sincronización solo se
   ejecuta si hay cuenta configurada. Lo que sí se perdería: la copia en la
   nube y el "descargar en otro teléfono". La copia local automática
   (`BackupManager`) seguiría funcionando; es el respaldo que quedaría.
5. **Cambio de `applicationId`** — la app nueva es otra app para Android:
   nuevo directorio de datos, colección vacía. Si alguien pasa del AnkiDroid
   original al fork, hay que migrar `collection.anki2` + carpeta de medios a
   mano (exportar `.colpkg` e importar, o copiar los archivos).
6. **Dependencias de red en compilación** — Gradle descarga de Google/Maven
   Central/JitPack. Sin red no hay primera compilación; con red lenta, tarda.
   Una vez descargado, el caché de Gradle permite compilar offline.
7. **El backend es una caja negra** — si aparece un bug en el programador, la
   importación o la base de datos, el arreglo vive en otro repo (Rust) y no lo
   podemos tocar desde este fork sin asumir el coste del §5.11.

## 7. Veredicto corto

El fork es viable y el 80% de lo que Alain necesita son cambios **fáciles y
solo-Kotlin**: rebrand, mazo preinstalado, importar TSV, modo simple en
español, TTS para repetir frases, y ocultar AnkiWeb. Lo que NO hay que intentar
es tocar el algoritmo ni el backend Rust. El trabajo real no es programar mucho,
sino **hacer buen contenido**: el mazo de inglés con sus puntos flojos (formar
preguntas, present simple vs continuous, vocabulario de las guías) y las
plantillas de ejercicios. Empezar por ahí, con el AnkiDroid original instalado,
y bifurcar solo cuando el contenido esté probado con repasos reales.
