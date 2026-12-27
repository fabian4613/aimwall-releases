# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 10 segundos mientras esté abierto (cada 30 minutos en versiones anteriores a 3.8.9.0). Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.12.0` |
| Release | [`v3.8.12.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.12.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6714880` bytes |
| SHA-256 | `cb747864cc3f2c123009f6f4f8c61f196e85609b7eadff8e065c61510ab473c9` |
| Publicado (UTC) | `2026-12-27T03:08:00Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.12.0

- **Seguimiento en movimiento:** el Aimbot estima el avance del objetivo entre muestras y lo suma como feedforward, proporcional a la velocidad de la mira. Corrige el atraso con rivales cercanos que se mueven rápido, también mientras el usuario se desplaza o se desliza. No aumenta la ganancia con el objetivo quieto ni requiere activar «Anticipación de movimiento».
- **Prueba real en partida:** dos grabaciones de 60 s, antes y después, con Aimbot en velocidad 10 y círculo 103. Excluyendo las primeras 40 muestras de cada tramo, el error medio de seguimiento bajó de 32,1 a 21,4 px; la mediana de 27,4 a 14,6; el percentil 90 de 63,3 a 40,0; los errores de 30 px o menos subieron de 52,2 % a 81,6 % y los mayores de 60 px bajaron de 14,9 % a 4,5 %. Es una comparación real no controlada y no confirma impactos.
- **Selección:** apuntar directo al cuerpo elige al jugador aunque la parte configurada quede fuera del círculo. Al caer el objetivo se elige en la misma muestra, sin pausa de 250 ms. Si la mira se mantiene 32 ms sobre otro cuerpo, el Aimbot cambia a ese objetivo; un cruce breve no le quita el bloqueo.
- **Recuperación de retroceso:** se recalibró su respuesta para seguir mejorando el pico y el error junto con el nuevo seguimiento.
- **Pruebas:** QA local 37/37 suites; SteadyAim 72.269 comprobaciones (54 escenarios nuevos de objetivo móvil), RecoilRecovery 5.772, AimRegression 171, CombatAim 288. Incluye todo lo de 3.8.11.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
