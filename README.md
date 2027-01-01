# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 10 segundos mientras esté abierto (cada 30 minutos en versiones anteriores a 3.8.9.0). Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.18.0` |
| Release | [`v3.8.18.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.18.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6717952` bytes |
| SHA-256 | `0d6b9873f9f61bd6ce247dc92e7f1a6c3d41bb3a53818b078caeb62bdc2c1118` |
| Publicado (UTC) | `2027-01-01T07:17:35Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.18.0

- **Reemplaza a 3.8.17.0** y habilita **Speed** en Roblox 0.751.0.7511608.
- **Mismo cuerpo físico medido:** Speed escribe los componentes horizontal X/Z del vector de velocidad física en `body+172` del cuerpo externo de `Primitive+320`; ya no depende de la calibración de interfaz que se cancelaba.
- **Vuelo** sigue cubierto por la misma medición verificada en vivo.
- **Pruebas:** QA local 37/37 suites; MovementCompatibility 152.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.

## Notas de 3.8.17.0

- **Reemplaza a 3.8.16.0** y corrige Vuelo en Roblox 0.751.0.7511608.
- **Cuerpo físico correcto:** el enlace usa el cuerpo externo de `Primitive+320` y escribe su velocidad primaria en `+172`; las copias inline de `Primitive` sólo reflejan el estado y la física las ignora.
- **Vuelo habilitado por medición en vivo:** pulsos continuos cada 8 ms en `body+172` levantaron al personaje en la partida. Vuelo queda cubierto por esa verificación sin depender de la comprobación de interfaz; en 3.8.17.0 Speed todavía requería calibración local (habilitado en 3.8.18.0).
- **Calibración más tolerante:** antes de cada pulso espera una ventana quieta en lugar de cancelar por teclas sostenidas o movimiento previo.
- **Pruebas:** QA local 37/37 suites; FlightPhysics 316; MovementCompatibility 152; MovementCalibrationTrial 4013; incluye todo lo de 3.8.16.0 y 3.8.14.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.

## Notas de 3.8.16.0

- **Reemplaza a 3.8.15.0** y corrige Vuelo y Speed en Roblox 0.751.0.7511608.
- **Layout inline:** el enlace reconoce las dos copias de posición/velocidad dentro de `Primitive` (0xD4/0x11C y 0xE0/0x128) que usa el cliente actual, además de los layouts anteriores.
- **Anclaje:** la máscara de anclaje de 0.751.0.7511608 es 2, medida en vivo; el bit 0 que variaba en personajes activos ya no bloquea el enlace.
- **Pruebas:** QA local 37/37 suites; FlightPhysics 316 (5 nuevas de layout adaptativo e inline); incluye todo lo de 3.8.15.0 y 3.8.14.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.

## Notas de 3.8.15.0

- **Vuelo y Speed en Roblox 0.751.0.7511608:** el catálogo firmado incorpora los campos internos de movimiento y la app completa el perfil para calibrar Vuelo y Speed en la build nueva.
- **Layout del cuerpo adaptativo:** el enlace valida el layout desplazado de 0.751.0.7511605/0.751.0.7511608 y el layout anterior usando las copias reales del cuerpo; no autoriza builds sin calibrar.
- **Pruebas:** QA local 37/37 suites; FlightPhysics 314 (3 nuevas de layout adaptativo); incluye todo lo de 3.8.14.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.

## Notas de 3.8.14.0

- **ESP / Wall pegado al jugador:** las siluetas, marcas y etiquetas ahora se reproyectan con la matriz de cámara vigente justo antes de pintar. El overlay usa un temporizador propio de 1 ms con prioridad de dibujo y sólo repinta si llegó una lectura nueva o cambió la cámara.
- **Compensación de presentación:** extrapola 6 ms de giro de cámara con la velocidad entre las dos últimas matrices crudas. Se probó en la partida real girando rápido la mira con ESP activo y el usuario confirmó que las marcas ahora quedan pegadas.
- **Sin cambios de juego:** no se modificaron Aimbot, Triggerbot, exclusiones, colores, salud, etiquetas ni el formato del actualizador.
- **Pruebas:** QA local 37/37 suites; RuntimeEngine 1099 (3 nuevas de proyección tardía), Interface 1135; incluye todo lo de 3.8.13.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
