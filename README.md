# Tinta · AYN Thor

[Español](#español) · [English](#english)

**[Descargar APK · Download APK · 1.3.1 ARM64](https://github.com/margettaa777-source/tinta-thor/releases/download/v1.3.1/Tinta-1.3.1-arm64.apk)**

## Español

Lector de manga y cómics sin conexión para las dos pantallas de la AYN Thor. La página empieza arriba y continúa abajo. La imagen se ensancha horizontalmente en el panel superior para aprovechar los 1920 píxeles sin recortar contenido. El inferior conserva su escala original. Desliza en cualquiera de las dos pantallas para recorrer las viñetas y pasar a la siguiente página. Toca el centro o pulsa Start para abrir y cerrar los controles.

**[Descargar Tinta 1.3.1 para Android ARM64](https://github.com/margettaa777-source/tinta-thor/raw/refs/heads/main/Tinta-1.3.1-arm64.apk)** · [Código fuente y guía de compilación · Source code and build guide](https://github.com/margettaa777-source/tinta-thor/raw/refs/heads/main/Tinta-1.3.1-fuentes.zip)

<p align="center"><img src="Superior.png" width="768" alt="Inicio de la página en el panel superior · Upper screen"><br><img src="Inferior.png" width="496" alt="Continuación en el panel inferior · Lower screen"></p>

## Primeros pasos

1. Instala el APK en la Thor. Requiere Android 11 o posterior y ARM64.
2. Prueba el cómic incluido, *Órbita*, o abre **Biblioteca → + Carpeta** para seleccionar una carpeta local con archivos CBZ, CBR, PDF o imágenes.
3. Toca el centro. En **Ajustes**, elige el sentido de lectura occidental o japonés y el modo vertical, horizontal o de doble página.
4. Si las letras del mando no coinciden con las acciones, abre **Ajustes → Probar y configurar mando** y sigue las indicaciones de la pantalla inferior.

Tinta conserva el progreso sin copiar la biblioteca ni solicitar acceso a Internet. El APK está firmado para instalación directa. La clave de firma queda fuera del repositorio.

## Verificación

Con Tinta abierta y ADB conectado, ejecuta `adb shell dumpsys activity es.tinta.thor` y busca TintaMap. El campo saved indica cuántas asignaciones personalizadas hay guardadas, unique cuenta los destinos distintos y captured muestra el progreso de la calibración actual. Los valores normales del perfil estándar son saved=0 y unique=16.

## English

Tinta is an offline manga and comic reader for the AYN Thor. Each page starts on the upper screen and continues on the lower one. Swipe on either screen to scroll through panels and pages. Tap the center or press **Start** to show or hide the controls.

Version 1.3.1 stretches the image horizontally across all 1920 pixels of the upper screen without cropping it. The lower screen keeps its original scale and gestures.

### Getting started

1. Install the signed APK on an ARM64 device running Android 11 or later.
2. Try the included comic, *Órbita*, or open **Biblioteca → + Carpeta** to select a local folder containing CBZ, CBR, PDF or image files.
3. Tap the center and open **Ajustes** to choose left-to-right or right-to-left reading and vertical, horizontal or two-page mode.
4. To remap the controller, go to **Ajustes → Probar y configurar mando** and follow the prompts on the lower screen.

Tinta remembers your reading position, opens files in place and requires no internet access. The signing key is excluded from the repository.

### Controller diagnostics

With Tinta open and ADB connected, run `adb shell dumpsys activity es.tinta.thor` and look for `TintaMap`. The `saved` field counts custom assignments, `unique` counts distinct actions and `captured` shows calibration progress. The default profile reports `saved=0` and `unique=16`.

---

SHA-256 del APK / APK SHA-256  
a1bcff241f7c431d28b755a12cb7ad7f77773d041333764a4a47c17d58bbbf91



