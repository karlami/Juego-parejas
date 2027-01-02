# 02 — Requerimientos

**Última actualización:** 2027-01-02  
**Convención de estados:**
- `Confirmado (alto nivel)`: solicitado explícitamente por el usuario; falta bajar a reglas finas si aplica.
- `Por detallar`: mencionado con ejemplos orientativos o términos ambiguos que requieren confirmación.

> **Importante:** Las cantidades, tiempos o ejemplos mencionados en el texto original (ej. *5 artículos al día*, *2 horas de cocción*) se conservan como **referencias iniciales**, no como valores finales definitivos.

---

## A. Mundo compartido y acceso

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-01 | Juego diseñado para parejas (dos usuarios vinculados en un mismo mundo). | Confirmado (alto nivel) | Describir cómo se maneja la creación, unión y recuperación de mundo. |
| RF-02 | Creación del mundo compartido mediante un código. | Confirmado (alto nivel) | Por definir formato del código, expiración, cantidad de intentos y si se usa también para reingresar. |

---

## B. Personajes, NPCs, movimiento e interacción

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-03 | Los personajes jugables y los NPCs serán **humanos**. | Confirmado (alto nivel) | Aclaración explícita respecto a las referencias visuales, que muestran animales. |
| RF-04 | Personalización de personajes (al menos peinados y vestimenta). | Confirmado (alto nivel) | Por definir qué otras categorías existirán (tono de piel, accesorios, expresiones, etc.). |
| RF-05 | Los personajes pueden caminar por los distintos escenarios. | Confirmado (alto nivel) | Por definir tipo de control (toque/clic, joystick, teclado). |
| RF-06 | Los personajes pueden interactuar con los elementos del escenario. | Confirmado (alto nivel) | Por definir qué interacciones específicas tendrá cada tipo de objeto. |

---

## C. Mascota(s)

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-07 | Existencia de mascota(s) dentro del mundo compartido. | Por detallar | En la descripción se mencionó tanto «una mascota» como «mascotas personalizables»; confirmar si es 1 o múltiples. |
| RF-08 | Personalización estética de la(s) mascota(s) mediante artículos comprables. | Confirmado (alto nivel) | Por definir especie(s), interacciones y slots estéticos. |

---

## D. Casa y espacios

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-09 | La casa permite decorar a gusto colocando sillones, muebles y cambiando colores de todos los elementos. | Confirmado (alto nivel) | Inspiración declarada: *Tsuki Odyssey*. |
| RF-10 | Se puede cambiar textura y elementos de la casa (paredes, pisos, etc. — alcance exacto por definir). | Confirmado (alto nivel) | También aplica a panadería y jardín. |
| RF-11 | Estructura de **2 pisos**, más un **3.er piso accesible mediante el pase mensual de pago**. La pareja puede usarlo y colocar muebles durante la vigencia del pase. | Confirmado (alto nivel) | Por definir qué contenido alberga cada piso y qué ocurre con los muebles al vencer el pase (RF-49). |
| RF-12 | Espacios mencionados en la casa: dormitorio, cuarto/salón de juegos y cuarto artístico. | Por detallar | Confirmar si «salón de arte y juegos», «cuarto juegos» y «cuarto artístico» son 2 cuartos separados o 1 compartido. |
| RF-13 | En el cuarto artístico se puede **dibujar en tiempo real** y debe ser personalizable. | Confirmado (alto nivel) | Por definir herramientas de dibujo, si ambos pueden dibujar simultáneamente y si los dibujos se exponen en la casa / álbum. |
| RF-14 | Para pasar de un espacio a otro dentro de la casa, el personaje cruza una **puerta**. | Confirmado (alto nivel) | Contrastar con los botones de navegación rápida visibles en la imagen de referencia (ver [04_preguntas_abiertas.md](04_preguntas_abiertas.md)). |

---

