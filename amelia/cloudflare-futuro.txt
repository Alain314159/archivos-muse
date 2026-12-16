# La web de Amélie's Handicrafts: qué usa hoy y qué puede usar mañana

Documento completo, sin resumir. Escrito el 16 de diciembre de 2026.
La idea: entender cada pieza, qué problema resuelve, cómo se haría en
nuestra tienda, qué cuesta, qué puede salir mal y cuándo conviene.
El trabajo se haría poco a poco en la rama `futuro` del repositorio,
sin tocar lo que ya funciona, y cada cosa pasaría a la web real solo
cuando esté probada.

---

## 1. Lo que la web usa hoy, pieza por pieza

### 1.1 La web en sí: HTML, CSS y JavaScript sin frameworks

La tienda es una página construida con las tres tecnologías básicas de
la web y nada más. No usa React, ni Vue, ni ningún framework.

- **HTML** es el esqueleto: títulos, fotos, botones.
- **CSS** es la ropa: colores rosa y crema, tarjetas, la hoja de
  comentarios que sube desde abajo.
- **JavaScript** es el comportamiento: abrir la foto en grande, dar
  corazón, comentar, buscar, filtrar.

Ventaja: pesa muy poco y carga rápido incluso con la conexión de
ETECSA. Todo el código se entiende entero; no hay capas escondidas.
Desventaja: cada cosa nueva hay que escribirla a mano, no hay
componentes ya hechos. Para una tienda de 101 piezas, la ventaja gana
de sobra.

El catálogo vive en dos archivos de datos: `contenido.json` (lo que
escribimos nosotros: nombres, descripciones, categorías) y
`datos.json` (lo que genera la herramienta: lista de fotos y
miniaturas). Cuando Amelia añade una pieza desde el panel, esa pieza
no va en esos archivos: vive en la base de datos y la web la mezcla
con el catálogo fijo al cargar.

Las fotos están en dos tamaños: la foto completa y una miniatura
WebP de unos 18 KB que es la que se ve en las tarjetas. La foto
grande solo se descarga cuando alguien la abre. Esto es importante:
una clienta que baja por el catálogo entero descarga miniaturas, no
fotos completas.

La web tiene además un **service worker**: un pequeño programa que el
navegador guarda y que permite que la tienda abra aunque no haya
conexión, con lo último que se vio. Si se publica una versión nueva,
se actualiza sola.

### 1.2 Cloudflare Pages: donde vive la web

Cloudflare es una empresa con servidores en todo el mundo. **Pages**
es su servicio para alojar webs como la nuestra.

Cómo funciona hoy: nosotros subimos los archivos del sitio (unos
315 archivos, 11 MB, casi todo fotos) y Cloudflare los reparte por
sus servidores. Cuando una clienta en Holguín abre la tienda, los
archivos le llegan desde el servidor de Cloudflare más cercano, no
desde un ordenador nuestro. Por eso carga rápido y no se cae aunque
haya apagón en Cuba: la web no vive en Cuba.

Lo bueno: es gratis, el candado HTTPS viene solo, aguanta visitas sin
que nos preocupemos. Lo malo: cada vez que cambiamos una coma,
subimos el sitio entero otra vez (los 11 MB). Tarda unos minutos.
Eso es lo que la Fase 1 quiere arreglar con R2.

### 1.3 Supabase: cuentas, comentarios, corazones, eventos, productos

Supabase es una base de datos Postgres con servicios encima. Lo usamos
para todo lo que cambia y necesita guardarse:

- **Cuentas**: entrar solo con Google. Supabase habla con Google,
  comprueba quién eres y te da una sesión. No guardamos contraseñas.
- **Perfiles**: nombre de usuario único, si lleva insignia del taller.
- **Comentarios y respuestas**, con estado: público, en revisión
  (cuando salta el filtro de palabras) u oculto.
- **Me gusta**, uno por cuenta y pieza, imposible repetir.
- **Eventos** (cajitas y lo que venga), abiertos o cerrados.
- **Productos del panel** y sus fotos en Supabase Storage.
- **Filtro de palabras** y **lista de cuentas con acceso al panel**.

