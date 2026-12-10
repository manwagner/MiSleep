# MiSleep — factibilidad de una app de monitoreo de sueño con grabación de ronquidos

> **Actualización 2026-12-10 — cambio de plan respecto de lo que sigue:** se descartó instalar desde F-Droid. El fork se hizo primero y la prueba de 2 noches (Fase 0) se corre con una build debug propia del código **sin modificar** (upstream v1.1.1), instalada por adb. El renombre del package (Fase 1, punto 2) pasa a después de esas dos noches. Estado actual y toolchain: `CLAUDE.md`.

## Contexto

Martin quiere una app **simple**, para **uso personal** en el **Galaxy S23**, en **Kotlin nativo**, que grabe toda la noche, detecte ronquidos, guarde clips y muestre estadísticas por noche.

Lo que ya existe y condiciona el diseño:

1. **`~/Projects/sleepLab`** mide la calidad de sueño de Martin. El ronquido hoy sale de **Sleep as Android** (SaA) → `sleep-export.zip` → `tools/parse-sleep-export.py` → `exports/snoring_events.csv` (`record_id, ts_utc, ts_local`) + `sleep_sessions.csv` → `tools/armar-datos-dashboard.py` → dashboard. Su `android/` es un exportador de Health Connect congelado, **sin nada de audio reutilizable**.
2. **SaA viene fallando**: el auto-start *After fall asleep* no arrancó el 5→6-dic; en septiembre Android mató la app a mitad de noche y otra noche nunca cerró el tracking (hallazgos 18b). Además redondea los eventos a una grilla de 5 min al cerrar (hallazgo 10).
3. **En Android una sola app captura el micrófono por noche** (hallazgo, `sleepLab/CLAUDE.md`). Decisión de Martin: **MiSleep reemplaza a SaA** como fuente de ronquido de sleepLab. Se pierde la estrella/rating de SaA, que ya estaba en pausa.
4. Existe **Snore Detector** (`elgrande73/FOSS-snore-detector-android-app`, Apache 2.0, en F-Droid v1.1.1 del 12-oct-2026, 100 commits, 24 ★): Kotlin + Compose M3 + Room, `foregroundServiceType="microphone"` con `FOREGROUND_SERVICE_MICROPHONE` + `WAKE_LOCK`, DSP on-device (dB, RMS, ZCR, energía en banda 100 Hz–1 kHz, FFT), clips WAV por evento, export CSV/zip. compileSdk 35, minSdk 24. Hace ~80 % de lo pedido. Decisión de Martin: **instalarla 2 noches y después forkear**.

## Veredicto: factible, con un riesgo dominante

| Pieza | Factibilidad | Por qué |
|---|---|---|
| Grabar 8 h en background | ✅ alta | Android 14/15: FGS tipo `microphone` **no tiene límite de tiempo** (el de 6 h es solo `mediaProcessing`/`dataSync`). Hay que arrancarlo con la app visible o desde una notificación. |
| Sobrevivir a Samsung One UI | ⚠️ **el riesgo real** | One UI manda apps a *sleeping/deep sleeping* y restringe FGS. Mitigación ya probada en sleepLab (hallazgo 9): *Ajustes › Aplicaciones › [app] › Batería › Sin restricciones*; la lista "Apps que nunca se suspenderán" no es confiable. Se verifica en la Fase 0 con la app original, antes de escribir código. |
| Detectar ronquido | ✅ | DSP simple (banda 100 Hz–1 kHz + RMS + periodicidad) alcanza para uso propio; YAMNet (MediaPipe `tasks-audio`, clase *Snoring*, 16 kHz) queda como mejora opcional. |
| Almacenamiento | ✅ | 16 kHz mono 16-bit = 115 MB/h. **Solo clips** (10 s ≈ 320 KB; 100 clips ≈ 32 MB/noche) es trivial. Noche completa cruda ≈ 0,9 GB; en AAC 64 kbps ≈ 230 MB. Default: clips; noche completa opcional, fase posterior. |
| Batería | ⚠️ medir | No hay cifra confiable publicada. Se mide en Fase 0 con `dumpsys batterystats` y el % al despertar. |
| Toolchain en la Mac | ✅ con un paso | Android Studio instalado con JBR 17 (`/Applications/Android Studio.app/Contents/jbr/Contents/Home`); `adb` ok; SDK tiene build-tools 35 pero **solo `platforms/android-34`** → instalar `platforms;android-35` con `sdkmanager`. No hay `java` en PATH: usar `JAVA_HOME` al JBR, igual que en el Book5. |
| Integración con sleepLab | ✅ | Un script nuevo en sleepLab convierte el export de MiSleep a `sleep_sessions.csv` + `snoring_events.csv`, que el dashboard ya consume. Resolución pasa de 5 min a segundos. |

## Fases

### Fase 0 — prueba sin código (2 noches)

1. **Instalar** Snore Detector desde F-Droid (build reproducible de F-Droid, no un APK suelto). Opcional antes: correr el skill `ghanalyzer` sobre el repo, que es lo que Martin usa antes de instalar cosas de GitHub.
2. **Configurar el S23**: la app en *Batería › Sin restricciones*; **detener el tracking de SaA** esa noche (pelea por el mic, la perdedora graba silencio sin avisar); *Record clips* ON.
3. **Noche 1 y 2**: iniciar a mano al acostarse, detener a la mañana.
4. **Medir** a la mañana: ¿grabó la noche entera (hora del último evento vs. hora de despertar)? % de batería gastada; cantidad y calidad de clips (escuchar 5 al azar: ¿son ronquidos?); `adb shell dumpsys batterystats --charged com.aistudio.snoredetector.afkwd` para el consumo.
5. **Criterio de paso**: 2 de 2 noches completas sin corte y ≤ 10 % de batería. Si Samsung la mata igual con *Sin restricciones*, el fork no lo va a arreglar: ahí se revisa `adb shell am get-standby-bucket` y `dumpsys deviceidle whitelist` como en sleepLab, y se decide.

