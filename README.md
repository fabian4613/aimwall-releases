# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 30 minutos mientras esté abierto. Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.8.0` |
| Release | [`v3.8.8.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.8.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6713856` bytes |
| SHA-256 | `21f869ac2dff3cec76dbdfc5b542e4a4617c2dcdb68c4c5753c60376a7df1cae` |
| Publicado (UTC) | `2026-12-26T21:57:44Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.8.0

- Corrige **Wall / ESP**, **Aimbot** y **Triggerbot** en **THE BLEAK** y en juegos con trajes visibles. Cuando el personaje original está oculto, AIMWALL detecta el cuerpo visible en `Model\SuitShell` sin confundir accesorios como Cups.
- En THE BLEAK se reconocieron **8 jugadores** y **7 en pantalla** durante la verificación; el estado «No compatible» desapareció al aparecer los jugadores detectados.
- Se añadieron 16 comprobaciones de detección con memoria sintética (AutoDetection: 38). La QA local pasó 37/37 suites e InterfaceTests mantuvo 1134 comprobaciones.
- Incluye la tarjeta **Estado de funciones** de 3.8.7.0 y las correcciones de detección y Vuelo/Speed R6 de 3.8.5.0 y 3.8.6.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
