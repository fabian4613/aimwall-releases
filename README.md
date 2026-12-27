# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 10 segundos mientras esté abierto (cada 30 minutos en versiones anteriores a 3.8.9.0). Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.11.0` |
| Release | [`v3.8.11.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.11.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6714368` bytes |
| SHA-256 | `2e47f0f8fad8005fbfbdecffa0c3a729acaf8f2368f52bdfe22f06c37082ea6e` |
| Publicado (UTC) | `2026-12-27T02:41:33Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.11.0

- **Aimbot:** al mantener el botón derecho y apuntar directo al cuerpo de un jugador, ahora lo selecciona aunque la parte configurada (por ejemplo, la cabeza) quede fuera del círculo. El círculo sigue buscando objetivos cercanos cuando la mira no está sobre un cuerpo.
- **Cambio de objetivo:** si el objetivo anterior deja de estar disponible, el jugador apuntado o el más cercano dentro del círculo se elige de inmediato. Se eliminó la pausa de 250 ms sin selección. El objetivo vigente conserva la preferencia mientras siga siendo válido.
- **Tribus con Zonas visibles:** la parte preferida visible se resuelve aunque quede fuera del círculo cuando el cuerpo está bajo la mira. Se conservan las comprobaciones de mapa, visibilidad, equipo, alcance y exclusiones.
- **Pruebas:** QA local 37/37 suites; AimRegression 169 comprobaciones (108 simulaciones de seguimiento); CombatAim 288. Sin entrada real al juego.
- Incluye todas las funciones y correcciones de 3.8.10.0 y anteriores.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
