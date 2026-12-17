# Informe de auditoría profunda — Portafolio Amelie Handicrafts

Fecha del informe: 17 de diciembre de 2026. Commit auditado: `f10c9fe`. Catálogo auditado: 96 piezas.

## 1. Alcance y método

Auditoría hecha con 60 agentes: 40 exploradores, 1 clasificador, 14 verificadores adversariales, 4 priorizadores (hacer ya, planificar, vigilar, no hacer) y 1 redactor final. Los exploradores produjeron 233 hallazgos brutos; el clasificador los deduplicó por causa raíz —conservando la mejor evidencia de cada grupo— en 112 hallazgos numerados, agrupados en 14 lotes temáticos. Cada lote fue verificado adversarialmente contra el código del repo en el commit `f10c9fe` y, cuando era posible sin mutar producción, contra el sitio vivo (curl, simulación exacta de funciones sobre `datos.json`, medición con Chromium headless a 360×640 y recálculo WCAG).

**Qué se cubrió:** seguridad del panel y de los Workers (XSS, proxy de fotos, buscador por significado, telemetría), base de datos Supabase en lo observable desde git y con sonda anónima (RLS, admins, moderación, filtro, sesiones), compartir/SEO (tarjeta OG, páginas `/pieza/`, sitemap, soft-404), visor y hero, buscador por palabras y orden del catálogo, arranque y eventos, panel de productos, privacidad y medición (Facebook/WhatsApp/grupo), fotos/service worker/rendimiento, generación y despliegue (CI, Workers, espejo GitHub Pages), accesibilidad (teclado, foco, contraste), cabecera móvil y conversión (estado/plazo, tamaño, FAQ, descripciones, prueba social).

