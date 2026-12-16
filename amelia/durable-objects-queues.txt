# Durable Objects y Queues con correo, explicados en detalle

Documento del 16 de diciembre de 2026. Son las dos piezas de la
«Fase 2» de Cloudflare que sí tendrían uso en la tienda de Amélie's
Handicrafts, aunque no ahora. Aquí va cómo funcionan por dentro, qué
harían exactamente en nuestra tienda, ejemplos paso a paso, lo bueno,
lo malo, el coste y cuándo convendría montarlas.

---

## 1. Durable Objects: la tienda en tiempo real

### 1.1 El problema que resuelve

Hoy la tienda funciona por petición y respuesta: la clienta abre la
web, el navegador pide los datos, se los dan, y ahí se acaba la
conversación. Si otra persona comenta un segundo después, la primera
no lo ve hasta que recarga. Si tú estás mirando el evento de cajitas
y alguien compra una, tu pantalla sigue diciendo lo mismo hasta que
refrescas.

Eso es normal en casi toda la web y para un catálogo sobra. El
problema aparece cuando varias personas están a la vez en el mismo
sitio y lo que hace una debería verlo la otra al momento: un evento
con pocas unidades, comentarios en vivo, corazones subiendo.

### 1.2 Qué es un Durable Object, por dentro

Un Worker normal no tiene memoria: cada petición puede caer en un
servidor distinto del mundo y al terminar se olvida todo. Un Durable
Object es lo contrario: es un objeto con nombre propio que vive en
un sitio concreto, tiene su propia memoria y su propio disco, y
todas las peticiones que van a ese objeto llegan al mismo sitio, en
orden, una detrás de otra.

Piensa en la diferencia entre preguntar en cualquier ventanilla de un
banco enorme (Worker) y tener una libreta concreta en una mesa
concreta donde todo se apunta en orden (Durable Object). Como todo
pasa por la misma libreta, nunca hay dos apuntes a la vez pisándose:
si quedan 7 cajitas y dos personas compran en el mismo segundo, el
objeto atiende a una, apunta 6, atiende a la otra, apunta 5. Sin
errores, sin vender la misma cajita dos veces.

Además, un Durable Object puede mantener conexiones abiertas
(WebSockets) con los teléfonos que están mirando: no es que el
teléfono pregunte cada pocos segundos «¿algo nuevo?», es que el
objeto avisa en el instante en que pasa algo. Eso es el tiempo real
de verdad, y gasta menos datos que preguntar sin parar.

### 1.3 Qué haría en nuestra tienda, caso por caso

**Caso A: el evento de cajitas en vivo.** Se crea un Durable Object
para el evento, por ejemplo `evento-cajitas-diciembre`. Guarda
cuántas cajitas quedan y quién está mirando. Cuando alguien aparta o
compra una por WhatsApp y tú lo marcas en el panel, el objeto avisa
a todos los teléfonos que tienen el evento abierto: «quedan 6». Sin
recargar, sin que nadie se quede mirando un número viejo. Si se
agotan, la web lo dice al momento y se cierra la venta sola.

**Caso B: comentarios en vivo.** Hoy comentas y tu comentario sale;
los demás lo ven al recargar. Con un objeto por pieza o uno general
de la tienda, el comentario nuevo aparecería en las pantallas que
tienen esa pieza abierta, como en un chat. Lo mismo con los
corazones: el contador subiría delante de ti cuando otra persona da
corazón.

**Caso C: presencia.** «3 personas están viendo esta pieza ahora».
El objeto sabe cuántas conexiones abiertas tiene y lo cuenta. Es un
empujón de venta clásico: si otras lo están mirando, no te duermas.
También sirve para ti: ver en el panel cuánta gente hay en la tienda
en este momento, en vez de enterarte por las estadísticas de después.

**Caso D: el panel en vivo.** Tú con el panel abierto y Amelia
añadiendo una pieza desde su teléfono: la pieza aparece en tu panel
sin recargar. O entra un comentario en revisión y el panel te lo
enseña al instante con un aviso.