La seguridad está en la propia base de datos con **RLS** (reglas por
fila): aunque alguien copie la clave pública de la web, la base de
datos solo le deja hacer lo que las reglas permiten. Por ejemplo, el
correo de las clientas no se puede leer desde la web ni queriendo, y
un comentario en revisión solo lo ven su autora y el panel.

Lo bueno: gratis en nuestro tamaño, serio, con Google ya resuelto.
Lo malo: el plan gratis pausa el proyecto si nadie lo usa en unos 7
días (por eso hay una tarea diaria en GitHub que lo toca para que no
se duerma), no tiene copias de seguridad automáticas, y solo permite
2 proyectos activos. Por eso el proyecto se llama «General» y sirve
para Amelia y lo que haga falta.

### 1.4 Worker de telemetría + D1

Un **Worker** es un programa pequeño que corre en los servidores de
Cloudflare. El nuestro recibe avisos de la web: esta pieza se vio,
esta se abrió en grande, tocaron WhatsApp, dieron corazón, abrieron
comentarios, publicaron un comentario, entraron con Google, buscaron
esto, llegaron hasta aquí abajo.

Esos avisos se guardan en **D1**, la base de datos SQLite de
Cloudflare. El panel lee un resumen ya calculado: dispositivos
distintos, embudo (vieron → abrieron → preguntaron), piezas que
venden, lo que buscan, horas, orígenes (Facebook, grupo, directo).

Importante para no engañarnos: una «vista» no es un toque. Cada vez
que una tarjeta pasa por la pantalla al bajar, cuenta como vista
automática. Por eso hay cientos de eventos y solo 3 dispositivos:
casi todo eres tú probando. Los números que mandan son dispositivos
distintos y toques de WhatsApp.

Lo bueno: gratis, datos nuestros, sin cookies ni rastreo de
terceros; la IP solo se guarda como código, nunca la real. Lo malo:
es un sistema hecho por nosotros, hay que mantenerlo.

### 1.5 GitHub y GitHub Actions

El código vive en GitHub. Cada cambio se guarda con su explicación.
GitHub Actions hace dos trabajos automáticos: comprobar que el sitio
está bien al publicar, y tocar Supabase cada día para que no se
pause. Lo malo conocido: GitHub apaga las tareas programadas si el
repositorio pasa 60 días sin actividad; como tocamos el repo a
menudo, no es un problema real hoy.

---

## 2. Fase 1 explicada despacio

La Fase 1 es lo que se puede hacer ahora, barato, y que mejora lo que
ya hay sin cambiar la tienda por dentro. Cinco piezas: R2, Images,
Turnstile, Cron y KV. Las explico una por una con el problema que
resuelve en nuestra tienda.

### 2.1 R2: las fotos fuera del despliegue

**El problema hoy.** Las fotos viven dentro del sitio. Cada cambio,
aunque sea una palabra, obliga a subir los 315 archivos otra vez.
Tarda minutos. Y si Amelia añade una pieza desde el panel, su foto va
a otro sitio (Supabase Storage), así que las fotos están repartidas
en dos lugares con reglas distintas.

**Qué es R2.** Es el almacén de archivos de Cloudflare, parecido a
una carpeta gigante en internet. Su gracia frente a la competencia
(Amazon S3) es que **no cobra por descargar**: da igual que mil
clientas vean las fotos, descargar es gratis siempre. El plan gratis
da 10 GB; nuestras fotos ocupan unos 11 MB, o sea, caben unas 900
tiendas como la nuestra.

**Cómo quedaría.** Las fotos se suben una vez a R2. La web, en vez de
llevar las fotos dentro, las pide a R2. El despliegue del sitio
pasaría de 11 MB a casi nada: solo código y textos. Cambiar una
palabra sería subir unos kilobytes y tardaría segundos. Añadir una
pieza desde el panel subiría su foto a R2, igual que las demás, y
todo quedaría en un solo lugar.

**Lo bueno.** Despliegues casi instantáneos, un solo sitio para las
fotos, gratis con holgura enorme, y las fotos se sirven desde la red
de Cloudflare igual de rápido que ahora.

**Lo malo.** Hay que migrar: subir las fotos a R2, cambiar las
direcciones en el código y en los datos, y probar que ninguna foto
se rompe. Es trabajo de una tarde con cuidado, no de un clic. Y hay
que decidir la dirección pública de las fotos (un subdominio de
Cloudflare o, mejor, cuando haya dominio propio, fotos.tudominio).

