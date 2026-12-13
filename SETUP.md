# Configuración de publicación

En el repositorio privado `jackfrost150223-source/REMOTE-X`, abre Settings → Secrets and variables → Actions → New repository secret.

Crear estos secretos:

- `REMOTE_X_DISTRIBUTION_TOKEN`: fine-grained personal access token con acceso únicamente al repositorio público `REMOTE-X-distribution` y permiso Contents: Read and write.
- `ANDROID_KEYSTORE_BASE64`: contenido del keystore de firma codificado en Base64.
- `ANDROID_KEYSTORE_PASSWORD`: contraseña del keystore.
- `ANDROID_KEY_ALIAS`: alias de la clave.
- `ANDROID_KEY_PASSWORD`: contraseña de la clave.

No publiques el keystore ni sus contraseñas en el repositorio ni en el chat. Conserva una copia segura: perder la clave impide actualizar las instalaciones existentes con una APK firmada por otra clave.

Cuando falten secretos, el workflow seguirá generando el artefacto de prueba debug de 14 días, pero no publicará una versión distribuible.
