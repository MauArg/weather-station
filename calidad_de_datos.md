# Registro de calidad de datos

> **Leelo antes de cualquier análisis que cubra un rango amplio de fechas**: climatologías, umbrales, extremos, comparaciones entre años o diseño térmico de la caja.
>
> InfluxDB (bucket `telemetry`) guarda todo lo que mandó el nodo. **Nada se borró ni se marcó en la base**, así que estos períodos siguen ahí y en muchos casos los valores parecen plausibles. El backend filtra en lectura lo físicamente imposible (`internal/sensorqc/`, sólo para T, HR y presión), pero ningún filtro puede ver una estación tirada en el suelo.

Las horas están en ART (UTC−3, sin horario de verano). Para pasarlas a UTC hay que sumar 3 h.

## Resumen

| # | Desde (ART) | Hasta (ART) | Campos afectados | Qué pasó | Tratamiento |
|---|---|---|---|---|---|
| 1 | 2026-04-15 | 2026-07-03 | `pressure_hpa`, `ds18b20_c` | Juntas frías del nodo V1 en perfboard | Valores imposibles: los saca un filtro de rango |
| 2 | 2026-06-28 00:00 | 2026-06-29 00:00 | `pressure_hpa` | El día entero leyó corrido | Excluir el día |
| 3 | 2026-10-31 14:13 | 2026-11-01 ~10:00 | `pressure_hpa` (T y HR sólo ausentes) | Granizo: cable cortado y bornera mojada | Excluir la presión de toda la franja |
| 4 | **2026-11-28 00:00** | 2026-12-06 ~15:30 | T, HR, rocío, caja, luz, solar, lluvia | El mástil se dobló y la estación quedó en el suelo | **Excluir** |
| 5 | 2026-12-06 ~18:00 | 2026-12-25 17:02 | T, HR, rocío, caja, luz, solar | La estación quedó a la sombra, bajo el árbol | **Excluir** de todo análisis climático |
| 6 | 2026-12-25 17:02 | 2026-12-25 20:00 | Todos | Recableado y mudanza: huecos, dos muestras adentro de la casa y los sensores aclimatándose | **Excluir** |
| 7 | 2026-12-23 (tarde-noche) | **abierto** | `photo_kohm` | El LDR marca ~0–4 kΩ de noche, cuando antes daba 9999 | No usar la luz hasta resolverlo |

Las filas 4, 5 y 6 se tratan como un solo hueco para temperatura y humedad: **desde el 2026-11-28 00:00 hasta el 2026-12-25 20:00, esos datos no representan el clima del lugar.** La presión de ese período en principio sirve, porque uno o dos metros de altura mueven ~0,1–0,2 hPa, pero no se comparó contra la estación de referencia.

### Cómo excluirlo en Flux

```flux
from(bucket: "telemetry")
  |> range(start: 2026-04-01T00:00:00Z)
  |> filter(fn: (r) => r._measurement == "telemetry" and r._field == "temperature_c")
  // Filas 4, 5 y 6. Ojo: después del corte cambia el abrigo (ver "Cambios de instrumento").
  |> filter(fn: (r) => r._time < 2026-11-28T03:00:00Z or r._time >= 2026-12-25T23:00:00Z)
```

---

## 1. Juntas frías del nodo V1 (2026-04-15 → 2026-07-03)

- **Presión:** hay lecturas de 14031, 5709, 2484 y 624 hPa, y el 1,1 % de las medias horarias de esos meses cae fuera de rango físico. No hay ninguna después del 3/7.
- **Caja (`ds18b20_c`):** los 59–83 °C de mayo y junio son basura de la misma época. La máxima creíble de la caja hasta noviembre es 40,0 °C, del 27/09.
- **Tratamiento:** la presión la filtra `sensorqc` en lectura (850–1000 hPa). **`ds18b20_c` no tiene filtro en el backend**, así que hay que descartar a mano cualquier valor imposible.
- Fuente: `STATUS.md`, secciones del 2026-08-21 y del 2026-11-07.

## 2. Presión corrida todo el 2026-06-28

La mediana del día da 981 hPa, contra ~926 normales. Ahí caen once de las medias horarias fuera de rango de la fila 1, pero el resto del día está corrido dentro del rango, así que el filtro no alcanza. **Sigue en InfluxDB.** Fuente: `STATUS.md` (2026-08-21, deuda anotada).

## 3. Granizo (2026-10-31 14:13 → 2026-11-01 ~10:00)

