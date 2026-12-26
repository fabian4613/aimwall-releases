# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 30 minutos mientras esté abierto. Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.1.0` |
| Release | [`v3.8.1.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.1.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6690816` bytes |
| SHA-256 | `403df65fe4d57fa5e9b6f69a829815f7b1946a8d3d1d10e67dcbeea296591d95` |
| Publicado (UTC) | `2026-12-26T07:43:00Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.1.0

- Wall / ESP vuelve a detectar y dibujar jugadores en Roblox `0.751.0.7511605`, cuya opacidad interna de BasePart usa escala normalizada.
- Fly y Speed Boost quedan habilitados para esa compilación con los offsets internos de movimiento confirmados en vivo y la variante desplazada del cuerpo físico.
- Los clientes de 3.7.2.0 reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
- La 3.8.1.0 reemplaza a la 3.8.0.0: corrige la comprobación de vigencia que hacía que un enlace ya autorizado se considerara vencido. Fly permanece activo y Speed se habilita al soltarlo.
