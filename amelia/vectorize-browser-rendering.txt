# Vectorize y Browser Rendering, con ejemplos de cómo se ve ahora y cómo se vería

Documento del 16 de diciembre de 2026. Las imágenes que acompañan a
este documento son ejemplos hechos con fotos reales de la tienda:
`buscar-ahora.png`, `buscar-despues.png`, `compartir-ahora.png` y
`compartir-despues.png`. No son capturas de la web actual, son
muestras de cómo quedaría.

---

## 1. Vectorize: buscar por significado

### Cómo se ve ahora (`buscar-ahora.png`)

Una clienta escribe en el buscador «algo tierno para un bebé». El
buscador actual busca palabras: mira si «tierno», «bebé» o «algo»
aparecen en el nombre o la descripción de alguna pieza. Como ninguna
pieza dice eso, el resultado es «Sin resultados». La clienta se va,
aunque en la tienda hay patucos, gatitos, capibaras y pingüinos que
le habrían encantado.

Hoy el buscador tiene sinónimos que pusimos a mano y perdona los
acentos, así que «aretes», «llavero» o «ramo» funcionan bien. El
problema es solo con frases e ideas: «para regalar a mi novia»,
«algo de Halloween», «un peluchito», «para el Día de las Madres».
Nada de eso encuentra nada hoy.

### Cómo se vería con Vectorize (`buscar-despues.png`)

La misma búsqueda devuelve patucos crema, gatitos, capibaras y la
pareja de pingüinos, ordenados por cercanía de significado. La
clienta no escribió ninguna de esas palabras; escribió una idea, y
la tienda entendió la idea.

### Cómo funciona por dentro, despacio

1. Cada pieza tiene un texto: nombre, categoría y descripción. Por
   ejemplo: «Patucos crema. Patucos. Tejidos a mano para bebé, con
   cintas». Ese texto se pasa por un modelo de inteligencia
   artificial de Cloudflare (Workers AI) que lo convierte en una
   lista larga de números. Esa lista es el «significado» del texto
   en forma de números: textos que significan cosas parecidas dan
   listas de números parecidas.
2. Esas listas se guardan en Vectorize, que es una base de datos
   especializada en encontrar las listas más parecidas a una dada.
   Se guarda una por pieza, 101 en total. Se hace una vez, y cuando
   Amelia añade una pieza desde el panel, la suya se genera sola.
3. Cuando la clienta busca, su frase pasa por el mismo modelo y se
   convierte en números. Vectorize compara y devuelve las piezas
   cuyas listas están más cerca: las de significado más parecido.
4. La web enseña esas piezas en el orden que devuelve Vectorize.

El mismo truco da otra cosa gratis: «piezas parecidas a esta». Al
abrir la foto de los pingüinos, se buscan las listas más cercanas a
la de los pingüinos y salen los gatitos, las capibaras y demás
amigurumis tiernos, sin que nadie programe reglas de parecido.

### Qué ganamos y qué arriesgamos

Ganamos: búsquedas por idea que hoy dan cero resultados pasan a
vender; perdona faltas de ortografía y formas de decir («peluchito»,
«muñequito», «arete» en singular); recomendaciones de parecidas sin
trabajo manual.

Arriesgamos: el modelo tiene que entender bien el español. Hay
modelos multilingües, pero antes de fiarse hay que probarlo con
búsquedas reales nuestras en la rama futuro y ver qué devuelve. Si
devuelve cosas sin relación, se pone un suelo de parecido: por
debajo de cierto nivel, no se enseña nada o se cae al buscador de
palabras. Cada búsqueda gasta un poco de cuota gratis de Workers AI
y Vectorize; con nuestro tráfico sobra, pero si la tienda crece hay
que vigilarla.

Importante: no sustituye al buscador actual. Si la clienta escribe
«aretes», manda la palabra exacta como hoy. Vectorize entra cuando
la búsqueda es una frase o cuando el buscador de palabras no
encuentra nada. Así nunca empeora lo que ya funciona.

### Cuándo conviene

Cuando veamos en la telemetría búsquedas sin resultado. Hoy casi
nadie busca porque casi nadie entra; el día que entren clientas de
Facebook y busquen como habla la gente, esto se paga solo. Se puede
probar en la rama futuro con nuestras 101 piezas y una lista de
búsquedas de ejemplo antes de tocar la web real.

---

## 2. Browser Rendering: tarjetas de marca al compartir

### Cómo se ve ahora (`compartir-ahora.png`)

Cuando compartes el enlace de una pieza por WhatsApp o Facebook, la
vista previa es la foto tal cual, recortada como quiera la
aplicación. Se ve la pieza, pero no se sabe de qué tienda es, ni
cómo se llama, ni qué hacer después. En un grupo de Facebook lleno
de fotos, es una foto más.

### Cómo se vería con Browser Rendering (`compartir-despues.png`)

La vista previa sería una tarjeta compuesta: la foto a un lado, y al
otro la marca Amélie's Handicrafts, el nombre de la pieza, «Tejidos
a mano», un botón verde «Preguntar por WhatsApp» y «Recogida en
Holguín». Quien la ve sabe al instante qué es, de quién es y qué
tocar. En el ejemplo los pingüinos se ven con su tarjeta; cada pieza
tendría la suya con su foto y su nombre.

### Cómo funciona por dentro, despacio

Browser Rendering es un navegador Chrome de verdad corriendo en los
servidores de Cloudflare. Le das una página y te devuelve una foto
de cómo se ve, o un PDF.

El truco está en que la tarjeta no se diseña a mano pieza por pieza.
Se hace una plantilla web sencilla: foto a la izquierda, textos a la
derecha, colores de la marca. Para cada pieza, un Worker le dice al
navegador de Cloudflare: «abre la plantilla con esta foto y este
nombre y hazle una captura». La captura se guarda como imagen y se
pone como vista previa de esa pieza. Se genera una sola vez, al
crear la pieza, no en cada visita.

Otros usos del mismo navegador:
- La imagen del evento de cajitas, con el mismo estilo, sin diseñar
  a mano cada vez.
- Un catálogo en PDF para mandar por WhatsApp a quien lo pida,
  generado desde la propia web y siempre al día.
- Capturas automáticas de la tienda tras cada cambio, para cazar
  roturas visuales antes que las clientas.

### Qué ganamos y qué arriesgamos

Ganamos: cada publicación en Facebook y cada enlace por WhatsApp
lleva marca, nombre y llamada a la acción. Eso es justo lo que nos
falta hoy en los grupos: que la foto diga de dónde sale y qué hacer.
Y se genera solo, sin trabajo de diseño por pieza.

Arriesgamos poco: hay que diseñar bien la plantilla una vez; las
capturas tardan unos segundos, así que se generan al crear la pieza
y nunca delante de la clienta; la cuota gratis es pequeña, pero como
es una captura por pieza y no por visita, alcanza de sobra. Si la
cuota se agotara un mes, la vista previa volvería a ser la foto
normal, como hoy, sin romper nada.

### Cuándo conviene

De las dos, esta es la que se nota primero, porque las publicaciones
en Facebook ya las hacemos cada día y hoy salen con la foto pelada.
Se puede probar en la rama futuro generando las tarjetas de unas
cuantas piezas y enseñándotelas antes de tocar la web real.

---

## 3. Veredicto

Ninguna de las dos es urgente y ninguna cambia los cimientos.
Browser Rendering mejora lo que ya hacemos cada día en Facebook.
Vectorize prepara la tienda para cuando la gente busque hablando
normal. Las dos se prueban en la rama futuro, con ejemplos delante,
y solo pasan a la web real si al verlas convencen.