**Qué no se cubrió o no se pudo cerrar:** el esquema real de Supabase (RLS, triggers, grants, CHECK, FK) no está versionado en el repo (#7), así que 9 hallazgos que dependen de él quedaron inciertos y no se probaron mutando producción (sin inyectar payloads contra el admin, sin crear cuentas de prueba, sin borrar admins reales, sin comentar en eventos cerrados). No se probó en teléfono real. No se implementó ningún arreglo: este informe solo audita y prioriza. Las decisiones vigentes se respetaron como límites, no como hallazgos: precios solo por chat, recogida solo en el parque Calixto García, telemetría sin contraseña, enlaces de WhatsApp/grupo directos sin contador, buscador por significado sin conectar hasta el sí pendiente, cuentas solo con Google, insignia manual y todas las piezas de una vez sin paginación.

**Cómo leerlo:** «Hacer ya» son confirmados de impacto alto y arreglo pequeño, ordenados por impacto × riesgo × exposición / esfuerzo. «Planificar» necesita decisión de Alain, datos de Amelia o trabajo mayor. «Vigilar» recoge inciertos y riesgos con caducidad o disparador. «No hacer» recoge lo prohibido por decisión vigente, lo que exige verificar antes y los sub-reclamos refutados. El detalle de cada hallazgo confirmado (evidencia, escenario, arreglo mínimo y comprobación) está en el anexo, §8.

## 2. Resumen en 10 líneas

1. El catálogo vende, pero la puerta está floja: el buscador da 0 en champiñón, muñecos, carteras, abeja, tortuga y pez (#53).
2. Hay un XSS almacenado sin cuenta contra la sesión admin del panel, vía buscador/`utm_source` y sin CSP (#1).
3. Dos Workers abiertos queman cuota: `amelies-fotos` transforma cualquier `src` (#5) y la tarjeta OG da 429 a la segunda petición y cachea el error como jpeg un día (#37).
4. Si Supabase se cuelga, no hay catálogo ni controles aunque `datos.json` ya llegó; y offline el catálogo queda sin fotos pese a prometerlo el service worker (#57, #79, #80).
5. Vaciar la lista de palabras del filtro deja a todo admin fuera del panel sin forma de reponerla (#13).
6. Se publican 20 posts al día en Facebook sin saber qué grupo trae gente: solo `utm_source=facebook`, sin campaña por grupo (#74).
7. Por teclado el visor es inalcanzable, el modal no gestiona el foco y los CTA principales no cumplen contraste AA (#96, #97, #98).
8. El esquema de Supabase no está versionado ni hay backup restaurable: eso bloquea cerrar 9 inciertos y arriesga pérdida irreversible (#7, #11).
9. SEO/compartir está a medias: sitemap de 1 URL, 96 páginas `/pieza/` no indexables y soft-404 (#42, #41).
10. Nada de esto exige rehacer el sitio: 11 arreglos pequeños y confirmados atacan lo peor; el resto es decisión, datos de Amelia o trabajo programable.

## 3. Hacer ya

Confirmados de impacto alto y arreglo pequeño, ordenados por impacto × riesgo × exposición / esfuerzo. Ningún incierto entra aquí. Fuera de esta lista pese a ser alta confirmada: #42 (sitemap de 1 URL y páginas `/pieza/` no indexables), porque el arreglo real —páginas de pieza con contenido y enlaces internos— no es pequeño; generar el sitemap con las 96 URL sin eso no indexa nada. Queda para planificar.

### 1. #1 — XSS almacenado en Estadísticas del panel
- **Escenario:** alta, esfuerzo XS. Exposición máxima: sin cuenta, vía buscador/`utm_source`, contra la sesión admin en `localStorage` y sin CSP.
- **Evidencia:** `panel.html:1029` `texto()` solo hace `String(t)`; `tabla()`/`barras()` (`panel.html:1030-1052`) concatenan y se asignan a `innerHTML` (`panel.html:1066-1100`, ideas `1189-1191`). Fuentes sin cuenta: término del buscador (`app.js:1303-1309`) y `utm_source` solo con `toLowerCase().slice(0,30)` (`app.js:46-49`), frente a `utm_campaign` que sí sanea. La sesión con refresh vive en `localStorage amelies-sesion` (`panel.html:357-365`); sin CSP en `/panel`.
- **Arreglo mínimo:** Escapar `&<>"'` en `texto()` de `panel.html` y en toda concatenación a `innerHTML` de Estadísticas, sanear `utm_source` como `utm_campaign` en `app.js`.
- **Comprobación:** Una búsqueda de prueba con `<b>` se pinta literal, no ejecutada.

### 2. #5 — `amelies-fotos` proxy abierto
- **Escenario:** alta, XS. Probado en vivo: `src` externo transformado, `w` sin clamp, sin `src` 500; agotar Images degrada las fotos de todo el catálogo.
- **Evidencia:** `herramientas/workers/amelies-fotos.js:10-19` sin allowlist; curl con `src` externo devuelve 200 transformado; `w=abc` devuelve 200 sin clamp, 640×640 según el verificador; sin `src`, 500 error 1101. Quema las 5.000 transformaciones únicas/mes de Images.
- **Arreglo mínimo:** En el Worker, allowlist de host (bucket Supabase + pages.dev), `w` solo en {200, 400, 1000}, 400 si falta `src` y 403 si el host no está permitido.
- **Comprobación:** Probar los tres casos con curl.

### 3. #37 — Tarjeta OG: 429 en la 2ª petición y error cacheado como jpeg 1 día
- **Escenario:** alta, S. Ya reproducido en vivo: compartir dos veces seguidas rompe la vista previa.
- **Evidencia:** `herramientas/workers/amelies-tarjetas.js:34-46` genera captura Browser Run en cada petición y fija `image/jpeg` + `max-age=86400` sin mirar status; curl: 1ª 200 jpeg 1200×630, repetición inmediata 429 JSON con `Content-Type: image/jpeg` y caché de un día, sin `cf-cache-status`; `nombre`/`foto` arbitrarios permiten quemar cuota.
- **Arreglo mínimo:** Cache API por slug en `amelies-tarjetas`, en fallo de Browser Run responder `no-store` sin forzar `image/jpeg` y con respaldo a la foto original, y aceptar solo slugs del catálogo.
- **Comprobación:** Dos peticiones seguidas del mismo slug.

### 4. #57 — Catálogo y controles muertos si Supabase se cuelga
- **Escenario:** alta, S en su versión mínima. `datos.json` ya llegó pero lupa/buscador/filtros esperan en serie y `supaFetch` no tiene timeout.
- **Evidencia:** listeners de lupa/buscador/orden y observador del flotante se atan dentro del `.then` final tras `fetch(datos.json)` y `cargarProductosPanel()` (`app.js:1248-1301`); `supaFetch` sin `AbortController` (`app.js:627-639`), si Supabase se cuelga la cadena nunca resuelve aunque datos.json ya llegó.
- **Arreglo mínimo:** `AbortController` con timeout (~8 s) en `supaFetch` de `app.js` y atar la lupa al arrancar; pintar rejilla/filtros con datos locales y fusionar productos del panel al llegar.
- **Comprobación:** Bloqueando Supabase, el catálogo local debe verse y buscarse.

### 5. #53 — Buscador da 0 en palabras naturales
- **Escenario:** alta, S. champiñón/muñecos/carteras/abeja/tortuga/pez = 0, gatos/hongos = 1 de varios: es la puerta de compra.
- **Evidencia:** simulación de `app.js:280-305` sobre datos.json (96 piezas): champiñón=0, muñecos=0, carteras=0, abeja=0, tortuga=0, pez=0, gatos=1, hongos=1; el plural solo quita `-s` final y nunca normaliza la clave de sinónimos; destino `honguitos` (`app.js:288`) ya no existe tras unificar galerías.
- **Arreglo mínimo:** Normalizar cada palabra antes de sinónimos (quitar -es/-s y diminutivos a raíz), corregir el destino muerto `honguitos` y añadir sinónimos en forma normalizada.
- **Comprobación:** Re-correr la simulación sobre `datos.json` con esa lista de palabras como test.

### 6. #13 — Vaciar `palabras_filtro` bloquea a todo admin
- **Escenario:** alta, XS. `comprobarAdmin` exige filas en esa tabla y el panel permite borrarlas todas: nadie vuelve a entrar a reponer una.
- **Evidencia:** `panel.html:443-448` devuelve `filas.length>0` sobre `palabras_filtro?limit=1`; `pintarFiltro` permite borrar cada palabra y contempla «La lista está vacía»; al recargar, ningún admin entra a reponer una palabra.
- **Arreglo mínimo:** Comprobar admin contra la tabla `admins` por correo de sesión (o RPC `es_admin()`) y, como cinturón, impedir borrar la última palabra.
- **Comprobación:** Vaciar la lista en un entorno de prueba y reentrar.

### 7. #74 — Atribución por grupo de Facebook invisible
- **Escenario:** alta, S, parte fuera del repo. 20 posts/día solo con `utm_source=facebook`: no se sabe qué grupo trae gente ni ventas.
- **Evidencia:** los 20 posts/día usan solo `?utm_source=facebook` sin `utm_campaign` por grupo aunque `app.js:47-52` ya lo parsea; el origen no se guarda entre visitas (solo `amelies-vid`) y los enlaces de WhatsApp/compartir pierden la campaign; el enlace al grupo va primero y directo sin conteo ni registro de miembros antes/después.
- **Arreglo mínimo:** Generar `utm_campaign=<slug-grupo>` desde la BD de grupos en la plantilla de publicación y guardar el primer origen en `localStorage` en `app.js` para que sobreviva entre visitas.
- **Comprobación:** En `/resumen` aparecen campañas por grupo tras la primera tanda.

### 8. #80 — Service worker: network-first sin timeout y fotos nunca cacheadas (#80 + #79)
- **Escenario:** ambas alta, S en una sola pasada. Red lenta = página en blanco pese a tener copia; offline = catálogo sin imágenes pese a prometerlo el comentario.
- **Evidencia:** `sw.js:38-45` fetch `no-store` para index/app.js/estilos/datos sin `AbortController`; la copia solo se usa en el catch, si la petición rechaza, no si tarda.
- **Arreglo mínimo:** Timeout corto (2–4 s) sirviendo caché si vence, runtime-cache con tope para el origen de fotos y subir la versión de `CACHE`.
- **Comprobación:** Probar offline y con red estrangulada en Chromium.

### 9. #96 — Visor inalcanzable por teclado
- **Escenario:** alta, XS–S. Tarjeta, hero y preview son `figure`/`img`/`p` con click, sin `tabindex`/`role`/`keydown`.
- **Evidencia:** `app.js:442` tarjeta `<figure>` con click, `app.js:202` img del hero con click y `app.js:422` preview `<p>` con click, sin tabindex/role/keydown; solo quedan alcanzables corazón/comentar/compartir/WA.
- **Arreglo mínimo:** Semántica real (enlace o botón) o `tabindex=0` + `role=button` + Enter/Espacio en los tres puntos.
- **Comprobación:** Recorrer el catálogo solo con Tab y abrir una pieza.

### 10. #98 — Contraste insuficiente
- **Escenario:** alta, XS, requiere OK de marca. Blanco/#25d366 = 1,98, blanco/#d96a8b = 3,29, #c24e74/#fdeef3 = 4,03 frente a AA 4,5 en texto de 13,5–15 px: afecta a los CTA principales.
- **Evidencia:** cálculo WCAG propio: blanco/#25d366=1.98:1, blanco/#d96a8b=3.29:1 en texto de 13.5-15 px, #c24e74 sobre rosa suave 4.03:1; mínimo AA texto normal 4.5:1 (`estilos.css:3,12,31,42,45,171,198,213`).
- **Arreglo mínimo:** Oscurecer los tres colores hasta ≥4,5 (texto blanco sobre verde/rosa más oscuros).
- **Comprobación:** Re-medir con la fórmula WCAG antes de desplegar.

### 11. #97 — Modal sin gestión de foco y enlace WhatsApp invisible enfocable
- **Escenario:** alta, S. `aria-modal` sin mover/atrapar/restaurar foco; `.wa-flotante` con `opacity:0` sigue en el orden Tab.
- **Evidencia:** `index.html:217,243` role=dialog aria-modal pero `abrirVisor`/`abrirCuenta` no hacen focus/trap/restore; `.wa-flotante` con `opacity:0` sin visibility/hidden/tabindex (`estilos.css:275-284`) recibe Tab y se anuncia duplicado.
- **Arreglo mínimo:** `visibility:hidden` (o `tabindex=-1`) cuando el flotante está oculto —eso es XS— y en `abrirVisor`/`abrirCuenta` guardar el foco previo, enfocar el primer control, atrapar Tab y restaurar al cerrar.
- **Comprobación:** Probar el ciclo completo solo con teclado.

## 4. Planificar

Solo confirmados que necesitan decisión de Alain, datos de Amelia o trabajo mayor. Excluidos los inciertos (2, 8, 9, 14, 22, 23, 27, 28, 93) y los arreglos rápidos de «hacer ya». Criterio: impacto × riesgo × exposición / esfuerzo.

## P1 — Decidir ya porque bloquea trabajo mayor o hay riesgo latente alto

1. **#7 + #11 Esquema Supabase versionado y backup restaurable** — media/media, esfuerzo alto, riesgo irreversible. Sin .sql/RLS en git y sin backup: un borrado o pausa/borrado del proyecto pierde comentarios, likes, admins, eventos y fotos del panel; además bloquea verificar #8/#9 (inciertos). Siguiente paso: Alain autoriza exportar esquema+datos con secreto fuera del repo público y guardar copia privada; Muse exporta, versiona solo el esquema sanitizado y prueba restauración en proyecto desechable antes de tocar políticas.
2. **#42 + #38 + #41 SEO/compartir por pieza: ¿páginas de producto reales o solo tarjeta para compartir?** — alta/media/media, esfuerzo alto. 96 /pieza/ con refresh no indexan, sitemap de 1 URL, piezas del panel con OG genérico y soft-404. Siguiente paso: Alain decide objetivo (captar Google vs solo Facebook/WhatsApp); si Google, generar página real por pieza con enlace <a> en tarjeta y sitemap completo; si no, noindex+canonical honesto y OG por slug para panel. No hacer ambas a medias.
3. **#37 Tarjetas OG con caché y respaldo** — alta, esfuerzo medio-alto. 2ª petición 429 y error cacheado como jpeg 1 día: compartir en tanda de Facebook puede quemar cuota y fijar tarjeta rota. Siguiente paso: diseñar caché por slug (Cache API/R2) + respaldo a foto original y no-store en error; limitar nombre/foto a piezas del catálogo. Decisión: ¿R2 (puede pedir método de pago) o solo Cache API?
4. **#57 + #60 + #95 Desacoplar arranque y unificar módulo Supabase/sesión** — alta/media/media, esfuerzo alto. Si Supabase cuelga, no hay catálogo, buscador ni eventos pese a datos.json; supaFetch/sesión/constantes ya divergieron. Siguiente paso: contrato único (timeout, forma de sesión, constantes) y pintar catálogo/eventos en paralelo con datos locales; fusionar panel después. Es el refactor que abarata #19/#21/#60.
5. **#79 + #80 + #81 + #82 Estrategia offline del service worker** — alta/alta/media/media, esfuerzo alto. Offline sin fotos y red lenta = blanco pese a caché; tocar SW mal deja versión vieja pegada. Siguiente paso: Alain decide promesa offline real (catálogo con fotos sin red sí/no y cuánto peso); implementar runtime-cache de fotos con tope, timeout 2-4 s/stale-while-revalidate, ignoreSearch y versión por hash, con prueba de actualización.
6. **#96 + #97 + #98 Accesibilidad estructural: teclado, foco y contraste** — alta×3, esfuerzo medio-alto. Visor inalcanzable por teclado, foco no atrapado/restaurado, enlace invisible enfocable, WhatsApp 1.98:1 y rosa 3.29:1. Siguiente paso: Alain/Amelia aprueban oscurecer rosa y verde de botones (toca marca); Muse convierte tarjetas/hero a enlace/botón real, focus trap y restauración, y verifica con teclado.
7. **#74 + #75 + #73 Medición de Facebook y embudo del grupo** — alta/media/media, esfuerzo medio, necesita decisión de proceso. 20 posts/día sin campaign por grupo, origen no persiste, grupo directo inmedible y grupoToques=0: se publica a ciegas. Siguiente paso: Alain aprueba generar utm_campaign=<grupo> desde la BD de grupos (sin tocar el enlace directo de WhatsApp, decisión vigente) y anotar miembros antes/después por tanda; rediseñar embudo como ramas paralelas y mover enlace al grupo tras Novedades/cabecera.
8. **#69 + #70 + #71 + #76 Privacidad y telemetría pública** — media×3/baja, esfuerzo medio, decisión del dueño. /resumen público con celdas n=1 y búsquedas literales, política que dice «anónimo» con vid persistente, borrado por WhatsApp sin titularidad. Sin contraseña (decisión vigente). Siguiente paso: Alain elige reducir datos (suprimir n<5, sin búsquedas literales ni pantalla exacta, endpoint /ranking ligero) o reescribir política enumerando campos/procesadores/retención; definir borrado desde correo/sesión con plazo y alcance.
9. **#24 Sesión del panel persistente en localStorage** — media, esfuerzo medio, decisión seguridad/comodidad. Teléfono compartido/robado = acceso total sin reautenticar. Siguiente paso: Alain/Amelia deciden caducidad local corta del panel y/o reautenticación solo para Acceso y borrados, sin cerrar la sesión normal de la tienda.
10. **#53 + #54 + #55 + #111 Buscador por palabras y etiquetas de ocasión** — alta/media/baja/media, esfuerzo medio-alto. champiñón/muñecos/carteras/abeja=0, «rosas» devuelve gatos primero, «regalo cumpleaños/novia»=0. Siguiente paso: Alain aprueba taxonomía de etiquetas (ocasión/destinatario) y lista de sinónimos; Muse normaliza plural/diminutivo, puntúa título>categoría>descripción, incluye slug/galería y añade casos de prueba con las consultas que hoy dan 0. No conectar el buscador por significado sin su sí (#4/#94 quedan en seguridad/límites).

## P2 — Trabajo mayor programable sin esperar datos externos

11. **#91 + #92 + #89 + #90 Puerta CI, workers versionados y dist único** — media×4, esfuerzo alto. Se despliega sin tests, amelies-eventos sin código, faltan robots/sitemap/favicon en Cloudflare y GitHub Pages deja panel/datos vivos. Siguiente paso: script de build por allowlist + _headers, node --check/JSON/generar en seco con diff, smoke post-despliegue y wrangler por worker; decidir si GitHub solo redirige.
12. **#19 + #20 + #21 Renovación de sesión y pestañas** — media/baja/baja, esfuerzo medio. Tras 1 h todo falla pareciendo logueado; fallo transitorio borra sesión; logout no se refleja. Siguiente paso: tras #95, refresh programado + reintento único ante 401, borrar solo ante invalid_grant y coordinar con Web Locks/storage.
13. **#10 Moderación más allá de 300** — media, esfuerzo medio. Flood o crecimiento deja revisión antigua invisible y total clavado. Siguiente paso: consultas por estado con paginación y conteo exacto en servidor; valorar límite por autor.
14. **#25 Respuestas huérfanas al ocultar raíz** — media, esfuerzo medio, decisión de moderación. Siguiente paso: Alain/Amelia eligen placeholder «no disponible» con respuestas visibles o cascada de estado; panel selecciona respuesta_a y muestra padre.
15. **#63 + #61 + #62 Eventos con borrador, enlace propio y estado vivo** — baja/media/baja, esfuerzo medio. Crear publica abierto al instante, sin cupo/fecha, sin compartir ni OG, estado congelado. Siguiente paso: Alain define flujo de Amelia (borrador→abrir, cupo/fecha opcionales); implementar ?evento=slug, compartir/OG y reconsulta al volver a la pestaña y antes de comentar.
16. **#67 + #68 Instagram en piezas del panel y tarjeta** — media/media, esfuerzo medio. Panel sin campo video; 19/96 enlazadas solo por contenido.json e invisibles en tarjeta. Siguiente paso: campo URL en formulario + distintivo en tarjeta + telemetría instagram por pieza; pasada de enlace solo donde exista post real.
17. **#6 + #56 «Más pedido» manipulable y sin señal** — media/media, esfuerzo medio, decisión de honestidad comercial. Dos POST forjados crean la etiqueta; hoy máx wa=1 y chip inalcanzable. Siguiente paso: Alain decide retirar/renombrar a «Más vistos» hasta tener señal; Worker con lista blanca tipo/categoría/pieza y límite por IP, ranking por slug.
18. **#45 + #59 + #36 Hero, orden del catálogo y repintados** — media×3, esfuerzo medio, decisión comercial. Hero rota las 96, 50 llaveros tapan la cola, repintado completo en cada tecla. Siguiente paso: Alain/Amelia eligen destacadas reales y si subdividir llaveros o reordenar categorías; pool corto con título, chip Nuevo con caducidad, debounce y chip sin repintar todo.
19. **#77 + #85 + #12 Caché de fotos, cuota Workers y fallback local** — media/baja/media, esfuerzo medio. Cada vista re-transforma, ~193 peticiones por recorrido completo y pausa de Supabase deja sin fotos pese a copia local. Siguiente paso: Cache API src+w+formato con immutable, agrupar track vista y segundo onerror a fotos/ local; medir cuota antes/después.
20. **#99 + #102 + #107 Carruseles, cabecera móvil y botón WA del visor** — media×3, esfuerzo medio. Carruseles sin pausa al foco, cabecera 109 px sin menú y WA cortado a 360×640 con foto retrato. Siguiente paso: pausa focusin/hover/touch y reduced-motion en vivo; cabecera compacta con menú o scroll-margin correcto; visor con CTA fijo visible sin tapar contenido.
21. **#15 + #17 Alta de admin e insignia identificable** — media/baja, esfuerzo bajo-medio, decisión de proceso. Typo concede acceso completo; insignia solo por @usuario. Siguiente paso: confirmación con correo completo, estado pendiente de primer acceso y mostrar email junto a @usuario.

## P3 — Depende de datos reales de Amelia/Alain (no inventar)

22. **#104 + #106 Estado/plazo y tamaño por pieza** — media/media. 96 sin estado/plazo y tamaño vacío en 96/96 pese a FAQ que liga precio a tamaño. Siguiente paso: Amelia entrega medidas reales y criterio disponible/por encargo/plazo por categoría o pieza; solo entonces campo y pintado. Sin datos, no rellenar.
23. **#105 FAQ y mensaje de WhatsApp completos** — media. Solo pregunta precio; sin pago/anticipo ni punto concreto en el parque. Siguiente paso: Alain/Amelia fijan anticipo, forma de pago, punto exacto y ventana de recogida; reescribir FAQ y plantilla WA calificando fecha/personalización sin publicar precios.
24. **#109 + #108 + #110 Descripciones y textos** — media/baja/baja, esfuerzo editorial alto. Aretes describen el fondo («tarjeta kraft» 8/12), erratas vivas, contradicciones «no hay dos iguales» vs «te tejo una igual», «87 piezas» estático. Siguiente paso: pasada editorial por categorías con voz aprobada por Amelia, empezando aretes; conteo dinámico y metas que nombren las 8 categorías.
25. **#112 Prueba social real** — media. 1 comentario y 10 likes n=1, sin testimonios. Siguiente paso: pedir permiso a clientas reales y publicar solo entregas/testimonios verificables; nada de cuentas ni comentarios falsos.

## Orden sugerido de ejecución
Primero decisiones P1 1-10 en una sola tanda de preguntas a Alain; en paralelo programar P2 11-13 (infra/sesión/moderación) porque abaratan el resto; P3 entra cuando Amelia entregue medidas, plazos y textos.

## 5. Vigilar

Regla: ningún incierto entra en «hacer ya/planificar». Los inciertos solo se vigilan y se retestan; si el retest los confirma, pasan a planificación con la severidad indicada. Los confirmados con caducidad se ordenan por fecha o umbral en que dejan de ser latentes.

### A. Inciertos: qué vigilar y cuándo retestar

**Pieza clave (resuelve 7 de 9 inciertos de una vez) — #7 confirmado/media: RLS/triggers/grants no versionados.** Sin `schema.sql` no se puede cerrar ningún incierto de BD. Siguiente paso: exportar solo el esquema (tablas, RLS, grants por columna, vistas `conteos_*`, triggers, CHECK, unique) a `supabase/schema.sql` en el repo, sin datos, y retestar #2, #8, #9, #14, #22, #23, #27 y #28 leyendo ese archivo, sin tocar producción. Caducidad: antes de difundir cuentas/comentarios o del próximo evento.

1. **#8 incierto/alta — perfiles: `es_taller`/email/usuario con HTML al insertar.** Vigilar perfiles nuevos con insignia que nadie asignó y @usuarios con caracteres raros. Retestar en `schema.sql` (grants INSERT/UPDATE solo en id/usuario, trigger `es_taller=false`, CHECK) y, si no consta, con cuenta Google de prueba propia y borrado posterior. Cuándo: ya; antes de promocionar el registro. Si confirma: alta inmediata (insignia falsa + posible XSS en panel, enlaza #2).
2. **#2 incierto/media (alta si no hay CHECK) — XSS en `pintarResumen` vía `me_gusta.pieza`/@usuario/evento.** Vigilar piezas con me gusta fuera del catálogo (ya hay 107 frente a 96 en telemetría), @usuarios extraños y títulos de evento editados. Retestar el CHECK en `schema.sql`; sin CHECK, POST de marcador inocuo con cuenta de prueba y borrado posterior, sin payload contra el admin. Cuándo: junto a #8. El escapado en panel no espera a este retest, porque #1 ya está confirmado.
3. **#9 incierto/media — comentarios: estado, evento cerrado y `respuesta_a` solo ocultos en cliente.** Vigilar comentarios en eventos cerrados, respuestas de otra pieza/evento y comentarios públicos con palabras del filtro. Retestar trigger/RLS en `schema.sql` y prueba controlada en evento de prueba cerrado. Cuándo: antes de abrir el próximo evento. Si confirma: media-alta.
4. **#22 incierto/media — like/comentar sin crear @usuario («alguien»).** Vigilar likes/comentarios sin perfil. Retestar RLS/FK en `schema.sql` o cuenta de prueba sin perfil, en la misma sesión que #8/#9.
5. **#14 incierto/media — guardia de último admin solo en cliente.** Vigilar el número de admins; nunca quitar admins en dos pestañas a la vez hasta retestar. Retestar solo en `schema.sql` (trigger/RPC); no probar borrando admins reales. Cuándo: antes de la próxima alta/baja de admin.
6. **#27 + #28 incierto/baja — filtro por subcadena y comentario retenido pintado como publicado.** Vigilar falsos positivos, conteos que bajan al recargar y quejas de «mi comentario desapareció». Retestar el trigger en `schema.sql` (¿subcadena o palabra completa? ¿normaliza acentos?) y prueba con «computadora» en pieza de prueba. Cuándo: junto a #9 y antes de ampliar la lista del filtro.
7. **#23 incierto/baja — sin @usuarios reservados (@amelie/@taller/@admin).** Vigilar registros con nombres de marca y variantes. Retestar la constraint en `schema.sql`; no registrar @amelie real para probar. Cuándo: antes de difundir cuentas; el coste de que alguien lo ocupe primero es permanente.
8. **#93 incierto/baja (alta si falla) — keepalive: GitHub desactiva schedules tras 60 días sin actividad, sin run rojo.** Vigilar última actividad del repo, workflow enabled, runs diarios y avisos de pausa de Supabase. Retestar en Cloudflare que `amelies-eventos` tiene cron y dispara; anotar fecha límite = última actividad + 60 días, con aviso a los 45. Cuándo: esta semana y luego mensual.

### B. Confirmados con caducidad o umbral: vigilar el gatillo

**Se pierde cada día y no se recupera:**

9. **#74 confirmado/alta — atribución Facebook.** Cada tanda de 20 posts/día sin `utm_campaign` es atribución perdida para siempre. Generar la campaña por grupo antes de la próxima tanda y anotar miembros antes/después; señal: `/resumen` separa orígenes por grupo.
10. **#11 confirmado/media — sin backup.** Hoy datos sociales mínimos y catálogo en git, pero cada foto de panel, comentario y like aumenta la pérdida potencial. Export semanal fuera de Supabase + prueba de restauración; gatillo duro: antes de activar la primera pieza del panel el backup ya debe existir.
11. **#69/#70 confirmado/media — `/resumen` público y privacidad.** El histórico literal crece con cada visita y lo publicado no se «despublica». Vigilar tamaño (16.233 B hoy) y celdas n=1; suprimir n<5 y literales sin contraseña. Retestar con curl tras el arreglo y mensual.
12. **#6/#56 confirmado/media — telemetría forjable y «Más pedido».** Con tráfico real, dos POST forjados crean la etiqueta; hoy máx. wa=1. Limpiar filas de prueba antes de que se mezclen con datos reales; retestar semanal hasta tener lista blanca en el Worker.

**Cuotas que se agotan:**

13. **#5 confirmado/alta + #77/#85 — proxy de fotos y cuotas.** Vigilar consumo Images (5.000/mes) y Workers (100k/día ≈ 518 recorridos completos). Retestar `src` externo (debe dar 403) y `w=abc` (400) tras la allowlist.
14. **#37 confirmado/alta — tarjeta OG.** Cada compartido repetido puede servir la tarjeta rota un día entero. Retestar: dos peticiones seguidas al mismo slug = 200+200 desde caché; fallo = `no-store`, nunca jpeg cacheado.
15. **#4 confirmado/media + #94/baja — `/indexar` público e índice desfasado (101 frente a 96).** Latente mientras el buscador por significado no esté conectado. Gatillo: prohibido conectar sin secreto en `/indexar`, reindexado con borrado de huérfanos, umbral ~0,45 y límites q/n. Retestar: POST `/indexar` sin secreto = 401/403 (hoy 200).
16. **#45/#83/#50 confirmado/media-baja — hero y precargas.** Vigilar datos móviles de visitantes de Facebook; si crece el catálogo, el pool crece con él. Retestar MB/min en pestaña visible tras limitar pool/pausas.

**Umbrales de volumen (hoy lejos):**

17. **#10 confirmado/media — moderación ciega tras 300 comentarios (hoy 1) y 30 públicos.** Aviso a 100; arreglo antes de 250 o ante el primer flood.
18. **#38/#67/#68 confirmado/media — piezas del panel (hoy 0 activas).** Gatillo exacto: activar la primera pieza del panel. Antes: OG por slug, campo video y distintivo en tarjeta.
19. **#36/#59/#104/#106 confirmado/media — repintado, cola tras 50 llaveros, sin estado/tamaño (0/96).** Vigilar nº de piezas y posiciones 84–96; al superar ~120 piezas, revisar orden/hero/novedades. Tamaño/estado solo con datos reales de Amelia.
20. **#76/#73/#75 confirmado/baja-media — `/resumen` completo en cada visita, embudo sin entrada, grupo a 0 toques.** Retestar mensual con curl y conteo de toques.

**Gatillos de un solo evento (vigilar antes de tocar):**

21. **#13 confirmado/alta — vaciar `palabras_filtro`.** Hasta arreglar `comprobarAdmin`, nunca dejar la lista a cero ni recargar el panel tras vaciarla. Ante duda, no dar por hecho ningún cambio del panel sin recargar y ver el estado real (#18).
22. **#15/#17 confirmado/media-baja — alta de admin e insignia.** Confirmar el correo completo carácter a carácter antes de enviar.
23. **#19/#20/#21/#24 confirmado/media-baja — sesión.** Panel abierto más de 1 h, teléfono compartido, dos pestañas. Errores genéricos tras una hora = recargar antes de diagnosticar otra cosa.
24. **#64/#65/#66 confirmado/baja — slug reutilizado, foto huérfana, categoría nueva.** No reutilizar slugs borrados; tras cada borrado, comprobar comentarios/me_gusta del slug.
25. **#61/#62/#63 confirmado/media-baja — eventos.** Crear el evento solo cuando esté listo para verse; retestar cerrando con la web abierta en otra pestaña.
26. **#89/#90/#91/#92/#82 confirmado/media — despliegue manual y deriva repo/producción.** Tras cada despliegue, smoke de `/`, `datos.json`, `/pieza/<slug>`, `/robots.txt`, `/sitemap.xml` y worker de fotos con hashes; versionar los 4 workers con wrangler.
27. **#41/#42/#43 confirmado/media-alta-baja — SEO.** El tiempo de indexación no se recupera. Decidir página de pieza con contenido real o noindex+canonical si solo es para compartir, no ambas a medias.
28. **#12/#57/#60/#79/#80 confirmado/media-alta — Supabase y offline.** Vigilar keepalive diario en verde; retestar simulando Supabase colgado y offline con caché, no solo con rechazo rápido.

### C. Calendario de retest mínimo

- **Ya (una sesión):** exportar `schema.sql` (#7) y cerrar #8, #2, #14, #23; si hace falta, cuenta de prueba única para #9, #22, #27, #28. Verificar cron de Cloudflare y fecha límite de 60 días (#93). Añadir `utm_campaign` antes de la próxima tanda (#74).
- **Antes de cada gatillo:** abrir evento (#9, #61–63), añadir admin (#14, #15), tocar filtro (#13), activar pieza del panel (backup previo #11, #38, #67), conectar buscador (#4, #94), borrar/recrear producto (#64).
- **Semanal:** `/resumen` (piezas fuera de catálogo, wa máx., celdas n=1, tamaño), comentarios totales frente a 300, keepalive en verde, perfiles/insignias nuevas.
- **Mensual:** cuotas Images/Workers/Browser Run (#5, #37, #85), backup restaurado de prueba (#11), smoke post-despliegue y deriva repo/producción (#89–92), sitemap/indexación (#42).
- **Al primer síntoma:** 429 en tarjeta/fotos, admin que no entra, comentario que desaparece, insignia no asignada o sesión que falla tras 1 h → retestar el punto concreto antes de seguir operando a ciegas.

## 6. No hacer / descartados, con motivo

Los 14 verificadores no descartaron ningún hallazgo completo (0 descartados). «No hacer» aquí significa: (A) prohibido por decisión vigente, (B) no implementar hasta verificar, (C) falso positivo o sub-reclamo muerto, (D) confirmado pero aparcado hasta un disparador concreto. Ningún incierto va a «hacer ya/planificar».

### A. No tocar — decisiones vigentes

1. **Precios en catálogo/tarjeta/visor/colecciones** — el precio sigue por chat; en #105 solo plantilla de WhatsApp y en #111 etiquetas de ocasión sin precios.
2. **Envíos a domicilio** — #105 solo permite precisar el punto de encuentro en el parque Calixto García; nada de zonas ni tarifas.
3. **Contraseña para telemetría/`/resumen`** — descartado por orden del dueño; #69 se arregla suprimiendo celdas n<5 y detalle literal, sin auth.
4. **Contador/redirección en enlaces de WhatsApp y del grupo** — enlaces directos; #74/#75 se miden con `utm_campaign` por grupo + conteo manual de miembros. El enlace del grupo sigue visible y primero en posts de Facebook (sin precios, sin nombre, sin parque en esos posts).
5. **Conectar el buscador por significado** — #4 y #94 solo autorizan cerrar `/indexar` y poner límites; conectar espera el sí pendiente.
6. **Lista corta/favoritos local** — pausada; no resucitarla como arreglo de #59/#111.
7. **Cuentas con correo/contraseña** — solo Google/OAuth; #22 y #71 no se resuelven añadiendo registro propio.
8. **Insignia automática por ser admin** — es manual; `@alain` sin insignia. #8/#17 solo piden proteger `es_taller` y mostrar email.
9. **Prueba social fabricada** — #112 no autoriza cuentas, comentarios, me gusta ni testimonios falsos; solo entregas reales con permiso.
10. **Medidas inventadas** — #106: `tamano` vacío en 96/96 y no se rellena de memoria; esperar medidas reales de Amelia.
11. **Cantidades por tipo en cajitas sorpresa** — compartir/OG del evento solo con qué puede tocar, en singular; nada de «1 de tantos».
12. **Paginación/«Ver más» y «pieza única»** — todas las piezas de una vez; #36/#59 se arreglan con rendimiento, no recortando el catálogo.
13. **Reconstrucción total / refactor paraguas (#95)** — editar solo lo necesario y re-verificar comentarios/corazones/compartir/visor/panel; prohibido el «módulo compartido» big-bang como primer paso.

### B. Inciertos — no hacer el arreglo completo; verificar primero

Todos comparten causa raíz: RLS/triggers/CHECK no versionados (#7, confirmado/media). El único paso previo que desbloquea 7 de 9 es exportar el esquema real a `supabase/schema.sql` (solo lectura) y leerlo; sin eso, implementar a ciegas duplica protecciones que quizá ya existen.

14. **#2 (incierto/media, sería alta)** — sink confirmado, explotabilidad no. El escapado al pintar se hace como parte de #1, no como proyecto aparte ni con payload vivo contra el admin.
15. **#8 (incierto/alta)** — hay grants por columna para anon (email=401); el INSERT autenticado no es comprobable sin cuenta ni mutar. No crear cuenta de prueba ni intentar auto-insignia en producción antes de leer el esquema.
16. **#9 (incierto/media)** — lectura pública correcta, prueba débil (1 comentario). No enviar comentarios de prueba a eventos cerrados antes de leer trigger/RLS.
17. **#14, #22, #23 (inciertos)** — cliente débil, BD desconocida. Si ya hay trigger/FK/constraint, cerrar como «protegido en servidor» y solo mejorar el mensaje en cliente.
18. **#27 (incierto/baja)** — confirmado: sin mínimo, sin normalizar acentos, duplicado en silencio, tarjeta sin palabra disparadora. No probado: «puta» en «computadora». Leer el trigger antes de reescribir la coincidencia.
19. **#28 (incierto/baja)** — el panel dice que el autor sí ve su comentario en revisión por diseño; no «arreglarlo» ocultándolo sin decidir antes la conducta única.
20. **#93 (incierto/baja)** — la regla de 60 días y la falta de retry son reales, pero la documentación afirma un cron diario de Cloudflare con GitHub de respaldo. Comprobar si existe y dispara antes de construir otro; no duplicar keepalives.

### C. Falsos positivos y sub-reclamos muertos — no perseguir

21. **#82:** refutado «HTML cache-first viejo online» (al no cachearse, online siempre va a red). Solo queda offline sin `/panel`, `/privacidad`, `/pieza/*` y claves con query.
22. **#36:** el «+12 de novedades» no se repinta. **#94:** slug fantasma no reproducido en vivo. **#90:** espejo GitHub sin exposición extra (ya público en Cloudflare). **#64:** el duplicado simultáneo podría fallar en BD; lo confirmado es la herencia al recrear slug. **#109:** conteos corregidos a la baja (lámina 6/12, ternura 6, perfecto 3, «del taller» 7) y sin duplicados exactos.
23. **Severidades infladas ya rebajadas — no tratar como altas:** #4, #6, #10, #11, #12, #25, #38, #44, #45, #56 (media), #59, #67 (media), #70, #77, #78, #83, #84, #85, #91, #94, #95, #102, #104, #111.

### D. Confirmados aparcados — solo cuando salte el disparador

24. **Latentes por 0 productos del panel:** #38, #64/#65/#66 y parte de #78. Disparador: primera pieza real creada desde el panel. #67 (campo video, media) conviene antes de esa alta, no como urgencia hoy.
25. **Latentes por volumen mínimo:** #10 (hoy 1 comentario), #85 (~518 recorridos completos/día para agotar Workers), #76 (16 KB, baja), chip `wa>=2` de #56 inalcanzable hoy (máx. wa=1). Disparador: flood, más de 250 comentarios o tráfico ×10.
26. **Baja cosmética/UX con alternativa existente:** #3, #39, #43, #47, #48, #50, #51, #52, #55, #58, #62, #63, #71, #72, #83, #84, #87/#88, #90, #101, #103, #108, #110. Agruparlos en una pasada oportunista cuando se toque ese archivo por otro motivo; ninguno justifica despliegue propio.
27. **No hacer por coste de oportunidad:** #42 completo (páginas `/pieza/` indexables) y #111 completo (colecciones por ocasión) son oportunidad, no rotura, sin evidencia de demanda. Primero lo barato (sitemap/enlaces reales, sinónimos de ocasión) y la re-arquitectura cuando haya señal de tráfico/búsquedas con #73/#74 arreglados.

## 7. Precisión de la auditoría

- **Hallazgos brutos:** 233, de 40 exploradores.
- **Tras deduplicar por causa raíz:** 112 hallazgos numerados en 14 lotes.
- **Confirmados:** 103 de 112 (92%). Por severidad final: alta 13, media 51, baja 39.
- **Inciertos:** 9 de 112 (8%): #2, #8, #9, #14, #22, #23, #27, #28 y #93. Siete dependen del esquema de Supabase no versionado (#7); #93 depende de un cron de Cloudflare no verificable sin código. Ninguno entró en «hacer ya» ni en «planificar».
- **Descartados:** 0 hallazgos completos. La verificación adversarial no tumbó ningún hallazgo entero, pero sí refutó sub-reclamos concretos (ver §6C: #82 cache-first online, #36 «+12», #94 slug fantasma, #90 exposición extra, #64 duplicado simultáneo, conteos de #109) y rebajó severidades propuestas en al menos 24 casos (lista en §6C.23), además de corregir conteos y matizar alcances (p. ej. #44/#45/#59/#78/#85/#102/#107).
- **Lectura honesta de esa precisión:** 0 descartados no significa que los 233 brutos fueran 233 problemas distintos —el clasificador ya había fusionado duplicados y descartado lo que chocaba con decisiones vigentes— ni que todo lo confirmado urja: 13 altas, y de ellas 11 entran en «hacer ya» (#42 va a planificar por tamaño y #80/#79 comparten pasada). La parte no verificable (BD) quedó marcada como incierta en vez de afirmarse, que es donde una auditoría suele inflarse.

## 8. Anexo: detalle de cada hallazgo confirmado

Evidencia y arreglo proceden de la clasificación deduplicada, con la severidad final del verificador adversarial. La comprobación es repetir la sonda, simulación o medición citada en la evidencia tras el arreglo y verificar que el escenario ya no ocurre; donde el priorizador dio una comprobación concreta, esa manda (§3). Los 9 inciertos no están en este anexo: están en §5A y §6B con su retest.

### Lote 1 — Seguridad: XSS en el panel y workers abiertos

#### #1 — XSS almacenado en Estadísticas del panel vía telemetría sin escapar (búsquedas, origen, pieza) (confirmado, alta)
- **Evidencia:** `panel.html:1029` `texto()` solo hace `String(t)`; `tabla()`/`barras()` (`panel.html:1030-1052`) concatenan y se asignan a `innerHTML` (`panel.html:1066-1100`, ideas `1189-1191`). Fuentes sin cuenta: término del buscador (`app.js:1303-1309`) y `utm_source` solo con `toLowerCase().slice(0,30)` (`app.js:46-49`), frente a `utm_campaign` que sí sanea. La sesión con refresh vive en `localStorage amelies-sesion` (`panel.html:357-365`); sin CSP en `/panel`.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** escapar `&<>'"` en `texto()` y en toda concatenación que no pase por tabla/barras; sanear `utm_source` como `utm_campaign` y validar campos en el Worker; CSP restrictiva en `/panel` como defensa en profundidad.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #3 — Enlace de video del visor sin lista blanca de esquema (`javascript:`) (confirmado, baja)
- **Evidencia:** `app.js:529-533` `vid.href = f.video` sin validar; hoy exige escritura directa en BD/repo porque el panel no expone el campo.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** aceptar solo `^https://` antes de asignar; si no cumple, ocultar el enlace.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #4 — `amelies-buscar` vivo con `/indexar` público sin autenticación (confirmado, media)
- **Evidencia:** `herramientas/workers/amelies-buscar.js:9-24` CORS `*` y POST `/indexar` sin clave ni origen, upsert por slug; GET vivo devuelve 200 (no se probó POST para no mutar el índice); quemaría Workers AI y envenenaría resultados.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** secreto en header para `/indexar` o retirar la ruta de producción a script local; rate-limit en `/buscar` y `/parecidas`; CORS al dominio del sitio.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #5 — `amelies-fotos` es un proxy abierto: `src` y `w` arbitrarios (confirmado, alta)
- **Evidencia:** `herramientas/workers/amelies-fotos.js:10-19` sin allowlist; curl con `src` externo devuelve 200 transformado; `w=abc` devuelve 200 sin clamp, 640×640 según el verificador; sin `src`, 500 error 1101. Quema las 5.000 transformaciones únicas/mes de Images.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** allowlist de host (bucket `catalogo` de Supabase y pages.dev), `w` en lista cerrada {200,400,1000}, 400/403 en caso contrario y validar `src` presente.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #6 — Eventos de telemetría forjables sin lista blanca: «Más pedido» manipulable (confirmado, media)
- **Evidencia:** `/resumen` vivo incluye categoría `prueba` y pieza «Prueba compartir», 107 piezas frente a 96 del catálogo; `app.js:76` POST sin token (necesario en cliente) y `app.js:322-324` etiqueta «Más pedido» con `wa>=2`.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** lista blanca en el Worker de tipo/categoría/pieza contra el catálogo, límite de ritmo por IP y limpieza de filas de prueba.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 2 — Seguridad: Supabase, RLS y datos

#### #7 — Políticas RLS, grants, vistas y triggers de Supabase no versionados en el repo (confirmado, media)
- **Evidencia:** `docs/plan-futuro.md:11-13` afirma «Postgres con RLS» pero no hay ningún `.sql` ni carpeta `supabase/`; sonda anónima: `admins`/`palabras_filtro`/`perfiles?select=email` 401, pero las políticas para autenticados no son auditables desde git.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** exportar esquema completo (tablas, RLS, grants por columna, vistas `conteos_*`, triggers) a `supabase/schema.sql`/migraciones y aplicar cambios solo desde ahí.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #10 — Moderación ciega más allá de 300 comentarios / 30 públicos (confirmado, media)
- **Evidencia:** `panel.html:589-590` carga `order=creado_en.desc&limit=300` para todos los estados; resumen y moderación se calculan sobre ese subconjunto (`panel.html:613-620,685-687`, públicos `slice(0,30)`); un flood empuja una revisión antigua fuera y el total se clava en 300.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** consultas por estado en servidor con paginación/«cargar más» y conteos con count exacto; valorar límite de ritmo por autor en BD.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #11 — Sin backup de base de datos, esquema ni Storage en plan gratuito sin backups automáticos (confirmado, media)
- **Evidencia:** grep sin `.sql`, `pg_dump` ni migraciones; datos vivos solo en Supabase (`panel.html:588-594`, fotos del panel solo en Storage `panel.html:400-410`); borrados del panel sin papelera ni undo.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** export semanal fuera de Supabase (pg_dump esquema+datos con secreto, descarga incremental del bucket), `.sql` en el repo y prueba de restauración en proyecto desechable.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #12 — Pausa de Supabase deja el catálogo sin fotos pese a existir copia local en Pages (confirmado, media)
- **Evidencia:** `app.js:136-148` `BASE_FOTOS` apunta a Supabase Storage y el `onerror` reintenta contra el mismo origen; el visor (`app.js:557`) no tiene `onerror`; curl a `pages.dev/fotos/amigurumis/ronaldo.jpg` devuelve 200 idéntico (126872 B) y hay 102 fotos locales.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** segundo `onerror` a la ruta relativa `fotos/...` en miniatura y visor para rutas no-http.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 3 — Panel y autenticación: acceso, admins, insignia y sesión

#### #13 — `comprobarAdmin` bloquea al admin real si `palabras_filtro` queda vacía (confirmado, alta)
- **Evidencia:** `panel.html:443-448` devuelve `filas.length>0` sobre `palabras_filtro?limit=1`; `pintarFiltro` permite borrar cada palabra y contempla «La lista está vacía»; al recargar, ningún admin entra a reponer una palabra.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** comprobar contra la tabla `admins` por correo de la sesión (como `app.js:712`) o RPC `es_admin()`; distinguir error de red/401 de no-admin.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #15 — Añadir admin sin confirmación y confirma «ya tiene acceso completo» sin verificar el correo (confirmado, media)
- **Evidencia:** `panel.html:861-873` solo exige que contenga `@`, POST directo y ok inmediato pese a prometer acceso completo (`panel.html:231`); un typo concede acceso a un extraño o deja una fila inútil que se descubre al intentar entrar.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** confirmación mostrando el correo completo; estado «pendiente de primer acceso» hasta que ese email inicie sesión.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #16 — Error de red/timeout al entrar se diagnostica como cuenta equivocada y manda entrar como Alain (confirmado, baja)
- **Evidencia:** `panel.html:447` `catch(()=>false)` funde red, timeout de 12 s (`panel.html:340`) y no-admin; `panel.html:452` mensaje fijo «Entra con alaincruz446@gmail.com» pese a ser multi-admin.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** distinguir 401/403/vacío de error de red/timeout, mensaje de conexión con botón «Reintentar» y quitar el correo fijo.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #17 — Insignia asignable solo por `@usuario` sin correo: Amelia no aparece hasta crear perfil (confirmado, baja)
- **Evidencia:** `panel.html:558-576` lista solo filas de `perfiles` mostrando `@usuario`; la consulta (`panel.html:588`) no pide email aunque `app.js:802` lo guarda; dar acceso no crea perfil. Un `@` parecido puede recibir la insignia por confusión.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** mostrar email junto a `@usuario` y avisar qué admins aún no tienen perfil/insignia asignable.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #18 — Quitar acceso e insignia no verifican filas afectadas: un no-op de RLS parece éxito (confirmado, baja)
- **Evidencia:** `panel.html:545` DELETE admins y `panel.html:575-576` PATCH `es_taller` sin `Prefer: return=representation`; PostgREST devuelve 204 aunque RLS filtre a 0 filas y el `.then` recarga sin error.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** pedir `return=representation` y mostrar error si la respuesta trae 0 filas.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #19 — Sin renovación durante la sesión abierta ni reintento ante 401: al expirar el token todo falla pareciendo logueado (confirmado, media)
- **Evidencia:** `app.js:696-702` y `panel.html:491-503` solo refrescan al cargar si faltan <5 min; sin temporizador; `supaFetch` (`app.js:627-652`, `panel.html:331`) no maneja 401. Likes se revierten en silencio, comentarios dan error genérico y el panel falla sin pedir re-login.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** programar refresh antes de `expira` y, ante 401, refrescar una vez y reintentar; si falla, mostrar login con mensaje claro.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #20 — Un fallo transitorio de red al refrescar borra la sesión guardada (confirmado, baja)
- **Evidencia:** `app.js:697-700` y `panel.html:492-500` el catch pone `sesion=null` y borra `amelies-sesion` sin distinguir red/5xx de `invalid_grant`; igual al volver de Google (`app.js:759,772-776`).
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** borrar solo ante 400 `invalid_grant`/401; ante red/5xx conservar y reintentar al recuperar conexión.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #21 — Carrera de refresco entre pestañas y logout que no se refleja en la otra pestaña (confirmado, baja)
- **Evidencia:** `app.js:682-700` y `panel.html:484-500` leen la misma clave sin listener `storage` ni lock; el refresh token rota al usarse y la pestaña que falla borra la sesión recién renovada por la otra; salir en una pestaña deja a la otra con token en memoria usable hasta caducar.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** coordinar refresco entre pestañas (Web Locks/`storage`), adoptar la sesión guardada por otra pestaña y sincronizar `sesion`, likes y `pintarCuenta()` al recibir el evento.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #24 — Refresh token persistente en localStorage sin caducidad local ni reautenticación para el panel (confirmado, media)
- **Evidencia:** `panel.html:356-360` guarda `{token,refresh,expira,id,usuario}` y `panel.html:483-497` lo reanuda indefinidamente; misma clave compartida con la tienda (`app.js:655-659`); en teléfono compartido/robado se entra directo con acceso total.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** caducidad local corta para el panel y/o reautenticación para Acceso y borrados, manteniendo la sesión normal de la tienda.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 4 — Comentarios, moderación, me gusta y concurrencia

#### #25 — Respuestas huérfanas invisibles al ocultar o borrar la raíz (confirmado, media)
- **Evidencia:** `app.js:1053-1057` solo pinta respuestas cuyo `respuesta_a` coincide con una raíz visible; `panel.html:670-676` cambia estado de una sola fila y `panel.html:589` ni selecciona `respuesta_a`; el conteo puede superar lo visible y publicar una respuesta con padre oculto no la hace visible.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** placeholder «comentario no disponible» con sus respuestas, o cascada de estado consciente; seleccionar `respuesta_a` en el panel y mostrar el padre.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #26 — Enter repetido duplica comentarios: sin guard en vuelo ni anti-spam visible (confirmado, media)
- **Evidencia:** `app.js:990-995` Enter llama `requestSubmit()` sin flag; `app.js:999-1000` solo deshabilita el botón, el textarea sigue activo; mínimo 2 y máximo 500 solo en cliente.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** flag `enviando` que bloquee submit y textarea; rate-limit y dedupe en servidor por autor/ventana.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #29 — La hoja de comentarios pierde el borrador al cerrar/reabrir y el modal no atrapa el foco (confirmado, media)
- **Evidencia:** `app.js:1098-1099` toque fuera cierra; `app.js:1110` remonta y `app.js:1036` vacía el contenedor borrando el textarea; `aria-modal=true` (`app.js:1092`) sin focus trap ni `inert`.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** guardar borrador por pieza y restaurarlo; trampa de foco o `inert` en el fondo.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #30 — Publicar/ocultar/eliminar y filtro fallan en silencio en el panel (confirmado, baja)
- **Evidencia:** `panel.html:661-667` el catch solo rehabilita el botón; `panel.html:845-846` y `885-887` quitar/añadir palabra con catch vacío. La admin puede dar por oculto un comentario que sigue público.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** error visible junto a la tarjeta/formulario y no dar el cambio por hecho hasta recargar el estado.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #31 — Doble toque sin serializar deja el corazón opuesto a la BD (confirmado, media)
- **Evidencia:** `app.js:865-880` `alternarLike` sin mapa de pendientes ni cola por clave; POST y DELETE pueden llegar fuera de orden y el catch revierte usando el `mio` capturado al primer toque.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** serializar por clave (cola o ignorar toques en vuelo) y revertir solo si la operación sigue vigente; tratar duplicado como «ya marcado».
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #32 — La carga inicial pisa el toque optimista y deja el like imposible de quitar (confirmado, baja)
- **Evidencia:** `app.js:882-902` `cargarMisLikes`/`cargarSocial` reemplazan `misLikes` y conteos enteros al resolver, sin capturar sesión ni fusionar pendientes; un toque antes de que responda el GET se desmarca y el siguiente POST duplicado falla y revierte; si se cierra sesión con el GET en vuelo, repuebla corazones.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** no pisar claves con operación pendiente, ignorar respuestas de sesión cambiada y sincronizar ante duplicado.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #33 — Sin resincronización entre pestañas o dispositivos (confirmado, baja)
- **Evidencia:** `app.js:890-918,1262` `cargarSocial` solo en el arranque; sin realtime ni refetch en focus/visibilitychange para lo social. Dar like en otra pestaña no se refleja y desde esta no se puede quitar.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** refetch de conteos y `misLikes` al volver visible/enfocada o canal realtime.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #34 — Corazón sin estado accesible (confirmado, baja)
- **Evidencia:** `app.js:821-840` `aria-label` fijo «Me gusta»; `pintarCorazon` solo cambia clase y glifo, sin `aria-pressed` en todo `app.js`.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** `aria-pressed` según `mio` y alternar etiqueta «Me gusta»/«Quitar me gusta».
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #35 — Los conteos de comentarios no bajan al borrar ni suben al comentar en un evento (confirmado, baja)
- **Evidencia:** el botón Borrar (`app.js:949-955`) solo quita la caja del DOM sin tocar `conteosComentarios` ni preview; el incremento al publicar (`app.js:1011-1015`) solo cubre `destino.pieza`, nunca `evento_id`.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** decrementar y limpiar preview al borrar; incrementar `conteosComentarios['evento-'+id]` al comentar en evento.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #36 — Repintados completos de las 96 tarjetas: al llegar el ranking y en cada tecla del buscador (confirmado, media)
- **Evidencia:** `app.js:309` `TANDA=10000`; `pintarRejilla` (`app.js:453-477`) vacía y recrea 96 tarjetas (+12 de novedades); `cargarRanking` repinta siempre al resolver (`app.js:315-324`) aunque el orden sea catálogo; buscador sin debounce (`app.js:1302-1304`) y tarjetas retiradas quedan observadas (único `unobserve` al intersectar, `app.js:91`).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** al llegar el ranking solo añadir el chip sin repintar si el orden es catálogo; debounce ~150 ms; `DocumentFragment` y desconectar observados salientes.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 5 — Compartir, OG y SEO

#### #37 — Tarjeta OG del Worker: 429 en la 2ª petición, sin caché de borde y error cacheado como jpeg (confirmado, alta)
- **Evidencia:** `herramientas/workers/amelies-tarjetas.js:34-46` genera captura Browser Run en cada petición y fija `image/jpeg` + `max-age=86400` sin mirar status; curl: 1ª 200 jpeg 1200×630, repetición inmediata 429 JSON con `Content-Type: image/jpeg` y caché de un día, sin `cf-cache-status`; `nombre`/`foto` arbitrarios permiten quemar cuota.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** cachear por slug (Cache API/R2) y servir la copia; si Browser Run falla, `no-store` sin forzar jpeg y respaldo a la foto original; limitar a piezas del catálogo.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #38 — Piezas del panel se comparten con OG genérico del logo, sin foto ni título de la pieza (confirmado, media)
- **Evidencia:** `app.js:335-337` si `foto.delPanel` el enlace es `/?pieza=slug&utm_source=compartido` sin página `/pieza/`; curl a `/?pieza=appa` devuelve `og:title` genérico y `og:image` logo (`index.html:8-12`); `app.js` no actualiza title ni metas al abrir pieza.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** OG por slug para piezas del panel (Worker/Pages Function que inyecte metas o genere `/pieza/slug` también para ellas).
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #39 — Visor sin botón compartir: re-compartir desde la URL da OG genérico y arrastra el utm ajeno (confirmado, baja)
- **Evidencia:** el único compartir está en la tarjeta (`app.js:408-414`); el visor solo monta corazón y conteo (`app.js:537-545`); `sincronizarUrlPieza` (`app.js:479-487`) deja `/?pieza=slug` conservando utm de origen.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** botón compartir en el visor reutilizando `compartirPieza` (`/pieza/slug?utm_source=compartido`).
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #40 — Fallback de compartir falla en silencio si share/clipboard rechazan o no existen (confirmado, media)
- **Evidencia:** `app.js:339-352` `navigator.share(...).catch` vacío y `clipboard.writeText(...).catch` vacío; sin clipboard no hay rama ni mensaje; único feedback un ✓ de 1,8 s sin texto.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** distinguir `AbortError` de otros rechazos y mostrar el enlace copiable con aviso; texto «Enlace copiado» cuando sí copie.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #41 — Soft-404: cualquier URL inexistente devuelve 200 con index.html (confirmado, media)
- **Evidencia:** curl a `/pieza/no-existe-xyz`, `/no-existe-xyz` y `/fotos/no-existe.jpg` devuelve 200 `text/html` idéntico al index; no hay `404.html` en el repo (solo se crea en el workflow de GitHub Pages); `?pieza=` desconocido no avisa (`app.js:1267-1270`).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** `404.html` real en el despliegue Cloudflare, desactivar fallback SPA para rutas inexistentes y aviso visible «Esa pieza ya no está» cuando `?pieza=` no existe.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #42 — Sitemap con 1 sola URL, sin enlaces internos y páginas `/pieza/` no indexables (confirmado, alta)
- **Evidencia:** `sitemap.xml:3-8` un único `<loc>` (portada, lastmod 2026-12-03); grep de enlaces a `pieza/` en `index.html` = 0, tarjetas son `<figure>` con click JS; `herramientas/generar.py:113-114` genera canonical a sí misma y meta refresh 0 a `/?pieza=slug`, que canonicaliza a `/` (`index.html:14`): las 96 páginas nunca se indexan como productos.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** generar sitemap con portada, `/privacidad` y las 96 `/pieza/<slug>`; enlace `<a href="/pieza/<slug>">` real en cada tarjeta; página de pieza con contenido real sin refresh, o `noindex`+canonical a `/` si solo es para compartir.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #43 — OG de portada cuadrado 640×640 sin dimensiones ni twitter:card (confirmado, baja)
- **Evidencia:** `index.html:12` `og:image` = `logo.jpg` 640×640; sin `og:image:width/height/alt`, `og:locale`, `og:site_name` ni `twitter:card` (las páginas de pieza sí los tienen).
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** tarjeta 1200×630 de portada reutilizando el Worker y metas completas.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 6 — Visor, tarjetas, hero y novedades

#### #44 — Novedades muestra Cristiano Ronaldo 3 veces: 3 de 12 son fotos de galería ocultas (confirmado, media)
- **Evidencia:** `app.js:152-157` `buscarFoto` devuelve `PLANO[0]` (Ronaldo) si no encuentra y el `filter(Boolean)` de `app.js:218` nunca filtra; `llaveros-pollitos-panda-rana.jpg`, `llaveros-pollitos-lazo-gorro.jpg` y `llaveros-honguitos-seta-rana.jpg` solo existen en galerías (`oculta:true`), no como pieza.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** `buscarFoto` devuelve `null` y los llamadores filtran, o resuelve la foto de galería a su pieza madre; corregir novedades a archivos de pieza y deduplicar por slug.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #45 — Hero rota y precarga las 96 piezas a 400 px sin pausa fuera de pantalla, pestaña oculta, tacto ni Save-Data (confirmado, media)
- **Evidencia:** `app.js:164-193` pool = destacados + resto barajado (96), `setInterval` 5 s, precarga del siguiente grupo a `w=400` para mostrar a 110 px (`estilos.css:81-84`); única pausa `mouseenter`; medido ~20 KB por miniatura AVIF, ~0,73 MB/min indefinidamente y sin caché se redescargan al dar la vuelta.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** pool corto de destacadas, pausa con IntersectionObserver + visibilitychange + touch/focus, respetar Save-Data y pedir `w=220`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #46 — Controles del visor se desplazan fuera y el scroll se hereda entre piezas (confirmado, media)
- **Evidencia:** `estilos.css:246-272` `.visor` con `overflow-y:auto` y cerrar/flechas `position:absolute`; `abrirVisor` (`app.js:503-551`) no resetea `scrollTop`. En pantalla baja la X sale de pantalla y al cambiar de pieza se entra a media tarjeta.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** `position:fixed` para cerrar y flechas y `scrollTop=0` al abrir y al cambiar de pieza.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #47 — Deslizar no hace nada en 92 de 96 piezas y puede cambiar la foto al desplazar en vertical (confirmado, baja)
- **Evidencia:** `app.js:591-600` `touchend` solo actúa si hay galería y sin comparar desplazamiento vertical; 92 de 96 piezas sin galería, 4 con galería (máx. 3 fotos).
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** sin galería o en primera/última foto, el deslizamiento mueve de pieza; exigir `|dx|>|dy|` además del umbral de 40 px.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #48 — Cerrar la cuenta desde el visor desincroniza la pila: el primer atrás o X no cierra el visor (confirmado, baja)
- **Evidencia:** `app.js:866,1072` abren la cuenta encima del visor; tocar fuera/salir/guardar usuario (`app.js:789,790,808`) ocultan sin `cerrarCapa()` dejando entrada fantasma en `pilaCapas`; `popstate` (`app.js:499-502`) consume esa entrada.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** cerrar la cuenta siempre por `cerrarCapa()` o que `cerrarVisor` compruebe el tope de la pila.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #49 — Flechas del teclado escribiendo un comentario cambian de pieza y pierden el borrador (confirmado, media)
- **Evidencia:** `app.js:606-611` keydown global ArrowLeft/ArrowRight llama `moverVisor` sin mirar `ev.target`; cada `abrirVisor` remonta comentarios (`app.js:547`).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** ignorar flechas y Escape cuando el foco está en textarea/input/editable.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #50 — Precarga inmediata de las dos vecinas a 1000 px en cada apertura del visor (confirmado, baja)
- **Evidencia:** `app.js:510-517` `new Image()` de anterior, siguiente y galería a 1000 px sin esperar a la foto actual ni `fetchPriority` bajo; `w=1000` son 48438 B frente a 17196 B a `w=400`.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** precargar solo la siguiente tras cargar la actual, en idle o con prioridad baja.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #51 — Tocar una tarjeta con galería abre el visor en la foto 0; rotación de galerías sin precargar ni fallback (confirmado, baja)
- **Evidencia:** `app.js:442` click llama `abrirVisor(foto.indice)` sin pasar `galeriaIdx` y `app.js:511` siempre pinta foto 0; la rotación (`app.js:362-376`) cambia `src` a los 220 ms sin esperar `onload` y el único `onerror` (`{once:true}`) apunta a la foto principal original, no a la rotada.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** pasar el índice actual al visor; precargar la siguiente foto y cambiar en `onload`, con `onerror` por foto rotada.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #52 — Alineación por fila anulada en tarjetas móviles (confirmado, baja)
- **Evidencia:** `estilos.css:412-415` alinea con `height:100%` y `margin-top:auto`, pero `estilos.css:423-425` lo anula (`align-items:start`, `height:auto`); títulos de 32-34 caracteres ocupan 3 líneas a ~169 px y el chip «Más pedido» salta al llegar el ranking.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** quitar el override o reservar altura fija para la fila de chips.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 7 — Buscador, filtros, ranking y orden del catálogo

#### #53 — Buscador: plurales, sinónimos y diminutivos naturales dan 0 o resultados incompletos (confirmado, alta)
- **Evidencia:** simulación de `app.js:280-305` sobre datos.json (96 piezas): champiñón=0, muñecos=0, carteras=0, abeja=0, tortuga=0, pez=0, gatos=1, hongos=1; el plural solo quita `-s` final y nunca normaliza la clave de sinónimos; destino `honguitos` (`app.js:288`) ya no existe tras unificar galerías.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** normalizar cada palabra antes de sinónimos (quitar `-es/-s`, diminutivos a raíz), corregir destinos muertos y añadir sinónimos en forma normalizada.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #54 — Buscador sin relevancia ni límite de palabra: el ruido de descripciones manda sobre el título (confirmado, media)
- **Evidencia:** `app.js:296-306` substring sin puntuación y resultados en orden de catálogo; «rosas»=27 empezando por gatos antes que los ramos; «rana» casa Spider-Man (telaraña) y no las ranitas; «seta» encuentra a Ronaldo por «camiseta».
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** puntuar título > categoría > descripción y palabra completa/raíz > substring interno; exigir inicio de palabra para raíces cortas.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #55 — Variantes de galería invisibles al buscador: «falda» y «conejo» dan 0 (confirmado, baja)
- **Evidencia:** las 6 fotos ocultas tienen título/descripción propios pero `generar.py:76-87` las descarta y `fotoVisible` busca solo título+categoría+descripción del padre, sin slug/archivo/galería; simulación: falda=[], conejo=[].
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** incluir slug y nombres de galería en el texto buscable del padre sin crear tarjetas nuevas.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #56 — Orden «Más pedidos» sin señal real: chip inalcanzable, clave por título y carrera al cargar (confirmado, media)
- **Evidencia:** `app.js:322-324` chip solo si `wa>=2` y el resumen vivo tiene máximo `wa=1` por pieza; ranking por título exacto deja huérfanos 12 títulos renombrados (p. ej. «Capibaras con disfraz» 18 vistas); el orden real lo deciden vistas sesgadas por posición (25-27 arriba, 5-6 al final); elegir «Más pedidos» antes de que llegue el fetch nunca se aplica porque `cargarRanking` solo repinta sin reordenar (`app.js:315-326`).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** clavear por slug, `renderCatalogo()` al llegar el ranking, umbral alcanzable o renombrar a «Más vistos»/retirar la opción hasta tener señal.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #57 — Lupa, buscador, filtros y orden muertos hasta que terminan datos.json y Supabase, sin timeout (confirmado, alta)
- **Evidencia:** listeners de lupa/buscador/orden y observador del flotante se atan dentro del `.then` final tras `fetch(datos.json)` y `cargarProductosPanel()` (`app.js:1248-1301`); `supaFetch` sin `AbortController` (`app.js:627-639`), si Supabase se cuelga la cadena nunca resuelve aunque datos.json ya llegó.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** atar la lupa al arrancar, pintar catálogo/filtros con datos locales y fusionar productos del panel después, timeout a `supaFetch`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #58 — Fila de filtros en móvil: mayoría de categorías fuera de pantalla y sin pista de scroll (confirmado, baja)
- **Evidencia:** `estilos.css:163-165` `nowrap`, `overflow-x:auto`, scrollbar oculta; 9 botones ~1200 px frente a ~320 px visibles a 360 px; el filtro activo puede quedar fuera de vista.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** envolver en dos filas o pista visual de scroll, desplazar el activo a la vista y `aria-pressed`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #59 — Cola invisible tras los 50 llaveros y destacados/novedades diluidos en la rejilla (confirmado, media)
- **Evidencia:** llaveros 50/96 en posiciones 34-83 seguidas; gorros/bolsos/patucos/accesorios en 84-96; el hero rota las 96 al azar y los 3 destacados salen 5 s de cada 160 sin título; novedades sin chip «Nuevo» ni fecha y varias al final de su categoría (porta-labiales última).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** reordenar categorías o subdividir llaveros, pool de destacados en el hero con título, chip «Nuevo» con fecha de caducidad en la rejilla.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 8 — Eventos, panel de productos e Instagram

#### #60 — Eventos invisibles si datos/productos/Supabase cuelgan: carga acoplada, sin timeout ni reintento (confirmado, media)
- **Evidencia:** `app.js:1248-1263` `cargarEventos()` solo tras datos.json y productos; `supaFetch` sin timeout (el panel sí corta a 12 s); el catch deja la sección oculta (`app.js:1201`, `index.html:98` hidden).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** desacoplar `cargarEventos()` en paralelo, timeout y reintento/aviso visible si falla.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #61 — Sin enlace directo ni compartir para el evento de cajitas (confirmado, media)
- **Evidencia:** `tarjetaEvento` (`app.js:1130-1182`) sin id/slug ni botón compartir; el único enlace directo es `?pieza=` (`app.js:1264-1271`); `#eventos` apunta a sección hidden hasta que responde Supabase y el OG es genérico.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** `?evento=slug` con scroll/resalte al cargar, botón compartir y OG propio del evento.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #62 — Estado del evento congelado en la pestaña abierta tras cerrar/agotar (confirmado, baja)
- **Evidencia:** CTA y formulario se montan según el estado al cargar (`app.js:1150-1162`); `cargarEventos` se ejecuta una vez sin refetch ni visibilitychange.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** reconsultar al volver a la pestaña y antes de enviar comentario; si está cerrado, retirar CTA y formulario.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #63 — Crear un evento lo publica abierto al instante, sin borrador, cupo ni fecha de cierre (confirmado, baja)
- **Evidencia:** formulario del panel (`panel.html:160-166`) sin estado borrador/cupo/fecha; el POST (`panel.html:905-925`) no manda estado y el éxito dice «ya se ve en la web, abierto para comentarios».
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** estado borrador y campos opcionales de cupo/fecha que marquen agotado o cierren solos.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #64 — Slug de producto no garantizado único y borrar/recrear hereda comentarios y corazones (confirmado, baja)
- **Evidencia:** `panel.html:519-525` fetch de datos.json sin await con catch vacío; `slugUnico` (`panel.html:987-991`) solo mira memoria; dos altas simultáneas o reintento tras timeout comparten slug y corazones/comentarios van por slug; al eliminar (`panel.html:821-825`) no se borran comentarios/me_gusta, y recrear con el mismo nombre los hereda.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** constraint unique en `productos.slug` con reintento con sufijo; al eliminar borrar también comentarios/me_gusta o no reutilizar slugs.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #65 — Foto huérfana en Storage al reemplazarla o al fallar el guardado; subida sin timeout ni progreso (confirmado, baja)
- **Evidencia:** `panel.html:980-1001` sube primero y luego POST/PATCH; `borrarFoto` solo se llama al eliminar, nunca tras reemplazar ni en el catch; `subirFoto` (`panel.html:398-412`) fetch sin `AbortController` y el botón queda deshabilitado sin límite.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** borrar la foto anterior tras PATCH y la recién subida en el catch; timeout generoso con mensaje de reintento o XHR con progreso.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #66 — Categoría nueva nunca entra en el selector del panel (confirmado, baja)
- **Evidencia:** opciones fijas en HTML (`panel.html:189-201`, 8 + Otra); `pintarProductos` no añade categorías ya usadas; `app.js:1209-1212` crea un filtro por cada `categoria_slug` nuevo, así que «Diadema»/«Diademas» fragmenta el catálogo.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** poblar el select con las categorías distintas presentes en `datos.productos`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #67 — Piezas del panel nunca pueden enlazar Instagram: formulario sin campo video (confirmado, media)
- **Evidencia:** formulario `panel.html:185-203` sin campo de video y cuerpo POST/PATCH (`panel.html:974-978`) sin `video`; grep video/instagram en panel.html = 0; `app.js:1218-1219` lee `p.video` que nadie escribe; cobertura 19/96 solo vía contenido.json.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** campo URL de Instagram (y texto opcional) en el formulario, incluirlo en POST/PATCH y cargarlo al editar.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #68 — Enlace Instagram invisible en la tarjeta y telemetría instagram no mostrada por pieza (confirmado, media)
- **Evidencia:** único pintado en el visor (`app.js:527-533`), la tarjeta no pinta distintivo aunque sí el de galería (`app.js:390`); `track('instagram')` por pieza (`app.js:533`, `index.html:211`) pero `BOTONES`/`nombresSocial` del panel no tienen instagram y `/resumen` vivo no trae fila instagram; `contacto.Instagram` vacío y muerto, perfil hardcodeado solo en el cierre; Kodama sin enlazar pese a `#kodama` en el post de Pochita y 4 categorías a cero.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** distintivo en tarjeta si hay video, etiquetas y desglose por pieza en el panel verificando que el Worker agrega el tipo, una sola fuente para el perfil y pasada de enlace donde existan posts reales.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 9 — Telemetría, privacidad y conversión

#### #69 — El resumen de telemetría es público y expone celdas de una sola persona (confirmado, media)
- **Evidencia:** curl sin autenticación a `/resumen` devuelve 200 y 16233 B con búsquedas de n=1, resoluciones exactas, idioma, hora y totales de 6 dispositivos/7 IPs; `app.js:316` consume ese endpoint. No se cuestiona la decisión de no poner contraseña, sino el detalle publicado.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** sin añadir contraseña, suprimir celdas con n<5, dejar de publicar búsquedas literales y resoluciones exactas y servir solo los agregados que la web pública necesita.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #70 — La política de privacidad no declara el identificador persistente, búsquedas literales ni procesadores (confirmado, media)
- **Evidencia:** `privacidad.html:25,30-31` dice conteos anónimos que no identifican y correo no compartido con nadie; `app.js:30-41` UUID persistente sin caducidad, `app.js:63-82` envía vid, pantalla exacta, idioma y origen en cada evento y el término buscado literal (`app.js:1309`); no se nombran Google (OAuth y fuentes, `index.html:41-44`), Supabase ni Cloudflare (Worker y beacon `index.html:270`).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** reescribir privacidad enumerando campos, procesadores, retención y cómo borrarlo, o reducir la telemetría a agregados sin vid ni búsquedas literales; caducar/rotar el vid y redondear pantalla.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #71 — El borrado de cuenta por WhatsApp no verifica que quien lo pide sea el dueño de la cuenta de Google (confirmado, baja)
- **Evidencia:** `privacidad.html:34` invita a pedirlo por WhatsApp desde cualquier número sin prueba de titularidad; la cuenta se identifica por correo de Google (`app.js:758,802`); no se declara plazo ni alcance del borrado.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** exigir petición desde el correo de la cuenta o sesión iniciada (botón borrar mi cuenta) y declarar plazo y alcance exacto.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #72 — El flujo OAuth usa tokens en el fragmento de la URL en vez de código con PKCE (confirmado, baja)
- **Evidencia:** `app.js:739-742` redirige a `/auth/v1/authorize` sin `code_challenge`; `app.js:745-758` recoge `access_token` y `refresh_token` de `location.hash` antes de limpiar la URL.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** flujo de código con PKCE de Supabase Auth y `redirect_to` limitado al dominio de producción.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #73 — La telemetría no mide lo que el panel dice: sin evento de entrada, vistas por carga y social mal atribuido (confirmado, media)
- **Evidencia:** no hay track de entrada y «Vieron piezas» exige tarjeta al 50% (`app.js:88-95`), así que quien rebota en el hero no existe en el embudo; `vistos` solo en memoria y cada recarga re-cuenta vistas (987 vistas con 6 dispositivos); `track('cuenta')` se dispara antes de redirigir a Google (`app.js:739`) y se etiqueta «Entradas con Google»; comentarios de evento van sin pieza (`app.js:1010`).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** evento de entrada por sesión, vistas únicas por dispositivo/día, mover `track('cuenta')` a sesión creada y mandar `pieza='evento:'+slug`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #74 — Atribución por grupo de Facebook invisible: UTM genérico, origen que no persiste y CTA principal inmedible (confirmado, alta)
- **Evidencia:** los 20 posts/día usan solo `?utm_source=facebook` sin `utm_campaign` por grupo aunque `app.js:47-52` ya lo parsea; el origen no se guarda entre visitas (solo `amelies-vid`) y los enlaces de WhatsApp/compartir pierden la campaign; el enlace al grupo va primero y directo sin conteo ni registro de miembros antes/después.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** generar `utm_campaign=<slug-grupo>` desde la BD de grupos, guardar primer origen en localStorage, y sin cambiar el enlace directo (decisión del dueño) anotar miembros antes/después de cada tanda usando la campaign del catálogo como proxy.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #75 — Panel: embudo trata el grupo como paso posterior a WhatsApp y el botón del grupo está enterrado (confirmado, media)
- **Evidencia:** `panel.html:1113-1122` pasos Entraron>Vieron>Abrieron>WA>Grupo con % del paso anterior sin tope (puede pasar de 100%) y la tabla de orígenes no cruza grupo; en la web el grupo está tras las 96 tarjetas (`index.html:174,210`) y ausente en hero/cabecera/flotante, con `grupoToques=0` en el resumen vivo.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** grupo como rama paralela en % de dispositivos y columna grupo en orígenes; franja/enlace secundario al grupo tras Novedades o en cabecera con `data-boton` propio.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #76 — Cada visita pública descarga el resumen completo de estadísticas (16 KB, no-store) solo para «Más pedido» (confirmado, baja)
- **Evidencia:** `app.js:315-328` pide `/resumen` entero en cada carga y solo usa `d.piezas` filtrando `wa>=2`; curl medido 16233 B, 107 piezas y todas las series, crece con el histórico.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** endpoint `/ranking` ligero con solo pieza/wa/abiertas/vistas y caché corta, o incrustar masPedidos en datos.json.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 10 — Fotos, service worker y rendimiento

#### #77 — Worker de fotos sin caché: cada vista re-descarga el original de Supabase y re-transforma (confirmado, media)
- **Evidencia:** `herramientas/workers/amelies-fotos.js:13-20` fetch del original y respuesta sin Cache API ni cabeceras; curl `w=400` 200 AVIF 17196 B sin `Cache-Control`, ETag ni `CF-Cache-Status`, también en repetición; el original pesa 126872 B con `no-cache`.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** Cache API con clave src+w+formato, `Cache-Control: public, max-age=31536000, immutable` y `Vary: Accept`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #78 — Fallback de fotos roto en piezas del panel y ausente en visor y rotación de galería (confirmado, media)
- **Evidencia:** `app.js:144-149` `ponerMini` cae a `BASE_FOTOS+foto.archivo` sin mirar si ya es URL, y en piezas del panel `archivo=p.foto_url` es URL completa (`app.js:1220`), resultando una URL doble inválida; visor (`app.js:557`), rotación (`app.js:373`) y mini de comentarios (`app.js:1107`) sin `onerror`.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** helper de origen que respete rutas http y `onerror` único en visor, rotación y hoja.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #79 — El service worker no cachea las fotos cross-origin pese a prometerlo (confirmado, alta)
- **Evidencia:** `sw.js:35,44` retorna si el origen es distinto y todas las fotos van a workers.dev/Supabase; el comentario `sw.js:5-6` promete fotos desde copia guardada; offline el catálogo se ve sin imágenes.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** runtime-cache en el SW para el origen de fotos con tope de entradas y/o `Cache-Control` largo en el Worker.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #80 — Network-first sin timeout: red lenta deja la página en blanco pese a tener copia en caché (confirmado, alta)
- **Evidencia:** `sw.js:38-45` fetch `no-store` para index/app.js/estilos/datos sin `AbortController`; la copia solo se usa en el catch, si la petición rechaza, no si tarda.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** timeout corto (2-4 s) sirviendo caché si vence, o stale-while-revalidate para HTML.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #81 — `no-store` anula el ETag del servidor: descarga completa del núcleo en cada visita (confirmado, media)
- **Evidencia:** `sw.js:38,49` fuerzan `cache:'no-store'`; Cloudflare manda `max-age=0, must-revalidate` con ETag, así que revalidar costaría un 304; medido ~37 KB comprimidos de núcleo más logo de 56647 B redescargado en segundo plano en cada carga.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** `cache:'no-cache'` (revalidación condicional) en ambas ramas manteniendo fallback sin red.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #82 — HTML no-vivo y claves con query en el SW: /panel y /pieza/* nunca se cachean y los utm multiplican entradas (confirmado, media)
- **Evidencia:** `sw.js:13-18` VIVO solo index/datos/app.js/estilos y rutas con `/`; `/panel`, `/pieza/*` y `/privacidad` caen en la rama de fotos que solo guarda `image/*`, offline dan error del navegador y online se sirven cache-first viejos una visita; `c.put`/`caches.match` sin `ignoreSearch` (`sw.js:42,57`) guardan una copia por combinación pieza+utm para siempre; `CACHE='amelies-v1'` y sw.js sin cambios desde 2026-12-03 con 68 commits después, la limpieza/recarga nunca corren.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** navegaciones network-first con fallback a index cacheado, `ignoreSearch` y guardar sin query, subir versión de CACHE o inyectar hash del commit al desplegar.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #83 — Anchos fijos sin srcset: el visor pide 1000 px en el teléfono y la rejilla 400 px siempre (confirmado, baja)
- **Evidencia:** `app.js:145` rejilla/hero/novedades siempre 400, `app.js:557` visor siempre 1000, sin `srcset`/`sizes` ni DPR; tarjeta móvil 160 px y visor útil ~330 px.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** `srcset` 200/400/700/1000 con `sizes` o ancho por contenedor×DPR redondeado a la lista cerrada del Worker.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #84 — Peso inicial desproporcionado: logo de 56,6 KB precargado y 68,7 KB de fuentes Google (confirmado, baja)
- **Evidencia:** `index.html:15` preload de `logo.jpg` 640×640 mostrado a 220/40/120 px, recurso más pesado de la primera carga; Nunito 39152 B + Great Vibes 29596 B y Great Vibes solo se usa en el h1.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** logo redimensionado <20 KB, quitar o ajustar preload, subset/autohospedar fuentes o system-ui para Nunito.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #85 — Cuota Workers gratis compartida: ~500 visitas completas agotan los 100k/día (confirmado, baja)
- **Evidencia:** una visita que recorre el catálogo genera ~193 peticiones a workers.dev (96 fotos + 96 vistas + resumen); Workers Free son 100.000/día por cuenta compartidas por los 4 workers.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** cachear fotos, agrupar eventos `vista` en lotes y cachear `/resumen` unos minutos.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 11 — Generación, despliegue, CI y reproducibilidad

#### #86 — `generar.py` no valida referencias de galería/destacados/novedades ni que la foto de galería esté oculta (confirmado, media)
- **Evidencia:** `herramientas/generar.py:76-87` copia `galeria` sin comprobar existencia ni `oculta:true`; `generar.py:190-196` copia destacados/novedades sin validar contra piezas visibles; es la causa raíz de Ronaldo repetido y pasaría igual con una foto renombrada.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** validar antes de escribir y salir con error nombrando la referencia rota.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #87 — Colisión de slug silenciosa: nombre duplicado solo avisa y sigue (confirmado, baja)
- **Evidencia:** `generar.py:68-77` imprime AVISO sin salir; slug = nombre base sin extensión y la página se escribe por slug, así que `appa.png` junto a `appa.jpg` genera dos entradas `slug=appa`, una sola página (la última) y likes/comentarios mezclados; prueba en /tmp terminó OK con 98 fotos y 97 páginas.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** fallar con error si un slug ya existe, nombrando los dos archivos.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #88 — Slug sin validar ni escapar en la página de pieza (confirmado, baja)
- **Evidencia:** `generar.py:112-127,145-151` escapa título/descripción pero inserta el slug crudo en og:url, canonical, refresh, href y el string JS; prueba con `gorro "roto" ñ.jpg` genera atributos y JS rotos; hoy los 102 nombres cumplen `[a-z0-9-]`.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** validar `^[a-z0-9-]+$` y fallar indicando el archivo a renombrar.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #89 — Dist de Cloudflare manual e incompleto: faltan robots.txt, sitemap.xml y favicon.svg; sobra contenido.json (confirmado, media)
- **Evidencia:** curl a `/robots.txt`, `/sitemap.xml` y `/favicon.svg` devuelve el index HTML aunque existen correctos en el repo; `/contenido.json` devuelve 200 JSON que el runtime no lee (`app.js:1248` solo lee datos.json); sin wrangler, `_headers`, `_redirects` ni script de despliegue CF en el repo; todo `max-age=0 must-revalidate`, también fotos y logo.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** único script de build por allowlist (incluir robots/sitemap/favicon/404, excluir contenido.json), `_headers` con max-age largo para fotos/logo y verificación post-despliegue de hashes.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #90 — Espejo GitHub Pages solo redirige el index: panel, datos y pieza siguen vivos y el enlace de pieza pierde la pieza (confirmado, baja)
- **Evidencia:** `.github/workflows/publicar.yml:34-40` copia todo el sitio y solo sobrescribe index/404 con redirigir.html; curl a github.io `/panel.html` y `/datos.json` devuelve 200 y `/pieza/appa.html` refresca a `/?pieza=appa` en la raíz de github.io; se publican 8,4 MB de fotos solo para redirigir.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** publicar en GitHub solo la redirección, o que preserve path+query hacia Cloudflare y la plantilla apunte a la URL absoluta del sitio principal.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #91 — Sin puerta de verificación en CI: se despliega sin tests, sintaxis ni check de sincronía (confirmado, media)
- **Evidencia:** `publicar.yml:31-49` solo copia, corre generar.py y despliega; 0 tests y ningún package.json con app.js de 1341 líneas y ~954 líneas de JS en línea en panel.html; la regeneración automática solo corre en la copia de GitHub que redirige, así que subir una foto sin regenerar deja el sitio principal sin la pieza con CI en verde; sin smoke post-despliegue del sitio ni workers (el keepalive solo mira Supabase y el soft-404 ni avisaría).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** job verificar previo (node --check de app.js/sw.js/workers/JS en línea, JSON válido, generar.py en seco), regenerar y fallar si hay diff en datos.json/pieza, y cron smoke mínimo de `/`, datos.json, una `/pieza/` y el Worker de fotos.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #92 — Workers sin despliegue en el repo y `amelies-eventos` sin código: deriva indetectable (confirmado, media)
- **Evidencia:** `herramientas/workers/` solo contiene buscar/fotos/tarjetas, sin wrangler.toml ni workflow que los despliegue; el Worker de eventos y su cron afirmado en `docs/plan-futuro.md:102-103` no están en el repo (grep scheduled = 0), igual que bindings IMAGES/BROWSER/AI/VECTORIZE/D1.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** versionar los 4 workers con wrangler.toml por worker y despliegue por CI, o registrar el hash desplegado manualmente.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #94 — Índice Vectorize desfasado y sin límites: 101 indexadas frente a 96, slugs fantasma y sin etiquetas (confirmado, baja)
- **Evidencia:** `docs/plan-futuro.md:94` dice 101 piezas indexadas y datos.json tiene 96; `/buscar` en vivo devolvió un slug ausente del catálogo; el Worker solo hace upsert sin borrado ni sincronización con el panel; sin umbral de parecido ni límites de q/n una búsqueda sin sentido devuelve 8 piezas (0.436-0.392); 0 campos de etiqueta en 96 piezas y el formulario del panel sin campo de etiquetas.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** reindexar con borrado de huérfanos y sincronizar panel, umbral ~0.45, q≤120 y n≤12, etiquetas de ocasión/destinatario revisadas antes de conectar (sin conectar hasta el sí pendiente).
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #95 — Código duplicado ya divergido: supaFetch, sesión, arranque acoplado y constantes (confirmado, media)
- **Evidencia:** `app.js:627-652` supaFetch sin timeout frente a `panel.html:331-355` con corte de 12 s y el catálogo espera en serie a productos del panel (`app.js:1249-1256`); la sesión compartida tiene forma distinta (el panel la guarda sin correo y puede quedarse en «cargando» si falta id, `panel.html:463-490`); `iniciarCuenta()` síncrono antes del fetch y catch único que culpa a datos.json (`app.js:1230,1243-1246`); `cargarTodo` todo-o-nada sin devolver promesa y ayuda `boton` triplicada (`panel.html:586-606,661,718,785`); constantes duplicadas ya divergidas («101 piezas» en `panel.html:769` frente a 96, WhatsApp en 5 sitios, categorías en 3 con nombres distintos).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** módulo compartido de Supabase/sesión con la misma forma, pintar catálogo sin esperar al panel, aislar módulos con try/catch, `allSettled` por sección y una sola fuente para número/categorías/conteo.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 12 — Accesibilidad

#### #96 — Tarjetas y miniaturas solo clicables: visor inalcanzable por teclado (confirmado, alta)
- **Evidencia:** `app.js:442` tarjeta `<figure>` con click, `app.js:202` img del hero con click y `app.js:422` preview `<p>` con click, sin tabindex/role/keydown; solo quedan alcanzables corazón/comentar/compartir/WA.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** foto en `<button>` o enlace real con `aria-label` «Ver <pieza> en grande» sin anidar los botones sociales, y preview como `<button>`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #97 — Diálogos aria-modal sin trampa ni gestión de foco; WA flotante invisible enfocable (confirmado, alta)
- **Evidencia:** `index.html:217,243` role=dialog aria-modal pero `abrirVisor`/`abrirCuenta` no hacen focus/trap/restore; `.wa-flotante` con `opacity:0` sin visibility/hidden/tabindex (`estilos.css:275-284`) recibe Tab y se anuncia duplicado.
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** guardar disparador, enfocar al abrir, atrapar Tab, restaurar foco y `visibility:hidden`/`inert` en el flotante oculto.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #98 — Contraste insuficiente en CTA WhatsApp/rosa y texto rosa pequeño (confirmado, alta)
- **Evidencia:** cálculo WCAG propio: blanco/#25d366=1.98:1, blanco/#d96a8b=3.29:1 en texto de 13.5-15 px, #c24e74 sobre rosa suave 4.03:1; mínimo AA texto normal 4.5:1 (`estilos.css:3,12,31,42,45,171,198,213`).
- **Escenario:** el descrito en el título y la evidencia; severidad final alta tras verificación adversarial.
- **Arreglo mínimo:** oscurecer fondos de CTA/filtro hasta ≥4.5:1 con blanco o texto oscuro sobre verde/rosa claro.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #99 — Carruseles automáticos no pausan con foco y reduced-motion se ignora en flechas y a mitad de sesión (confirmado, media)
- **Evidencia:** hero cada 5 s, novedades cada 3.5 s y galerías cada 3.2 s con pausa solo mouseenter/touchstart, sin focusin ni botón de pausa; tacto o flecha paran novedades sin reanudar; `scrollTo` con `behavior:'smooth'` incondicional (`app.js:230,232,240`) y `matchMedia` sin listener `change`; miniaturas del hero solo clic en img, cambian bajo el dedo.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** pausar con focusin/touch y reanudar tras inactividad, botón pausa visible, `behavior:'auto'` con reduced-motion y listener de cambio, miniaturas en `<button>`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #100 — Estado y pieza no anunciados: filtros/like sin aria-pressed y nombres genéricos repetidos (confirmado, media)
- **Evidencia:** `fijarFiltro` solo alterna clase (`app.js:271-276`); etiquetas idénticas en cada tarjeta («Comentar esta pieza», «Preguntar por WhatsApp») y puntos de galería sin `aria-current`; ningún `aria-pressed`/`aria-current` en app.js.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** `aria-pressed` en filtros y corazón, `aria-current` en el punto activo y etiquetas con el título de la pieza.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #101 — Objetivos táctiles por debajo de 24 px: puntos del visor 9×9 y acciones pequeñas (confirmado, baja)
- **Evidencia:** `estilos.css:468` `.visor-punto` 9×9 sin padding (WCAG 2.5.8 AA exige ≥24×24); preview ~17.6 px de alto, comentar/responder ~25-30 px, cerrar hoja 36×36 y lupa 38×38.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** área táctil de 44×44 con padding/pseudo-elemento manteniendo el punto visual de 9 px.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 13 — UX móvil y fricción de venta

#### #102 — Cabecera fija de ~109 px en móvil tapa las anclas, sin navegación y lupa que zooma en iOS (confirmado, media)
- **Evidencia:** `estilos.css:475` WhatsApp y lupa apilados en columna con cabecera sticky y `scroll-margin-top:84px` (`estilos.css:29`), cálculo ~109 px reales; enlaces de sección ocultos a ≤760 px sin menú (`estilos.css:392`); lupa 38×38 a 6 px de WhatsApp, foco a 450 ms fijo y buscador de 15 px que provoca zoom en iPhone (`estilos.css:158-160,476`, `app.js:1296-1300`).
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** una sola fila en móvil o menú con las 4 secciones, `scroll-margin-top` igual a la altura real, lupa de 44-48 px separada, buscador a 16 px y foco al terminar el desplazamiento.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #103 — El flotante de WhatsApp duplica el WhatsApp fijo de la cabecera y tapa acciones (confirmado, baja)
- **Evidencia:** cabecera sticky con WhatsApp siempre visible y flotante `fixed right:18px bottom:18px` sin safe-area (`estilos.css:275-283`) que solo se oculta mientras el CTA del hero es visible; tapa Pedir/compartir de la tarjeta inferior y los CTA de grupo/cierre.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** en móvil dejar uno solo, esconder el flotante sobre cierre/grupo y con teclado abierto, `bottom` con `env(safe-area-inset-bottom)`.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #104 — Sin estado listo/encargo ni plazo por pieza (confirmado, media)
- **Evidencia:** `index.html:152` dice que las piezas se hacen por encargo o están listas, pero 0/96 piezas tienen campo estado/plazo en datos.json y la tarjeta solo muestra nombre, categoría y a veces «Más pedido». Sin precios ni envíos, la inmediatez de recogida es la palanca invisible.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** campo estado y plazo orientativo por pieza/categoría en datos/panel, chip en tarjeta y filtro «Listos para recoger».
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #105 — Mensaje de WhatsApp solo pregunta precio y FAQ sin pago, anticipo ni punto exacto de encuentro (confirmado, media)
- **Evidencia:** `app.js:129-131` mensaje fijo «me interesa X. ¿Me dices el precio?» sin fecha, personalización ni recogida; FAQ (`index.html:182-200`) sin pago/anticipo (grep pago|efectivo|transferencia = 0); recogida solo «parque Calixto García» sin punto de referencia (`index.html:120-122,144,195`). El precio sigue por chat y la recogida solo en el parque.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** plantilla que pida precio, si está lista/cuánto tarda y acordar recogida, chips opcionales de fecha/personalización en el visor, FAQ de pago/anticipo confirmada por la dueña y punto de encuentro concreto.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #106 — Tamaño vacío en las 96 piezas pese a que el precio depende del tamaño (confirmado, media)
- **Evidencia:** conteo de datos.json: `tamano` con valor en 0/96; `app.js:522-525` oculta la línea del visor si está vacío, así que nunca se muestra; la FAQ dice que el precio depende de «la pieza, el tamaño y los materiales».
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** rellenar con medidas reales confirmadas por la dueña, sin inventarlas, empezando por amigurumis y ramos; mostrarlo también en la tarjeta.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #107 — El CTA de WhatsApp del visor queda bajo el pliegue en móvil pequeño (confirmado, media)
- **Evidencia:** imagen del visor hasta 52vh (`estilos.css:259`) y antes del botón van título, chip, descripción, tamaño, Instagram y fila social (`index.html:226-234`); a 360×640 exige scroll interno.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** botón fijo al pie del visor en móvil o imagen ~40vh en pantallas bajas.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

### Lote 14 — Contenido, textos y crecimiento

#### #108 — Textos de categoría invisibles y contradicciones único/igual y «todas» frente a «casi todo» (confirmado, baja)
- **Evidencia:** `contenido.json:15-59` define subtítulo/dato/nota de las 8 categorías y ningún JS los renderiza (solo se copian a datos.json), con promesas y erratas latentes («Cada par es único», «salen regalados», «piezecitos»); `index.html:111` «No hay dos trabajos iguales» frente a «te tejo una igual» y «Todas las piezas pueden personalizarse» (`index.html:207`) frente a «casi todo» (`index.html:119`).
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** renderizar esos textos tras corregirlos o borrarlos de los datos; unificar a «casi todo se personaliza» sin prometer unicidad.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #109 — Descripciones con plantilla IA repetida, errores visibles y español no neutro (confirmado, media)
- **Evidencia:** 8 de 12 aretes dicen «tarjeta kraft» y 7 «lámina» con la misma fórmula que describe el fondo y no el gancho (`contenido.json:154-211`); erratas «media mitad», «modelos posible», «frutillas» en manzana/uva, mezcla galleticas/dona/scrunchies/patucos/cake-rolls/bouquet/gamer sin sinónimos en el buscador; muletillas cuantificadas (ternura 7, perfecto 7, «del taller» 12, ~221 diminutivos) y títulos/descripciones duplicados en pollitos/capibaras.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** reescribir aretes hablando de la pieza, corregir erratas, neutralizar títulos o añadir sinónimos, podar muletillas y diferenciar duplicados por su disfraz.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #110 — Portada desactualizada: 87 piezas estáticas frente a 96 y meta que omite 4 de 8 categorías (confirmado, baja)
- **Evidencia:** `index.html:80` «87 piezas» corregido solo con JS (`app.js:173-175`); datos.json total 96; meta/hero solo nombran amigurumis, ramos, aretes y llaveros, omitiendo gorros, bolsos, patucos y accesorios.
- **Escenario:** el descrito en el título y la evidencia; severidad final baja tras verificación adversarial.
- **Arreglo mínimo:** actualizar la cifra estática o quitarla y mencionar las categorías nuevas o una fórmula que no caduque.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #111 — Sin colecciones por ocasión/destinatario/temporada: buscar «regalo cumpleaños/novia/pareja» devuelve 0 (confirmado, media)
- **Evidencia:** filtros solo por las 8 categorías de producto y sinónimos solo de producto (`app.js:262-296`); simulación: «regalo cumpleanos», «regalo novia», «regalo pareja», «san valentin», «dia de las madres» y «para ella» dan 0 pese a que el hero vende «Regalos tejidos».
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** etiquetas ocasión/destinatario/temporada por pieza, colecciones tocables encima del catálogo y sinónimos de ocasión en el buscador, sin precios.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

#### #112 — Sin prueba social de entregas reales: 1 comentario y 10 me gusta en todo el catálogo (confirmado, media)
- **Evidencia:** consulta viva a Supabase: `conteos_comentarios` 1 fila con n=1 y `conteos_me_gusta` suma 10 entre 10 piezas; grep testimonio/entregada/reseña/cliente = 0; «Sobre el taller» solo habla del proceso.
- **Escenario:** el descrito en el título y la evidencia; severidad final media tras verificación adversarial.
- **Arreglo mínimo:** sección «Entregas del taller» con foto y cita breve de clientes reales con su permiso, empezando con 3; nada inventado ni cuentas falsas.
- **Comprobación:** repetir la evidencia citada (código, curl, simulación sobre `datos.json` o medición) tras el arreglo y confirmar que el escenario ya no se reproduce; re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar.

## 9. Siguientes pasos concretos

1. **Arreglar el XSS #1 y el proxy #5** (ambos XS, exposición pública): escapar en `panel.html`, sanear `utm_source`, allowlist y `w` cerrado en `amelies-fotos`; comprobar con búsqueda `<b>` literal y los tres curl del proxy.
2. **Cerrar el bloqueo de admin #13 y la tarjeta OG #37**: `comprobarAdmin` contra `admins`/`es_admin()` con cinturón de última palabra; Cache API por slug, `no-store` en error y respaldo a foto original; comprobar reentrando tras vaciar en prueba y con dos peticiones seguidas al mismo slug.
3. **Desacoplar el arranque #57 en su versión mínima**: timeout en `supaFetch`, lupa atada al arrancar y rejilla con datos locales; comprobar bloqueando Supabase.
4. **Arreglar el buscador #53 con test**: normalizar antes de sinónimos, corregir `honguitos`; la lista champiñón/muñecos/carteras/abeja/tortuga/pez/gatos/hongos queda como casos de prueba sobre `datos.json`.
5. **Antes de la próxima tanda de Facebook, `utm_campaign` por grupo (#74)** y anotar miembros del grupo antes/después; es lo único que se pierde cada día sin arreglo posible a posteriori.
6. **Pasada única de service worker #80+#79** (timeout 2–4 s, runtime-cache de fotos con tope, subir versión de `CACHE`) y prueba offline/red estrangulada en Chromium.
7. **Accesibilidad #96+#97+#98**: teclado en tarjeta/hero/preview, foco del modal y flotante invisible, y OK de marca para oscurecer verde/rosa hasta AA 4,5 re-midiendo con la fórmula WCAG.
8. **Exportar el esquema de Supabase a `supabase/schema.sql` (#7) y cerrar los 7 inciertos de BD** leyéndolo, sin tocar producción; en la misma sesión verificar el cron de Cloudflare y la fecha límite de 60 días (#93).
9. **Decisiones P1 en una tanda con Alain** (§4): backup restaurable (#11), SEO sí/no (#42/#38/#41), R2 o solo Cache API (#37), promesa offline (#79–82), privacidad sin contraseña (#69–71/#76), caducidad de sesión del panel (#24) y taxonomía del buscador (#53–55/#111).
10. **En paralelo, P2 que abarata el resto**: CI con puerta y Workers versionados (#91/#92/#89/#90), renovación de sesión entre pestañas (#19–21) y moderación más allá de 300 (#10) antes de que el volumen la haga urgente.
11. **Pedir a Amelia los datos que bloquean P3** —medidas reales (#106), estado/plazo (#104), anticipo/pago/punto exacto en el parque (#105), voz para descripciones (#109) y permiso para prueba social real (#112)— sin inventar ninguno mientras tanto.
12. **Calendario de vigilancia §5C**: semanal `/resumen`, comentarios frente a 300 y keepalive; mensual cuotas, restauración de backup y smoke post-despliegue; retest inmediato al primer síntoma (429, admin fuera, comentario que desaparece, insignia no asignada).

Nada de lo anterior se ha implementado en esta auditoría. Cada arreglo, cuando se haga, debe re-verificar comentarios, corazones, compartir, visor y panel antes de desplegar, y decir con claridad qué se probó y qué no (sin prueba en teléfono real, eso queda sin probar).
