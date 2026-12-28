# Cómo generar e instalar tu APK en el Redmi 15C

Este proyecto empaqueta tu app **20 Min Al Día** (`www/index.html`, con las 10 imágenes ya integradas) usando **Capacitor Android**.

## Opción 1: Generar el APK en la nube con GitHub Actions (sin instalar Android Studio)

1. Crea un repositorio nuevo en GitHub (por ejemplo `rutina-20min-app`).
2. Sube **todos los archivos** de esta carpeta (incluyendo la carpeta oculta `.github/workflows/build-apk.yml`).
3. En GitHub, entra a la pestaña **Actions** → selecciona **Compilar APK Android** → pulsa **Run workflow** (o haz push a `main` para que arranque solo).
4. Espera ~3–4 minutos a que aparezca el check verde.
5. Entra a la ejecución terminada y baja al apartado **Artifacts** → descarga **`rutina-20min-apk`**. Dentro viene el archivo **`app-debug.apk`**.

## Opción 2: Compilarlo en tu PC (con Node.js y Android Studio)

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
El archivo generado quedará en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Cómo instalar el APK en tu Redmi 15C (HyperOS / Android)

1. Pasa el archivo **`app-debug.apk`** a la carpeta **Descargas** de tu Redmi 15C (o descárgalo directo desde el navegador de tu celular).
2. Abre la app **Archivos** (o *Administrador de archivos*) → **Descargas** → toca **`app-debug.apk`**.
3. Si te muestra un aviso de seguridad por app desconocida:
   - Toca **Ajustes** → activa **Confiar en esta fuente / Permitir desde esta fuente**.
   - Vuelve atrás y pulsa **Instalar**.
4. Cuando termine, abre **20 Min Al Día** desde tu pantalla de inicio.
