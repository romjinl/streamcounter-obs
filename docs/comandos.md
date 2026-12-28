# Comandos del chat

[← Volver a la guía](../README.md)

Solo funcionan si los escribe el streamer o un moderador.

## Generales

| Comando | Qué hace |
| --- | --- |
| `!resumen` | Enseña los totales de la película durante 20 segundos. Si se repite, los quita. |
| `!nuevapeli` | Pone todos los contadores a cero. |
| `!recuperarpeli` | Devuelve los números de la película anterior. |
| `!tema` | Pasa al siguiente tema de color. |
| `!tema cyan` | Elige un tema: `violet`, `cyan`, `minimal` o `amber`. También `violeta`, `cian`, `blanco` o `ámbar`. |

## Contadores

El comando solo suma 1. Con `-1` detrás resta 1, por ejemplo `!muerte -1`.

La espera es el tiempo que ese contador tarda en admitir otra suma. No afecta a los demás.

| Grupo | Contador | Comando | Espera |
| --- | --- | --- | --- |
| Básicos | 💀 Muerte | `!muerte` | 15 s |
| Básicos | 😱 Susto | `!susto` | 10 s |
| Básicos | 🤦 Decisión estúpida | `!estupida` | 15 s |
| Básicos | 💋 Beso | `!beso` | 10 s |
| Básicos | 😭 Alguien llora | `!llanto` | 10 s |
| Básicos | 🔀 Giro de guion | `!giro` | 20 s |
| Terror | 📵 No hay cobertura | `!sinred` | 20 s |
| Terror | 🏃 Se cae huyendo | `!caida` | 15 s |
| Terror | 🐈 Gato falso susto | `!gato` | 20 s |
| Terror | 💡 Se va la luz | `!apagon` | 15 s |
| Terror | 🚪 Puerta que se abre sola | `!puerta` | 15 s |
| Terror | 👹 Aparece el monstruo | `!monstruo` | 15 s |
| Acción | 🔫 Disparo | `!disparo` | 10 s |
| Acción | 💥 Explosión | `!explosion` | 15 s |
| Acción | 🥊 Pelea | `!pelea` | 15 s |
| Acción | 🚗 Persecución | `!persecucion` | 15 s |
| Acción | 🙃 Plan que sale mal | `!planfallido` | 15 s |
| Drama | ❤️ Declaración de amor | `!amor` | 15 s |
| Drama | 💔 Ruptura | `!ruptura` | 15 s |
| Drama | 🗡️ Traición | `!traicion` | 15 s |
| Drama | 🤥 Mentira | `!mentira` | 10 s |
| Drama | ⏪ Flashback | `!flashback` | 15 s |

`!fantasma` y `!zombi` también suman a Aparece el monstruo.

Los comandos y las esperas se pueden cambiar en los ajustes, así que en tu OBS pueden ser distintos. Cómo hacerlo está en la [guía avanzada](guia-avanzada.md#crear-y-editar-contadores).
