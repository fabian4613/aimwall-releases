# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 30 minutos mientras esté abierto. Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.4.0` |
| Release | [`v3.8.4.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.4.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6699008` bytes |
| SHA-256 | `67803c41cc469f08e6295723c25db4495377b30e0a4e227c3ee5fac72db035d0` |
| Publicado (UTC) | `2026-12-26T08:29:04Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.4.0

- Diseño renovado en todo AIMWALL: títulos más claros, tarjetas y bordes más suaves, controles agrupados, etiquetas en español llano y navegación en Funciones, Configuración y Ayuda y estado.
- En ventanas angostas los ajustes usan todo el ancho; el resumen de sesión, plugins y compatibilidad se abre a demanda con «Ver sesión».
- El estado de compatibilidad se muestra con lenguaje simple, colores y números de versión legibles. Los identificadores técnicos quedan plegados en «Detalles técnicos».
- La barra superior y el título muestran la versión completa, por ejemplo `3.8.4.0`.
- Si hay una actualización descargada y verificada, la franja de Compatibilidad muestra el botón «Reiniciar AIMWALL» y se abre un aviso modal con «Reiniciar ahora» o «Más tarde». El aviso aparece una sola vez por versión y sesión y nunca reinicia sin confirmación.
- Incluye las correcciones de 3.8.1.0 a 3.8.3.0 para Wall / ESP, Fly y Speed Boost en Roblox `0.751.0.7511605`, y las mejoras de compatibilidad y reinicio publicadas en esas versiones.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
