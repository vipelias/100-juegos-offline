# 100 Juegos Offline

Aplicación Android de minijuegos que funciona sin conexión. No solicita permiso de Internet.

## Crear el APK en GitHub
1. Crea un repositorio llamado `100-juegos-offline`.
2. Sube todos los archivos de esta carpeta a la raíz del repositorio.
3. Abre **Actions** y ejecuta **Construir APK** (o espera al primer push).
4. En la ejecución terminada, descarga el artefacto `100-juegos-offline-apk`.
5. Dentro encontrarás `app-debug.apk`. Instálalo en Android.

## Desarrollo
- Interfaz y juegos: `app/src/main/assets/index.html`
- Aplicación Android: `app/src/main/java/com/elias/juegosoffline/MainActivity.java`
- Compilación automática: `.github/workflows/build-apk.yml`

Los 100 títulos son 10 tipos de minijuego con 10 niveles/variantes cada uno. Los récords se guardan localmente en el dispositivo.
