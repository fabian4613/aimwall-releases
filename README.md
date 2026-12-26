# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 30 minutos mientras esté abierto. Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.6.0` |
| Release | [`v3.8.6.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.6.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6699008` bytes |
| SHA-256 | `cd4f61c4c051e521e72a575d63bd37b91ecb05b1f55b9f7dc6d8171f25bab801` |
| Publicado (UTC) | `2026-12-26T09:37:56Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.6.0

- Corrige **Vuelo** y **Speed** en personajes R6 como los de Argentinality. En estos cuerpos `Humanoid.HumanoidRootPart` puede quedar vacío y `Model.PrimaryPart` apunta a Head, no a la raíz física; AIMWALL ahora reconoce la raíz correcta y enlaza el cuerpo para Roblox `0.751.0.7511605`.
- Mantiene los controles de seguridad del personaje y no cambia las builds anteriores.
- Se añadieron 10 comprobaciones R6 a FlightPhysics (311 en total). La QA local pasó 36/36 suites e InterfaceTests mantuvo 1055 comprobaciones.
- Incluye el arreglo de detección de jugadores de 3.8.5.0 y el diseño y las mejoras anteriores.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
