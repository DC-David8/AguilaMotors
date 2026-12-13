# Caja Aguila Motors · Taller mecánico

Herramienta web para el rol del servidor: los mecánicos del taller **Aguila Motors** cobran los trabajos desde la Caja, el encargado calcula lo que hay que pagar a cada empleado según su rango a partir de los logs de Discord.

**Web:** https://dc-david8.github.io/AguilaMotors/

La versión que estás usando aparece al final de la página. Si no ves los últimos cambios, pulsa **Ctrl+F5** o ábrela en una ventana de incógnito.

## Qué hace

1. **Módulo de Caja** · Catálogo de 131 productos y servicios por pestañas. Se pulsa un producto para sumarlo al ticket (clic derecho para restar), se ajustan las cantidades y se copia el **total** o el **concepto** para pasarlo por el datáfono (máximo 40 caracteres, ver *Concepto para el datáfono*).
2. **Módulo de Pagos** · Se pega el texto de Discord con las facturas (datáfono TPV y el sistema de facturas antiguo) y las ventas de kits. Muestra cuatro tarjetas de resumen (Facturado, Total a pagar, Kits vendidos y Empleado de la semana) y un **ranking** con una fila por empleado: rango en color, barra de lo que facturó, lo que hay que pagarle y avisos (*Sin IBAN*, *No cobra*, *kits a sí mismo*). **Copiar para Discord** copia la lista de pagas sin abrir más ventanas. Las tablas de facturas y kits por separado siguen en *Ver detalle*. Se puede exportar a CSV.

3. **Módulo de Sorteo** · Se pegan las facturas del datáfono del sorteo, se cuentan los boletos de cada comprador y se sortean los premios en directo con una «tragaperras» de nombres. Ver *Sorteo*.

## Catálogo de la Caja

| Pestaña | Contenido |
|---|---|
| Motos, Gama Baja, Gama Media, Gama Alta, Gama VIP, Camiones, Aéreos | 14 piezas de tuning por gama: pintura, neones, luces, ruedas, humo, carrocería, claxon, tintado, turbo, motor, transmisión, blindaje, suspensión y frenos |
| Full Tuning | El Full Tuning de cada gama, de $10.000 a $50.000 |

Los **Camiones** tienen los mismos precios que la Gama Alta, porque su precio de compra es parecido.
| Servicios (Taller) / Servicios (Grúa) | Reparaciones, limpiezas y repostajes, dentro y fuera del taller. Los kits de reparación no están: se venden desde el menú de kits del juego y se cuentan en Pagos → Venta de Kits |
| Tienda | La tienda junto al taller: Kit de Desvuelco ($1.500), Rueda ($500), Mando de Neones RGB ($2.000) y Bayetas ($400). Se compran a precio de taller y se revenden aquí |
| Camaleónica | Pintura camaleónica y cambios de color |
| Nitro | Instalación y botella. Venta restringida: la Caja muestra un aviso |
| Neones RGB | Instalación (el mando está en Tienda) |
| Compraventa | Cambio de papeles por gama |

Desde **Gestión de Productos** (con contraseña) se pueden agregar productos nuevos con su icono, cambiar precios e imágenes y ocultar o restaurar los fijos.

## Concepto para el datáfono

El datáfono solo acepta **40 caracteres** de concepto. Debajo del total del ticket se ve cuántos ocupa, y **Copiar concepto** elige solo:

1. **Completo**, si cabe: `x1 Turbo (Gama Alta)`.
2. **Abreviado**, si el completo no cabe. La gama o el lugar se escribe una vez al final: `Neon+Turbo+FT GA`, `4xRued+Turbo GB, Rep T`.
3. **En varios cobros**, si ni abreviado cabe: se abre una ventana con cada cobro (total y concepto) para pasarlos por el datáfono uno tras otro.

| Abreviatura | Significa |
|---|---|
| MT, GB, GM, GA, VIP, CAM, AE | Motos, Gama Baja, Media, Alta, VIP, Camiones, Aéreos |
| T / G | Taller / Grúa |
| Pint, Neon, Luces, Rued, Humo, Carr, Clax, Tint | Pintura, Neones, Cambio de Luces, Ruedas, Humo de Ruedas, Carrocería, Claxon, Tintado de Lunas |
| Turbo, Motor, Trans, Blind, Susp, Fren, FT | Turbo, Motor, Transmisión, Blindaje, Suspensión, Frenos, Full Tuning |
| Rep, Limp, Gas, Grua | Reparación, Limpieza, Repostaje, Servicio de Grúa |
| Desvuelco, Rueda, Mando RGB, Bayeta | Productos de la Tienda |
| Camaleon, Color cam | Pintura Camaleónica, Cambio de Color Camaleónico |
| Nitro, Bot nitro, Neon RGB, Compra | Instalación de Nitro, Botella de Nitro, Instalación de Neones RGB, Compraventa |
| `2x` delante | Cantidad (si es más de 1) |

Los productos agregados desde Gestión de Productos usan su nombre completo. Las abreviaturas se cambian en `js/productos.js` → `PIECE_SHORT`, `GAMA_SHORT` y `SERVICE_SHORT`.

## Comisiones por rango

| Rango (como se ve) | Nombre interno | Comisión |
|---|---|---|
| Aprendiz | Chalán | 40 % |
| Mecánico | Mecánico | 45 % |
| Especialista | Experimentado | 50 % |
| Jefe de Taller | Subjefe | 50 % |
| Mano Derecha | Mano Derecha | 50 % |
| Gerente | Jefe | 50 % |
| Jefe Aguila | Jefe Aguila | 100 % |

Los nombres que se ven salen de `DEFAULT_RANK_NAMES` en `js/productos.js` (y el Jefe Aguila puede cambiarlos en Gestión → Nombres de los rangos). Por dentro, en la base de datos y en las reglas de permisos, cada rango conserva su **nombre interno**.

Se aplican igual a las facturas y a las ventas de kits. El rango de cada empleado se cambia en **Gestión de empleados**. Para que se reconozca a un empleado, su nombre y apellido tienen que ser iguales a los que salen en Discord como *Cobrador* o *Vendedor*.

Los porcentajes se cambian en `js/productos.js` → `RANKS`.

### Etiquetar a cada empleado en Discord

En **Gestión de empleados** cada empleado tiene una casilla **Discord** para su ID de usuario (modo desarrollador de Discord → clic derecho sobre la persona → *Copiar ID de usuario*; también vale pegarlo como `<@ID>`). Al copiar los totales, a quien lo tenga se le etiqueta:

```
* Damián Alberto (Jefe) <@ID>: 5000 <@&ID-del-rol>
```

Los IDs se guardan en el navegador de cada PC, como el resto de datos.

### IBAN para la nómina

Cada empleado tiene también una casilla **IBAN** con la cuenta de su personaje en el banco del servidor (una letra y 6 números, como `J739745`; sale en el banco, en *Informaciones*). Al copiar los totales aparece junto a lo que hay que pagarle; si falta, sale **IBAN pendiente** en negrita:

```
* Esteban Dido (Jefe) <@ID>: 2000 · IBAN J739745
* Gxbo Dead (Mecánico) <@ID>: 4500 · **IBAN pendiente** <@&ID-del-rol>
```

Los IBAN se publican en `datos.js` junto con el rango y el Discord.

### Empleados que no cobran

En **Gestión de empleados**, la casilla **No cobra** marca a quien no recibe nómina. Sigue apareciendo con lo que factura, pero:

- En Pagos y en Totales empleados, su pago sale como **No cobra** y no suma al **Total a Pagar**.
- Al copiar sale `* Nombre (Rango) <@ID>: No cobra`, sin IBAN ni aviso de *IBAN pendiente*.
- Puede seguir siendo el empleado de la semana si es quien más factura.

Se marca y desmarca cuando haga falta (por ejemplo, si alguien deja de cobrar más adelante) y se publica en `datos.js`.

### Kits vendidos a sí mismo

En el log de **Venta de kits**, cuando *Vendedor* y *Comprador* son la misma persona, el kit se cuenta como vendido **a sí mismo**. Se siguen pagando como cualquier kit, pero se señalan:

- **Venta de Kits** (resumen): «A sí mismos: 20 de 35 (57%)».
- **Kits por empleado**: columna **A sí mismo** con cuántos y qué porcentaje de sus kits.
- **Totales empleados**: debajo del nombre, «Kits a sí mismo: 9 de 12».

Sale en naranja cuando es la mitad o más. No aparece en el texto que se copia a Discord.

### Empleado de la semana

En **Totales empleados**, quien más cobra lleva la etiqueta del rol de Discord *Empleado de la semana* (`<@&ID>`) al copiar, tanto en **Copiar seleccionado** como en **Copiar todo**. Al pegarlo en Discord se ve el rol con su color. Si hay empate, la llevan todos los empatados. El texto solo menciona el rol: asignarlo se sigue haciendo en Discord.

El rol se cambia en `js/empleados-datos.js` → `EMPLOYEE_OF_WEEK_ROLE_ID` (ID del rol: con el modo desarrollador de Discord, clic derecho sobre el rol → *Copiar ID del rol*).

## Sorteo

Pestaña **🎟️ Módulo de Sorteo** (pide la contraseña de acceso, la misma de Pagos). Tiene dos pasos:

**1 · Participantes.** Se pegan las facturas del datáfono y cada una se revisa con tres reglas:

1. Tiene **nombre del comprador** (*Cliente*).
2. El **concepto** lleva la palabra **«sorteo»** (da igual mayúsculas o tildes).
3. **No es venta a sí mismo** (el Cliente no es el Cobrador).

Las que no cumplen salen en *Facturas descartadas* con el motivo. Ajustes:

- **Boletos:** según el monto (1 boleto cada X $, por defecto $1.000) o 1 por factura.
- **Fechas** desde / hasta (opcional).
- **Los empleados del taller no participan** (opcional).

**Copiar lista sellada para Discord** publica la lista de boletos con su **huella** (SHA-256) antes de sortear, para que todos puedan comprobar después que no se cambió.

**2 · Sorteo en vivo.** Se añaden los premios en orden (con icono) y se sortean uno a uno: cada boleto es una opción, con azar seguro del navegador. Con *Un premio por persona* quien gana sale del bombo. El anuncio para Discord se va escribiendo solo; se puede copiar entero, copiar solo el último ganador o exportar a CSV. Los resultados quedan guardados en el navegador aunque se recargue la página; **Nuevo sorteo** los borra.

## Ideas guardadas

### Módulo de Almacén (retirado en la versión 21)

Leía el log de inventario de Discord (METER / SACAR) y mostraba las existencias de Bayetas, Mandos de Neón, Kits de Desvuelco y Ruedas con aviso de mínimo, quién mete y quién saca cada artículo (con su Discord) y el historial. Se retiró porque el texto copiado de Discord no trae bien el enlace con el Discord de cada persona, y sin eso no servía.

Está guardado completo, tal como funcionaba en la versión 20, en la rama **`idea-almacen`** del repositorio. Si algún día mejoran el log (o se lee con un bot de Discord), se puede recuperar desde ahí.

## Acceso con contraseña

**Módulo de Pagos**, **Gestión de Productos** y **Gestión de empleados** piden la misma contraseña de acceso. En el código **no está escrita**: solo se guarda su huella SHA-256 (`ACCESS_PASSWORD_SHA256`), igual que la del encargado. Quien abra el código ve una cadena de letras y números de la que no se puede sacar la contraseña.

**Cambiarla:** calcula la huella de la nueva (en una terminal: `echo -n "NuevaContraseña" | sha256sum`) y sustitúyela en `ACCESS_PASSWORD_SHA256`.

> Es una web estática: la contraseña evita miradas casuales, pero no es seguridad real.

## Datos compartidos (empleados y productos)

El encargado publica los empleados (con rango, Discord e IBAN) y los productos para que todos vean lo mismo. Los jefes de taller solo los ven: no pueden cambiarlos.

**Cómo funciona**

- Si en el repositorio hay un archivo `datos.js`, la página lo carga sola al abrirse (siempre la última versión). Gestión de empleados queda en solo lectura y Gestión de Productos no se abre.
- Si no hay `datos.js`, cada PC usa sus propios datos como antes.
- El programa de escritorio carga `datos.js` de la web publicada; si no hay internet, usa el de su carpeta.

**Publicar cambios (encargado)**

1. En **Módulo de Pagos → Datos compartidos**, pulsa **Soy el encargado** y escribe la contraseña del encargado. Esa PC queda en modo encargado.
2. Edita empleados, rangos, Discord y productos como siempre (son los datos de tu PC).
3. Pulsa **Exportar datos (datos.js)**.
4. Sube el archivo al repositorio con **Add file → Upload files**, con el nombre exacto `datos.js` (reemplaza al anterior). En uno o dos minutos todos lo ven.

En una PC nueva, después de entrar en modo encargado, **Cargar los publicados en esta PC** copia lo publicado para seguir editando desde ahí.

**Contraseña del encargado:** en el código solo está su huella SHA-256 (`js/datos-compartidos.js` → `EDITOR_PASSWORD_SHA256`). Para cambiarla, calcula la huella de la nueva (`echo -n "NuevaContraseña" | sha256sum`) y sustitúyela.

> El repositorio es público: los nombres de los empleados, sus IDs de Discord y sus IBAN de `datos.js` los puede ver cualquiera que lo busque.

## Dónde se guardan los datos

Los empleados y los productos agregados o editados se guardan **en el navegador de cada PC**, no en este repositorio. Por eso:

- Subir archivos nuevos a GitHub **no borra** los datos.
- En incógnito la página sale vacía (y se borra al cerrar).
- Cada PC y cada navegador tiene sus propios datos (los empleados y productos compartidos se publican con `datos.js`).

## Vista para móvil

En pantallas pequeñas (móvil o app de la pantalla de Inicio) la página cambia sola; en PC se ve igual que siempre:

- Cabecera compacta con un botón **☰** que abre un menú lateral con las secciones (Caja y Pagos) y las categorías de productos.
- El botón **Categoría ▾** encima de la lista abre ese mismo menú en las categorías.
- Los productos se ven en **lista**: icono pequeño, nombre y precio en una fila, y un contador (×2) en los que ya están en el ticket.
- Una barra abajo muestra cuántos productos y el total del ticket; al tocarla baja hasta el ticket.
- En el ticket del móvil no sale la columna Precio (el subtotal ya lo incluye) ni el logo grande.

