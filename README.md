# AIMWALL · Actualizaciones firmadas

Este repositorio publica únicamente el canal oficial de actualizaciones del ejecutable de AIMWALL y su clave pública de verificación.

- `stable.json`: manifiesto firmado con RSA-SHA256 (RSA-3072) que anuncia la última versión estable, su tamaño, su SHA-256 y la URL HTTPS del ejecutable dentro de las Releases de este repositorio.
- `app-update-public.xml`: clave pública que lleva incrustada la aplicación para verificar el manifiesto. La clave privada nunca se publica ni se sube a GitHub.

Los ejecutables se distribuyen como assets de [Releases](https://github.com/fabian4613/aimwall-releases/releases). AIMWALL comprueba `stable.json` automáticamente al abrirse y cada 30 minutos mientras esté abierto. Si hay una versión más nueva, la descarga en segundo plano, verifica firma, tamaño y SHA-256, y la deja pendiente. Al volver a abrir AIMWALL (o pulsar «Reiniciar AIMWALL») la versión nueva reemplaza automáticamente a la anterior y arranca. Los ajustes locales se conservan.

El código fuente de AIMWALL no forma parte de este repositorio. No contiene claves privadas ni datos de usuarios.