**Cuándo.** Es lo primero de la Fase 1. No urge porque lo de hoy
funciona, pero cada semana que pasa con más fotos, más tarda cada
despliegue.

### 2.2 Images: cada foto en su tamaño exacto

**El problema hoy.** Generamos miniaturas a mano con una herramienta.
Funcionan, pero son un solo tamaño para todos los teléfonos. Un
teléfono con pantalla pequeña descarga la misma miniatura que uno
grande, y el formato es WebP para todos, aunque muchos teléfonos ya
aceptan AVIF, que pesa aún menos.

**Qué es Images.** Cloudflare transforma la foto en el momento de
servirla: la recorta al tamaño que pide ese teléfono concreto y la
convierte al formato más ligero que ese navegador entiende. La foto
original se guarda una vez, grande y buena, y cada visita recibe su
versión a medida.

**Cómo quedaría.** En vez de generar miniaturas con nuestra
herramienta, la web pediría «esta foto a 400 píxeles de ancho» y
Cloudflare entregaría exactamente eso. Menos datos para la clienta,
carga más rápida con ETECSA, y nos quitamos un paso manual cada vez
que entra una foto nueva.

**Lo bueno.** Ahorro real de datos, que en Cuba es dinero. Fotos
siempre nítidas sin pesar de más. Menos trabajo manual.

**Lo malo.** Hay que mirar la letra pequeña: las transformaciones
tienen cuota en el plan gratis y el servicio completo de Images es
de pago. Si nos pasamos de cuota, o se paga o las fotos dejan de
transformarse. Hay que comprobar los límites actuales antes de
activarlo y vigilar el consumo en el panel de Cloudflare. Es la
pieza de la Fase 1 donde más cuidado hay que tener con el coste.

**Cuándo.** Junto a R2 tiene sentido (las fotos en R2, transformadas
al servir). Pero solo si la cuota gratis alcanza para nuestro
tráfico, que hoy es pequeño.

### 2.3 Turnstile: freno invisible para bots

**El problema que resolvería.** Hoy no tenemos spam porque para
comentar hay que entrar con Google y el filtro de palabras retiene lo
sospechoso. Pero si la tienda crece y un robot empieza a crear
cuentas o a publicar basura, necesitaríamos un freno.

**Qué es Turnstile.** Es el captcha de Cloudflare, pero casi siempre
invisible: comprueba que eres una persona sin pedirte que marques
semáforos. Solo si sospecha mucho, muestra una casilla.

**Cómo quedaría.** En el registro y quizá al publicar el primer
comentario, la web pediría el visto bueno de Turnstile antes de
aceptar. Para una persona normal no cambia nada.

**Lo bueno.** Gratis, de Cloudflare, molesta muchísimo menos que los
captcha clásicos. **Lo malo.** Es un script más que cargar y una
pieza más que puede fallar con VPN, como la que usas tú. Hoy no hace
falta; se activa el día que aparezca el primer bot, no antes.

### 2.4 Cron Triggers: el Worker se despierta solo

**El problema hoy.** Las tareas automáticas dependen de GitHub
Actions: tocar Supabase para que no se pause. Funciona, pero GitHub
apaga esas tareas si el repo pasa 60 días quieto, y no puede hacer
cosas con los datos de telemetría porque vive fuera.

**Qué es Cron.** Una alarma dentro de Cloudflare: a tal hora, despierta
al Worker y haz esto. Sin servidores, sin GitHub.

**Usos concretos para nosotros.**
- Tocar Supabase cada día para que no se pause, desde Cloudflare.
- Calcular el resumen de telemetría de madrugada y dejarlo listo,
  para que el panel abra al instante.
- Limpiar eventos muy viejos para que la base no crezca sin fin.
- Más adelante: aviso diario al taller con lo nuevo (comentarios en
  revisión, corazones, preguntas), si tenemos forma de enviarlo.

**Lo bueno.** Gratis, vive donde viven los datos, no depende de que
el repo tenga actividad. **Lo malo.** La precisión es de minutos, no
de segundos, y cada tarea hay que programarla y probarla. Nada grave.

### 2.5 KV: memoria rápida para lo que cambia poco