## E. Economía, moneda «Mandarina» y Tienda

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-15 | Moneda principal del juego: **mandarina**. | Confirmado (alto nivel) | Iconografía de mandarina/naranja acorde a la paleta definida. |
| RF-16 | La tienda se organiza en **múltiples departamentos**, donde cada piso de la tienda corresponde a un departamento («cuarto aparte» independiente). | Confirmado (alto nivel) | Ver RF-16a, RF-16b y RF-17 a RF-20. Orden exacto de pisos por confirmar. |
| RF-16a | Para pasar de un departamento («piso») de la tienda a otro se necesita **cruzar una puerta**. | Confirmado (alto nivel) | Mismo principio de transición física que la casa (RF-14). Orden de pisos y diseño de la puerta/transición por definir. |
| RF-16b | La **estética y los colores** de cada departamento van acordes al tipo de artículos que se venden en él, y cada piso debe verse como parte de un **edificio comercial / tienda** (no como cuartos de una casa). | Confirmado (alto nivel) | Por definir paleta/tema exacto de cada departamento, elementos comerciales (mostrador, góndolas, señalización, vitrinas, etc.) y si extienden o reemplazan la paleta general. |
| RF-17 | **Departamento de elementos decorativos:** stock diario limitado (ejemplo mencionado: 5 artículos al día). Al comprar un artículo, su slot aparece como «vendido». Al día siguiente se actualiza con nuevos muebles/decoración. | Confirmado (alto nivel) / valores por detallar | Confirmar cantidad exacta diaria, hora de reinicio y si el stock es compartido entre ambos integrantes de la pareja. |
| RF-18 | **Departamento de electrodomésticos:** progresión por prerequisitos (ejemplo mencionado: la licuadora avanzada solo aparece/se desbloquea tras comprar la básica). | Confirmado (alto nivel) | Definir árbol o niveles de electrodomésticos. |
| RF-19 | **Departamento de estética (personajes y mascotas):** venta de peinados, vestimenta y artículos estéticos para mascotas. | Confirmado (alto nivel) | Confirmar si personajes y mascotas comparten departamento o se dividen en dos. |
| RF-20 | **Sección/departamento de jardín:** venta de cultivos, semillas y elementos relacionados. | Por detallar | Confirmar si es un departamento independiente o subsección de otra tienda. |
| RF-21 | Opción de comprar monedas mandarina con **dinero real**. | Confirmado (alto nivel) | Paquetes, precios y plataforma de cobro por definir. |
| RF-22 | Posibilidad de ver **anuncios diarios** (a cambio de recompensa, por confirmar). | Por detallar | Confirmar si otorgan mandarinas, aceleradores u otra cosa, y límite diario. |
| RF-23 | Obtención de monedas mandarina cumpliendo pedidos del **tablón de pedidos** (panadería-cafetería y jardín). | Confirmado (alto nivel) | Por definir recompensas y curva económica. |

---

## F. Panadería-Cafetería y entregas

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-24 | Negocio de **panadería-cafetería extendible**. | Confirmado (alto nivel) | Definir cómo se expande (tamaño físico, capacidad, estaciones, pisos). |
| RF-25 | Presencia de **clientes** en la panadería-cafetería. | Confirmado (alto nivel) | Recordar: NPCs humanos. Comportamiento por definir. |
| RF-26 | Se puede **hornear / cocinar** productos para cumplir el tablón de pedidos. | Confirmado (alto nivel) | Los artículos tienen tiempo de preparación (ejemplo mencionado: 2 horas). |
| RF-27 | Posibilidad de cambiar textura y elementos de la panadería-cafetería. | Confirmado (alto nivel) | Mismo principio de personalización que la casa y el jardín. |
| RF-28 | Entregar pedidos mediante un **medio de transporte**, recorriendo la ciudad hasta el lugar de entrega. | Confirmado (alto nivel) | Definir el recorrido, los controles y si intervienen tiempos de viaje. Ver RF-56. |
| RF-29 | Notificación que indique cuándo un artículo/pedido está listo para entregar. | Confirmado (alto nivel) | Ver sección K (Notificaciones). |