## Como app en el iPhone

En Safari, abre la web → botón **Compartir** → **Añadir a pantalla de inicio**. Queda con el icono de Aguila Motors y, al abrirla, muestra el logo mientras carga y se abre a pantalla completa, sin la barra de Safari. En Android (Chrome) es **Menú → Añadir a pantalla de inicio**.

> La app de la pantalla de Inicio guarda sus datos aparte de Safari: los empleados que tengas en Safari no aparecen en ella, y al borrarla del Inicio se borran los suyos.

## Programa de escritorio

La misma página funciona dentro del programa de escritorio (pywebview, `.exe`), en la carpeta `Empleados_Badulaque/Pagina_badu`. Para actualizarlo, copia `index.html`, `styles.css` y la carpeta `js/` encima de los anteriores **sin borrar la carpeta**. En el programa, los empleados los guarda el propio `.exe`.

## Estructura

```
├── index.html               Página: pestañas de Caja y Pagos, y ventanas
├── js/                      Código, en módulos que se cargan en orden (main.js el último):
│   ├── base.js              Utilidades, ventana de copiar y pestañas
│   ├── productos.js         Gamas, tuning, servicios, rangos, precios y mensajes de Discord
│   ├── empleados-datos.js   Discord, IBAN y «no cobra» guardados en el PC
│   ├── datos-compartidos.js datos.js publicado y contraseña del encargado
│   ├── caja.js              Caja, ticket y Gestión de Productos
│   ├── facturas.js          Lectura de facturas del datáfono y kits
│   ├── pagos.js             Pagos, ranking, cierre de semana y ascensos
│   ├── empleados.js         Gestión de empleados
│   ├── sorteo.js            Sorteo
│   ├── movil.js             Vista móvil
│   ├── nube.js              Supabase y empleados en línea
│   ├── inactividad.js       Aviso de inactividad
│   ├── sesion.js            Sesión y permisos
│   ├── compraventa.js       Compraventa y almacén
│   ├── discord-log.js       Facturas desde el canal (discord_log)
│   ├── kits.js              Copiador de kits
│   ├── catalogo.js          Catálogo de vehículos
│   ├── informes.js          Informes de inspección
│   ├── panel.js             Panel del Jefe
│   └── main.js              Arranque
├── styles.css               Tema negro y naranja
├── aguila_motors_logo.png   Logo del taller
├── favicon.ico              Icono de la pestaña
├── datos.js                 Empleados y productos publicados por el encargado (se genera desde la página)
├── manifest.webmanifest     Nombre e iconos de la app en la pantalla de Inicio
└── icons/                   Icono del iPhone/Android y pantallas de arranque del iPhone
```

No necesita servidor ni dependencias: es HTML, CSS y JavaScript puros.

## Personalizar

- **Precios del tuning**: `js/productos.js` → `TUNING_PRICES` (una fila por gama, en el orden de `TUNING_PIECES`).
- **Servicios, camaleónica, nitro, neones y compraventa**: `js/productos.js` → `SERVICE_PRODUCTS`.
- **Pestañas de la Caja**: `js/productos.js` → `PRODUCT_CATEGORIES`.
- **Precio por kit** en Pagos: se cambia en la propia página (por defecto $800).
- **Logo**: reemplaza `aguila_motors_logo.png` manteniendo el nombre. Los iconos y pantallas de arranque de `icons/` se generan a partir de él, así que si cambia el logo hay que generarlos de nuevo.

Al publicar un cambio, sube el número de versión en `index.html`: el pie de página (formato «Versión N - Aguila Motors») y el `?v=` de `styles.css`, de cada `js/*.js` y el icono. Así los navegadores cargan la versión nueva sin Ctrl+F5.

## Bitácora de cambios

### Versión 174 · 12 de diciembre de 2026

- Panel del Jefe: «X a sí mismo» también en semanas ya cerradas sin ese dato, si esa semana está cargada en Pagos. El Panel se recalcula solo cuando Pagos carga o cambia los kits.

### Versión 173 · 12 de diciembre de 2026

- Panel del Jefe · Ranking de la semana: junto a los kits de cada uno sale **«X a sí mismo»** (en rojo si es la mitad o más). Para la semana en curso hace falta tener los kits pegados en Pagos; las semanas cerradas a partir de ahora guardan el dato.

### Versión 172 · 12 de diciembre de 2026

- Pagos: vuelve a verse **quién se vendió kits a sí mismo**. En «Resumen de la semana», bajo Kits vendidos, sale la lista por persona («Sico García · 3 de 5»), en rojo si son la mitad o más. En el ranking, la etiqueta «🧰 X/Y kits a sí mismo» sale siempre que haya alguno (antes solo desde el 50 %).

### Versión 171 · 12 de diciembre de 2026

- Pagos · paso 5: queda en **HECHO** también cuando el mensaje de pagas se publica con el bot (antes solo al copiarlo).
- Pagos · paso 6: si no hay ascensos ni descensos marcados, el botón pasa a **«Sin cambios esta semana · Marcar como hecho»**; da el paso por hecho sin tocar rangos y deja ir al último paso.

### Versión 170 · 7 de diciembre de 2026

- **Precios de las piezas de tuning ajustados al Full Tuning** (el Full Tuning es el precio base de la ciudad y no cambia). Ahora el Full Tuning sale ~10 % más barato que las 14 piezas sueltas, con tres precios redondos por gama:
  - Motos 800 / 650 / 900 (igual) · Gama Baja 750 / 600 / 850 · Gama Media 1.500 / 1.000 / 2.000
  - Gama Alta y Camiones 3.000 / 2.500 / 3.500 · Gama VIP y Aéreos 3.500 / 3.000 / 4.500
  - (estética / carrocería / rendimiento)
- Una sola vez, al entrar el Jefe Aguila, se quitan los precios de piezas cambiados a mano en la nube (el Full Tuning no se toca) para que manden los nuevos, y el anuncio de precios de Discord se actualiza solo.

### Versión 169 · 7 de diciembre de 2026

- Nuevo producto **Desmontaje de Nitro · $ 10.000** en la pestaña Nitro de la Caja (solo en el taller). También sale en la imagen y en el texto del anuncio de precios.

### Versión 168 · 7 de diciembre de 2026

- **Full Tuning con servicio completo incluido** (reparación, limpieza y repostaje, sin coste extra): aviso en la pestaña Full Tuning de la Caja y en cada producto, nota en la imagen de precios y línea en el texto del anuncio de Discord.

### Versión 167 · 6 de diciembre de 2026

- Informes · Registro: botón **⬇ PNG** al lado de ⬇ PDF en cada informe, para bajarlo directo como imagen (para Discord).

### Versión 166 · 6 de diciembre de 2026

- Informes: botón **💳 Cobrar en la Caja**. Abre la Caja en la pestaña Informes (Policía o Particular según quién lo pide) y mete en el ticket el informe que toca (nitro, incautado, peritaje, certificado, grúa o presupuesto). Si ya estaba en el ticket no lo duplica. Los recargos se añaden a mano.

### Versión 165 · 6 de diciembre de 2026

- Informes · Inspección de nitro: la conclusión automática ahora incluye los puntos de **Inyección / botón** del esquema («…con un punto de inyección o pulsador de activación en habitáculo»). Antes solo contaba las botellas.

### Versión 164 · 21 de noviembre de 2026

- Imagen de precios con **iconos propios al estilo de la Caja** (línea, con el color de cada categoría) que siguen a los emojis del texto de Discord: gamas (moto, todoterreno, coche, deportivo, diamante, camión, helicóptero), Estética/Carrocería/Rendimiento, reparación, limpieza, repostaje, packs, pack completo, kit de desvuelco, rueda, mando, camaleónica (lagarto), neones, nitro (llave y botella), grúa, rescate (salvavidas), tienda (carrito) y mediación de venta (apretón de manos).
- Emoji del águila del anuncio cambiado al de tu servidor (`1573757688024797350`).
- Si la función del bot no está actualizada, el anuncio avisa en lugar de decir «Publicado».

### Versión 163 · 21 de noviembre de 2026

- **Anuncio de precios automático en Discord.** En la Caja, el Jefe Aguila tiene el botón **📣 Anuncio**: enseña la imagen y el texto con los precios vigentes, deja descargar la imagen y lo publica en el canal de precios (1263156547349905440). Primero va el texto y al final la imagen.
- Cuando el Jefe Aguila cambia un precio, agrega o quita un producto en la Caja, el bot **edita los mismos mensajes solo** (a los 6 s, juntando los cambios seguidos). Si nada del anuncio cambió, no hace nada. La primera publicación se hace con el botón.
- Imagen nueva estilo «muro sucio»: título con Rubik Dirt, eslogan con Permanent Marker, secciones con Anton y precios con Chakra Petch (fuentes libres, en `fonts/`). Tabla de tuning por bloques (Estética, Carrocería, Rendimiento), iconos propios, 🦎 en Camaleónica y 🤝 en **Mediación de venta** (antes «Compraventa (papeles)»).
- El texto incluye ahora **Servicios en el taller** y **Fuera del taller (grúa)**. Donde una gama tiene precios distintos según la pieza, sale el rango (`$1.500–1.550`).
- Función del bot (paso 18): nueva acción `precios`; solo el Jefe Aguila. Hay que volver a desplegar `log-empleados` y darle al bot en el canal de precios los permisos **Ver canal, Enviar mensajes, Adjuntar archivos** (Gestionar mensajes no hace falta).

### Versión 162 · 19 de noviembre de 2026

- Compraventa: si un coche sale a $ 0 y vuelve al taller a $ 0 antes de venderse, es un **ida y vuelta** y no cuenta. El coche sigue en el mismo ciclo con su coste de compra (antes salía una pérdida falsa y un segundo ciclo). En el historial esos dos movimientos salen como «↔ Salida y vuelta a $ 0» y en la ficha, en gris.

### Versión 161 · 19 de noviembre de 2026

- **Compraventa · movimientos repetidos**: al procesar el log, un movimiento con el mismo coche, personas y precio que otro ya guardado a 2 minutos o menos se toma como el mismo (en Discord, los mensajes seguidos pueden copiarse con la hora de la cabecera del grupo, un minuto antes). Para los que ya estaban repetidos, aviso arriba del Compraventa con la lista y botón «🧹 Quitar los repetidos» (se queda el de la hora más reciente).

### Versión 160 · 19 de noviembre de 2026

- **Compraventa · traspasos**: solo es traspaso cuando el coche entra **y** sale a $ 0. Si entra a $ 0 (por ejemplo, un coche propio pasado a la empresa) y se vende con dinero, es una venta normal con coste $ 0 (más los gastos que se apunten): cuenta en el resumen, en las ganancias y en las comisiones. Ya no se excluyen esos coches del almacén ni de los avisos de parados.

### Versión 159 · 19 de noviembre de 2026

- **Compraventa → Ciclos · 🧾 Comisiones históricas** (solo el Jefe Aguila): calcula, con las mismas reglas (10 % venta · 5 % compra · sobre la ganancia después de gastos), las comisiones de todas las ventas anteriores al 15/11/2026 —desde esa semana las suma Pagos sola—, el total por empleado y el mensaje para el canal de pagas (partido en varios si no cabe), para pagarlas aparte una sola vez. Avisa de quien no es empleado o no cobra.

### Versión 158 · 19 de noviembre de 2026

- **Comisión del compraventa** (SQL 23): 10 % de la ganancia para el mediador de la venta y 5 % para el de la compra (ganancia = venta − compra − gastos). Sin comisión en ventas con pérdida ni en traspasos a $ 0 (ya llevan su factura de mediación). Se paga con la semana en que se vendió el coche.
- La calcula la página del Jefe Aguila al ver o procesar el log del compraventa y la guarda en `cv_comisiones` (solo nombres e importes); las semanas ya cerradas en Pagos no se tocan. Así la Jefatura que cierre la semana la ve sin acceder al historial.
- **Pagos**: la comisión se suma a la paga de cada uno (🔧 taller · 🚗 comisión · 🏆 bono) y al total a retirar; el **Empleado de la Semana** se elige por la paga líquida de taller + comisión. En el paso 5, cuadro «🚗 Comisiones del compraventa» con aviso de procesar el log antes de cerrar (y cuándo se procesó por última vez), la tabla por coche y aviso si un mediador no es empleado (no cobra).
- **Mensaje de pagas**: «↳ incluye 🚗 $ X de comisión de compraventa» bajo cada nómina y sección «🚗 Comisiones del compraventa» con el total.

### Versión 157 · 19 de noviembre de 2026

- **Compraventa · seguimiento de cada coche** (`js/cv-ciclos.js`, SQL 22), solo el Jefe Aguila:
  - **Resumen** (semana · mes · todo): beneficio de las reventas, margen medio, días de media hasta venderse, dinero parado en el almacén, mejor reventa y mediador con más beneficio.
  - **Avisos**: coches parados más de 14 días y ventas con pérdida (tocándolos se filtra la lista).
  - Pestaña **🔄 Ciclos**: un coche por fila, de la compra a la venta (fechas, a quién, mediadores, días, compra, gastos, venta, resultado y estado), con filtros: en almacén, con ganancia, con pérdida, traspasos y parados. En los que siguen en el almacén, «vender desde» (el mínimo del catálogo o lo que costó + 10 %).
  - **Historial**: nueva columna «Resultado» (en las ventas, la ganancia y los días en almacén; en las compras, si ya se vendió o cuántos días lleva) y **ranking de mediadores** del periodo.
  - **Ficha de la matrícula** (tocando el vehículo): todo lo que ha pasado con ese coche, sus cifras y los **gastos** antes de venderlo (reparación, tuning…), que se restan de la ganancia.
  - Las compras o ventas a **$ 0 son traspasos**: se marcan solos y no cuentan en las ganancias ni en el almacén.

### Versión 156 · 19 de noviembre de 2026

- **Caja · productos sin ventana aparte**: «Gestión de Productos» pasa a dos botones junto a «Productos y Servicios», que solo ve el Jefe Aguila: **Agregar** (abre el formulario con la categoría que estás viendo ya elegida) y **Editar / Quitar**, que pone la propia cuadrícula en modo edición: el precio se cambia en la tarjeta (Enter o salir del campo guarda), ✏️ para nombre, categoría e imagen, 🗑 para quitar (o ocultar los de la lista, que salen en gris con «↩ Restaurar»), y una tarjeta «＋ Agregar aquí». En modo edición tocar un producto no lo añade al ticket. «✔ Terminar edición» vuelve a la Caja normal.

