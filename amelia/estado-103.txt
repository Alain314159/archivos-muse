# Estado de los 103 confirmados + 9 inciertos — integración Enjambre ronda 3, 2026-12-18

Repo: `~/workspace/amelies-handicrafts-review` (sin commit, sin despliegue: lo hace el líder tras revisar).
Fuentes: informes de las 7 zonas ronda 3 (panel, app, web, workers, infra, supabase, tests), 3 verificadores ronda 3 y verificación de integración corrida hoy. Los P2 de verificadores bajan a parcial lo que tocan; no se maquilla.

## Conteos ronda 3

- **Arreglados: 72** · **Arreglados parciales: 22** · **Bloqueados por datos/migración: 4** · **Bloqueados por decisión/secretos: 5** · **Pendientes sin tocar: 0**
- Total confirmados: 103. Ronda 2 era 61/33/4/5/0; ronda 3 mueve 11 parciales a arreglado (#25, #31, #41, #46, #56, #69, #70, #73, #75, #101, #108) y cierra los P2 de #5, #29 y #91 sin cambiar su conteo. #78/#79 NO suben: el verificador infra dejó un P2 de promesas flotantes en el SW (abajo). #19/#20/#21/#24 tampoco: 2 P2 de sesión en panel.

## Integración ronda 3 corrida

- `python3 herramientas/generar.py` OK (regenerado): 96 piezas, 96 páginas `/pieza/`, sitemap 98 URL.
- `node herramientas/verificar/verificar.mjs`: **VERDE 12/12 exit 0** (sintaxis 6 JS + 4 scripts en línea, json, buscador champiñón=2 muñecos=14 carteras=11 abeja=2 tortuga=1 pez=1 gatos=4 hongos=2 aretes=12 pollitos=3 xqzwkj=0, xss, generar, enlaces 1152, contraste, pieza-panel con arranque real y #41, sw-cors, telemetria-lote, resumen-celdas, cabecera-320 308/320).
- `node --check` OK: app.js, sw.js, 4 workers (buscar/fotos/tarjetas/eventos), verificar.mjs. `py_compile` generar.py OK, `bash -n` backup.sh OK, `git diff --check` OK.
- Diff total rondas 1-3: 112 archivos tracked modificados (+8400/−1800) + no rastreados de zonas (smoke.yml, docs/, herramientas/supabase/, verificar/, amelies-eventos.js). Sin commit ni despliegue.
- Cerrado en ronda 3 además de la tabla: P1 email de la migración (grant eliminado, RPC `perfiles_admin()` solo-admin preparada, sin aplicar), backup anti-`..`, SW opaco cors/no-cors sin cachear opacas (caché v4), HMAC IP_SAL, fotos sin query/extensión obligatoria, tarjetas/buscar ACAO, /resumen y /ranking con 500 JSON+CORS, generar valida contacto/video, smoke/keepalive con timeout y ACAO, puerta pieza-panel ejecutando arranque real (sensibilidad probada con 3 mutaciones), #28 incierto etiquetado en app.
- No probado en navegador real ni Supabase/Cloudflare/D1 producción; migración ronda 2 preparada SIN aplicar; verificar comentarios/corazones/compartir/visor/panel antes de desplegar. Secretos pendientes de despliegue: IP_SAL en amelies-eventos (sin él ip=null, sin riesgo de privacidad), INDEXAR_CLAVE, CLOUDFLARE_API_TOKEN/ACCOUNT_ID.

## P1 que quedan (0 en código)

- Ninguno. El P1 de ronda 2 (grant select(email) a authenticated) está cerrado en la migración: `revoke select (email)` + RPC `perfiles_admin()` SECURITY DEFINER que exige `es_admin()`, EXECUTE solo a authenticated. Producción sin cambios hasta que el líder aplique la migración y la zona panel cambie a POST /rest/v1/rpc/perfiles_admin (hoy panel.html:904 pide email directo con fallback sin email, no rompe al aplicar). #15/#17 siguen parciales por eso, no por P1.

## P2 que quedan (verificadores ronda 3, 4 distintos)

- Panel sesión 1: panel.html:519-520 `navigator.locks.request(..., hacer)` pasa el Lock como `reintento` truthy; con Web Locks la rotación en otra pestaña durante la petición NO reintenta una vez (arreglo: envolver `function () { return hacer(false); }` como app.js). Toca #19/#20/#21/#24.
- Panel sesión 2: panel.html:489-497 el éxito de renovación no re-comprueba la sesión guardada antes de guardar; un login/rotación en otra pestaña durante la petición queda pisado. app.js sí lo protege. Toca #19/#20/#21/#24.
- App lote telemetría: app.js:117-118 ante 500/503/429 con `{fallidos:[índices]}` reenvía el lote ENTERO suelto, duplicando en D1 los ya guardados; sendBeacon no lee respuesta y los fallidos se pierden. Debe reenviar solo `fallidos`. Toca #6/#77/#85.
- SW promesas flotantes: sw.js:50-53,92-97,138-146,164-167 guardar()/borrarCopia() fuera de respondWith/waitUntil; el navegador puede terminar el SW antes de borrar la copia envenenada por 404 o guardar foto/HTML offline. Encadenar en ev.waitUntil. Toca #78/#79 (por eso siguen parciales).
- P3 menor: panel.html:1634-1639 BOTONES sin etiqueta `novedades` (se mostrará en crudo); puerta sin cobertura supabase (otra mitad de la nota #91, fuera de zona tests).

## Tabla de los 103 confirmados

| # | Hallazgo | Estado | Evidencia / qué falta |
|---|---|---|---|
| #1 | XSS almacenado en Estadísticas del panel vía telemetría sin escapar (búsquedas, origen, pieza) | arreglado | panel: escape texto/esc + CSP; app: utm_source saneado; workers: validación. Puerta xss VERDE en integración |
| #3 | Enlace de video del visor sin lista blanca de esquema (`javascript:`) | arreglado | app: video solo https real sin href si no; generar.py bloquea javascript:/http: en origen |
| #4 | `amelies-buscar` vivo con `/indexar` público sin autenticación | arreglado | workers: /indexar exige INDEXAR_CLAVE, sin secreto 503; CORS sitio, ritmo |
| #5 | `amelies-fotos` es un proxy abierto: `src` y `w` arbitrarios | arreglado | workers: allowlist + ACAO * en 200/error/caché/OPTIONS; ronda 3: src sin query/hash (misma clave foto-v3), extensión de imagen obligatoria, %2f/%5c rechazados |
| #6 | Eventos de telemetría forjables sin lista blanca: «Más pedido» manipulable | arreglado-parcial | lista blanca+lote+tope wa, entrada/novedades aceptados y lote parcial responde 500/503/429 con fallidos:[índices]; P2 app reenvía lote entero y duplica guardados; falta limpieza física D1 prod de filas forjadas |
| #7 | Políticas RLS, grants, vistas y triggers de Supabase no versionados en el repo | arreglado | supabase: docs/supabase-esquema.md + schema.sql sanitizado (7 tablas, 28 políticas) |
| #10 | Moderación ciega más allá de 300 comentarios / 30 públicos | arreglado | panel: moderación paginada 50 count=exact, conteos exactos |
| #11 | Sin backup de base de datos, esquema ni Storage en plan gratuito sin backups automáticos | arreglado-parcial | backup.sh sin contraseña en argv, anti-symlink y anti-`..` tras componente inexistente (dry-run 8/8); 1ª ejecución real sin SUPABASE_DB_URL/BACKUP_DIR/pg_dump ni prueba de restauración |
| #12 | Pausa de Supabase deja el catálogo sin fotos pese a existir copia local en Pages | arreglado | app: fallback foto Worker→Supabase→copia local en miniatura/visor/hoja/galería |
| #13 | `comprobarAdmin` bloquea al admin real si `palabras_filtro` queda vacía | arreglado | panel: comprobarAdmin contra tabla admins, distingue red de no-admin |
| #15 | Añadir admin sin confirmación y confirma «ya tiene acceso completo» sin verificar el correo | arreglado-parcial | panel no marca todos pendiente sin grant; migración sin grant email + RPC perfiles_admin() solo-admin preparada SIN aplicar; falta aplicar y cambio RPC en panel (fallback sin email no rompe) |
| #16 | Error de red/timeout al entrar se diagnostica como cuenta equivocada y manda entrar como Alain | arreglado | app+panel distinguen red de cuenta equivocada, botón Reintentar sin re-entrar ni nombrar cuenta |
| #17 | Insignia asignable solo por `@usuario` sin correo: Amelia no aparece hasta crear perfil | arreglado-parcial | chip primer acceso no comprobable, sesión propia reconocida; cruce por email como #15 (RPC preparada, sin aplicar ni conectar en panel) |
| #18 | Quitar acceso e insignia no verifican filas afectadas: un no-op de RLS parece éxito | arreglado | exigirFilas return=representation con select acotado en admins/insignia y resto de mutaciones; avisos visibles |
| #19 | Sin renovación durante la sesión abierta ni reintento ante 401: al expirar el token todo falla pareciendo logueado | arreglado-parcial | renovación programada app+panel, reintento 401, pestaña dormida adopta sesión guardada aunque caducó y renueva con su refresh; P2 panel: Lock como reintento impide reintento con Web Locks y éxito pisa sesión nueva |
| #20 | Un fallo transitorio de red al refrescar borra la sesión guardada | arreglado-parcial | red/5xx no borra sesión, solo invalid_grant con re-adopción; mismos 2 P2 de panel que #19 (app sí protegido) |
| #21 | Carrera de refresco entre pestañas y logout que no se refleja en la otra pestaña | arreglado-parcial | Web Locks+storage+online, adopta guardada caducada, caducar nunca borra una guardada distinta; mismos 2 P2 de panel que #19 |
| #24 | Refresh token persistente en localStorage sin caducidad local ni reautenticación para el panel | arreglado-parcial | panel caducidad 4h + renovación 5 min antes, despertar renueva; mismos 2 P2 de panel que #19 |
| #25 | Respuestas huérfanas invisibles al ocultar o borrar la raíz | arreglado | placeholder huérfanas en tienda, aviso CASCADE real y ocultar aclara; ronda 3: contarRespuestas fallo=-1 y avisa antes de ocultar y antes del CASCADE al eliminar |
| #26 | Enter repetido duplica comentarios: sin guard en vuelo ni anti-spam visible | arreglado-parcial | guard en vuelo+anti-spam visible en app; rate-limit/dedupe servidor BD pendiente |
| #29 | La hoja de comentarios pierde el borrador al cerrar/reabrir y el modal no atrapa el foco | arreglado | borrador hoja/visor/evento/respuestas sobrevive reconsulta con foco/selección; ronda 3: preview sin inline que pisaba CSS y CSS !important 13px/36px |
| #30 | Publicar/ocultar/eliminar y filtro fallan en silencio en el panel | arreglado | exigirFilas en publicar/ocultar/eliminar/filtro/eventos/productos + avisos, sin fallos silenciosos |
| #31 | Doble toque sin serializar deja el corazón opuesto a la BD | arreglado | corazón serializado, 409 revierte el +1 optimista, mantiene misLikes y resincroniza conteo autoritativo |
| #32 | La carga inicial pisa el toque optimista y deja el like imposible de quitar | arreglado | carga inicial no pisa toques ni sesiones cambiadas |
| #33 | Sin resincronización entre pestañas o dispositivos | arreglado | resync social al volver/enfocar y entre pestañas vía storage |
| #34 | Corazón sin estado accesible | arreglado | aria-pressed y etiquetas con título en corazón/filtros/puntos/comentar/compartir/pedir |
| #35 | Los conteos de comentarios no bajan al borrar ni suben al comentar en un evento | arreglado | conteos bajan al borrar (con preview) y suben en evento |
| #36 | Repintados completos de las 96 tarjetas: al llegar el ranking y en cada tecla del buscador | arreglado | ranking solo añade chip sin repintar, fragment/unobserve, puntuar una vez |
| #37 | Tarjeta OG del Worker: 429 en la 2ª petición, sin caché de borde y error cacheado como jpeg | arreglado | workers: solo slugs catálogo, caché por slug, fallo=302 no-store sin cachear error |
| #38 | Piezas del panel se comparten con OG genérico del logo, sin foto ni título de la pieza | bloqueado-decision | exige functions/_middleware.js OG piezas panel + app; no hecho |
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
| #61 | Sin enlace directo ni compartir para el evento de cajitas | arreglado-parcial | ?evento= compartir/scroll; OG propio evento pendiente (decisión+middleware) |
| #62 | Estado del evento congelado en la pestaña abierta tras cerrar/agotar | arreglado | app: reconsulta al volver y antes de comentar |
| #63 | Crear un evento lo publica abierto al instante, sin borrador, cupo ni fecha de cierre | bloqueado-decision | borrador invisible/cupo/fecha exige CHECK estado + columnas + app que oculte; decisión Alain/Amelia |
| #64 | Slug de producto no garantizado único y borrar/recrear hereda comentarios y corazones | arreglado-parcial | panel comprueba restos y avisa heredables, chequeo fallido avisa y NO borra la pieza, sin doble alerta; borrar me_gusta ajenos exige política/RPC Supabase |
| #65 | Foto huérfana en Storage al reemplazarla o al fallar el guardado; subida sin timeout ni progreso | arreglado | panel: borra foto anterior/huérfana, timeout subida 60 s |
| #66 | Categoría nueva nunca entra en el selector del panel | arreglado | selector categorías desde datos.json y categorías usadas en productos |
| #67 | Piezas del panel nunca pueden enlazar Instagram: formulario sin campo video | bloqueado-datos | panel campo Instagram con reintento sin video si faltan columnas; falta migración productos.video/video_texto (preparada, sin aplicar) |
| #68 | Enlace Instagram invisible en la tarjeta y telemetría instagram no mostrada por pieza | arreglado-parcial | chip Instagram, worker/panel columna instagram; faltan enlaces Instagram reales de Amelia en 77/96 piezas (datos) |
| #69 | El resumen de telemetría es público y expone celdas de una sola persona | arreglado | worker suprime subceldas 1-4 a null en /resumen y panel pinta celda(null)=<5 en bloque/embudo/tablas/barras/ideas/novedades, conv/pct con null=—, sinWa exige numéricas; codigoIp HMAC-SHA256 con IP_SAL (sin secreto ip=null) |
| #70 | La política de privacidad no declara el identificador persistente, búsquedas literales ni procesadores | arreglado | privacidad sincronizada: resolución exacta enviada y descartada tras tramo, host/etiqueta referrer sin URL completa, claves amelies-vistas-<fecha> y amelies-entrada declaradas |
| #71 | El borrado de cuenta por WhatsApp no verifica que quien lo pide sea el dueño de la cuenta de Google | bloqueado-decision | web: texto de borrado con verificación; borrado verificado real necesita UI/sesión + plazo/alcance decididos |
| #72 | El flujo OAuth usa tokens en el fragmento de la URL en vez de código con PKCE | arreglado | OAuth código+PKCE S256, fragmento antiguo fallback; no probado login producción |
| #73 | La telemetría no mide lo que el panel dice: sin evento de entrada, vistas por carga y social mal atribuido | arreglado | vistas únicas pieza/dispositivo/día, track solo con sesión, evento entrada aceptado en worker (TIPOS+=entrada) y botón novedades (BOTONES+=novedades); P3 panel sin etiqueta novedades |
| #74 | Atribución por grupo de Facebook invisible: UTM genérico, origen que no persiste y CTA principal inmedible | arreglado-parcial | app: primer origen persistente, utm saneado/conservado; utm_campaign por grupo en posts FB pendiente |
| #75 | Panel: embudo trata el grupo como paso posterior a WhatsApp y el botón del grupo está enterrado | arreglado | embudo grupo rama paralela % entraron, botón grupo visible+hero y toques novedades ya cuentan en worker; P3 etiqueta novedades en panel |
| #76 | Cada visita pública descarga el resumen completo de estadísticas (16 KB, no-store) solo para «Más pedido» | arreglado | GET /ranking ligero caché 3min + app lo usa primero con caché sesión 10min |
| #77 | Worker de fotos sin caché: cada vista re-descarga el original de Supabase y re-transforma | arreglado-parcial | lote {eventos} sendBeacon+worker 50/16KB con reintento interno y fallidos:[índices], fotos caché 1h, SW ya no cachea opacas; P2 app reenvía lote entero duplicando guardados |
| #78 | Fallback de fotos roto en piezas del panel y ausente en visor y rotación de galería | arreglado-parcial | fallback foto panel a original, SW cors con ACAO y no-cors solo visualización sin cachear, 404/410 borra copia; P2 guardar/borrar flotantes fuera de waitUntil pueden no completar |
| #79 | El service worker no cachea las fotos cross-origin pese a prometerlo | arreglado-parcial | SW cachea fotos cross-origin solo 2xx image/* con status legible, caché v4 purga envenenadas, opaca nunca se guarda; mismo P2 waitUntil que #78 |
| #80 | Network-first sin timeout: red lenta deja la página en blanco pese a tener copia en caché | arreglado | infra SW: timeout 3 s sirve copia y actualiza en 2º plano (harness 9/9) |
| #81 | `no-store` anula el ETag del servidor: descarga completa del núcleo en cada visita | arreglado | infra SW: cache no-cache ETag/304, fuera no-store |
| #82 | HTML no-vivo y claves con query en el SW: /panel y /pieza/* nunca se cachean y los utm multiplican entradas | arreglado | infra SW: network-first /panel /privacidad /pieza/*, claves sin query |
| #83 | Anchos fijos sin srcset: el visor pide 1000 px en el teléfono y la rejilla 400 px siempre | arreglado | srcset 200/400/1000+sizes, ancho visor pantalla×DPR |
| #84 | Peso inicial desproporcionado: logo de 56,6 KB precargado y 68,7 KB de fuentes Google | arreglado-parcial | fuera preload logo, Nunito sin 600, Great Vibes subset h1, lazy logos; redimensionar asset logo.jpg 56,6KB pendiente |
| #85 | Cuota Workers gratis compartida: ~500 visitas completas agotan los 100k/día | arreglado-parcial | lote telemetría y cachés; mismo P2 lote parcial/app que #77 |
| #86 | `generar.py` no valida referencias de galería/destacados/novedades ni que la foto de galería esté oculta | arreglado | generar valida galería/destacados/novedades, video https y rutas fotos/ sin .. |
| #87 | Colisión de slug silenciosa: nombre duplicado solo avisa y sigue | arreglado | infra generar.py: slug único con error |
| #88 | Slug sin validar ni escapar en la página de pieza | arreglado | infra generar.py: slug ^[a-z0-9-]+$ validado |
| #89 | Dist de Cloudflare manual e incompleto: faltan robots.txt, sitemap.xml y favicon.svg; sobra contenido.json | bloqueado-decision | infra: dist por allowlist completo; despliegue wrangler bloqueado sin secretos Cloudflare de Alain |
| #90 | Espejo GitHub Pages solo redirige el index: panel, datos y pieza siguen vivos y el enlace de pieza pierde la pieza | arreglado | GH quita prefijo /amelies-handicrafts conservando ruta/query/hash; smoke comprueba espejo |
| #91 | Sin puerta de verificación en CI: se despliega sin tests, sintaxis ni check de sincronía | arreglado | publicar.yml ejecuta verificar.mjs (12/12) antes de publicar; ronda 3: pieza-panel ejecuta arranque real de app.js en vm (5 escenarios, 3 mutaciones la ponen roja); queda sin cobertura supabase en la puerta |
| #92 | Workers sin despliegue en el repo y `amelies-eventos` sin código: deriva indetectable | bloqueado-decision | workers: amelies-eventos.js copiado al repo; faltan wrangler.toml por worker + secretos/despliegue |
| #94 | Índice Vectorize desfasado y sin límites: 101 indexadas frente a 96, slugs fantasma y sin etiquetas | arreglado-parcial | límites/etiquetas worker, preflight x-clave-indexar y embeddings validados; reindexado Vectorize real (96, borrar fantasmas) + INDEXAR_CLAVE al desplegar |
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

Migración `herramientas/supabase/migracion-ronda2-2026-12-18.sql`: grant email eliminado y RPC perfiles_admin() preparada (P1 cerrado en código), una transacción re-ejecutable con preflight, **no aplicada** (SQL no parseado con pglast en ronda 3: revisión manual, dollar-quotes/transacción balanceados). Incluye #67 columnas video/video_texto: panel se despliega solo después de aplicarla; tras aplicar, panel debe pasar a POST /rest/v1/rpc/perfiles_admin y re-exportar schema.sql.
