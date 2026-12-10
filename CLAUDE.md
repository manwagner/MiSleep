# MiSleep — CLAUDE.md

## Objetivo
App personal de monitoreo de sueño para el **Galaxy S23** de Martin, en Kotlin nativo: grabar toda la noche, detectar ronquidos, guardar clips y mostrar estadísticas por noche.

Es un **fork de [Snore Detector](https://github.com/elgrande73/FOSS-snore-detector-android-app)** (elgrande73, Apache 2.0). Remotos: `origin` = `manwagner/MiSleep`, `upstream` = el original. La licencia y la atribución al autor original se mantienen siempre (`LICENSE`, encabezado del `README.md`).

Documentación del proyecto:
1. `docs/FACTIBILIDAD.md`: análisis de factibilidad y plan por fases (Fase 2 incluye la lista de mejoras pendientes).
2. `docs/como-detecta-ronquidos.md`: cómo captura, detecta y guarda clips la app original, qué no guarda y sus limitaciones conocidas.
3. `docs/pruebas-noches.md`: checklist y registro de las noches de prueba.

## Relación con sleepLab
- MiSleep **reemplaza a Sleep as Android (SaA)** como fuente de ronquido de `~/Projects/sleepLab`.
- En Android **una sola app captura el micrófono por noche**: la que pierde graba silencio sin avisar. Nunca correr MiSleep y SaA a la vez.
- Fase 2: un export (`events.csv` + `sessions.csv`) y en sleepLab un `tools/parse-misleep-export.py` que produce `sleep_sessions.csv` + `snoring_events.csv` con las mismas columnas que `parse-sleep-export.py`, sin tocar `armar-datos-dashboard.py`.

## Fase actual: prueba de 2 noches con el código original
- **Las noches 1 y 2 se prueban con el código SIN modificar** (upstream `4ab6af4`, v1.1.1). No renombrar el package, no agregar features ni cambiar versiones hasta tener los resultados: si algo falla, tiene que quedar claro que es el teléfono y no un bug propio.
- El package sigue siendo `com.aistudio.snoredetector.afkwd` (también en debug: no hay `applicationIdSuffix`). El renombre a `ar.manwagner.misleep` es Fase 2.
- Criterio de paso: 2 de 2 noches completas sin corte y ≤ 10 % de batería (ver `docs/FACTIBILIDAD.md`, Fase 0).
- **Registro de cada noche**: `docs/pruebas-noches.md` (checklist de la noche y de la mañana, comandos y tabla a completar). Las salidas de `batterystats` se guardan al lado, como `docs/batterystats-noche-N.txt`.

## Toolchain (Mac M2)
- **Java**: no hay `java` en PATH. Usar el JBR 17 de Android Studio:
  `JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"`
- **SDK**: `~/Library/Android/sdk` (platforms 34 y 35, build-tools 34/35). `local.properties` en la raíz con `sdk.dir=/Users/martinwagner/Library/Android/sdk` (gitignored).
- **sdkmanager**: `~/Library/Android/sdk/cmdline-tools/latest/bin/sdkmanager --sdk_root="$HOME/Library/Android/sdk" "<paquete>"` (cmdline-tools 17093898, instaladas a mano desde dl.google.com el 2026-12-10; avisa que está deprecado en favor de `android sdk`, pero funciona).
- **Build**: `./gradlew` necesita cwd en la raíz del proyecto (aceptar ese prompt):
  `JAVA_HOME=<JBR> ./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`. La primera vez baja Gradle 8.11.1 (esperado).
- **Tests**: `JAVA_HOME=<JBR> ./gradlew testDebugUnitTest` → 30/30 verde. `./gradlew test` (debug + release) **falla en 5 tests de UI en la variante release** (`Unable to resolve activity ... ComponentActivity`): `ui-test-manifest` está como `debugImplementation`, así que release no registra la Activity de test. Es del upstream; no tocarlo durante la prueba de 2 noches.
- **adb**: `/opt/homebrew/bin/adb`; el S23 (SM-S911B, serial `RFCW3240S1V`, Android 16) ya está autorizado por USB.
  - Instalar: `adb install -r app/build/outputs/apk/debug/app-debug.apk`
  - Abrir: `adb shell monkey -p com.aistudio.snoredetector.afkwd -c android.intent.category.LAUNCHER 1`
  - Batería a la mañana: `adb shell dumpsys batterystats --charged com.aistudio.snoredetector.afkwd`
  - Si Samsung la mata igual: `adb shell am get-standby-bucket com.aistudio.snoredetector.afkwd` y `adb shell dumpsys deviceidle whitelist`.

## Configuración del S23 (antes de cada noche de prueba)
1. **Batería sin restricciones**: *Ajustes › Aplicaciones › Snore Detector › Batería › Sin restricciones*. La lista "Apps que nunca se suspenderán" no es confiable (hallazgo 9 de sleepLab).
2. **Detener Sleep as Android esa noche**: no iniciar el tracking y apagar su auto-start (*After fall asleep*), que si arranca le gana o le pierde el micrófono. Lo mismo con **SnoreLab** (`com.snorelab.app`, también instalada en el S23).
3. **Permisos**: micrófono y notificaciones concedidos; en Settings, *Save Audio Recordings (.WAV)* ON (viene ON por defecto).
4. **Arranque manual** al acostarse con la app en pantalla (Android 15 no deja arrancar un FGS `microphone` desde background); detener a la mañana.
5. **Nada sonando en el teléfono** (música, podcast, ruido blanco): con `ignoreDuringMediaPlayback`, que viene activado por defecto, la detección se pausa mientras haya un reproductor activo.
6. **Cómo verificarlo por adb** (2026-12-10, todo OK): `dumpsys deviceidle whitelist` tiene que listar `user,com.aistudio.snoredetector.afkwd`, y `dumpsys alarm` no tiene que mostrar una alarma pendiente de `com.urbandroid.sleep/.autostart.AutoTrackingService`.
