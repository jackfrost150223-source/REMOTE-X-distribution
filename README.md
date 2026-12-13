# REMOTE-X Distribution

Repositorio público destinado exclusivamente a distribuir versiones instalables de REMOTE X.

- `latest.json`: metadatos de la versión disponible.
- `REMOTE-X.apk`: APK publicado por GitHub Actions desde el repositorio privado de código.

El repositorio de código permanece privado.

La publicación automática requiere configurar en el repositorio privado los secretos indicados en `SETUP.md`. No se publica una APK hasta que esté configurada una firma Android persistente: Android solo permite actualizar una instalación si la nueva APK está firmada con la misma clave.
