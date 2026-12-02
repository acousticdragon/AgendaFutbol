# Agenda Links - App Android desde HTML + GitHub

## Cómo generar el APK en GitHub
1. Creá un repositorio nuevo en GitHub y subí todo el contenido de esta carpeta (asegurate de incluir la carpeta oculta `.github`).
2. Entrá a la pestaña **Actions** de tu repositorio en GitHub.
3. Esperá a que termine el workflow **Compilar APK Android** (o ejecutalo manualmente con **Run workflow**).
4. Al finalizar, bajá el archivo `app-debug` en la sección **Artifacts**, descomprimilo e instalá `app-debug.apk` en tu Android.
