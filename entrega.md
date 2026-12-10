# Entrega: examen final, rescate del sitio de Raíz y Brisa

Autor: Rodrigo Siurob Medina

## Parte 1. Lo que estaba mal

Lista completa, hecha leyendo `contexto.md` y comparándolo con el sitio original.

**Datos falsos o inventados** (contra `contexto.md`)
- Decía "más de 5 años de experiencia"; la marca se fundó en 2024 y tiene dos años.
- Decía "productos certificados por COFEPRIS"; no tiene certificaciones sanitarias propias.
- Decía "enviados en 24 horas"; la entrega real es de 3 a 5 días hábiles.
- El jabón de avena aparecía en $150 en el inicio, en productos y en los datos estructurados; el precio real es $180.
- El teléfono de contacto decía 442 555 0124; el real es 442 555 0142.
- Dos testimonios inventados (María G. y Ana P.); no hay testimonios reales.
- El pie decía "© 2019", antes de que existiera la marca.
- Textos genéricos que no dicen nada del negocio: "Bienvenidos a nuestra página web" y "Somos una empresa dedicada a la venta de productos".
- Mensaje "ENVÍO GRATIS EN TODOS LOS PEDIDOS", que hace perder dinero (ver parte 3).
- El contacto decía "escríbenos al correo" sin mostrar el correo, y no mostraba el horario.

**Google (SEO)**
- `<meta name="robots" content="noindex, nofollow">` en el inicio, y `robots.txt` con `Disallow: /`: el sitio le pedía a Google que no lo mostrara.
- `canonical` apuntaba a otro dominio (`tiendaejemplo-copia.com`).
- `sitemap.xml` con `localhost:3000` y una sola página.
- Título "Home" en las dos páginas; sin meta descripción.
- `lang="en"` en un sitio en español.
- Open Graph incompleto y con imagen inexistente (`og-compartir.png`).
- Datos estructurados solo del jabón, con precio equivocado y sin imagen; ninguno de la organización.
- Textos alternativos de imágenes genéricos ("imagen", "foto1") o ausentes.

**Diseño**
- Cuatro tipografías (Comic Sans, Impact, Courier, Georgia); la marca pide máximo dos.
- Colores fuera de la paleta (rosa, cian, amarillo, naranja, morado, rojo).
- Texto gris claro sobre fondo claro y letras de 10 a 13 px: casi ilegible.
- Jerarquía de títulos rota: varios `h1` por página, `h4` donde iban `h3` y títulos de 22 px en cualquier nivel.
- Imágenes de producto deformadas (cuadradas de 600x600 mostradas a 340x120).

**Celular**
- Anchos fijos de 1100 px y sin etiqueta `viewport`: en un teléfono hay que arrastrar de lado.
- La imagen principal pesaba 3.2 MB (3000x2000).

**Enlaces y botones**
- El menú "Catálogo" apuntaba a `#catalogo`, que no existe.
- Los botones "Clic aquí" y "Haz clic aquí" tenían `href="#"`: no llevan a ningún lado, y eran gris sobre gris de 10 px.
- Había dos botones principales, y ninguno decía qué pasa al pulsarlo.
- El teléfono no era un enlace, y no existía enlace a WhatsApp.

**Código sobrante**
- `alert("Bienvenido...")` que se disparaba al entrar, `console.log` de prueba y una función que pintaba la página de rojo.
- jQuery cargado desde internet sin usarse.

### Los tres problemas que más dinero o clientes le hacen perder a Lucía

1. **Envío gratis en todos los pedidos con el precio del jabón mal puesto.** Con envío gratis, el jabón de avena pierde $9.30 por pedido (-5.2%) y la crema queda en 22.1% de margen, por debajo del 30% que Lucía exige. Además, el sitio vendía el jabón a $150 y no a $180: $30 menos por cada jabón. Cada pedido de jabón costaba dinero a la dueña.
2. **El sitio era invisible para Google.** El `noindex`, el `Disallow: /` y el `canonical` ajeno le dicen al buscador que no muestre ni indexe el sitio. Quien busca "cosmética natural Querétaro" nunca llega, y todas las ventas dependen de que Lucía mande el enlace a mano.
3. **No se podía comprar desde el celular.** Su cliente tiene de 25 a 45 años, compra desde el celular y pide por WhatsApp. El sitio medía 1100 px fijos, tenía letras de 10 a 13 px grises y botones sin enlace; no existía ningún enlace a WhatsApp. Quien llegaba no tenía cómo pedir.

