# Pendientes — MP Catering

Lista viva de cambios acordados con Mariana (origen: "cambios sistema.docx", 29/10/2026).
Al terminar algo, pasarlo a **Hecho** con la fecha. Lo nuevo que surja se agrega acá.

## Esperando a Mariana

- [ ] **Secciones pre-seteadas del presupuesto**: nombre de cada una (ej. Recepción, Barra, Bebidas) y qué estaciones/ítems lleva.
- [ ] **Vajilla por plato**: qué vajilla lleva cada plato (para que la ficha la traiga cargada sola).

## Para hacer en el sistema (Felipe)

### Fichas Técnicas — Stock vajilla
- [ ] **Cargar el maestro**: usar «⤓ Traer nombres de las fichas» y completar color, tamaño, stock, área y tipo de cada ítem (Mariana / equipo).

### Chat interno
- [ ] **Avisos al celular con el sistema cerrado**: necesita pasar Firebase al plan Blaze (pago por uso; a este tamaño, casi gratis) para mandar notificaciones push, y que cada uno agregue el sistema a la pantalla de inicio. Decidir con Mariana.

### Presupuestos
- [ ] **Secciones pre-seteadas con buscador**: se eligen de una lista y se suman al presupuesto con su contenido. La Barra clásica pasa a ser una de ellas, y Bebidas también. *(Necesita la lista de Mariana.)*

### Fichas Técnicas — Check list y vajilla
- [ ] **Vajilla del desayuno formal**: pasar la lista (como se hizo con la del buffet) o guardarla desde un evento con "⋯ → Guardar esta vajilla como Desayuno formal".
- [ ] **Vajilla por plato precargada** en el armado de vajilla, según el criterio de Mariana. *(Necesita la lista de Mariana.)*