**Qué es KV.** Un almacén de pares clave-valor repartido por todo el
mundo. Escribir algo en KV hace que se pueda leer rapidísimo desde
cualquier país. La pega: lo que escribes tarda unos segundos en
verse en todas partes, porque se va propagando.

**Usos concretos.** Guardar el resumen de estadísticas ya calculado
(hoy se calcula al abrir el panel), guardar ajustes de la tienda que
cambian poco, o una copia de los datos del catálogo para servirla al
instante.

**Lo bueno.** Gratis con holgura, lecturas casi instantáneas.
**Lo malo.** Esa propagación lenta lo hace inútil para datos al
momento: corazones, comentarios o disponibilidad no pueden vivir en
KV, porque dos personas verían cosas distintas durante segundos.
Hoy el panel ya carga bien sin KV; es una mejora pequeña, la última
de la Fase 1.

### Orden sensato de la Fase 1

1. R2 para las fotos (despliegues rápidos, un solo lugar).
2. Cron para el keepalive y el resumen nocturno (quitar dependencia
   de GitHub).
3. Images, solo tras comprobar la cuota gratis.
4. KV, si el panel se nota lento.
5. Turnstile, solo si aparece spam.

---

## 3. Fase 2: cuando haya movimiento real

### 3.1 Durable Objects: la web viva

Un Durable Object es un objeto con memoria propia que coordina a
varias personas a la vez en tiempo real. Hoy, si una clienta comenta,
tú no lo ves hasta recargar. Con Durable Objects, el comentario
aparecería en tu pantalla al momento, los corazones subirían en vivo
y podríamos mostrar «3 personas están viendo esta pieza ahora» o
«quedan 7 cajitas» actualizándose solo durante un evento.

Lo bueno: es lo que convierte una página en un sitio vivo, y para
una edición de cajitas con pocas unidades sería oro. Lo malo: es lo
más complejo de programar de todo Cloudflare, el plan gratis es
justo y hay que pensar bien qué pasa cuando se cae la conexión a
mitad. Solo cuando haya gente de verdad en la tienda.

### 3.2 Queues: tareas en segundo plano sin perder nada

Una cola guarda tareas y las va haciendo una a una. Ejemplo: entra
un comentario en revisión, se encola «avisar al taller»; si el aviso
falla, se reintenta solo. O Amelia sube una foto grande y la cola la
reduce y la etiqueta sin bloquear el panel.

Lo bueno: nada se pierde y el panel no se queda esperando. Lo malo:
hoy no hay volumen que lo justifique; sería montar una cinta
transportadora para tres paquetes al día.

### 3.3 Correo: Email Routing y envío

Con dominio propio, Cloudflare puede recibir correo en
hola@tudominio y reenviarlo a tu Gmail, gratis. Enviar correo bien,
que no caiga en spam, es otro servicio: haría falta un proveedor de
envío (Brevo y similares, con plan gratis pequeño).

Uso: correo del taller con marca, avisos de comentarios en revisión,
resumen semanal. Lo malo: sin dominio propio no hay correo de marca,
y el dominio es la primera compra que habría que decidir.

### 3.4 Access: puerta extra delante del panel

Access pone una comprobación antes de ver /panel: solo los correos
autorizados pasan, con código o con Google. Aunque alguien adivine
la dirección, ni siquiera ve la página de entrada.

Lo bueno: gratis hasta 50 usuarios, capa seria de seguridad. Lo
malo: un paso más cada vez que entres al panel desde el teléfono.
Con la cuenta de Google y las reglas de la base de datos ya estamos
protegidos; Access sería cinturón y tirantes.

### 3.5 WAF y Bot Fight Mode: cortafuegos

Reglas que bloquean ataques y bots antes de que lleguen a la web. Se
activa y se olvida. Lo malo en el plan gratis: es básico y a veces
bloquea visitas buenas que vienen con VPN, como la tuya. Se activa
el día que haya un problema, no antes.

### 3.6 Zaraz: scripts de terceros sin engordar

Si algún día hacemos anuncios en Facebook, el píxel de medición
pesaría en la web. Zaraz lo carga desde Cloudflare y la web no lo
nota. Hoy no usamos ningún script de terceros que lo necesite.

---

## 4. Fase 3: inteligencia y búsqueda

### 4.1 Workers AI: modelos dentro de Cloudflare

