# streamcounter-obs
contador eventos para twicth


# StreamCounter para OBS

Guía de la versión local simplificada. Guarda el HTML en tu ordenador y manéjalo desde la ventana Interactuar de OBS. Incluye 30 contadores de cine y series con emojis distintos y atajos personalizables.

## Uso rápido

Una sola vez: añade el archivo como fuente Navegador (ver Instalar una vez), abre Interactuar, pulsa P, escribe el canal, pulsa Conectar, marca los contadores que vas a usar y pulsa Cerrar ajustes.

En directo: el streamer y los moderadores escriben en el chat !muerte para sumar y !muerte -1 para corregir. Los demás espectadores no pueden sumar. No hace falta abrir ninguna ventana y el canal se vuelve a conectar solo al abrir OBS. El chat necesita Internet.

El historial, los atajos, la edición de contadores y los presets están en Avanzado.

## Actualizar o reinstalar

Corrección de esta versión: con Archivo local, OBS mostraba el panel de control completo en la emisión en lugar del contador. Si instalaste una versión anterior, cambia el archivo:

1. Antes de cambiar nada, si ya tienes contadores configurados, abre los ajustes y usa Exportar JSON para guardar una copia.

1. Abre [index.html](https://raw.githubusercontent.com/romjinl/streamcounter-obs/main/index.html), pulsa Ctrl + S y guárdalo encima del anterior, en la misma carpeta y con el mismo nombre. Comprueba que no quede como index.html.txt.

1. En OBS, haz doble clic en la fuente Navegador, pon ancho 600 y alto 240, pulsa Actualizar la caché de la página actual y acepta. Si habías puesto 900 para ver el panel, ya no hace falta.

1. Clic derecho en la fuente → Interactuar, haz clic dentro y pulsa Espacio. Debe verse solo la tarjeta del contador y subir en 1. Ctrl + Z lo deshace.

## Instalar una vez

1. Descarga [index.html](https://raw.githubusercontent.com/romjinl/streamcounter-obs/main/index.html) (Ctrl + S en el navegador) y guárdalo en una carpeta fija, por ejemplo Documentos/StreamCounter. Conserva el nombre y la extensión .html.

1. En OBS, añade una fuente Navegador. Marca Archivo local y selecciona index.html con Examinar. Esta versión abre el overlay automáticamente al cargar un archivo local.

1. Pon el ancho en 600 y el alto en 240. Deja desactivadas las opciones para cerrar la fuente cuando no sea visible y actualizarla al activar la escena. Así mantendrás la página cargada al cambiar de escena.

1. Acepta, coloca el contador en la escena y haz clic derecho en la fuente → Interactuar. Haz clic dentro del contador para dar foco a la página.

Puedes trabajar sin GitHub, Firebase ni conexión a Internet. La conexión opcional al chat de Twitch sí requiere Internet. Si ya tenías una fuente configurada con una URL, cambia sus propiedades a Archivo local y selecciona esta versión.

## Manejar el contador durante el directo

- 1 a 9 seleccionan los primeros nueve contadores. Para los demás, asigna atajos individuales desde su engranaje o selecciónalos en ajustes. Espacio suma al activo y la tecla menos resta.

- H oculta todo. Pulsa un número para volver a mostrar un contador. Ctrl + Z deshace el último cambio de valor, incluidas las ediciones manuales. Si sumas de 0 a 1 y editas a 20, deshacer recupera 1 y otro deshacer recupera 0.

- La suma inicia el cooldown global. Hasta que termine la cuenta atrás, se bloquean las sumas de todos los contadores. Restar o deshacer conserva ese bloqueo.

Mantén la ventana Interactuar enfocada para que lleguen las teclas. Al hacer clic en otra aplicación, los atajos dejan de actuar sobre StreamCounter. Estos atajos pertenecen a la página y son independientes de los atajos globales de OBS.

P abre inicialmente los ajustes. El panel de ajustes también aparece en la emisión, por lo que debes configurarlo antes de emitir o mientras otra escena esté al aire. El contador visible permanece limpio, sin botones de configuración.

## Teclado y chat no son lo mismo

- Las teclas (1 a 9, Espacio, menos) solo funcionan dentro de la ventana Interactuar. Los números seleccionan un contador y Espacio suma.

- En el chat de Twitch no se escriben números, sino el comando del contador, por ejemplo !muerte o !susto. Solo cuentan los del streamer y los moderadores.

- Para sumar desde el chat hay que esperar a que termine el cooldown. Corregir con -1 funciona en cualquier momento.

## Personalizar los atajos

1. En Interactuar, pulsa P para abrir los ajustes. Desplázate hasta Atajos de teclado usando la rueda del ratón dentro del panel.

1. Haz clic en el campo de la acción que quieres cambiar y pulsa la combinación deseada, por ejemplo Ctrl + Shift + M para sumar. El cambio se guarda automáticamente.

1. Si aparece un conflicto, cambia o elimina el atajo ocupado. Los conflictos importados se pueden corregir uno a uno. Usa Suprimir para dejar una acción sin atajo. Escape sale del campo.

1. Personaliza también Abrir / cerrar ajustes si quieres sustituir P. Ese atajo debe conservar una combinación. Anótala para volver a abrir el panel.

1. Haz clic en Cerrar ajustes o pulsa el nuevo atajo después de salir del campo. Prueba las teclas con la ventana Interactuar enfocada.

Puedes combinar Ctrl, Alt y Shift con letras, números y otras teclas admitidas. Evita combinaciones que ya use tu sistema o el navegador. Los atajos no se ejecutan mientras escribes en un campo o tienes abierto el editor de un contador.

El botón Restaurar atajos predeterminados recupera P, Espacio, menos, H, Ctrl + Z y los números 1 a 9. También elimina los atajos individuales. Pide confirmación antes de aplicarlo.

## Atajos individuales y contadores

El engranaje de cada contador abre su editor. En Atajo de este contador puedes asignar una combinación para sumarle directamente. Se comprueba que no esté ocupada por otra acción y se guarda al pulsar Guardar.

En el mismo editor puedes cambiar el nombre, emoji, valor, comando, meta y segundos de cooldown. Nuevo añade otro contador. Eliminar requiere confirmación. Las teclas 1 a 9 seleccionan según la posición de cada contador en la lista.

## Aspecto y visibilidad

Abre Ajustes del overlay → Apariencia y visibilidad. Elige Violet, Cyan, Minimal o Amber. Usa fondo Transparente para superponer el contador sobre tu escena.

Auto-ocultar admite 0 para mantener el contador visible o un número de segundos para ocultarlo tras mostrarlo o actualizarlo. Una meta de 0 desactiva la barra. El confeti de metas e hitos no reproduce sonido.

## Guardar y preparar otra sesión

- Exportar JSON abre una ventana con el preset completo. Pulsa Descargar JSON o copia el texto a un archivo .json. Si Copiar texto falla, usa Ctrl+C sobre el texto seleccionado. Guarda una copia antes de actualizar o limpiar datos de OBS.

- Importar preset permite elegir un archivo. Pegar preset JSON permite pegar su contenido cuando el selector no funciona en OBS. Ambos piden confirmación dentro de la aplicación. El preset-terror.json original sigue siendo compatible.

- Reiniciar todo exige dos clics dentro de cuatro segundos. Pone los contadores a cero y limpia el historial y deshacer, conservando la configuración.

- Copiar resumen genera un texto con los resultados de la sesión. Según las restricciones del navegador de OBS, las descargas, el portapapeles o los selectores de archivo pueden requerir una interacción adicional.

Los cambios se guardan automáticamente en el almacenamiento del navegador de OBS. Mantén el archivo en la misma ubicación. Abrirlo en Chrome o Firefox utiliza otro almacenamiento y no controla esta fuente de OBS.

## Si algo no responde

- Las teclas no hacen nada. Abre Interactuar y haz clic dentro de la página. Sal de cualquier campo de texto o ventana de edición. Revisa la combinación en Atajos de teclado.

- El contador está oculto. Pulsa 1 dentro de Interactuar. Comprueba Auto-ocultar y que la fuente esté visible en la escena.

- No suma. Espera al final del cooldown y revisa que exista un contador activo. El bloqueo es global aunque cambies de contador.

- Los ajustes no caben. Desplázate con la rueda dentro del panel. La versión local permite recorrerlo incluso con la fuente a 600 × 240.

- Olvidaste la tecla de ajustes. Con Interactuar enfocado, pulsa Ctrl + Alt + Shift + P. Este atajo reservado abre el panel incluso desde un campo o diálogo. Cierra diálogos pendientes sin confirmarlos. Después puedes restaurar los atajos. El panel también se verá en la emisión.

Antes de emitir, comprueba selección, suma, ocultación y reapertura de ajustes. Las pruebas de esta entrega cubren el comportamiento en Chromium. Comprueba también el almacenamiento y los atajos en tu instalación de OBS.

Referencia de OBS para Archivo local y las opciones de la fuente Navegador: https://obsproject.com/kb/Browser-Source