## Hecho
- 23/12/2026 · Daily M · Recorrido: orden por distancia = el más corto en km por calles desde la salida (todas las combinaciones hasta 15 entregas).
- 23/12/2026 · Daily M: Platos del día y Recorrido se actualizan solos en tiempo real; direcciones sin «aproximada» (exacta o «A completar»).
- 23/12/2026 · Daily M · Recorrido: entregas sin ubicar en el mapa resaltadas en rojo (sin tapar los datos) y contador arriba.
- 23/12/2026 — **Daily M › Recorrido**: barra de progreso mientras ubica las direcciones y arma la ruta.
- 23/12/2026 — **Daily M**: «🏪 Retira en el local» en el pedido (no entra en el recorrido; se marca solo desde el mensaje de la web); la lista de sugerencias de direcciones ya no se corre ni se traba.
- 23/12/2026 — **Daily M**: estados en «⚙ Filtrar ▾» y «Por cliente / Por día» en «👁 Vista ▾» (botones separados); se sacó «Es el mismo que…» de Platos del día.
- 23/12/2026 — **Daily M**: rediseño de la lista de pedidos (filtros en una fila con lista de estado, filas de una línea con «N productos ▾», Remito y Comprobante en «⋯», botones del día más sobrios) y más contraste en el encabezado.
- 23/12/2026 — **Daily M › Recorrido**: direcciones exactas con Georef (Gobierno nacional), pin resaltado al tocar una entrega, la lista con muchas entregas ya no se desarma.
- 23/12/2026 — **Daily M**: «Platos del día» junta el mismo plato escrito distinto (sin mezclar tamaños), muestra de qué pedidos sale cada uno y permite «Es el mismo que…»; no cuenta «Descuento». Recorrido más amplio y, al tocar una entrega, el mapa va a esa dirección.
- 23/12/2026 — **Daily M**: «🍽 Platos del día» en una ventana con scroll y el PDF para la cocina; en el recorrido «✎ Corregir dirección» con lista de opciones, «📄 Hoja de reparto» (horario, dirección y qué lleva cada entrega), botones ordenados y sin «Volver a la salida».
- 23/12/2026 — **Daily M**: cantidades del día en grilla compacta con «🖨 Imprimir para la cocina»; botón de recorrido más grande; el recorrido sale de MP Oficinas, se ordena por horario o por distancia, las direcciones que no encuentra se escriben con sugerencias tipo Google Maps, un solo botón de Google Maps y sin «Copiar recorrido».
- 23/12/2026 — **Daily M**: estados Rechazado, Finalizado (pagado y entregado) y Señado (con monto); bonificación en % por producto; vista por día con cantidades sumadas; recorrido de entregas en mapa (orden automático, reordenable, Google Maps). **Presupuestos**: el corrector marca solo ortografía.
- 16/12/2026 — **Fichas Técnicas › Check list**: «PDF Pestaña» salía vacío; ahora lleva la comida y la vajilla con casilleros para tildar.
- 16/12/2026 — **Fichas Técnicas › Check list automático**: la vajilla se completa sola, con cantidades, desde Vajilla salón + Comanda (suma el mismo ítem); lo escrito a mano queda. Desde los eventos del 16/12/2026, sin la lista fija y sumando las bebidas de la Barra.
- 25/11/2026 — **Presupuestos**: lista ordenada por fecha del evento (la más nueva arriba, al final sin fecha). **Clientes/Fichas**: «Dirección de ingreso de proveedores» en el maestro de clientes, la ficha la trae de ahí.
- 25/11/2026 — **Recetas**: «＋ Agregar insumo» en el buscador de ingredientes. **Presupuestos**: botón 🍸 BARRA para mostrar/ocultar la barra. **Fichas Técnicas**: botón 🧮 Presupuesto en la ficha (solo con acceso a Presupuestos).
- 25/11/2026 — **Recetas**: botón «📄 PDF» a la vista en cada receta y PDF rediseñado para imprimir. **Presupuesto PDF**: renglón en blanco entre cada ítem de las estaciones.
- 25/11/2026 — **Sincronización (volvía a pasar lo de módulos a medias)**: la copia local ya no se comparte entre pestañas (cada pestaña habla con la base por su cuenta); el cartel de "no sincroniza" ahora también salta si algún módulo no recibió los datos del servidor o si la base no confirma la señal de Actividad. Además se arregla sola sin cartel: reconecta, y si sigue mal se actualiza sola cuando no se está escribiendo (máx. una vez cada 10 min); el aviso, ahora suave, queda para último caso.
- 18/11/2026 — **Armado vajilla**: una sola columna de cantidad, que se completa sola con las Unidades de la Comanda. **Comanda**: fotos con observación por sección del menú (falta: que salgan en el PDF, si se quiere). **Ficha ↔ chat**: botón 💬 Chat en la ficha. **Stock vajilla**: tipo Ambientación. **Importar recetas de Excel**: se editan kg, merma e ingredientes en la revisión. **Pedidos**: ordenar por fecha. **Novedades**: suma Pedidos y Chat.
- 12/11/2026 — **Fichas Técnicas › Stock vajilla**: maestro de vajilla (descripción/material + color + tamaño = nombre, stock, área y tipo); Vajilla salón y Armado vajilla eligen solo de ahí y avisan si se pide más de lo que hay.
- 12/11/2026 — **Sistema más rápido al abrir** (copia local de los datos en cada compu); arreglado que los módulos aparecieran a medias; cartel que bloquea si no sincroniza y obliga a actualizar.
- 11/11/2026 — **Nuevo módulo Chat interno** (tipo WhatsApp, para celular): General + un chat por evento de Fichas, fotos y documentos, responder, @ nombrar, fijar, visto por, atajos a las solapas de la ficha, cambios de la ficha automáticos en el chat del evento, archivados. Sin audios (a pedido).
- 11/11/2026 — **Presupuestos › Incluye / No incluye**: opciones Traslados y Seguros; Metre → Maître.
- 11/11/2026 — **Pedidos al sistema**: un solo cuadro libre para el pedido (en vez de "qué pasa hoy" + "qué querés que pase").
- 11/11/2026 — **Fichas Técnicas › Vajilla salón**: sección BARRA (también en los eventos ya hechos).
- 11/11/2026 — **Presupuestos › PDF**: los renglones que siguen de un ítem con viñeta quedan alineados con el texto (sangría colgante).
- 11/11/2026 — **Presupuestos › PDF**: una estación que no entra en la hoja se achica (letra y espacios) para salir entera en vez de cortarse; aviso de caracteres por estación en el formulario.
- 05/11/2026 — **Vajilla salón › Desayuno buffet**: la vajilla quedó fija en el sistema (lista de Mariana); ya no hace falta guardarla desde Stellantis.
- 05/11/2026 — **Fichas Técnicas › Vajilla salón**: foto de referencia del desayuno buffet y del formal (aparece al elegirlo; clic para verla grande; también en "⋯").
- 05/11/2026 — **Checklist de comida automático**: descartado (a pedido).
- 04/11/2026 — **Nuevo módulo Pedidos al sistema**: botón "💡 Pedir un cambio" en todas las pantallas; anota solo dónde estaba cada uno y saca foto de la pantalla; formulario guiado (qué es, qué pasa hoy, qué quiere, urgencia); estados que maneja Felipe, preguntas y respuestas, historial con fecha de pedido y de resolución.
- 04/11/2026 — **Fichas Técnicas › PDF** (marcas de Mariana sobre la hoja impresa): hoja vertical en todos los PDF de la ficha; encabezado con el nombre del evento grande, fecha e invitados destacados, sin repetirlos abajo; datos de a varios por renglón; Horario en una línea; la Comanda vuelve a mostrar Tipo de evento + formato (Total personal sigue afuera); columna Hora del Timing angosta.
- 04/11/2026 — **Presupuestos › Confirmado**: la ficha que se crea trae el cliente vinculado (si no está en el maestro, se crea) y la Comanda trae el menú separado por estación con su título. Solo para los que se confirmen de ahora en más.
- 04/11/2026 — **Fichas Técnicas**: abre en el Calendario y los nombres de los eventos se ven más grandes.
- 04/11/2026 — **Producción › Eventos a producir**: en "Todo junto" cada insumo con ✓ Tengo / ✕ Falta; lo que falta arma la lista de compras (se puede copiar).
- 04/11/2026 — **Fichas Técnicas**: pestaña Calendario con todos los eventos; Vajilla salón con el diseño de Armado vajilla, dividida en Cristalería / Cubertería / Vajilla y botones de desayuno buffet / formal; se sacó la solapa "Vajilla y equipamiento cocina".
- 04/11/2026 — **Presupuestos**: Incluye / No incluye al revés (tildado = sale) con la lista nueva, también en los presupuestos ya hechos; "+ IVA" en todos los precios del PDF; campo "Camareros sugeridos"; estación Bebidas en los presupuestos nuevos (con casilla de jugos licuados).
- 02/11/2026 — **Presupuestos › PDF**: la Barra clásica sale siempre sola en su hoja del menú (presupuestos viejos y nuevos).
- 29/10/2026 — **Producción › Importar recetas desde Excel**: ahora toma procedimiento, nota del chef, porciones (rendimiento) y merma; planilla modelo `Plantilla recetas MP.xlsx` para que Mariana cargue en Google Sheets.
- 29/10/2026 — **Fichas Técnicas › Comanda**: sin dirección, sin "Total personal", sin "Tipo de evento", invitados solo el total, fecha al lado del nombre del evento.