| Hora (ART) | Qué hay en la base |
|---|---|
| 31/10 14:13–16:51 | T, HR y presión **ausentes** (no hay ceros guardados) |
| 31/10 18:01–18:35 | Basura real del BMP085 (~2224 hPa de estación) |
| 31/10 16:50 → 01/11 ~10:00 | **Presión corrida ~8 hPa** con una curva suave y plausible que ningún filtro detecta |

Durante el corte la "caída" de 8,5 hPa no fue real. El SHT31 no dio basura, así que T y HR sirven fuera del hueco. Fuente: `STATUS.md` (2026-11-01).

## 4. Estación en el suelo (2026-11-28 → 2026-12-06 ~15:30)

Hacia fines de noviembre el mástil se terminó doblando y la estación cayó al suelo, sin romperse. Mau estuvo de viaje del 17/11 al 03/12 y la levantó el 06/12 a la tarde, así que estuvo tres días más en el suelo después de su vuelta. **Todo siguió transmitiendo con normalidad**, así que no hay huecos que lo delaten: los datos se ven sanos.

Qué muestran los datos (relevado el 2026-12-20 sobre InfluxDB, medias de 10 min y horarias):

- **La firma de luz al amanecer cambió de golpe y se sostuvo hasta el 06/12.** Entre las 07 y las 08 el LDR (`photo_kohm`) marcaba ~4–5 kΩ todos los días hasta el 28/11. Del 29/11 al 06/12 marcó 1,3–2,4 kΩ, y el 07/12, ya movida, volvió a subir. Es una propiedad de la orientación de la estación, no del tiempo, y es la mejor evidencia del momento.
- **La caja se calentó más que nunca respecto del aire.** El máximo diario de caja − aire, que en los días despejados de noviembre andaba en 5–8 °C (incluso con máximas de 32–34 °C), dio 11,4–14,5 °C del 28/11 al 01/12. La caja llegó a **46,9 °C** el 06/12 a las 15:20.
- **El 28/11 entre las 17 y las 19** la temperatura saltó de a 4–10 °C entre medias de 10 min (36,9 → 30,0 → 34,4 → 26,7 °C), con la presión moviéndose ±1 hPa. Es compatible con una ráfaga o un frente de tormenta, pero no está confirmado que haya sido la caída.

**Conclusión:** la caída fue entre el 28/11 a la mañana y el amanecer del 29/11, dentro del viaje. El sobrecalentamiento de la caja del 28/11 a la mañana sugiere que el mástil ya venía inclinado. **El inicio se fija en el 2026-11-28 00:00 ART por conservador**: el 27/11 todavía se comporta igual que los días anteriores.

Los extremos de temperatura de esta franja (máxima de 38,4 °C el 06/12, en medias de 10 min) **probablemente estén inflados**: el abrigo estaba al ras del piso y al sol. No se cruzó contra ninguna referencia externa.

### La mudanza (2026-12-06, ~15:30–18:00, confirmada por Mau)

Se ve en los datos como una manipulación física:

- Un hueco sin datos de ~15:30 a ~16:30.
- Después, el RSSI pasa de −81/−84 dBm (antena en el piso) a −70 y luego a −64.
- La carga solar queda en 0 de ~16:50 a ~17:50 con plena luz, y la caja baja de 46,9 a 35 °C.

## 5. Estación bajo el árbol (2026-12-06 ~18:00 → 2026-12-25 17:02)

Desde la mudanza la estación funciona normalmente, pero a la sombra de un árbol:

- **Caja − aire** entre las 10 y las 16 tiene una mediana de −0,3 °C, contra +5,3 °C antes de la caída: la caja ya no recibe sol.
- **La carga solar diaria** fue de 1,3–3,5 Wh del 07/12 al 14/12, contra 4–5,5 Wh antes. Desde el 15/12 volvió a 3,6–5,9 Wh, pero con el pico corrido al final de la tarde. Ojo: la carga también depende de cuán llena esté la batería, así que no es una medida limpia de la luz.
- **La luz del mediodía** es más baja: `photo_kohm` de ~2–3 kΩ, contra 0,6–0,9 antes.
- Hay **máximas a última hora de la tarde**, como 34,5 °C en la hora que termina a las 20:00 del 16/12. Son compatibles con el sol bajo del oeste que entra por debajo de la copa.

La temperatura y la humedad de una estación bajo un árbol no son comparables con las de una estación al descubierto: la sombra baja las máximas, la copa frena el enfriamiento nocturno y sube las mínimas, y la humedad cambia. La fila se cerró con la reinstalación del 2026-12-25. **Falta** comparar los primeros días contra los de antes del 28/11 (caja − aire, firma de luz al amanecer, carga solar).

