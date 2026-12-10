# Prueba de noches — Snore Detector original en el S23

Registro de las noches de prueba con el código **sin modificar** (upstream v1.1.1, build debug propia). Objetivo y criterio: `docs/FACTIBILIDAD.md`, Fase 0.

**Criterio de paso:** 2 de 2 noches completas, sin cortes, gastando ≤ 10 % de batería.

## Antes de acostarte (cada noche)

1. **Cargá el teléfono al 100 % y desenchufalo** antes de dormir. Si queda cargando toda la noche, el % de batería no sirve como medida. `batterystats --charged` cuenta desde la última carga completa, así que también queda limpio.
2. **Revisá que no graben otras apps**: Sleep as Android sin tracking ni arranque automático, y SnoreLab cerrada.
3. **No dejes nada sonando** en el teléfono (música, podcast, ruido blanco): mientras haya un reproductor activo, la app no registra ronquidos (ver `docs/como-detecta-ronquidos.md`).
4. **Abrí Snore Detector, iniciá la grabación** y anotá la hora y el % de batería.
5. **Comprobá que aparezca la notificación persistente** de la app.

## A la mañana

1. **Antes de detenerla**, fijate si la notificación persistente sigue ahí. Si ya no está, la grabación se cortó durante la noche.
2. **Anotá la hora y el % de batería**, y después detené la grabación.
3. **History › Episodes**: anotá la hora del último evento y cuántos eventos hubo.
4. **History › ⚠️ System Errors**: anotá si hay errores de esa noche.
5. **Escuchá 5 clips al azar** de distintas horas y anotá cuántos son ronquidos.
6. **Conectá el teléfono a la Mac** y corré estos comandos:
   ```bash
   /opt/homebrew/bin/adb shell dumpsys batterystats --charged com.aistudio.snoredetector.afkwd > ~/Projects/MiSleep/docs/batterystats-noche-N.txt
   ```
   ```bash
   /opt/homebrew/bin/adb shell run-as com.aistudio.snoredetector.afkwd ls -l files/snore_clips
   ```
   El primero guarda el consumo (cambiá la `N` por el número de noche). El segundo lista los clips con fecha y hora, y sirve de respaldo de lo que muestra la app. Si responde `No such file or directory`, es que la app nunca guardó un clip (la carpeta se crea con el primero).

## Cómo leer el resultado

1. **"Noche completa"** quiere decir que la notificación seguía a la mañana y que el último evento está cerca de la hora de despertar. La app no guarda cuándo empieza y termina cada sesión; solo guarda eventos. Por eso un último evento a las 3:00 puede significar que dejaste de roncar o que la grabación se cortó: la notificación es lo que lo desempata.
2. **Si se cortó** a pesar de tener la batería sin restricciones, mirá las causas con los comandos de diagnóstico de `CLAUDE.md` (`get-standby-bucket`, `deviceidle whitelist`) antes de tocar código.

## Noche 1 — fecha: ____

| Dato | Valor |
|---|---|
| Hora de inicio | |
| Batería al iniciar (%) | |
| ¿Notificación visible al acostarte? | |
| Hora de despertar | |
| ¿Notificación todavía visible a la mañana? | |
| Hora de detención | |
| Batería al detener (%) | |
| **Batería gastada (%)** | |
| Hora del último evento | |
| Cantidad de eventos | |
| Errores en System Errors | |
| Clips escuchados: ronquidos / 5 | |
| ¿Noche completa? (sí / no / dudoso) | |
| Notas (llamadas, alarmas, otra app con micrófono, reinicio…) | |

## Noche 2 — fecha: ____

| Dato | Valor |
|---|---|
| Hora de inicio | |
| Batería al iniciar (%) | |
| ¿Notificación visible al acostarte? | |
| Hora de despertar | |
| ¿Notificación todavía visible a la mañana? | |
| Hora de detención | |
| Batería al detener (%) | |
| **Batería gastada (%)** | |
| Hora del último evento | |
| Cantidad de eventos | |
| Errores en System Errors | |
| Clips escuchados: ronquidos / 5 | |
| ¿Noche completa? (sí / no / dudoso) | |
| Notas (llamadas, alarmas, otra app con micrófono, reinicio…) | |

## Veredicto

1. **¿Pasa el criterio?** ____
2. **Decisión** (seguir a Fase 2 / revisar Samsung / otra): ____
