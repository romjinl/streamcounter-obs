# Guía avanzada

[← Volver a la guía](../README.md)

Nada de esto hace falta para usar el contador en directo. Todo está en los ajustes (clic derecho en la fuente → **Interactuar** → clic dentro), en **Avanzado**, al final.

## Crear y editar contadores

- **+ Nuevo** crea un contador. El engranaje (⚙) de cada uno abre su editor.
- Puedes cambiar el nombre, el emoji, el valor, la espera entre sumas, la meta y el comando.
- Con espera 0 se puede sumar sin parar. Con meta 0 no se ve la barra de progreso.
- `!resumen`, `!nuevapeli`, `!recuperarpeli` y `!tema` están reservados: ningún contador puede usarlos.
- Para dejar de usar un contador sin borrarlo, desmárcalo en **Contadores que vas a usar**. Los que crees tú salen en el grupo **Propios del canal**.

## Manejarlo sin chat

En Avanzado cada contador tiene botones **+1**, **−** y **Mostrar**. También están **Ocultar todo** y **Deshacer**. Recuerda que los ajustes se ven en la emisión.

## Cambio de película

- **Mostrar resumen** cierra los ajustes y enseña los contadores que han sumado algo, de mayor a menor. Con más de diez solo salen el emoji y el número, para que quepan.
- **Nueva película** pone todo a cero, vacía el historial y quita las esperas. Conserva los contadores, el aspecto y el canal.
- **Recuperar la anterior** devuelve los números de la película anterior y guarda a cambio los que hubiera. Solo se guarda una película, también si cierras OBS.
- **Copiar resumen**, en el historial, da los resultados en texto.

## Fondo

- **Tarjeta** (en Aspecto): con fondo, semitransparente o solo texto.
- **Fondo de la fuente** (en Avanzado → Apariencia y visibilidad): déjalo en Transparente. Chroma verde solo sirve si vas a usar un filtro de croma en OBS.

## Copias y presets

- **Exportar JSON** muestra una copia de todo para descargarla o copiarla. Si el botón de copiar no funciona en OBS, usa Ctrl + C.
- **Importar preset** carga un archivo y **Pegar preset JSON** permite pegar el texto. Los dos reemplazan lo que tengas y piden confirmación.
- El botón **Cargar los de serie** cambia tus contadores por los 22 de la guía y pone todo a cero. También están en [un archivo](../extras/preset-cine-series.json).

Los datos se guardan dentro de OBS, en ese ordenador. Si abres `index.html` en Chrome verás un contador distinto, con sus propios números. Si mueves el archivo de carpeta, haz antes una copia con Exportar JSON.

## Para quien toque el código

Todo está en `index.html`, sin dependencias ni compilación.

| Dirección | Qué muestra |
| --- | --- |
| Archivo local en OBS | El contador, con los ajustes al hacer clic |
| `index.html?mode=panel` | El panel de control completo en un navegador |
| `index.html?mode=obs` | Solo el contador, para usarlo desde una web |

El panel completo permite, de forma opcional, sincronizar varios dispositivos con Firebase. Las instrucciones y las reglas de permisos están dentro del panel, en Control remoto.

Referencia de OBS: [fuente Navegador](https://obsproject.com/kb/browser-source).
