# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 10 segundos mientras esté abierto (cada 30 minutos en versiones anteriores a 3.8.9.0). Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Cuando está lista, avisa dentro de AIMWALL con la opción de reiniciar ahora o dejarlo para más tarde. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.

## Versión estable publicada

| Dato | Valor |
| --- | --- |
| Versión | `3.8.10.0` |
| Release | [`v3.8.10.0`](https://github.com/fabian4613/aimwall-releases/releases/tag/v3.8.10.0) |
| Archivo | `AIMWALL.exe` |
| Tamaño | `6713856` bytes |
| SHA-256 | `cfbc10f5a767989d6b28c9ef338156d7ebfee480231001352f10107bcc2ea6b3` |
| Publicado (UTC) | `2026-12-26T22:23:53Z` |

`stable.json` es la fuente firmada de la versión vigente. Las versiones 3.06 y anteriores no incluyen el autoactualizador: sus usuarios deben recibir una única vez el ejecutable 3.7.2.0 o posterior. A partir de entonces las actualizaciones se descargan, verifican e instalan automáticamente al reabrir AIMWALL o pulsar «Reiniciar AIMWALL».

## Notas de 3.8.10.0

- Cambio pequeño de texto: cuando AIMWALL está al día, Compatibilidad ahora indica que la versión se vuelve a comprobar automáticamente **cada 10 segundos**. El intervalo se comparte en una sola constante.
- **Prueba automática real:** la 3.8.9.0 detectó sola la 3.8.10.0 cuando GitHub publicó el manifiesto, descargó y verificó el paquete y abrió por sí misma la ventana **Actualización importante** con «AIMWALL 3.8.10.0 está listo». Al pulsar «Reiniciar ahora», AIMWALL se reinició en 3.8.10.0 y vació el paquete pendiente.
- La ventana de reinicio está disponible desde 3.8.3.0. Las versiones 3.8.9.0 o posteriores consultan cada 10 segundos; las anteriores consultan cada 30 minutos (pueden usar **Buscar actualización** para forzarla). GitHub Raw puede tardar unos minutos en servir un manifiesto recién publicado.
- QA local: 37/37 suites; InterfaceTests: 1135 comprobaciones; FeatureStatus: 208. Incluye las correcciones de detección y movimiento de 3.8.5.0 a 3.8.9.0.
- Los clientes de 3.7.2.0 o posteriores reciben esta versión por el canal automático firmado; no hace falta reinstalar a mano.
