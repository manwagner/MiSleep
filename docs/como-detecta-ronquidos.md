# Cómo detecta y graba ronquidos la app original

Lectura del código de Snore Detector v1.1.1 (upstream `4ab6af4`), **sin cambios**. Archivos principales: `service/SnoreDetectionService.kt` (servicio de grabación), `dsp/SnoreAnalyzer.kt` (detección) y `dsp/WavWriter.kt` (clips). Los números de línea son de esa versión.

## Resumen

**No graba la noche entera a un archivo.** Escucha el micrófono toda la noche, analiza el audio en memoria y lo descarta. Solo guarda un clip WAV corto cada vez que detecta un ronquido.

## Captura

1. **Formato**: 16 kHz, mono, PCM de 16 bits (`AudioRecord`), leído en fragmentos de 1024 muestras (**64 ms**, unos 15 por segundo).
2. **Servicio en primer plano** de tipo `microphone`, con notificación persistente y un `PARTIAL_WAKE_LOCK` que mantiene la CPU despierta toda la sesión.
3. **Límite de 12 h**: un chequeo cada 30 s detiene el servicio cuando llega a las 12 h (`LIMIT_DURATION_MS`).
4. **Micrófono**: el del teléfono por defecto. También acepta Bluetooth, USB o cableado, con fuente `MIC` sin supresión de ruido (en Bluetooth usa `VOICE_RECOGNITION`).

## Detección (por fragmento de 64 ms)

Un fragmento cuenta como ronquido si cumple **los cuatro** criterios a la vez. Son valores por defecto (`SnoreAnalyzer.kt`, líneas 47-53) y se pueden cambiar en Settings:

| Criterio | Umbral por defecto | Qué filtra |
|---|---|---|
| Volumen (dB a partir del RMS) | ≥ 55 dB, en escala relativa de la app | Silencio y ruido de fondo bajo |
| Cruces por cero (ZCR) | ≤ 0,15 | Sonidos agudos: habla, siseos |
| Energía en la banda 100 Hz - 1 kHz | ≥ 0,015 | Sonidos fuera de la banda del ronquido |
| Proporción de energía bajo 500 Hz | ≥ 65 % | Sonidos sin predominio de graves |

## De fragmentos a eventos

1. **El evento empieza** con el primer fragmento que cumple los criterios.
2. **Termina** después de **2,5 s** seguidos sin ronquido.
3. **Se guarda** solo si duró **al menos 1 s** (`minDurationSeconds`). En la base Room (tabla `snore_events`) quedan el inicio, la duración, el promedio de dB, el RMS máximo, el ZCR medio, la energía de banda, la proporción de graves y la ruta del clip.
4. **Notificación por ronquido**: opcional y apagada por defecto (`notifyOnSnore`). Sirve para que vibre un reloj.

## Clips

1. **Contenido**: el audio del evento desde que se dispara la detección, incluidos los 2,5 s de silencio del final.
2. **Máximo de 12 s** por clip (187 fragmentos de 64 ms), unos **375 KB**. Si el evento dura más, el clip se corta pero la duración real queda guardada.
3. **No guarda los segundos previos**: no hay un buffer previo a la detección, así que el comienzo del ronquido puede escucharse cortado.
4. **Ubicación**: `files/snore_clips/snore_<epoch_ms>.wav`, en el almacenamiento privado de la app. Se puede listar con `adb shell run-as com.aistudio.snoredetector.afkwd ls -l files/snore_clips` (solo en la build debug).
5. **Sin borrado automático**: los clips se acumulan hasta que se borran a mano desde la app.
6. El toggle es *Save Audio Recordings (.WAV)* en Settings, activado por defecto.

## Lo que NO guarda

1. **No hay sesiones**: no queda registro de cuándo se inició y se detuvo cada noche; solo eventos. Para saber si una noche estuvo completa hay que mirar si la notificación persistente seguía a la mañana (ver `docs/pruebas-noches.md`). El `sessions.csv` de la Fase 2 obliga a agregar una tabla de sesiones.
2. **No guarda el gráfico en vivo** de la pantalla principal: existe solo en memoria mientras corre el servicio.

## Comportamientos a tener en cuenta

1. **Con música, podcast o ruido blanco sonando en el teléfono, la detección se pausa.** La opción `ignoreDuringMediaPlayback` viene activada por defecto: mientras haya un reproductor activo, el volumen se sigue midiendo pero no se registran ronquidos. Si se usa algo para dormirse, la detección empieza recién cuando eso termina (o hay que apagar la opción).
2. **Si otra app le quita el micrófono, sigue grabando silencio sin avisar.** Cuando la lectura del micrófono falla, el loop reintenta cada 10 ms sin registrar error. Si recibe audio en ceros, solo lo cuenta en los logs de diagnóstico. En ninguno de los dos casos avisa ni se recupera. Por eso Sleep as Android y SnoreLab no tienen que grabar la misma noche.
3. **Si el sistema mata el servicio**, este pide reinicio (`START_REDELIVER_INTENT`). En Android 14+ un servicio de micrófono no puede arrancar desde segundo plano, así que en la práctica ese reinicio probablemente no recupere la grabación.

## Batería

1. **El costo principal es estructural**: micrófono abierto, CPU despierta y unos 15 análisis por segundo, con FFT, toda la noche. Es lo mínimo necesario para detectar sin perderse eventos, y cualquier app de ronquidos paga lo mismo.
2. **Los clips cuestan casi nada**: unos pocos KB a disco por evento.
3. **Hay un gasto evitable**: la copia del gráfico en vivo cada 500 ms (ver `docs/FACTIBILIDAD.md`, Fase 2, punto 5).
4. **La cifra real sale de las noches de prueba** (`docs/pruebas-noches.md`). El criterio es ≤ 10 %.
