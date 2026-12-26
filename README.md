# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 30 minutos mientras esté abierto. Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.7.0` |
| Release | [`v3.8.7.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.7.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6711808` bytes |
| SHA-256 | `d8ca31d8a3dc189f0fab7c8c188e9200fe22d5a5c1a3678ed3151e4ae1b86159` |
| Publicado (UTC) | `2026-12-26T09:54:13Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.7.0

- Nueva tarjeta **Estado de funciones** en la barra lateral: muestra si **Aimbot**, **ESP / Wall**, **Triggerbot**, **Vuelo** y **Speed** están apagados, listos, activos, en pausa, preparando, no compatibles o con error, y explica el motivo.
- El estado es honesto con lo observado: Speed solo figura como **Activo** cuando confirma el avance; si el juego tiene jugadores pero no se reconocen los personajes, se avisa en lugar de mostrar «Todo listo».
- La comprobación de movimiento avisa si el personaje no se puede reconocer durante más de 1,5 segundos y se reanuda automáticamente cuando aparece.
- No cambia teclas, valores por defecto ni offsets. Se añadieron 206 comprobaciones de estado y 79 de interfaz (InterfaceTests: 1134); la QA local pasa 37/37 suites.
- Incluye las correcciones de detección de jugadores y de Vuelo/Speed R6 de 3.8.5.0 y 3.8.6.0, además del diseño y las mejoras anteriores.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