### Versión 155 · 18 de noviembre de 2026

- **Empleados · fila más completa**: el hueco del centro muestra cómo va cada uno esta semana (cifra en color, frase corta —«faltan $ X al mínimo», «mín. ✔ · N % de la meta», «⬆️ meta alcanzada»— y barra hacia la meta con una marca en el mínimo). Quien no cobra sale en gris. A la derecha, los iconos de sus licencias (🚗 🏍️ 🚚 ✈️) y su licencia de nitro (👑/⚡ nº). En el móvil la barra va en su propia línea.

### Versión 154 · 18 de noviembre de 2026

- **Roles automáticos · varios personajes**: si una cuenta de Discord tiene más de un personaje activo en el taller, o uno de ellos es el Jefe Aguila, el bot no le toca ningún rol (ni de rango, ni Mecánicos, ni strikes, ni Empleado de la Semana); tampoco quita roles al despedir a un personaje si la persona sigue con otro. La página dice a quién se ha saltado.
- La lista de «🔐 Roles» enseña el rango que tiene cada uno en la página junto a los roles que se ponen y quitan. Hay que volver a desplegar `log-empleados`.

### Versión 153 · 18 de noviembre de 2026

- Corregido el ID del rol de **Mano Derecha** (`1263156546532151384`) en la página (mención en los movimientos) y en la función del bot (roles automáticos). Hay que volver a desplegar `log-empleados`.

### Versión 152 · 18 de noviembre de 2026

- **📣 Publicar en Discord** (SQL 21 y función `log-empleados`): el bot publica el mensaje de **pagas** (Pagos, paso 5), el de **movimientos de personal** y el de **strikes** (Empleados → Para Discord, paso 7) en su canal. Si ya estaba publicado, lo corrige editando el mismo mensaje (sin volver a avisar). Los mensajes de más de 2.000 caracteres se parten en varios. Se siguen pudiendo copiar.
- **Roles automáticos en Discord**: al cambiar el rango, el bot quita el rol del rango viejo y pone el nuevo (y Mecánicos); al despedir, quita el del rango, Mecánicos, strikes y Empleado de la Semana; al readmitir, los devuelve. Al publicar los movimientos pasa el rol de Empleado de la Semana al ganador de la última semana cerrada; al publicar los strikes, pone o quita los roles de 1.º/2.º/3.º strike según la racha actual. «🔎 Revisar roles» enseña antes qué cambiaría; «🔐 Roles» en Empleados revisa y corrige a toda la plantilla. Nunca toca Jefatura ni al Jefe Aguila.
- Rol de Mano Derecha añadido (`1263156546532151384`).

### Versión 151 · 18 de noviembre de 2026

- **Panel del Jefe · ⚡ Licencias de nitro** (`js/nitro.js`, SQL 20): asignación actual (la nº 1, principal y fija), asignar, cambiar de titular y retirar (con motivo); registrar donaciones (fecha, importe en €, licencias compradas y quién la hace: crea las licencias nuevas «por asignar»); historial completo y normas editables (`{precio}` y `{jefatura}`). Solo el Jefe Aguila cambia; la Jefatura ve en la ficha «⚡ Licencia de nitro nº X».
- El bot (función `log-empleados` con `{ nitro: true }`) mantiene 4 mensajes en el canal de licencias de nitro: inversiones, asignación actual, normas e historial (últimos 25). «📋 Sincronizar canal» borra los mensajes escritos a mano y publica los del bot en orden. Las donaciones antiguas se resumen en una línea si el mensaje no cabe en 2.000 caracteres.
- Automático: si despiden al titular, la base de datos devuelve su licencia a «Por asignar» y lo apunta en el historial (trigger del SQL 20). Si cambia el rango o el nombre de un titular, o el precio de «Instalación de Nitro» en la lista de precios, el canal se actualiza solo.

### Función `log-empleados` · 17 de noviembre de 2026 (sin cambio de versión de la página)

- El log de Discord ponía «Baja · sin motivo» a quien se despidió antes de que existieran los tipos de baja (motivo escrito a mano, p. ej. «CK (Fallecimiento del personaje)»). Ahora la función reconoce el tipo igual que la página (`parseBaja`): por el tipo elegido y, si no, por palabras (CK, fallecimiento, inactividad, renuncia…). Hay que volver a desplegar la función.

### Versión 150 · 17 de noviembre de 2026

- **Ficha · 🪪 Licencias**: los cuatro tipos (🚗 Coche, 🏍️ Moto, 🚚 Camión, ✈️ Avión) se marcan con un toque y se guardan al momento; y la **imagen de la licencia**: pegar un recorte (Ctrl+V con la ficha abierta), arrastrar o subir un archivo, verla en grande, cambiarla o quitarla. Solo el Jefe Aguila las cambia; la Jefatura las ve.
- La imagen va en una tabla privada (`emp_licencias`, SQL 19), no en una carpeta pública. Se comprime a 1400 px.
- El log de Discord pone «🪪 **Licencias:** 🚗 Coche · 🏍️ Moto…» (hay que volver a desplegar la función `log-empleados`). Se quita el selector «Licencia» de «Editar datos».

### Versión 149 · 17 de noviembre de 2026

- **Log de empleados en Discord** (`js/log-empleados.js`, SQL 17 y función `log-empleados`, paso 18): el bot del taller mantiene un mensaje por empleado en el canal del log, con el cuadrado del color de su rango, rango, IBAN, licencia, fecha de alta y estado. Al dar de alta, editar, cambiar de rango, despedir o readmitir, la página avisa al bot y él edita ese mismo mensaje. Las bajas quedan como «❌ Baja · tipo · fecha» con ⬛.
- Botón **📋 Log de Discord** en Empleados: publica o corrige todos los mensajes y borra los viejos escritos a mano con la plantilla (necesita «Gestionar mensajes»); después ofrece «↕ Rehacer en orden» (por rango, bajas al final). Nunca menciona a nadie.
- **Licencia** (Pendiente / Tiene) en la ficha y en «Editar datos».
- El token del bot no sale de Supabase; la función solo responde a la Jefatura (`es_jefe`).

### Versión 148 · 17 de noviembre de 2026

- **Panel del Jefe · facturas y kits por separado**:
  - «Últimas 8 semanas»: la barra de lo facturado se divide en facturas (naranja) y kits (azul), con los kits de cada semana bajo la fecha (🧰). Al pasar el ratón, el desglose en dinero.
  - Ranking de la semana: cada barra lleva su parte de facturas y su parte de kits, y debajo del nombre «$ X facturas · 🧰 N kits ($ Y)».
  - La cifra «Facturado por el taller» indica también cuánto fue en facturas y cuántos kits.
- Pagos guarda en cada semana cerrada el total de kits (`kits`, `kitsTotal`). Semanas cerradas antes de la v146: kits = facturado − facturas del canal (≈). Semana sin cerrar: los kits aparecen cuando se pegan en Pagos («sin pegar» mientras tanto, también en la ficha).

### Versión 147 · 17 de noviembre de 2026

- **Ficha · «Su historia en el taller»** (sustituye a «Facturación · últimas semanas»), a todo el ancho de la ficha: una barra por semana con facturas (naranja) y kits (azul), en rojo las semanas bajo el mínimo, la semana en curso con borde discontinuo y, encima, las marcas de lo que pasó: ⬆️ ascenso, ⬇️ descenso (del historial), ⚠️ strike y 🏆 Empleado de la Semana. Bajo cada semana, los kits vendidos.
- Selector **8 semanas / 12 semanas / Todo** (en el móvil empieza en 8). Al pasar el ratón o tocar una barra: total, facturas (con su número), kits con su importe y los eventos de esa semana.
- Resumen: media por semana (facturas + kits), mejor semana, kits vendidos y tiempo en el taller con sus ascensos, descensos y strikes.
- Pagos guarda también el número de facturas de cada persona al cerrar (`nfact`), y se cargan hasta 60 semanas cerradas (antes 30).

### Versión 146 · 17 de noviembre de 2026

- **Ficha · facturas y kits por separado**: en «Facturación · últimas semanas» cada barra se divide en facturas (naranja) y kits (azul), y bajo cada semana sale cuántos kits vendió (🧰). Al pasar el ratón, el desglose en dinero. La media incluye los kits por semana.
- Pagos guarda ahora en cada semana cerrada las facturas, los kits y su importe por persona (`fact`, `kits`, `kitsMoney` en `pagos_semanas.datos.rows`). Las semanas cerradas antes se reconstruyen con las facturas del canal de esa semana: el resto son kits, al precio de kit actual (salen con «≈»).
- Semana en curso: los kits aparecen cuando se pegan en Pagos; hasta entonces la cifra en vivo cuenta solo facturas.

### Versión 145 · 17 de noviembre de 2026

- **Empleados · semana en vivo** (`js/en-vivo.js`): sin entrar en Pagos, el listado muestra lo que lleva facturado cada empleado en la semana en curso, calculado con las facturas del canal (`discord_log`), igual que el Panel del Jefe. Arriba, una barra «En vivo» con el total, las facturas, cuántos van bajo el mínimo y la hora de la última actualización; se refresca sola cada 2 minutos mientras se mira y con ↻. Cada fila lleva su cifra en color (rojo bajo el mínimo, verde con el mínimo, amarillo ⬆️ con la meta de ascenso) y hay un orden nuevo «💵 Esta semana». No incluye kits: si Pagos tiene cargada esa misma semana, manda la cifra de Pagos (con kits). Solo para quien tiene acceso de Jefatura.
- **Ficha · rangos como botones**: en la escalera de rangos, un clic en cualquier rango sube o baja directamente a ese rango (pide confirmación y avisa si son varios rangos de golpe). Se quitan los botones «Subir a» / «Bajar a». La ficha muestra también lo que le falta para la meta.

### Versión 144 · 15 de noviembre de 2026

- **Informes · el pie ya no se monta sobre la última línea**: con la cadena de custodia más alta (nombre, placa y firma) el informe no cabía y la firma del pie pisaba el aviso de abajo. El ajuste a una página ahora mide el alto real (`infMountReport`), tiene un tercer nivel de compactado (`.rp.tightest`) y, si hace falta, la foto cede los píxeles que faltan.

### Versión 143 · 15 de noviembre de 2026

- **Informes · mensaje de entrega para Discord**: se quita «Documento de rol, sin validez real» (ese aviso ya está en la página de verificación, que es la que puede ver un tercero).

### Versión 142 · 15 de noviembre de 2026

- **Informes · mensaje de entrega para Discord**: la fecha sale primero en hora de **España** y luego en la de **Guatemala**, cada una con su bandera; y la verificación es un enlace «Haz clic aquí para verificar el documento» en vez de la dirección completa.

### Versión 141 · 15 de noviembre de 2026

- **Informes · sello de «Recibido» con fecha y hora**: el sello de FBI, LSPD y LSSD lleva ya escritas la fecha y la hora de recepción (hora de España): las de emisión del informe; en un borrador, las del informe. Sellos nuevos sin los huecos en blanco (`informes/sello_*_fh.png`).
- **Firma del agente**: en «Solicitado / entregado por» se firma con las **iniciales del agente** («Of. Josué Pérez» → «J. P.»; se saltan rangos y tratamientos). Sin nombre de agente no hay firma.

### Versión 140 · 15 de noviembre de 2026

- **Informes · cadena de custodia**: la casilla «Solicitado / entregado por» muestra también el **nombre del agente** (agencia, nombre y placa), igual que «Devuelto a». Si no hay nombre, sigue saliendo «agencia · placa».

### Versión 139 · 15 de noviembre de 2026

- **Informes por pasos** (`js/informes.js`), igual que Pagos: **1 Tipo → 2 Solicitante → 3 Vehículo → 4 Inspección → 5 Entrega**, cada uno con su estado (hecho, ahora, pendiente, opcional) y, debajo, **qué falta para poder emitir**.
- **Autocompletar**: al escribir una matrícula que ya tuvo un informe se rellenan modelo, color, propietario y carrocería; al escribir una placa de agente ya usada, su agencia y su nombre. También sugiere las matrículas del Compraventa.
- **Plantillas de conclusión**: tres textos por tipo de informe, que se insertan con un toque y se pueden retocar.
- **Hasta 3 fotos** por informe (pegar, arrastrar o elegir). La primera va grande y las otras dos en miniatura, sin salir de la página única.
- **Quién recibe**: nombre y placa de quien recoge el informe o el vehículo, en la casilla «Devuelto a» de la cadena de custodia.
- **Mensaje de entrega para Discord**: botón que copia el resumen del informe (número, vehículo, resultado y enlace de verificación) listo para pegar en el ticket.
- **Anular / restaurar**: un informe emitido se puede anular con su motivo. Sigue en el registro (con filtro por estado), sale con el sello «ANULADO» y no cuenta en el Panel. Para que la página del QR diga «DOCUMENTO ANULADO» hay que ejecutar `bot-facturas/16_informes_anulados.sql` en Supabase; sin él, el QR de un informe anulado dice «documento no válido».

### Versión 138 · 15 de noviembre de 2026

- **Gestión de empleados es una sección más** (`#tab-emp`), como Caja o Pagos, en vez de una ventana encima de la sección en la que estabas. Se entra desde **Empleados** en el menú (solo Jefes); el botón de Pagos y el paso «Anunciar» llevan a ella. Se recarga cada vez que entras. Las ventanas pequeñas (despedir, readmitir) siguen siendo ventanas.

### Versión 137 · 15 de noviembre de 2026

