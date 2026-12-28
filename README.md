# StreamCounter para OBS

Un contador para ver películas en Twitch: muertes, sustos, besos y lo que quieras contar. Los moderadores escriben `!muerte` en el chat, el contador aparece en pantalla y se apaga solo a los pocos segundos.

![El contador de muertes sobre la emisión](docs/img/contador.png)

**Solo necesitas un archivo: [descargar index.html](https://github.com/romjinl/streamcounter-obs/blob/main/index.html).** En esa página, pulsa el botón de descarga (⤓, arriba a la derecha del código). El resto de archivos de este repositorio no hacen falta.

- [Instalar](#instalar-una-sola-vez)
- [Usarlo en directo](#usarlo-en-directo)
- [Los contadores](#los-contadores)
- [Actualizar](#actualizar)
- [Si algo falla](#si-algo-falla)

## Instalar (una sola vez)

1. Descarga [index.html](https://github.com/romjinl/streamcounter-obs/blob/main/index.html) y guárdalo en una carpeta que no vayas a mover, por ejemplo `Documentos/StreamCounter`.
2. En OBS, añade una fuente **Navegador**.
3. Marca **Archivo local**, pulsa **Examinar** y elige `index.html`.
4. Pon **Ancho** 600 y **Alto** 240.
5. Deja sin marcar **Apagar fuente cuando no sea visible** y **Actualizar el navegador cuando la escena se active**. Pulsa Aceptar.
6. Clic derecho en la fuente → **Interactuar**. En la ventana que se abre, haz clic en **Haz clic aquí para abrir los ajustes**.
7. En **Chat de Twitch**, escribe el nombre del canal y pulsa **Conectar / reconectar**. Debe poner «Conectado».
8. Pulsa **Cerrar ajustes**.

Para comprobarlo, escribe `!muerte` en el chat del canal. El contador debe aparecer y apagarse a los 8 segundos. Entre un aviso y otro no se ve nada: es lo normal.

La próxima vez que abras OBS se conecta solo.

> [!WARNING]
> Los ajustes también se ven en la emisión. Ábrelos antes de empezar o con otra escena puesta.

## Usarlo en directo

Todo se hace desde el chat. Solo hace caso al streamer y a los moderadores.

| Escribe | Qué pasa |
| --- | --- |
| `!muerte` | Suma 1 muerte |
| `!muerte -1` | Resta 1, para corregir |
| `!resumen` | Enseña los totales de la película durante 20 segundos |
| `!nuevapeli` | Pone todo a cero para la siguiente película |
| `!recuperarpeli` | Devuelve los números de la película anterior |
| `!tema` | Cambia el color del contador |

Cada contador tiene su comando, por ejemplo `!susto` o `!beso`. Aquí está la [lista completa](#los-contadores).

**Al acabar la película:** primero `!resumen` y después `!nuevapeli`.

![Resumen con los totales de la película](docs/img/resumen.png)

Cada contador tiene su propia espera de unos segundos, para que dos moderadores no cuenten la misma muerte dos veces. Mientras tanto, los demás contadores siguen funcionando.

### Cambiar el aspecto

Clic derecho en la fuente → **Interactuar**. Mueve el ratón por esa ventana y haz clic en **Haz clic aquí para abrir los ajustes**. Todo se cambia con el ratón: el tema, si se ve la tarjeta de fondo y cuánto tiempo se queda en pantalla. Más abajo eliges qué grupos de contadores usas.

![Ajustes de aspecto](docs/img/ajustes.png)

## Los contadores

Son 22, en cuatro grupos. En los ajustes, un clic en el nombre del grupo lo activa o lo quita entero, según la película.

**Básicos**

- 💀 Muerte: `!muerte`
- 😱 Susto: `!susto`
- 🤦 Decisión estúpida: `!estupida`
- 💋 Beso: `!beso`
- 😭 Alguien llora: `!llanto`
- 🔀 Giro de guion: `!giro`

**Terror**

- 📵 No hay cobertura: `!sinred`
- 🏃 Se cae huyendo: `!caida`
- 🐈 Gato falso susto: `!gato`
- 💡 Se va la luz: `!apagon`
- 🚪 Puerta que se abre sola: `!puerta`
- 👹 Aparece el monstruo: `!monstruo`

**Acción**

- 🔫 Disparo: `!disparo`
- 💥 Explosión: `!explosion`
- 🥊 Pelea: `!pelea`
- 🚗 Persecución: `!persecucion`
- 🙃 Plan que sale mal: `!planfallido`

**Drama**

- ❤️ Declaración de amor: `!amor`
- 💔 Ruptura: `!ruptura`
- 🗡️ Traición: `!traicion`
- 🤥 Mentira: `!mentira`
- ⏪ Flashback: `!flashback`

**Bromas del canal**

- Faltan tres, que elegirá el canal.

## Actualizar

Tus contadores, números y ajustes se conservan. Si vienes de la lista antigua de 30, los que ya no se usan pasan al grupo **Antiguos**, desmarcados si estaban a cero; márcalos si quieres seguir con alguno.

1. Descarga otra vez [index.html](https://github.com/romjinl/streamcounter-obs/blob/main/index.html).
2. Guárdalo encima del anterior, en la misma carpeta y con el mismo nombre. Si se llama `index (1).html` o `index.html.txt`, cámbiale el nombre a `index.html`.
3. En OBS, doble clic en la fuente y pulsa **Actualizar la caché de la página actual**.
4. Escribe `!muerte` en el chat para comprobar que funciona.

## Si algo falla

| Qué pasa | Qué hacer |
| --- | --- |
| No se ve nada | Es lo normal entre avisos. Escribe `!muerte` en el chat. |
| `!muerte` no hace nada | Mira en los ajustes si el chat pone «Conectado» y si el canal está bien escrito. Quien escribe debe ser el streamer o moderador. |
| La segunda suma no cuenta | Ese contador está en espera. Prueba pasados unos segundos. |
| Sale un rectángulo negro | Tienes la versión antigua. Sigue los pasos de [Actualizar](#actualizar). |
| La ventana Interactuar sale vacía | Mueve el ratón por dentro: aparece el botón de los ajustes. Si no aparece, abre las propiedades de la fuente, comprueba que **Archivo local** apunta al `index.html` nuevo y pulsa **Actualizar la caché de la página actual**. |
| El contador no se apaga | En los ajustes, en Aspecto, elige 8 s en lugar de «Siempre visible». |
| Puse todo a cero sin querer | Escribe `!recuperarpeli`. |

¿Quieres crear contadores, cambiar comandos o guardar una copia? Está en la [guía avanzada](docs/guia-avanzada.md).
