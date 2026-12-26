# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 30 minutos mientras esté abierto. Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.5.0` |
| Release | [`v3.8.5.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.5.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6699008` bytes |
| SHA-256 | `c70c00d1f9835aad59d7029a0d693e1ce1418650ea785abe2e92cba8f69303dd` |
| Publicado (UTC) | `2026-12-26T09:26:51Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.5.0

- Corrige la detección de jugadores remotos que impedía que Wall / ESP funcionara en Argentinality y en otros juegos de Roblox `0.751.0.7511605`. En esta build `BasePart.Transparency` vale 0 en las piezas opacas y 1 en las invisibles; la lectura correcta restaura los cuerpos, las siluetas y el contador de jugadores.
- Conserva el perfil aprendido del juego: no hace falta reinstalar ni volver a ajustar los controles.
- Se añadieron 22 comprobaciones de detección automática con memoria sintética. La QA local pasó 36/36 suites e InterfaceTests mantuvo 1055 comprobaciones.
- Incluye el diseño renovado y las mejoras de compatibilidad y reinicio de 3.8.4.0 y versiones anteriores.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
