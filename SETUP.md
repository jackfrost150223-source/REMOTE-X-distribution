# Configuración de publicación de REMOTE X

La compilación y la firma Android se preparan automáticamente desde el workflow del repositorio privado.

Solo queda una autorización para publicar el APK en este repositorio público:

1. En el repositorio privado `jackfrost150223-source/REMOTE-X`, abre **Settings → Secrets and variables → Actions**.
2. Crea un único secreto llamado `REMOTE_X_DISTRIBUTION_TOKEN`.
3. El token debe tener acceso al repositorio `REMOTE-X-distribution` y permiso **Contents: Read and write**.

No hace falta cargar keystores ni contraseñas de firma. El workflow crea una clave de firma la primera vez y la conserva como un asset de una release privada del repositorio de código. No borres la release privada `remote-x-signing-key`: se necesita para que las futuras APK actualicen las instalaciones existentes.

Si el secreto de publicación todavía no está configurado, el workflow igualmente compila y entrega la APK firmada como artefacto de GitHub Actions, pero no la copia al repositorio público ni activa el aviso de actualización.