Cloudflare corre modelos de inteligencia artificial en sus
servidores. Usos para la tienda:

- Describir una foto nueva automáticamente (texto alternativo para
  quien no ve la imagen y para buscadores).
- Sugerir categoría y etiquetas cuando Amelia añade una pieza.
- Moderar comentarios con más criterio que una lista de palabras:
  entender si «qué pinga de bonito» es un insulto o un piropo.

Lo bueno: cuota diaria gratis, sin claves de otro servicio, los datos
no salen de Cloudflare. Lo malo: los modelos pequeños se equivocan,
a veces con gracia y a veces mal. Todo lo que sugiera la IA lo
revisa una persona antes de publicarse. Nunca publica sola.

### 4.2 Vectorize: buscar por significado

Hoy el buscador encuentra palabras: si buscas «gato», salen los
gatitos. Vectorize guarda el significado de cada pieza como una
lista de números (un embedding) y permite buscar por idea: «algo
tierno para un bebé» encontraría el osito y la mantita aunque sus
descripciones no digan «tierno» ni «bebé». También daría «piezas
parecidas a esta» al abrir una foto.

Lo bueno: una forma de descubrir piezas que hoy no existe. Lo malo:
hay que generar y mantener el significado de cada pieza, y con 101
piezas el buscador por palabras ya resuelve casi todo. Es para
cuando el catálogo crezca o la gente busque mucho y no encuentre.

### 4.3 Browser Rendering: capturas y vistas previas

Un navegador de verdad dentro de Cloudflare que visita una página y
hace una foto o un PDF. Uso estrella: cuando compartes una pieza por
WhatsApp o Facebook, la vista previa sería una imagen compuesta con
la foto, el nombre, la insignia y la marca, generada al crear la
pieza. Las vistas previas bonitas se tocan más.

Lo malo: la cuota gratis es pequeña. Como se usa al crear la pieza y
no en cada visita, la cuota alcanza de sobra.

### 4.4 Stream: video

Alojar y servir video adaptado a la conexión de cada clienta. Sería
para videos cortos de las piezas estrella. Lo malo: es de pago desde
el primer minuto guardado. Hoy un video en el grupo de WhatsApp o en
Facebook sale gratis y llega a la misma gente. No compensa.

### 4.5 Lo que no nos aporta

- **Hyperdrive**: acelera la conexión de Workers a bases de datos
  externas. Nuestra web habla directo con Supabase desde el teléfono;
  no hay conexión que acelerar.
- **Tunnel**: expone algo de una red privada sin abrir puertos. No
  tenemos servidor en casa que exponer.
- **Workers for Platforms**: dar Workers a tus propios clientes. No
  es nuestro caso.
- **Containers**: contenedores completos junto a Workers, de pago.
  Para código que no cabe en un Worker; el nuestro cabe de sobra.

---

## 5. Todo Workers, sin dejar ninguno

### Formas de ejecutar código

- **Worker normal (fetch)**: responde peticiones web. Es el nuestro
  de telemetría. Sirve para APIs, redirecciones y lógica al borde.
- **Pages Functions**: Workers pegados a la web en rutas concretas,
  tipo /api/algo. Sería el backend de la tienda sin Worker separado.
- **Cron Triggers**: se despierta a hora fija. Resúmenes, limpiezas,
  keepalive.
- **Queue consumers**: procesa la cola de tareas en segundo plano.
  Avisos, procesar fotos.
- **Email Workers**: reciben correo y deciden qué hacer: guardar,
  reenviar, responder.
- **Tail Workers**: reciben los registros de otros Workers. Solo para
  depurar sistemas grandes.
- **Durable Objects**: memoria y coordinación en tiempo real.
- **Workflows**: procesos largos por pasos que sobreviven fallos y
  pueden esperar días entre paso y paso. Ejemplo: seguir un encargo
  con recordatorios hasta la recogida.
- **Containers y Sandbox**: contenedores de verdad junto a Workers,
  de pago.
- **Workers for Platforms**: ofrecer Workers a tus clientes.
- **Snippets**: mini-reglas de redirección y cabeceras sin Worker
  completo, útiles con dominio propio.
- **Python Workers**: Workers escritos en Python en vez de JavaScript.
- **WASM en Workers**: código compilado (Rust, C) dentro del Worker,
  para cálculo pesado.