- **Pagos como cierre guiado** (`js/pagos-pasos.js`; los cálculos no cambian). La pestaña pasa a siete pasos de arriba abajo, cada uno con su estado (hecho, ahora, pendiente) y su resumen: **1 Facturas → 2 Kits → 3 Revisar → 4 Cerrar semana → 5 Pagas → 6 Ascensos y descensos → 7 Anunciar**. Una barra marca por qué paso se va; el que toca se abre solo y los hechos se pliegan. Cualquier paso se puede abrir cuando se quiera; Pagas y Anunciar avisan si la semana aún no está cerrada.
  - **Resumen de la semana** siempre a la vista a la derecha (arriba en móvil).
  - **⚙️ Ajustes**: precio del kit y, para el Jefe Aguila, mínimo semanal y metas de ascenso (antes escondidos al fondo y solo con facturas cargadas).
  - **Anunciar** abre Gestión de empleados → Para Discord con la semana de Pagos ya puesta (la pestaña sigue también en Gestión).
  - **Avanzado**, plegado al final: pegar facturas a mano, exportar CSV y limpiar.
  - Se quitan los botones antiguos «Copiar ascensos» y «Copiar descensos» (el mensaje bueno es el de movimientos de personal).
  - «Pagas», «Revisar», «Ascensos» y «Anunciar» se marcan como hechos en el navegador donde se hacen (copiar el mensaje, pulsar Revisado, aplicar rangos, abrir los anuncios); el resto sale de los datos.

### Versión 136 · 15 de noviembre de 2026

- **Acceso rápido a Gestión de empleados**: nuevo botón **Empleados** en el menú principal (y en la barra de abajo del móvil), solo para Jefes. Abre la ventana desde cualquier sección, sin pasar por Pagos; el botón de Pagos sigue ahí.
- **Listado de empleados**: nuevo filtro **No cobran** y etiqueta **🏆 Empleado de la Semana** junto a quien lo fue en la última semana cerrada en Pagos.

### Versión 135 · 14 de noviembre de 2026

- **Aviso de inactividad solo para quien cobra**: a los empleados marcados «No cobra» ya no se les mira la actividad. No llevan la etiqueta 💤 en el listado, la ficha ni el ranking, no salen en el filtro «Sin facturar» y no generan avisos en el Panel del Jefe.

### Versión 134 · 14 de noviembre de 2026

- **📣 Para Discord: la semana recién cerrada sale al momento.** La semana por defecto se calculaba con el reloj del PC y el sábado por la noche (ya cerrada la semana en España) seguía saliendo la anterior, sin poder avanzar. Ahora usa el mismo reloj que Pagos (hora de España): en cuanto cierra la semana, se abre esa.
- Los movimientos de cada semana son los hechos desde el sábado de su cierre a mediodía (hora de España) hasta el sábado siguiente a mediodía; antes el sábado entero contaba para dos semanas a la vez.

### 14 de noviembre de 2026 · Separador automático (sin cambio de versión)

- **`bot-facturas/15_separador_automatico.sql`**: tarea programada en Supabase que publica el separador 🦅 en los canales propios (por webhook) cada sábado a las 24:00 de España (17:00 en Guatemala en invierno, 16:00 en verano; el cambio de hora se resuelve solo). Copia el último separador del canal de facturas, así la página lo reconoce igual. Las direcciones de los webhooks van en la tabla privada `separador_webhooks` y cada envío queda en `separador_envios`. `select public.enviar_separador(prueba => true);` manda un mensaje de prueba que no corta la semana.

### Versión 133 · 8 de noviembre de 2026

- Los mensajes de **strikes de la semana** y de **pagas** etiquetan el **rol de Discord del strike** que corresponde (1.er, 2.º o 3.er strike, `STRIKE_ROLE_IDS` en `js/productos.js`) en lugar de escribir «Strike n/3»; el 3.º lleva además «despido».

### Versión 132 · 8 de noviembre de 2026

- **Mensaje de pagas con formato** (Pagos → Copiar para Discord): título con el logo, semana que se paga y fecha de pago; una línea por empleado de mayor a menor paga con su mención, rango, paga en negrita e IBAN en un recuadro para copiar (💰 normal, ⚠️ con strike, ⏳ sin IBAN, 🏆 Empleado de la Semana); apartado del Empleado de la Semana con el bono; y resumen con cuántos cobran y el **total retirado de la caja**. Sin etiquetar a Mecánicos (canal solo de Jefatura).

### Versión 131 · 8 de noviembre de 2026

- Los mensajes de **movimientos de personal** y de **strikes de la semana** etiquetan al rol **@Mecánicos** (toda la plantilla; `DC_STAFF_ROLE_ID` en `js/productos.js`) en la línea de debajo del título.

### Versión 130 · 8 de noviembre de 2026

- **Readmitir con personaje nuevo (CK)**: «Readmitir» abre una ventana para cambiar nombre, apellido, IBAN y rango. Si la baja fue un CK sale marcada la casilla «Vuelve con un personaje nuevo»: los campos salen vacíos para poner los datos nuevos y la antigüedad (fecha de ingreso) empieza ese día. Recupera su Discord como antes. El historial apunta el cambio («personaje nuevo: X (antes Y)»).

### Versión 129 · 8 de noviembre de 2026

- **👷 Precio de empleado en la Caja** (solo lo ve y lo activa el Jefe Aguila, junto al título del Ticket). Aplica los precios del estudio de descuentos: tuning (piezas y Full Tuning) 50 %, neones RGB 50 %, servicios de taller y grúa 50 %, camaleónica 40 %, instalación de nitro 35.000 → 25.000 y botella 2.000 → 1.500; tienda, informes y compraventa sin descuento. Es un porcentaje sobre el precio vigente redondeado a 50 (`EMP_PRICE_FACTOR` y `empPrice` en `js/productos.js`), así que se ajusta solo si cambia un precio. Con el interruptor activo, los productos muestran el precio normal tachado y el de empleado en azul, el ticket se recalcula y el concepto empieza por **EMP**.

### Versión 128 · 8 de noviembre de 2026

- **📣 Para Discord → ⚠️ Strikes de la semana** (mensaje aparte, con su propio botón de copiar): los strikes de la semana cerrada en Pagos (incluidos los puestos o quitados a mano), con la mención de cada persona, su rango, el strike que lleva (1/3, 2/3 o 3/3 · despido) y el motivo. Cierra con una de 15 frases al azar para que se pongan las pilas (🎲 *Otra frase*) y la etiqueta de Jefatura. Cada strike tiene su casilla para quitarlo del mensaje.

### Versión 127 · 8 de noviembre de 2026

- Los mensajes para Discord (movimientos de personal y los de ascensos/descensos de Pagos) usan el **emoji oficial del Aguila Motors** (`:aguilamotors:`, `DC_AGUILA_EMOJI` en `js/productos.js`) en lugar de 🦅: en el título, en la firma y en las frases que lo llevaban.

### Versión 126 · 8 de noviembre de 2026

- **📣 Para Discord → 🏆 Empleado de la Semana**: después de los ascensos, el mensaje reconoce al Empleado de la Semana (el que se llevó el bono en la semana cerrada en Pagos; si hay empate, todos) con su mención, la del rol de Empleado de la Semana y una frase de agradecimiento y motivación al azar (20 distintas, sin cifras). Si la semana aún no está cerrada en Pagos, se elige de una lista. 🎲 *Otras frases* también la cambia.
- Más frases en los ascensos: 30 felicitaciones por persona y 25 frases de cierre.

### Versión 125 · 8 de noviembre de 2026

- **Código dividido en módulos** (carpeta `js/`): el antiguo `app.js` (9.700 líneas) pasa a 17 archivos por secciones (Caja, Pagos, Empleados, Compraventa, Sesión, etc.), más `informes.js`, `panel.js` y `main.js` (el arranque, que se carga el último). No cambia nada de lo que se ve. Para el programa de escritorio hay que copiar también la carpeta `js/`.

### Versión 124 · 8 de noviembre de 2026

- **📊 Panel del Jefe** (pestaña nueva, solo el Jefe Aguila; código en `js/panel.js`). Se llena solo, por semana de pago (domingo a sábado, hora de España; ◀ ▶ para cambiar y 🔄 para traer lo último del canal):
  - **Cifras de la semana:** facturado (facturas y ticket medio), nóminas (con el bono), lo que queda para el taller e informes emitidos (por agencia, con su tarifa), cada una frente a la semana anterior.
  - **Últimas 8 semanas:** facturado, nóminas y lo que queda para el taller. Las semanas cerradas en Pagos usan lo guardado (con kits); las que no, se estiman con las facturas del canal (sin kits) y salen marcadas con *.
  - **Avisos:** para despido (3/3), a punto del tercer strike (lo que le falta esta semana), inactividad en naranja o rojo, listos para subir y sin IBAN.
  - **Ranking de la semana:** los 5 primeros (o todos), con su rango, la subida o bajada frente a la semana anterior y el aviso 💤.
  - **Compraventa · almacén:** coches listados, invertido, ganancia estimada y los que más tiempo llevan (con a cuánto venderlos), más compras y ventas de la semana.
  - **Mejores clientes** de la semana y resumen de **plantilla** (ascensos, descensos, altas y bajas).

### Versión 123 · 8 de noviembre de 2026

- **💤 Aviso de inactividad** (solo Jefes): con las facturas que el bot copia del canal de Discord (`discord_log`, últimos 30 días) se sabe la última factura de cada empleado. En el listado sale una etiqueta «💤 N d» en amarillo (aviso), naranja (alerta) o rojo (grave); en la ficha, la fecha y hora de su última factura. Nuevo filtro **Sin facturar** (ordenado de más a menos días). A los recién entrados se les cuenta desde su fecha de ingreso.
- Los días de cada color (3, 5 y 7 por defecto) los cambia el Jefe Aguila en **Gestión de empleados → Rangos** (se guardan en línea, `app_settings` «inact_dias»).
- Al despedir a alguien en rojo, en la ventana ya sale marcado **💤 Inactividad**.

### Versión 122 · 8 de noviembre de 2026

- **Precios y productos en línea** (SQL `14_precios.sql`): los cambios de «Gestión de Productos» (precio, imagen, ocultar y productos agregados) se guardan en Supabase (tabla `productos`) y los ve al momento todo el mundo: web, móvil y programa de escritorio. Solo el **Jefe Aguila** puede cambiarlos (lo impide la base); el botón solo le sale a él. La Caja recarga los precios al volver a la pestaña y cada 5 minutos.
- Al abrir Gestión de Productos, si el PC tiene cambios guardados solo en local, ofrece subirlos a la base (los que ya están en la base no se tocan).
- La base apunta sola cada cambio de precio en `productos_historial` (producto, antes, después, quién y cuándo).
- Sin la tabla o sin conexión, la Caja sigue funcionando como antes con los precios del código y los ajustes de ese PC.

### Versión 121 · 8 de noviembre de 2026

- **📣 Para Discord:** el título del mensaje pasa a «🦅 MOVIMIENTOS DE PERSONAL DE LA SEMANA».

### Versión 120 · 8 de noviembre de 2026

- **📣 Para Discord: un solo mensaje.** Ascensos, descensos y bajas de la semana salen juntos en «🦅 MOVIMIENTOS DE LA SEMANA», cada uno en su apartado (📈 Ascensos, 📉 Descensos, 🚪 Bajas del taller), con un solo botón de copiar. Los apartados vacíos no salen. En pantalla siguen separados, con sus casillas y desplegables.

### Versión 119 · 8 de noviembre de 2026

- **Despedir:** en vez de escribir el motivo, se elige el **tipo de baja** (👋 Baja voluntaria, 💤 Inactividad, ⚠️ 3 strikes, 🚫 Expulsión, 🕊️ CK del personaje, 📋 Otro) y se puede añadir una nota interna. Se guarda en el mismo campo de motivo («Inactividad: nota»), sin cambios en Supabase. Con 3/3 strikes sale marcado solo.
- **Gestión de empleados → 📣 Para Discord → 📉 Descensos y bajas:** un solo mensaje semanal con los descensos (mención, rol anterior y nuevo, y el motivo: mínimo de facturación, baja actividad o sanción, a elegir en cada fila) y las bajas del taller (mención y rango que tenía, con frase al azar según el tipo: agradecimiento en las voluntarias, condolencias en los CK). Los despidos antiguos se clasifican por su texto y el tipo se puede cambiar en la fila. Si alguien ya no está en el servidor de Discord se le quita «Mencionar» y sale su nombre. Las notas internas nunca salen en el mensaje. Cierra con una frase al azar y la etiqueta de Jefatura. Tras bajar o despedir a alguien aparece un botón que lleva al mensaje.

### Versión 118 · 8 de noviembre de 2026

- **Precios de tuning actualizados** con la tabla nueva del servidor:
  - **Gama VIP:** Full Tuning $40.000 → **$50.000**; Tintado de lunas $1.500 → $1.600; Pintura, Neones, Cambio de luces y Humo $1.500 → $1.550; Carrocería $1.100 → $1.150.
  - **Gama Alta y Camiones:** Pintura, Neones, Cambio de luces y Humo $1.500 → $1.550; Carrocería $1.100 → $1.150.
  - **Gama Media:** las piezas de estética $900 → $950; Carrocería $700 → $750.
  - **Gama Baja:** Humo de ruedas $600 → $800; Carrocería $400 → $450.
  - **Motos:** Carrocería $600 → $650.
  - Sin cambios: rendimiento (Turbo, Motor, Transmisión, Blindaje, Suspensión, Frenos), los demás Full Tuning y la Gama Aéreos.

### Versión 117 · 8 de noviembre de 2026

- **Gestión de empleados → 📣 Ascensos para Discord** (solo Jefes): arma el mensaje de **ascensos de la semana** (domingo a sábado; por defecto la última cerrada, con ◀ ▶ para cambiar) a partir del historial: busca los ascensos dados desde el sábado de cierre hasta el sábado siguiente. Cada línea menciona al empleado, el rol de Discord del rango anterior y del nuevo, y una felicitación al azar distinta para cada uno. Al final, una frase del taller al azar y la etiqueta del rol **Jefatura** (`DC_JEFATURA_ID` en `js/productos.js`). 🎲 *Otras frases* las cambia todas. Cada ascenso tiene su casilla para quitarlo. Si alguien sube dos veces sale una sola línea, de su primer rango al último. Al subir a alguien desde su ficha aparece un botón que lleva directo al mensaje.

### Versión 116 · 4 de noviembre de 2026

- **Página de verificación:** el texto del aviso de rol va justificado (con guiones donde hace falta) para que quede ordenado en el móvil.

### Versión 115 · 4 de noviembre de 2026

- **Informes:** la foto llena todo el alto de su recuadro, sin hueco bajo «Evidencia fotográfica Nº 1». El sello de la facción en «Devuelto a» sube un poco y ya no toca el QR.

