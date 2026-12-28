# streamcounter-obs
contador eventos para twicth


# StreamCounter para OBS

Guía de la versión local simplificada. Guarda el HTML en tu ordenador y manéjalo desde la ventana Interactuar de OBS. Incluye 30 contadores de cine y series con emojis distintos y se maneja desde el chat de Twitch.

## Uso rápido

Una sola vez: añade el archivo como fuente Navegador (ver Instalar una vez), abre Interactuar, haz clic en el contador para ver los ajustes, escribe el canal, pulsa Conectar, marca los contadores que vas a usar y pulsa Cerrar ajustes.

En directo: el streamer y los moderadores escriben en el chat !muerte para sumar y !muerte -1 para corregir. Los demás espectadores no pueden sumar. No hace falta abrir ninguna ventana y el canal se vuelve a conectar solo al abrir OBS. El chat necesita Internet.

Entre películas: escribe !nuevapeli en el chat. Todo vuelve a cero.

El historial, la edición de contadores y los presets están en Avanzado.

## Actualizar o reinstalar

Novedades de esta versión: el fondo transparente ya no deja un rectángulo negro alrededor del contador, la tarjeta puede ser semitransparente o desaparecer, ya no hay atajos de teclado y el cambio de película se hace desde el chat o con un botón. Tus contadores guardados se conservan. Para actualizar, cambia el archivo:

1. Antes de cambiar nada, si ya tienes contadores configurados, abre los ajustes y usa Exportar JSON para guardar una copia.

