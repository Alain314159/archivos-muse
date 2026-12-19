# Estado de los 103 confirmados + 9 inciertos — integración Enjambre ronda 4, 2026-12-19

Repo: `~/workspace/amelies-handicrafts-review` (sin commit, sin despliegue: lo hace el líder tras revisar).
Fuentes: informes de las 6 zonas ronda 4 (panel, app, web, infra, supabase, workers), 2 verificadores ronda 4 y verificación de integración corrida hoy. El integrador cerró en código el P1 y los 6 P2 de los verificadores (abajo); lo que depende de aplicar la migración ronda 4 o de ejecutar scripts en producción sigue parcial, no se maquilla.

## Conteos ronda 4

- **Arreglados: 92** · **Arreglados parciales: 8** · **Bloqueados por datos: 3** · **Bloqueados por decisión/secretos: 0** · **Pendientes sin tocar: 0**
- Total confirmados: 103. Ronda 3 era 72/22/4 datos/5 decisión/0. Ronda 4 mueve a arreglado 16: de parciales #15, #17, #19, #20, #21, #24, #61, #77, #78, #79, #84, #85 y de bloqueados #38, #67, #89, #92. #63 y #71 salen de bloqueado-decisión a parcial (código completo en todas las zonas; falta aplicar la migración ronda 4). Parciales que quedan: #6, #11, #26, #59, #63, #64, #68, #71, #74, #94, #95, #105. Bloqueados por datos de Amelia: #104, #106, #112.
- #15/#17/#67 suben por evidencia del líder: migración ronda 2 aplicada en producción y panel conectado a la RPC `perfiles_admin()` (columnas video/video_texto vivas). #89 sube por despliegue manual ya hecho con el dist por lista blanca; #92 por los 4 `wrangler.<worker>.toml` en el repo con bindings reales verificados por API Cloudflare de solo lectura.

## Integración ronda 4 corrida