### Servicios que un Worker puede usar (bindings)

- **D1**: base de datos SQLite. Ya la usamos.
- **KV**: clave-valor mundial, lectura rápida, propagación lenta.
- **R2**: archivos sin coste de descarga.
- **Durable Objects** y **Queues**: ver arriba.
- **Workers AI**: modelos de IA.
- **Vectorize**: búsqueda por significado.
- **AI Gateway**: puerta única para llamar IAs externas con caché,
  límites y registro de gasto.
- **Browser Rendering**: navegador real para capturas y PDFs.
- **Hyperdrive**: acelerar bases de datos externas.
- **Analytics Engine**: guardar millones de eventos y consultarlos;
  la telemetría «de verdad» si crecemos mucho. Hoy D1 sobra.
- **Rate Limiting**: limitar peticiones por IP o usuario, freno
  anti-spam.
- **Service bindings**: un Worker llama a otro directamente, sin
  pasar por internet.
- **Secrets y variables**: claves guardadas fuera del código.
- **Static Assets**: servir la web desde el propio Worker, alternativa
  a Pages.

### Capacidades del entorno

- **WebSockets**: conexiones abiertas en tiempo real.
- **Sockets TCP salientes**: conectar a servicios que no son web.
- **RPC**: llamar funciones de otro Worker como si fueran locales.
- **Smart Placement**: Cloudflare mueve el Worker cerca de los datos
  para ir más rápido, solo.
- **Caché del borde**: guardar respuestas cerca de la visita.
- **Logs y Logpush**: ver qué hizo el Worker y enviar registros a
  otro sitio.
- **Versiones y despliegue gradual**: publicar a un porcentaje de
  visitas y volver atrás si algo sale mal.
- **Preview URLs**: dirección temporal para probar antes de publicar.
  Ya las usamos en Pages sin saberlo.
- **Workers Builds**: compilar y desplegar desde GitHub solo.

---

## 6. WebAssembly y SQLite en el navegador

**WebAssembly (WASM)** permite correr programas de verdad dentro del
navegador, casi a la velocidad de una aplicación instalada. No es un
lenguaje que se escriba a mano: se compila desde Rust, C o C++.

**SQLite** es la base de datos que lleva dentro casi todo teléfono.
Juntando las dos cosas, la web puede llevar una base de datos
completa dentro de la pestaña, guardada en el teléfono de la clienta.

Para qué serviría aquí, el día que haga falta:

- Descargar el catálogo una vez como base de datos y luego buscar,
  filtrar y ordenar al instante, sin conexión y sin pedir nada al
  servidor. Con miles de piezas esto es una maravilla; con 101, el
  archivo actual hace lo mismo pesando menos.
- Guardar en el teléfono favoritos, historial de vistas y borradores
  de comentario, sin cuenta.
- Comprimir fotos en el teléfono antes de subirlas desde el panel
  (con WASM de mozjpeg o AVIF): Amelia sube una foto de 4 MB y sale
  una de 200 KB, que con ETECSA es la diferencia entre subirla o no.
  Esta es, de lejos, la aplicación de WASM más útil para nosotros.
- La calculadora de precios, si se retoma: cálculo local, sin servidor.

Lo malo hoy: SQLite WASM añade alrededor de 1 MB a la primera carga.
Con la conexión de Cuba, ese mega se nota y no compra nada que no
tengamos ya. Reescribir la web entera en Rust/WASM sería aún peor:
más peso, más complejidad, mismo resultado. WASM sí, pero como
herramienta puntual (comprimir fotos), no como cimiento.

---

## 7. Resumen de decisiones

- Hoy la base es buena: web ligera en Pages, Supabase para lo vivo,
  Worker + D1 para telemetría. No hay que cambiar de cimientos.
- Fase 1 cuando quieras: R2, Cron, Images con cuidado de cuota, KV
  si hace falta, Turnstile solo si llega spam.
- Fase 2 cuando haya gente: Durable Objects, Queues con correo,
  Access, cortafuegos.
- Fase 3 cuando el catálogo o la ambición crezcan: Workers AI,
  Vectorize, vistas previas con Browser Rendering.
- WASM para comprimir fotos en el panel; SQLite WASM solo si el
  catálogo se hace grande.
- Todo se prueba primero en la rama `futuro`.