### Versión 114 · 4 de noviembre de 2026

- **Arreglo · informes desde el móvil:** en el iPhone, Safari agrandaba solo el texto del informe al generarlo (ajuste automático de texto) y el PNG/PDF salía con letras enormes y cortado. Ahora el informe tiene el tamaño de texto fijo y sale igual que en el PC. También en la página de verificación.

### Versión 113 · 4 de noviembre de 2026

- **Aviso de rol:** la página de verificación `v.html` lleva al pie la píldora «🎭 ROLEPLAY · JERARQUÍARP» y un aviso que dice que todo es ficción del servidor de FiveM JerarquíaRP, sin relación con organismos, empresas ni personas reales y sin validez legal.
- **Informes:** al pie de cada informe, en letra pequeña, «Documento de rol · Uso exclusivo en el servidor de FiveM JerarquíaRP · Ficticio, sin validez real». El sello del taller sube un poco para dejarle sitio.

### Versión 112 · 4 de noviembre de 2026

- **Informes · QR de verificación:** abajo a la derecha de cada informe, junto al código, va un QR con el logo de Aguila Motors en el centro y las esquinas en naranja. Lleva a `v.html?CÓDIGO`.
- **Página pública `v.html`:** muestra «✔ DOCUMENTO VÁLIDO» con el número, el tipo, quién lo pidió, el resultado, el vehículo, la matrícula, la fecha en España y en Guatemala, y la firma con el sello del taller. Si el código no existe o es un borrador, muestra «✖ DOCUMENTO NO VÁLIDO». Tiene una casilla para comprobar un código a mano. No enseña ni el propietario ni la captura.
- **SQL nuevo** `bot-facturas/13_verificar_informes.sql`: crea la función `verificar_informe`, que solo comprueba un código concreto de un informe emitido; la tabla de informes sigue siendo solo del Jefe Aguila.

### Versión 111 · 4 de noviembre de 2026

- **Informes · sello personal del Jefe Aguila:** en la casilla «Inspector» salen el título («Ingeniero en Mecánica Automotriz · Jefe Aguila») y el sello rectangular de colegiado en tinta azul (águila, nombre, título, cargo y Perito Nº AM-001). Así se distingue del sello naranja del taller. La casilla «Inspector» es un poco más ancha para que quepa.

### Versión 110 · 4 de noviembre de 2026

- **Informes · fecha en dos horarios:** la casilla «Fecha» muestra la fecha y hora de España y la de Guatemala, cada una con su bandera (dibujada, para que se vea igual en Windows). Se calculan del mismo instante, con el cambio de horario de España incluido. El certificado de ausencia de nitro también lleva las dos. Los informes antiguos toman su hora como hora de Guatemala.

### Versión 109 · 4 de noviembre de 2026

- **Informes · rúbrica del inspector:** en «Inspeccionado por» de la cadena de custodia sale la rúbrica (iniciales ED cruzadas, tinta azul) sobre la línea de firma. La fila de la cadena de custodia es un poco más alta para que quepan la rúbrica y los sellos.

### Versión 108 · 4 de noviembre de 2026

- **Informes · sello de recepción de cada facción:** en «Devuelto a» de la cadena de custodia sale el sello rectangular de la facción (LSPD azul, FBI granate, LSSD verde) con su escudo, «RECIBIDO», el nombre completo, fecha y hora para rellenar y «Vo.Bo. JEFATURA». En los informes de particulares no sale ningún sello.

### Versión 107 · 4 de noviembre de 2026

- **Informes · estilo nuevo del esquema:** zonas coloreadas (cada zona de su color, con leyenda) y cuadrícula de referencia A–H × 1–3. Cada hallazgo lleva su casilla (B3, G2…) en el esquema, en la lista y en el formulario.
- **Informes · esquema y zonas lado a lado:** en nitro, daños, incautado y modificaciones el esquema va a la izquierda y las zonas revisadas / hallazgos a la derecha. El espacio que sobra agranda la foto y se reparte entre las secciones, sin huecos en blanco.

### Versión 106 · 4 de noviembre de 2026

- **Informes · 7 carrocerías nuevas:** Compacto / hatchback, Muscle / clásico, Descapotable, Limusina, Autobús, Quad / ATV y Monoplaza / kart (18 en total). Se detectan solas por el modelo del catálogo o por el nombre.
- **Informes · vistas del esquema:** Planta (la de la carrocería), Vista lateral (bajos y escape), Multivista (planta, lateral, frontal y trasera) y Despiece del vano motor (admisión, batería, bloque / inyectores, turbo, radiador). Cada punto dice la zona o la pieza donde está. Al cambiar de vista se quitan los puntos marcados (avisa antes).

### Versión 105 · 2 de noviembre de 2026

- **Informes:** el inspector aparece como «Ing. Esteban Dido» y la firma añade «Ingeniero en Mecánica Automotriz · Aguila Motors». El sello se movió a la derecha para no tapar el título.

### Versión 104 · 2 de noviembre de 2026

- **Caja · pestaña 🛡️ Informes** (solo la ve el Jefe Aguila; ningún otro rango). Subdivisiones:
  - **Policía:** Informe Nitro $ 15.000 · Informe Incautado $ 12.000 · Peritaje de Daños $ 10.000 · Certificado de Modificaciones $ 8.000 · Gestión de Grúa $ 5.000.
  - **Particular:** Informe Nitro $ 3.000 · Peritaje de Daños $ 2.500 · Certificado de Modificaciones $ 2.500 · Presupuesto $ 500.
  - **Recargos:** Urgencia +50 % y Horario Nocturno +100 % (se calculan solos sobre los informes del ticket y se recalculan si cambian) · Fuera del Taller $ 5.000 · Vehículo Adicional 70 % del informe más caro (uno por vehículo).
  - Abreviaturas para el datáfono («Nitro Inf Pol, Urg+Fuera+2xVehAd Rec»). Los precios se cambian en Gestión de Productos.
- Arreglo: los productos de servicios con abreviatura propia ya la conservan al armar el concepto.

### Versión 103 · 2 de noviembre de 2026

- **Nueva sección 🛡️ Informes** (solo el Jefe Aguila; SQL nuevo `bot-facturas/12_informes.sql`). Informes de una página A4 con estilo «Expediente de inspección», descargables en **PNG** y **PDF**:
  - Tipos: **Nitro** (detectado / no detectado con *certificado de ausencia de nitro* / rastros), **Peritaje de daños** (con valoración según la tarifa de la Caja), **Vehículo incautado / robado**, **Certificado de modificaciones** (solo el nitro es ilegal: APTO / NO APTO), **Grúa y depósito** y **Presupuesto de reparación** (conceptos de la Caja, total y aceptación del cliente).
  - Solicitante: **FBI, LSPD, LSSD** (con su escudo) o **Particular**. Se pide la **placa** del agente; el nombre es opcional. Sin número de caso: cada informe lleva su **Nº de inspección** del taller (INSP-AAAA-NNNN, al emitirlo) y un **código de verificación**.
  - Vehículo: **captura pegada con Ctrl+V** (o arrastrada / elegida), vehículo con sugerencias del catálogo (los custom se escriben a mano), matrícula, color y propietario.
  - **11 esquemas** (sedán, coupé, superdeportivo, SUV, pickup, furgoneta, camión, moto, helicóptero, avión, barco). El tipo sale solo (lo elegido antes para ese vehículo, la categoría del catálogo, una lista por modelo o el nombre) y se cambia con un toque; se recuerda por vehículo.
  - Se marca tocando el esquema; la tabla de hallazgos, el resultado y la **conclusión se redactan solos** (editable). Cadena de custodia con firmas, firma en caligrafía y sello del taller.
  - **Vista previa en vivo**, borradores, **registro** con buscador, filtros, abrir, PDF, duplicar y **verificar código**.
  - Código en `informes.js`; logos, sello y letra de la firma en la carpeta `informes/`. Para generar PNG/PDF se cargan html2canvas y jsPDF (necesita internet).

### Versión 102 · 2 de noviembre de 2026

- **Catálogo · Exportar a Excel:** botón en Compraventa → Catálogo. Descarga un `.xlsx` con los vehículos que se ven (si hay filtros, solo esos; el botón dice cuántos) con la **foto incrustada** de cada uno y todos sus datos: vehículo, modelo (spawn), categoría, gama en Caja, concesionario, sección, precio, comprar desde/hasta, vender desde/hasta, margen mínimo/máximo, donación, modelos del log asociados, enlace a la foto e ID. Encabezado fijo con filtros, precios en formato $ y una hoja «Información» con la fecha, los filtros y los % usados. El Excel se crea en el navegador con ExcelJS (se carga solo al exportar; necesita internet).

### Versión 101 · 2 de noviembre de 2026

- **Fechas de cada empleado** (SQL nuevo `bot-facturas/11_fechas_empleados.sql`):
  - **Ingreso al taller** (su primer día; no cambia aunque le despidan y le readmitan) y **Contratación** (la del contrato actual; al readmitir se pone la del día).
  - Se ponen al dar de alta (por defecto, hoy) y se cambian en «Editar datos» (solo Jefe Aguila). La de contratación no puede ser anterior a la de ingreso.
  - En el listado sale debajo del nombre («📅 Ingreso 12/08/2026 · Contratado 01/10/2026»); en la ficha, con la antigüedad («5 meses»).
  - Nuevo recuadro **Sin fecha de ingreso**, orden por **Antigüedad** y filtro **📅 Fechas** (por ingreso o contratación, desde / hasta).
  - Los cambios de fecha se apuntan en el historial. Sin el SQL 11 la página sigue igual y avisa de que falta.

### Versión 100 · 1 de noviembre de 2026

- **Nuevo empleado:** el ID de Discord y el IBAN que se ponen al darlo de alta ya se guardan. Antes se mandaban en guardados aparte, sin esperar, y se pisaban entre ellos o con la recarga de la lista, así que había que volver a ponerlos en «Editar datos». Ahora todo va en un solo guardado y sale un aviso con lo que se añadió.

### Versión 99 · 1 de noviembre de 2026

- **Caja · Servicios (Taller) con subdivisiones:** las pestañas Tienda y Neones RGB pasan a estar dentro de Servicios (Taller). Arriba de la lista salen los filtros **Todos · Taller · Tienda · Neones RGB** (con cuántos productos tiene cada uno) y, en «Todos», la lista va separada por títulos de color. Los productos no cambian de categoría por dentro (Gestión de Productos, ticket y Pagos siguen igual). También en el menú de categorías del móvil.

### Versión 98 · 1 de noviembre de 2026

- **Móvil · barra de secciones abajo:** Caja · Compraventa · Pagos · Sorteo con sus iconos, como en las apps. Cada uno ve solo sus secciones (con una sola, no sale la barra). La barra del ticket de Caja queda justo encima.
- **Móvil · Pagos más corto** (de unas 6 pantallas a unas 3,5):
  - Con las facturas ya cargadas, «Texto de Discord» se pliega en una línea («✅ 5 facturas · 0 kits cargados») con los botones «🧩 Pegar kits» y «Ver / cambiar».
  - Barra fija abajo con el **Total a pagar** y el botón **Copiar** (para Discord). Al tocar el total, baja hasta él.
  - «Strikes de esta semana» sale plegado; se abre al tocarlo. En PC sigue abierto.
- **Ascensos y descensos:** el campo de motivo solo aparece al marcar a la persona (en PC y móvil).
- **Detalles:** la tarjeta de sesión muestra el icono del rango si no hay foto de Discord; las reglas de Sorteo y Compraventa se leen en una línea; en el móvil se quita la frase larga de arriba de Compraventa.

### Versión 97 · 1 de noviembre de 2026

- **Pagos:** se quita el botón y la ventana «Totales empleados»; «Copiar para Discord» y la Gestión de empleados ya cubren lo que hacía. «Copiar para Discord» sigue funcionando igual.
- Los botones «Copiar para Discord» y «Gestión de empleados» llevan icono (logo de Discord y grupo de personas).

### Versión 96 · 1 de noviembre de 2026

- **Iconos por rango en lugar de iniciales:** cada empleado lleva un círculo del color de su rango con la herramienta que lo representa y estrellas debajo con su nivel. Aprendiz: tuerca ★. Mecánico: llave inglesa ★★. Especialista: engranaje ★★★. Jefe de Taller: portapapeles ★★★★. Mano Derecha: apretón de manos ★★★★★. Gerente: maletín ★★★★★. Jefe Aguila: logo del taller ★★★★★. Sale en el listado y la ficha de empleados, en la pestaña Strikes y en el ranking de Pagos. Quien no tiene rango sigue con sus iniciales.

### Versión 95 · 1 de noviembre de 2026

- **Gestión de empleados:** con muchos empleados las filas del listado se aplastaban unas sobre otras; ahora mantienen su alto y la lista hace scroll. La barra de scroll va en el color oscuro de la página.

### Versión 94 · 1 de noviembre de 2026

- **Nueva Gestión de empleados por pestañas:** Listado · Nuevo empleado · Strikes · Rangos · Despedidos.
  - **Listado:** resumen arriba (En plantilla, Con strikes, Para despido, Sin IBAN, Sin Discord) que también sirve de filtro, buscador y orden por rango / A–Z / más strikes. La lista ya no tiene casillas: solo informa.
  - **Ficha de empleado** (al tocar a alguien): datos, escalera de rango con lo facturado esta semana y la meta, botones Subir / Bajar, gráfica de facturación de las últimas semanas cerradas con la línea del mínimo, strikes (＋1, −1, quitar todos, por semana) e historial. Se pasa a la persona anterior o siguiente sin volver al listado.
  - **Strikes:** todos los que tienen strikes, separados en «Para despido» y «Con strikes», con ＋1 / −1 / Despedir y un formulario para poner un strike con motivo.
  - **Rangos:** nombres de los rangos (Jefe Aguila) y tabla con comisión, meta de ascenso y quién está en cada rango.
  - **Despedidos:** el registro con Readmitir.
  - Editar datos, subir/bajar, despedir y gestionar strikes: solo el Jefe Aguila. Los demás Jefes ven todo en modo lectura y pueden dar de alta empleados.