## 6. Recableado y mudanza al mástil nuevo (2026-12-25)

Horas de la telemetría, cruzadas con el relato de Mau:

| Hora (ART) | Qué hay en la base |
|---|---|
| 17:01:33 | Última muestra bajo el árbol. Entra en service mode |
| 17:02–18:59 | Hueco: armado de cable y conectores. `boot_count` vuelve a 1, compatible con el nodo apagado |
| 18:59:58 y 19:01:00 | **Dos muestras adentro de la casa**: 28,5 y 28,0 °C, 71 % |
| 19:01–19:18 | Hueco: service mode otra vez e instalación en el patio. `boot_count` siguió de largo |
| 19:18:04 | Primera muestra en el mástil nuevo: 24,9 °C, 79 % |

Se excluye hasta las 20:00 por conservador, para que los sensores y el abrigo pierdan el calor de la casa.

## 7. LDR con lectura baja de noche (2026-12-23 → abierto)

Hasta la madrugada del 23/12 el LDR daba 9999 kΩ (oscuridad) en las noches revisadas (desde el 16/12). Desde la noche del 23/12 la mediana nocturna es de ~1–4 kΩ, como si hubiera luz. La caja venía saturada de humedad (`dht11_hum_pct` en 99,9 %), así que la sospecha es una fuga por agua, **sin confirmar**. El 26/12 se midió el módulo suelto y está sano; al reconectarlo lee 0 kΩ, así que la falla está en el cable, los conectores o la placa. Ver `STATUS.md`.

---

## Cambios de instrumento

Un período malo se excluye. Un cambio de instrumento, en cambio, deja datos buenos de los dos lados, pero **no comparables entre sí sin corregir**: la serie da un salto que no es clima. Para análisis de rango amplio importan tanto como las filas de arriba.

### Pantalla Stevenson nueva (instalada el 2026-12-25 ~19:18, SIN solapamiento)

**No hubo solapamiento con los platos**, así que el salto en T/HR no se puede medir directo; a lo sumo se estima contra una referencia externa, antes del 28/11 y después del 25/12. Falta anotar modelo y altura del sensor.

Mau reemplazó los platos, fisurados por el granizo, por una pantalla Stevenson de persianas que compró armada. Es algo más chica y debería aguantar mucho mejor el granizo. Según sus instrucciones **puede calentarse por dentro**.

- **Ese calentamiento es error por radiación y no un offset fijo.** Es casi nulo de noche y con viento, y máximo al mediodía con sol fuerte y aire calmo. Restar una constante corregiría el mediodía y estropearía la noche.
- **Los platos actuales tampoco miden la temperatura real.** Su error nunca se midió. Lo único medido es que el aluminio en el mástil la bajó 2,04 °C (`weather-station-station-iot/aprendizajes_y_roadmap.md`). El cambio de abrigo, entonces, mete un salto de tamaño desconocido en T y HR.
- **Para poder empalmar la serie hace falta un solapamiento:** los dos abrigos lado a lado, con días de sol y nublados, de calma y de viento. Sin eso, la historia anterior y la posterior no se pueden comparar con un error menor que el propio salto.
- Una corrección por modelo necesita sol y viento medidos. Hoy hay sólo proxies malos (LDR y corriente solar, que depende de la batería) y nada de viento. El nodo V2 trae VEML7700 y viento continuo.

---

## Consecuencias que conviene no olvidar

- **El verano 2026-27 de la caja no sirve, al menos hasta la reinstalación.** El diseño del nodo V2 (`weather-station-station-iot/diseno_nodo_v2.md`) toma la máxima de la caja de InfluxDB y señala que todavía no hay verano medido. Los 46,9 °C del suelo no son una máxima de diseño válida, y los ~35 °C bajo el árbol tampoco. Hay que medir el verano con la estación ya en el mástil nuevo.
- **Las climatologías del backend con ventana larga** (`pressuretrend`, que usa 120 días) sólo usan presión, que en principio no se ve afectada. Si algún día se agrega una climatología de temperatura o humedad, tiene que excluir las filas 4 y 5.
- Si la reinstalación cambia la altura del sensor respecto de la original, el QNH (`sensorqc.QNHFactor`, derivado de `ALTITUDE_M`) se mueve ~0,12 hPa por metro. Es despreciable frente a la precisión del BMP085, pero conviene anotarlo.
