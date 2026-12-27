# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 10 segundos mientras esté abierto (cada 30 minutos en versiones anteriores a 3.8.9.0). Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.13.0` |
| Release | [`v3.8.13.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.13.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6715392` bytes |
| SHA-256 | `f53075bc00289c3fc80d3f515af2735033cae857f696044c2762b7cf1f4c67a4` |
| Publicado (UTC) | `2026-12-27T03:35:36Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.13.0

- **Más reacción:** la velocidad máxima de la mira responde al doble (60/s en el nivel 10, antes 30/s), manteniendo la progresión de los niveles bajos.
- **No soltar al rival cercano:** el objetivo se conserva dentro de un margen de 1,8 veces el círculo (185 px con radio 103), en lugar de radio + 24 px. Si sale de ese margen o desaparece de la lectura, vuelve a recuperar o buscar.
- **Cambio de rival:** si hay un candidato claramente más cercano dentro del círculo, o el usuario apunta directo a otro cuerpo, el Aimbot cambia tras 32 ms sostenidos. Un cruce breve no quita el bloqueo.
- **Prueba real en partida:** con Aimbot en velocidad 10, círculo 145 y anticipación 0 ms, 60 s de movimiento, deslizamiento y cambios de rival. Excluyendo las primeras 40 muestras de cada tramo, el error de seguimiento quedó en 9,7 px de media, 5,9 de mediana, 23,3 de p90 y 30,4 de p95; 94,6 % de las muestras a 30 px o menos y 0,2 % sobre 60 px. Los tramos sin objetivo tras perderlo bajaron de 20 tramos/1206 muestras a 4/109. Son comparaciones reales no controladas y no confirman impactos.
- **Pruebas:** QA local 37/37 suites; SteadyAim 72.275 (54 escenarios de objetivo móvil y 6 de tiempo de reacción), AimRegression 176, CombatAim 288, RecoilRecovery 5772. Incluye todo lo de 3.8.12.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