- **Historial de empleados** (SQL nuevo `bot-facturas/10_historial_empleados.sql`): se apuntan solos los ascensos y descensos (también los de Pagos), strikes puestos o quitados, cambios de nombre, Discord, IBAN y «No cobra», altas, despidos y readmisiones. También guarda la fecha de entrada de los nuevos; para los que ya estaban se usa su primera semana cerrada.

### Versión 93 · 1 de noviembre de 2026

- **Gestión de strikes existentes (solo Jefe Aguila):** en Gestión de empleados, el contador de strikes de cada persona (⚠️ N/3) es un botón que abre su historial de semanas cerradas. Desde ahí se puede: poner un strike (＋1, con motivo), quitar el último (−1), quitar todos, o hacer clic en una semana para poner o quitar el strike de esa semana. No hace falta cargar ninguna semana en Pagos. Los demás jefes solo ven el contador.

### Versión 92 · 1 de noviembre de 2026

- **Ascensos y descensos (solo Jefe Aguila):** la sección ya solo la ve el Jefe Aguila y nada sale marcado; se marcan solo los que sí van tras revisar ausencias y comportamiento IC. Cada fila tiene un campo de motivo que sale en el mensaje de Discord (si está vacío, se usa el texto de siempre) y muestra los strikes de la persona. Además se pueden añadir ascensos o descensos a mano (por ejemplo, por buen o mal comportamiento IC) aunque no lleguen a la meta o al mínimo.
- **Gestión de strikes (solo Jefe Aguila):** en el cuadro de strikes de la semana se puede quitar un strike (✕, con motivo, p. ej. ausencia justificada), volver a ponerlo (↺), poner un strike a mano con motivo y quitar strikes acumulados de semanas anteriores (−1). Un strike quitado no suma ni corta la racha. Se guarda en línea (`app_settings`, clave `strike_adj`) y se refleja en Totales empleados, Copiar para Discord, Gestión de empleados y el cierre de semana.

### Versión 91 · 1 de noviembre de 2026

- **Pagos:** se quitan el recuadro «Datos compartidos» y la sección «Ver detalle (facturas y kits por separado)», que ya no se usaban. El ranking, el total a pagar y «Copiar para Discord» siguen igual.

### Versión 90 · 1 de noviembre de 2026
- Caja (PC): vuelve el **logo grande del Aguila Motors** en el hueco bajo los botones del ticket, con un brillo naranja suave. En el móvil no se muestra (no hay hueco).

### Versión 89 · 1 de noviembre de 2026
- **Full Tuning** con icono nuevo: **escudo con velocímetro** (aguja roja al tope) y la palabra **FULL**, en el color de cada gama. La pestaña lleva el escudo con el velocímetro.

### Versión 88 · 1 de noviembre de 2026
- Caja: la pestaña «Compraventa» pasa a llamarse **Mediación de Venta** (lo que se cobra es la gestión del traspaso). Productos: **Mediación de Venta (Gama Baja / Gama Media / Gama Alta / Gama Camiones)**, mismos precios. Icono de **apretón de manos** con el color de cada gama. En el concepto del datáfono sale «Mediac GB», «Mediac GM»…

### Versión 87 · 1 de noviembre de 2026
- Caja: los iconos de **Full Tuning** y **Compraventa** llevan el **color de su gama** (Motos verde agua, Baja verde, Media amarillo, Alta naranja, VIP morado, Camiones azul, Aéreos celeste), igual que las pestañas.

### Versión 86 · 1 de noviembre de 2026
- Nitro con iconos nuevos: **Instalación de Nitro** = cuentarrevoluciones con la aguja roja disparada y «N₂O»; **Botella de Nitro** = bombona con etiqueta **N₂O**. La pestaña Nitro lleva la bombona con su etiqueta.

### Versión 85 · 1 de noviembre de 2026
- Caja: **todas las pestañas de categoría tienen icono pequeño y color propio**, según lo que son: Full Tuning dorado (estrella), Servicios (Taller) verde menta (llave), Servicios (Grúa) gris acero (grúa), Tienda rosa (bolsa), **Camaleónica** y **Neones RGB** con degradado de colores al seleccionarlas, Nitro cian (botella) y Compraventa rojo (documento). Las gamas llevan coche, moto, diamante (VIP), camión o avión.
- En el móvil, el menú de categorías muestra los mismos iconos en su color.

### Versión 84 · 1 de noviembre de 2026
- Caja: los **packs de servicios** («Reparación + Limpieza», «Repostaje + Limpieza», «Reparación + Limpieza + Repostaje»…) tienen un **icono circular partido**: en 2 mitades o en 3 partes, cada una con el icono y el color de su servicio (reparación verde, limpieza celeste, repostaje ámbar), en el orden del nombre. Vale para Taller y Grúa, y para cualquier producto nuevo con «+» en el nombre.

### Versión 83 · 1 de noviembre de 2026
- Caja: **iconos arcoíris**, cada pieza y servicio con su propio color y un brillo suave detrás (pintura rosa, neones morado, luces amarillo, turbo rojo, transmisión celeste, suspensión verde…). Colores en `PRODUCT_ICON_COLORS`.
- **Pestañas de gama con su color:** Motos verde agua, Gama Baja verde, Gama Media amarillo, Gama Alta naranja, Gama VIP morado, Camiones azul y Aéreos celeste (la activa se rellena de su color). En el móvil, rayita de color en el menú de categorías y el nombre de la categoría en su color.

### Versión 82 · 1 de noviembre de 2026
- **Barra lateral en PC** (pantallas de 1100 px o más): logo, módulos en vertical, **cuenta atrás del cierre de la semana** (con el cambio de hora de España) y la tarjeta de sesión abajo. En móvil y tablet no cambia nada.
- **Pagos → ranking con barras de progreso:** rayita blanca en el mínimo y verde en la meta de ascenso, con el texto de cuánto falta para ascender o para evitar el strike.
- Pestañas con nombres cortos (**Caja · Compraventa · Pagos · Sorteo**) e iconos de color propio (naranja, rojo, verde y azul), también en el menú del móvil.

### Versión 81 · 1 de noviembre de 2026
- **Varios personajes con el mismo Discord** (char1, char2…): se pueden registrar como empleados distintos con el mismo ID de Discord. Cada uno cobra por separado (su facturación, su IBAN, sus strikes) y al copiar las pagas se etiqueta a la misma persona en los dos.
- Para entrar a la página y la tarjeta de sesión manda **el personaje de rango más alto** de ese Discord.
- Gestión: aviso **👥 Mismo Discord: …** bajo el ID. Se puede despedir al otro personaje sin perder el acceso (solo se protege el que da acceso).
- SQL nuevo: `bot-facturas/9_varios_personajes.sql` (quita la restricción de Discord único si existía; `mi_rango` y `mi_perfil` eligen el rango más alto).

### Versión 80 · 1 de noviembre de 2026
- **Gama de tuning para los 106 vehículos que no la tenían** (Coches, Street Tuning, King of the Street, Coches Rally, Vapid), según su precio de concesionario: **menos de $ 50.000 → Gama Baja**, **de $ 50.000 a $ 149.999 → Gama Media**, **$ 150.000 o más → Gama Alta** (análisis del 1/11/2026 con los precios de las gamas del catálogo). Límites en `CAT_GAMA_LIMITS`.
- La Caja salta sola a esa gama al buscar el vehículo; el Catálogo y el Almacén muestran la gama como etiqueta.
- **Vehículos de donación:** los que tienen precio 9999999999999 se cobran con **Gama VIP** y salen como «Donación (VIP)» (sin precios de compraventa).
- Bicicletas: aviso de que no se tunean. Barcos: siguen pidiendo elegir gama hasta tener precio.
- Se calcula al momento con el precio del catálogo: si cambias un precio con ✏️, su gama se ajusta sola.

### Versión 79 · 1 de noviembre de 2026
- Caja: botones del ticket reorganizados. Arriba, pequeños: **Deshacer · Quitar · Copiar total**. Abajo, grandes: **🧹 Limpiar** y **📋 Copiar concepto** (el más grande y destacado, ocupa dos tercios). Igual en el móvil.

### Versión 78 · 29 de octubre de 2026
- **Rangos con los nombres nuevos del juego** en toda la página: **Aprendiz** (antes Chalán), Mecánico, **Especialista** (antes Experimentado), **Jefe de Taller** (antes Subjefe), **Gerente** (antes Jefe) y Jefe Aguila. **Mano Derecha** no cambia (solo existe en Discord y en las pagas).
- Se ven en Pagos (ranking, ascensos y descensos, umbrales, «Copiar para Discord»), Gestión de empleados, la tarjeta de sesión y el resto de la web.
- Por dentro (base de datos, permisos, comisiones, roles de Discord) cada rango conserva su nombre interno: no hay que ejecutar nada en Supabase ni cambiar a nadie de rango.
- «Nombres de los rangos» (Jefe Aguila) sigue sirviendo para cambiarlos; vacío = el nombre nuevo.

### Versión 77 · 26 de octubre de 2026
- Almacén: las **fotos de catálogo** también se amplían al hacer clic (antes solo las fotos subidas). El pie de la foto ampliada muestra el nombre del catálogo y la matrícula.

### Versión 76 · 26 de octubre de 2026
- Almacén: cada coche muestra **💰 Revender a** (el rango de venta recomendado según el catálogo y los % de venta). Lo ven todos los que tienen acceso al almacén. Si el modelo no está asociado al catálogo, no sale hasta asociarlo.

### Versión 75 · 26 de octubre de 2026
- **Separador universal 🦅** (el GIF de cierre del Aguila, `…/1211602620565950514/image0.gif`): marca los cierres en los canales.
  - **Pagos → Traer facturas → Hasta dónde:** *Por fechas*, *Entre los dos últimos separadores* (el cierre de la semana) o *Desde el último separador* (lo que va de semana).
  - **Copiador de logs → Hasta dónde:** lo mismo para kits y compraventa. Avisa de que subas hasta ver el separador y no copia el GIF.
- Hay que **volver a arrastrar el marcador** para tener esta opción.

### Versión 74 · 26 de octubre de 2026
- Catálogo: los precios de millones (p. ej. «$ 5.000.000 – $ 6.000.000») bajan de línea dentro de la tarjeta en vez de salirse.

### Versión 73 · 26 de octubre de 2026
- Almacén: bajo el nombre de cada coche sale su **gama / categoría** del catálogo (p. ej. «Gama Media») y el concesionario.

### Versión 72 · 26 de octubre de 2026
- Almacén: junto a la matrícula sale el **modelo** que trae el log (p. ej. `sm-sanctus`) y el título de la tarjeta es el **nombre del catálogo** (p. ej. «Ghost Rider»). Si el modelo aún no está asociado, el título sigue siendo el modelo.
- El buscador del almacén también encuentra los coches por su nombre del catálogo.

### Versión 71 · 26 de octubre de 2026
- Almacén: la ficha de catálogo de cada coche (precio de concesionario, a cuánto venderlo, ganancia y 🔗 Cambiar/asociar) **solo la ve el Jefe Aguila**. Los demás ven el coche con su foto, como antes.

### Versión 70 · 26 de octubre de 2026
- Almacén: junto al título se ve **cuántos vehículos hay** («5 vehículos»), para cuadrarlo con el almacén del juego. Al buscar muestra «2 de 5».

### Versión 69 · 26 de octubre de 2026
- Almacén: cuando el log trae un modelo que no está tal cual en el catálogo (a veces lo corta, p. ej. «drafterhatc»), el Jefe Aguila ve **«¿Es alguno de estos?»** con los vehículos parecidos, o **🔎 Buscar en el catálogo**. Al elegir uno queda **asociado para siempre** (y para todos los coches con ese modelo): sale su foto de catálogo, precio y a cuánto venderlo.
- **🔗 Cambiar** en cualquier ficha para corregir una asociación o quitarla. Se guardan en línea (`app_settings` → `cv_alias`).

### Versión 68 · 26 de octubre de 2026
- Compraventa → Procesar log: botón **Abrir canal de Compraventa ↗**, que abre el log de compraventa del Discord de la ciudad en una pestaña nueva.

### Versión 67 · 26 de octubre de 2026
- El marcador pasa a ser **🦅 Copiador de logs**: además de los kits copia la **compraventa de vehículos** («Transacción de vehículo»). En el recuadro naranja se elige **qué copiar** (lo detecta solo según el canal) y las fechas.
- Cada mensaje copiado lleva su **fecha y hora exactas** (sacadas del propio mensaje), así la compraventa queda bien fechada aunque Discord muestre «Hoy a las…».
- Compraventa → Procesar log: aviso con el botón **Copiador de logs**. El lector de compraventa entiende las etiquetas en una línea y el valor debajo, y títulos con emoji delante.
- Hay que **volver a arrastrar el marcador** a la barra de favoritos (el viejo «Copiar kits» no copia la compraventa).

### Versión 66 · 26 de octubre de 2026
- **Catálogo editable desde la página (solo Jefe Aguila).** En Compraventa → Catálogo:
  - **☁️ Subir catálogo a la nube** (una sola vez): pasa los vehículos a Supabase (tabla `catalogo`).
  - **✏️ Editar** en cada vehículo: nombre, modelo, precio (vacío = pendiente), categoría, concesionario, sección y **foto** (pegar recorte con Ctrl + V, arrastrar o elegir archivo). **Quitar del catálogo** lo elimina.
  - **➕ Añadir vehículo** para coches nuevos.
  - Los cambios se ven al momento en la Caja y en Compraventa para todo el equipo. Las fotos nuevas van a la carpeta pública `catalogo-fotos` de Supabase.
- Si no hay conexión o aún no se subió, la página usa la copia fija de `catalogo/vehiculos.js`.
- SQL nuevo: `bot-facturas/8_catalogo.sql` (todos leen; solo el Jefe Aguila cambia y sube fotos).

### Versión 65 · 26 de octubre de 2026
- **Compraventa** pasa a estar junto a la Caja (orden: Caja · Compraventa · Pagos · Sorteo).
- Subpestañas en orden **Almacén · Catálogo · Historial · Procesar log**.
- **Quién ve qué:** Almacén y Catálogo, los Jefes y los empleados desde **Experimentado** (Experimentado y Subjefe). Chalán y Mecánico solo ven la Caja. **Historial, Procesar log** y las cifras de compras, ventas y balance: **solo el Jefe Aguila**.
- La base también lo impide (SQL `bot-facturas/7_compraventa_permisos.sql`): nueva función `almacen_v2()` (solo Jefes y desde Experimentado; la antigua `almacen()` queda cerrada) y regla restrictiva en `cv_tx` para que el historial solo lo lea el Jefe Aguila.