1. Abre [index.html](https://raw.githubusercontent.com/romjinl/streamcounter-obs/main/index.html), pulsa Ctrl + S y guárdalo encima del anterior, en la misma carpeta y con el mismo nombre. Comprueba que no quede como index.html.txt.

1. En OBS, haz doble clic en la fuente Navegador, pon ancho 600 y alto 240, pulsa Actualizar la caché de la página actual y acepta. Si habías puesto 900 para ver el panel, ya no hace falta.

1. Clic derecho en la fuente → Interactuar y haz clic dentro. Deben abrirse los ajustes. Ciérralos con Cerrar ajustes: el contador no se ve hasta el primer evento. Escribe !muerte en el chat y comprueba que aparece, sin rectángulo negro, y que luego se apaga.

## Instalar una vez

1. Descarga [index.html](https://raw.githubusercontent.com/romjinl/streamcounter-obs/main/index.html) (Ctrl + S en el navegador) y guárdalo en una carpeta fija, por ejemplo Documentos/StreamCounter. Conserva el nombre y la extensión .html.

1. En OBS, añade una fuente Navegador. Marca Archivo local y selecciona index.html con Examinar. Esta versión abre el overlay automáticamente al cargar un archivo local.

1. Pon el ancho en 600 y el alto en 240. Deja desactivadas las opciones para cerrar la fuente cuando no sea visible y actualizarla al activar la escena. Así mantendrás la página cargada al cambiar de escena.

1. Acepta, coloca el contador en la escena y haz clic derecho en la fuente → Interactuar. Haz clic dentro para abrir los ajustes.

Puedes trabajar sin GitHub, Firebase ni conexión a Internet. La conexión opcional al chat de Twitch sí requiere Internet. Si ya tenías una fuente configurada con una URL, cambia sus propiedades a Archivo local y selecciona esta versión.

## Manejar el contador durante el directo

Todo se maneja desde el chat de Twitch. Solo cuentan los mensajes del streamer y los moderadores.

- `!muerte` suma 1 al contador de ese comando y lo muestra. Cada contador tiene el suyo, por ejemplo `!susto`.

- `!muerte -1` corrige. Funciona en cualquier momento.

- `!nuevapeli` pone todos los contadores a cero para la siguiente película.

- `!tema` pasa al siguiente tema de color. `!tema cyan` elige uno: violet, cyan, minimal o amber. También vale en español: violeta, cian, blanco o ámbar.

- `!recuperarpeli` devuelve los números de la película anterior.

La suma inicia el cooldown global. Hasta que termine la cuenta atrás, se bloquean las sumas de todos los contadores.

Sin chat también se puede: en OBS, clic derecho en la fuente → Interactuar y haz clic en el contador para abrir los ajustes. En Avanzado están los botones +1, −, Mostrar, Ocultar todo y Deshacer. El panel de ajustes también aparece en la emisión, por lo que debes abrirlo antes de emitir o mientras otra escena esté al aire.

No hay atajos de teclado. Si importas un preset antiguo que los tenía, se ignoran.

## Cambiar de película

Escribe `!nuevapeli` en el chat o pulsa Nueva película en los ajustes. Los contadores vuelven a cero, se vacía el historial y se quita la espera del cooldown. Se conservan los contadores elegidos, el aspecto y el canal.

La película anterior queda guardada, también si cierras OBS. Si fue un error, usa `!recuperarpeli` o Recuperar la anterior. Los números que hubiera en ese momento se guardan a cambio, así que repetirlo vuelve a la otra película. Solo se guarda una.

Si quieres los resultados por escrito, pulsa Copiar resumen (en Avanzado) antes de cambiar.

## Editar contadores

El engranaje de cada contador, en Avanzado, abre su editor.

Ahí puedes cambiar el nombre, emoji, valor, comando, meta y segundos de cooldown. Nuevo añade otro contador. Eliminar requiere confirmación.

## Aspecto y visibilidad

Todo se cambia con el ratón, desde Interactuar. Solo hay que escribir el canal de Twitch y, si creas un contador, su nombre y su comando.

Abre Ajustes del overlay → Apariencia y visibilidad. El tema (Violet, Cyan, Minimal o Amber) se elige en los ajustes principales, con una muestra de cada uno, o desde el chat con `!tema`, sin abrir nada en la emisión. Al cambiarlo, el contador aparece unos segundos para que veas el resultado. Usa Fondo de la fuente: Transparente para superponer el contador sobre tu escena.

Tarjeta, también en los ajustes principales, decide qué se ve detrás del texto:

- Con fondo: la tarjeta oscura de siempre.

- Semitransparente: se ve la escena a través de la tarjeta.

- Solo texto: solo el emoji, el nombre y el número, con borde negro para que se lean.

Entre eventos no se ve nada: el contador aparece cuando alguien escribe un comando y se apaga solo a los 8 segundos. Cambia ese tiempo en Aspecto, en los ajustes. Con Siempre visible no se apaga. Una meta de 0 desactiva la barra. El confeti de metas e hitos no reproduce sonido.

## Guardar y preparar otra sesión

- Exportar JSON abre una ventana con el preset completo. Pulsa Descargar JSON o copia el texto a un archivo .json. Si Copiar texto falla, usa Ctrl+C sobre el texto seleccionado. Guarda una copia antes de actualizar o limpiar datos de OBS.

- Importar preset permite elegir un archivo. Pegar preset JSON permite pegar su contenido cuando el selector no funciona en OBS. Ambos piden confirmación dentro de la aplicación. El preset-terror.json original sigue siendo compatible.

- Copiar resumen genera un texto con los resultados de la sesión. Según las restricciones del navegador de OBS, las descargas, el portapapeles o los selectores de archivo pueden requerir una interacción adicional.

Los cambios se guardan automáticamente en el almacenamiento del navegador de OBS. Mantén el archivo en la misma ubicación. Abrirlo en Chrome o Firefox utiliza otro almacenamiento y no controla esta fuente de OBS.

## Si algo no responde

- No se abren los ajustes. Usa Interactuar (clic derecho en la fuente) y haz clic dentro de esa ventana, no en la vista previa de OBS.

- Se ve un rectángulo negro alrededor del contador. Es la versión anterior: actualiza el archivo y la caché de la fuente. Comprueba también que Fondo de la fuente esté en Transparente.

- El contador está oculto. Suma desde el chat o pulsa Mostrar activo en los ajustes. Es lo normal entre eventos. Comprueba también el tiempo en pantalla y que la fuente esté visible en la escena.

- No suma. Espera al final del cooldown y revisa que exista un contador activo. El bloqueo es global aunque cambies de contador.

- Los ajustes no caben. Desplázate con la rueda dentro del panel. La versión local permite recorrerlo incluso con la fuente a 600 × 240.

Antes de emitir, comprueba una suma, `!nuevapeli` y `!recuperarpeli` desde el chat. Las pruebas de esta entrega cubren el comportamiento en Chromium con un chat simulado. Comprueba también el almacenamiento y el chat en tu instalación de OBS.

Referencia de OBS para Archivo local y las opciones de la fuente Navegador: https://obsproject.com/kb/Browser-Source