### 1.4 Cómo se montaría, en pasos

1. Un Worker nuevo, por ejemplo `amelies-vivo`, con una clase Durable
   Object. La web se conecta a él por WebSocket al abrir una pieza o
   un evento.
2. Supabase sigue siendo la verdad guardada: comentarios, corazones
   y ventas viven allí como hoy. El Durable Object no sustituye a la
   base de datos; solo reparte los avisos en vivo y lleva la cuenta
   de quién está mirando.
3. Cuando pasa algo (comentario nuevo, corazón, cajita vendida), la
   web o el panel avisa al objeto, y el objeto lo reparte a los
   teléfonos conectados.
4. Si la conexión se cae (ETECSA, apagón, cambiar de red), la web
   sigue funcionando como hoy: al reconectar, pide los datos y se
   pone al día. El tiempo real es un extra, nunca un requisito.

### 1.5 Lo bueno

- La tienda se siente viva, que es lo que separa una página de una
  tienda con gente dentro.
- Para eventos con pocas unidades evita vender de más y crea
  urgencia real, no inventada: el número baja delante de ti.
- Gasta menos datos que preguntar cada pocos segundos.
- La coordinación es exacta: nada de dos compras pisándose.

### 1.6 Lo malo, sin maquillar

- Es lo más complejo de programar de todo Cloudflare. Hay que pensar
  en conexiones que se caen, teléfonos que se duermen, mensajes que
  llegan dos veces. Es trabajo de días con pruebas, no de una tarde.
- El plan gratis de Workers incluye Durable Objects con límites
  justos de tiempo de cómputo y conexiones. Con poca gente sobra;
  con un evento que se haga viral, habría que mirar el consumo.
- Añade una pieza viva más que mantener: si el objeto se cae, la
  tienda sigue, pero sin tiempo real, y hay que enterarse.
- Con la conexión de Cuba, muchas clientas entrarán y saldrán; la
  presencia puede bailar y el «3 personas viendo» a veces dirá 1.
  Hay que presentarlo con cuidado para que no parezca un fallo.

### 1.7 Cuándo conviene

El día que lancemos un evento con unidades contadas y esperemos
gente a la vez, o cuando los comentarios tengan movimiento diario.
Antes de eso, es complejidad guardada en un cajón. Mi recomendación:
montarlo primero solo para el evento de cajitas, pequeño y
controlado, y si funciona bien, extenderlo a comentarios.

---

## 2. Queues con correo: que el taller se entere solo

### 2.1 El problema que resuelve

Hoy, si una clienta comenta y el filtro lo retiene en revisión, nadie
se entera hasta que tú o Amelia abren el panel. Puede pasar un día.
La clienta escribió, no vio su comentario publicado (ella sí lo ve,
el público no) y nadie le respondió. Lo mismo con una pregunta en un
evento o con cualquier cosa que necesite ojos del taller.

El problema no es guardar el dato, eso ya lo hace Supabase. El
problema es avisar a una persona sin que esté mirando.

### 2.2 Qué es una Queue, por dentro

Una Queue es una cola de tareas. Cuando pasa algo, en vez de hacer
el trabajo en ese momento, se deja una nota en la cola: «avisar de
que hay un comentario en revisión, id 42». Un Worker consumidor va
sacando notas y haciendo el trabajo. Si el trabajo falla (el correo
no salió, el servicio estaba caído), la nota vuelve a la cola y se
reintenta sola más tarde. Nada se pierde por un fallo momentáneo.

La diferencia con hacerlo directamente es la garantía: directo, si
falla, se perdió; con cola, si falla, se reintenta hasta que salga o
hasta que nos rindamos tras varios intentos, y queda registro.

### 2.3 Qué haría en nuestra tienda, caso por caso

**Caso A: aviso de comentario en revisión.** Entra un comentario con
una palabra del filtro. Se guarda en Supabase como hoy, y además se
encola un aviso. El consumidor manda un correo al taller: «Comentario
en revisión en Pareja de pingüinos: "…" — Publicar u ocultar en el
panel», con enlace directo. Tú lo ves en el teléfono sin abrir el
panel a ciegas.