### Versión 64 · 26 de octubre de 2026
- Compraventa → Catálogo: el filtro de **concesionarios** permite marcar **uno, varios o todos** (casillas con el número de vehículos de cada uno). El botón muestra los elegidos («Central, Fox» o «3 concesionarios»); **Todos** quita la selección.

### Versión 63 · 26 de octubre de 2026
- **Catálogo de vehículos del servidor** (280 vehículos con foto, modelo, precio de concesionario, categoría y concesionario) en `catalogo/vehiculos.js` y `catalogo/fotos/`.
- **Caja:** buscador **🔍 Buscar vehículo** (por nombre o modelo, con teclado ↑ ↓ Enter). Muestra foto, modelo (se copia con un clic), categoría, concesionario y **precio de concesionario**. Si la categoría corresponde a una gama de tuning (Motos, Gama Baja/Media/Alta, Camiones, Aviones y Helicópteros → Aéreos) **salta sola a esa pestaña**; si no, avisa de que elijas la gama. Limpiar el ticket quita el vehículo.
- **Compraventa → 📖 Catálogo** (solo Jefes): buscador, filtros por categoría y concesionario, orden por precio. Cada vehículo muestra precio de concesionario, **comprar** (50–60 %), **vender** (75–80 %) y **margen**. El Jefe Aguila cambia los % con **✏️ Cambiar %** (se guardan en línea, `app_settings` → `cv_margins`).
- **Almacén:** cada coche muestra su ficha del catálogo (precio nuevo, a cuánto venderlo y la ganancia sobre lo que se pagó) y, si no tiene foto propia, la del catálogo.
- Los 15 vehículos de Air Sea salen como «Pendiente» hasta tener modelo y precio.

### Versión 62 · 25 de octubre de 2026
- Gestión de empleados: el **Jefe Aguila** puede **cambiar el nombre y apellido** de cualquier empleado con el lápiz ✏️ junto al nombre (por ejemplo, tras un CK). Conserva rango, Discord, IBAN, No cobra y strikes. Avisa si el nombre nuevo ya existe (también entre los despedidos).
- Nadie más ve el lápiz, y la base también lo impide (SQL `bot-facturas/6_nombres.sql`, disparador `proteger_nombres`).

### Versión 61 · 25 de octubre de 2026
- Gestión de empleados: **Despedir** sustituye a Eliminar. Pide el motivo (si lleva 3 strikes ya viene escrito) y deja a la persona en el **registro de despidos** con fecha, quién la despidió y por qué. Sale de la plantilla, de Pagos y pierde el acceso a la página al instante (se le aparta el Discord).
- Lista **🚪 Despedidos** al final de Gestión: **Readmitir** le devuelve su rango y su Discord. Solo el Jefe Aguila ve **Borrar registro** (para errores o duplicados).
- Si se intenta añadir de nuevo a alguien despedido, la página pide usar Readmitir para conservar su historial.
- No se puede despedir al Jefe Aguila ni a uno mismo. Los rangos altos solo los despide o readmite el Jefe Aguila (también lo impide la base).
- SQL nuevo: `bot-facturas/5_despidos.sql`.

### Versión 60 · 23 de octubre de 2026
- Caja en el móvil: el aviso **«✔ Añadido»** también sale en el móvil, encima de la barra del ticket, igual que los de los botones.

### Versión 59 · 23 de octubre de 2026
- Caja en el móvil: los avisos de **Deshacer, Quitar, Limpiar, Copiar total y Copiar concepto** salen también en el móvil, justo encima de la barra del ticket. El de «Añadido» sigue solo en PC (en el móvil ya lo muestra la barra).

### Versión 58 · 22 de octubre de 2026
- Caja: el aviso de abajo a la derecha (el de «✔ Añadido») sale también con **Deshacer** (qué se deshizo), **Quitar** (qué se quitó, o que selecciones una línea), **Limpiar**, **Copiar total** (el importe copiado) y **Copiar concepto** (el concepto copiado). Con el ticket vacío avisa en vez de sacar una ventana.

### Versión 57 · 22 de octubre de 2026
- Pagos: botón **Abrir canal Venta de Kits ↗** junto al Copiador de kits; abre el canal de kits del Discord de la ciudad en una pestaña nueva.

### Versión 56 · 22 de octubre de 2026
- Copiador de kits: instrucciones para **Chrome, Firefox, Opera y Brave** además de Edge (cómo mostrar la barra de favoritos/marcadores en cada uno).

### Versión 55 · 22 de octubre de 2026
- Pagos: **🦅 Copiador de kits**, un marcador para la barra de favoritos de Edge. En el canal de kits del Discord de la ciudad (discord.com) recoge las ventas de la semana (hora de España) mientras subes con la rueda, avisa cuando la semana está completa y las copia. Sin bot ni permisos: solo lee lo que ya ves en pantalla y no se desplaza solo.
- Botón **Copiador de kits** en el cuadro de facturas, con las instrucciones para instalarlo y usarlo.
- El lector junta las etiquetas que llegan solas en una línea (`Vendedor:` y el nombre debajo).

### Versión 54 · 22 de octubre de 2026
- Pagos → Facturas desde Discord: el corte de la semana se muestra en los dos países, con su bandera: **España** (del domingo 00:00 al sábado 24:00) y **Guatemala** (del sábado 16:00 al sábado 16:00, o 17:00 con el horario de invierno de España). Se ve igual desde cualquier país. Explicación corta debajo.
- Banderas dibujadas en la página (en Windows los emojis de banderas salen como letras).

### Versión 53 · 22 de octubre de 2026
- Pagos: los **warns pasan a ser strikes** y se acumulan semana a semana.
  - Strike si en la semana **no factura nada o no llega al mínimo** ($ 40.000, facturas + kits; el mismo mínimo de Ascensos y descensos). Los que no cobran no reciben strikes.
  - Una semana en la que llega al mínimo **pone su cuenta a cero**. Con **3 strikes seguidos** la página avisa «🚫 Strike 3/3 · despido» (el despido lo haces tú).
  - Se ven en el aviso de la semana (con lo facturado o «Sin facturar»), en Totales, en **Copiar para Discord** y en **Gestión de empleados** junto al nombre.
- Nuevo recuadro **🔒 Cierre de semana**: guarda en Supabase lo que facturó y cobró cada uno y quién llevó strike (tabla `pagos_semanas`, solo Jefes). Solo cuentan las semanas cerradas. Se puede **Volver a guardar** o **Reabrir**.
- SQL nuevo: `bot-facturas/4_semanas_strikes.sql`.

### Versión 52 · 22 de octubre de 2026
- Pagos: el lector entiende el **formato nuevo del Datáfono**: importe como título (`# 150000€`), `Concepto` en cursiva y Comercio/Cobrador/Cliente dentro de un bloque `ansi` con colores. Se limpian los códigos de color (`[36m`…`[0m`), la línea `ansi`, los `#` y los asteriscos, tanto al traerlas con el bot como al pegarlas a mano.

### Versión 51 · 22 de octubre de 2026
- Pagos → Facturas desde Discord: las fechas cuentan en **hora de España**. La semana va del **domingo 00:00 al sábado 24:00** (España), que en Guatemala es el **sábado a las 16:00** (o a las 17:00 cuando España está en horario de invierno). El cambio de hora se calcula solo.
- Debajo de las fechas se ve el corte en tu hora («del sáb 17 oct 16:00 al sáb 24 oct 16:00»).
- Por defecto se elige la semana en curso; si en España ya es domingo, la semana que acaba de cerrar.

### Versión 50 · 22 de octubre de 2026
- Pagos: nuevo cuadro **📥 Facturas desde el Discord del taller** (solo Jefes). Eliges **Desde / Hasta** y pulsa **Traer facturas**: la página pide al bot que copie lo último del canal y carga las facturas de esas fechas ya procesadas.
- Después, **Pegar + Procesar** añade el log de **kits** debajo (ya no borra las facturas traídas). **Limpiar** lo vacía todo.
- Carpeta `bot-facturas/`: tabla `discord_log` (solo la leen los Jefes), la función de Supabase `leer-logs` que lee el canal con el bot, y el aviso cada 5 minutos. El token del bot va solo en los secretos de Supabase.

### Versión 49 · 21 de octubre de 2026
- Pagos: apartado **📊 Ascensos y descensos de la semana**, calculado con lo facturado (facturas + kits):
  - **Mínimo $ 40.000** para mantener el rango (los Chalanes no bajan). **Metas de ascenso:** Chalán $ 60.000 → Mecánico · Mecánico $ 120.000 → Experimentado · Experimentado $ 200.000 → Subjefe. Subjefe con $ 300.000 o más: «⭐ candidato a Jefe» (solo aviso).
  - Nunca se proponen Jefe, Mano Derecha ni Jefe Aguila; quedan fuera los «No cobra».
  - Casillas para quitar a alguien, **Copiar ascensos / descensos** (mensaje para Discord con `@silent`, menciones del empleado y de los roles) y **Aplicar rangos en Gestión**.
  - El Jefe Aguila puede cambiar los umbrales (⚙️ Umbrales, guardados en línea).

### Versión 48 · 20 de octubre de 2026
- Servicios (Taller) y (Grúa) ordenados: **Reparación, Limpieza, Repostaje** y después los packs de menor a mayor precio.
- Servicios (Grúa): nuevo pack **Repostaje + Limpieza** ($ 600).

### Versión 47 · 20 de octubre de 2026
- **Precios que terminaban en 50, redondeados a la baja** (a favor del cliente): tuning de Motos, Gama Baja, Media, Alta, VIP y Camiones (950 → 900, 1550 → 1500, 1150 → 1100, 750 → 700, 650 → 600, 450 → 400) y Repostaje (Grúa) 350 → 300.
- **Packs con sentido** (Taller y Grúa): Reparación + Limpieza $ 1000 · Reparación + Repostaje $ 900 · Repostaje + Limpieza $ 600 · los tres $ 1200. Siempre más baratos que por separado.

### Versión 46 · 20 de octubre de 2026
- Servicios (Taller): nuevo pack **Repostaje + Limpieza** ($ 650).

### Versión 45 · 20 de octubre de 2026
- Gestión de empleados: la casilla **No cobra** solo la puede cambiar el **Jefe Aguila** (también lo impide la base con `proteger_rangos`).

### Versión 44 · 20 de octubre de 2026
- Caja: las pestañas **Camiones** y **Aéreos** pasan a llamarse **Gama Camiones** y **Gama Aéreos** (también en el nombre de sus piezas).
- **Gama VIP**: aviso de que todos los vehículos por donación (Prime, Deluxe, VIP, únicos, coleccionista y personalizados) se cobran igual, sea moto, coche, avión o camión. También en su **Full Tuning**.

### Versión 43 · 19 de octubre de 2026
- **Aviso de warn por no facturar**: quien no facturó nada en la semana (y no está como «No cobra») lleva `⚠️ **Aplicar warn** (no facturó)` en el mensaje de pagas, sale marcado en Totales y en un apartado **⚠️ Sin facturar esta semana** debajo del ranking. Solo aparece cuando ya se pegó el log.

### Versión 42 · 19 de octubre de 2026
- Gestión de empleados más compacta: **Nuevo empleado** y **Nombres de los rangos** van lado a lado, con la barra de estado en línea arriba.

### Versión 41 · 19 de octubre de 2026
- **Bono de $ 10,000 para el Empleado de la Semana**, sumado en su «A pagar» y en el «Total a retirar». En el mensaje de pagas sale una línea `↳ 🏆 Incluye bono de Empleado de la Semana` y al final «incluye Bono por Empleado de la Semana de $ 10,000».
  - Compiten los que cobran (no los «No cobra» ni el Jefe Aguila). Si hay empate, cada ganador recibe el bono completo.
  - Se aplica en Copiar para Discord, Totales (y Copiar todo / seleccionado) y el ranking del panel de Pagos.

### Versión 40 · 19 de octubre de 2026
- **Copiar para Discord** (panel de Pagos) deja fuera de la lista a los marcados como **No cobra**: se pega el log y se copia directamente.

### Versión 39 · 19 de octubre de 2026
- Tarjeta de sesión arriba a la derecha con la **foto de perfil de Discord**, el **nombre registrado en la plantilla** y el **rango** (con su color y el nombre personalizado). Cada uno recibe solo sus datos (función `mi_perfil`).
- En el móvil, **Cerrar sesión** pasa al menú ☰ para que la cabecera no se descoloque.

### Versión 38 · 19 de octubre de 2026
- Panel de Pagos: el **trofeo 🏆 y el recuadro «Empleado de la semana»** ya no cuentan al Jefe Aguila, igual que Totales y Copiar todo.

### Versión 37 · 19 de octubre de 2026
- **Orden de rangos** (de abajo arriba): Chalán, Mecánico, Experimentado, Subjefe, Mano Derecha, Jefe, Jefe Aguila.
- **Rangos protegidos**: solo el Jefe Aguila puede dar, cambiar o quitar Jefe Aguila, Jefe y Mano Derecha (ni su Discord). Lo impide también la base (disparador `proteger_rangos`).
- **Nombres de los rangos** editables (solo Jefe Aguila) en Gestión de empleados; se guardan en línea (`app_settings`). Internamente se sigue usando el nombre original.
- **Pantalla de inicio de sesión**: sin sesión (o con un Discord no registrado) solo se ve el logo y «Iniciar sesión con Discord». En el programa de escritorio, Discord abre la versión web ya con la sesión.

### Versión 36 · 19 de octubre de 2026
- Rangos nuevos: **Jefe Aguila** (100 %) y **Mano Derecha** (50 %). Ambos con los mismos privilegios que el Jefe (función `es_jefe` en Supabase).
- **Orden por rango** (Jefe Aguila → Mano Derecha → Jefe → Subjefe → Experimentado → Mecánico → Chalán) en Gestión de empleados, Totales por empleado y **Copiar todo** para el canal de pagas.
- El **Jefe Aguila** no compite por Empleado de la semana (con el 100 % lo ganaría siempre).