---

## G. Jardín

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-30 | El jardín permite tener **flores** y **cultivos**. | Confirmado (alto nivel) | Catálogo y espacio disponible por definir. |
| RF-31 | Mecánica de **riego** con **cronómetro** para saber cuándo volver a regar las plantas. | Confirmado (alto nivel) | Por definir tiempos, consecuencias si no se riega (marchitarse o solo pausar crecimiento) y si la pareja comparte el cuidado. |
| RF-32 | Las flores y cultivos se pueden vender a través del **tablón de pedidos**. | Confirmado (alto nivel) | Confirmar si también hay venta directa fuera del tablón. |
| RF-33 | Posibilidad de cambiar textura y elementos del jardín. | Confirmado (alto nivel) | Suelo, cercas, macetas, decoración exterior, etc. por definir. |

---

## H. Progresión y desbloqueables

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-34 | Dificultad progresiva: no todo está disponible desde el inicio. | Confirmado (alto nivel) | Aplicable a espacios, objetos y progresión general. |
| RF-35 | Desbloqueo de diferentes espacios al alcanzar distintos **logros**. | Confirmado (alto nivel) | Definir lista de logros y qué espacio/beneficio desbloquea cada uno. |

---

## I. Álbum de fotos

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-36 | Álbum de fotos para agregar fotos tomadas en el momento dentro del juego (ej. capturas/screenshots del momento). | Confirmado (alto nivel) | Por definir si ambos miembros ven y editan el mismo álbum, límite de almacenamiento, marcos/stickers, etc. |
| RF-37 | Los logros pueden generar imágenes que se añadan al álbum. | Confirmado (alto nivel) | Definir estilo/formato de esas imágenes conmemorativas. |

---

## J. Zonas temporales: Playa y Montaña

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-38 | Existencia de una zona de **playa** y una zona de **montaña**. | Confirmado (alto nivel) | Por definir si hay más zonas a futuro. |
| RF-39 | Acceso a playa y montaña mediante un **medio de transporte**. | Confirmado (alto nivel) | Confirmar si es el mismo tipo de transporte de entregas u otro. |
| RF-40 | Ambas zonas están disponibles **por tiempo limitado**. | Confirmado (alto nivel) | Definir si la limitación es por evento/temporada, rotación semanal, o duración de visita por boleto/viaje. |
| RF-41 | Cada zona cuenta con una **tienda con productos exclusivos** de esa zona. | Confirmado (alto nivel) | Definir si se compran con mandarina u otra moneda temporal. |
| RF-42 | Cada zona cuenta con **minijuegos exclusivos**. | Confirmado (alto nivel) | Definir qué minijuegos y sus recompensas. |

---

## K. Correspondencia (inspiración: *Slowly*)

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-43 | Configuración de las **ciudades** de ambos integrantes de la pareja. | Confirmado (alto nivel) | Definir privacidad/precisión (ciudad, país o coordenadas aproximadas). |
| RF-44 | Envío de cartas entre ambos miembros de la pareja. | Confirmado (alto nivel) | Definir si permite adjuntos (fotos del álbum, dibujos del cuarto artístico, sellos, etc.). |
| RF-45 | Cálculo del **tiempo de entrega** de la carta en función de la distancia entre ambas ciudades (puede tardar días según qué tan lejos estén). | Confirmado (alto nivel) | Definir fórmula/velocidad y si hay cartas especiales o un tiempo mínimo/máximo para parejas que vivan en la misma ciudad. |

---

## L. Notificaciones

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-46 | Envío de **notificaciones al teléfono** para eventos con duración/temporizador. | Confirmado (alto nivel) | Ejemplo dado: artículos cocinados/horneados (ej. 2 horas) avisan cuando están listos. |
| RF-47 | Notificación cuando un pedido esté listo para entregar. | Confirmado (alto nivel) | También evaluar a futuro si riego, cartas entrantes, reinicio de tienda o zonas temporales enviarán notificaciones. |

