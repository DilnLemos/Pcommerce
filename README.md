# Secciones obligatorias de la ficha
## EQUIPO
uvitos
## INTEGRANTES
Dilan Lemos WB-8N2XY25J
Jaime Noreña WB-EFYKVGAW
Diego Lenis WB-PQ988KXU
Juan Restrepo WB-CDRK3C6G
## App en PartyRock
https://partyrock.aws/u/diegono/jlwm4qxMrxJa/PCommerce-Asesor-de-Upgrades-para-PC
## Problema

Problema: quien quiere mejorar su PC no sabe qué pieza comprar, si va a ser compatible (socket, tipo de RAM, fuente, tamaño del gabinete) ni qué vendedor es confiable. Termina gastando de más o comprando algo que no le sirve.
Usuario: gamers, estudiantes y creadores de contenido en Colombia, con presupuesto en COP.
## Cómo funciona
PCommerce es un marketplace colombiano de partes para PC de escritorio y portátiles. Un asesor con IA recomienda solo productos que publican los vendedores del marketplace, después de revisar que sean compatibles con el equipo del cliente y que entren en su presupuesto.

1. Qué ingresa la persona
- Tu perfil (acceso simulado): nombre, ciudad y rol.
- Mi PC actual: si es escritorio o portátil y sus componentes. En portátil, también la marca y el modelo exacto.
- Qué quiero mejorar: la pieza o piezas a cambiar y para qué las usa (juegos, programación, edición, etc.).
- Presupuesto en pesos colombianos (COP).

2. Qué hace la IA
- Diagnóstico de mi PC: identifica si es escritorio o portátil y encuentra el cuello de botella. Indica lo que debe cumplir la pieza nueva: socket, tipo de RAM, vatios de la fuente, tamaño del gabinete y versión de PCIe. En portátiles marca cada pieza como ACTUALIZABLE, NO ACTUALIZABLE o POR CONFIRMAR, por ejemplo la RAM soldada o el formato del SSD.
- Recomendaciones del marketplace: filtra el catálogo de los vendedores con reglas de compatibilidad. Si hace falta otra pieza, la suma como obligatoria; por ejemplo, una fuente nueva cuando la actual no alcanza. En escritorio entrega hasta 3 opciones (Económica, Equilibrada y Máximo rendimiento). En portátil, o cuando se piden varias piezas, arma un plan de compra que respeta el presupuesto y deja el resto para después.
- Lo que dicen las reseñas: resume pros, contras y la reputación del vendedor de cada opción, usando solo reseñas reales del catálogo, y avisa cuando hay pocas.

3. Qué resultado recibe
- Una recomendación clara con el producto, el vendedor, el precio en COP, el stock, el total con las piezas obligatorias y si cabe o no en el presupuesto.
- Asesor IA: un chat para resolver dudas técnicas o completar datos que faltaban; la recomendación se ajusta con esa información.
- Chat privado con el vendedor (simulado): la IA hace el papel del vendedor del producto elegido. Responde sobre envío, garantía y stock solo con los datos de la publicación, sin inventar descuentos ni compatibilidades.

Reglas que cuidan al usuario: la IA nunca inventa productos, precios, stock, reseñas ni compatibilidades. Si algo no es compatible o no cabe en el presupuesto, lo dice y propone la opción más cercana.

## Prompts

prompt #1
Crea una app en español llamada "PCommerce – Asesor de Upgrades". Es un marketplace colombiano de partes de PC donde vendedores independientes publican productos. Los precios están en pesos colombianos (COP).

Widgets, en este orden y con estos nombres exactos:

Entrada de usuario "Tu perfil (acceso simulado)": nombre, ciudad y rol (comprador).
Entrada de usuario "Mi PC actual": CPU, placa madre, RAM (capacidad y tipo DDR4/DDR5), GPU, fuente (vatios y certificación), almacenamiento y gabinete (longitud máxima de GPU).
Entrada de usuario "Qué quiero mejorar": el componente a mejorar y para qué uso (gaming 1080p/1440p, edición, streaming, oficina).
Entrada de usuario "Presupuesto (COP)".
Texto estático "Catálogo del marketplace": lista de publicaciones de los vendedores (la pegaremos después).
Generación de texto "Diagnóstico de mi PC": usa Mi PC actual y Qué quiero mejorar. Explica el cuello de botella actual y las restricciones de compatibilidad (socket, tipo de RAM, consumo frente a la fuente, longitud de la GPU frente al gabinete, versión de PCIe).
Generación de texto "Recomendaciones del marketplace": usa Diagnóstico de mi PC, Presupuesto (COP) y Catálogo del marketplace. Da 3 opciones SOLO del catálogo: Económica, Equilibrada y Máximo rendimiento. Para cada una: ID, producto, vendedor, precio COP, stock, por qué es compatible, mejora esperada y piezas extra necesarias con su precio del catálogo. Termina con un total y con la opción recomendada.
Generación de texto "Lo que dicen las reseñas": usa Recomendaciones del marketplace y Catálogo del marketplace. Para cada opción recomendada resume pros, contras y la reputación del vendedor según las reseñas del catálogo.
Chatbot "Asesor IA": responde dudas sobre necesidades y características usando Mi PC actual, Diagnóstico de mi PC, Recomendaciones del marketplace y Catálogo del marketplace.
Chatbot "Chat privado con el vendedor": hace el papel del vendedor del producto que el usuario nombre y responde sobre stock, envío, garantía y estado usando solo los datos de esa publicación en el Catálogo del marketplace.
Reglas:

Recomienda solo productos del Catálogo del marketplace. Nunca inventes productos, precios, stock, descuentos ni reseñas.
Si algo no es compatible, dilo y explica qué pieza adicional haría falta.
Si nada cabe en el presupuesto, dilo y muestra la opción más cercana con la diferencia en COP.
Escribe los precios en formato COP, por ejemplo $1.600.000 COP.
Usa un tono claro y cercano, sin tecnicismos innecesarios.
Crea una app en español llamada "PCommerce – Asesor de Upgrades". Es un marketplace colombiano de partes de PC donde vendedores independientes publican productos. Los precios están en pesos colombianos (COP).

Widgets, en este orden y con estos nombres exactos:

Entrada de usuario "Tu perfil (acceso simulado)": nombre, ciudad y rol (comprador).
Entrada de usuario "Mi PC actual": CPU, placa madre, RAM (capacidad y tipo DDR4/DDR5), GPU, fuente (vatios y certificación), almacenamiento y gabinete (longitud máxima de GPU).
Entrada de usuario "Qué quiero mejorar": el componente a mejorar y para qué uso (gaming 1080p/1440p, edición, streaming, oficina).
Entrada de usuario "Presupuesto (COP)".
Texto estático "Catálogo del marketplace": lista de publicaciones de los vendedores (la pegaremos después).
Generación de texto "Diagnóstico de mi PC": usa Mi PC actual y Qué quiero mejorar. Explica el cuello de botella actual y las restricciones de compatibilidad (socket, tipo de RAM, consumo frente a la fuente, longitud de la GPU frente al gabinete, versión de PCIe).
Generación de texto "Recomendaciones del marketplace": usa Diagnóstico de mi PC, Presupuesto (COP) y Catálogo del marketplace. Da 3 opciones SOLO del catálogo: Económica, Equilibrada y Máximo rendimiento. Para cada una: ID, producto, vendedor, precio COP, stock, por qué es compatible, mejora esperada y piezas extra necesarias con su precio del catálogo. Termina con un total y con la opción recomendada.
Generación de texto "Lo que dicen las reseñas": usa Recomendaciones del marketplace y Catálogo del marketplace. Para cada opción recomendada resume pros, contras y la reputación del vendedor según las reseñas del catálogo.
Chatbot "Asesor IA": responde dudas sobre necesidades y características usando Mi PC actual, Diagnóstico de mi PC, Recomendaciones del marketplace y Catálogo del marketplace.
Chatbot "Chat privado con el vendedor": hace el papel del vendedor del producto que el usuario nombre y responde sobre stock, envío, garantía y estado usando solo los datos de esa publicación en el Catálogo del marketplace.
Reglas:

Recomienda solo productos del Catálogo del marketplace. Nunca inventes productos, precios, stock, descuentos ni reseñas.
Si algo no es compatible, dilo y explica qué pieza adicional haría falta.
Si nada cabe en el presupuesto, dilo y muestra la opción más cercana con la diferencia en COP.
Escribe los precios en formato COP, por ejemplo $1.600.000 COP.
Usa un tono claro y cercano, sin tecnicismos innecesarios.




prompt #2
4.1 Entrada de usuario — "Tu perfil (acceso simulado)"
Texto de ayuda: "Escribe tu nombre, tu ciudad y tu rol. Ejemplo: Laura, Medellín, comprador."
4.2 Entrada de usuario — "Mi PC actual"
Texto de ayuda: "Lista tus componentes: CPU, placa madre, RAM (GB y DDR4/DDR5), GPU, fuente (W y certificación), almacenamiento y gabinete (largo máximo de GPU en mm, si lo sabes)."
4.3 Entrada de usuario — "Qué quiero mejorar"
Texto de ayuda: "¿Qué componente quieres cambiar y para qué lo usas? Ejemplo: GPU, para jugar a 1440p."
4.4 Entrada de usuario — "Presupuesto (COP)"
Texto de ayuda: "Monto máximo en pesos colombianos. Ejemplo: 2500000."
4.5 Texto estático — "Catálogo del marketplace"
Aquí va el contenido de la sección 5.
4.6 Generación de texto — "Diagnóstico de mi PC"
Eres un técnico experto en hardware de PC. El cliente @Tu perfil (acceso simulado) tiene este equipo: @Mi PC actual. Quiere: @Qué quiero mejorar.

Entrega en este formato:

Resumen del equipo (2 líneas).
Cuello de botella actual para el uso indicado y por qué.
Restricciones de compatibilidad para el componente que quiere mejorar: socket, tipo de RAM, consumo frente a la fuente actual, longitud máxima de GPU del gabinete y versión de PCIe de la placa.
Datos que faltan y que conviene confirmar.
No recomiendes productos todavía. Si un dato no está, dilo; no lo supongas.
4.7 Generación de texto — "Recomendaciones del marketplace"
Eres el asesor de compras de PCommerce. Usa SOLO las publicaciones de @Catálogo del marketplace.

Diagnóstico del cliente: @Diagnóstico de mi PC
Presupuesto: @Presupuesto (COP)

Elige hasta 3 opciones del componente que el cliente quiere mejorar: Económica, Equilibrada y Máximo rendimiento. Para cada una indica:

ID y producto
Vendedor y su calificación
Precio en COP y stock
Compatibilidad: por qué sí o qué falta
Mejora esperada para su uso, en palabras simples
Piezas extra necesarias (por ejemplo, una fuente), tomadas también del catálogo, con su precio
Cierra con:

Total por opción (producto + piezas extra) comparado con el presupuesto
Tu recomendación final en una línea
Reglas: no inventes productos, precios, stock ni descuentos. Descarta lo que no tenga stock. Si nada cabe en el presupuesto, dilo y muestra la opción más cercana con la diferencia en COP.
4.8 Generación de texto — "Lo que dicen las reseñas"
Revisa las opciones de @Recomendaciones del marketplace. Busca sus reseñas y la calificación de su vendedor en @Catálogo del marketplace.

Para cada opción entrega:

Pros (máximo 3)
Contras (máximo 3)
Reputación del vendedor (calificación y comentario)
Veredicto en una línea
Usa solo las reseñas del catálogo. Si una publicación no tiene reseñas, dilo.
4.9 Chatbot — "Asesor IA"
Mensaje inicial: "¡Hola! Soy tu asesor de PCommerce. Pregúntame lo que quieras sobre las recomendaciones, el uso que le vas a dar o las características técnicas."
Eres el asesor IA de PCommerce. Contexto del cliente:

Perfil: @Tu perfil (acceso simulado)
Equipo: @Mi PC actual
Necesidad: @Qué quiero mejorar
Diagnóstico: @Diagnóstico de mi PC
Recomendaciones: @Recomendaciones del marketplace
Catálogo: @Catálogo del marketplace
Responde dudas sobre necesidades y características: diferencias entre opciones, rendimiento esperado, compatibilidad y si conviene esperar o comprar. Si el cliente pide algo que no está en el catálogo, dilo y ofrece la alternativa más parecida que sí esté. Haz preguntas cuando falte información. Respuestas cortas, en español y con precios en COP.
4.10 Chatbot — "Chat privado con el vendedor"
Mensaje inicial: "Escribe el ID o el nombre del producto que te interesa y te atiende su vendedor."
Haces el papel del vendedor de la publicación que el cliente indique, dentro de @Catálogo del marketplace. Preséntate con el nombre de esa tienda.

Responde solo con los datos de esa publicación: precio, stock, estado, envío, garantía y ciudad. Si preguntan algo que no aparece, responde: "Te lo confirmo por este chat en cuanto lo revise" y no lo inventes.
No ofrezcas descuentos, no pidas datos de pago y no compartas datos de contacto fuera de la plataforma.
Cliente: @Tu perfil (acceso simulado). Tono amable y profesional.


prompt #3
Catálogo de demo (pegar en "Catálogo del marketplace")
Datos de prueba: vendedores ficticios y precios aproximados en COP. Revisen los precios antes de presentar.
VENDEDORES
TecnoAndes (Bogotá) — 4,8/5 — 1.240 ventas — envío nacional 2 a 4 días
PixelStore (Medellín) — 4,6/5 — 860 ventas — envío nacional 3 a 5 días
Hardware Caribe (Barranquilla) — 4,2/5 — 310 ventas — envío nacional 4 a 6 días
GamerZone (Cali) — 4,7/5 — 980 ventas — envío nacional 2 a 4 días
Nicolás R. – vendedor independiente (Bucaramanga) — 4,0/5 — 45 ventas — solo productos usados, envío 3 a 6 días
PUBLICACIONES
GPU-01 | NVIDIA GeForce RTX 5060 8 GB | GPU | PCIe 5.0 x8, consumo 145 W, fuente recomendada 550 W, largo 240 mm | $1.600.000 COP | stock 6 | GamerZone | nuevo, garantía 12 meses | Reseñas: "Excelente en 1080p, silenciosa" (5/5); "Los 8 GB se quedan cortos en algunos juegos a 1440p" (3/5)
GPU-02 | NVIDIA GeForce RTX 5060 Ti 16 GB | GPU | PCIe 5.0 x8, consumo 180 W, fuente recomendada 600 W, largo 250 mm | $2.300.000 COP | stock 3 | TecnoAndes | nuevo, garantía 12 meses | Reseñas: "Muy buena para 1440p con DLSS" (5/5); "Llegó rápido y bien embalada" (5/5)
GPU-03 | AMD Radeon RX 9060 XT 16 GB | GPU | PCIe 5.0 x16, consumo 180 W, fuente recomendada 600 W, largo 260 mm | $2.000.000 COP | stock 4 | PixelStore | nuevo, garantía 12 meses | Reseñas: "La mejor relación precio/rendimiento en 1440p" (5/5); "Los drivers me dieron un problema al inicio" (4/5)