Los datos falsos (COFEPRIS, 24 horas, 5 años y testimonios inventados) son un riesgo adicional: prometen lo que Lucía no puede cumplir, generan quejas y pueden causar problemas con la autoridad.

## Parte 2. Mis skills

> [EDITA ESTA PARTE ANTES DE ENVIAR] Escribe aquí solo las skills que realmente usaste y lo que realmente te devolvieron. Lo que sigue es una estructura de ejemplo con dos skills; reemplaza los nombres y verifica cada afirmación contra la salida de tu agente.

**Skill 1: [nombre de tu skill de diseño]**
- Qué le pedí: revisar y arreglar el diseño del inicio y de productos con la paleta, las dos tipografías y el estilo de `contexto.md`.
- Qué arregló: [lo que realmente hizo, por ejemplo paleta de marca, dos tipografías, contraste, tamaños de letra, anchos flexibles e imágenes sin deformar].
- Un problema que no vio: [verifica cuál se le escapó; en este sitio, lo más probable es que no detectara los datos falsos de `contexto.md` (5 años, COFEPRIS, 24 horas, testimonios), porque no son un problema visual].

**Skill 2: [nombre de tu skill de SEO]**
- Qué le pedí: revisar todo lo que impide que Google encuentre el sitio.
- Qué arregló: [lo que realmente hizo, por ejemplo `noindex`, `robots.txt`, `canonical`, `sitemap`, títulos, descripciones, Open Graph y datos estructurados].
- Un problema que no vio: [verifica cuál se le escapó; por ejemplo, que el precio de los datos estructurados ($150) contradecía a `contexto.md` ($180), o el teléfono equivocado de la sección de contacto].

**Cómo comprobé que no se escapó nada más:** repasé la lista de la parte 1 contra el sitio final, abrí las dos páginas en el celular y busqué en los archivos los datos viejos (`150`, `0124`, `2019`, `COFEPRIS`, `24 horas`, `noindex`, `Disallow`, `alert`, `href="#"`) para confirmar que ya no aparecen.

## Parte 3. La decisión

**Margen por pedido** = (precio − costo de producción − comisión − envío que paga el negocio) ÷ precio. La comisión es 3.5% del cobro más $3. El envío le cuesta $95 al negocio.

Con envío gratis en todos los pedidos de un solo producto:

| Producto | Precio | Costo de producción | Comisión | Envío | Utilidad | Margen |
|---|---|---|---|---|---|---|
| Jabón de avena | $180 | $85 | $9.30 | $95 | -$9.30 | -5.2% |
| Crema de caléndula | $320 | $140 | $14.20 | $95 | $70.80 | 22.1% |
| Set de regalo | $540 | $230 | $21.90 | $95 | $193.10 | 35.8% |

Solo el set cumple el 30% con envío gratis. Con el envío gratis en todo, Lucía pierde dinero en el jabón y gana menos de 30% en la crema.

**Pedidos combinados con envío gratis** (el envío se paga una vez por pedido):

| Pedido | Total | Margen |
|---|---|---|
| 2 jabones | $360 | 22.1% |
| 3 jabones | $540 | 31.1% |
| Jabón + crema | $500 | 31.9% |
| 2 cremas | $640 | 37.4% |
| Jabón + set | $720 | 39.1% |

Todo pedido desde $500 supera el 30%. Los pedidos menores quedan por debajo (por ejemplo, 2 jabones dan 22.1%).

**Recomendación a Lucía:** no ofrecer envío gratis en todos los pedidos. Ofrecer **envío gratis en pedidos desde $500** y cobrar $95 de envío en pedidos menores. Así todos los pedidos con envío gratis dejan al menos 31% de margen, y se conserva el gancho del envío gratis frente a la competencia. Si Lucía insiste en envío gratis en todo, el jabón tendría que venderse a $275 para llegar al 30%, lo que sube su precio por encima de lo que hoy cobra.

**Qué cambié en el sitio**
- El banner "ENVÍO GRATIS EN TODOS LOS PEDIDOS" ahora dice "Envío gratis en pedidos desde $500 · Entrega en 3 a 5 días hábiles".
- La página de productos tiene una sección "Envíos" con el monto mínimo, el costo de $95 para pedidos menores y el plazo de entrega.
- Corregí el precio del jabón a $180 en el sitio y en los datos estructurados.