### Versión 35 · 19 de octubre de 2026
- Los **empleados registrados** (Chalán a Subjefe, con su Discord en la lista) ven en Compraventa **solo el Almacén**: sin Historial, sin Procesar log y sin los totales de dinero.
  - El servidor solo les entrega los coches en existencia (función `almacen()`), nunca el historial. Quien entra con un Discord que no está en la lista sigue viendo solo la Caja.

### Versión 34 · 19 de octubre de 2026
- **Entrar con Discord** (web) o con correo (programa de escritorio), con el botón 🔑 Entrar arriba a la derecha.
- **Permisos por rango, decididos por la base de datos** (función `es_jefe`): los **Jefes** (rango Jefe con su ID de Discord en Gestión de empleados, o la cuenta de encargado) ven y editan Pagos, Sorteo, Compraventa y la Gestión de empleados y productos. Chalán, Mecánico, Experimentado y Subjefe (y quien no inicia sesión) solo ven la **Caja**.
- Se quita la **contraseña compartida** de acceso.
- Empleados y compraventa **ya no se publican en datos.js** (que es público en GitHub): solo los Jefes los reciben de la base. Las fotos pasan a una carpeta **privada** con enlaces firmados.

### Versión 33 · 19 de octubre de 2026
- **Empleados en línea** (tabla `employees` de Supabase): nombre, rango, Discord, IBAN y No cobra. Pagos, Totales y Sorteo los leen de ahí y todos ven los cambios al abrir la página.
  - Se editan en **Gestión de empleados** con la contraseña de acceso **y** la sesión de encargado (🔑). Sin sesión, solo lectura.
  - **☁️ Subir empleados a la nube**: la primera vez copia los empleados actuales (datos.js) a la base.
  - Si la base no responde o la tabla está vacía, se sigue usando datos.js / la PC como antes.

### Versión 32 · 19 de octubre de 2026
- Compraventa **en línea** con Supabase: historial y fotos se guardan en la base de datos y todos los ven al momento (se actualiza cada 45 s y con 🔄 Actualizar).
  - Solo escribe el encargado con **sesión iniciada** (usuario de Supabase → Authentication → Users). Las reglas de la base lo exigen también en el servidor.
  - **☁️ Subir historial de esta PC**: pasa a la nube lo procesado antes (fotos incluidas) sin duplicar.
  - Si la base no responde, la pestaña sigue funcionando con los datos de la PC / datos.js como antes.

### Versión 31 · 19 de octubre de 2026
- Compraventa: las **matrículas con espacio** (p. ej. `3Y5A 0F1`) se leen enteras. Cada dato del log se separa por los espacios largos o las comillas invertidas (`` ` ``) que pone Discord, en vez de tomar la última palabra.
- Los registros que antes se leyeron mal se **corrigen solos** al volver a pegar el log (también su foto).
- Se reconoce la hora sola de los mensajes de hoy (`— 08:36`).

### Versión 30 · 19 de octubre de 2026
- Compraventa (cambio de papeles): nuevo **Compraventa Camiones** a $ 7500.

### Versión 29 · 19 de octubre de 2026
- Servicios (Grúa): **Servicio de Grúa (desplazamiento)** pasa a llamarse **Grúa Terrestre** y sube a $ 1500; **Grúa Aérea** a $ 3500.
- **Rescate Aéreo Completo** ($ 4500) muestra la observación «Incluye grúa aérea, reparación, limpieza y repostaje».

### Versión 28 · 19 de octubre de 2026
- Servicios (Grúa): nuevos **Grúa Aérea** ($ 1500) y **Rescate Aéreo Completo** ($ 4500), con iconos propios (helicóptero con coche y salvavidas bajo la hélice).

### Versión 27 · 18 de octubre de 2026
- Compraventa: la foto del vehículo se puede **pegar como recorte** (Windows + Shift + S y luego Ctrl + V), además de elegir un archivo o arrastrar la imagen.

### Versión 26 · 18 de octubre de 2026
- Nueva pestaña **Compraventa** (con contraseña de acceso). Lee el log «Transacción de vehículo»: mediador, dueño, comprador, precio, vehículo + matrícula y empresa. `society_aguilamotor` se muestra como **Aguila Motors**.
  - **Compra:** la sociedad es la compradora; el dinero sale de la caja de la sociedad y el vehículo entra al **almacén**.
  - **Venta:** la sociedad es la dueña; el dinero entra y el vehículo sale del almacén.
  - **Traspaso:** entre dos personas con un mecánico de mediador.
  - Almacén con tarjetas, **foto del vehículo** (se comprime sola), matrícula, a quién se compró, precio, mediador y fecha. Historial con buscador y filtro por tipo.
  - Pegar el mismo log dos veces no duplica nada.
  - Se publica para todos con **datos.js** (Datos compartidos → Exportar datos): va el historial completo y solo las fotos de lo que está en el almacén.

### Versión 25 · 17 de octubre de 2026
- **Copiar todo** (Totales por empleado) añade al final el **total a retirar de la cuenta de la empresa**, sumando solo a los empleados que quedan en la lista y no marcados como "No cobra". El botón de copiar del panel de Pagos también lo incluye.

### Versión 24 · 16 de octubre de 2026
- Iconos en las pestañas: **caja registradora** en Caja, **dólar** en Pagos y **ruleta** en Sorteo (también en el menú del móvil).

### Versión 23 · 16 de octubre de 2026
- Nuevo **Módulo de Sorteo** con contraseña de acceso: lee las facturas del datáfono y solo cuenta las que tienen comprador, llevan «sorteo» en el concepto y no son venta a sí mismo. Muestra las descartadas con el motivo.
- Boletos por monto o por factura, fechas del sorteo y opción de dejar fuera a los empleados.
- Sorteo en vivo premio a premio con tragaperras de nombres, confeti, un premio por persona, lista sellada con huella y anuncio para Discord que se escribe solo.

### Versión 22 · 13 de octubre de 2026
- **Módulo de Pagos renovado**: tarjetas de resumen (Facturado, Total a pagar, Kits vendidos con cuántos a sí mismos, Empleado de la semana).
- **Ranking de la semana** en lugar de las dos tablas: una fila por empleado con facturas y kits juntos, iniciales, 🏆 al primero, rango en color, barra de lo facturado, IBAN y lo que hay que pagarle. Avisos de *Sin IBAN*, *No cobra*, *Sin registrar* y *kits a sí mismo*.
- Barra naranja con el **Total a Pagar** y cuántos empleados cobran.
- Botón **Copiar para Discord** en el propio panel (mismo texto que *Copiar todo* de Totales empleados).
- Texto de Discord con estilo de terminal y guía de 3 pasos. Las tablas antiguas siguen en *Ver detalle*.

### Versión 21 · 13 de octubre de 2026
- Se retira el **Módulo de Almacén**: el log copiado de Discord no trae bien quién mueve el almacén. Queda guardado en la rama `idea-almacen` (ver *Ideas guardadas*).
- La página queda con **Módulo de Caja** y **Módulo de Pagos**.

### Versión 20 · 13 de octubre de 2026
- **Estilo «taller industrial»**: franja de peligro negra y naranja bajo la cabecera, nombre con degradado metálico, tarjetas con tornillos y títulos con barra naranja, pestañas con brillo y fondo con textura de chapa. Se aplica a Caja, Pagos y Almacén.
- **Iconos de verdad** en los productos (rueda, turbo, frenos, blindaje, suspensión, repostaje…) en lugar de las iniciales, con el precio en una etiqueta naranja. En PC la tarjeta se eleva y brilla al pasar el ratón.
- **Ticket como recibo de papel**, con logo, fecha y hora, total grande y borde dentado.
- **Aviso al añadir** un producto en PC («✔ Añadido … · $»).

### Versión 19 · 12 de octubre de 2026
- El pie de página solo muestra la versión y el taller: «Versión 19 - Aguila Motors». Lo que cambia en cada versión queda en esta bitácora.

### Versión 18 · 12 de octubre de 2026
- **Contraseña de acceso nueva** (Pagos, Almacén, Gestión de Productos y Gestión de empleados). La anterior deja de funcionar.
- Ya no está escrita en el código: solo se guarda su huella SHA-256, como la del encargado.

### Versión 17 · 12 de octubre de 2026
- **Kits vendidos a sí mismo**: si en el log de Venta de kits el Vendedor y el Comprador son la misma persona, se cuenta aparte. Sale en el resumen de Venta de Kits, en una columna nueva de Kits por empleado y en Totales empleados, en naranja si es la mitad o más. Se siguen pagando igual.

### Versión 16 · 11 de octubre de 2026
- **Vista para móvil**: menú oculto (☰) con secciones y categorías, productos en lista con iconos pequeños y contador de unidades, y barra del ticket abajo con el total.
- En PC la página se ve igual que antes.

### Versión 15 · 11 de octubre de 2026
- Nueva pestaña **Tienda** con los productos de la tienda junto al taller: Kit de Desvuelco, Rueda, Mando de Neones RGB y Bayetas, con los mismos precios.
- Se quitan de Servicios (Taller), Servicios (Grúa) y Neones RGB. «Bayetas o Limpieza (Grúa)» se queda en Grúa porque es un servicio de limpieza en la calle. La Caja queda con 131 productos.

### Versión 14 · 11 de octubre de 2026
- **Concepto para el datáfono** (máximo 40 caracteres): se copia completo si cabe; si no, abreviado (`Neon+Turbo+FT GA`); y si ni así cabe, se reparte en varios cobros con su total y concepto.
- Debajo del total del ticket se ve cuántos caracteres ocupa el concepto.
- Nueva pestaña **Camiones** con los mismos precios que la Gama Alta, y su Full Tuning ($40.000) en la pestaña Full Tuning. La Caja queda con 133 productos.

### Versión 13 · 11 de octubre de 2026
- Se quitan **Kit de Reparación (Taller)** y **Kit de Reparación (Grúa)** de la Caja: nunca se cobran por datáfono, se venden desde el menú de kits del juego («Vender a») y se cuentan en Pagos → Venta de Kits. La Caja queda con 118 productos.

### Versión 12 · 10 de octubre de 2026
- **Gestión de empleados**: nueva casilla **No cobra** para quien no recibe nómina.
- Quien no cobra sale como **No cobra** en Pagos, en Totales empleados y al copiar, sin IBAN ni *IBAN pendiente*, y no suma al Total a Pagar.
- Los cambios de rango, Discord, IBAN o No cobra actualizan Pagos al momento, sin volver a procesar.
- «No cobra» se publica en `datos.js`.

### Versión 11 · 10 de octubre de 2026
- **Gestión de empleados**: nueva casilla **IBAN** (cuenta del personaje en el banco, como J739745), también al añadir un empleado. Avisa si el formato no es válido.
- **Copiar seleccionado** y **Copiar todo** añaden el IBAN de cada empleado, o **IBAN pendiente** en negrita si falta.
- Los IBAN se incluyen en `datos.js` para que los jefes de taller también los vean.

### Versión 10 · 10 de octubre de 2026
- **Datos compartidos**: el encargado exporta `datos.js` con empleados (rango y Discord) y productos y lo sube al repositorio; la página lo carga sola para todos.
- Con datos publicados, los jefes de taller ven los empleados y productos en solo lectura (Gestión de empleados y Gestión de Productos bloqueadas).
- **Modo encargado** con contraseña propia, para editar, exportar y cargar lo publicado en una PC nueva.
- El programa de escritorio carga los datos publicados de la web, o los de su carpeta sin internet.

### Versión 9 · 10 de octubre de 2026
- Se quita el botón **Rellenar Discord desde Almacén**: el log copiado de Discord no siempre trae el enlace con el Discord de cada persona. Los IDs se ponen a mano en Gestión de empleados.

### Versión 8 · 10 de octubre de 2026
- **Gestión de empleados**: nueva casilla **Discord** con el ID de usuario de cada empleado, también al añadir uno nuevo.
- **Copiar seleccionado** y **Copiar todo** etiquetan a cada empleado (`<@ID>`) junto a su nombre.

### Versión 7 · 10 de octubre de 2026
- En **Totales empleados**, el empleado que más cobra lleva la etiqueta del rol de Discord *Empleado de la semana* en lugar del 🏆.
- La etiqueta sale en **Copiar seleccionado** (cuando la persona elegida es la que más cobra) y en **Copiar todo**.

### Versión 6 · 9 de octubre de 2026
- Icono de Aguila Motors al añadir la web a la pantalla de Inicio del iPhone (y Android), con el nombre «Aguila Motors».
- Al abrirla desde el Inicio aparece el logo mientras carga y se abre a pantalla completa.
- Pantallas de arranque para los iPhone desde el SE hasta el 17 Pro Max.

### Versión 5 · 8 de octubre de 2026
- Nueva pestaña **Full Tuning** en la Caja con los 6 Full Tunings (Motos, Gama Baja, Media, Alta, VIP y Aéreos).
- Las gamas ya no muestran el Full Tuning, solo sus 14 piezas.
- Los precios o imágenes editados y los productos ocultos se mantienen.

### Versión 4 · 7 de octubre de 2026
- **Módulo de Almacén** protegido con contraseña.
- Nueva contraseña común para Pagos, Almacén y Gestión de Productos. El programa de escritorio sigue guardando los empleados igual que antes.
- Número de versión visible al final de la página.

### Módulo de Almacén · 7 de octubre de 2026
- Nueva pestaña **Módulo de Almacén**, que lee el log de inventario de Discord (METER / SACAR).
- Existencias de Bayetas, Mandos de Neón, Kits de Desvuelco y Ruedas, con aviso de mínimo y conteo real.
- Tabla de quién mete y saca cada artículo, con su Discord y un nombre para reconocerlo.
- Historial con filtros, movimientos manuales, exportación a CSV y respaldo.

### Primera versión · 7 de octubre de 2026
- **Módulo de Caja** con el catálogo de tuning por gamas y los servicios del taller y la grúa, ticket y copia del total y el concepto.
- **Gestión de Productos**: agregar, editar, ocultar y restaurar productos.
- **Módulo de Pagos**: lectura de facturas y venta de kits desde Discord, comisiones por rango, Total a Pagar y gestión de empleados.

---

Proyecto de rol para Jerarquía RP (FiveM). Aguila Motors es un negocio del servidor; no representa a ninguna empresa real.