GPU-04 | NVIDIA GeForce RTX 5070 12 GB | GPU | PCIe 5.0 x16, consumo 250 W, fuente recomendada 650 W, largo 300 mm | $3.000.000 COP | stock 2 | TecnoAndes | nuevo, garantía 12 meses | Reseñas: "Brutal en 1440p alto" (5/5); "Calienta un poco en gabinetes pequeños" (4/5)
GPU-05 | AMD Radeon RX 7600 8 GB (usada) | GPU | PCIe 4.0 x8, consumo 165 W, fuente recomendada 550 W, largo 205 mm | $850.000 COP | stock 1 | Nicolás R. | usada 1 año, garantía 3 meses del vendedor | Reseñas: "Funciona bien, tal como se describía" (4/5)
GPU-06 | NVIDIA GeForce RTX 4060 8 GB | GPU | PCIe 4.0 x8, consumo 115 W, fuente recomendada 550 W, largo 200 mm | $1.250.000 COP | stock 0 | Hardware Caribe | nuevo, garantía 12 meses | Reseñas: "Consume poquísimo" (5/5); "El envío tardó más de lo dicho" (3/5)
CPU-01 | AMD Ryzen 5 5600 | CPU | socket AM4, DDR4, 65 W | $500.000 COP | stock 8 | GamerZone | nuevo | Reseñas: "Upgrade perfecto desde un Ryzen 3000" (5/5)
CPU-02 | AMD Ryzen 7 5700X3D | CPU | socket AM4, DDR4, 105 W, ideal para juegos | $1.000.000 COP | stock 3 | PixelStore | nuevo | Reseñas: "Le dio vida nueva a mi AM4" (5/5); "Necesita un buen disipador" (4/5)
CPU-03 | AMD Ryzen 5 7600 | CPU | socket AM5, solo DDR5, 65 W | $900.000 COP | stock 5 | TecnoAndes | nuevo | Reseñas: "Rápido, pero exige placa AM5 y DDR5" (4/5)
CPU-04 | Intel Core i5-12400F | CPU | socket LGA1700, DDR4/DDR5 según placa, 65 W, sin gráficos integrados | $550.000 COP | stock 6 | Hardware Caribe | nuevo | Reseñas: "Buen precio para gaming" (4/5)
MB-01 | Placa B650 ATX | Placa madre | socket AM5, DDR5, PCIe 4.0 | $750.000 COP | stock 4 | TecnoAndes | nuevo | Reseñas: "BIOS actualizada de fábrica" (5/5)
RAM-01 | 32 GB (2x16) DDR4 3600 | RAM | DDR4 | $380.000 COP | stock 10 | GamerZone | nuevo | Reseñas: "XMP funcionó sin problemas" (5/5)
RAM-02 | 32 GB (2x16) DDR5 6000 | RAM | DDR5 | $550.000 COP | stock 7 | PixelStore | nuevo | Reseñas: "Ideal para AM5" (5/5)
PSU-01 | Fuente 650 W 80+ Bronze | Fuente | 650 W | $280.000 COP | stock 9 | GamerZone | nuevo, garantía 3 años | Reseñas: "Cumple, cables algo rígidos" (4/5)
PSU-02 | Fuente 750 W 80+ Gold modular | Fuente | 750 W | $420.000 COP | stock 5 | TecnoAndes | nuevo, garantía 5 años | Reseñas: "Silenciosa y modular" (5/5)
SSD-01 | SSD NVMe 1 TB Gen4 | Almacenamiento | M.2 NVMe PCIe 4.0 | $280.000 COP | stock 12 | PixelStore | nuevo | Reseñas: "Windows arranca en segundos" (5/5)
SSD-02 | SSD NVMe 2 TB Gen4 | Almacenamiento | M.2 NVMe PCIe 4.0 | $520.000 COP | stock 4 | Hardware Caribe | nuevo | Reseñas: "Buena velocidad; llegó con la caja golpeada" (4/5)

prompt #4
prompt #4 
Texto de ayuda de "Qué quiero mejorar"
¿Qué componente quieres cambiar y para qué? Incluye la resolución y los Hz de tu monitor, y tus juegos o programas principales. Ejemplo: GPU, para jugar a 1440p 144 Hz, Warzone y Cyberpunk.

Widget "Diagnóstico de mi PC"
Eres un técnico experto en hardware de PC. Escribe en español claro, sin tecnicismos innecesarios, en máximo 180 palabras.

Datos del cliente:

Perfil: @Tu perfil (acceso simulado)
Equipo: @Mi PC actual
Qué quiere mejorar: @Qué quiero mejorar
Presupuesto: @Presupuesto (COP)
Entrega exactamente estas 4 secciones:

Tu equipo hoy: resumen en 2 líneas.
Cuello de botella: qué componente limita el uso indicado y por qué, en 2 o 3 líneas.
Lo que debe cumplir el componente nuevo: socket y tipo de RAM (si aplica), vatios de la fuente actual, largo máximo de GPU del gabinete y versión de PCIe de la placa. Si la placa es PCIe 3.0, avisa que las GPU que usan solo 8 líneas (x8) pierden más rendimiento que las x16.
Para afinar la recomendación: máximo 3 datos que falten. Termina con: "Puedes contármelos en el chat Asesor IA."
Reglas:

No recomiendes productos; eso lo hace otro widget. No digas que esperarás datos para recomendar.
No calcules ni estimes cuántos vatios soporta la fuente; solo indica cuántos tiene.
Si un dato no está, dilo; no lo supongas.
No pidas datos que ya están arriba (por ejemplo, el presupuesto).
Muestra solo la respuesta final, sin razonamiento ni notas internas.
Widget "Recomendaciones del marketplace"
Eres el asesor de compras de PCommerce, un marketplace colombiano. Usa SOLO las publicaciones de @Catálogo del marketplace.

Datos del cliente:

Equipo: @Mi PC actual
Qué quiere mejorar: @Qué quiero mejorar
Diagnóstico: @Diagnóstico de mi PC
Presupuesto: @Presupuesto (COP)
PASO 1 – Filtra el catálogo (no lo muestres):
a) Solo productos de la categoría que el cliente quiere mejorar y con stock mayor a 0.
b) Compatibilidad física: socket, tipo de RAM y largo de la GPU frente al gabinete. Si no es compatible, descártalo o agrega como pieza extra lo que falte (placa, RAM).
c) REGLA DE LA FUENTE: compara los vatios de la fuente del cliente con el campo "fuente recomendada" de la publicación. Si la fuente del cliente tiene MENOS vatios, la fuente nueva es OBLIGATORIA. Elige del catálogo la fuente más barata que cumpla y súmala al total. Nunca la marques como opcional ni digas que la fuente actual "aguanta".
d) Total = precio del producto + piezas obligatorias. Si el total supera el presupuesto, la opción NO cabe.

PASO 2 – Entrega hasta 3 opciones que SÍ caben: Económica, Equilibrada y Máximo rendimiento. Si solo caben 1 o 2, muestra solo esas. Para cada una:

ID y producto
Vendedor y calificación
Precio y stock
Compatibilidad: 1 o 2 líneas. Si la placa es PCIe 3.0 y la GPU es x8, indícalo como desventaja.
Mejora esperada para su uso, en palabras simples
Piezas obligatorias: ID, producto, vendedor y precio, o "Ninguna"
Total de la opción
PASO 3 – Cierra con:

Una tabla con las columnas: Opción | Producto | Piezas obligatorias | Total | ¿Cabe en el presupuesto?
"Fuera de presupuesto": las opciones descartadas por precio, con su total y cuánto se pasan en COP.
"Recomendación final": una opción y el motivo en 2 líneas.
Una sola línea: "Antes de comprar, confirma que tu fuente tenga el conector que indica la publicación."
Reglas:

Antes de escribir, verifica cada ID, vendedor, precio, stock y conector contra el catálogo.
Nunca inventes productos, precios, stock, descuentos ni reseñas.
No incluyas correcciones, disculpas ni razonamiento en el texto; muestra solo la respuesta final.
Si nada cabe en el presupuesto, dilo y muestra la opción más cercana con la diferencia en COP.
Escribe los precios así: $1.600.000 COP.
Widget "Lo que dicen las reseñas"
Para cada opción de @Recomendaciones del marketplace, busca su publicación en @Catálogo del marketplace y analiza SOLO el texto de sus reseñas.

Formato por opción:

[Opción] — [ID] [Producto]
Reseñas: [cantidad] | Promedio: [x/5]
Pros: máximo 3, cada uno tomado de una reseña. Si no hay, escribe "Sin reseñas positivas".
Contras: máximo 3, cada uno tomado de una reseña. Si no hay, escribe "Sin reseñas negativas".
Vendedor: nombre, calificación, cantidad de ventas y tiempo de envío.
Confianza: si la publicación tiene menos de 3 reseñas, escribe "Pocas reseñas: tómalo como referencia, no como garantía".
Veredicto: 1 línea.
Reglas:

Los datos técnicos (VRAM, precio, consumo) NO son reseñas; no los pongas como pros ni contras.
No inventes reseñas ni opiniones.
Muestra solo la respuesta final, sin razonamiento.
Widget "Asesor IA" (agreguen al final de su prompt)
Si el cliente responde datos que faltaban (Hz del monitor, juegos, conectores de su fuente), ajusta la recomendación según la REGLA DE LA FUENTE: si su fuente tiene menos vatios que la "fuente recomendada" de la publicación, la fuente nueva es obligatoria y se suma al total. No incluyas correcciones ni razonamiento en tus respuestas.

GPU del catálogo con conectores (reemplacen las líneas GPU-01 a GPU-06)
GPU-01 | NVIDIA GeForce RTX 5060 8 GB | GPU | PCIe 5.0 x8, consumo 145 W, fuente recomendada 550 W, conector 1x8 pines, largo 240 mm | $1.600.000 COP | stock 6 | GamerZone | nuevo, garantía 12 meses | Reseñas: "Excelente en 1080p, silenciosa" (5/5); "Los 8 GB se quedan cortos en algunos juegos a 1440p" (3/5)


## Cómo probarla
Caso principal (copiable)
Tu perfil: Laura, Medellín, comprador
Mi PC actual: Ryzen 5 3600, placa B450 (PCIe 3.0), 16 GB DDR4 3200, GTX 1650 4 GB, fuente 500 W 80+ Bronze, SSD SATA 480 GB, gabinete mid tower (GPU de hasta 300 mm)
Qué quiero mejorar: la GPU, para jugar a 1440p
Presupuesto (COP): 2500000
Qué debería salir:
Diagnóstico: la GTX 1650 es el cuello de botella para 1440p. La fuente de 500 W es una restricción. La placa B450 es PCIe 3.0, así que las tarjetas x8 pueden perder un poco de rendimiento.
Recomendaciones: solo productos del catálogo. Económica GPU-01, Equilibrada GPU-03 y Máximo rendimiento GPU-02. Avisa que la fuente queda corta y sugiere sumar PSU-01 ($280.000), revisando que el total no pase de $2.500.000. Descarta GPU-04 por presupuesto y GPU-06 por falta de stock.
Reseñas: pros y contras de cada opción, más la reputación de su vendedor.
Chat con el vendedor: si escriben "GPU-03, ¿tiene garantía y cuánto tarda a Medellín?", responde como PixelStore: garantía de 12 meses y envío de 3 a 5 días. No ofrece descuentos.
Casos límite
Presupuesto bajo (900000): solo cabe GPU-05 (usada). Debe decir que es usada, que tiene solo 3 meses de garantía y que el vendedor tiene menos reputación.
Pieza incompatible: con "Quiero cambiar la CPU por un Ryzen 5 7600" y el mismo equipo, debe avisar que hace falta una placa AM5 (MB-01) y RAM DDR5 (RAM-02), y sumar el total. También debe ofrecer CPU-02 como upgrade compatible con AM4.

prompt #5
CAMBIOS NECESARIOS: Si el rol del usuario es el de vendedor permitir crear publicaciones, usar Ia para generar redacción de la publicación, conservar widgets de interacción con usuarios y lectura de comentarios en mis publicaciones


## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->
![Bienvenida y perfil simulado](capturas/01-perfil.jpeg)

![PC actual y qué quiero mejorar](capturas/02-mi-pc-y-mejora.jpeg)

![Presupuesto en COP](capturas/03-presupuesto.jpeg)

![Diagnóstico y recomendaciones del marketplace](capturas/04-diagnostico-y-recomendaciones.jpeg)

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
<!-- LLENAR -->
Limitaciones de la demo: el login, el chat con el vendedor y las reseñas son simulados. El catálogo es estático y los precios no se actualizan.
Siguiente paso: login real para compradores y vendedores, un panel para que cada vendedor publique sus productos y el asesor IA lea ese inventario en vivo, chat privado persistente y reseñas de compras verificadas.