**Caso B: resumen diario.** Con Cron, cada mañana se encola el
resumen: comentarios nuevos, corazones, piezas más vistas, toques de
WhatsApp, búsquedas sin resultado. Un correo corto con lo de ayer.
Esto sustituye a entrar a mirar estadísticas por si acaso.

**Caso C: procesar fotos sin bloquear.** Amelia sube una foto grande
desde el panel. En vez de esperar a que se reduzca y se etiquete con
la pantalla bloqueada, la foto se guarda y se encola el procesado:
reducir, generar miniatura, sugerir etiquetas con Workers AI. El
panel responde al instante y la foto queda lista en segundos.

**Caso D: seguimiento de encargos.** Cuando haya encargos con fecha,
la cola puede guardar recordatorios: «mañana se recoge el encargo de
fulana, avisar hoy». Es el puente hacia los Workflows si algún día
hacemos falta.

### 2.4 La parte del correo, con honestidad

Cloudflare recibe correo gratis con dominio propio (Email Routing:
hola@tudominio llega a tu Gmail). Pero enviar correo es otra
historia: Cloudflare no es un servicio de envío pensado para esto, y
un correo enviado mal cae en spam y no sirve de aviso.

Las opciones reales:
- Un proveedor de envío con plan gratis, tipo Brevo (300 correos al
  día gratis), que es lo que ya miramos en su día. El Worker le pide
  que envíe el aviso con su clave.
- Avisos por otro canal que ya mires: por ejemplo, que el aviso te
  llegue a ti por el mismo sitio donde ya estás, en vez de correo.
  Esto hay que decidirlo según lo que de verdad revises en el
  teléfono, porque un aviso que no se ve no avisa.

Sin dominio propio, el correo saldría de una dirección del proveedor,
menos bonita pero funcional para avisos internos. Para correo de
marca a clientas sí haría falta dominio.

### 2.5 Cómo se montaría, en pasos

1. Crear la cola en Cloudflare y un Worker consumidor que sabe hacer
   dos cosas: mandar el aviso y procesar fotos.
2. Cuando Supabase recibe un comentario en revisión, algo tiene que
   enterarse para encolar el aviso. Eso se hace con un webhook de
   Supabase (un aviso automático a una dirección nuestra) que llama
   al Worker y encola la tarea.
3. El consumidor manda el correo por el proveedor elegido, con
   reintentos si falla.
4. Cron encola el resumen diario a la hora que decidamos.

### 2.6 Lo bueno

- El taller se entera solo, sin vivir dentro del panel.
- Los avisos no se pierden por un fallo: se reintentan.
- El panel no se bloquea procesando fotos.
- Es la base para encargos y recordatorios futuros.

### 2.7 Lo malo, sin maquillar

- Hoy el volumen es casi cero: un comentario en toda la historia de
  la tienda. Montar cola, webhook y proveedor de correo para eso es
  matar moscas a cañonazos.
- El correo puede caer en spam si se configura mal, y entonces el
  aviso no avisa. Hay que probarlo con tu correo real.
- Es otra pieza que mantener y otra clave que guardar.
- Si el aviso llega por correo pero tú no miras el correo, no sirve.
  El canal importa más que la tecnología.

### 2.8 Cuándo conviene

Cuando los comentarios o las preguntas sean cosa de cada semana, o
cuando lancemos el evento de cajitas y haya que estar atentos. El
primer paso barato sería solo el aviso de revisión y el resumen
diario; la cola de fotos, cuando el panel se use a menudo.

---

## 3. Veredicto conjunto

Las dos piezas son buenas herramientas guardadas en un cajón, no
tareas pendientes. Durable Objects aporta el día del evento con
unidades contadas. Queues con aviso aporta el día que haya
movimiento semanal que vigilar. Montarlas hoy sería gastar días en
resolver problemas que todavía no tenemos, y ese tiempo rinde más en
que la gente llegue a la tienda: publicaciones, fotos, precios
cuando toque y el evento de cajitas lanzado.
