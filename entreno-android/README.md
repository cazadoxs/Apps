# Plan de entreno · Android

App Android (WebView) que empaqueta `../entreno/index.html`. Funciona sin conexión y sincroniza
con un archivo `entreno/sesiones.json` de un repositorio privado de GitHub (botón «Sincronizar»).

- APK listo para instalar: `release/PlanDeEntreno.apk`
- Compilar: `ANDROID_HOME=/ruta/sdk gradle assembleRelease` (copia la app web automáticamente).
- Firma: crea `keystore.properties` (storeFile, storePassword, keyAlias, keyPassword). Sin él se firma con la clave de depuración.