- `python3 herramientas/generar.py` OK (regenerado sin cambios: 96 piezas, 96 páginas `/pieza/`, sitemap 98 URL; datos.json/pieza/sitemap idénticos).
- `node herramientas/verificar/verificar.mjs`: **VERDE 12/12 exit 0** (sintaxis, json, buscador, xss, generar, enlaces 1153, contraste, pieza-panel, sw-cors, telemetria-lote, resumen-celdas, cabecera-320).
- `node --check` OK: app.js, sw.js, functions/_middleware.js, herramientas/workers/reindexar.mjs, verificar.mjs y los 4 workers. `bash -n` backup.sh OK, `py_compile` descargar-storage.py+generar.py OK, 4 wrangler.*.toml parsean (tomllib), publicar.yml parsea (yaml), `git diff --check` OK.
- Pruebas del integrador: harness DOM mínimo de privacidad (app.js arranca sin catálogo, botón #borrar-cuenta conectado, aviso sin sesión y, con sesión guardada, POST a la RPC + aviso de éxito; 0 fetch de datos.json) y limpieza-d1.sql contra SQLite sembrada (8 filas → quedan 4: la categoría nueva del panel sobrevive, tipo NULL borrado, valor en claro anulado).
- Sin commit ni despliegue. No probado en navegador real ni contra Supabase/Cloudflare/D1 producción; migración ronda 4 preparada SIN aplicar (aplicarla tras backup real con secretos en entorno); reindexar Vectorize y limpieza D1 sin ejecutar en producción; middleware Pages sin prueba viva (HTMLRewriter/wrangler reales). Verificar comentarios/corazones/compartir/visor/panel antes de desplegar.

## P1 que quedan (0 en código)

- Ninguno. El P1 de los verificadores (integración #71 rota: privacidad.html cargaba app.js sin conectar #borrar-cuenta y atarVisor lanzaba TypeError sin visor) quedó cerrado en integración: app.js conecta #borrar-cuenta/#borrar-cuenta-estado con el mismo borrarMiCuenta del diálogo (aviso si no hay sesión Google, confirm, guard en vuelo, RPC, cierre solo de esa sesión, aviso único-admin) y no arranca catálogo/visor/eventos/social sin #rejilla. Probado con harness DOM (arriba).

## P2 que quedan (0 en código; eran 6 de verificadores, cerrados en integración)

- Panel #63: cupo validado 1..100000 y cierra_en > creado_en (en evento nuevo, fecha futura) antes de guardar; ya no sale el mensaje engañoso de «aún no habilitados» por esos casos.
- publicar.yml: fuera `cp -r functions _dist/` (wrangler compila el functions/ de la raíz donde se ejecuta; en el dist quedaba como asset servible) y `_dist/_routes.json` limita las Functions a `/` y `/index.html`; la comprobación exige functions/_middleware.js en raíz, _routes.json en dist y que _dist/functions no exista.
- sw.js: navegaciones con ?pieza=/?evento= no se guardan bajo la clave sin query (el HTML con OG reescrito ya no envenena la copia de /).
- limpieza-d1.sql: la categoría fuera de la base ya no se borra (puede ser categoria_slug dinámica del panel; se lista para revisar y el DELETE queda comentado) y tipo NULL se cuenta y se borra (antes NOT IN lo dejaba pasar; el UPDATE de valor también lo cubre).
- functions/_middleware.js: fallback logo declara og:image 400x400 (era 640, falso tras #84).
- Migración ronda 4: dedupe de comentarios se salta si texto_norm queda vacío (solo emoji/puntuación ya no se rechaza como duplicado de otro emoji distinto).

## Tabla de los 103 confirmados

| # | Hallazgo | Estado | Evidencia / qué falta |
|---|---|---|---|
| #1 | XSS almacenado en Estadísticas del panel vía telemetría sin escapar (búsquedas, origen, pieza) | arreglado | panel: escape texto/esc + CSP; app: utm_source saneado; workers: validación. Puerta xss VERDE en integración |
| #3 | Enlace de video del visor sin lista blanca de esquema (`javascript:`) | arreglado | app: video solo https real sin href si no; generar.py bloquea javascript:/http: en origen |
| #4 | `amelies-buscar` vivo con `/indexar` público sin autenticación | arreglado | workers: /indexar exige INDEXAR_CLAVE, sin secreto 503; CORS sitio, ritmo |
| #5 | `amelies-fotos` es un proxy abierto: `src` y `w` arbitrarios | arreglado | workers: allowlist + ACAO * en 200/error/caché/OPTIONS; ronda 3: src sin query/hash (misma clave foto-v3), extensión de imagen obligatoria, %2f/%5c rechazados |
| #6 | Eventos de telemetría forjables sin lista blanca: «Más pedido» manipulable | arreglado-parcial | lista blanca+lote+tope wa, lote parcial con fallidos:[índices] y app reenvía solo fallidos (ronda 4, sin duplicar guardados); herramientas/workers/limpieza-d1.sql lista sin ejecutar (respaldo→conteos→DELETE solo de lo rechazado, categoría del panel y piezas solo se listan; probada en SQLite sembrada); falta correr la limpieza física en D1 producción |
| #7 | Políticas RLS, grants, vistas y triggers de Supabase no versionados en el repo | arreglado | supabase: docs/supabase-esquema.md + schema.sql sanitizado (7 tablas, 28 políticas) |
| #10 | Moderación ciega más allá de 300 comentarios / 30 públicos | arreglado | panel: moderación paginada 50 count=exact, conteos exactos |
| #11 | Sin backup de base de datos, esquema ni Storage en plan gratuito sin backups automáticos | arreglado-parcial | ronda 4: backup.sh ejecutable sin secretos en repo (escritura atómica .parcial, sin credenciales Storage falla salvo BACKUP_SIN_STORAGE=1, exige pg_dump>=17, --verificar sin secretos con SHA256SUMS+pg_restore --list), descargar-storage.py con reintentos y atómico, E2E real contra PG local+Storage simulado con restauración y conteos; falta 1ª corrida en producción con SUPABASE_DB_URL+service_role en entorno |
| #12 | Pausa de Supabase deja el catálogo sin fotos pese a existir copia local en Pages | arreglado | app: fallback foto Worker→Supabase→copia local en miniatura/visor/hoja/galería |
| #13 | `comprobarAdmin` bloquea al admin real si `palabras_filtro` queda vacía | arreglado | panel: comprobarAdmin contra tabla admins, distingue red de no-admin |
| #15 | Añadir admin sin confirmación y confirma «ya tiene acceso completo» sin verificar el correo | arreglado | ronda 4: migración ronda 2 aplicada en producción y panel conectado a RPC perfiles_admin() solo-admin (evidencia del líder); cruce por correo verificado |
| #16 | Error de red/timeout al entrar se diagnostica como cuenta equivocada y manda entrar como Alain | arreglado | app+panel distinguen red de cuenta equivocada, botón Reintentar sin re-entrar ni nombrar cuenta |
| #17 | Insignia asignable solo por `@usuario` sin correo: Amelia no aparece hasta crear perfil | arreglado | ronda 4: como #15, migración aplicada + RPC perfiles_admin() en panel; Amelia aparece por correo antes de crear perfil |
| #18 | Quitar acceso e insignia no verifican filas afectadas: un no-op de RLS parece éxito | arreglado | exigirFilas return=representation con select acotado en admins/insignia y resto de mutaciones; avisos visibles |
| #19 | Sin renovación durante la sesión abierta ni reintento ante 401: al expirar el token todo falla pareciendo logueado | arreglado | renovación programada app+panel, reintento 401, pestaña dormida adopta sesión guardada; ronda 4 panel: éxito de refrescarSesion compara localStorage antes de guardar (adopta sesión de otra pestaña, no resucita tras cierre ajeno, mismo refresh parte de campos nuevos) y Lock hacer(false) verificado |
| #20 | Un fallo transitorio de red al refrescar borra la sesión guardada | arreglado | red/5xx no borra sesión, solo invalid_grant con re-adopción; ronda 4: mismos cierres de panel que #19 |
| #21 | Carrera de refresco entre pestañas y logout que no se refleja en la otra pestaña | arreglado | Web Locks+storage+online, adopta guardada caducada, caducar nunca borra una guardada distinta; ronda 4: mismos cierres de panel que #19 |
| #24 | Refresh token persistente en localStorage sin caducidad local ni reautenticación para el panel | arreglado | panel caducidad 4h + renovación 5 min antes, despertar renueva; ronda 4: mismos cierres de panel que #19 |
| #25 | Respuestas huérfanas invisibles al ocultar o borrar la raíz | arreglado | placeholder huérfanas en tienda, aviso CASCADE real y ocultar aclara; ronda 3: contarRespuestas fallo=-1 y avisa antes de ocultar y antes del CASCADE al eliminar |
| #26 | Enter repetido duplica comentarios: sin guard en vuelo ni anti-spam visible | arreglado | guard en vuelo+anti-spam visible en app; ronda 4: trigger limitar_comentarios en migración (dedupe mismo autor+pieza/evento+padre+texto normalizado 60 s, rate-limit 5/min 10/h 30/día con advisory lock, creado_en del servidor, admin exento de rate no de dedupe; dedupe se salta si texto_norm vacío) probado en PostgreSQL local; falta aplicar migración ronda 4 |
| #29 | La hoja de comentarios pierde el borrador al cerrar/reabrir y el modal no atrapa el foco | arreglado | borrador hoja/visor/evento/respuestas sobrevive reconsulta con foco/selección; ronda 3: preview sin inline que pisaba CSS y CSS !important 13px/36px |
| #30 | Publicar/ocultar/eliminar y filtro fallan en silencio en el panel | arreglado | exigirFilas en publicar/ocultar/eliminar/filtro/eventos/productos + avisos, sin fallos silenciosos |
| #31 | Doble toque sin serializar deja el corazón opuesto a la BD | arreglado | corazón serializado, 409 revierte el +1 optimista, mantiene misLikes y resincroniza conteo autoritativo |
| #32 | La carga inicial pisa el toque optimista y deja el like imposible de quitar | arreglado | carga inicial no pisa toques ni sesiones cambiadas |
| #33 | Sin resincronización entre pestañas o dispositivos | arreglado | resync social al volver/enfocar y entre pestañas vía storage |
| #34 | Corazón sin estado accesible | arreglado | aria-pressed y etiquetas con título en corazón/filtros/puntos/comentar/compartir/pedir |
| #35 | Los conteos de comentarios no bajan al borrar ni suben al comentar en un evento | arreglado | conteos bajan al borrar (con preview) y suben en evento |
| #36 | Repintados completos de las 96 tarjetas: al llegar el ranking y en cada tecla del buscador | arreglado | ranking solo añade chip sin repintar, fragment/unobserve, puntuar una vez |
| #37 | Tarjeta OG del Worker: 429 en la 2ª petición, sin caché de borde y error cacheado como jpeg | arreglado | workers: solo slugs catálogo, caché por slug, fallo=302 no-store sin cachear error |
| #38 | Piezas del panel se comparten con OG genérico del logo, sin foto ni título de la pieza | arreglado | ronda 4: functions/_middleware.js reescribe title/description/og:*/twitter:*/canonical para ?pieza= del panel (imagen Worker tarjetas 1200x630, logo 400x400 si sin foto) con passthrough ante fallo/slug raro; harness 7 grupos OK; falta despliegue y prueba viva Pages del líder. ?pieza= de catálogo pasa genérico por diseño (OG en /pieza/<slug>) |
| #39 | Visor sin botón compartir: re-compartir desde la URL da OG genérico y arrastra el utm ajeno | arreglado | botón compartir en visor con fallback visible; OG genérico sigue #38 |
| #40 | Fallback de compartir falla en silencio si share/clipboard rechazan o no existen | arreglado | fallback compartir visible, AbortError≠error, copiar o prompt con enlace |
| #41 | Soft-404: cualquier URL inexistente devuelve 200 con index.html | arreglado | aviso Esa pieza ya no está y prefijo GH quitado; ronda 3: fallo de red del panel avisa conexión con Reintentar, no anuncia borrada ni borra ?pieza= (puerta pieza-panel lo protege) |
| #42 | Sitemap con 1 sola URL, sin enlaces internos y páginas `/pieza/` no indexables | arreglado | infra+web: /pieza/ con contenido, sitemap 98 URL, robots, meta/canonical; regenerado en integración |
| #43 | OG de portada cuadrado 640×640 sin dimensiones ni twitter:card | arreglado | web: OG completo con dimensiones/alt/locale + twitter:card |
| #44 | Novedades muestra Cristiano Ronaldo 3 veces: 3 de 12 son fotos de galería ocultas | arreglado | integración: novedades sin las 3 ocultas (padre llavero-pollitos), datos.json regenerado, generar.py valida |
| #45 | Hero rota y precarga las 96 piezas a 400 px sin pausa fuera de pantalla, pestaña oculta, tacto ni Save-Data | arreglado | app: pool ≤12, w=220, pausa IO/visibility/touch/foco, Save-Data |
| #46 | Controles del visor se desplazan fuera y el scroll se hereda entre piezas | arreglado | scrollTop=0 visor y controles cerrar/flechas position:fixed+z-index, ya no se desplazan con el scroll |
| #47 | Deslizar no hace nada en 92 de 96 piezas y puede cambiar la foto al desplazar en vertical | arreglado | swipe |dx|>|dy| mueve foto o pieza en bordes/sin galería |
| #48 | Cerrar la cuenta desde el visor desincroniza la pila: el primer atrás o X no cierra el visor | arreglado | pila de capas con id, capas muertas saltadas, sin fantasma cuenta sobre visor |
| #49 | Flechas del teclado escribiendo un comentario cambian de pieza y pierden el borrador | arreglado | flechas/Escape ignorados escribiendo |
| #50 | Precarga inmediata de las dos vecinas a 1000 px en cada apertura del visor | arreglado | precarga solo siguiente en idle/baja prioridad, no Save-Data/2g |
| #51 | Tocar una tarjeta con galería abre el visor en la foto 0; rotación de galerías sin precargar ni fallback | arreglado | abre en foto rotada visible, rotación precarga onload/fallback por foto |
| #52 | Alineación por fila anulada en tarjetas móviles | arreglado | alineación tarjetas por fila restaurada |
| #53 | Buscador: plurales, sinónimos y diminutivos naturales dan 0 o resultados incompletos | arreglado | app+contenido: raíz/sinónimos; puerta buscador VERDE (champiñón=2 muñecos=14 carteras=11…) |
| #54 | Buscador sin relevancia ni límite de palabra: el ruido de descripciones manda sobre el título | arreglado | app: puntuación título>clave/galería>categoría>descripción, raíz corta a inicio de palabra |
| #55 | Variantes de galería invisibles al buscador: «falda» y «conejo» dan 0 | arreglado | app: slug/archivo/galería buscables (falda, conejo salen) |
| #56 | Orden «Más pedidos» sin señal real: chip inalcanzable, clave por título y carrera al cargar | arreglado | ranking /ranking ligero por slug, subcelda <5 sale 0 nunca null (clave ranking-v2) y app normaliza null a 0 en aplicarRanking/compararPedidos, sin NaN |
| #57 | Lupa, buscador, filtros y orden muertos hasta que terminan datos.json y Supabase, sin timeout | arreglado | app: timeout 8 s, controles al arrancar, catálogo local sin esperar Supabase |
| #58 | Fila de filtros en móvil: mayoría de categorías fuera de pantalla y sin pista de scroll | arreglado | filtros envueltos visibles sin scroll oculto, aria-pressed y scroll a la vista |
| #59 | Cola invisible tras los 50 llaveros y destacados/novedades diluidos en la rejilla | arreglado-parcial | chip Nuevo; reordenar categorías/subdividir llaveros es decisión-contenido |
| #60 | Eventos invisibles si datos/productos/Supabase cuelgan: carga acoplada, sin timeout ni reintento | arreglado | panel: timeouts + allSettled por sección; app: carga desacoplada |
| #61 | Sin enlace directo ni compartir para el evento de cajitas | arreglado | ?evento= compartir/scroll; ronda 4: middleware OG propio de evento (su foto validada sin width/height falsos, logo+summary si no hay); falta despliegue/prueba viva como #38 |
| #62 | Estado del evento congelado en la pestaña abierta tras cerrar/agotar | arreglado | app: reconsulta al volver y antes de comentar |
| #63 | Crear un evento lo publica abierto al instante, sin borrador, cupo ni fecha de cierre | arreglado | ronda 4 código completo: panel crea en borrador por defecto (chip, «Publicar evento», cupo/cierra_en con validación 1..100000 y cierra_en>creado_en, solo se envían si hay valor o la fila trae la columna, aviso sin publicar a la fuerza), app filtra borradores y cierra_en pasado=cerrado sin CTA/comentarios también al re-comprobar, cupo/cierra visibles, migración estado borrador/abierto/cerrado+cupo+cierra_en con CHECKs y RLS (borrador solo admin, comentar exige abierto y cierra_en sin pasar) probada en PG local; falta aplicar migración ronda 4 |
| #64 | Slug de producto no garantizado único y borrar/recrear hereda comentarios y corazones | arreglado | panel comprueba restos y avisa heredables sin doble alerta; ronda 4: RPC borrar_restos_pieza(p_slug) solo-admin en migración (borra me_gusta/comentarios, devuelve conteos, no borra productos) probada en PG local; falta aplicar migración y conectar panel a la RPC |
| #65 | Foto huérfana en Storage al reemplazarla o al fallar el guardado; subida sin timeout ni progreso | arreglado | panel: borra foto anterior/huérfana, timeout subida 60 s |
| #66 | Categoría nueva nunca entra en el selector del panel | arreglado | selector categorías desde datos.json y categorías usadas en productos |
| #67 | Piezas del panel nunca pueden enlazar Instagram: formulario sin campo video | arreglado | ronda 4: migración ronda 2 aplicada (columnas video/video_texto vivas, evidencia del líder) y panel con campo Instagram ya sin reintento de respaldo |
| #68 | Enlace Instagram invisible en la tarjeta y telemetría instagram no mostrada por pieza | arreglado-parcial | chip Instagram, worker/panel columna instagram; faltan enlaces Instagram reales de Amelia en 77/96 piezas (datos) |
| #69 | El resumen de telemetría es público y expone celdas de una sola persona | arreglado | worker suprime subceldas 1-4 a null en /resumen y panel pinta celda(null)=<5 en bloque/embudo/tablas/barras/ideas/novedades, conv/pct con null=—, sinWa exige numéricas; codigoIp HMAC-SHA256 con IP_SAL (sin secreto ip=null) |
| #70 | La política de privacidad no declara el identificador persistente, búsquedas literales ni procesadores | arreglado | privacidad sincronizada: resolución exacta enviada y descartada tras tramo, host/etiqueta referrer sin URL completa, claves amelies-vistas-<fecha> y amelies-entrada declaradas |
| #71 | El borrado de cuenta por WhatsApp no verifica que quien lo pide sea el dueño de la cuenta de Google | arreglado | ronda 4: botón «Borrar mi cuenta» en diálogo de cuenta y en privacidad.html (sesión Google verificada, WhatsApp solo respaldo con verificación), RPC borrar_mi_cuenta() solo auth.uid() en migración (único admin rechazado) probada en PG local; P1 de integración cerrado por el integrador (privacidad conecta y no arranca catálogo); falta aplicar migración ronda 4 |
| #72 | El flujo OAuth usa tokens en el fragmento de la URL en vez de código con PKCE | arreglado | OAuth código+PKCE S256, fragmento antiguo fallback; no probado login producción |
| #73 | La telemetría no mide lo que el panel dice: sin evento de entrada, vistas por carga y social mal atribuido | arreglado | vistas únicas pieza/dispositivo/día, track solo con sesión, evento entrada aceptado en worker (TIPOS+=entrada) y botón novedades (BOTONES+=novedades); P3 panel sin etiqueta novedades |
| #74 | Atribución por grupo de Facebook invisible: UTM genérico, origen que no persiste y CTA principal inmedible | arreglado-parcial | app: primer origen persistente, utm saneado/conservado; utm_campaign por grupo en posts FB pendiente |
| #75 | Panel: embudo trata el grupo como paso posterior a WhatsApp y el botón del grupo está enterrado | arreglado | embudo grupo rama paralela % entraron, botón grupo visible+hero y toques novedades ya cuentan en worker; P3 etiqueta novedades en panel |
| #76 | Cada visita pública descarga el resumen completo de estadísticas (16 KB, no-store) solo para «Más pedido» | arreglado | GET /ranking ligero caché 3min + app lo usa primero con caché sesión 10min |
| #77 | Worker de fotos sin caché: cada vista re-descarga el original de Supabase y re-transforma | arreglado | lote {eventos}+worker 50/16KB con fallidos:[índices], fotos caché 1h, SW sin opacas; ronda 4 app: con página visible el lote sale por fetch y reenvía solo los fallidos uno a uno (índices validados sin repetir), sin lista/respuesta no reenvía el lote entero, sendBeacon solo al ocultar/cerrar |
| #78 | Fallback de fotos roto en piezas del panel y ausente en visor y rotación de galería | arreglado | fallback foto panel a original, SW cors/no-cors sin cachear opacas, 404/410 borra copia; ronda 4: guardar/borrar dentro de ev.waitUntil (síncrono previo + encadenado), navegaciones ?pieza=/?evento= no envenenan la copia de /; harness SW OK |
| #79 | El service worker no cachea las fotos cross-origin pese a prometerlo | arreglado | SW cachea fotos cross-origin solo 2xx image/* legible, opaca nunca; ronda 4: mismo cierre waitUntil que #78 |
| #80 | Network-first sin timeout: red lenta deja la página en blanco pese a tener copia en caché | arreglado | infra SW: timeout 3 s sirve copia y actualiza en 2º plano (harness 9/9) |
| #81 | `no-store` anula el ETag del servidor: descarga completa del núcleo en cada visita | arreglado | infra SW: cache no-cache ETag/304, fuera no-store |
| #82 | HTML no-vivo y claves con query en el SW: /panel y /pieza/* nunca se cachean y los utm multiplican entradas | arreglado | infra SW: network-first /panel /privacidad /pieza/*, claves sin query |
| #83 | Anchos fijos sin srcset: el visor pide 1000 px en el teléfono y la rejilla 400 px siempre | arreglado | srcset 200/400/1000+sizes, ancho visor pantalla×DPR |
| #84 | Peso inicial desproporcionado: logo de 56,6 KB precargado y 68,7 KB de fuentes Google | arreglado | fuera preload logo, fuentes recortadas; ronda 4: logo.jpg 640x640/56647 B → 400x400/31491 B (−44%, JPEG progresivo q85) y og:image:width/height 400 en index y middleware |
| #85 | Cuota Workers gratis compartida: ~500 visitas completas agotan los 100k/día | arreglado | lote telemetría y cachés; ronda 4: mismo cierre de lote parcial que #77 (sin reenvíos duplicados) |
| #86 | `generar.py` no valida referencias de galería/destacados/novedades ni que la foto de galería esté oculta | arreglado | generar valida galería/destacados/novedades, video https y rutas fotos/ sin .. |
| #87 | Colisión de slug silenciosa: nombre duplicado solo avisa y sigue | arreglado | infra generar.py: slug único con error |
| #88 | Slug sin validar ni escapar en la página de pieza | arreglado | infra generar.py: slug ^[a-z0-9-]+$ validado |
| #89 | Dist de Cloudflare manual e incompleto: faltan robots.txt, sitemap.xml y favicon.svg; sobra contenido.json | arreglado | dist por lista blanca completo (robots/sitemap/favicon dentro, contenido.json fuera, 404/_headers/_routes.json); ronda 4: despliegue manual ya hecho (evidencia del líder) y functions/ fuera del dist con _routes.json a / y /index.html |
| #90 | Espejo GitHub Pages solo redirige el index: panel, datos y pieza siguen vivos y el enlace de pieza pierde la pieza | arreglado | GH quita prefijo /amelies-handicrafts conservando ruta/query/hash; smoke comprueba espejo |
| #91 | Sin puerta de verificación en CI: se despliega sin tests, sintaxis ni check de sincronía | arreglado | publicar.yml ejecuta verificar.mjs (12/12) antes de publicar; ronda 3: pieza-panel ejecuta arranque real de app.js en vm (5 escenarios, 3 mutaciones la ponen roja); queda sin cobertura supabase en la puerta |
| #92 | Workers sin despliegue en el repo y `amelies-eventos` sin código: deriva indetectable | arreglado | amelies-eventos.js en repo; ronda 4: 4/4 wrangler.<worker>.toml (buscar/eventos/fotos/tarjetas) con main, compatibility_date y bindings reales verificados por API Cloudflare de solo lectura (AI+VECTORIZE amelies-piezas, D1 amelies-eventos, IMAGES, BROWSER), secretos solo nombrados; nota: STATS_KEY existe en producción y el código no lo usa, revisar |
| #94 | Índice Vectorize desfasado y sin límites: 101 indexadas frente a 96, slugs fantasma y sin etiquetas | arreglado-parcial | límites/etiquetas worker; ronda 4: herramientas/workers/reindexar.mjs listo (en seco por defecto, --aplicar exige INDEXAR_CLAVE por entorno, plan en seco 96 piezas/0 borrados, --borrar rechaza pieza real); falta que el líder lo aplique con la clave y la lista de ~5 slugs fantasma (101−96, no consta cuáles) |
| #95 | Código duplicado ya divergido: supaFetch, sesión, arranque acoplado y constantes | arreglado-parcial | sesión panel alineada app.js; deduplicación completa supaFetch/sesión/arranque es refactor mayor, no arreglo mínimo |
| #96 | Tarjetas y miniaturas solo clicables: visor inalcanzable por teclado | arreglado | app+web: tarjeta/hero tabindex/role/Enter-Espacio, preview botón, CSS .foto-btn |
| #97 | Diálogos aria-modal sin trampa ni gestión de foco; WA flotante invisible enfocable | arreglado | app+web: foco guardado/trampa/restaurado, flotante visibility:hidden, skip-link, focus-visible |
| #98 | Contraste insuficiente en CTA WhatsApp/rosa y texto rosa pequeño | arreglado | web: contraste AA verificado (5.41/5.49/6.05/6.20), puerta contraste VERDE |
| #99 | Carruseles automáticos no pausan con foco y reduced-motion se ignora en flechas y a mitad de sesión | arreglado | pausa foco/tacto, botones Pausar/Reanudar, reduced-motion en caliente y CSS |
| #100 | Estado y pieza no anunciados: filtros/like sin aria-pressed y nombres genéricos repetidos | arreglado | aria-pressed/current y nombres con título |
| #101 | Objetivos táctiles por debajo de 24 px: puntos del visor 9×9 y acciones pequeñas | arreglado | mínimo 24px app, barra-links escritorio 40px, como-llegar y enlaces pie/cuenta con padding, preview 13px/36px !important que el inline no pisa |
| #102 | Cabecera fija de ~109 px en móvil tapa las anclas, sin navegación y lupa que zooma en iOS | arreglado | cabecera 320px 308/320, cuenta≤96 ellipsis, scroll-margin 124px, puerta cabecera-320 |
| #103 | El flotante de WhatsApp duplica el WhatsApp fijo de la cabecera y tapa acciones | arreglado | flotante WA oculto en móvil, uno solo el de cabecera |
| #104 | Sin estado listo/encargo ni plazo por pieza | bloqueado-datos | contenido: falta estado listo/encargo y plazo reales de Amelia, no inventado |
| #105 | Mensaje de WhatsApp solo pregunta precio y FAQ sin pago, anticipo ni punto exacto de encuentro | arreglado-parcial | mensaje WA precio+lista/plazo+recogida y chips; FAQ pago/anticipo/punto exacto datos de Amelia |
| #106 | Tamaño vacío en las 96 piezas pese a que el precio depende del tamaño | bloqueado-datos | contenido: faltan medidas reales de Amelia (0/96), mecanismo existe |
| #107 | El CTA de WhatsApp del visor queda bajo el pliegue en móvil pequeño | arreglado | CTA visor tras chip sin sticky, no tapa comentarios |
| #108 | Textos de categoría invisibles y contradicciones único/igual y «todas» frente a «casi todo» | arreglado | contradicciones index y promesas absolutas fuera; subtitulo/nota/dato de la categoría filtrada se renderizan sobre la rejilla |
| #109 | Descripciones con plantilla IA repetida, errores visibles y español no neutro | arreglado | contenido: 12 aretes reescritos, 0 títulos/descripciones duplicadas; en datos.json tras regenerar |
| #110 | Portada desactualizada: 87 piezas estáticas frente a 96 y meta que omite 4 de 8 categorías | arreglado | web: 87→96 estático, meta 8 categorías; contenido sin conteo |
| #111 | Sin colecciones por ocasión/destinatario/temporada: buscar «regalo cumpleaños/novia/pareja» devuelve 0 | arreglado | colecciones tocables por ocasión + sinónimos; regalo=28 cumpleanos=14 pareja=11 san valentin=6 madres=4 |
| #112 | Sin prueba social de entregas reales: 1 comentario y 10 me gusta en todo el catálogo | bloqueado-datos | contenido: faltan testimonios/entregas reales con permiso, nada inventado |

## Los 9 inciertos (veredictos + ronda 2)

| # | Veredicto | Evidencia |
|---|---|---|
| #2 | confirmado, migración preparada sin aplicar | CHECK slug/email en migracion-ronda2; preflight aborta si datos violan |
| #8 | a medias, migración preparada | política perfiles_crear ata email al JWT en migración sin aplicar |
| #9 | a medias, migración preparada | trigger respuesta_a raíz/público/misma pieza en migración sin aplicar |
| #14 | confirmado, mitigado panel | panel conteo fresco y aviso tu cuenta; guardia último admin solo en migración sin aplicar |
| #22 | refutado/protegido | FK a perfiles impide like/comentar sin @usuario |
| #23 | confirmado, migración preparada | reservados + índice único lower(usuario) sin aplicar |
| #27 | confirmado, mitigado panel | panel rechaza <3, %/_ y duplicados; palabra completa solo en migración sin aplicar |
| #28 | confirmado, mitigado app ronda 3 | select estado, etiqueta «en revisión/oculto: solo lo ves tú», conteos/preview solo públicos (estado=eq.publico) |
| #93 | mitigado según docs, sin verificar vivo | cron Cloudflare + GitHub respaldo; comprobar en Cloudflare fuera de zona |

Migraciones: ronda 2 aplicada en producción (evidencia del líder, #15/#17/#67 arreglados). Ronda 4 `herramientas/supabase/migracion-ronda4-2026-12-19.sql` preparada SIN aplicar (32 sentencias, 1 transacción re-ejecutable, pglast 32/32 y suite funcional en PostgreSQL 16 local: #26 dedupe/rate-limit, #63 borrador/cupo/cierra_en, #64 borrar_restos_pieza, #71 borrar_mi_cuenta): aplicar tras backup real con secretos en entorno, conectar panel a borrar_restos_pieza y re-exportar schema.sql. Pendientes del líder además: desplegar (prueba viva middleware Pages), reindexar Vectorize con clave+fantasmas (#94), limpieza D1 (#6), 1ª corrida backup producción (#11).


Cierre del líder 2026-12-19: backup de datos guardado, migración ronda 4 APLICADA (dedupe, borrador/cupos, RPC restos y borrar cuenta verificadas), panel conectado a borrar_restos_pieza, sitio desplegado con OG dinámico y verificado en vivo, CI verde. Conteos: 92 arreglados / 8 parciales (#6,#11,#59,#68,#74,#94,#95,#105) / 3 bloqueados datos Amelia (#104,#106,#112).