### Fase 1 — fork y build propio

1. **Fork** a `manwagner/MiSleep`, clonar en `~/Projects/MiSleep` (la carpeta actual `~/MiSleep` queda vacía; los proyectos van en `~/Projects/<X>/` por regla). Mantener licencia Apache 2.0 y atribución.
2. **Renombrar** package a `ar.manwagner.misleep` (misma convención que `ar.manwagner.hcexport`) y `applicationId`, para que conviva con la original instalada y se puedan comparar noches.
3. **Build en la Mac**: `sdkmanager "platforms;android-35"`, `JAVA_HOME=<JBR> ./gradlew assembleDebug`, `adb install`. Documentar en `CLAUDE.md` del proyecto, copiando la nota de toolchain de sleepLab.
4. **Noche 3**: misma prueba de Fase 0 con la build propia. Debe igualar a la original.

### Fase 2 — lo que falta para Martin

1. **Export para sleepLab**: `events.csv` con `start_epoch_ms, end_epoch_ms, peak_db, confidence, clip_file` + `sessions.csv` con `session_id, start_epoch_ms, end_epoch_ms, stopped_by_user`. Y en **sleepLab**, `tools/parse-misleep-export.py` que los convierte a `sleep_sessions.csv` + `snoring_events.csv` con las mismas columnas que escribe `parse-sleep-export.py` (líneas 349–351), para no tocar `armar-datos-dashboard.py`. Marcar en `manual.csv` un `cfg,<fecha>,misleep` para que la serie de ronquido no se compare entre fuentes distintas.
2. **Estadísticas por noche** (pantalla nueva en Compose, datos de Room): duración de la sesión, % del tiempo con ronquido, eventos/hora, pico dB, histograma por hora, lista de noches con tendencia. Enteros, "sin dato" cuando falta, mismo criterio que sleepLab.
3. **Timeline con reproducción**: ya existe el historial con clips; agregar vista de la noche como barra de 8 h con marcas clicables.
4. **Arranque confiable**: botón grande "Dormir" + notificación persistente con "Detener"; opcional, un reminder a la hora de acostarse (no auto-start: en Android 15 no se puede arrancar un FGS `microphone` desde background ni desde `BOOT_COMPLETED`).
5. **Copia del gráfico en vivo (batería)**: en `SnoreDetectionService.kt`, cada 500 ms se agrega un punto a `accumulatedTimelinePoints` y se publica `_currentSessionData.value = ArrayList(accumulatedTimelinePoints)`. Es una copia entera de la lista, que crece hasta 25.000 puntos (unas 3,5 h), dos veces por segundo toda la noche, aunque la pantalla esté apagada y nadie mire el gráfico. Además, `removeAt(0)` sobre un `ArrayList` lleno es O(n). Arreglo: buffer circular de tamaño fijo, publicar solo cuando haya algún observador de la UI (o con menos frecuencia) y no copiar con la pantalla apagada. Prioridad según lo que den las noches de prueba: si la batería queda bien por debajo del 10 %, es una mejora menor.

### Fase 3 — opcional, solo si hace falta

1. **YAMNet** vía MediaPipe `tasks-audio` si el DSP da muchos falsos positivos (tos, habla, ruido de la calle). Las salidas no están calibradas: umbral propio.
2. **Grabación de noche completa** en AAC con `MediaCodec`, ~230 MB/noche, con purga automática a 7 días.

## Verificación

1. **Fase 0**: 2 noches completas con la original, criterio de arriba.
2. **Fase 1**: la build propia instalada junto a la original, 1 noche, mismos resultados; `./gradlew test` verde (el repo trae Robolectric/Roborazzi).
3. **Fase 2**: exportar una noche → `parse-misleep-export.py` → `armar-datos-dashboard.py` corre sin cambios y el panel de ronquido muestra la noche con resolución de segundos; comparar contra una noche vieja de SaA en el dashboard.
4. **Adversarial**: desenchufar el teléfono a mitad de noche; silencio total 8 h (0 eventos, sin crash); ruido continuo (ventilador) → ¿falsos positivos?; abrir otra app que use el mic (llamada) y volver → ¿se recupera `AudioRecord` o queda grabando silencio?; llenar el disco de clips; matar el proceso con `adb shell am kill` → ¿la sesión queda marcada como no cerrada, como el `closed_ok` de sleepLab?

## Fuentes

- FGS tipo microphone, sin timeout; restricciones de arranque en background: https://developer.android.com/develop/background-work/services/fgs/service-types · https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start · https://developer.android.com/about/versions/15/changes/foreground-service-types
- Samsung One UI y apps dormidas: https://developer.samsung.com/mobile/app-management.html · https://dontkillmyapp.com/samsung
- Snore Detector: https://f-droid.org/packages/com.aistudio.snoredetector.afkwd/ · https://github.com/elgrande73/FOSS-snore-detector-android-app
- YAMNet en Android: https://developers.google.com/edge/mediapipe/solutions/audio/audio_classifier/android · https://huggingface.co/litert-community/MediaPipe-AudioClassifier-YAMNet
- Hallazgos propios: `~/Projects/sleepLab/docs/hallazgos.md` (9, 10, 18b) y `sleepLab/CLAUDE.md` (un mic por app, toolchain).
