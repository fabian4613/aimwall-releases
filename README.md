# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 10 segundos mientras esté abierto (cada 30 minutos en versiones anteriores a 3.8.9.0). Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.9.0` |
| Release | [`v3.8.9.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.9.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6713856` bytes |
| SHA-256 | `06d2c01b8c1d27d7f2b39859e3905185a67d0d8f73fb1be45b57cf91f0c866b8` |
| Publicado (UTC) | `2026-12-26T22:13:17Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.9.0

- El actualizador público consulta una versión nueva **cada 10 segundos** mientras AIMWALL está abierto. Antes lo hacía cada 30 minutos. La comprobación al iniciar y el botón **Buscar actualización** se mantienen.
- El texto de Compatibilidad ahora explica que AIMWALL comprueba cada 10 segundos, descarga y verifica las actualizaciones automáticamente.
- Pequeña corrección de texto: si Vuelo y Speed están activos, Speed informa «En pausa: Vuelo tiene prioridad mientras esté activado» en lugar de afirmar que el usuario está volando.
- **Prueba real:** la ventana desplegada 3.8.8.0 detectó la 3.8.9.0, descargó y verificó el paquete, mostró «AIMWALL 3.8.9.0 está listo» y, al pulsar «Reiniciar ahora», reemplazó su EXE y abrió AIMWALL 3.8.9.0. El paquete pendiente quedó vacío y el proceso nuevo informó «AIMWALL 3.8.9.0 está al día».
- InterfaceTests: 1135 comprobaciones; FeatureStatus: 208; QA local: 37/37 suites. Incluye las correcciones de detección y movimiento de 3.8.5.0 a 3.8.8.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