---

## M. Pase mensual

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-48 | Ofrecer un **pase mensual** adquirido con **dinero real**. Sus beneficios terminan al finalizar el mes en que se realiza la suscripción. | Confirmado (alto nivel) | Precio, forma de cobro, renovación y zona horaria del vencimiento por definir. |
| RF-49 | El pase permite acceder al **tercer piso de la casa**, usarlo y decorarlo con muebles durante su vigencia. El acceso termina al finalizar el mes de suscripción. | Confirmado (alto nivel) | Definir qué sucede con los muebles colocados al vencer el pase. |
| RF-50 | El pase otorga una **cantidad fija de mandarinas**. | Confirmado (alto nivel) / cantidad por definir | Definir cantidad, momento de entrega y si la reciben ambos integrantes o el mundo compartido. |
| RF-51 | El pase da acceso a **artículos exclusivos de la tienda** durante su vigencia. El acceso termina al finalizar el mes de suscripción. | Confirmado (alto nivel) | Definir catálogo, condiciones de compra y uso de artículos ya adquiridos al vencer el pase. |
| RF-52 | Durante su vigencia, el pase aplica un **multiplicador a las mandarinas obtenidas al completar pedidos** del tablón. | Confirmado (alto nivel) / multiplicador por definir | Se mencionó **1.5×** como ejemplo. Definir el valor final y el redondeo. |
| RF-53 | Durante su vigencia, el pase da acceso a una **cantidad fija de pedidos adicionales** en el tablón. | Confirmado (alto nivel) / cantidad por definir | Definir cantidad, frecuencia de renovación y si los pedidos se comparten entre ambos integrantes. |

---

## N. Diario y calendario

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-54 | Incluir un **diario vinculado al calendario** del juego. | Confirmado (alto nivel) | Definir si el diario es compartido o personal y cómo se consultan las entradas desde el calendario. |
| RF-55 | Permitir anotar **fechas importantes y detalles asociados**, como citas y aniversarios. | Confirmado (alto nivel) | Definir los campos de cada entrada y si se permiten fechas recurrentes o recordatorios. |

---

## O. Transporte para entregas

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RF-56 | Los jugadores pueden conseguir en la **tienda** los medios de transporte para entregar pedidos. | Confirmado (alto nivel) | Definir tipos de transporte, precios y en qué departamento se ofrecen. |

---

## Requerimientos no funcionales / de interfaz (iniciales)

| ID | Requerimiento | Estado | Notas / Origen |
|---|---|---|---|
| RNF-01 | Respetar la paleta de colores y reglas de contraste/uso definidas en [03_direccion_visual.md](03_direccion_visual.md). | Confirmado | Texto en cacao, fondos grandes en crema, naranja intenso restringido a áreas pequeñas, evitar amarillo sobre crema. |
| RNF-02 | Combinar colores de estado (ej. casilla válida/ocupada) con **texto o iconos** para no depender únicamente del color. | Confirmado | Requisito explícito de accesibilidad/legibilidad. |

---

## Sugerencias opcionales para evaluar (NO son requerimientos ni decisiones)

> Estas son únicamente ideas para que el equipo evalúe si desea incorporarlas o descartarlas:

- *Integración entre módulos:* evaluar si los dibujos del cuarto artístico pueden colgarse como cuadros en la casa o adjuntarse a las cartas y al álbum de fotos.
- *Privacidad en correspondencia:* permitir elegir únicamente ciudad/región (sin dirección exacta) para calcular la distancia.
- *Notificaciones configurables:* permitir silenciar o elegir qué tipos de notificaciones recibir (cocina, riego, cartas, tienda diaria).
- *Parejas en la misma ciudad:* definir un tiempo base mínimo en correspondencia (ej. horas) para que la mecánica siga teniendo encanto si ambos están cerca.
