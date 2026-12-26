# Estado del proyecto

> Actualizar este archivo al final de cada sesión de trabajo relevante. Es el punto de partida para la siguiente conversación — ver política en [`CLAUDE.md`](./CLAUDE.md).

_Última actualización: 2026-12-26_

## 🔌 Recableado y mudanza al mástil nuevo (2026-12-25)

La estación está en el mástil nuevo, con el cableado rehecho. Pantalla Stevenson, cable siliconado de 4×22 AWG con malla textil y GX12-4, sin bornera. Pinout y colores confirmados por Mau, en `weather-station-station-iot/componentes_y_conexiones.md` → "Cable a la Stevenson". No hubo solapamiento con los platos. Anemómetro y pluviómetro quedaban para más adelante. Horas y exclusiones en [`calidad_de_datos.md`](./calidad_de_datos.md), filas 5 a 7.

**Desde las 19:18 ART:** SHT31 y BMP en OK en todas las muestras recibidas (hasta las 20:18), SHT−BMP con mediana de 0,94 °C, dentro de lo habitual.

**A revisar:**
- ✅ **Panel: estaba con la polaridad invertida, corregido el 26/12 entre las 09:47 y las 09:52.** El conector JST solar tiene los colores al revés (ver `componentes_y_conexiones.md` → "Placa principal"). Pasó de 3,0 V y −28 mA a 11,6 V y ~290 mA. **Firma para reconocerlo:** `solar_mA` negativa que crece con el sol (−2 mA a las 06 h, −9 a las 07, −16 a las 08, −28 a las 09): el panel descargaba la batería, que llegó a ~3,54 V.
- **Humedad en la caja:** ~99,9 % desde al menos el 16/12. Tras abrirla bajó a ~80 % y a las 20:26 ya estaba en 92 %. Mau encontró bastante condensación, probablemente agua que entró con la caída del mástil, y tiró los geles de sílice, que estaban empapados. **Falta reponerlos y secar la caja.** El 26/12 se abrió y bajó a ~46 %; falta ver si se mantiene cerrada.
- 🔧 **LDR: sesión dedicada pendiente.** Lee mal de noche desde el 23/12 y el dashboard muestra 100 % de luz. El 26/12 Mau midió el módulo en la mesa y está sano (VCC–SIG 10 kΩ fijos, SIG–GND varía con la luz, continuidad OK), aunque tenía una mancha de óxido. Al reconectarlo, desde las ~12:00, el ADC lee ~0 V (`photo_kohm` 0). La falla está del módulo para atrás: cable, JST4, pin 11 del header inter-board o GPIO3. **Primera medición, con el nodo despierto y el módulo conectado:** VCC–GND y SIG–GND en el módulo.
  - Sin 3,3 V en el módulo: contacto o cable de VCC (o GND_B).
  - 3,3 V pero SIG en ~0 V: SIG en corto a GND, por cable, JST o placa.
  - SIG varía con la luz pero el ADC da 0: SIG cortado entre el módulo y GPIO3, o el GPIO dañado.
- **Telemetría perdida:** de 0–3 % diario (13 al 22/12) a 8–12 % desde el 23/12, antes del recableado. Muy alta durante la tormenta del 25/12, y casi nula de 00 a 08 h del 26/12 con el mismo RSSI (−71 dBm). Entre las 09 y las 10 volvió a ~17 %, pero ahí se estaba trabajando en la caja. Seguir mirando.
- ✅ **Presión:** cayó 2,6 hPa entre las 19:52 y las 20:14, con la tormenta. Mau la comparó con la estación alemana y coincide.

## 🪵 Mástil doblado: la estación estuvo en el suelo y bajo un árbol (2026-12-20)

> Cerrado el 2026-12-25 con la mudanza, ver la sección de arriba.

> 📄 Nuevo registro de períodos con datos no confiables: [`calidad_de_datos.md`](./calidad_de_datos.md). **Leerlo antes de cualquier análisis con un rango amplio de fechas.** Reúne también las juntas frías, el 28/06 y el granizo, que antes sólo estaban repartidos en este archivo.

Hacia fines de noviembre el mástil de PVC 3/4" se dobló y la estación cayó al suelo, sin romperse. Mau estaba de vacaciones; al volver la levantó y la dejó a la sombra de un árbol. Todo siguió transmitiendo con normalidad. Ya hay un mástil mejor, pero falta mudar la estación.

Las fechas salieron de los datos de InfluxDB, relevados el 2026-12-20:
- **Caída: entre el 28/11 a la mañana y el amanecer del 29/11.** La firma del LDR entre las 07 y las 08 pasó de ~4–5 kΩ a 1,3–2,4 kΩ desde el 29/11, y se sostuvo hasta la mudanza. El 28/11 la caja ya se calentaba más de lo normal: caja − aire dio 11–14,5 °C, contra 5–8 antes. **El período se marca desde el 2026-11-28 00:00 ART.**
- **Mudanza bajo el árbol: el 06/12 de ~15:30 a ~18:00.** Hay un hueco sin datos de una hora. Después el RSSI pasa de −81 a −64 dBm, la carga solar queda en 0 una hora con plena luz y la caja baja de 46,9 a 35 °C. Desde el 07/12, caja − aire al mediodía es ~0 °C: sombra.
- **T, HR, rocío, caja, luz y solar no sirven desde el 28/11 hasta la reinstalación.** La presión en principio sí, pero no se cruzó con la estación de referencia.

**Consecuencia para el nodo V2:** el verano de la caja sigue sin medirse. Los 46,9 °C del suelo y los ~35 °C bajo el árbol no son una máxima de diseño. Se dejó una nota en `diseno_nodo_v2.md` y en `componentes_y_conexiones.md`.

**Confirmado por Mau:** estuvo de viaje del 17/11 al 03/12, y la caída que muestran los datos cae dentro. La levantó el 06/12 a la tarde.

**Pantalla Stevenson nueva:** el rearmado va con una pantalla de persianas comprada armada. Es algo más chica que los platos y debería aguantar mejor el granizo, pero sus instrucciones avisan que puede calentarse por dentro. Eso es error por radiación, no un offset: depende del sol y del viento, y una constante arreglaría el mediodía a costa de la noche. Además los platos actuales nunca midieron la temperatura real, así que el cambio mete un salto en T/HR. **Propuesta: unas semanas de solapamiento con los dos abrigos lado a lado antes de retirar los platos.** El detalle está en `calidad_de_datos.md` → "Cambios de instrumento".

**Preguntas abiertas para Mau (2026-12-20):**
- Modelo de la pantalla, o el texto de las instrucciones.
- Si adentro van sólo los sensores, como hoy por el UTP, o también la caja de la electrónica.
- Si los platos fisurados aguantan el solapamiento, y con qué segundo sensor de aire hacerlo.

**Siguiente:** al montar el mástil nuevo, anotar fecha y hora en `calidad_de_datos.md` (fila 5 y cambio de pantalla) y comparar los primeros días contra los de antes del 28/11. Es buen momento para el recableado permanente que dejó pendiente el granizo.

## 🛠️ Nodo V2 sobre Heltec Wireless Tracker — diseño tentativo (2026-11-07)

> Diseño, sin esquemático todavía. Fuente: `weather-station-station-iot/diseno_nodo_v2.md`, que cruza los análisis de tres agentes (firmware/GPIO, PCB, energía/componentes).

- **Decidido por Mau:**
  - Heltec Wireless Tracker V1.2, con el **TFT soldado**.
  - Una sola PCB de 2 capas, de JLC/PCBWay, soldada a mano.
  - El mismo diseño para la casa y para el campo a 2,5 km.
  - **Viento continuo** y veleta **AS5600**.
  - **Todo GX12-4** en la base de la caja.
  - Caja de ~15×20 cm útiles, a medir.
- **Propuesta:**
  - La batería entra por JP3 de la Heltec, sin step-up.
  - CN3722 integrado, con NTC y Vfloat de 4,1 V, más un header de respaldo para el módulo CN3791.
  - INA226.
  - Rails high-side con TPS22917.
  - Un I2C (GPIO26/37) con un repetidor que aísla el segmento exterior.
  - ULP-FSM para contar anemómetro y pluviómetro dormido (~170 µA).
  - VEML7700 en lugar del LDR; SHT45, BMP390 y SHT40-BD1B.
- **Datos que no conviene re-derivar:**
  - **CE6260 (LDO de la Heltec):** Iq 6 µA, dropout de 120 mV a 100 mA y de 650 mV a 500 mA. Con TX LoRa regula hasta VBAT ≈ 3,55 V. Con WiFi hace falta ≥ 3,9 V, así que el OTA sólo va con VBAT ≥ 3,8 V. LiFePO4 queda descartada.
  - **Caja (InfluxDB, desde 2026-04-12, sin verano todavía; el de 2026-27 no sirve hasta reinstalar la estación, ver [`calidad_de_datos.md`](./calidad_de_datos.md)):**
    - Máxima creíble de **40,0 °C**, el 27/09.
    - Caja − aire de +4,8 °C (mediana) y +8,4 °C (p90).
    - Mínima de **−7,0 °C**, con 39 días bajo 0 °C. **El corte de carga por frío es obligatorio.**
    - Los 59–83 °C de mayo y junio en `ds18b20_c` son basura de la época de juntas frías.
  - Hay pads NC de la huella de la Heltec debajo de la antena WiFi, y el keepout no cubre B.Cu.
- **Cambio a PCBA de JLC (2026-11-07):** todo el SMD en top, ensamblado Economic; Mau suelda sólo el THT. Sin módulos breakout. Satélites `sat_aire` (SHT45 + **BMP581**, porque el BMP390 está sin stock en JLC) y `sat_veleta` (AS5600). BOM con números LCSC en el §9 del doc: ~USD 80–85 la principal, ~USD 130–135 con las satélites, sin la PCB desnuda ni el flete. **Aduana: tope de 3 unidades de la misma especie por envío courier.**
- **Respuestas del 07/11 a la tarde:** satélites en el mismo pedido; JP3 en la cara inferior de la Heltec, mirando a la PCB, así que va keepout o ventana fresada debajo; BMP581 recomendado (comparación en el §8b del doc, falta confirmarlo). **Ventana de la caja ambigua** ("parte media, delantera, asoma por abajo"): confirmar con una foto o croquis antes de ubicar el VEML7700 (vista lateral). Los datasheets bajados por los agentes quedaron en `hardware-agents/fuentes/datasheets/`. El proyecto KiCad `kicad-weather_station_v2/` sigue sin commitear (trabajo en curso de Mau).
- **Siguiente:**
  - Mau arranca el esquemático en KiCad el fin de semana: estructura de hojas del §6 del doc, serigrafía a 1,0 mm, huella de la Heltec corregida.
  - Prueba del **ULP en lora-lab**, que bloquea congelar la PCB.
  - Continuidad del power-path de la V1.2 contra el esquemático V0.5.
  - I2C en GPIO26/37 con el TFT funcionando.
  - Aislamiento del repetidor I2C.
  - AS5600 por salida analógica.
  - Medir la caja.

## 🌩️ Granizo y lecturas no creíbles: backend `1.12.0` / frontend `1.15.0` (2026-11-01)

> ⏳ **Commiteado y pusheado, SIN desplegar.** Firmware y base sin tocar.

El granizo del 2026-10-31 desconectó el cable de los sensores core y fisuró los platos superiores. Mau va a reconstruir y a pasar a permanente lo provisorio de la V1.

| Hora (ART) | Qué pasó | Qué mostraba el dashboard |
|---|---|---|
| 14:13–16:51 | Campos ausentes. **No hay ningún cero guardado** | 0 °C / 0 % / 85,1 hPa: `getFloat` plegaba a 0 y el modo QNH sumaba el offset |
| 18:01–18:35 | Basura real del BMP085, por el mal contacto | 2309 hPa: 2223,92 + 85,18 |
| Desde 16:50 | **BMP corrido ~8 hPa**: QNH 1003 contra 1011 de la estación alemana de Mau | Curva suave y plausible |

⚠️ **La presión del 31/10 16:50 al 01/11 ~10:00 ART no sirve para calibrar nada.** El cociente QNH/estación pasó de 1,09778 (±0,0002) a ~1,093, y SHT31−BMP de +0,65 a +4,2 °C. La bornera de palanca se mojó. El 01/11 Mau acomodó los cables, sin recablear: el cociente volvió a 1,09777, la lectura coincide con la estación alemana y `bmp_suspect` no se activa. El contacto sigue siendo provisorio.

**Revisión antes del primer deploy (01/11), mismas versiones:** `Despike` pasó a mirar 10 lecturas por lado, porque la versión causal tomaba como referencia la basura al arrancar una racha. Reproducido sobre 19.122 minutos reales: 0 rechazos antes de la falla. Se agregaron `*_implausible` para un sensor trabado, y las reglas quedaron sólo en `sensorqc` (`FluxBelievable()`). Probado en contenedores desechables contra Influx de producción, y 14 mutaciones detectadas.

**Deuda:** el cliente de Influx corta a los 20 s y la vista de 14 d tarda ~13,8 s, así que el margen es de ~6 s y se achica con el bucket. La consulta de 30 d (tope de `hours`) ya da 500 por ese límite.

**Qué se hizo** (detalle en `internal/sensorqc/` y en el `CLAUDE.md` del backend):
- Lo ausente sigue ausente: `temperature`, `humidity`, `pressure`, `dewPoint` y los extremos diarios se omiten. Las tarjetas muestran "—" y el gráfico deja el hueco.
- Rango físico sobre lecturas crudas, antes de promediar.
- `Despike` sólo para presión: mediana de 5 lecturas previas, 2 hPa, reinicio tras 10 min. Por eso la presión de la historia se agrega en Go.
- QNH = estación × factor de altitud. Antes, una mala lectura movía toda la curva.
- `sensorIssues` en `/weather/current`: `sht31_missing`, `bmp_missing` (5 min respecto de la telemetría más nueva), `bmp_suspect`.

**Lo medido, para no re-derivarlo:**
- Temperatura y humedad **no** llevan filtro de velocidad: los saltos reales llegan a ~2 °C/min y ~15 %/min, y el SHT31 no dio basura en todo el día.
- Sobre 19.122 minutos, el umbral de 2 hPa no rechaza nada antes de la falla; 1,5 hPa rechaza 8 minutos reales. Sobre medias horarias da 54 falsos positivos de 334.
- Contra Influx de producción, 31/10: mínimo de T de 0 a 9,71 °C; máximo de presión de hoy de 2583 a 923,75 hPa; ventana de las 18:15 de 1324 a 912,44 hPa. Antes de la tormenta, el mayor desvío de la presión a 24 h es 0,019 hPa, y T no cambia.
- La query de 14 d subió de 11,9 a 13,6 s. Quedó por encima del tope de ~12 s del plan, pero la línea de base ya estaba en 11,9. Unificar lecturas con `toFloat()` da 15,2 s: **es peor.**

**Verificado:** tests de Go mutados (las 7 mutaciones detectadas), lint y build. Edge headless con el backend local contra producción, a 390 y 1568 px y en es/en: sin errores de consola ni desborde. La ausencia actual se probó con datos interceptados. El front `1.14.1` contra el backend nuevo no rompe, pero con un sensor ausente muestra la unidad sola, así que conviene desplegar los dos juntos.

**Siguiente:** desplegar (no hay acceso SSH a la Pi configurado desde esta PC), y recablear en la reconstrucción. La climatología de `pressuretrend` promedia unas 17 h de presión corrida sobre 120 días: es poco, y se va sola de la ventana.

## 📡 Exploración LoRa en `lora-lab` (fuera de este árbol) (2026-10-12)

Mau compró 2× Heltec Wireless Tracker V1.2 (ESP32-S3 + SX1262, banda HF
863–928) y un dongle Waveshare USB-TO-LoRa-HF (B) para evaluar LoRa como
reemplazo del WiFi. Toda la experimentación vive en
`D:/trabajo/my_projects/lora-lab/` (repo propio, sin remote): **no es parte
de la estación todavía**. Detalle completo en su README.

Lo que quedó medido:
- **Enlace:** 917 MHz, SF9, 10 dBm. Con la distancia real de la estación
  (~10 m, dos paredes) hay unos 70 dB de margen, y en 40 min con dos estaciones
  hubo 0 pérdidas del enlace (solo 3 choques entre estaciones).
- **El dongle interopera con las Heltec:** cabecera de 4 bytes descifrada;
  `AT+REBOOT`, no `AT+EXIT`, para aplicar la configuración.
- **PoC multi-estación:** el gateway es Python + dongle, con una cola de un
  comando por estación (el análogo del retained de MQTT). Telemetría, ventana
  RX tras cada uplink, comandos con ACK (`ping`, `int`, `svc`, `svcoff`,
  `reboot`, `pwr`) y el service mode con presupuesto acumulado.
- **Consumo:** dormida a 18.8 µA. Por ciclo, ~51 mA·s en SF9 y ~28 en SF7,
  con una ventana RX de 600 ms. La estación WiFi está en ~112 mA·s por ciclo.

⚠️ **Hallazgo que toca a esta estación (sin aplicar):** `RTC_DATA_ATTR` se
reinicializa en `ESP.restart()`, y `RTC_NOINIT_ATTR` sobrevive (medido en el
S3). `service_mode.cpp` y `live_mode.cpp` guardan su estado y sus acumuladores
como `RTC_DATA_ATTR`, aunque los comentarios dicen que sobreviven reinicios.
Lo probable es que después del OTA el camino de "resume" de service mode nunca
se tome, y que el presupuesto acumulado se pierda. Falta confirmarlo en el C3
con un reboot antes de migrarlo a NOINIT con magic, como ya hace `logging.cpp`.

Siguiente (decisión de Mau): prueba de campo a 2.5 km con una Heltec y un power
bank, para definir el SF. Arquitectura en evaluación: Pi 4 + dongle en una caja
estanca a ~4 m, con árboles en el medio, y la estación remota en un campo con
batería y panel solar. Para ponerla afuera conviene el dongle con TCXO (no la
versión "B"). El dongle escucha un solo SF, así que todas las estaciones usan
el mismo. En la estación remota el reposo pesa más que la radio.

## Acceso remoto por Telegram + Cloudflare — gateway preparado (2026-09-12)

Mau aprobó enlaces firmados de un solo uso, válidos 10 minutos, con sesión de
navegador independiente de 10 minutos y acceso remoto de solo lectura.

Configuración realizada por Mau y verificada durante la conversación:
- Worker `weather-gateway`, dominio público `weather.astronet.com.ar`; aún sirve Hello World.
- Origen `weather-origin.astronet.com.ar` por túnel local a nginx de la Pi en puerto 80.
- Access Service Auth limitado al token `weather-worker-origin`.
- `cloudflared` valida JWT para equipo `momochis` y AUD de la aplicación.
- Config validada, servicio reiniciado sano. Origen sin credenciales: Access 403;
  con service token: HTTP 200 y backend `1.11.0`.
- Secrets del Worker guardados por Mau: ORIGIN_CLIENT_ID, ORIGIN_CLIENT_SECRET,
  LINK_SIGNING_SECRET. Sus valores NO están en este repo ni fueron compartidos.
- Telegram existente se integra mediante n8n (luces/rutinas del hogar).

Nuevo directorio `weather-gateway/` en repo raíz: Worker, Durable Object SQLite,
validación HMAC, cookies HttpOnly/Secure, redención atómica, proxy con allowlist
de API meteorológica y comandos de prueba. Sin despliegue remoto.
8 tests pasan (incluye workerd/Miniflare con SQLite real), y
`wrangler deploy --dry-run` pasa. Dependencias fijadas en package-lock.json.

Siguiente: login de Wrangler en la cuenta de Mau y despliegue guiado;
probar un enlace real. También falta adaptar UI remota (ocultar mantenimiento,
desactivar polling de service/state, mostrar expiración) y conectar n8n con
allowlist de sender ID/chat privado y sin persistir tokens en ejecuciones.
Backend/frontend/firmware no se modificaron en esta tanda.
Ver `weather-gateway/README.md` para contrato de firma y límites.


## 🔍 Revisión del punto de rocío: la fórmula está bien, la climatología de la quincena no (2026-09-06)

> Frontend **1.14.1** (sin desplegar aún). Backend y firmware sin tocar.

Mau preguntó por qué las líneas de temperatura y punto de rocío **nunca se cruzan**, habiendo visto formarse rocío: ¿la ecuación está mal, o hay un problema de sensores? Ninguna de las dos.

### La fórmula es correcta — verificada, no supuesta

`internal/dewpoint` (Magnus, 17,27 / 237,3) contrastada contra la inversión numérica de **Buck (1996)**, la referencia moderna de presión de vapor de saturación: **desvío máximo 0,049 °C** en todo el rango −5…30 °C × 40…100% HR. El SHT31 aporta ±2% de HR, que ya son ±0,3 °C de rocío — la fórmula aporta seis veces menos error que el sensor.

También verificado el emparejamiento, que es donde estas cosas se rompen: `temperature_c` y `humidity_pct` salen **los dos del SHT31** (`sensors.cpp:188-189`), sin mezclar la T del BMP085. Una HR sólo significa algo con la temperatura a la que se midió.

### Cruzarse es imposible, y no es una propiedad del sitio

HR ≤ 100% ⇒ Trocío ≤ T, siempre. Ya hay un test que lo fija (`TestCelsiusNeverExceedsAirTemperature`). **Lo que informa es el ancho de la franja, no un cruce que no puede ocurrir.**

Y el rocío no espera a que se junten: **se forma sobre superficies, no en el aire**. Pasto y chapa radian a un cielo nocturno mucho más frío que el aire y quedan **3-5 °C por debajo** en noche despejada y calma, así que llegan al punto de rocío con el aire todavía lejos. Margen de 2-4 °C a 1,5 m y pasto mojado abajo son la misma noche.

### La quincena no era la estación

Los umbrales de las vistas de rocío y humedad se habían calibrado sobre **una quincena que resultó inusualmente seca**. Recalculado sobre **5,5 meses del InfluxDB del NAS** (13.399 medias de 15 min, 25/03 → 06/09, la misma grilla que sirve `recentWindowMin`):

| | quincena | 5,5 meses |
|---|---|---|
| piso del margen T−Trocío | 1,31 °C | **0,41 °C** |
| margen < 1 °C (línea clásica de niebla) | 0,0% | **8,2% del tiempo** |
| margen < 2 °C | 20% | **40,3%** |
| techo de HR | 91,1% | **97,29%** |
| rocío bajo cero | 48,3% | **20,4%** |
| mediana de HR | 77,6% | 83,5% |

Por noche (141 noches con datos): el mínimo nocturno baja de 2 °C en el **89%** de las noches y de 1 °C en el **26%**. Las líneas sí se pegan — la quincena simplemente no tenía ninguna de esas noches.

### La evidencia de que los sensores miden bien

Tasa de enfriamiento nocturno según el margen, sobre todo el registro:

| margen | dT/dt |
|---|---|
| 3–6 °C | −0,78 °C/h |
| 1,5–3 °C | −0,48 °C/h |
| 0,75–1,5 °C | −0,40 °C/h |
| < 0,75 °C | −0,385 °C/h |

**El enfriamiento se frena a la mitad al acercarse a saturación**: es el freno del calor latente, la firma física del aire saturando de verdad. Un sensor con offset fijo o un techo artificial no la produciría — la curva se vería igual en todos los rangos.

Sobre el techo de 97,3%: dentro de la spec del SHT31, y aun asumiendo un sesgo seco de 3% **el rocío se movería 0,45 °C**. No explica un margen de 2-4 °C. La brecha es física, no instrumental.

Descartado también que la agregación la ensanche: grilla de 15 min y de 60 min dan el mismo piso (0,41 vs 0,42 °C) y el mismo 8,2% bajo 1 °C — el margen se mueve despacio de noche.

### Qué se cambió

- **`DewPointDetail.jsx`**: el bloque que justificaba los umbrales decía que la línea de 1 °C "nunca puede disparar" — reescrito con los números de 5,5 meses. **`NEAR_C` sigue en 2 °C y `DAMP_C` en 5 °C**, ahora por una razón mejor: es la línea operativa de rocío y niebla, y parte el registro en tercios usables (40% cerca / 28% húmedo / 31% seco). El comentario de `FROST_C` pasa de 48,3% a 20,4%.
- **JSDoc del componente**: explica por qué las líneas no pueden cruzarse y por qué el rocío se forma igual — la pregunta que originó todo esto, contestada donde se va a volver a hacer.
- **`pairIntro` (es/en)**: decía *"cuando se juntan se forma rocío"*, que es justo la idea equivocada. Ahora dice que no se cruzan nunca y que el rocío se forma sobre superficies 3-5 °C más frías.
- **`HumidityDetail.jsx`**: el techo de 91,1% pasa a 97,3% (y el dominio del eje, de 20-91 a 20-97). **`DAMP_PCT` se queda en 80%** — parte 57/43 sobre el registro real, y mover un número que se viene leyendo hace meses para ganar 6 puntos de balance no vale la pena.

**Nada de esto toca el cálculo**: `internal/dewpoint` queda como estaba, porque está bien.

---

## ✅ Vistas de detalle por indicador y tendencia barométrica — DESPLEGADA (2026-08-21)

> ✅ **En producción: frontend `1.14.0` / backend `1.11.0`.** Firmware sin tocar en `1.18.0`.
>
> Verificado el 2026-08-21 contra la Pi: `/api/v1/version` devuelve `1.11.0`; el bundle servido es `index-DuB-Z4GB.js` + `index-Ci_x-KEt.css`, **hash idéntico al build local**; `stats/daily` trae `pressureTrend`, `pressureChangeHPa3h` y las 24 horas de `pressureTide`; y la historia trae `dewPoint` en cada punto.

La reorganización que Mau planteó: **Home = lo que se mira de un vistazo, modal = el detalle ampliado**. Las cuatro tarjetas (T/H/P/PR) abren una vista dedicada, y las tarjetas se "descargaron" de todo lo que pedía comparar dos números.

### 🔑 El hallazgo que decidió la mitad del trabajo: la marea atmosférica

La presión tiene un ciclo diario grande, regular y **que no es tiempo** — la marea semidiurna S2 con su componente diurna, movida por el calentamiento solar de la atmósfera. Medida sobre **119 días locales completos** de esta estación:

| hora local | offset (hPa) | |
|---|---|---|
| 00:00 | **+1,263** | máximo |
| 06:00 | −0,497 | mínimo secundario |
| 10:00 | +0,693 | máximo secundario |
| 16:00 | **−1,677** | mínimo |

**2,94 hPa de pico a pico, todos los días, en horario.** La forma de manual: máximos cerca de 10 y 22 local, mínimos cerca de 04 y 16.

La consecuencia es todo el punto. El cambio horario mediano es 0,387 hPa/h y **la marea sola aporta ~0,46 hPa/h** en la caída de la tarde y la subida de la noche. Un badge sin corregir diría *bajando* todas las tardes y *subiendo* todas las noches pasara lo que pasara — un reloj caro. Corregirla baja la mediana horaria a 0,268 y la de 3 h de 1,100 a **0,679 hPa**: cerca de un tercio de lo que un indicador ingenuo reportaría como tiempo es marea.

**No hay fallback sin corregir, a propósito.** Si no hay climatología el par sale del payload y la tarjeta no muestra tendencia.

### ⚠️ Datos de presión corruptos en el histórico — explicados

Lecturas de **14031, 5709, 2484 y 624 hPa**. El **1,1%** de las medias horarias de cinco meses cae fuera de rango físico, **once de ellas el 2026-06-28** (ese día entero tiene mediana de 981 hPa contra los ~926 normales).

**Causa, según Mau: cold joints de la primera versión del nodo en perfboard. Ya resuelto** — y los datos lo confirman: los outliers van del 15/4 al **3/7** y no hay ninguno después.

No es académico: un solo 14031 arrastra la media de ese día ~580 hPa, y **la primera climatología que calculé, sin filtro, reportaba una "marea" de 109 hPa con pico a las 17**. Absurda a simple vista, que es lo único que la delató. De ahí el filtro de plausibilidad en `pressuretrend`, deliberadamente ancho (850–1000 hPa): separa lo físicamente imposible de lo inusual, no ajusta a lo que esta estación registró.

> Dos hipótesis que descarté midiendo, para que nadie las re-derive: **no** hay cambio de régimen en el campo (las medianas diarias corren 908–938 hPa los cinco meses, así que `pressure_hpa` siempre fue presión de estación), y mi primer método de climatología —media móvil por índice— estaba mal: andaba sobre 14 días continuos y se rompía sobre 5 meses porque cruzaba los ~600 huecos horarios. Ahora corta por día local.

### El punto de rocío sí podía tener gráfico

La premisa de arranque era que no, por no estar almacenado. Es una **función pura de T y HR**, las dos guardadas desde marzo, así que la serie histórica se reconstruye entera. Sale por `internal/dewpoint`, la única implementación, para que no pueda discrepar con la lectura en vivo.

Va como puntero y no como float: **0 °C es un rocío corriente acá** (mediana 0,2 sobre la quincena), así que plegar una lectura ausente a 0,0 pondría un punto plausible y equivocado en el medio del dato.

Los umbrales salieron de los datos, no de un manual:

- **El umbral clásico de niebla no servía.** El de manual es margen < 1 °C; acá dispara **0,0% del tiempo** — el margen nunca bajó de **1,31 °C** en dos semanas. Es el mismo hecho que la vista de humedad ve desde el otro lado cuando topa en 91%. La línea que informa está a **2 °C, 20% del tiempo**.
- **El rocío está bajo cero el 48% del tiempo**: no es un caso borde, y significa que lo que se formaría es escarcha.

> ⚠️ **Estos dos números salieron de una quincena seca y no eran de la estación — corregidos el 2026-09-06 sobre 5,5 meses.** El margen sí baja de 1 °C (8,2% del tiempo, piso 0,41 °C) y el rocío bajo cero es 20,4%, no 48%. Ver la sección de arriba.

### Otros números que decidieron contenido

- **Humedad**: mediana 77,6%, p75 84,8%, así que el umbral de "aire húmedo" quedó en **80%** — parte la ventana cerca de 45/55, que es lo que hace que la cifra informe. El máximo de 91,1% de la quincena **es real, no un techo del sensor**: los valores se acercan de forma continua y todos distintos. (Correcto en cuanto a que no hay clipping, pero 91,1% era el techo *de la quincena*: sobre 5,5 meses la HR llega a **97,3%** — ver la sección del 2026-09-06.)
- **Temperatura**: la amplitud diaria promedia **sólo días completos** (≥20 horas). Las ventanas casi siempre arrancan y terminan a mitad de día, y un día parcial subestima su propia amplitud — promediarlos hacía la cifra una propiedad de cuándo miraste.

### La agregación en dos etapas, ahora también en la historia del dashboard

`1.10.0` lo arregló para los sparklines de service mode y dejó afuera las dos consultas de historia. Medido sobre 14 días, una etapa contra dos:

| ventana | temperatura | presión |
|---|---|---|
| 15 min (historia reciente) | media 0,036 · **máx 0,704 °C** | media 0,015 · máx 0,375 hPa |
| 1 h (vista de día) | media 0,070 · **máx 1,612 °C** | media 0,021 · máx 0,619 hPa |

**1,6 °C en la vista de día es lo que decidió.** Y 0,375 hPa es del mismo orden que el movimiento real de una hora, así que la tendencia no podría bandearse por encima de su propio artefacto. Cuesta **17% en el peor caso** (14 d pasó de 7,57 a 8,83 s).

> Las ventanas **no** se escalan a un presupuesto de puntos como `windowMinFor` hace para los sparklines. Aquellos gastan 150 puntos en dibujar una forma; estos gráficos se leen por sus extremos, y una ventana más ancha reportaría el máximo de un promedio de dos horas como el máximo.

### Decisiones de vista

- **Modal sobre `<dialog>` nativo**, como `ConfirmDialog`: focus trap, Escape y fondo inerte vienen con el elemento. Los hijos **no** se renderizan con el modal cerrado — un `ResponsiveContainer` adentro de un `display:none` mide cero, la misma pared que las tabs de service mode.
- **El toolbar vive afuera del cuerpo que scrollea.** Adentro y sticky, la fila de tarjetas asomaba por encima y se leía como dos filas superpuestas.
- **Los extremos de hoy son una línea, no tarjetas.** Corren desde medianoche local y los de la ventana no: a 24 h se parecen y nunca son iguales, a 7 d no tienen nada que ver (11,7 °C contra 25,1 el mismo día). Como tarjetas se leían como más de lo mismo diciendo algo de otro alcance.
- **El gráfico de marea usa la climatología del backend**, no una calculada sobre la ventana. Dibujarla localmente fue el primer intento y salió con el mínimo cerca de las 04 en vez de las 16 — parecía una marea y era el registro de qué frentes cruzaron esa quincena. `MinDaysForClimatology` vale 30 por eso.
- **El detalle de rocío no muestra amplitud diaria.** La temperatura oscila porque sale y se pone el sol; el rocío es una propiedad de la masa de aire y su amplitud mide sobre todo si pasó un frente.
- **El switch QNH/estación se mudó al modal.** Era la colisión de clicks que la tarjeta tenía: dos targets propios y volverla clickeable entera hacía que el caption hiciera una cosa y 3 px a la izquierda otra. Con el switch afuera, el mecanismo `variants` de `StatCard` quedó sin usuarios y se fue.

### Verificado

- **Contra InfluxDB de producción** con backend local: climatología desde 2714 medias horarias, marea **2,98 hPa** pico a pico. `pressuretrend.Build` corrido sobre las 2993 medias reales **reproduce el cálculo independiente en awk hasta el último dígito en las 24 horas**.
- **Rocío a mano**: T=10,68 °C con 67,6% da 4,94 °C, coincidente.
- `go build`, `go vet`, `go test` (10 paquetes), `npm run lint` y `npm run build` limpios. Los 4 archivos que marca `gofmt` son preexistentes.
- **Paridad de claves EN/ES** en los dos namespaces, consola limpia en ambos idiomas.
- **0 desborde horizontal** a 390 y 1568 px en las cuatro vistas.
- El modal cierra con `display:none` y el cuerpo vacío; el switch propaga a la tarjeta y a los extremos de hoy (1.026,1 → 934,8 hPa).

### Deuda anotada

- **`PORT` es nuevo en el backend** (default 8080, sin cambios para Docker). Existe porque el 8080 de esta máquina lo tiene un proceso java ajeno al proyecto.
- **El día 2026-06-28 sigue corrupto en InfluxDB.** Hoy no molesta porque el rango máximo del dashboard es 14 d y el filtro de la climatología lo descarta, pero está ahí.
- **La query de 14 d tarda 8,8 s.** El `every` de la historia es fijo, así que a más historia en el bucket más caro el mismo resultado. `windowMinFor` lo arreglaría al costo de perder resolución en los extremos — la decisión está tomada al revés a propósito, pero conviene revisarla si sigue subiendo.
- **La grilla de tarjetas del detalle cae 5+1 en desktop** cuando una vista tiene 6. Hoy ninguna las tiene; si alguna vuelve a crecer, aparece.

> 🔎 **Trampa del entorno, ya pisada dos veces**: `sed -i` y `perl -i` reemplazan el archivo por rename y el watcher de Vite se pierde el cambio — sirve un módulo mezclado, con parte de la edición aplicada y parte no, y el `?t=` congelado. Se diagnostica con `curl` al módulo comparando contra el disco, y se arregla reiniciando el dev server. Para JSX conviene editar con herramientas que escriban en el lugar.

## ✅ Gráficos del gabinete y de señal WiFi — DESPLEGADA (2026-08-21)

> ✅ **Al cerrar esta tanda corría frontend `1.13.0` / backend `1.10.0`** — superado el mismo día por la tanda de arriba (`1.14.0` / `1.11.0`). Firmware sin tocar en `1.18.0`.
>
> Verificado el 2026-08-21 contra la Pi: `/api/v1/version` devuelve `1.10.0`; el bundle servido es `index-BF4uglXk.js` + `index-q9n-BG2L.css`, **hash idéntico al build local**, con `1.13.0` embebida; `/service/enclosure-trend?hours=24` y `/service/wifi-trend?hours=24` responden `200` con datos reales (23,8 kB y 14,3 kB, ~150 ms).
>
> Se desplegaron los dos juntos, que era el requisito: el frontend llama endpoints que sólo existen en el `1.10.0`.

Los dos gráficos que la reorganización en tabs había dejado lugar para. Caen en la tab **Estado**, que queda en 2×2: batería ↔ salud, gabinete ↔ WiFi.

### 🔑 El hallazgo que decidió el diseño: el 73% de las muestras son de sesiones live

De **29.120 muestras guardadas en 7 días, 21.321 vienen de sesiones live** publicando cada 5 s en vez del ciclo normal de ~64 s. Un `aggregateWindow(mean)` por ventana promedia **filas**, así que una hora que contiene una sesión live de diez minutos es ~90% esa sesión por conteo: su "media horaria" es en realidad la media de esos diez minutos con el timestamp de la hora puesto encima.

Medido sobre la sonda del gabinete, una etapa contra dos:

| | desvío |
|---|---|
| medio | 0,09 °C |
| **peor hora** | **3,19 °C** |

Y las horas que divergen **se agrupan en 14:00Z y 22:00Z, todos los días** — las sesiones automáticas. Sesgo sistemático a horas fijas, no ruido.

**El sparkline de batería arrastraba exactamente la misma query desde el `1.0.0`.** Ahí el peor caso es **0,029 V** y el medio 0,0016 V, o sea invisible: los volts del pack no se mueven adentro de una ventana. El bug siempre estuvo en la query; lo que cambió fue la señal. Por eso `aggregateEvenly()` es compartido y la batería se migró también — la alternativa era que lo nuevo fuera la excepción correcta a un default equivocado, que es la forma que después se copia al revés.

> Es la misma lección que `batteryLiveWindow` y el anillo de presión ya documentan desde el otro lado: **una ventana medida en muestras cambia de significado cuando cambia la cadencia.** Aquellos la arreglaron midiendo la ventana en tiempo; esta le da un voto a cada minuto antes de promediar.

### 🔧 Dos rótulos que estaban mal, corregidos

- **El DS18B20 está DENTRO de la caja.** `config.h` decía `// OneWire outdoor temperature` y nunca fue cierto del hardware desplegado. El backend ya lo rotulaba `DS18B20 (enclosure)`, el firmware lo usa como referencia para validar al DHT22 —que sólo tiene sentido si respiran el mismo aire— y los datos lo confirman: media 15,5 °C pegada al DHT22 (15,1) contra el SHT31 exterior en 12,7. Corregido en el repo del firmware; **son sólo comentarios, no hace falta reflashear.**
- **Es un DHT22, no un DHT11.** `_dht(PIN_DHT22, DHT22)`. El campo MQTT `dht11_temp_c` es un nombre heredado del sensor viejo. **Renombrarlo NO se hizo y no conviene a la ligera**: tocaría firmware, backend e InfluxDB a la vez y partiría la serie histórica.

### Las dos sondas del gabinete no son redundantes

Era la premisa a corregir. De noche coinciden en **0,09–0,19 °C, plano los 7 días**. Pero a las **10:00 local se separan 1,12 °C de media, con el 62% de los minutos pasando 0,4 °C**, y la brecha decae hacia el mediodía. Es el sol cargando la caja: el DS18B20 es un TO-92 pelado sin masa térmica y sigue al aire; el DHT22 vive en una carcasa plástica ventilada y llega tarde.

**Así que la brecha entre las dos líneas es una lectura en sí misma: cuánto se está calentando la caja en ese momento.** La línea secundaria gana un trabajo propio en vez de ser una copia.

> **Los sensores están sanos.** `config.h:383` deja anotado un baseline (±0,4 °C, mediana −0,1) y pide re-correr la query para detectar regresión. Re-corrida: el acuerdo nocturno —la comparación libre de transitorios— está plano toda la semana. Lo que parecía degradación día a día es estacional, el sol subiendo.

**El DS18B20 corre a 9 bits** (`sensors.cpp:91`, `setResolution(9)`): la serie cruda no contiene otra cosa que múltiplos de 0,5 °C. En el gráfico no se ve porque el backend promedia minutos, pero **el valor instantáneo del panel sí salta de a medio grado**. El reparto real es: la sonda es rápida y gruesa, el DHT22 es fino y lento.

### Decisiones de gráfico

- **Un solo hue para las dos sondas**, separadas por peso (2,2 px sólida contra 1,2 px punteada al 50%). Un tinte más claro se probó primero y **leía como un segundo color** —que es justo la afirmación que no queremos hacer— y encima no se veía subordinado: sobre fondo oscuro un rojo más claro es *más* prominente, no menos.
- **El punto de rocío no entró como cuarta línea.** El margen midió 5,8–8,0 °C toda la semana; una línea entera para algo que nunca pasa pesa más de lo que informa. Va como lectura en el encabezado, con ícono y texto además del color.
- **RSSI como banda, no como línea.** Dos semanas de medias diarias entran en **4,5 dB** — la media sola dibuja una horizontal. Lo que hace fallar un publish son los malos momentos, y esos viven en el min/máx de cada ventana (p05 = −73 dBm contra media −67,7).
  > Consecuencia de las dos etapas, visible en el payload desplegado: el min/máx de la banda es el del **minuto** más bajo/alto, no el de la muestra suelta más baja/alta. En ciclo normal (~1 muestra por minuto) son lo mismo y los valores salen enteros —`-69`, `-70`, `-75`—; durante una sesión live (12 muestras por minuto) el minuto promedia y aparecen fraccionarios —`-71,25`, `-68,42`—, con la banda apenas más angosta que los extremos crudos. Es el precio de que cada minuto valga lo mismo, y es el correcto: un pico de 5 s no debería ensanchar la banda de una hora entera.
- **Dos gráficos apilados y no dos ejes** en la tarjeta del gabinete. Dos escalas en un plot dejan inferir cruces que son artefacto de dónde se fijó cada escala.
- **El eje de humedad va padeado alrededor del dato**, no de 0 a 100: la caja nunca salió de 45–70% y un eje anclado en cero gasta dos tercios del alto en estados que no puede alcanzar mientras aplasta el movimiento que sí hay.
- La paleta pasó el validador en todo lo que decide legibilidad (**ΔE 20,6 protanopía, 30,1 visión normal, contraste ≥3:1**). El único FAIL es la banda de luminosidad del sistema de referencia, y **la app entera está fuera de esa banda** — cambiar sólo estos dos gráficos los habría desacoplado del resto.

### ⚠️ La trampa que casi pasa por buena: la animación de Recharts nunca terminaba

Los gráficos nuevos se veían **vacíos**, con el marco y los ejes dibujados y ninguna línea. Recharts dibuja una línea animando `stroke-dasharray` de `"0, largoTotal"` al patrón real, y estos paneles **re-renderizan con cada push del SSE, ~1 vez por segundo**: la animación se reiniciaba más rápido de lo que tardaba en terminar y el gráfico quedaba clavado en su primer frame. Medido: el trazo principal decía `stroke-dasharray: "32.15px 987.76px"` — **32 px dibujados de una línea de 1020**.

Se ve *exactamente* igual que un gráfico sin datos, que es por qué no se detectó mirando capturas. Salió midiendo el `d` y el `getBBox()` de los `path`. Arreglo: `isAnimationActive={false}` en todas las series nuevas.

> El de batería sobrevive con la animación prendida porque cuelga de `measuredAt`, que se mueve una vez por ciclo de telemetría. Estos cuelgan del reloj del nodo y se re-animarían cada 5 s durante una sesión live.

### Verificado

- **Contra el InfluxDB de producción**, backend local con `MQTT_CLIENT_ID` pisado: de **51 ventanas** comparadas contra una query Flux directa, la única que difiere es la primera de la referencia —la que el `range` recorta a la mitad—. Las otras 50 coinciden hasta el float.
- **Tests del helper mutados** contra la implementación de una sola etapa: colapsarla rompe dos tests. No son vacuos.
- **Sin desborde en 8 anchos** de 360 a 1400 px, con los 4 gráficos presentes en todos.
- **El gateo por tab anda**: 0 curvas con la tab oculta, 4 al volver.
- `go build`, `go vet`, `go test` (9 paquetes), `npm run lint` y `npm run build` limpios. Los 3 archivos que marca `gofmt` son preexistentes, de `ab0cfb2`.

> 🔎 **Una medición mía dio un falso negativo y conviene no repetirla**: probar 8 iframes a la vez dispara 24 queries concurrentes contra el Influx local, y los gráficos salen vacíos por timeout, no por bug. Con un iframe solo, 6 curvas y 0 desborde. Medir de a uno.

### Deuda anotada

- **`package-lock.json` se sincronizó solo** esta vez: se usó `npm version minor` en vez de editar `package.json` a mano, que era la causa de la desincronización anotada en la tanda anterior. Conviene que quede como la forma de bumpear.
- **La leyenda del gráfico de temperatura lista al DHT22 antes que al DS18B20** y no sigue ni el orden de render ni un `payload` explícito (se probó, lo ignora). Se dejó así a propósito: los rótulos cargan la jerarquía («sonda» contra «atrasado») y el gráfico ya es inequívoco por peso.
- **Las series nuevas no extienden con el anillo del bridge**, a diferencia de la batería. Durante una sesión de service mode el nodo no publica telemetría, así que queda un hueco de hasta una hora en el borde derecho. Deliberado: la batería es lo que se mira *mientras* se decide flashear, esto no, y cubrirlo costaría un anillo por campo.
- **La tarjeta de salud del nodo queda con un hueco grande** cuando se estira para igualar a la de batería. Preexistente de la tanda de tabs, no se tocó.

## ✅ Service mode en tabs — DESPLEGADA (2026-08-20)

**Al cerrar esta tanda la Pi corría frontend `1.12.0` y backend `1.9.0`** — superado desde el 2026-08-21 por la tanda de gráficos de arriba (`1.13.0` / `1.10.0`). Confirmado por las tres vías de siempre: el hash del bundle servido (`index-BSn1Z00V.js` y `index-CDtc7Tlv.css`, idénticos al build local), la versión embebida en ese bundle (`1.12.0`) y el endpoint de versión (`{"version":"1.9.0"}`). **El firmware no se tocó: sigue en `1.18.0`.**

> **Los dos podían desplegarse por separado** — `normalCycleSec` es aditivo y el frontend cae a su `FALLBACK_CYCLE_SEC` contra un backend viejo, probado contra el `1.8.0` de la Pi. Se desplegaron juntos igual.

Los tres checkpoints están hechos. El plan completo vive en `C:\Users\maulp\.claude-personal\plans\optimized-jumping-snowflake.md`.

### Lo que motivó la reorganización

La vista había crecido por acumulación: **siete tarjetas sueltas en una pantalla**, una por sesión. El `LogPanel` ya nacía colapsado para no aplastar al resto, que es la señal de que se quedó sin lugar. Mau quiere agregar **gráficos de temperatura/humedad de la caja estanca** (los sensores ya publican `dht11_temp_c`, `dht11_hum_pct`, `ds18b20_c`) y un **histórico de señal WiFi** — y sumarlos al layout viejo lo empeoraba. La separación es requisito previo.

### La arquitectura, decidida con Mau

| Tab | Contenido | Futuro |
|---|---|---|
| **Estado** | Salud del nodo, sensores, anomalías de `boot_count`, batería + tendencia | temp/hum de la caja, histórico de RSSI |
| **Control** | Wizard de OTA, live mode, consola de comandos | |
| **Logs** | `LogPanel` completo | |
| **MQTT** | Visor de payloads | |

Más una **franja fija** sobre las tabs (chip de estado del nodo + visto por última vez + próximo esperado) e **indicadores** en las tabs: un punto cuando hay captura corriendo, live mode corriendo o un comando retenido.

### 🔑 La decisión que no conviene revertir: las tabs ocultan, no desmontan

Los `tabpanel` inactivos usan el atributo `hidden`, **no** render condicional. Razón concreta: `LogPanel` guarda en `pending` la espera de confirmación de un comando de captura, con un `setTimeout` de 4 min, y **no hay nada que la reconstruya desde el servidor**. Desmontar borraría el spinner con el comando todavía en vuelo y **rehabilitaría los botones Arrancar/Detener encima de uno sin confirmar**. Además `BatteryPanel` re-consultaría InfluxDB en cada cambio de tab.

**No cuesta nada**: los siete paneles ya re-renderizaban en cada push del SSE, así que mantenerlos montados es exactamente el comportamiento de antes. Verificado: cambiar de tab dispara **cero llamadas de API**, y el rango del sparkline elegido antes de irse sigue elegido al volver.

> Desmontar sería una optimización posible, pero exige antes subir `pending` fuera de `LogPanel`.

### ⚠️ La trampa que esto destapó, y que va a volver con los gráficos nuevos

**Un gráfico dentro de una tab oculta no se re-mide.** `ResponsiveContainer` de Recharts se dimensiona contra su padre, y un padre en `display:none` no mide nada: si la ventana cambia de ancho mientras la tab está oculta, al volver el gráfico conserva el ancho viejo. Medido: **611 px de gráfico dentro de un viewport de 375 px, 273 px de desborde de página**.

El arreglo es que el gráfico se construya **sólo mientras su tab se muestra** (`active` como prop). No pierde nada, porque la serie y el rango viven en el estado del panel. **Los gráficos de la caja estanca y de RSSI caen en la tab Estado, así que van a necesitar lo mismo.**

### Bug preexistente arreglado de paso, verificado contra el nodo

**`LivePanel` leía `state.retained`, un campo que el backend nunca sirvió** — es `retainedCmd`, como ya lo leían bien `OtaWizard` y `LogPanel`. Confirmado contra el payload real: la clave `retained` **no existe**. O sea que `isArmed` y `otherCommand` estaban clavados en `false`, y se perdían el badge "armado · esperando el despertar" y —más grave— **el guard que evita que un `live` pise un `maintenance` retenido**, la misma clase de bug que este documento ya registra para `log_on`.

### Pasada de revisión visual, ya con las tabs terminadas

Con las cuatro tabs andando, la tab **Control** eran tres tarjetas de ancho completo (1628 px) y ~225 px de alto cada una: todas apaisadas, con el contenido pegado a la izquierda. **Live mode y la consola median 224 y 237 px** — el mismo argumento de pareo que Estado ya usa para batería ↔ salud — así que van lado a lado. Quedan en 806 px y 256 px parejos, y la tab baja de **719 a 498 px**. El wizard se queda con las dos columnas: tiene el tracker de pasos y la prosa para llenarlas.

**Los topes de ancho se midieron después del pareo, no antes.** Con las tarjetas ya en 806 px, la grilla de stats de live (765 px) y el campo de JSON crudo (645 px) quedaron razonables solos. **El único que hizo falta topar fue el slider de timeout**, que vive en el wizard de ancho completo: media 1587 px para un rango de 1 a 60 min —27 px por minuto— con el handle a una pantalla de distancia del número que setea. Topado en 22rem.

> ⚠️ **Trampa de JSX que tiró el dev server**: un `{/* comentario */}` **antes del elemento raíz de un `return`** es un segundo hijo, no un comentario sobre él. Va arriba del `return`, como comentario de línea.

**Decidido no hacer**: los párrafos explicativos siguen corriendo a ancho completo en el wizard (~200 caracteres por línea). Topar la medida de lectura toca toda la vista y no sólo esa tab; decisión de Mau fue parar en el pareo y los anchos de control.

### Layout de teléfono, medido

La franja y la barra son puro chrome, y entre las dos se comían **228 px de un viewport de 780** antes de la primera tarjeta. Las cuatro tabs con sus íconos miden 391 px contra los 343 que deja un teléfono de 390: wrapeaban a una segunda fila. Con padding y tipografía más ajustados quedan en **321 px — una fila, con los íconos, sin sacar nada**. Chrome total: **147 px a 390, 98 px a 600**. A 360 px vuelve a wrapear, que es el fallback buscado en vez de esconder una tab detrás de un scroll horizontal.

> 🔎 **La trampa de CSS**: la media query tenía que ir **después** de las reglas base de `.svc-tab`, no antes. Misma especificidad, así que decide el orden de fuente — arriba de ellas matcheaba igual y **perdía en silencio**. Costó una pasada de medición darse cuenta.

### Accesibilidad, verificada

Sólo la tab seleccionada es tabulable (roving `tabIndex`); Tab desde la barra cae dentro del panel visible; flechas y Home/End se mueven con wrap y arrastran la selección; y un botón dentro de una tab oculta **rechaza el foco** (`display:none`, confirmado con `checkVisibility()` y con un intento real de `focus()`).

> Una sonda mía dio un falso positivo acá y conviene no repetirla: contar focuseables con `offsetParent !== null` **no sirve** — `offsetParent` no existe en `SVGElement`, así que los nodos del gráfico de Recharts con `tabindex` pasaban el filtro. Usar `checkVisibility()`.

### Deuda que apareció de paso

**`package-lock.json` decía `1.6.0`.** Venía desincronizado de varios bumps atrás, porque bumpear acá siempre fue editar `package.json` a mano y no `npm version`. Sincronizado a `1.12.0` — el `CLAUDE.md` del frontend afirma que el campo de `package.json` es la única copia, y eso había dejado de ser cierto en silencio.

## ✅ El panel de logs pregunta el ciclo en vez de asumir 64 s — DESPLEGADA, backend `1.9.0` (2026-08-20)

Era la deuda anotada dos veces en este documento: `CYCLE_SEC = 64` hardcodeado en `LogPanel.jsx`, alimentando las estimaciones de ventana de captura (`~19,5 h` / `~8,0 h` / `~2,7 h`), mientras el nodo reporta su propio `next_s` desde el firmware `1.18.0`.

**`expectedIntervalSec` no servía como fuente, aunque parezca el candidato obvio.** Es contextual: vale 30 s con el nodo en service mode y 5 s en live. El panel habría mostrado `~1,5 h` en vez de `~19,5 h` justo cuando tenés la sesión abierta, que es cuando se lee.

**Backend**: `NodeHealth` gana `normalCycleSec`, escrito **sólo desde telemetría no-live** (`next_s + wakeOverheadSec`), así que ni una sesión live ni una de service mode lo pisan. El mismo valor corrige un segundo lugar donde vivía el 64: la cuenta regresiva **después** de `service_mode_ended`.

**Verificado en campo con el nodo en una sesión live**, que es el caso discriminante: `expectedIntervalSec = 5` contra `normalCycleSec = 64`. Tests en `normal_cycle_test.go`, mutados contra la implementación ingenua para confirmar que no son vacuos.

**Frontend**: el `64` sobrevive como `FALLBACK_CYCLE_SEC` para un backend viejo, y el texto **dice cuál de los dos está usando** en vez de afirmar que una suposición es una medición. Probado contra el `1.8.0` de la Pi: cae al fallback sin romper nada.

**Confirmado sobre el build desplegado, y de casualidad en el caso que importa:** al verificar el deploy había una sesión live corriendo, así que `/api/v1/service/state` devolvió `expectedIntervalSec: 5` contra `normalCycleSec: 64` en el mismo payload. Esa divergencia es literalmente la razón de ser del campo, y quedó vista en producción y no sólo en un test.

## ✅ El desborde horizontal de service mode — DESPLEGADA, frontend `1.12.0` (2026-08-20)

La vista arrastraba **63 px de scrollbar horizontal a todo ancho**. La causa: `.svc-tip::after` se oculta con `visibility`, **no con `display`**, así que un tooltip invisible **igual ocupa layout**, y los que pasaban el borde derecho estiraban el área scrolleable de forma permanente.

Dos mitades, y ninguna cubre a la otra:

- **`scale: 0` en reposo** saca la caja oculta del cálculo sin perder el fade. Tiene que ser una regla y no una clase por sitio: en los chips de sensores **cuál queda al borde depende de cómo wrapea la fila**. Para eso `transform` se separó en la propiedad `translate` sola.
- **`.svc-tip-right`**, espejo del `svc-tip-left` que ya existía, para que el tooltip mostrado siga siendo legible.

**Hallazgo al aplicarlo**: `boot_count` y `RSSI` tenían `svc-tip-left` estando en la columna del medio y la de la derecha del grid. Medidos los tres anclajes en 11 anchos, el izquierdo era **la peor** opción ahí (102 y 103 px de desborde, contra 0 del derecho). No se veía sin medir.

**Queda abierto**: en anchos de teléfono unos pocos tooltips todavía se pasan 1–42 px al mostrarse. Un tooltip de 304 px no entra en un viewport de 390 px en ninguna posición; pide un tope de ancho relativo al viewport (`max-width: min(280px, calc(100vw - 2rem))`), no otra clase por sitio.

## ✅ Presión suavizada en el backend — DESPLEGADA (2026-08-19)

**La Pi corre backend `1.8.0` y frontend `1.11.0`.** Confirmado por el hash del bundle servido (`index-COsoImBv.js` y `index-BQ00sJHK.css`, idénticos al build local), el badge (`ui 1.11.0 · api 1.8.0`) y el endpoint de versión.

Mau notó que en live mode los valores saltan, y trajo como referencia [ClimaSurGBA](https://climasurgba.com.ar/sensor/termometro), una estación casera que muestrea cada 20 s durante 10 min y reporta el promedio. Después hizo **la pregunta que cambió el diseño**: ¿esto no puede vivir en el backend, y que el nodo siga siendo un *dumb sensor reading node*?

**La respuesta fue que sí, y el nodo no se tocó.**

### La distinción que decide dónde va cada cosa

Promediar **N lecturas del mismo instante** y promediar **N lecturas de instantes distintos** no son la misma operación:

- El **nodo** puede leer ocho veces en un segundo. En ese segundo el aire no cambió, así que lo único que varía es el ruido: el promedio ataca ruido puro y deja la señal intacta.
- El **backend** sólo ve una muestra por minuto. Puede promediar varias, pero cada una es un momento distinto: ataca ruido **y señal juntos**. Es un filtro pasabajos, no una medición mejor.

Por eso la respuesta no es "backend siempre" sino **depende del sensor**, y eso se midió.

### Lo que dijeron nuestros datos (3 días, 13.838 muestras de InfluxDB)

Salto mediano entre muestras consecutivas, 5 s (live) contra 60 s (normal):

| | 5 s | 60 s | lectura |
|---|---|---|---|
| Temperatura | 0,030 °C | 0,040 °C | piso de ruido, pero la cola es señal real |
| **Presión** | **0,040 hPa** | **0,040 hPa** | **ruido puro — sin señal a esa escala** |
| Humedad | 0,190 % | 0,080 % | ⚠️ anomalía sin explicar |

**La presión es idéntica a 5 s y a 60 s.** Doce veces el intervalo produciendo el mismo cambio es la firma de un piso de ruido: la atmósfera no aporta nada ahí, porque la presión se mueve en horas. Suavizarla en el backend no aplasta ninguna señal porque no hay ninguna.

**Temperatura queda afuera**: su cola sí escala con el tiempo (p99 sube de 0,24 a 0,51 °C entre 5 s y 60 s), así que una ventana útil estaría recortando clima. **Humedad también**, y por una razón más fuerte: el salto a 5 s es **mayor** que a 60 s, lo cual es imposible para señal atmosférica. Hay algo que el live mode le agrega, y un filtro encima lo taparía en vez de arreglarlo.

### La ventana, medida y no elegida a ojo

Replayando la serie real por ventanas móviles, puntuadas contra una ventana centrada del mismo ancho como referencia de "verdad":

| ventana | modo | jitter | lag | error total |
|---|---|---|---|---|
| crudo | — | 0,0400 | 0 | 0,0420 |
| **3 min** | **live** | **0,0000** | **0,0300** | **0,0300** |
| **3 min** | **normal** | **0,0200** | **0,0200** | **0,0283** |
| 5 min | normal | 0,0100 | 0,0300 | 0,0316 |
| 10 min | normal | 0,0100 | 0,0450 | 0,0461 |

**3 minutos es el único rango donde el error total queda por debajo del ruido crudo.** Más allá de 5 min el atraso introducido supera al ruido eliminado — el número se ve más calmo y está más lejos de la presión real. Los 10 min de la estación de referencia puntúan 0,046, peor que no hacer nada: ellos reportan una vez por ventana y nunca pagan el lag.

**Mediana y no media**: iguala o mejora el error total en todas las filas, y con 3 muestras —lo que la ventana tiene a cadencia normal— rechaza un outlier entero. Los dos estimadores nunca difirieron más de 0,012 hPa, apenas un paso de cuantización del sensor.

### La ventana es temporal, no por cantidad de muestras

Es la lección que ya estaba escrita en `bridge.go` sobre `batteryLiveWindow`, y acá se respetó: un anillo medido en muestras cambia de significado solo cuando cambia la cadencia. Tres minutos son ~32 muestras en live y 3 en modo normal, y la atenuación de señal es la misma. Hay un test que lo fija (`TestSmoothedPressureIsUnaffectedByCadence`).

### Lo que NO cambió

- **El nodo no se tocó.** Ni una línea de firmware.
- **InfluxDB sigue guardando el dato crudo.** Sólo se suaviza el valor *servido* en `/weather/current`; la serie histórica queda intacta y Grafana ve lo de siempre. Era el argumento más fuerte de Mau a favor del backend y se preservó entero.
- Los gráficos ya agregaban en ventanas de 15 min en Flux. `stats/daily` sigue sobre puntos crudos.

### Backend `1.8.0`

- **`internal/smoothing`** — el estimador puro, sin reloj ni anillo, al lado de `temptrend` y `energy`. `MinSamples = 3` y `Median`, que copia el slice antes de ordenar porque el caller se lo arma desde un anillo cuyo orden es su significado.
- **Anillo de presión en el bridge**, espejo de `appendTempLive`: evicción por edad, válvula de capacidad, alimentado desde `onTelemetry`. **QNH se guarda con su propio flag de presencia** — el nodo lo omite cuando falla el BMP085, y aparearlos habría tirado una lectura de estación buena por una derivada faltante.
- **`SmoothedPressure(window)`**, sin latch a diferencia de `TempTrend`: no hay banda que recordar, así que es una lectura pura.
- **Fallback obligatorio al crudo** con el anillo frío. A diferencia de la tendencia, acá `unknown` no es opción: una tarjeta de presión sin número se lee como estación rota.

### Verificado contra el InfluxDB de producción

Con `MQTT_CLIENT_ID=weather-station-backend-localtest` — pisarlo es obligatorio o Mosquitto patea al backend de la Pi.

**El arranque en frío primero, que era el riesgo real:** apenas levanta, el anillo está vacío y `/weather/current` devolvió el valor crudo (`931,9`), nunca cero ni vacío.

**El mecanismo, verificado de forma determinística y no estadística.** Muestreé lo servido durante 12,4 min y, para cada payload, comparé contra la mediana de los crudos de los 3 min previos leídos de InfluxDB:

- **12 de 13 coinciden exactamente.**
- **La única que no es el fallback funcionando**: a las 23:41:37 el anillo llevaba 2 muestras —el proceso había arrancado a las 23:39— y sirvió el crudo `931,81` en vez de la mediana `931,85`. Desde la tercera muestra en adelante calza siempre.
- En **6 de esos 12** el suavizado cambió el número que se muestra; en los otros la mediana coincidía con la última lectura.

> ⚠️ **La magnitud de la mejora NO sale de esta corrida.** Doce minutos a cadencia de 60 s son 13 payloads, y la mediana de 12 diferencias es demasiado ruidosa para medir nada (dio 1,2× contra los 2× esperados, con un intervalo que no excluye ninguna de las dos). El número que vale es el del replay sobre 3 días, arriba. Lo que esta corrida prueba es que **el código hace exactamente lo que dice**, que es lo que no se puede sacar de una simulación.

### Confirmado sobre el build ya desplegado

Muestreando producción y comparando cada payload contra la mediana de los crudos de los 3 min previos leídos de InfluxDB: **7 de 7 coinciden exactamente, cero discrepancias**, y en 3 de esos 7 la mediana difería de la última lectura — o sea que el suavizado se ve.

La serie cruda contra la servida en esa ventana:

```
crudo    932,52  932,54  932,61  932,61  932,61  932,57  932,62
servido  932,52  932,54  932,54  932,61  932,61  932,61  932,61
```

El crudo sube 0,07, se planta, baja 0,04 y vuelve a subir; el servido sube una vez y se queda quieto.

### 📌 PENDIENTE ANOTADO — la ráfaga de temperatura, que sí necesita firmware

Mau preguntó, antes de desplegar, si la temperatura también se podía resolver desde el backend. **Se midió y no se puede**, y el análisis corrigió lo que esta misma sesión había dicho antes.

**El error previo:** se usó la **mediana** del salto entre muestras y se concluyó "piso de ruido". La mediana está dominada por las horas quietas. El **RMS**, que pesa los momentos activos, no tiene meseta en ninguna escala medible: 0,070 °C a 5 s, 0,123 a 10 s, 0,404 a 60 s, 1,021 a 600 s. El aire se mueve de verdad a todas esas escalas.

Deriva real medida sobre 5 días en ventanas de ±5 min: **mediana 0,81 °C/h, p90 3,81, p99 10,7** — bastante más activa de lo asumido.

**Por qué el backend no llega**, con el ruido por muestra en 0,031 °C (estimación generosa con la opción backend; el real es menor):

| ventana | modo | n | ruido resid. | error señal | total |
|---|---|---|---|---|---|
| crudo | — | 1 | 0,031 | 0 | **0,031** |
| 3 min | normal | **3** | 0,022 | 0,020 | 0,030 (aire calmo) |
| 3 min | normal | 3 | 0,022 | **0,095** | **0,098** (deriva p90) |
| 1 min | live | 12 | 0,011 | 0,032 | 0,034 (deriva p90) |

A cadencia normal **la única ventana que entra son 3 muestras**: no gana nada con aire calmo y pierde 3× cuando el aire se mueve, que es el 10% del tiempo.

**Lo que sólo el nodo puede hacer:** 8 lecturas dentro de ~1 s dan ruido residual 0,0137 °C con **error de señal 0,0011** — porque no hay atraso, son ocho lecturas *del mismo instante*. 2,3× mejor que el crudo y, a diferencia de toda opción de backend, **no se degrada cuando el clima está activo**. Con 16 lecturas, 0,0097.

**Energéticamente sale gratis**: la ventana despierta ya paga ~1,3 s esperando el warmup del DHT22 (`config.h`, `DHT_WARMUP_MS`) y en live mode el loop idlea 5 s pumpeando MQTT. No hace falta estar despierto más tiempo, hace falta usar el tiempo muerto ya pagado.

**Recomendación: no hacer el viaje sólo por esto.** El ruido que se elimina está seis veces por debajo de la exactitud del SHT31 (±0,2 °C). Pero **bundlearlo con el promediado por hardware del INA219** —ítem 2 de la fila de power management, también firmware— reparte el costo del flasheo entre dos mejoras. Decisión de Mau, pendiente.

### Frontend `1.11.0`

El caption decía **"estación · lectura cruda del sensor"**, que con el suavizado pasaba a ser falso. Ahora dice "estación · sensor local", y `StatCard` ganó una prop opcional `captionTip` que **se suma** al tooltip que el caption ya tenía —"click para ver la otra"— en vez de reemplazarlo. Las otras tres tarjetas no la pasan y quedan igual.

## ✅ Diferencia de temperatura contra hace 24 h — DESPLEGADA (2026-08-18)

**La Pi corre backend `1.7.0` y frontend `1.10.0`.** Confirmado por el hash del bundle servido (`index-nhzTYbXS.js` y `index-BQ00sJHK.css`, idénticos al build local), el badge (`ui 1.10.0 · api 1.7.0`) y el endpoint de versión.

En el build desplegado: `temp24hAgo` = 11,68 °C de las `2026-08-17T21:23:25Z` contra un pedido de las `21:23:49Z` — **24 segundos** de desvío respecto de las 24 h exactas. El pie dibuja `Dif. 24 h +0,1 °C` a la izquierda y `Máx. hoy 19,20 °C · Mín. hoy 2,54 °C` a la derecha, con los decimales fijos también en la mínima de humedad (`23,30 %`, que llega como `23.3`).

Pedido de Mau: entrar al dashboard y ver de un vistazo si está más frío o más cálido que ayer a esta hora. Le sirve de noche, para comparar la curva de descenso contra la de la noche anterior.

**Es la primera tanda en varias que toca los dos repos**, así que van dos imágenes.

### Lo que se decidió antes de escribir nada

Se discutió el diseño con Mau antes de implementar. Tres cosas quedaron cerradas:

1. **Un tercer bloque en el pie de la tarjeta de temperatura**, reusando la forma etiqueta/valor que ya tienen Máx./Mín. `StatCard.jsx` documenta por qué no puede ser una fila nueva: la nota comparte la línea del titular justamente para que la regla del pie quede a la misma altura en las cuatro tarjetas, y una fila nueva en una desalinea las cuatro.
2. **Sólo la diferencia, en dos líneas.** Mau sacó la tercera línea ("ayer 23:40") por redundante. La referencia se mudó al `title=` nativo, que es el idioma que la app ya usa y no gasta alto.
3. **La curva fantasma de ayer sobre el gráfico queda descartada**, no anotada como pendiente. Se planteó porque el delta puntual no contesta *"¿la curva baja igual?"* —dos noches distintas se cruzan en algún punto y ahí el número marca ~0— pero Mau decidió que el delta le alcanza.

### Backend `1.7.0`: `temp24hAgo` en `/weather/stats/daily`

- **Va en `stats/daily`, no en `/weather/current`**, porque cuesta una query y ese endpoint se pollea cada 3 s. Es la misma razón por la que los extremos viven ahí. Ese endpoint, a esta altura, es "los números que las tarjetas necesitan y son muy caros para pedir a 3 s"; el nombre quedó de antes.
- **La query es angosta a propósito**: media hora de un solo campo alrededor de `now − 24h`. Nada que ver con `GetDailyRaw`, que escanea todos los puntos crudos desde la medianoche local y crece durante el día.
- **Tolerancia de ±15 min, y afuera de eso el campo se omite.** Con telemetría cada minuto la ventana nunca ata; lo que acota es el caso feo: después de un corte la lectura más cercana puede estar a horas, y una diferencia tomada contra otra parte de la noche no es una respuesta más gruesa, es una **equivocada con el mismo signo confiado que una buena**.
- **Se omite, no se manda en cero.** Un hueco tiene que leerse como "no hay comparación"; un cero se lee como "no cambió", que es otra afirmación y encima segura.
- **El fallo de esa query no es fatal.** Es una segunda pregunta viajando en la misma respuesta: un hipo de InfluxDB no puede llevarse puesto el pie entero de la tarjeta.
- **`Time` va en RFC3339**, distinto del `"15:04:05"` de los extremos. El dashboard reconstruye esos pegándoles la fecha UTC de hoy adelante, lo que para una lectura de ayer nombra un instante corrido 24 h — bien en la carátula del reloj por accidente, mal apenas algo mire la fecha.
- La política pura (`nearestTo`) vive en el servicio y tiene tests: elige el más cercano, acepta el borde exacto de la ventana, prefiere el futuro si está más cerca, y devuelve nil ante un corte. Uno de los tests fija que **0 °C es un dato y no un hueco** — una mañana de invierno acá marca eso.

### Frontend `1.10.0`: la resta se hace acá

El backend manda **la lectura, no la diferencia**. La resta ocurre en el frontend porque la lectura vieja sólo cambia cuando el instante de referencia se corre —una vez cada 60 s— mientras que el valor vivo contra el que se compara se mueve cada 3 s. Restar en el backend congelaría la respuesta al más lento de los dos relojes y haría que el bloque contradiga al titular que tiene tres centímetros arriba. Es el mismo razonamiento del pliegue de los extremos.

**El bloque ancla el extremo izquierdo del pie**, con los extremos del día quedándose contra el derecho. Fue idea de Mau al verlo funcionando, y arregla algo que la primera versión traía: con tres bloques apretados a la derecha, la mitad izquierda de la regla quedaba vacía y el nuevo se leía como una lista que había crecido en uno. Separado, el pie recupera el balance de dos extremos que la tarjeta ya tiene arriba, y **el hueco del medio hace el agrupamiento**: la comparación con ayer es otra familia que los extremos de hoy, y ahora se ve sin necesidad de un divisor.

Se hace con `margin-right: auto` y no con `justify-content: space-between`, porque el pie tiene que seguir funcionando **cuando el bloque no está**: si el backend lo omite tras un corte, los extremos vuelven solos a pegarse a la derecha como antes de que esto existiera. Y va alineado a la izquierda, al revés que sus hermanos: ellos se alinean a la derecha para que sus dígitos cuadren contra el borde de la tarjeta, y este no tiene vecino a su izquierda.

> Mau dudaba de que en mobile diera el espacio. **Da**: medido a 390 px, la separación entre el bloque y el par es de **102 px** — los tres bloques suman 167 px en un pie de 293. No hizo falta media query.

**Sin color**, a diferencia de la tendencia. Esa ya lleva la escala divergente azul/rojo para esta misma magnitud; un segundo número coloreado diciendo "más cálido o más frío" competiría con el primero por el mismo significado. El signo alcanza.

### 🐞 Arreglado de paso: los decimales desaparecían en los valores redondos

Preexistente, notado al mirar de cerca la tarjeta nueva. `formatValue` usaba `minDigits: 0`, así que **una lectura que caía en un valor redondo perdía sus decimales**: el titular pasaba de `14,04 °C` a `14 °C`, cambiaba de ancho a mitad de vistazo y por un momento se leía como otra clase de número. En el pie era peor: `19,2 °C` y `2,54 °C` convivían en la misma fila de la misma tarjeta.

La herramienta ya existía y decía exactamente esto: `formatFixed` en `utils/timezone.js` documenta que *los ceros a la derecha se conservan —"4,00 V", no "4 V"— porque son lecturas de instrumento y la precisión es parte de lo que se muestra*. Sólo faltaba usarla.

**Ahora hay dos formateadores, y cuál le toca a una magnitud dice algo sobre la magnitud:**

- `formatValue` — enteros por naturaleza: los mW, que el nodo reporta como `long`. Un decimal ahí inventaría precisión que el instrumento nunca tuvo. `Panel 92 mW` se queda como está.
- `formatReading` — los sensores, con dos decimales fijos: temperatura, humedad, punto de rocío, los extremos del pie, la referencia de las 24 h y los volts del pack.
- `formatPressure` — igual, pero con **agrupamiento apagado**, que la presión ya necesitaba para que 1021,72 no salga como "1.021,72".
- El **SoC va a un decimal**, no dos: es una estimación, y `91,60 %` reclamaría centésimas de punto porcentual que no tiene.

Se emparejaron también los tooltips de los gráficos de temperatura y humedad, que grafican las mismas magnitudes que las tarjetas encabezan. El de energía queda con el formato suelto porque son los mW enteros, y el de retardo térmico **elige la precisión por `dataKey`** igual que ya elegía la unidad: la temperatura ambiente coincide con la tarjeta, el índice de luz sigue suelto.

> Un bug latente que cayó con el mismo cambio: el titular de la tarjeta de presión —el que se muestra cuando el nodo no reportó QNH— usaba `formatValue`, **con agrupamiento**, en vez del `formatPressure` de sus propias variantes. Hoy no se ve porque la presión de estación acá tiene tres dígitos, pero era el separador esperando a los cuatro.

### Verificado end-to-end, backend local contra el InfluxDB de producción

Con `MQTT_CLIENT_ID=weather-station-backend-localtest` — pisarlo es obligatorio o Mosquitto patea al backend de la Pi.

- **El campo sale bien:** `temp24hAgo` = 12,72 °C a las `2026-08-17T19:58:37Z`, contra la petición de las `19:58:25Z` — **12 segundos de desvío** respecto de las 24 h exactas.
- **La resta sigue al poll de 3 s, no al de 60:** inyectando 25,5 °C en `/weather/current`, el bloque pasó a `+12,9 °C` (25,5 − 12,57) con **0 refetches de `stats/daily`** contados en el mismo experimento. Esa es la propiedad que justifica restar en el frontend, y quedó medida y no argumentada.
- **El caso sin dato:** borrando `temp24hAgo` de la respuesta, el bloque desaparece y los extremos siguen ahí. La tarjeta no se rompe.
- **Los decimales fijos, forzando el caso exacto**: inyectando lecturas redondas (14, 30, −4, 930, 4 V, 92 %) las tarjetas quedaron en `14,00 °C`, `30,00 %`, `930,00 hPa`, `-4,00 °C` y la fila del pack en `Batería 92,0% · 4,00 V`.
- **Los dos idiomas**, con el tooltip completo y paridad de claves y placeholders EN/ES verificada programáticamente.
- **Mobile 390 px vía iframe:** tres bloques entran sin envolver (pie de 293 px sobre tarjeta de 343), `scrollWidth` 375 = `clientWidth`, y la regla del pie sigue alineada con la de humedad.
- `go build`, `go vet`, `go test`, y `npm run lint` / `npm run build` limpios. `gofmt` sólo marca las dos líneas con espacios al final que ya estaban — el código nuevo pasa.

> ⚠️ Lo verificado por tests y no en campo es el **camino de la tolerancia**: para verlo con datos reales haría falta un hueco de más de 15 min alrededor de las 24 h justas. La query y el camino feliz sí están probados contra producción.

## ✅ Grilla del calendario — DESPLEGADA (frontend `1.9.1`, arrastrada por una tanda posterior)

> El encabezado decía **"LISTO PARA DESPLEGAR"** hasta el 2026-08-20, y era un marcador viejo: nunca se desplegó sola, salió adentro del primer build que vino después. Confirmado leyendo el CSS servido por la Pi — `--cell-rule: #5c5e65` está en el bundle en producción.

Mau: *"en el calendario, quizás haga falta poner unas líneas entre los días. Actualmente todas las celdas están iguales y es como que la vista confunde MIN/MAX de un día con el otro."*

### La causa: la grilla estaba dibujada para el fondo equivocado

Las líneas de la tabla eran `rgba(255, 255, 255, 0.1)` — un color elegido para el vidrio oscuro que rodea la tabla. Pero **las celdas tienen diez fondos distintos**, y ocho de los diez pasos del mapa de calor son medios o claros (`#ffffbf`, `#e0f3f8`, `#fee090`…). 10% de blanco sobre eso no existe. Verificado leyendo el computed style en producción: celda `rgb(254, 224, 144)` con borde `rgba(255, 255, 255, 0.1)`.

O sea que **la grilla se desvanecía exactamente donde hay datos**, y una fila de 24 celdas pintadas se leía como una sola banda continua. Donde la grilla sí se veía era en la zona vacía, que es la que no importa.

### ⚠️ La trampa que se comió el primer intento: especificidad CSS, en silencio

El primer intento **no aplicó el color**, y ni el build ni el lint dicen nada. `.calendar-table td` es **(0,1,1)** —una clase y un elemento— así que un `.data-cell` pelado, **(0,1,0)**, pierde contra él y sus bordes se ignoran, sin importar el orden en el archivo. Lo único que sí ganó fue `.calendar-table .month-end` (0,2,0), que sólo declara el *ancho*: quedaron gutters anchos pero **del blanco 10% de siempre**.

Mau lo detectó por la vía correcta sin ver el CSS: *"la línea entre las celdas se sigue perdiendo… quizás deberían ser más gruesas y oscuras en vez de claras"*. Estaban literalmente claras.

- **La lección de método:** un cambio de CSS no está verificado por mirar una captura. Se confirma leyendo el `getComputedStyle` de una celda de cada clase. Una regla que no aplica se ve *parecida* a una que sí, y ese parecido fue lo que dejó pasar el primer intento.
- **La misma trampa venía de antes:** `.sticky-col` declara `border-right: 2px` desde siempre y **nunca se dibujó** por lo mismo. La columna de días estaba separada de los datos por la misma hairline que todo lo demás. Arreglado en la misma tanda.
- Todos los overrides llevan ahora un calificador (`.calendar-table td.data-cell`, `.calendar-table .month-header`) que **supera** a la regla base en vez de empatarle y ganar por orden, para que mover un bloque no lo deshaga. Hay un comentario en la regla base avisando: simplificar un selector a una sola clase vuelve a aclarar la grilla sin ningún error que lo delate.

### El arreglo: un gris opaco, y una jerarquía donde había una malla pareja

Sobre las celdas pintadas el separador es **`--cell-rule: #5c5e65`** — el color al que resuelve el `rgba(255, 255, 255, 0.25)` del header sobre su propia banda casi negra, escrito plano. Así la línea sobre las celdas y la del header leen como **una sola**, en vez de como dos decisiones. Sobre los headers se queda la declaración translúcida, porque ahí la invisible sería la oscura.

**Por qué gris y no negro, que era la primera versión:** el negro gana en contraste de luminancia contra nueve de los diez pasos, y contra el par frío (`#313695`, `#4575b4`) el gris marca apenas ~1,4. Pero ese número es sólo luminancia. Verificado en pantalla, el gris **se distingue igual sobre los azules**, porque es desaturado y esos pasos son azul saturado: el borde lo sostiene el croma donde el brillo ya no tiene nada que decir. Decisión de Mau, y es la correcta para una superficie cuya paleta entera es apagada — el negro se distinguía más y saltaba de más.

> Vale como método: **la métrica de contraste WCAG es sólo luminancia y subestima un separador desaturado sobre color saturado.** Sirve para descartar, no para decidir sola. Acá dijo que el gris fallaba y en pantalla no falla.

Y el ancho pasó a significar algo, cuando antes todos los bordes eran iguales:

| separación | ancho | por qué |
|---|---|---|
| entre Máx y Mín del mismo mes | 1 px | el par es **un día**; tiene que ser el más débil para que las dos mitades se sostengan juntas |
| entre días (filas) | 3 px | es lo más difícil de sostener: un día cruza 24 celdas pintadas |
| entre meses | 6 px | cierra el bloque de dos columnas |

**Los 6 px del gutter no son decoración:** con 3 el mes seguía perdiendo contra las líneas de día y había que subir la vista al header para saber qué par era de qué mes — exactamente lo que la tabla existe para ahorrarte. Fue el segundo reporte de Mau.

La clase `month-end` va en la celda Mín de cada mes en **las tres filas** (header, datos y vacías) para que el gutter corra de arriba a abajo. En el header se dibuja con `rgba(255, 255, 255, 0.25)` en vez de `0.1`: ensanchada, la línea tenue lee como mancha en vez de como divisor.

Las celdas vacías se quedan con la grilla blanca tenue a propósito — es la zona sin datos y conviene que siga callada.

### Verificado en Chrome (dev server contra el backend de la Pi)

- **Por `getComputedStyle`, celda por clase:** dentro del par `1px rgb(92,94,101)`, fila `3px rgb(92,94,101)`, gutter de mes `6px rgb(92,94,101)`, headers `6px rgba(255,255,255,0.25)`, columna de días con su hairline blanca intacta.
- Escritorio y **mobile 390 px vía iframe**: las filas leen como bandas y los meses como bloques en los dos.
- El anillo blanco del `:hover` sigue dibujándose bien contra el borde de 6 px.
- `npm run lint` y `npm run build` limpios.

### 📌 PENDIENTE ANOTADO — desborde horizontal del calendario en teléfono

Encontrado al pasar en esta sesión, **no tocado** (Mau pidió dejarlo pinpointeado y decidir aparte).

La vista de calendario desborda **17 px** a lo ancho en el layout de teléfono: `document.scrollWidth` 392 contra `clientWidth` 375, medido a 390 px vía iframe.

- **Causa:** `.calendar-container.full-width` (`src/index.css`) tiene `width: 100%` más `padding: 1rem` **sin `box-sizing: border-box`**. Es **el mismo bug que ya se arregló en `#root`** el 2026-08-15, en otra caja — y era previsible, porque ahí se decidió a propósito declarar `border-box` sólo donde estaba el bug en vez de globalmente. Esta es la segunda caja que aparece.
- **Es preexistente, no lo trajo la grilla:** medido con y sin los estilos nuevos, 392 px en los dos casos.
- **El arreglo es una línea**: `box-sizing: border-box` en esa regla. Verificarlo es re-medir `scrollWidth` contra `clientWidth` a 390 px.
- **Ojo al arreglarlo:** no convertirlo en un reset global. El comentario de `#root` explica por qué — este `index.css` tiene muchas cajas con padding y un reset las redimensiona todas en silencio.

## ✅ Extremos del día en vivo + tooltip de tendencia — DESPLEGADA (2026-08-15)

**La Pi corre frontend `1.9.0` y backend `1.6.0`.** Confirmado por el hash del bundle servido (`index-DXFhDInd.js` y `index-Ds3bdHAu.css`, idénticos al build local), el badge (`ui 1.9.0 · api 1.6.0`) y el endpoint de versión.

Dos cosas que Mau reportó probando `1.8.0` en la Pi. Backend sin cambios, sigue en `1.6.0`.

### 🐞 Los máx./mín. del día estaban congelados hasta recargar

`getDailyStats()` sólo se llamaba en el efecto de carga —primer paint y cambio de rango—, nunca en el poll. En un dashboard dejado abierto los extremos quedaban clavados en lo que el día llevaba al abrir la pestaña. Se leía como bug justamente porque todo alrededor tickeaba.

El arreglo tiene **dos partes, y una sola no alcanzaba**:

1. **Refetch cada 60 s**, no cada 3 s como el resto. Ese endpoint no es gratis: el backend lo contesta escaneando *todos* los puntos crudos desde la medianoche local, sin agregar — **medido en 110 ms a media tarde**, y crece durante el día. A 3 s sería un escaneo de día entero en loop para una cifra que no puede moverse más rápido que la telemetría, que llega una vez por minuto.
2. **El pliegue de la lectura viva** sobre el par, antes de dibujarlo. Sin esto el minuto se vería, y de la peor forma: entre que una lectura marca récord y la refetch lo confirma, la tarjeta mostraría `8,92 °C` arriba de `Máx. hoy 8,87 °C` — no una cifra vieja, una **imposible**, y justo en el pico del día que es cuando alguien mira.

**Por qué el pliegue no es adivinar:** un extremo *es* la lectura más lejana del día, así que una lectura que lo pasa ya cambió la respuesta. Corre la misma comparación que el backend, una muestra antes. Y sólo puede **ensanchar** el par, nunca angostarlo — de ahí que el reset de medianoche, lo único que el pliegue no puede cubrir (bajar a los extremos de un día nuevo no es algo que una lectura pueda hacer sola), quede para la refetch y acotado a un minuto.

### Tooltip en la tendencia, con dos textos distintos a propósito

Una banda es una lectura que **necesita su escala explicada** — "Estable" no dice nada hasta saber contra qué, así que el tooltip da los ±1 y ±3 °C/h. `unknown` no es una lectura sino un estado que **se resuelve solo**; sin decirlo, "Midiendo…" parece algo trabado. Va con `title=` nativo, el idioma que la app ya usa (`energy.activeConsumptionTip`, `shell.nodeIpTip`).

### Verificado en Chrome contra el backend de la Pi

- **El refetch dispara solo**: instrumenté `fetch` y conté los pedidos a `stats/daily` — `13:10:57` y `13:11:57`, exactamente 60 s, sin recargar.
- **El pliegue**, inyectando una lectura fuera de rango: la máx. de temperatura siguió a `12,34 °C` con la hora actual, la mín. quedó intacta, y en humedad se plegó sólo la mínima.
- **Tooltips en EN y ES**, incluido `unknown` (hay que forzarlo — el backend real siempre manda una banda).
- **Mobile 390 px** vía iframe: sin desborde (`scrollWidth` 375), tarjeta 343 px, pie sin romperse.

> ⚠️ El tooltip nativo **no se captura en screenshots** vía CDP: lo dibuja el browser fuera del árbol de la página. Se verifica leyendo el atributo en el DOM, no buscándolo en una foto.

Durante la prueba la máxima del día se movió sola de 8,87 a 8,93 — confirmación al pasar de que el bug era real.

### Sobre el build desplegado, ya en la Pi

Refetch de `stats/daily` disparando solo (14:18:23, sin recargar), tendencia y tooltip presentes, y la máxima **quedándose quieta en 9,74 cuando debía**: la temperatura llegó a 9,72 y se dio vuelta sin cruzarla. Ese es el caso inerte del pliegue —lectura dentro del rango, extremos sin tocar— que es el que corre el 99% del tiempo.

**Lo que queda sin ver con datos reales es el pliegue disparando**, porque para eso hace falta estar mirando justo cuando se marca un récord. Está verificado por inyección (máx. siguiendo a `12,34 °C` con la hora actual, mín. intacta), así que es cuestión de agarrarlo en vivo, no una duda sobre si anda. La franja de la rampa matinal es la de mejor chance.

## ✅ Tendencia de temperatura — DESPLEGADA (2026-08-15)

**La Pi corre backend `1.6.0` y frontend `1.8.0`.** Confirmado el 2026-08-15 por tres vías: el endpoint de versión, el hash del bundle servido (`index-BHsBAyvK.js`, idéntico al build local) y la API ya devolviendo `tempTrend`.

> Al verificar, el `tempTrend` recién desplegado sale **`unknown`** — el ring del bridge arranca vacío en cada reinicio y no opina hasta juntar media ventana, ~30 min. Es lo correcto, no un deploy a medias.

Mau tiene en Grafana un indicador que usa a diario y que el dashboard no tenía: si la temperatura viene subiendo, bajando o estable. Ahora vive en la línea del titular de la tarjeta de temperatura: `▼ Enfriando · 1,8 °C/h`.

### El hallazgo que definió el diseño: la métrica de Grafana es una tasa disfrazada

La query de Mau calcula `promedio 5 min − promedio 1 h` y muestra el resultado en °C. **Medido sobre 14 días de `temperature_c` leídos directo de InfluxDB: contra la tasa real da r = 0,935 con pendiente 0,396.** Es la tasa multiplicada por ~0,4, porque las dos ventanas se solapan y la resta se auto-amortigua.

O sea que ese `°C` no es una temperatura utilizable — no es "hace 0,1° más que hace un rato". **Se reporta °C/h**, que es la misma información bien rotulada y el idioma que la app ya usa para la batería.

### Los umbrales, medidos y no inventados

| | valor | de dónde salió |
|---|---|---|
| `SteadyCPerH` | **1,0 °C/h** | El ±0,4 de Grafana ÷ 0,396 = ±1,01. Elegirlo desde la distribución llegó al mismo número por otro camino. |
| `FastCPerH` | **3,0 °C/h** | El ±2,2 de Grafana son ±5,56 °C/h, donde la banda dispara 2% para calentamiento y **0% para enfriamiento**. |
| `HysteresisCPerH` | **0,25 °C/h** | Sin ella, 29,4 cambios de banda por día. |

**La asimetría del "rápido" es real, no artefacto**: la rampa de la mañana corre 2,4–3,1 °C/h de mediana a las 09–11h locales, mientras la caída de la tarde sólo llega a 1,7–1,8 a las 18–19h. A ±3,0 las cinco bandas reparten **6 / 20 / 54 / 13 / 7 por ciento**.

**Y la noche es la que obliga a la histéresis**: de 00 a 08h la |tasa| mediana es 0,43–0,66 °C/h, apoyada contra el borde de estable. Con 0,25 los cambios bajan a 22,9/día y la racha mediana sube de 25 a 35 min. Es la misma mina que el SoC parpadeante del 08-12.

### Arquitectura

**Ring en memoria en el bridge, no una query.** `/weather/current` se pollea cada 3 s, así que consultar InfluxDB ahí sería caro. El estimador de `BatteryDriftVPerH` se generalizó a `driftPerHour` sobre `trendSample`: la misma mediana de tercios sirve V/h para el pack y °C/h para el aire.

**Ventana de 1 h**, no las 2 del pack: el aire se mueve mucho más rápido y 2 h sólo atrasarían la lectura media hora.

**El backend clasifica y manda el código; el frontend escribe.** Decisivo acá: la histéresis necesita estado entre polls y el frontend re-renderiza sin memoria cada 3 s.

**Las bandas se cruzan de a una**, cada una con su margen. Testear sólo el borde más cercano dejaría una tasa que salta de estable a 3,1 °C/h reportada como estable, por quedar corta del borde de "rápido" mientras cruzaba el de "calentando" por lejos.

> 🐞 **El primer test falló y el test tenía razón**: en los bordes exactos la clasificación no era simétrica. Recorriendo el array de umbrales con un solo operador, `-3,0 °C/h` caía en *Enfriando* mientras `+3,0` caía en *Calentando rápido*. `band()` quedó escrita explícita por signo.

### Verificado end-to-end contra el nodo real

- **`doc["temperature_c"]` en el firmware**, y el campo llegando al bridge en un payload en vivo. Era el riesgo principal: un nombre distinto habría dejado el ring vacío **sin fallar**.
- **Arranque en frío**: `unknown` sin tasa, UI en "Midiendo…" / "Measuring…".
- **El ring completó media ventana a los 32 min**, consistente con los 30 más el primer payload.
- **La tasa cruzada por dos caminos independientes**: **-0,1068 °C/h** calculado desde InfluxDB (que alimenta N8N) contra **-0,1124** del ring en memoria (que alimenta MQTT). 0,0056 de diferencia, 5%.
- Las cinco bandas por los dos idiomas, 10 de 10, y el layout a 390px sin truncar.
- El backend de la Pi siguió conectado, con `MQTT_CLIENT_ID` pisado.

### La tasa lleva signo, y en una banda eso no es redundante

`▲ Calentando rápido (+5,1 °C/h)`. La primera versión mostraba la tasa **sin signo** —la palabra y el chevron ya llevan la dirección— con un punto medio de separador. **Mau leyó ese punto como un signo menos**: a 0,8 rem `· 0,13` se ve igual que un `-0,13` mal renderizado, y tomado por signo *invierte* el sentido de las bandas de calentamiento.

Al corregirlo apareció el argumento de fondo, que no era el separador: **dentro de la banda `steady` la palabra dice "Estable" y el ícono es una raya horizontal, así que ninguno de los dos lleva dirección.** `(+0,3 °C/h)` y `(-0,3 °C/h)` eran la misma lectura — una madrugada que se entibia contra una que se sigue enfriando. Ahí el signo es la única fuente de ese dato y se estaba tirando. En las otras cuatro bandas sí repite la palabra, que es la misma política que el dashboard ya aplica al color: nunca comunica solo.

El signo sale de `signDisplay` de `Intl`, no de concatenar un `"+"`. `formatNumber` ganó la opción `sign`, con default `'auto'` — ninguna otra llamada de la app cambió.

### Pendiente de ver en campo

**La histéresis cruzando un borde de verdad, y las bandas "rápido".** La noche de la prueba estuvo en 0,1 °C/h y ninguna de las dos cosas se puede provocar — hacen falta la rampa de la mañana y la caída de la tarde. Cubiertas por tests unitarios, no observadas.

### Deuda anotada

- **`internal/models/weather.go` salió de la lista de seis archivos que no pasaban `gofmt`.** Quedan cinco: `api/handlers/history.go`, `database/influx.go`, `database/influx_history.go`, `services/{history,weather}/service.go`.
- El plan completo, con todo el análisis de umbrales, vive en `C:\Users\maulp\.claude-personal\plans\ethereal-doodling-lake.md`.

## ✅ Tanda de UI — 11 cambios, DESPLEGADA (2026-08-15)

**La Pi corre frontend `1.7.0` y backend `1.5.0`.** Sólo frontend: ni backend ni firmware se tocaron, así que el estado de campo del nodo no cambió. Verificado en producción contra la Pi el 2026-08-15 — badge `ui 1.7.0 · api 1.5.0`, las seis etiquetas de rango, las dos secciones, los pies de tarjeta, ancho de página 1800 y cero desborde horizontal.

> ⚠️ **Al verificar un deploy, forzar recarga sin caché.** La primera lectura mostró `ui 1.6.0` y ninguna marca de la tanda, con el deploy ya hecho. Era caché del browser: `curl` al `index.html` de la Pi ya devolvía el hash del bundle nuevo (`index-CaqBM_1I.js`, idéntico al build local) con `Last-Modified` de dos minutos antes. Comparar el hash servido contra `dist/assets/` distingue "no se desplegó" de "lo estás viendo viejo" sin adivinar.

### 🐞 El hallazgo que más vale guardar: recharts 3 rompió el crosshair en silencio

El dashboard tenía una línea horizontal de crosshair **escrita y sin dibujar**. `onMouseMove` de recharts 2 recibía `activePayload`; **en recharts 3 el handler recibe `MouseHandlerDataParam`, que no tiene ese campo** — no existe en ningún lado de los tipos de la 3.6. El guard `if (e.activePayload && …)` daba siempre falso, así que `activeTemp`/`activeHum`/`activeEnergy` nunca se seteaban y sus tres `ReferenceLine` nunca renderizaban.

**No tira error, no rompe el build, no lo marca el lint.** Vale revisar el resto de la app por el mismo patrón si alguna vez se toca otro chart. La reimplementación es un overlay del DOM, deliberadamente fuera de la API de recharts para no volver a depender de ella.

**La receta visual salió de leer la instancia de Grafana de la `.251`** (uPlot, `.u-cursor-x`): `rgba(120,120,130,0.5)` a `1/devicePixelRatio` px, dashed. Dos cosas explican por qué se ve sin molestar: es **gris neutro, no blanco** —el blanco a cualquier alpha compite con las series—, y el ancho es **exactamente un píxel físico**. Los dos ejes del crosshair comparten las constantes, porque SVG y CSS interpretan distinto la misma palabra: `stroke-dasharray` es independiente del grosor, `border-style: dashed` deriva el dash del grosor del borde.

### 📊 7d y 14d: el costo está medido, y downsamplear más grueso NO lo arregla

Los rangos nuevos **no necesitaron backend**: el handler acepta cualquier `hours` y la query de Flux ya agrega en ventanas de 15 min. Medido contra la Pi:

| rango | puntos | payload | tiempo |
|---|---|---|---|
| 24h | 97 | 25 KB | 0,41 s |
| 72h | 289 | 74 KB | 1,88 s |
| **7d** | 673 | 174 KB | **3,73 s** |
| **14d** | 1344 | 348 KB | **4,75 s** |

**El tiempo escala con el barrido de InfluxDB sobre los puntos crudos, no con el tamaño de la respuesta.** Una ventana de agregación más grande achicaría el payload y dejaría la query igual. Si algún día molesta, la respuesta es un **bucket downsampleado por una task de Influx** — que es exactamente el disparador anotado en *"Volumen de InfluxDB con live mode"* más abajo. Hoy no hace falta.

Esa espera es la que obligó a separar el estado de carga: el `isLoading` gateaba **el dashboard entero**, invisible mientras todo contestaba en menos de un segundo, y a 14 d borraba tarjetas y estado energético —que no dependen del rango— por cinco segundos.

### 🐞 Desborde horizontal en mobile, con dos causas independientes

A 390px la página medía 439 y scrolleaba de costado. **No hay una sola regla `box-sizing` en el proyecto**, así que `#root` con `width: 100%` más `padding: 2rem` medía siempre 64px de más. Y la navbar no tenía media query: sus dos hijos piden 238 (logo) + 113 (acciones) sobre 311 disponibles.

Se declaró `border-box` **sólo en `#root`**, no global — un reset le cambiaría la caja a cada elemento con padding de la app, y este `index.css` tiene muchos. Verificado sin desborde de 360 a 2000 px.

**La página pasó de 1344 a 1800 de ancho máximo**, decidido con Mau: un tablero de gráficos no es prosa, y 1280 de contenido gastaba la mitad de una pantalla de 2560. Los gráficos anchos ganaron 37%. La única prosa, la frase del estado energético, se capea sola.

### Lo demás, en una línea cada uno

- Los dos gráficos anchos arrastraban las canaletas de desktop dentro de una tarjeta de teléfono: el área de ploteo del de retardo térmico era **125px contra 255** de los de arriba.
- **"Datos en vivo" pasó a encabezar las tarjetas**, que es lo que describe, y los gráficos son **"Tendencias"**. Los títulos de temperatura y humedad dejaron de prometer "tiempo real", que con 14 d en el selector era falso.
- **Máx./mín. del día se mudaron al pie de la tarjeta** de la magnitud que califican, alineados a la derecha. Estaban al fondo de la página, en el punto más lejano posible del número que califican.

### Pendientes que dejó la tanda

1. **Máx./mín. de presión.** El API ya los manda, pero se toman sobre `pressure_hpa` (lectura cruda, ~926) y la tarjeta muestra QNH (~1016): 90 hPa de diferencia se leería como tarjeta rota. **Reescalar por el offset actual sería adivinar** — se mueve con la temperatura a lo largo del día, lo suficiente contra un rango diario de 6 hPa, y los horarios de los extremos de las dos series no tienen por qué coincidir. El arreglo es que `GetDailyRaw` incluya `pressure_qnh`, campo que InfluxDB ya tiene y el backend ya lee para el valor actual. **Decisión de Mau: no es grave, se ve en otro momento.**
2. **Tooltip pegado al salir scrolleando.** Si el mouse abandona un gráfico por scroll en vez de moviéndose, el tooltip de recharts queda mostrando un valor viejo. Preexistente; el crosshair nuevo sí se limpia bien.
3. **Punto de rocío no tiene extremos** y no los va a tener por esta vía: es un valor derivado y el backend no los calcula.

## 🔬 Power management: procedimiento de reposo listo, y el plan del INA219 corregido (2026-08-13)

**Sesión de análisis, sin cambios de firmware.** Todo commiteado y pusheado en `station-iot` (`6312f42`). **Nada flasheado, nada desplegado** — el estado de campo no cambió.

### La fila quedó ordenada, con tres cosas en ella

Mau retomó el pendiente de "que el INA219 promedie varias muestras en vez de tomar una puntual". Leyendo el código aparecieron correcciones al diseño en papel, y la sesión del indicador de SoC había agregado un orden propio. La fila consolidada:

| | qué | estado |
|---|---|---|
| 1 | **Medir el reposo con multímetro** | 📄 procedimiento listo, **sin ejecutar** |
| 2 | Promediado por hardware del INA219 (sólo firmware) | planificado |
| 3 | Integración de la ventana activa (`active_mAs` + `awake_ms`) | planificado |

El backend de la ventana compartida (pendiente 3 de la sección de abajo) **ya está hecho y desplegado** — es complementario, no compite.

### 📄 `weather-station-station-iot/medicion_consumo_reposo.md`

El reposo son **77,7 mAh/día, el 63% del presupuesto, y nunca se midió**: se dedujo restando la ventana activa del total estimado por caída nocturna. Procedimiento de banco listo para ejecutar con multímetro de mano, **decidido con Mau: se mide antes de tocar firmware.**

Dos decisiones que lo hacen viable, y que **invierten el orden que proponía el roadmap**:

- **Empezar por las mediciones sin ráfagas de WiFi.** La SuperMini está sobre headers hembra, así que se desenchufa sin desoldar; con el ESP32 afuera la corriente es DC estable y aísla al sospechoso principal (el boost) sin cronometrar nada. El plan viejo empezaba por el total, que es la difícil.
- **Un puente de cocodrilos sobre las puntas** para la medición con el nodo vivo. El burden voltage de un multímetro de mano (~10 Ω) son volts durante la ráfaga de asociación: el nodo brownoutea y la lectura no vale nada. El dashboard hace de reloj — hay ~57 s de ventana tranquila por ciclo.

**La predicción falsable: el nodo dormido tiene que dar ~3,2 mA.** Si sale muy distinto, lo que está mal es el método de la caída nocturna, no el hardware.

**Punto abierto**: cómo intercalar en la línea de batería sin un pigtail JST PH 1.25. Se resuelve mirando la caja abierta.

### Cinco correcciones al plan del INA219, verificadas contra el código

Detalle completo en `aprendizajes_y_roadmap.md` → "Medir la energía de la ventana activa". Las dos que más cambian el diseño:

1. **Hoy el INA219 está en power-down durante todo el burst de WiFi.** Nada lo despierta hasta `sensors_init()` (`main.cpp:110`), que corre *después* de WiFi + MQTT + espera del retenido. **La muestra no cae "aleatoriamente dentro o fuera del burst"** como decía el roadmap: cae sistemáticamente en la fase tranquila, sesgando bajo de forma consistente — que es peor que el ruido aleatorio, porque no se promedia solo. Cualquier versión de esto empieza por despertarlo arriba de `setup()`; cuesta ~1 mAh/día sobre 122.
2. **La mina de N8N no se dispara con promediado por hardware** — cierra el *"a confirmar"* del pendiente 3 de abajo. El promedio ocurre dentro del ADC, antes de que el chip calcule el registro POWER, que sigue siendo entero; `getPower_mW()` lo multiplica por 2, así que `${p.system_mW}i` sigue siendo Line Protocol válido. **Sí aplicaría a un promedio por software**, o si se cambiara la calibración.

Las otras tres: `powerSave()` preserva los bits de promediado pero `begin()` los destruye (el override va después de **cada** `begin()`); los nombres de constantes que figuraban como "sin confirmar" existen en el header instalado; y el "~33 promedios que cubren el 100% de la ventana" es optimista — en `SANDBVOLT_CONTINUOUS` los tiempos de shunt y bus se suman.

## ✅ El indicador de SoC dejó de estar nervioso — DESPLEGADO (2026-08-12)

**Backend `ddfcd91` y frontend `fe43132`, commiteados y pusheados.** Mau reportó que el indicador de estado energético conmutaba sin parar entre *Cargando* y *Batería llena* desde que se activó el auto-armado de live mode.

> ✅ **Desplegado.** La Pi corre **frontend `1.6.0` y backend `1.5.0`**, confirmado por Mau y verificado en Chrome contra la Pi el 2026-08-12: se ve el estado nuevo `Midiendo…` ("Hace falta alrededor de una hora de datos para determinar la tendencia") mientras la ventana de histéresis todavía no tiene las 7 muestras del guard.

### Bug de UI encontrado y arreglado de paso, en la misma tanda de deploy (frontend, sesión aparte)

**Eje derecho (temperatura) del gráfico "Clima: luz diurna vs. retardo térmico" con decimales sucios** — `Dashboard.jsx`, ticks tipo `-3.787999999994°C` / `11.212°C` / `26.212°C` en vez de números redondos, y con punto en vez de coma. Causa: `domain={[0, 40]}` fijo sin `ticks` explícitos; cuando la temperatura real baja de 0° (pasa seguido en invierno), recharts extiende el dominio efectivo al mínimo crudo del dato — un float de un promedio de sensor, no un número redondo — y ese float se arrastra a cada tick generado (confirmado reproduciendo `getTickValuesFixedDomain` de recharts fuera de React). Arreglado fijando `ticks={[0, 10, 20, 30, 40]}`, igual que ya hacía el eje de humedad al lado (`c4dbe12`, frontend `1.5.1`, absorbido en el `1.6.0` de este deploy). Verificado en dev contra la Pi real y de nuevo ya en producción: la línea sigue dibujándose por debajo de 0° sin cortarse, sólo cambiaron las etiquetas.

### Verificado en Chrome contra el nodo real (2026-08-12, de noche)

Backend nuevo corriendo local contra el broker y el InfluxDB **de producción**, con `MQTT_CLIENT_ID=weather-station-backend-localtest` — **pisar el client ID es obligatorio**: con el default, Mosquitto patea al backend de la Pi y los dos quedan en un loop de reconexión. Verificado que el de producción siguió conectado durante toda la prueba.

**De noche no se puede ver el escenario del cicleo** (no hay sol), pero sí se pudo medir el jitter del SoC, que existe igual porque `system_v` tiene dips de sag. A las **01:21:53 el nodo reportó 3,940 V**:

| | SoC |
|---|---|
| lógica vieja (última muestra) | **70,4%** |
| lógica nueva (máx. de ventana) | **81,6%** |

**11,2 puntos de salto evitados en una sola muestra.** Con la ventana llena el número quedó fijo en 81,6% durante 10 minutos mientras el crudo paseaba entre 3,940 y 4,016 V.

Lo demás verificado: el estado `surplus` renderizado en los dos idiomas —"Battery full · Solar surplus" y "Batería llena · Excedente solar"— **sin desbordar ni cortar línea**, forzando la respuesta de la API desde el browser; los tooltips reescritos de `socTip` y `panelTip`; el toggle EN/ES; el reloj de 24 h; y cero warnings de clave faltante en consola.

**Queda sin ver en vivo hasta que haya sol**: el estado `surplus` disparado por condiciones reales y la ausencia de parpadeo en campo. La evidencia que lo respalda es el replay de los 8 días reales por el código Go (3.161 → 15 transiciones).

### El diagnóstico: live mode no lo causó, le sacó el aliasing

No era una regresión. Es el problema que este mismo documento ya describía en *"El charger cicla, y el backend está aliasando ese cicleo"* (08-09), con la propuesta esbozada y sin implementar. Tres valores salían de comparaciones **instantáneas** contra un proceso que **cicla**: `energyState` (`solar_v >= 12,5`), el SoC (`socCurve` de la última muestra) y el flag `charging` (`solar_mA >= 20`).

Con el pack lleno `solar_v` oscila entre ~11,5 V (Vmp bajo carga) y ~14,2 V (circuito abierto), **con el umbral de 12,5 V justo en el medio del swing**. Antes llegaba una telemetría cada 60 s y se veía una fase por ciclo; con live mode llega cada 5 s y se ve cada cruce.

**Cuantificado sobre 8 días de InfluxDB (08-05 → 08-12, 20.601 muestras)** — transiciones `charging`↔`full` por hora de luz:

| 08-05 | 08-06 | 08-07 | 08-08 | 08-09 | **08-10** | **08-11** | **08-12** |
|---|---|---|---|---|---|---|---|
| 7,4 | 10,8 | 9,2 | 15,2 | 12,0 | **40,3** | **134,6** | **136,9** |

El flag `charging` estaba peor: 125–176/h contra 2,7–19,1. Y el swing intradiario del SoC iba de **16,6 a 34,3 puntos** — confirma y supera los "~25 puntos" que ya estaban anotados.

### La solución: una ventana compartida con latch histerético

**`live.go` ya tenía el mecanismo correcto** (`surplusSustained`, corriendo en campo desde el 08-09 para auto-armar). Ahora está generalizado y **compartido**: una sola definición de excedente, y el dashboard y el armado no pueden contradecirse.

```
entrada:  circuito abierto en la ventana (15 min)  Y  máx(system_v) >= 4,05 V
salida:   se acaba la luz → discharging   |   máx(system_v) < 4,05 V → charging
guard:    < 7 muestras en la ventana → no opinar
```

**Entrada y salida testean cosas distintas a propósito.** Al atardecer el panel también flota a circuito abierto, pero **por debilidad, no por excedente** — el guard del pack es lo que los distingue. Y la salida sólo mira el pack, así que un hueco entre ciclos de carga (hasta 8,4 min medidos) no tumba el estado.

**Por qué el máximo y no la mediana**: toda desviación del reposo es hacia abajo (radio arriba, y live mode suma 53 mA continuos), así que el máximo de la ventana es la mejor estimación de reposo disponible. Separación medida:

| grupo | p01 | p05 | p50 |
|---|---|---|---|
| pack lleno (circuito abierto en ventana) | 4,056 | 4,112 | 4,208 |
| cargando de verdad | 3,952 | 3,960 | 4,020 |

**4,05 V** retiene 99,2% de las muestras de pack lleno y rechaza 87,5% de las de carga. Es además **el valor más bajo donde el guard de entrada hace algo**: a 4,00 no hubo ni una muestra en 8 días con circuito abierto y el pack por debajo. El resultado es **insensible al número exacto** entre 3,95 y 4,10; recién a 4,15 empieza a romper el latch.

### Resultado, validado replayando la serie real por el código Go

**3.161 → 15 transiciones sobre los 8 días. Ninguna racha por debajo de 2 minutos** (contra rachas de segundos antes). La mañana sigue clasificando como `charging` los ~170 min que la carga real tarda.

- **SoC**: un pack lleno queda en 100% el **78% de las muestras** y nunca baja de 91%, contra el ~75% que marcaba en fase de corte con la celda recién terminada en 4,2 V.
- **`Tier` acompaña al SoC** (no estaba en el plan original): comparten línea en la UI y con la muestra cruda esa línea se contradecía sola — `100% · Tier 2`, porque el pack lee ~4,02 V de día contra un piso de 4,10.
- **`FlashRisk` NO se movió, a propósito.** Su pesimismo por sag es el margen que decide si un OTA puede brownoutear el nodo.

### Decisión: `surplus` reemplaza a `full`, no se suma

Mau había elegido "sexto estado propio". **Medirlo lo descartó**: un `full` con el sentido "lleno pero sin excedente ahora" ocupa **0-11% del día en rachas de mediana 5,2 min y mínimo 1,1 min**, y sube las transiciones de 14 a 37. El sexto estado *era* el parpadeo, renombrado. El enum queda en cinco: `charging` · `surplus` · `discharging` · `deficit` · `unknown`.

**El estado se dispara por excedente, independiente del modo** — vale igual en ciclo normal (el charger descarta) que en sesión live (el nodo lo gasta). Live mode es *consecuencia* de este estado, que es exactamente cómo lo arma `evaluateLiveAuto`.

### Bug arreglado de paso

**El registro de la ventana colgaba del gate de `LIVE_AUTO_ENABLED`** (`live.go`, el `return` temprano de `evaluateLiveAuto`): con el auto-armado apagado la ventana quedaba vacía. Ahora se registra siempre, porque alimenta al dashboard además del armado.

### 🔎 Hallazgo sin explicar, anotado

**La mediana de `solar_mA` de día en los días con live es 6,6–7,8 mA, contra 23,8–190,5 mA en los días sin live.** O sea que durante live mode el INA solar mide *menos* corriente, no más. Puede ser confundidor meteorológico (el 08-12 tuvo p95 = 96,8 mA contra 173–229 de los otros días, o sea más nublado) o que a 5 s se vea el estado entre ráfagas que el muestreo de 60 s no capturaba. **No está explicado, y vale investigarlo aparte** — es la razón por la que la etiqueta dice "excedente solar" y no afirma que el panel esté alimentando el sistema en directo.

### Pendientes

1. ~~Rebuildear las dos imágenes y desplegar.~~ → **hecho, ver nota de deploy arriba.**
2. **Mirar la tarjeta un rato con sol**, que es lo único que la prueba nocturna no pudo cubrir.
3. **Cambio del INA219 a mediciones múltiples** — decisión de Mau: backend primero, firmware después. Es complementario, no redundante: el promediado ataca ruido de muestra en escala de ms y el cicleo del charger es de 1–10 min. Como esta lógica se apoya en *detección de eventos sobre ventana* y no en suavizado, el cambio de firmware la mejora sin obligar a recalibrar nada.

   ⚠️ **Mina para cuando se haga**: N8N escribe `${p.solar_mW}i` y `${p.system_mW}i` como enteros, y funciona **por casualidad** porque `powerMultiplier = 2` hace que la potencia siempre sea múltiplo entero (ver la sección de N8N más abajo). Promediar **por software** emite fraccionarios → `256.4i` es Line Protocol inválido y **InfluxDB rechaza el write**. Promediar **por hardware** (registro de configuración del INA219, hasta 128 muestras) mantendría el múltiplo entero — a confirmar contra la llamada de calibración actual, porque el `Adafruit_INA219` no expone un setter público para esos bits.

## 🔎 Live mode auto-armado activo desde el 08-10 — indicio de que reduce el cicleo del charger, a confirmar (2026-08-11)

**`LIVE_AUTO_ENABLED` está en `true` desde el 2026-08-10, activado a mano por Mau.** No quedó anotado en su momento — el mismo patrón de siempre, el estado de campo adelantado a los docs (ver `weather-station-station-iot/aprendizajes_y_roadmap.md` si hace falta el precedente). Se destapó analizando InfluxDB directo porque Mau notaba menos caída de voltaje nocturno en los gráficos y no cerraba con nada documentado. El pendiente que decía "sin estrenar" en la sección de Live mode más abajo queda superado.

**Medido en InfluxDB** (`live_seq`, ventana 12–20 UTC): 5,4 h corridas el 08-10 (15:24–20:49 UTC) y >7 h el 08-11 (13:46–20:51 UTC, todavía corriendo al momento de escribir esto). Ambas sesiones son diurnas — ninguna toca la ventana nocturna (21:00–09:30 local), confirmado sobre 40 noches sin un solo punto `live_seq` fuera de horario diurno.

### El hallazgo: no es que la noche drene menos, es que el charger deja de cicletear

La hipótesis inicial de Mau —"el nodo consume menos de noche por live mode"— no cerraba: live mode nunca corre de noche, y la caída nocturna "de verdad" (desde las 21 h, cuando el drama del día ya se asentó, hasta el mínimo de madrugada) sigue en la misma banda de siempre (35–80 mV) en las 40 noches revisadas, sin quiebre limpio en la fecha de los fixes de consumo del 29-jul. Comparando dos noches con voltaje de arranque similar (una de antes de esos fixes, una de ahora), la reciente cae *más*, no menos — consistente con que agosto está bastante más frío que julio (noches bajo cero contra los 4–11 °C de mediados de julio), y ese efecto tapa cualquier ahorro de mAh.

Lo que sí cambió, y coincide en fecha con el auto-armado: **el % del mediodía que el sistema pasa en la zona de cicleo del charger** (`system_v > 4,15 V`, la firma de CV/corte del CN3791 documentada en "El charger cicla", más abajo) cae de 17–61% en los días previos (05 al 09-08) a 9–18% el 08-10/08-11 — con la cuenta de muestras `live_seq` esos días coincidiendo casi 1:1 con el total de telemetría del mediodía, es decir, casi todo el mediodía quedó cubierto por una sesión de live. Con una carga real absorbiendo el excedente, el charger deja de cortar y volver a cargar tan seguido.

**El dato más fuerte, con una sola noche todavía**: el mínimo nocturno *crudo* (sin promediar en ventanas) de la noche 08-10→11 fue **3,936 V**, contra una banda muy angosta de **3,876–3,900 V** en las seis noches previas (08-04 a 08-09). Un salto de ~40–60 mV, limpio, fuera de esa banda. Y no se explica por un día más soleado: `solar_mA` promedio del mediodía fue **42 mA el 08-10** contra **100–141 mA** en los días soleados previos (08-06, 08-07, 08-09) — el 08-10 fue *más nublado*, no menos, lo que hace el resultado más interesante: con menos sol disponible, la batería terminó la noche mejor que en días de sol pleno con mucho cicleo.

**Hipótesis de mecanismo, no confirmada todavía**: un CV/corte interrumpido cada pocos minutos (el patrón de "El charger cicla") puede no dejar completar nunca la cola de absorción que satura de verdad la celda — cada corte relaja el voltaje hacia abajo antes de que el próximo pulso de carga la lleve de nuevo arriba, sin que el pack llegue a un reposo verdadero. Con live mode absorbiendo el excedente en vez de dejar que el charger corte, la carga de esa franja podría ser más completa aunque el total de energía solar del día haya sido menor.

**Método que vale la pena anotar**: la comparación con promedios de 20 min (la que se usa para el resto de este documento) no mostraba nada — fue recién con el mínimo *crudo*, sin agregar, que apareció el salto de 40–60 mV. Los promedios de ventana pueden estar enmascarando efectos reales de este tamaño.

**No está confirmado.** Es una sola noche desde que se activó el auto-armado, y no se puede descartar que sea casualidad de esa noche puntual. **Pendiente**: repetir este mismo chequeo (mínimo nocturno crudo vs. la banda 3,876–3,900 V) después de unas noches más, con distintos niveles de sol, antes de tratarlo como una mejora real y medible.

## ✅ i18n EN/ES — terminado, revisado y DESPLEGADO (2026-08-11, deploy confirmado el 08-12)

**El trabajo está cerrado.** Frontend `1.5.0` y backend `1.4.1`, los dos pusheados, con la revisión de calidad aplicada.

> ✅ **Desplegado.** La Pi corre **frontend `1.5.0` y backend `1.4.2`** (el `1.4.2` incluye un cambio chico posterior al cierre de esta sección). Confirmado por Mau el 2026-08-12 — el deploy se había hecho sin anotarlo, y esta nota decía "sigue sin desplegar" hasta entonces.

**Los dos deploys no tienen que ir juntos, y está verificado contra la Pi real.** El backend viejo no manda `cantWhyCode` ni `cause` → el frontend cae a la prosa inglesa. Pero sí manda `tier` y `flashRisk`, que siempre existieron → esos traducen igual. O sea: **el frontend se puede desplegar solo** y traduce casi todo; las notas que redacta el backend se vuelven español cuando suba el `1.4.1`.

### Lo verificado en campo (Chrome contra la Pi)

Ambos idiomas en dashboard, calendario y service mode. Los `<Trans>` con markup embebido, los sensores, los códigos del backend, el reloj de 24 h. Y el toggle **sin recargar**: `hace 59 min` → `59 min ago`, mismo DOM — que era la única afirmación que había hecho sin probar.

### Cinco bugs encontrados y arreglados

1. **Reloj de 12 h en toda la app** (preexistente). `es-AR` con `hour: '2-digit'` resuelve a `hourCycle: 'h12'` en Chrome: las 19:00 UTC salían como `"04:00 p. m."`. Arreglado con `hourCycle: 'h23'`.
2. **Decimales que ignoraban el locale.** `toFixed()` siempre emite punto — la tarjeta decía `3.992 V` y la línea de umbral del mismo gráfico `3,85V`. Ahora hay `formatFixed`.
3. **El filtro de logs buscaba sobre el inglés del nodo** mientras la fila mostraba la traducción. Introducido en esta tanda.
4. **El diccionario `LOG_*` podía pisar al firmware con una leyenda vieja.** Ahora la traducción sólo vale para el template contra el que fue escrita, comparando contra el diccionario que viaja en cada captura.
5. **Tooltips del calendario** con el número crudo.

### La revisión de calidad

`/code-review high` más cuatro pasadas (reuse, simplificación, eficiencia, altitud). Lo que sobrevivió al filtro:

- **Los formateadores `Intl` se construían por llamada** — medido: ~60 µs contra ~2 µs cacheado. En las listas del service view, que re-renderizan enteras a ~1 Hz por el SSE, eran **30-46 ms por frame**. Cacheados.
- **`live.exitReason` y `health.lastSeenSource` estaban en el namespace equivocado** (marcado por dos agentes): son códigos externos, van en `api`, que es el exento del warning de clave faltante.
- **`ServiceApi.js` era la segunda casa del formateo** — `formatAge`/`formatElapsed`/`formatDuration` se mudaron a `utils/timezone.js` y se fue el shim de `formatClock`.
- Menores: `commandToast()`, colapso de un memo, `ENV_KEY` derivado, oraciones enteras en vez de sufijo compartido, plurales donde el conteo puede ser 1.

**Chequeos mecánicos**: 419 claves por idioma, **0 desajustes** de paridad/markup/placeholders, **0 claves muertas**, y las 14 plantillas `LOG_*` idénticas al `logging.h` del firmware.

### Deuda anotada, no resuelta

- **`CYCLE_SEC = 64` sigue hardcodeado** en `LogPanel.jsx:52`. Los textos de UI ya se corrigieron (dicen "casi todo el ciclo", sin número), pero la constante no usa el `next_s` que el nodo reporta desde el `1.18.0`.
- **Seis archivos `.go` no pasan `gofmt`** (`api/handlers/history.go`, `database/influx.go`, `database/influx_history.go`, `models/weather.go`, `services/{history,weather}/service.go`). Preexistentes, fuera del diff.
- **`utils/timezone.js` ya no es sólo timezone** — tiene todo el formateo. El nombre quedó chico; renombrarlo a `format.js` toca ~14 imports.
- El default hardcodeado de `--pass` en `tools/brokerprobe/main.go` sigue abierto (ver más abajo).

<details>
<summary>Las cuatro decisiones de arquitectura, para no re-derivarlas</summary>

| | decisión | por qué |
|---|---|---|
| Librería | **react-i18next** | Por `<Trans>`. Buena parte de la prosa lleva markup en medio de la oración; sin él hay que partir cada frase en fragmentos y el traductor nunca ve la oración entera. |
| Formato regional | **Fijo en `es-AR` / ART, en los dos idiomas** | La estación está en Argentina y el backend corta sus días en medianoche local: son propiedades del dato, no preferencia del lector. |
| Texto del backend | **Backend manda códigos, frontend escribe** | Extiende el patrón que ya usaban `RISK_UI`, `NODE_STATE_UI`, `EXIT_REASON`. Aditivo: la prosa queda como fallback. |
| Firmware | **Queda afuera** | `_dictFingerprint()` hashea los templates de `LOG_CODES`: editarlos resetea el ring de logs en RTC. |

El detalle operativo vive ahora en la sección **Idioma (i18n)** del `CLAUDE.md` del frontend.
</details>

## 🚧 i18n EN/ES — código completo y pusheado, falta verificar y desplegar (2026-08-10)

**Sesión cortada por hora, no por bloqueo.** Todo lo escrito está commiteado y pusheado en los dos repos. Nada quedó en el working tree.

> ⚠️ **Nada de esto está desplegado.** La Pi sigue corriendo backend `1.3.2` y frontend `1.3.0`. El estado de campo no cambió.

Plan completo (contexto, decisiones y verificación) en `C:\Users\maulp\.claude-personal\plans\generic-doodling-lovelace.md`.

### Las cuatro decisiones acordadas, para no re-derivarlas

| | decisión | por qué |
|---|---|---|
| Librería | **react-i18next** | Por `<Trans>`. Buena parte de la prosa lleva markup en medio de la oración (`<Tip>` en LivePanel, `<code>` en OtaWizard, `<strong>`/`<em>` en el ConfirmDialog de LogPanel). Sin él hay que partir cada frase en fragmentos y el traductor nunca ve la oración entera. |
| Formato regional | **Fijo en `es-AR` / ART, en los dos idiomas** | La estación está en Argentina y el backend corta sus días en medianoche local: ART y el reloj de 24 h son propiedades del dato, no preferencia del lector. Sólo cambian las palabras. |
| Texto del backend | **Backend manda códigos, frontend escribe** | Extiende el patrón que ya usaban `RISK_UI`, `NODE_STATE_UI`, `EXIT_REASON`. |
| Firmware | **Queda afuera** | `_dictFingerprint()` hashea los templates de `LOG_CODES`: editarlos resetea el ring de logs en RTC y fuerza re-fetch del diccionario. Los 14 códigos se traducen en el frontend por nombre. |

**Corregida una premisa de `utils/timezone.js`**, que decía que el locale tenía que venir de la capa de lenguaje. Son dos ejes que se mueven independiente.

### Lo hecho

**Frontend `1.4.0` → 8 commits, pusheados.** Infraestructura (i18next + detector + toggle EN|ES en el navbar), y los 14 componentes migrados: dashboard, calendario, shell y los nueve de service mode. **413 claves por idioma, cero desajustes de paridad.** Lint y build limpios.

**Backend `1.4.0` (`8fcc091`), pusheado.** Cuatro campos **aditivos**: `CommandResponse.noteCode`, `LogState.cantWhyCode`, `BootAnomaly.cause` y `LogCapture.noteCodes`. `go build`, `vet`, `test` y `gofmt` limpios.

**El cambio de API no rompe nada y los deploys no tienen que ir juntos.** Los campos de prosa se quedan y se siguen poblando: la regla en todos lados es *traducir por código, con fallback a la prosa que mandó el emisor*. Frontend nuevo + backend viejo degrada a inglés; backend nuevo + frontend viejo sigue leyendo `note`. Misma degradación en la que ya se apoyan el `VersionBadge` y el guard `supported` del panel de logs.

### 🐞 Bug preexistente encontrado y arreglado: el reloj de 12 h

Pedirle a `Intl` **`es-AR` con `hour: '2-digit'` resuelve a `hourCycle: 'h12'` en Chrome**, así que las 19:00 UTC salían como **"04:00 p. m."** en todos los ejes, tooltips y relojes de la app — dashboard, calendario, panel de batería y el reloj del service view. Argentina escribe 16:00, y también lo hacen los ISO del backend, InfluxDB y el visor de payloads al lado.

No lo introdujo esta tanda —el código original hacía la misma llamada— pero contradecía lo que el badge ART promete. Arreglado con `hourCycle: 'h23'` en `utils/timezone.js` (no `hour12: false`, que en algunos motores da el ciclo h24 y renderiza la medianoche como 24:00). **Verificado en Chrome contra el backend de la Pi**: los ejes pasaron de `01:00 a. m. … 04:00 p. m.` a `01:00 … 16:00`.

Dos hallazgos menores del mismo barrido: los charts de temperatura y humedad no tenían `name`, así que el tooltip caía al `dataKey` y mostraba `temperature` crudo (ni inglés ni español); y se fue el `.toFixed(1).replace('.', ',')` hecho a mano de `CalendarView`, absorbido por el formateador compartido.

### Pendientes, en orden

1. **Verificar service mode en Chrome, los dos idiomas**, contra la Pi con `VITE_API_PROXY=http://192.168.18.250 npm run dev`. La Fase 1 ya se verificó así; falta la vista de service mode. **Foco especial en el desborde de los tooltips CSS** (`content: attr(data-tip)`, `index.css:717`): el español es ~20% más largo.
2. **Probar el fallback**: apuntar el frontend nuevo a la Pi *antes* de desplegar el backend `1.4.0`. Las notas tienen que salir en inglés sin romper nada — es la prueba de que el cambio es aditivo de verdad.
3. **Bump del frontend a `1.5.0`.** Deliberadamente **no** se bumpeó todavía: la regla del `CLAUDE.md` es que bumpear es el último paso *antes de rebuildear*, y no se rebuildeó nada. **Si mañana se despliega, esto sube primero.**
4. **Fase 3 — revisión general.** `/code-review high` sobre el diff acumulado de cada repo y `/simplify`. Lo específico de una migración de i18n que el review genérico no busca: índices de `<Trans>` mal numerados (fallan en silencio), concatenación disfrazada de interpolación, claves definidas sin usar, y concordancia de género en español.

### Deuda anotada de paso, no resuelta

- **El ciclo se cita como 60, 64 y 70 s en distintos lugares.** `LogPanel.jsx:71` define `CYCLE_SEC = 64`; varios textos decían "duerme 60 s de cada 70". Desde el firmware `1.18.0` el nodo reporta `next_s` y el backend calcula el intervalo real, así que ese número quedó atrás. **Los textos de UI ya se corrigieron** en el diccionario (dicen "casi todo el ciclo", sin número), pero **`CYCLE_SEC` sigue hardcodeado** y la constante de `logs.go:224` también.
- **Seis archivos `.go` no pasan `gofmt`**: `api/handlers/history.go`, `database/influx.go`, `database/influx_history.go`, `models/weather.go`, `services/history/service.go`, `services/weather/service.go`. Preexistentes y fuera del diff de esta tanda.
- El default hardcodeado de `--pass` en `tools/brokerprobe/main.go` sigue abierto (ver más abajo).

## ✅ Live mode — implementado y validado en campo (2026-08-08/09)

Primer tier con caso de uso concreto: en un día despejado con la batería llena el charger ya está tirando energía a la basura, así que el nodo **deja de dormir y publica cada 5 s** en vez de cada 60.

**Firmware `1.15.0`** (comando `live`) y **`1.16.0`** (heartbeat de sesión). El `1.15.0` corrió en campo; el `1.16.0` está commiteado y **sin flashear**.

### Decisión de diseño: live NO cuelga de la escalera de tiers

`battery.Tier()` es función pura del voltaje del pack y describe **descartar carga mientras la batería se vacía**. Live es lo contrario: **gastar excedente mientras carga**. Y los dos ejes ya estaban en desacuerdo antes de esta sesión — `energy.Assess` llama `StateFull` al sistema con el panel arriba de 12,5 V, donde el pack mide ~4,084 V de mediana, que `battery.Tier()` reporta como **Tier 2**. Gatear live en "Tier 1" lo habría hecho negarse a entrar exactamente cuando el sistema está más lleno. Son modos ortogonales, no una sola escalera.

### Arquitectura: el backend decide, el firmware tiene pisos propios

La política vive en el backend porque ahí están la escala calibrada de `luminosity` y el histórico de deriva. **Nada de eso está implementado todavía** (ver pendientes) — hoy se arma a mano.

El nodo mantiene cuatro salidas independientes de lo que el backend crea:

| piso | umbral | notas |
|---|---|---|
| Sol | `solar_v < 6,0 V` | igual a `energy.PanelDaylightV` |
| Batería | `system_v < 3,90 V` | igual a `energy.LowBatteryV` |
| Presupuesto | `timeout_min`, acumulado en RTC | absoluto entre re-entradas |
| MQTT | reconexión agotada | sin broker no hay a quién publicar ni cómo recibir el stop |

Los dos primeros exigen **3 lecturas consecutivas**, y un `NaN` no cuenta como strike — un sensor que no contestó no dice nada sobre el panel ni sobre el pack.

**El flag `force`** saltea sólo el piso de sol, para poder probar de noche o en banco. `parseCommand()` capea las sesiones forzadas a **30 min** contra las 8 h normales, y el motivo es aritmético: forzar quita el piso que normalmente termina una sesión que no debería estar corriendo, y llegar al piso de batería desde ~4,05 V con ~70 mA lleva del orden de 6 h porque la curva de la LiPo es plana justo ahí. Una sesión forzada podía quemar un tercio del pack de noche antes de que saltara nada.

### Resultados de campo (2026-08-08)

Dos sesiones reales, `1.15.0`:

| | sesión 1 | sesión 2 |
|---|---|---|
| duración | 902 s | **2802 s** |
| publicaciones | 172 | **535** |
| salida | `timeout` | **`no_sun`** |

- **Cadencia real: 5,24 s por ciclo**, no 5,00. `interval_sec` es el tiempo *entre* publicaciones; el trabajo de leer sensores (~250 ms) se suma. Consistente en las dos sesiones.
- **Pérdida a 5 s: 1 de 535 = 0,19%**, contra 0,3% del ciclo normal a 60 s. **Publicar 12× más seguido no degradó la entrega.** Conteo exacto contra el `seq` del nodo, y el segmento en InfluxDB coincide al segundo con el `elapsed_s` reportado.
- **Costo energético, medido por primera vez: 53,1 mA × 2802 s = 41,3 mAh, o ~53 mAh por hora.** Contra los ~47 mAh/día del ciclo normal, **una hora de live cuesta como 1,1 días de operación normal**. Es el número para decidir cuándo conviene.
- **Los strikes se ganaron su lugar.** Los últimos ciclos antes del corte: `6,12 → 6,21 → 5,96 → 6,02 → 6,09 → 5,42 → 4,35 → 5,17`. Oscilando sobre el piso de 6,0 V. Sin la regla de 3 consecutivos habría cortado varios minutos antes, en el primer 5,96.

### Hallazgo: el piso de sol es un test de "está oscuro", no de "hay excedente"

El Voc de un panel se sostiene alto con poca luz y sólo colapsa cerca de la oscuridad. Durante la sesión 2, con `photo_kohm` ya en 8 kΩ (~35% de luminosidad, atardecer), `solar_v` todavía marcaba 6 V. Mientras tanto el panel entregaba ~55 mW contra los ~212 mW del nodo: **live mode corrió a déficit los últimos minutos**.

Está bien **como piso de seguridad** — cortó, y el pack sólo bajó 0,02 V. Pero confirma que la señal de entrada/salida real tiene que ser luminosidad + `energy.StateFull`, no voltaje de panel. Eso es justamente lo que el paso 2 pone en el backend.

### Bugs encontrados en las pasadas de revisión previas al flasheo

- **Habría hecho que live mode no funcionara nunca**: el callback marcaba la sesión como cancelada ante *cualquier* mensaje en `TOPIC_CMD`, y el comando `live` es retenido — el broker lo reentrega en el instante del `subscribe()`. La sesión habría terminado en la primera pasada del loop, siempre. Ahora sólo cuenta un payload vacío, igual que service mode.
- El presupuesto **sub-contaba**: `elapsed` se leía antes de `publishTelemetry()` y se usaba después.
- El acumulador se **reseteaba aunque el clear del retenido fallara**, regalando presupuesto completo a la re-entrada.
- `LOG_PUBLISH_OK` es nivel 2, así que una captura en nivel 2-3 se llevaba **una entrada por publicación**: 360 de un ring de 768 en 30 min, y siete vueltas completas en 8 h. Ya no se escribe en live mode — `live_seq` contesta lo mismo desde el lado receptor, y las horas no habrían servido igual porque `ms` satura a los 65 s y `boot_count` queda congelado toda la sesión.

### ✅ Pasos 2 y 3 — completos y desplegados (2026-08-09)

**En producción: firmware `1.17.0`, frontend `1.3.0`, backend `1.3.1`.**

**Paso 2 — el backend arma y desarma solo** (`internal/mqttbridge/live.go`). El hallazgo que definió el diseño: **`energy.Assess` no puede ser la señal de armado.** Con el pack lleno el CN3791 cicla, y `Assess` devuelve `StateFull` sólo durante la fase de corte, que es el 22% del tiempo — armar con eso armaría en los huecos y desarmaría durante la carga real. La señal correcta es una ventana: **¿el panel llegó a circuito abierto alguna vez en los últimos 15 min?**

| | condición |
|---|---|
| Entrada | ventana de excedente · luminosidad ≥ 65% · slot retenido libre · cooldown cumplido |
| Salida | luminosidad < 45% |
| Sesión | 5 s, 60 min, renovable |

Entrada y salida usan señales **distintas** a propósito: una vez corriendo, live mode es carga suficiente para frenar el cicleo del charger por sí solo, así que "se fue el excedente" pasa a ser una lectura auto-infligida. La luminosidad se mide independiente de lo que hace el nodo.

**Apagado por defecto** (`LIVE_AUTO_ENABLED=false`, documentado en `.env.example`). Prenderlo significa que el nodo deja de dormir sin que nadie lo pida.

**Paso 3 — panel en la vista de service mode** (`components/service/LivePanel.jsx`). Deriva el estado del nodo, nunca de lo que la vista publicó, con tres fuentes que contestan tres preguntas: `retained.cmd` (qué se le ordenó, cierto apenas se arma), `live_seq` (qué hace de verdad, cierto recién cuando arrancó) y `status` (elapsed/remaining). Un nodo dormido tarda hasta un ciclo en levantar el comando, así que "armado" y "corriendo" son estados separados. `Force` es un botón propio y no un checkbox, porque saltea un piso de seguridad. `Stop` manda `clear`, no un comando propio: un retenido vacío es lo que todos los modos leen como "pará".

### Validación end-to-end en campo (2026-08-09, de noche)

Con `photo_kohm` = 9999 (centinela de oscuridad) y `solar_v` = 3,6 V, muy por debajo del piso de 6,0 V:

- Se armó con **`force`** desde el botón → el firmware salteó el piso de panel. Una sesión normal habría salido con `no_sun` en el `live_seq` 3.
- Corrió a 5 s con `live_seq` 1→6, y se cortó desde el botón **Stop** → `cleared_by_server`, `retained: null`.
- **El backend no armó solo**, correcto: con la luminosidad en el piso la condición de entrada del 65% no se acerca.
- **`live_seq` llega a InfluxDB** — el mapeo de N8N quedó actualizado.

### Bugs encontrados en las pasadas de revisión de los pasos 2 y 3

- **Bloqueo del router MQTT.** `evaluateLiveAuto` publicaba desde adentro de un callback de paho, con el cliente en `OrderMatters` = true (su default): el router despacha de a uno desde una goroutine, así que el `tok.WaitTimeout(5s)` esperaba sobre un router bloqueado en esa misma llamada. Congelaba todo el procesamiento MQTT hasta 5 s por armado. Los publish pasaron a goroutine, con el cooldown seteado **antes** de lanzarla para que no arme dos veces.
- **Bucle de re-armado cada 5 min.** Los dos lados juzgan con sensores distintos; con el panel sombreado y el LDR viendo cielo claro, el nodo salía por `no_sun` a los 15 s y el backend re-armaba a los 5 min, todo el día. Ahora `onStatus` lee el `reason`: si el nodo salió por uno de sus propios pisos, el cooldown pasa a 60 min.
- **La automatización pisaba al operador.** El cooldown sólo corría cuando el backend terminaba la sesión, así que pararla a mano la re-armaba enseguida. Ahora arranca con cualquier comando que abandone el slot — lo que además evita saltar a live justo después de un OTA, cuando el ciclo normal es lo que se quiere mirar.
- **`remaining_s` vs `remaining_sec`** — el heartbeat del `1.16.0` usaba el nombre corto, que el backend no parsea. El campo se descartaba en silencio, anulando el motivo entero del heartbeat.
- **Tooltip mudo** — el botón Force tenía `data-tip` sin la clase `svc-tip`. Verificado renderizado en Chrome tras el fix.
- **El panel decía "running" hasta un minuto de más** — `live_seq` sigue en la última telemetría hasta que llega la siguiente, un ciclo de sueño después.
- **Faltaba la antigüedad** en "última sesión terminó porque…", que sobrevive hasta el próximo status. Es el mismo problema que el dashboard ya había resuelto con `formatAge`.

### Dos cosas que la primera sesión real destapó en la UI (2026-08-09)

Ambas resultaron ser **backend**, no frontend, más un campo nuevo del nodo. Firmware `1.18.0` y backend `1.3.2`.

**1. La cuenta regresiva seguía esperando al nodo a los ~64 s** mientras publicaba cada 5. El intervalo salía de `expectedIntervalSec`, una constante del backend cuyo propio comentario admite haber sido calibrada midiendo InfluxDB sobre 23 ciclos.

**El nodo ahora reporta `next_s`** — los segundos hasta la próxima publicación: `SLEEP_INTERVAL_SEC` en el ciclo normal, `interval_sec` durante una sesión live. El backend lo usa y **suma el overhead de despertar sólo fuera de live**, porque un ciclo dormido lo gasta en WiFi, MQTT y la espera del retenido antes de publicar, mientras que dentro de una sesión el nodo ya está asociado y entre publicaciones sólo está la lectura de sensores. Firmware viejo omite el campo y el supuesto de 60 queda como fallback.

Se hizo en el firmware y no en el backend porque **el backend no puede inferirlo**: `interval_sec` es parámetro del comando (2–60 s), y con los tiers pasaría a ser función del voltaje del pack, que ningún comando declara. Cuesta ~12 B sobre ~220 B de margen.

**2. El `boot_count` congelado se reportaba como falla grave.** Incrementa en `setup()`, así que queda fijo toda la sesión y cada payload posterior al primero lo repite. `current == prev` caía en la rama `current <= prev` y salía como *"RTC memory wiped with no reflash — watchdog or brownout signature"*: **la nota más alarmante del catálogo, una vez por intervalo**, con el nodo funcionando perfecto. Ahora es su propio caso — silencioso en live mode, y fuera de live un `duplicate` que dice lo que realmente significa (el mismo ciclo entregado dos veces) en vez de inventar un reset.

**Decisión: `next_s` no se agregó a N8N.** El backend lo lee del payload MQTT directo, así que la funcionalidad no depende de InfluxDB; como dato histórico es derivable y vale 60 en el 99% de los puntos. **Reevaluar cuando lleguen los tiers**, que es cuando deja de serlo. Ver `weather-station-station-iot/aprendizajes_y_roadmap.md`.

**Verificado en campo (2026-08-09), firmware `1.18.0` + backend `1.3.2`:**

- Ciclo normal: el nodo reporta **`next_s` = 60** y el backend calcula `expectedIntervalSec` = **64** (60 del nodo + 4 de overhead). El número dejó de ser una constante calibrada a mano.
- Sesión live forzada de noche (`solar_v` 3,60 V, muy por debajo del piso): **`boot_count` congelado en [5]** toda la sesión y **cero anomalías acumuladas**. El síntoma reportado —"reset espontáneo de RTC, firma de watchdog o brownout" una vez por intervalo— desapareció.
- Entrega: 104 recibidos de 106 publicados = **1,9%**. Más alto que el 0,19% de la sesión larga anterior, pero sobre 106 muestras contra 535: dos pérdidas mueven mucho el porcentaje con n chico. **A vigilar, no a actuar.**

### Volumen de InfluxDB con live mode — relevado, no es un problema (2026-08-09)

Duda de Mau sobre si la base aguanta el volumen proyectado a años. Medido: **el volumen no es el recurso escaso; el barrido de consultas sí.**

Con live 7 h en días soleados el ritmo pasa de ~1.350 a ~5.760 payloads/día (**4,3×**, no 12× — live se auto-limita a las horas de excedente). Son **~170 MB/año, ~1,7 GB en 10 años**: sobre el disco de 4 TB del NAS, **0,04%**.

Lo que sí escala mal es escanear millones de puntos de 5 s para un gráfico de rango largo. **Disparador a vigilar: si un dashboard de rango largo empieza a tardar, la respuesta es downsampling**, no borrar datos ni achicar live mode. Análisis completo, más las notas sobre la retención infinita y la cardinalidad del tag `firmware`, en `weather-station-station-iot/aprendizajes_y_roadmap.md`.

### Pendientes

- ~~Auto-armado sin estrenar: `LIVE_AUTO_ENABLED` sigue en `false`~~ → **activado a mano el 2026-08-10.** Ver sección "Live mode auto-armado" al principio del documento.
- **Los umbrales de luminosidad (65%/45%) son de primera pasada**, con los anclajes medidos escritos al lado en `models/service.go` para afinarlos con datos.

## ⚠️ El mapeo de campos de N8N descarta en silencio lo que no conoce (2026-08-09)

Al intentar medir la pérdida de live mode se descubrió que **`live` y `live_seq` no llegaban a InfluxDB**. No es cosa de live mode: `log_active` y `log_count` tampoco estaban, y existen desde el `1.3.0` del 28 de julio.

El workflow de N8N arma Line Protocol desde un `fieldMap` explícito, así que **cualquier campo que el firmware agregue es invisible en InfluxDB hasta que se edite ese script a mano**. No está versionado en ningún repo (ver "Deuda conocida"). Al subsistema de viento le va a pasar lo mismo.

**Corregido el 2026-08-09**: Mau agregó los cuatro campos. Notas del código revisado:

- El script escribe **todos los booleanos como `0i`/`1i`**, que es correcto. El `type conflict: bool != int` que rompe cualquier query agregada sobre `dht11_ok` en el histórico viene de **datos viejos**, no de este script.
- `solar_mW` y `system_mW` se escriben como enteros (`${p.solar_mW}i`) y funciona **por casualidad**: el `Adafruit_INA219` con la calibración 32V/2A tiene `powerMultiplier = 2`, así que la potencia siempre sale múltiplo entero. Si esa calibración cambia, `${256.4}i` sería Line Protocol inválido.
- **No se manda timestamp**, así que InfluxDB usa hora de ingesta. Por eso a 5 s se ven intervalos de 2-4 s que el firmware no generó. `live_seq` es exacto igual; los deltas de tiempo no sirven para medir cadencia.

## ✅ Validación del `DHT_WARMUP_MS` 2000 → 1300 (2026-08-09)

**Sin evidencia de problema.** Cero fallos de `dht11_ok`, y el corrimiento aparente del delta contra el DS18B20 resultó ser **confundidor horario**, no el warmup:

| firmware | franja 19:40-20:20 UTC | n | mediana | % negativo |
|---|---|---|---|---|
| `1.13.2` (warmup 2000) | misma franja | 78 | −0,30 | **95%** |
| `1.13.2` (warmup 2000) | resto del día | 2781 | 0,00 | 44% |
| **`1.14.0` (warmup 1300)** | misma franja | 36 | −0,40 | 100% |

El firmware **sin cambiar** ya daba −0,30 y 95% negativo en esa misma franja: el enfriamiento de la tarde hace que el DHT22 —masa térmica chica— siga la caída más rápido que el DS18B20, y la ventana de `1.14.0` cayó entera adentro de ese transitorio. El residuo de ~0,1 °C está en la resolución del propio sensor.

**Método que vale reusar**: comparar distribuciones entre firmwares sin controlar la hora del día lleva a conclusiones falsas en cualquier magnitud con ciclo diurno. La validación sigue corriendo sola porque `1.15.0` y `1.16.0` llevan el mismo warmup.

## 🔎 El charger cicla, y el backend está aliasando ese cicleo (2026-08-09)

Analizado a pedido de Mau, que notaba "carga un ratito, corta, y después picos de generación". **Son ciclos cortos de carga/corte** — no el panel alimentando el módulo.

Un día despejado (2026-08-07, 9 h): **14 rachas de carga y 15 de corte**.

| fase | % del tiempo | `solar_mA` | `solar_v` | `system_v` |
|---|---|---|---|---|
| Cargando | 78% | 197 mA | 12,28 V | **4,192 V** |
| Cortado | 22% | 6,5 mA | ~14,1 V | **3,97 V** |

La firma está en las transiciones: al cortar, el panel **sube** a ~14,2 V (circuito abierto) y la corriente se desploma; al arrancar, **baja** a ~11,5 V (Vmp bajo carga) y salta a ~200 mA. Es terminación por CV más auto-recarga con histéresis, el comportamiento normal de un CN3791 con el pack lleno. Las rachas largas (hasta 3,7 h) son la carga real de la mañana; el cicleo corto aparece recién cuando ya está lleno.

### La consecuencia: tres valores del dashboard oscilan con el charger

| valor | lógica | en carga | en corte |
|---|---|---|---|
| SoC | `socCurve` sobre `system_v` | ~99% | **~75%** |
| `Charging` | `solar_mA >= 20` | true | **false** |
| `energyState` | `solar_v >= 12,5 → StateFull` | charging | **full** |

Ninguno está mal muestra a muestra: muestrean cada 60 s un proceso que cicla cada 1-10 min y reportan la fase instantánea.

**El más engañoso es el SoC.** En fase de corte el pack está **lleno** —acaba de terminar la carga en 4,2 V— y sin embargo lee 3,97 V, que la curva traduce a **~75%**. Son ~25 puntos de error sistemático, y aparecen justo cuando el sistema está en su mejor momento. `battery.go` ya advierte que es una curva en reposo y que `system_v` se mide con WiFi arriba; esto lo agrava.

Dato que confirma lo hundido de la lectura: hay muestras de `system_v` en **4,268 y 4,276 V**, por encima del 4,20 con que arranca `socCurve`. Es el pack durante carga activa. La curva las clampea a 100%, así que no rompe nada, pero el rango real desborda la tabla por los dos lados.

**Propuesta, no implementada**: derivar esos tres valores de una ventana y no de la última muestra. `energy` ya tiene la filosofía correcta —usa `DriftVPerH` sobre horas porque la batería es lo único que integra energía—; el SoC y el flag de carga quedaron instantáneos y desalineados con eso. Un máximo móvil de `system_v` sobre ~15 min daría el voltaje de la fase de carga, mucho más cercano al estado real del pack.

## ✅ Limpieza Spanglish → inglés — terminada, los 3 repos (2026-08-02)

Sesión dedicada exclusivamente a dejar el código de los 3 repos 100% en inglés (identificadores, comentarios, strings, texto de UI), como base para una futura sesión que implemente un sistema de i18n (selector EN/ES en la UI, hoy hardcodeado). Es el mismo pendiente ya anotado en "Pendientes de UI, revisados y anotados para atacar más adelante" (2026-07-29), más abajo en este archivo.

**Alcance acordado con Mau:**
- Sólo código + UI. La documentación narrativa (este archivo, los `CLAUDE.md`, `README.md`, `componentes_y_conexiones.md`, `aprendizajes_y_roadmap.md`, `backend_api_specs.md`, `datos_backend.md`, `logging_system_design.md`) queda en español a propósito.
- Los archivos de hardware (`.fzz` de Fritzing, exports de PCB, el esquemático PNG) quedan **excluidos** de esta pasada — no son código editable como texto y `CLAUDE.md` pide investigar antes de tocar cualquier cosa de hardware.
- Orden: **frontend → backend → IoT**.
- Commits: varios por módulo dentro de cada repo, no uno solo gigante, para que sea revisable.

**Hallazgo clave, vale para las tres pasadas:** los identificadores ya estaban en inglés en todos lados — nombres de función/variable/struct, `json:"..."` tags del backend, tópicos MQTT (`station/<id>/telemetry|status|cmd|log/req|log/data`), keys de `localStorage` (`pressureMode`). Esto convierte la tarea en **traducir comentarios y strings literales**, no en renombrar símbolos que rompan el contrato entre repos o dejen huérfanos datos históricos en InfluxDB. Si en el backend o el IoT aparece algún identificador realmente en español (variable, campo, tópico), parar y confirmar con Mau antes de renombrarlo — ninguno apareció en el frontend, pero no está garantizado en los otros dos repos.

**Regla aplicada para no romper comportamiento real:** valores que afectan el formato/idioma que ve el usuario final —`'es-AR'` pasado a `toLocaleString`/`toLocaleTimeString`, `America/Argentina/Buenos_Aires`, el reemplazo de `.` por `,` en `CalendarView.formatTemp`— **se dejaron intactos**. No son "código en español": son configuración de runtime, y ya estaban anotados en este mismo archivo (sección "Pendientes de UI") como parte deliberada del trabajo de i18n que viene, no de esta limpieza.

**Hallazgo no obvio para la sesión de i18n que viene:** no todo el texto de UI vive en el frontend. `internal/battery/battery.go` (backend) arma strings como los de `TierLabel`/`RiskNote` que el backend le manda al frontend y éste sólo muestra tal cual. La extracción a i18n va a necesitar tocar ese archivo también, no sólo `components/`.

### ✅ Frontend — terminado (2026-08-02)

Los 22 archivos de `src/` más `eslint.config.js` y `vite.config.js`. 7 commits, todos pusheados:
`ad1e058` utils/services · `601830b` app shell + dashboard/calendario · `46a49c9` service mode entry + componentes chicos · `76ea941` BatteryPanel + NodeHealthPanel · `4cdeaba` OtaWizard + PayloadViewer · `7ece61e` LogPanel.jsx (692 líneas, el archivo más grande) · `867f7df` eslint.config.js + vite.config.js.

Verificado `npm run lint` y `npm run build` limpios después de cada tanda. Barrido final por caracteres acentuados y palabras sueltas comunes (esta/esto/solo/aquí/etc.) sobre todo `src/` — cero coincidencias.

`datos_backend.md`, `backend_api_specs.md` y `README.md` quedaron en español (documentación, fuera de alcance).

### ✅ Backend — terminado (2026-08-02)

Los 12 archivos `.go` con contenido en español, más `.env.example` y `.gitignore`. 7 commits, todos pusheados:
`d70a06d` battery+config+luminosity · `15544e6` logdict+logdecode (incluye tests) · `96479b0` models/logs.go+service.go (+ arregla un resto sin tilde en battery.go) · `f4f70c7` api/routes+api/handlers/logs.go · `4ba5fb9` mqttbridge/bridge.go+logs.go (808+453 líneas, el paquete más grande) · `bce4be7` .env.example · `c9d85b7` .gitignore.

**Encontrado durante esta pasada, no antes:** el grep de tildes/ñ del arranque de sesión no alcanza — se coló "tabla de componentes" en un comentario de `battery.go` (sin tilde) que sólo apareció al pasar un segundo grep con palabras sueltas comunes sin acentuar (de/la/el/con/nodo/campo/etc.). Se corrigió y desde ahí se usó ese grep más amplio en cada archivo, no sólo el de acentos. **Si se retoma texto ya "terminado" de este proyecto, conviene repasarlo con ese grep amplio antes de darlo por bueno.**

**Confirmado el hallazgo de la sección de arriba:** `CommandResponse.Note` (bridge.go), `LogState.CantWhy` (logs.go) y las labels de `sensorCatalog` (bridge.go) son texto que el backend arma y el frontend muestra tal cual — ya traducidos, pero son la lista concreta de dónde va a tener que tocar la sesión de i18n además de `battery.go`.

Verificado `go build ./...`, `go vet ./...` y `go test ./...` limpios después de cada tanda (incluye actualizar un test de `logdecode` que buscaba el substring en español `"reinicio del nodo"` dentro de una nota ya traducida — pasa a buscar `"node restart"`).

`CLAUDE.md` quedó en español (documentación, fuera de alcance).

### ✅ IoT firmware — terminado (2026-08-02)

`src/` (command, logging, sensors, service_mode, config/board_config, main.cpp), `platformio.ini`, `infra/` (docker-compose.yml, mosquitto.conf, env.example), `secrets.ini.example`, `.gitignore`, y las dos herramientas de diagnóstico en `tools/` (`brokerprobe/` en Go+Python+PowerShell, `wifi-sniffer/` en C++/PlatformIO+Python). 9 commits, todos pusheados:
`30d23a3` command · `2bb4bec` logging.h/.cpp (incluye el diccionario `LOG_CODES` que renderiza texto de producción, no sólo comentarios) · `dd22689` sensors · `7dc6046` service_mode · `0c72566`+`d78ac7b` config.h+board_config.h (+ arregla un resto "I2C para BMP180" que el primer grep no vio) · `654687d` main.cpp · `c1cdd87` platformio.ini + infra/ + secrets.ini.example · `8997104` tools/brokerprobe (6 archivos) · `4657688` tools/wifi-sniffer (3 archivos) · `500225b` .gitignore.

**Repetido el hallazgo del backend, una vez más:** un grep con glob (`{archivo1,archivo2,...}`) devolvió falsos negativos — dijo que `platformio.ini` no tenía español cuando sí tenía. Se abandonó el filtrado por glob para el chequeo de completitud; el método que funciona es correr el grep (acentos **y** palabras sueltas) sin ningún filtro sobre la raíz del repo entero, y recién ahí triar archivo por archivo en docs/hardware/código. **Vale como regla general para las próximas veces que se retome esta limpieza en otro repo:** no confiar en un grep scoped por glob para declarar un repo "terminado".

Verificado con `pio run` (environments `production`, `development` del firmware principal, y el default `s3_uart` de `tools/wifi-sniffer`) — los tres compilan limpio. También `go build ./...` y `go vet ./...` sobre `tools/brokerprobe`, limpio.

**Nota de seguridad, sin resolver, no es parte de esta limpieza:** `tools/brokerprobe/main.go` tiene un default hardcodeado para el flag `--pass` (`aXdC7nE2gLEe`) que parece una contraseña MQTT real, commiteada en un repo de GitHub. No se tocó porque no es texto en español y cambiarlo no estaba pedido — queda anotado acá para que Mau decida si hay que rotarla y sacarla del default.

`aprendizajes_y_roadmap.md`, `componentes_y_conexiones.md`, `Readme.md`, `PCB/README.md`, `tools/brokerprobe/README.md`, `logging_system_design.md` y `CLAUDE.md` quedaron en español (documentación, fuera de alcance). Los archivos de hardware (`.fzz`, exports de `PCB/`, los `.svg`/`.html` de esquemático) no se tocaron.

### ✅ Verificación de "sin cambios funcionales" + bump de versión, los 3 repos (2026-08-02)

Mau pidió confirmar explícitamente que la limpieza no tocó comportamiento antes de flashear/deployar, con foco en el firmware por ser lo más costoso de arreglar si algo sale mal.

**Método**: tomar el diff completo de cada repo desde el commit anterior a la limpieza, "vaciar" el contenido de todos los strings y comentarios (dejar sólo el esqueleto de código real) y comparar viejo vs. nuevo. Cualquier línea donde el esqueleto cambiara —algo *fuera* de un string o comentario— quedó marcada para revisión manual, línea por línea. Sobre 26 archivos de IoT + 14 de backend + 18 de frontend, **cero cambios de código real**: todo lo marcado fue reflow de comentarios multilínea (el español y el inglés envuelven distinto), texto de UI/logs traducido, o placeholders de ejemplo (`CAMBIA_ESTO`→`CHANGE_THIS`). Un solo caso de identificadores renombrados (`tools/brokerprobe/linkstate.py`: `fotos`→`snapshots`, `grupos`→`groups`, `conectados`→`connected`), verificado sin referencias sueltas y compilando limpio.

Chequeo aparte y específico para el firmware: la tabla `LOG_CODES` (el diccionario que decodifica el backend) mantiene los mismos 14 códigos, mismo número de argumentos y misma secuencia `%a`/`%b` por entrada — sólo cambió el texto humano.

**Dos consecuencias de comportamiento, no roturas, que motivaron el bump:**
1. `_dictFingerprint()` en `logging.cpp` hashea el texto de las plantillas de `LOG_CODES`, así que cambió. Al primer boot con este firmware dispara el mecanismo ya existente para "cambió el diccionario" (resetea nivel y ring de logs en RTC) — mismo camino que cualquier firmware que agregue/reordene códigos, no es nuevo. Si hay una captura corriendo en el nodo de campo al momento de flashear, se pierde — comportamiento esperado, no un bug.
2. El caché de diccionario del backend (`internal/logdict`) está indexado por `FIRMWARE_VERSION`. Sin bump, el backend seguía sirviendo el diccionario viejo (español) cacheado para "1.13.1" y el texto traducido no se hubiera visto reflejado en el LogPanel.

**Bump aplicado** (sin cambios funcionales, PATCH, para que la build sea distinguible de la anterior):
- IoT: `1.13.1` → `1.13.2` (`platformio.ini`, envs `production` y `development`) — commit `4c0d262`.
- Backend: `1.2.0` → `1.2.1` (`internal/version/version.go`) — commit `a566cb4`.
- Frontend: `1.2.0` → `1.2.1` (`package.json`) — commit `b4145b7`.

Los tres repushados. Verificado que compilan/buildean limpio después del bump: `pio run -e production` (IoT), `go build ./... && go vet ./...` (backend), `npm run lint && npm run build` (frontend).

## ✅ Versión 1.2.0 — desplegada y verificada (2026-08-02)

> Desplegada por Mau (las dos imágenes) y verificada contra la Pi: `GET /api/v1/version` responde `1.2.0`, `/weather/current` trae `pressureQnh`, `batteryVolts`, `luminosity` y `energyState`.
>
> **Nota para no confundirse tras cualquier redeploy**: el `energyState` arranca en `unknown` ("Midiendo…") con la deriva vacía, porque el ring de batería del bridge vive en memoria y se vacía al reiniciar el backend. Se resuelve solo alrededor de una hora después. No es una falla.

Backend y frontend en **1.2.0**. Cuatro bloques de trabajo, en orden cronológico.

### 1. Sistema de versionado (no existía)

Ni constante, ni tags de git (cero en los tres repos), ni tags de versión en las imágenes. El `package.json` del front tenía `"version": "0.0.0"` del scaffold. Sólo el firmware estaba versionado.

- **Backend**: `internal/version/version.go`, una `var` (no `const`, para que un pipeline pueda estamparla con `-ldflags`). Se expone en `GET /api/v1/version`, que **no toca InfluxDB ni el broker** a propósito: sigue contestando cuando todo lo demás está caído, que es cuando alguien mira.
- **Frontend**: el campo `version` de `package.json`, leído en build por `vite.config.js` e inyectado como `__APP_VERSION__`.
- **UI**: leyenda `ui 1.2.0 · api 1.2.0` en la esquina inferior derecha. El backend degrada a `—` si no contesta — un hueco ocupado hace que "no contestó" se lea distinto de "misma versión".

> ⚠️ **Las imágenes usan tag mutable**, así que nada obliga a que el número suba cuando cambia la imagen. **Bumpear es el último paso antes de rebuildear.** Ya se pasó por alto una vez y lo tuvo que preguntar Mau. Anotado en el `CLAUDE.md` de los dos repos.

### 2. Presión: QNH por defecto

El nodo publica `pressure_qnh` desde siempre (`readSealevelPressure(ALTITUDE_M)`, 780 m) pero **ninguna query lo seleccionaba** — había sólo un comentario en `influx.go`. La card mostraba los ~923 hPa de presión de estación, que sólo se interpretan sabiendo la altura del sensor, en vez de los ~1013 que es como se cita una lectura barométrica.

Va como `*float64` con `omitempty`: el firmware **omite** el campo cuando la lectura falla (`main.cpp:414`), y colapsar eso en 0 mostraría una presión a nivel del mar de cero. Sin el campo, la card queda como antes, sin switch.

Toggle discreto (chevron + leyenda, ambos clickeables) que persiste en `localStorage`. Separador de miles apagado: `1.012,53` se confunde con el decimal de un vistazo.

### 3. El gráfico de lag térmico ahora grafica luz, no potencia del panel

Leía la irradiancia del INA219 del panel, que mide **la corriente que el cargador pide**, no la luz que llega. Con la batería llena el cargador corta y el valor se desploma con sol pleno. Medido el 31/07, día despejado:

| hora | `photo_kohm` | `solar_mW` | `solar_v` |
|---|---|---|---|
| 14:20 | 0,88 | **2393** | 12,02 |
| 15:20 | 0,94 | **79** | 13,33 |

La luz no se movió y la potencia cayó **30×**. El delator es `solar_v` **subiendo**: el panel yéndose a circuito abierto. Y arrancaba **~3 h tarde** al amanecer.

`internal/luminosity` es el hogar de la calibración (patrón de `internal/battery`). **Lo que costó fueron los dos refs**: anclar `dark_ref` en la oscuridad real da un gráfico que casi no se mueve, porque el crepúsculo se lleva **1,92 de las 3,29 décadas** de rango — 58,5% de la escala para media hora por día. Anclando en el crepúsculo (**50 kΩ**, con `sunny_ref` 0,5) la separación entre nublado y muy despejado pasa de 21 a **34 puntos**.

Tres correcciones sobre la query de Grafana equivalente, por si se lleva allá:
1. **El centinela 9999 se mapea a 0%, NO se filtra.** Es el 54% de las muestras (cubre todas las noches); descartarlo deja un hueco de 13 h que el gráfico interpola en silencio.
2. **Guard contra `≤ 0`** — hay un 0,0 registrado en el bucket y `math.log(0)` es `-Inf`, que clampea a 100%.
3. **Convertir por muestra y después promediar**, o las ventanas de amanecer y atardecer promedian el centinela con lecturas reales.

### 4. El medidor central pasa a ser un estado, no una resta

**El hallazgo más grande de la tanda.** El balance restaba `solar_mW - system_mW`, y esos dos **no están en las mismas unidades**: el del panel es continuo, el del sistema se mide durante el **3,6%** de cada ciclo en que el nodo está despierto. Es un pico, no un promedio.

- **56%** de las muestras diurnas con buena luz reportaban déficit.
- De esas **1099, ninguna** sobrevive prorratear el consumo (210 mW × 0,036 = 7,6 mW).
- La batería coincidía: deriva diaria `0,000 / −0,036 / −0,020 / +0,112 / 0,000 V`. Plana.

El caso reportado por Mau (batería llena, MPPT corta) es real pero es **18% del día**; el grueso son 1595 muestras (81%) donde el 45% decía déficit **mientras cargaba a 266 mW**.

Prorratear por ciclo de trabajo **se evaluó y se descartó**: el ciclo no viaja en la telemetría y el deep sleep está sin medir. Un piso disfrazado de promedio.

`internal/energy` clasifica cinco estados con las señales que sí pueden contestar. **Dos decisiones de diseño que no conviene re-derivar:**

- **La tensión del panel es la señal primaria de "hay luz", no la fotorresistencia.** Separa día de noche con **0% de error** sobre 4972 muestras (máx. noche 4,16 V, mín. día 7,88 V; umbral 6,0 en el medio del hueco). Y evita un modo de falla: `sensors.cpp` emite el centinela 9999 tanto para "oscuridad total" como para **"sensor desconectado"**, así que una LDR despegada haría anunciar que no hay sol al mediodía. La LDR queda de respaldo para cuando el INA solar no reporta.
- **"Lleno" se detecta por el panel en circuito abierto (≥12,5 V), no por tensión de batería.** El CN3791 sólo suelta el panel cuando la batería dejó de aceptar carga. Con el panel sobre 12,5 V el pack medía 4,084 V — bastante debajo de los 4,2 que un umbral ingenuo exigiría, porque `system_v` saguea bajo carga.

La deriva sale del ring en memoria del bridge (sin queries nuevas) y se estima por **mediana de tercios**, no restando punta contra punta: medido en noche profunda, restar puntas da una dispersión p10-p90 de **0,048 V/h** y medianas de tercios la baja a **0,0030**. El umbral de 0,010 queda afuera de la banda de ruido con el segundo estimador y adentro con el primero.

Validado sobre **5509 muestras**: 19-07h descargando, 09-15h y 16-17h cargando/llena, cero déficit en cinco días equilibrados.

### Lo que salió de acá y no es de esta tanda

- **El consumo de reposo pesa más que la ventana activa** — ver `weather-station-station-iot/componentes_y_conexiones.md`. Estimado desde la caída nocturna de la batería: **5,10 mA** totales, de los cuales la ventana activa explica 1,86 mA. Quedan **~3,2 mA (63%)** sin explicar. En mAh/día: activo 44,7 · resto 77,7 · **total 122,4**. Los LEDs están todos descartados (Mau confirmó DS18B20 y ESP32 desoldados); el sospechoso es el **reposo del step-up boost**. **Pendiente: medirlo con multímetro** — no hay firmware que lo resuelva, el INA219 se apaga al dormir.
- **Promediar el consumo en el firmware** — acordado que es conceptualmente correcto: es *adquisición*, no derivación, porque la dinámica sub-segundo del burst de WiFi **no existe en la telemetría** y ningún backend puede recuperarla. No es análogo al punto de rocío, que sí es función pura de datos publicados.

  📄 **El diseño completo vive en [`weather-station-station-iot/aprendizajes_y_roadmap.md`](./weather-station-station-iot/aprendizajes_y_roadmap.md) → "Medir la energía de la ventana activa"** — ahí está el detalle de implementación (qué campos publicar y por qué la integral y no el promedio, la codificación de bits del ADC del INA219, los tres obstáculos conocidos con la librería Adafruit y con el WiFi ocupando la ventana). Se documentó ahí y no acá porque el trabajo de firmware pasa por ese repo, y su `CLAUDE.md` manda el roadmap a ese archivo.

  **Orden acordado**: medir primero el reposo con multímetro. Esto instrumenta 44,7 mAh/día; el reposo son 77,7 mAh/día sin explicar.

## ✅ Tendencia de batería: el gráfico se duplicaba con cada reflash (2026-07-31)

Mau reportó "dos lecturas solapadas" en el gráfico de tendencia de energía de service mode, sospechando que aparecían al deployar firmware nuevo. **La sospecha era correcta, y la causa es exactamente esa.**

Los puntos de `telemetry` llevan un tag **`firmware`** (los tags del measurement son `firmware` y `station_id`). Entonces `from()` devuelve **una tabla por versión que el nodo corrió dentro del rango** — diez en las últimas 72 h, de `1.2.0` a `1.12.0`. `aggregateWindow` y `keep` trabajan por tabla, y `keep(columns:["_time","_value"])` saca la *columna* del tag pero **no fusiona las tablas**: la group key sigue ahí. El `for result.Next()` de Go aplanaba esas diez tablas en un solo slice, concatenadas en el orden en que Flux emite las group keys, que es **lexicográfico por valor del tag** — o sea `1.10.0, 1.11.0, 1.12.0, 1.2.0, 1.3.0, …`.

Resultado: una serie cuyo eje de tiempo avanza, salta para atrás y vuelve a avanzar. Con `XAxis type="number"` cada segmento se dibuja sobre todo el ancho, y eso es lo que se veía como dos trazos superpuestos más una recta larga cruzando el gráfico (la línea que une el salto).

**Arreglo** (`internal/database/influx_battery.go`): `|> group() |> sort(columns: ["_time"])` antes de `aggregateWindow`. Además de arreglar el orden es la aritmética correcta — es una sola batería física, y una ventana que cruza un reflash debe promediar todas sus muestras y no emitir un punto por versión. El `sort()` no es decorativo: `group()` concatena las tablas tal cual y `aggregateWindow` espera la entrada ordenada por tiempo.

**Segundo efecto que arrastraba, en `HandleGetBatteryTrend`.** El cutoff para pegar el ring en memoria al final de la serie sale de `points[len(points)-1].Time`. Con las tablas desordenadas ese último elemento era la cola de la versión que ordenaba última **por nombre**, no la muestra más nueva: quedaba horas en el pasado y `BatteryLiveAfter` volvía a apilar puntos vivos encima de historia que la serie ya traía. Se corrige solo al ordenar la serie; quedó anotado el acoplamiento en el comentario, porque no es evidente que esa línea dependa del orden del query.

**Verificado contra el InfluxDB de producción**, con el backend corriendo local (`MQTT_CLIENT_ID=weather-station-backend-dev`) y el front por `VITE_API_PROXY`: 72 h pasan de **464 puntos con 9 saltos hacia atrás** a **155 estrictamente crecientes y sin timestamps repetidos**. Los tres rangos de la UI (24h/72h/7d) quedan monótonos, y el gráfico se ve como una sola curva continua. `go build`, `go vet` y `go test` limpios.

> ✅ **Desplegado y verificado en campo el 2026-07-31.** Ver [el cierre del bloque](#-desplegado-todo-verificado-contra-la-pi-2026-07-31) al final de esta sección.

### ✅ El mismo bug estaba en las otras cuatro queries — también corregido (2026-07-31)

Mau pidió cerrarlo completo, así que se barrieron **todas** las queries Flux del backend. Las cinco que leen telemetría estaban afectadas (la sexta, el healthcheck, no mira datos). Commit `e4f5a74`.

**El caso más grave, y que nadie había reportado: `/weather/current` servía datos viejos.** `GetCurrentTelemetry` hace `last()`, que con el tag `firmware` contesta **una vez por versión**; el lector Go toma el primer record y Flux emite las group keys en orden lexicográfico. Medido en producción: el dashboard mostraba `2026-07-30T19:12:44Z` con **14,65 °C y balance 46 mW** mientras el nodo publicaba `1.12.0` — **20 h de atraso**, datos de la noche anterior en pleno día de sol (26,2 °C, +2466 mW, SoC 99,6%). Y no se destrababa solo: quedaba clavado hasta que esa versión saliera de la ventana de 24 h, y ahí pasaba a la siguiente **por orden alfabético, no por fecha**.

**El calendario anual mostraba extremos falsos.** `GetYearlyTemperature` corría `aggregateWindow(1d)` por versión, así que un día con reflasheo volvía como varias filas con la misma fecha, cada una con los extremos de *su* pedazo del día. `GetYearlyTable` indexa un map por día, o sea que **ganaba la última escrita** — la versión que ordenara última por nombre. Medido: **127 filas para 109 días**, y el 2026-07-29 informaba 14,86/14,77 °C cuando el día real fue **22,99/5,31**.

| día | antes (roto) | ahora |
|---|---|---|
| 2026-07-29 | 14,86 / 14,77 | **22,99 / 5,31** |
| 2026-07-30 | 11,94 / 11,91 | **15,65 / 11,91** |
| 2026-07-31 | 10,86 / 9,30 | **15,65 / 9,30** |

**`GetDailyRaw` es el único que no corrompía nada**, y conviene que quede escrito para no volver a investigarlo: `GetDailyStats` sólo saca max/min sobre todo el slice, que es independiente del orden, así que leía bien los extremos de una serie desordenada. Se corrigió igual para que no sea una trampa para el próximo que asuma orden temporal. Verificado: la respuesta es byte a byte idéntica antes y después.

**El detalle que no es obvio y cuesta media hora si se re-deriva: no se puede hacer `group()` a secas en las queries multi-campo.** Una columna de Flux tiene un solo tipo y estos campos son mixtos — `solar_mW` y `system_mW` son `long`, el resto `double` —, así que colapsar todo en una tabla deja `_value` ambiguo y la query **falla** con `schema collision detected: column "_value" is both of type float and int`. Hay que agrupar **por `_field`** (`group(columns: ["_field"])`), que fusiona las versiones y deja una tabla por campo, con su `_value` homogéneo. `influx_battery.go` y `GetYearlyTemperature` sí pueden usar `group()` pelado porque leen un solo campo.

Verificado endpoint por endpoint contra el InfluxDB de producción: `/weather/history/recent` (6h/24h/72h) y `/weather/history/day` quedan monótonos, el calendario baja a 109 filas para 109 días sin duplicados, y `/weather/current` devuelve una lectura de hace segundos. `go build`, `go vet` y `go test` limpios.

### ✅ El calendario corrido un día — arreglado, junto con el corte de día en hora local (2026-07-31)

Mau lo confirmó mirando y pidió arreglarlo para que entre todo en el mismo deploy. Decidió además que **los días se corten en hora local (ART, UTC−3)** y que la UI lo diga en algún lado. Backend `2238ec4`, frontend `707b555`.

Eran **dos causas independientes** que se sumaban:

1. **`timeSrc` por defecto.** `aggregateWindow` rotula cada ventana con su borde de **cierre**, así que la ventana diaria quedaba estampada en la medianoche que la termina. Corregido con `timeSrc: "_start"`.
2. **Ventanas cortadas en medianoche UTC**, o sea 21:00 local. Los extremos diarios se comían tres horas de la noche anterior. Corregido con `option location = timezone.location(name: "America/Argentina/Buenos_Aires")`, que además hace que `today()` resuelva en medianoche local. Alcanza a `GetYearlyTemperature`, `GetDailyRaw` y `GetDayHistory` — este último recibía del front una fecha armada con `getDate()` **local** y la leía como día UTC, así que estaba desalineado desde el vamos.

**Los instantes siguen viajando en UTC**, y esto es lo que más importa no re-derivar: el contrato con el front es que **el browser localiza**. `ApiService.getDailyStats` le **agrega una `Z`** al clock string antes de convertir, así que mover la zona en la respuesta hace que reste tres horas **dos veces**. Se intentó y se revirtió — el bug sólo se ve en la UI renderizada, no en la API, que es donde casi se pasa por alto. Lo único que se movió a local son los **bordes de día**, que deciden qué filas existen y eso el browser no lo puede rehacer.

Dos detalles de implementación que no son obvios: la zona va **nombrada y no como offset fijo de −3 h** (el offset es correcto para todo lo que hay en el bucket, pero el nombre sigue siéndolo si el país vuelve a mover los relojes, como hizo hasta 2009); y `time/tzdata` va **embebido en el binario** porque la imagen de runtime es `alpine` pelada sin zoneinfo — ahí `LoadLocation` no falla, **devuelve UTC en silencio**, que es exactamente el bug que esto arregla.

| jul | antes | ahora |
|---|---|---|
| 26 | 10,05 / 7,75 | **21,59 / 4,21** |
| 27 | 12,66 / 11,85 | **30,98 / 6,66** |
| 28 | 30,98 / 6,66 | **22,99 / 5,31** |
| 31 | 10,86 / 9,30 | **27,86 / 15,20** |

Verificado **en la UI renderizada** además de en la API: los 30,98 °C pasan del 28 al 27, la celda de hoy coincide exacto con los extremos del día (28,4 / 15,2 — cosa que antes no podía pasar, porque cada uno usaba un día distinto), y el mínimo del día pasa a marcar `12:00 a. m.` en vez de tomar la noche anterior. Aparece un día más en el año (110 vs 109).

**Indicador de zona en la UI**: badge `ART (UTC−3)` en la navbar, con tooltip que explica que los cortes de día también son locales. Va en la navbar y no en una vista porque aplica a las tres. Nuevo `src/utils/timezone.js` como semilla de la i18n ya anotada más abajo; los call sites existentes siguen hardcodeados a propósito, se migran en esa pasada.

**Queda deliberadamente sin cambiar**: los buckets **horarios** de `GetRecentHistory` y `GetDayHistory` siguen rotulados por su cierre. Cambiarlo correría los gráficos una hora y esa convención ya estaba establecida.

### ✅ Desplegado, todo verificado contra la Pi (2026-07-31)

Mau rebuildeó y pusheó **las dos imágenes** (`backend` y `frontend` — el badge de zona horaria vive en el frontend) y corrió `docker compose pull && up -d`. **Tema cerrado.**

Medido contra `http://192.168.18.250` después del deploy, no reportado de oídas:

| qué | antes | después del deploy |
|---|---|---|
| `/weather/current` | congelado 20 h en el pasado | **4 s de antigüedad** |
| calendario 27/7 | 12,66 / 11,85 | **30,98 / 6,66** (corrimiento corregido) |
| `date` del calendario | `...T00:00:00Z` | **`2026-07-27T00:00:00-03:00`** |
| celda de hoy vs extremos del día | usaban días distintos | **coinciden exacto** (29,42 / 15,20) |
| mínimo del día | tomaba la noche anterior | **`03:00:35Z` = 00:00 local** |
| `battery-trend` 72 h | 464 puntos, 9 saltos atrás | **155 puntos, 0 saltos** |

El `time` de los extremos sigue viajando en **UTC** (`17:34:30Z` para un máximo de las 14:34 local), que es el contrato correcto: el browser localiza. Confirmado que no hay doble conversión.

Este deploy se llevó **cuatro bloques de trabajo acumulados**: el contador de tiempo de captura (2026-07-29), la tendencia de batería, las cinco queries partidas por el tag `firmware`, y los cortes de día en hora local + el badge.

### Nota histórica: cómo se veía el bug antes de arreglarlo

**No tiene relación con el tag `firmware` y no lo introdujo este arreglo** — es anterior y sigue ahí. `aggregateWindow` rotula cada ventana con su borde de **cierre** (`timeSrc: "_stop"` es el default), así que la ventana del día N queda estampada a medianoche del día N+1. Medido:

| celda del calendario | contiene en realidad | max |
|---|---|---|
| 28/7 | datos del **27/7** | 30,98 |
| 29/7 | datos del **28/7** | 22,99 |
| 30/7 | datos del **29/7** | 15,65 |

Hay una segunda dimensión encima: las ventanas son **días UTC**, pero la estación está en Argentina (UTC−3) y el front formatea en `America/Argentina/Buenos_Aires`. Aun corrigiendo el rótulo, un "día" seguiría yendo de 21:00 a 21:00 hora local. **Queda pendiente de decisión de Mau**, porque arreglarlo mueve todas las fechas del calendario y además hay que elegir si el día es UTC o local.

## Vista de service mode — cuatro correcciones, y una necesita redeploy del backend (2026-07-29)

Lista de minor bugs/mejoras que trajo Mau sobre la vista de service mode. Las cuatro están implementadas y **verificadas en el browser** contra un backend mockeado servido por IP de LAN (ver más abajo por qué eso importa). `npm run lint` y `npm run build` limpios; `go build`, `go vet` y `go test` limpios.

> ✅ **Desplegado el 2026-07-31**, junto con los arreglos de las queries de Influx. El contador de tiempo de captura necesitaba dos campos nuevos en el snapshot de estado; ya están en campo.

**1. Los botones de copiar no funcionaban en campo — `navigator.clipboard` no existe sin HTTPS.** Afectaba al copiado de payloads y al del comando de PlatformIO. La API sólo está definida en *secure contexts* (HTTPS o localhost), y el dashboard se sirve por nginx en HTTP plano sobre la LAN, así que `navigator.clipboard.writeText(...)` tiraba un `TypeError` antes de intentar nada. El `catch` pelado se lo comía: de ahí que no apareciera nada en consola.

  **Por qué nunca se detectó**: `npm run dev` sirve desde localhost, que *sí* califica como contexto seguro. Toda la verificación previa de esta vista se hizo ahí. Cualquier cosa que dependa de una API restringida a secure context va a pasar en desarrollo y fallar en la Pi — conviene probar por IP de LAN cuando se toque algo así.

  Corregido con `src/utils/clipboard.js`, que hace fallback a `document.execCommand('copy')` sobre un textarea temporal. Está deprecado pero es lo único que funciona sin TLS. Detalles que no conviene re-derivar: el textarea va `readOnly` y no `disabled` (un `disabled` no se puede seleccionar, y sin selección no se copia nada), y fuera de la vista con `position:fixed` pero participando del layout (`display:none` lo dejaría sin selección posible). El guard por `window.isSecureContext` antes del feature detection no es redundante: hace que en campo se corte sin ningún `await` de por medio, y eso importa porque `execCommand` exige estar dentro del gesto del usuario. La alternativa de fondo sería poner el dashboard detrás de HTTPS, que para una LAN doméstica es un certificado y un dominio para arreglar un botón.

**2. Los niveles de captura ahora dicen el número.** `Anomalías (N1) · ~19.5 h`, `Resumen (N2) · ~8.0 h`, `Verboso (N3) · ~2.7 h`, y el tooltip abre con "Nivel N.". Se unificó en un helper `levelName()` que devuelve `nivel 2 (Resumen)` y se usa en todos los lugares donde antes se nombraba uno solo de los dos — chip de estado, aviso de cambio de nivel, diálogo de confirmación y toasts. El nivel es lo que viaja en el comando y en los payloads; el nombre es lo único que se entiende de un vistazo. Nombrar uno solo obligaba a traducir mentalmente entre la pantalla y el `level` del JSON.

**3. Comenzar/Detener captura ahora muestran que están esperando al nodo.** El síntoma era "clickeo y no pasa nada": el `POST` vuelve en milisegundos, pero el comando queda **retenido** hasta que el nodo despierte, lo lea y lo aplique — hasta un ciclo entero. La UI no cambiaba en nada, y el toast decía "Captura iniciada", que era falso. Ahora el toast dice "Comando publicado", el botón queda deshabilitado con `Comenzando captura…` / `Deteniendo captura…`, y un aviso explica en qué fase está la espera (esperando el wake, con el estimado de `nextWakeInSec`; o "el nodo levantó el comando, falta la telemetría que lo confirme").

  La confirmación exige tres cosas a la vez, y las tres hacen falta: que el nodo reporte el estado pedido, que lo reporte en una telemetría **posterior** al click, y que algo haya cambiado de verdad. Sin la tercera, volver a arrancar una captura en el mismo nivel que ya corría se daría por hecha con la primera telemetría que llegue, aunque el nodo todavía no hubiera leído el comando. Esa tercera condición mira tres señales porque ninguna sola alcanza: el nodo limpia el retenido al consumirlo (pero ese publish puede perderse como el 42% de los otros), el nivel cambia (pero no si se re-arranca en el mismo), y el contador retrocede — `logging_configure()` vacía el ring, y el contador nunca baja solo porque satura en la capacidad cuando empieza a pisar lo viejo. Timeout de 4 min (tres ciclos y monedas) que suelta la UI sin deshacer nada: el comando sigue retenido y el nodo lo va a aplicar cuando pueda.

  **Hallazgo del firmware que salió de acá, y que cambió el diseño**: un `log_on` publicado **mientras el nodo está en service mode se pierde en silencio**. El loop de `service_mode.cpp` sólo reacciona al topic de comandos cuando llega **vacío** —ese es el "salí de service mode"— y descarta cualquier otro payload; después, al cerrar la sesión, `serviceMode_exit()` limpia el topic y se lleva puesto el `log_on` que estaba esperando. Y como el topic retenido guarda un mensaje solo, publicarlo **pisa el `maintenance` que sostiene la sesión de OTA**. Era fácil caer ahí, porque el propio panel empuja a activar service mode para el paso de transferir. Así que los botones de captura ahora se deshabilitan con el nodo en service mode (o con un `maintenance` retenido esperando), explicando que el comando no se demoraría sino que se perdería. Transferir sigue habilitado: las dos mitades del panel tienen disponibilidad opuesta a propósito.

**4. Contador de tiempo de la captura activa.** Va en el chip de estado —`Capturando · nivel 2 (Resumen) · 544/768 · 3 h 7 min`—, así que se contesta "¿ya pasaron las 2 h que quería capturar?" sin abrir el panel, que era el pedido. Desplegado también en el cuerpo con la hora absoluta.

  El nodo no puede darlo: no tiene reloj, y su única marca de arranque es la entry `LOG_CAPTURE_START`, que recién se ve **después de transferir** — o sea justo la operación cara que esto tiene que evitar. Así que lo deriva el backend (`trackLogCapture`) observando las transiciones de `log_active`/`log_count` en la telemetría, y lo expone en `LogState.ActiveSince`. Precisión: un ciclo (~64 s), y peor si justo se perdió el payload del ciclo donde arrancó.

  Dos decisiones que importan. **Se reinicia cuando el nodo vacía el ring**, no sólo cuando arranca una captura de cero: cambiar de nivel y transferir con `keep:true` también dejan la memoria vacía, y en los dos casos la ventana que el nodo tiene guardada vuelve a empezar — que es lo que la pregunta realmente quiere saber. Y **`ActiveSinceExact` distingue haber visto arrancar la captura de haberla encontrado ya corriendo** (backend reiniciado). En el segundo caso el número es un piso y no un dato, y se muestra como `≥ 3 h 7 min` con "Corriendo desde *antes* de las 15:11": decir "hace 3 min" sobre una captura de seis horas sería peor que no mostrar nada, porque se leería como que arrancó recién.

**Dos menores corregidos de paso, en el mismo panel:**

- El label del botón de transferir miraba `busy`, que comparten todas las acciones del panel, así que arrancar una captura lo ponía en `Transfiriendo…` sin que nadie transfiriera. Ahora tiene su propio flag.
- El botón de "Activar service mode" del panel de logs se apagaba con `session.armed`, que el backend prende con **cualquier** comando retenido — incluido el `log_on` que acabábamos de publicar nosotros. Ahora chequea que el comando retenido sea efectivamente `maintenance`.

**Cómo se verificó**: mock del backend sirviendo el build por `http://192.168.18.27:8099`, o sea por IP de LAN y no localhost, para que el browser **no** considere la página un contexto seguro — la condición exacta que rompía el punto 1. Confirmado `isSecureContext: false` y `navigator.clipboard: undefined` antes de empezar. El copiado se probó end-to-end: copiar un payload y pegarlo con Ctrl+V en el input de JSON crudo, verificando que el texto pegado fuera el del renglón clickeado (`boot_count 4621`). El mock scriptea el timing real del comando retenido —lo retiene, lo consume a los 6 s, confirma por telemetría a los 9 s— así que las tres fases del punto 3 se vieron pasar. Los puntos 2 y 4 se verificaron en las dos ramas, exacta e inexacta, más el bloqueo por service mode.

## Pendientes de UI, revisados y anotados para atacar más adelante (2026-07-29)

Salieron de una pasada de revisión del frontend. **Ninguno está tocado** — se acordó enfocar la sesión en service mode.

- **El idioma está partido en dos.** Dashboard y calendario están enteros en inglés ("Live Data", "Max Temp", "Loading Weather Station..."); toda la vista de service mode está en español. Se nota fuerte al cambiar de vista. La idea es un **sistema de i18n con inglés/español switcheable**. Para React/Vite el camino estándar es `react-i18next` con un JSON de recursos por idioma, el idioma elegido persistido en `localStorage` y un selector en la navbar. Dos cosas a tener en cuenta cuando se encare: (1) hoy hay `es-AR` y `America/Argentina/Buenos_Aires` hardcodeados en varios `toLocaleTimeString`/`toLocaleString` —dashboard, calendario, `ServiceApi.js`, `BatteryPanel`—, así que el locale de formato tiene que pasar a salir de la capa de i18n o va a quedar desincronizado del idioma de los textos; y (2) el costo real no es el cableado sino el volumen: la vista de service mode es deliberadamente explicativa y tiene párrafos largos y decenas de tooltips con prosa técnica en español. Extraerlos es mecánico, traducirlos bien no.
- **Cambiar el rango de tiempo del dashboard borra la vista entera.** `Dashboard.jsx` hace `setIsLoading(true)` dentro del efecto que depende de `timeRange`, y el `if (isLoading)` devuelve el spinner a pantalla completa. O sea que un click en "6h" tira abajo las stat cards y el balance energético, que no dependen del rango. Debería recargar sólo la serie histórica.
- **`stats.maxTemp.value` sin guard** (`Dashboard.jsx`, bloque de extremos del día). El `if` de arriba chequea `!stats` pero no que traiga `maxTemp`/`minTemp`, así que un `/weather/stats/daily` sin esas claves revienta el render.
- **El dashboard pollea `/weather/current` cada 3 s** y el nodo publica cada ~64 s: son ~20 requests por cada dato nuevo. No es un bug, pero el intervalo no tiene relación con el ritmo real de la fuente.

## Deploy completo — backend, frontend y firmware `1.3.1` en producción (2026-07-28)

Todo el sistema de logs está desplegado y corriendo. **El nodo en campo corre `1.3.1`**, flasheado por Mau por fuera de la sesión de trabajo. Ya no queda ninguna acción manual pendiente de este bloque.

Lo que se hizo, en orden:

**1. Rebuild y push de las DOS imágenes.** `maulpdocker/weather-station:backend` y `:frontend` en Docker Hub eran anteriores a todo el sistema de logs; sin esto el `docker compose pull` bajaba lo viejo.

**2. `git pull`** en el clon de `weather-station` (repo main) de la Pi, para levantar el `docker-compose.yml` nuevo. Agrega un volumen `backend-data` montado en `/data` para el cache del diccionario de logs. Importa porque el diccionario código → texto sólo se puede pedir al nodo, y el nodo sólo conoce el de la versión que corre **ahora**: sin el volumen, cada redeploy lo borra y deja ilegible cualquier export de una versión vieja. No hizo falta tocar el `.env` — el compose define `LOG_DICT_PATH` en `environment`, que gana sobre `env_file`.

**3. `docker compose pull && docker compose up -d`**.

**4. Reflash a `1.3.1`.** Bumpeado desde `1.3.0` por la corrección de `LOG_PUBLISH_FAIL` (distinguir buffer de conexión caída). Cambió el diccionario de códigos, así que al flashear la huella dejó de coincidir y cualquier captura en curso sobre `1.3.0` se descartó — comportamiento correcto y esperado.

**Nota para probar en local**: si levantás el backend en la máquina de desarrollo, pisá el client ID o va a pelearse con el de la Pi por el mismo (`MQTT_CLIENT_ID=weather-station-backend-dev go run ./cmd/server/main.go`). Para probar sólo cambios de UI contra el backend ya desplegado alcanza con `VITE_API_PROXY=http://192.168.18.250 npm run dev`.

## No hay sesión entre front y backend — pero la historia se veía como si fuera actual (2026-07-28)

Volver al dashboard después de una noche mostraba payloads y anomalías de horas atrás, lo que se leía como una sesión que quedaba abierta. **No la hay**: el backend es el cliente MQTT, corre siempre con o sin browser —eso es lo que hace que el banner de comando retenido y el watchdog de sesión funcionen sin nadie mirando— y ceba cada conexión nueva con su ring buffer a propósito, para que el visor no abra vacío.

Lo que sí estaba mal es que esa historia no se distinguía de lo actual: `formatClock()` imprime `HH:MM:SS` y nada más, así que un evento de anoche se ve idéntico a uno de hace un minuto. Medido contra el backend desplegado, abrir el dashboard entrega **57 payloads que abarcan 1,3 h**, y el cliente pide hasta 100 (~1,8 h tras una noche).

Corregido con antigüedad relativa (`formatAge()`, que devuelve null por debajo de 2 min para no ensuciar lo que sí es en vivo), un separador entre el backlog y lo que llega después, y el mismo tratamiento en las discontinuidades de `boot_count` — ahí es donde más confundía, porque la lista guarda las últimas 20 sin tope de tiempo. El visor pasó a llamarse "Payloads del broker".

De paso se revisó el camino de limpieza del SSE por si había un leak de suscriptores, que era la otra lectura posible del síntoma: `HandleStream` cierra con `defer Unsubscribe` y sale por `r.Context().Done()`, y `broadcast()` es no bloqueante. **No había nada que arreglar ahí.**

## ✅ RESUELTO: forzar 802.11b lleva la pérdida de 39% a 0% (2026-07-30)

**`1.12.0` con `esp_wifi_set_protocol(WIFI_IF_STA, WIFI_PROTOCOL_11B)`.**

**Confirmado sobre 18 h de InfluxDB (2026-07-31), un único dataset homogéneo que abarca los dos firmwares:**

| firmware | ventana | ciclos | perdidos |
|---|---|---|---|
| `1.11.0` (tasas OFDM, el default) | 1,85 h | 107 | **37 = 34,6%** |
| `1.12.0` (forzado a 11b) | **16,05 h** | **922** | **3 = 0,3%** |

`z = 17,4`, `p = 1,9 × 10⁻⁶⁷`. **Una reducción de 106×**, y ya no sobre una ventana elegida: 922 ciclos cubriendo una noche entera. Queda **una pérdida cada 307 ciclos, o sea una cada 5,4 h.**

Las tres pérdidas fueron a las **23:11**, **06:09** y **06:10** local — las dos últimas consecutivas, probablemente un mismo evento de dos ciclos. No hay patrón horario ni agrupamiento que sugiera una causa sistemática remanente.

Esto además **cierra el problema del confundidor ambiental** que arrastraba toda la investigación: al venir los dos brazos del mismo dump y cubrir el `1.12.0` un ciclo día/noche completo, ya no hay forma de que la mejora sea un artefacto de la hora en que se midió.

_(Medición anterior, más chica, que ya apuntaba a lo mismo: 22/57 = 39% contra 0/40 = 0%, `p = 7,9 × 10⁻⁶`.)_

**Por qué funciona.** A 1-11 Mbps (DSSS) la sensibilidad requerida es 5-10 dB menor que en OFDM. El enlace del nodo estaba justo en el margen —lo dice todo lo medido antes: 16% de reintentos hasta en los ciclos sanos, rachas de 10+ reintentos agotando el límite— y bajar la tasa compra exactamente los dB que faltaban. El costo es tiempo de aire: una trama de 660 B tarda 0,5 ms a 11 Mbps contra 0,1 ms a 54, irrelevante en un nodo que transmite un puñado de tramas por minuto.

### ⚠️ Se llegó por un razonamiento equivocado, y conviene que quede escrito

La hipótesis que llevó a probar 11b fue: *"el sniffer captura las tramas de gestión del nodo (1 Mbps) y ninguna de datos (OFDM), a la misma distancia y en el mismo instante — luego las de tasa alta están al límite"*. **Esa observación era un artefacto.**

Entre las dos capturas que se compararon, el ESP32 sniffer había cambiado de posición: está sobre un escritorio regulable que se movió de 78 cm a 101 cm. **A 2,4 GHz eso son casi dos longitudes de onda** (λ ≈ 12,5 cm), suficiente para pasar de un máximo a un nulo de multitrayecto.

Verificado en vivo con un experimento controlado (marca a las 18:51:39, escritorio subido a las 18:52):

| escritorio | tramas del nodo | RSSI del nodo | RSSI del AP |
|---|---|---|---|
| abajo | **0** | inaudible | **-14 dBm** |
| arriba | **47** | -74 dBm | **-20 dBm** |

El control es que **el AP quedó 6 dB peor** mientras el nodo pasaba de inaudible a audible: no fue una mejora general del receptor, fue multitrayecto específico de ese trayecto. Y confirmado por partida doble: la captura de las 11:13 —sin 11b y con el escritorio arriba— **sí tenía** tramas de datos del nodo (`data: 40`, `qos-data: 27`).

**La lección de método**: el sniffer es un instrumento y su posición es parte de la calibración. Para comparar capturas entre sí hay que dejarlo fijo y anotado. Es el mismo error que ya habíamos identificado con el horario, cometido en otra dimensión.

La intervención resultó correcta igual, porque el mecanismo físico que la justifica —tasas bajas necesitan menos margen— era cierto por su cuenta y estaba sostenido por el resto de la evidencia.

### Limpieza de cierre (2026-07-31)

- **`1.13.0` saca los campos `pv_*` y el código de las balizas.** Los `pv_*` contestaron su pregunta y el detector de huecos de `boot_count` ya da la tasa de pérdida gratis; salen 55 B del payload (581 → ~526 B de 741), margen que va a querer el subsistema de viento. Las balizas nunca se flashearon en campo, así que era código muerto. Ambos vuelven con un revert si hacen falta.
- **El instrumental se versionó en [`weather-station-station-iot/tools/brokerprobe/`](./weather-station-station-iot/tools/brokerprobe/)**, con README. Antes vivía en el scratchpad de la sesión, que es temporal — y `STATUS.md` lo referenciaba desde ahí. Es lo que bajó el costo de medir la pérdida de una noche a 35 minutos.
- **Bug de InfluxDB corregido de paso** (backend): los puntos llevan un tag `firmware`, así que `from()` devolvía una serie por versión y `last()` contestaba una vez por cada una — el dashboard mostraba la que ordenara primero alfabéticamente, con dato "en vivo" congelado 8 h en el pasado. Lo destapó esta sesión sin querer, al dejar ~7 versiones dentro de la ventana de 24 h.

### Pendientes que deja

- **Confirmar en una ventana larga** (varias horas, distintos momentos del día) que el 0% se sostiene. 40 ciclos son concluyentes contra el 39%, pero no dicen nada sobre el comportamiento nocturno o con lluvia.
- **Evaluar `WIFI_PROTOCOL_11B|WIFI_PROTOCOL_11G` como término medio** si alguna vez molesta el tiempo de aire. Hoy no molesta.
- **La confirmación de entrega en banda queda sin urgencia**, pero sigue siendo la única defensa real contra una pérdida silenciosa. Vale como red de seguridad si el enlace vuelve a degradarse.
- **El margen sigue siendo escaso**: que 23 cm cambien tanto lo demuestra. La altura y orientación del nodo dentro de la caja estanca es una palanca gratis que nunca se tocó.

## 🎯 Causa raíz (análisis previo, superado por lo de arriba): el enlace al límite (2026-07-30)

**Encontrada con el sniffer 802.11.** No es el AP echando al nodo, no es steering, no es el driver colgado. **El nodo transmite y el AP no lo escucha.**

Las tres mediciones del aire, con el sniffer al lado del AP (o sea, oyendo aproximadamente lo que oye el AP):

| | mediana | rango | n |
|---|---|---|---|
| tramas **del nodo** | **-74 dBm** | -76 a -72 | 100 |
| tramas **del AP** | **-16 dBm** | -24 a -13 | 229 |

- **El 34% de las tramas del nodo salen con el bit RETRY.** Un enlace sano está en un dígito.
- **Ninguna trama de deauth/disassoc proviene del AP.** Las 25 que aparecieron en una ráfaga son del **nodo hacia el AP**, con `reason=8` ("la estación se está yendo del BSS"): es el `WiFi.disconnect(true)` de `goToDeepSleep()`. El nodo se despide, lo retransmite **25 veces** —24 con RETRY— y el AP no se lo reconoce ni una sola vez.

### Por qué esto invalida el análisis anterior, y no un poco

**Todo el descarte de "no correlaciona con el RSSI" usaba el RSSI equivocado.** `WiFi.RSSI()` mide lo que el nodo **recibe** del AP: -62/-64 dBm, saludable. La dirección que falla es la otra, y el nodo no tiene forma de medirla. Son **12 dB de asimetría** entre los dos sentidos del mismo enlace.

Y hay un agravante documentado que ahora se lee al revés: en su momento se subió el router **al máximo de potencia** porque "en medium el nodo no conectaba". Eso mejoró el downlink —el único que se estaba mirando— y **no hizo absolutamente nada por el uplink**, que es el que falla. Enmascaró el síntoma.

Con esto, todo lo medido antes encaja sin hipótesis extra:

- El enlace "se muere en los dos sentidos" porque el uplink agota los reintentos: el AP sí le llega al nodo, pero los ACK del nodo no vuelven, así que el AP también deja de insistir.
- El `LOG_PUBLISH_OK` engañoso: el nodo entrega los bytes a lwIP y nunca sabe que el frame no fue reconocido.
- Los ciclos perdidos que cierran con `WL_CONNECTED`: nadie lo desasoció, simplemente no lo oyen.
- El `DISCONNECT` que nunca llegaba al broker, y con él la sesión colgada que provocaba el takeover por client-ID duplicado en Mosquitto. Era este mismo fenómeno una capa más arriba.
- La no correlación con el RSSI **del nodo**, y la no correlación con el tamaño de frame (un management frame de 30 B falla igual que un PUBLISH de 503 B — no es tamaño, es margen).

### Confirmación con una hora de sniffer + broker en paralelo (2026-07-30)

59 ciclos sobre `1.10.0` (power save ya restaurado), con el sniffer y el `brokerprobe` corriendo juntos y cruzados por reloj de pared. **16 perdidos = 27%.**

| grupo | n | RSSI del nodo en el AP | % de tramas con RETRY | tramas | duración |
|---|---|---|---|---|---|
| ciclos que llegaron | 42 | **-74 dBm** | **16%** | 26 | 2421 ms |
| ciclos perdidos | 15 | **-74 dBm** | 37% | 36 | 5427 ms |

**El RSSI es idéntico entre los dos grupos.** La diferencia de reintentos NO sirve para explicar nada: es casi tautológica, porque un ciclo perdido es por definición uno cuyas tramas no fueron reconocidas, y cada no-reconocimiento genera un reintento. El dato que sí importa y no es circular es otro:

> **Hasta los ciclos SANOS tienen 16% de reintentos.** Un enlace sano está en 1-5%.

Y la tasa global se mueve muchísimo con el ambiente — medida en tercios de esa misma hora: **29% → 54% → 41%**.

**Cómo se decide entonces cuál ciclo se pierde.** Mirando las rachas de reintentos consecutivos aparece una distribución bimodal: 133 rachas cortas (1-3 reintentos, la trama termina pasando) y **20 rachas de 10 o más**, que es el límite de reintentos agotándose y la trama descartada. Esas 20 se corresponden bien con los 15 ciclos perdidos.

O sea: **el margen malo explica el régimen (por qué se pierde ~1 de cada 4), pero no cuál ciclo cae — eso lo decide que una racha de fallos consecutivos agote el límite.** Es una buena noticia para el plan: cada dB que se gane baja la probabilidad de fallo por trama, y como las rachas son potencias de esa probabilidad, la tasa de pérdida debería bajar **más que proporcionalmente**.

### ⚠️ Corrección de método: las comparaciones entre ventanas tienen un confundidor ambiental

La no-estacionariedad medida arriba (29% → 54% de reintentos **dentro de una misma hora**) obliga a bajarle el precio a todas las comparaciones entre ventanas tomadas en momentos distintos:

- **Power save ON vs OFF**: 4/32 = 12% (anoche 22:20) contra 16/59 = 27% (hoy 11:13). `z = -1,61`, `p = 0,11` — **no significativo**, y encima cambió la hora del día junto con el setting. No se puede atribuir.
- **El 41% → 12% atribuido al stack de cambios del router** también queda más débil de lo que parecía. El `p = 0,009` sigue siendo el número correcto, pero suponía que las dos ventanas eran comparables salvo por los cambios — y ahora sabemos que el ambiente solo mueve la tasa en ese orden.

Para cualquier A/B futuro que importe: **medir los dos brazos alternados en la misma franja horaria**, o aceptar que sólo se pueden detectar efectos grandes.

### Qué hacer, por costo creciente

1. **`WiFi.setTxPower()` al máximo** y verificar con `getTxPower()` qué está usando hoy. Es una línea y puede que ya esté al máximo, pero hay que mirarlo antes de suponerlo.
2. **Antena y orientación del nodo dentro de la caja estanca.** Es donde más margen hay para ganar dB gratis: una antena de PCB cerca de la batería, del cableado o de la propia PCB pierde muchísimo. Vale medir con el sniffer antes y después de mover la placa dentro de la caja.
3. **Acercar un AP al nodo.** Hoy los dos AX3000 están a **2 m uno del otro**, con lo cual el segundo no aporta cobertura. Reubicarlo cambiaría el problema de raíz — la limitación es que sostiene por cable a las RPi y la tele.
4. **Bajar el ruido del canal.** El canal 1 solapa con `Stitch` (canal 3, 82% de señal, **25% de uso de canal**). A -74 dBm de señal útil, el ruido del vecino pesa. El canal 11 se veía más limpio.

**El fix de la re-asociación al fallar `mqtt.connect()` sigue teniendo sentido** —recupera ciclos cuando el enlace se recompone— pero ahora se entiende como paliativo, no como solución: si el AP no oye al nodo, reasociarse tampoco lo va a oír.

## ⚠️ Pérdida de telemetría — DÓNDE RETOMAR (fin de la sesión del 2026-07-29)

Estado al cerrar: la pérdida bajó de **41% a 12%** (significativo, `p = 0,009`) y el modo de falla quedó acotado a una sola clase. Lo que hay que hacer, en orden:

1. **Implementar la re-asociación al fallar `mqtt.connect()`** — es el arreglo que corresponde al 12% que queda, y está justificado abajo. **No estaba empezado al cerrar la sesión.**
2. **Terminar la captura con el sniffer**, que quedó a mitad de camino por un problema de puerto serie, no del sniffer (detalle más abajo). Es opcional: contesta *por qué* se muere el enlace, no hace falta para arreglarlo.
3. **Volver `WIFI_POWER_SAVE` a 1** y remedir. Está en 0 sólo para no mover dos variables mientras se probaba el router; ya se demostró que no compra nada, y cuesta ~22 mAh/día.

Lo que corre en campo al cerrar: **`1.9.0`**, con la SSID `Ire y Mau IoT`, `WIFI_POWER_SAVE 0` y los campos `pv_*` de diagnóstico. Router: 2,4 GHz en canal 1, sin `ax`, los dos AP.

**Herramientas nuevas, que hacen barato repetir cualquier medición** (antes esto costaba una captura de logs y una sesión de service mode; ahora son 35 min desde la LAN):

- `brokerprobe` (Go, en el scratchpad de la sesión) — suscriptor propio que además lee los contadores `$SYS` del broker. Da la tasa de pérdida y si el PUBLISH entró al broker.
- `linkstate.py` / `analyze.py` — cruzan los `pv_*` y la aritmética de bytes.
- `pingstorm.ps1` — sondeo ICMP que acota cuándo muere el enlace dentro del ciclo.
- `tools/wifi-sniffer/` (versionado, en el repo del firmware) — captura 802.11 en modo promiscuo sobre una ESP32-S3 de banco.

### El sniffer quedó listo pero sin capturar todavía

No es un problema del sniffer: la placa arrancaba en **modo descarga** (`rst:0x15, boot:0x23 (DOWNLOAD(USB/UART0))`, "waiting for download"), esperando un flasheo que nunca llegaba, y por eso no imprimía nada. Lo causó tocar RTS a mano para "resetearla" — en el USB-Serial-JTAG del S3, DTR y RTS gobiernan IO0 y EN con lógica propia del periférico, así que cualquier toque se interpreta como secuencia de arranque. El monitor de PlatformIO probablemente hacía lo mismo al abrir el puerto.

**Para retomar**: el `platformio.ini` del sniffer ahora tiene dos entornos y el default es `s3_uart`, que saca el `Serial` por UART0 — hay que **enchufar el cable en el conector rotulado `UART`**, no en el `USB`. Ese es un puente USB-serie común, sin re-enumeración en cada reset ni rarezas de strapping. Se agregó además un latido cada 15 s, porque el nodo transmite 2,3 s cada 63 y sin eso no hay forma de distinguir "vivo y esperando" de "colgado".

Qué buscar en la captura, que son tres ramas mutuamente excluyentes: el nodo **sigue transmitiendo** con `Retry=1` y sin ACK (el AP lo dio de baja), el nodo **deja de transmitir** (se colgó su driver), o aparece un **deauth/disassoc** con su reason code.

## ⚠️ Pérdida de telemetría: se muere la ASOCIACIÓN WIFI a mitad del ciclo (2026-07-29, sesión dedicada)

**Localizado, y una capa entera más abajo de donde se lo venía buscando.** No es el broker, no es la entrega a los suscriptores, no es MQTT, no es TCP y no es el margen de RF. **El nodo se asocia bien, y unos cientos de milisegundos o unos segundos después deja de estar en la red — en los dos sentidos.** Todo lo demás que se venía midiendo son consecuencias de en qué punto del ciclo cae ese corte.

La prueba: sondeando el nodo con ICMP cada 150 ms (contesta ping, tiene IP estática) mientras se medían las llegadas al broker, **la ventana en que el nodo responde predice exactamente hasta dónde llega el ciclo**:

| ventana alcanzable por ICMP | hasta dónde llega el ciclo |
|---|---|
| 0–180 ms | ni siquiera conecta al broker |
| 470–1100 ms | conecta al broker, no llega a publicar |
| 2150–2700 ms | publica y cierra limpio |

El publish de telemetría sale a los ~2290 ms, así que sólo los ciclos del tercer grupo lo logran. Como el nodo no se puede enterar —en QoS 0 no hay ack y `PubSubClient::publish()` sólo informa que lwIP aceptó los bytes—, publica contra un enlace muerto y registra `LOG_PUBLISH_OK`. De ahí salía el dato engañoso que sostuvo todas las hipótesis anteriores.

**Esto reinterpreta un descarte que estaba documentado como firme**: *"no es WiFi — asoció al primer intento las 30 veces, cero `WIFI_FAIL`"*. Es cierto y es irrelevante: la asociación **siempre** funciona, se muere después, y `connectWiFi()` no vuelve a mirar `WiFi.status()` en todo el resto del ciclo.

**Descartado que sea un reset o un panic**: el nodo volvería a conectarse ~350 ms más tarde y aparecerían dos renglones en el log del broker en el mismo ciclo. No aparecen, y los wakes siguen clavados en la grilla de 62-63 s.

**Descartado el tamaño de frame**, que era la otra lectura posible de "el CONNECT de 67 B pasa y el PUBLISH de 503 B no": pings alternados de 32 B y 470 B *dentro* de la ventana despierta dan 88,3% y 91,7% de éxito. El grande no falla más que el chico.

### Dos hipótesis probadas y descartadas (2026-07-29, noche)

Se flashearon las dos juntas —SSID nueva + `WIFI_POWER_SAVE 0`— y se midieron 33 ciclos de `1.8.0`. **Ninguna resolvió el problema.**

**Resultado: 9 perdidos de 33 = 27%**, contra el 41% del baseline. Parece mejora pero **no lo es estadísticamente**: dos proporciones, z = 1,13, p ≈ 0,26. Con estos tamaños de muestra no se puede distinguir de 41%. Y la firma es idéntica — `publish/messages/received` = 24 = las 24 entregadas, y los ciclos perdidos entregan al broker sólo el CONNECT (~62-70 B) o CONNECT+SUBSCRIBE (~152 B).

**El modem sleep queda descartado, y esta vez con la verificación hecha.** Era fácil que `WiFi.setSleep(false)` no tomara efecto (el modo se aplica sobre el driver ya inicializado y `WiFi.begin()` puede pisarlo), así que se comprobó por fuera del firmware, midiendo el RTT de ICMP:

| | mediana | mínimo |
|---|---|---|
| `1.5.0`, power save por default | 42 ms | — |
| `1.8.0`, `WIFI_POWER_SAVE 0` | **7 ms** | 3 ms |

La línea funcionó —el AP dejó de bufferizar hasta el DTIM— y **aun así la asociación se sigue muriendo**. O sea que dormir la radio no era la causa.

**El band steering queda muy debilitado**: `Ire y Mau IoT` tiene un solo BSSID, en una sola banda y en un solo AP, así que no hay nada hacia donde stearlo, y el fenómeno persiste igual.

**Dato nuevo que sí quedó**: incluso con power save apagado, 5 de 57 respuestas ICMP tardan **108-494 ms** en una LAN. Eso es reintento a nivel MAC, y apunta a contienda de aire o al comportamiento del AP, no a margen de RF (el RSSI sigue clavado en -64 dBm y es idéntico en los ciclos que llegan y en los que no).

### Topología de red, que resultó ser parte del problema (2026-07-29)

No es una red doméstica estándar y conviene tenerlo escrito:

- **ONT/router del ISP** (Huawei EchoLife EG8041V5), `192.168.18.1` — hace de **servidor DHCP** de toda la casa. El ISP no lo pone en bridge. Su WiFi no se usa.
- **AX3000 "principal"** — colgado del ONT por ethernet gigabit, hace de AP. Acá se asocia el nodo.
- **Segundo AX3000 idéntico**, a 2 m del primero, unido por **WiFi**, y detrás de él por ethernet: la RPi del broker/N8N/backend, el NAS con InfluxDB y el smart TV. Se hizo así porque no se puede tirar cable hasta ese rack.

Consecuencia que importa: **el broker está detrás de un salto inalámbrico**, y los dos AX3000 son una **mesh**, no un puente tonto. El escaneo lo confirma — `Ire y Mau` tiene **cuatro BSSIDs** (dos por AP, uno por banda), y **las dos radios de 2,4 GHz están en el mismo canal 11**, a dos metros una de la otra.

Detalle que no es síntoma aunque lo parezca: **el nodo no aparece en la lista de dispositivos del ONT**, y es esperable por dos motivos independientes — tiene IP estática, así que nunca pide un lease DHCP; y su tráfico va sólo al broker, dentro de la LAN, así que los frames nunca tocan el ONT. Los logs de `service quality of ipv4 DNS on wan1` del ONT también son ruido: son del monitoreo WAN, y el nodo no hace una sola consulta DNS (el broker está por IP).

### Resultado con el stack completo: 41% → 12%, y el modo de falla se angostó (2026-07-29, noche)

Medidos 32 ciclos de `1.9.0` con **todos** los cambios aplicados (SSID de IoT, `WIFI_POWER_SAVE 0`, los dos AP fuera de `ax`, canal 1): **4 perdidos = 12%**, contra el 41% del baseline. `z = 2,61`, **`p = 0,009`** — la mejora acumulada es real.

**Pero no se puede atribuir a una perilla concreta.** Las ventanas intermedias no alcanzan: con SSID + power save y todavía `ax` en canal 11 daba 27% (p ≈ 0,26 contra el baseline, no significativo), y el salto a 12% coincide con "los dos AP sin `ax` + canal 1", pero 27% vs 12% por sí solo da p ≈ 0,14. Para separar cuál fue haría falta desandar de a una y medir ~100 ciclos por brazo. Anotado como deuda, no como conclusión.

**El veredicto de los campos `pv_*`, que era el objetivo de la ventana:**

| | n | `WiFi.status()` | `mqtt.state()` | despierto |
|---|---|---|---|---|
| ciclos que llegaron | 23 | `WL_CONNECTED` ×23 | conectado ×23 | 2292 ms (rango 2292-2294) |
| ciclos perdidos | 4 | **`WL_CONNECTED` ×4** | **timeout ×4** | **5322 ms** (rango 5295-5344) |

**El nodo nunca se entera.** En los cuatro ciclos perdidos cerró creyéndose asociado y con un RSSI normal (-62 a -64 dBm). O sea que **re-chequear `WiFi.status()` antes de publicar no sirve de nada** — siempre va a decir que sí. Eso descarta el arreglo barato que parecía posible.

**El modo de falla se angostó, y eso cambia cuál es el arreglo correcto.** Los cuatro perdidos son la misma clase: `mqtt.connect()` que agota el socket timeout (`-4`). **No hay un solo ciclo de la otra clase** —conectar bien y perder el publish en silencio—, que era la dominante con 41%. En esta configuración la pérdida ocurre entera al principio del ciclo.

**Y sale un costo energético que no estaba en ninguna cuenta**: un ciclo perdido queda despierto **5322 ms contra 2292 ms** de uno sano, porque paga entero el `setSocketTimeout(5)`. Al 41% de pérdida eso era ~50% más consumo de la ventana activa del presupuestado; al 12% es ~+16%.

### El arreglo que corresponde al modo de falla que quedó

`connectMQTT()` falla → hoy `main.cpp` se va directo a `goToDeepSleep()`. El pendiente que estaba anotado como "reintentar `mqtt.connect()` en el ciclo normal" **no alcanzaría**, y ahora se sabe por qué: el enlace está muerto, así que un segundo intento sobre el mismo socket volvería a agotar el timeout. Lo que hace falta es **forzar una re-asociación de WiFi** (`WiFi.disconnect()` + `WiFi.begin()`, porque `WiFi.status()` miente) y recién ahí reintentar MQTT.

Se paga sólo en el ~12% de ciclos que fallan, que además ya están quemando 5,3 s. Si funciona, la pérdida debería irse a ~0 y esos ciclos pasarían a costar ~7 s.

La **confirmación de entrega en banda** (eco del propio topic + republish) queda en reserva: es el arreglo para la otra clase de falla, la que hoy no aparece pero dominaba con la config vieja.

### Lo que sigue: 802.11ax en 2,4 GHz

**Hipótesis actual.** Las dos radios de 2,4 GHz se anuncian como **`802.11ax`** —incluida la SSID de IoT— y el ESP32-C3 es b/g/n. El mecanismo candidato no es una incompatibilidad genérica sino algo concreto: un AP WiFi 6 anuncia parámetros que un cliente legacy tiene que interpretar (**MU-EDCA**, sesiones de block-ack de **OFDMA**), y un cliente que los procesa mal **deja de transmitir sin perder la asociación**. Esa es exactamente la firma medida, y encaja con que apagar el power save no cambiara nada, porque no tiene relación con dormir la radio.

Orden propuesto, de a una perilla por vez y midiendo 35 min cada una:

1. Banda de 2,4 GHz: de `802.11b/g/n/ax mixed` a **`802.11b/g/n mixed`**.
2. Si no alcanza o no existe esa opción: **apagar OFDMA**.
3. Independiente del resultado, es sano igual: **separar los canales de los dos AX3000** (hoy los dos en el 11, a 2 m). Del escaneo de vecinos, el canal 1 está bastante libre.

**Pendiente de método**: `WIFI_POWER_SAVE` se deja en 0 **a propósito** mientras se prueba el router, para no mover dos variables. Cuando el router quede resuelto hay que volver a ponerlo en 1 y remedir — son ~22 mAh/día sobre un presupuesto activo de ~47, y ya está probado que no compra nada.

**Sigue sin descartar**: que la alimentación se caiga en los picos de transmisión. El `brokerprobe` guardaba sólo cuatro campos y `system_v` se perdía, así que no se pudo cruzar; ya está corregido para que guarde el payload entero.

> Se conserva más abajo lo que sigue siendo válido de las hipótesis anteriores, incluida la del keepalive/takeover — que **no** explica la pérdida, pero cuyo `1.6.0` se mantiene por ser correcto por sí mismo.

### Instrumento nuevo: medir la pérdida desde la LAN, en 30 minutos y sin tocar el nodo

Hasta ahora medir la pérdida costaba una captura de logs, una sesión de service mode y una transferencia paginada — o sea una noche y una operación cara. **Ya no.** `brokerprobe` (Go, en el scratchpad de la sesión) se suscribe al broker desde la máquina de desarrollo y lee los contadores `$SYS/broker/#` que publica el propio Mosquitto:

- `$SYS/broker/publish/messages/received` y `.../bytes/received` se incrementan en `handle__publish`, **antes de rutear**. O sea que dicen si el broker *ingresó* el mensaje, con independencia de a quién se lo entregue.
- Mosquitto publica cada valor de `$SYS` **sólo cuando cambia**, así que la secuencia de mensajes es la secuencia de transiciones con su timestamp.

Eso contesta algo que un tercer suscriptor **no puede** contestar, y por eso el pendiente anotado antes ("un `mosquitto_sub` en la Pi separa 'no llegó al broker' de 'el broker no lo entregó'") estaba mal planteado: si el broker descarta en el ingreso, *todos* los suscriptores pierden igual, y un consumidor más habría visto exactamente lo mismo que el backend y que InfluxDB.

**Medido el 2026-07-29, 32 ciclos de `1.5.0` (boot 200..231), 19 entregados y 13 perdidos = 41%:**

| | ingreso al broker alrededor del wake |
|---|---|
| 19 ciclos entregados | 505–662 B (mediana **660 B**) |
| 13 ciclos perdidos | 64–152 B (mediana **156 B**) |

Y `publish/messages/received` subió **+1 en cada uno de los 19 entregados y 0 en los 13 perdidos**, sin una sola excepción.

### La aritmética de bytes, que es de donde sale la conclusión

Los paquetes del nodo tienen tamaño conocido y fijo:

```
CONNECT      67 B  = 2 + (2+4 "MQTT") + 1 nivel + 1 flags + 2 keepalive
                       + (2+18 client id) + (2+19 user) + (2+12 pass)
SUBSCRIBE    21 B  = 2 + 2 packet id + (2+14 "station/01/cmd") + 1 qos
PUBLISH     503 B  = 3 + (2+20 "station/01/telemetry") + 478 de payload
DISCONNECT    2 B
             ─────
ciclo sano  593 B     (medido: 595-600 B en las muestras limpias ✓)
```

El ruido de fondo son los PINGREQ de los otros clientes (2 B c/u) y el healthcheck del contenedor, que conecta y sale cada 30 s (~75 B). Por eso algunas muestras dan ~660 en vez de ~596.

En los ciclos perdidos el ingreso es **~90 B = CONNECT + SUBSCRIBE**, y nada más. Un caso (boot 225) dio 64 B, o sea **sólo el CONNECT**: ahí el uplink murió aún antes, entre el CONNECT y el SUBSCRIBE, que están separados por milisegundos.

**Lo que eso obliga a concluir**, porque TCP entrega en orden y el broker no puede procesar lo posterior sin lo anterior:

1. El CONNECT llegó y el CONNACK volvió (coherente con el `LOG_MQTT_OK` de ~46 ms que el nodo registra en los ciclos perdidos). La conexión estaba viva y era **bidireccional**.
2. Después, todo lo que el nodo escribe en ese socket se pierde: el PUBLISH y también el DISCONNECT.
3. El punto de muerte **varía** entre ciclos — a veces inmediatamente después del CONNECT, casi siempre después del SUBSCRIBE y antes del publish.

O sea: **la ventana de muerte es el hueco de ~1,9 s que va del handshake (~330 ms) al publish (~2290 ms)**, y en ese hueco el nodo no manda nada. Es exactamente el tramo en que espera el retenido y lee sensores.

### Por qué la cadena del takeover no cierra

La hipótesis decía: un ciclo publica bien → su `DISCONNECT` se pierde → el broker mantiene la sesión 90 s → el ciclo siguiente hace takeover → **ese** publish se cae → alterna.

- **En los ciclos que llegan, el `DISCONNECT` sí llega**: los 593 B medidos lo incluyen. Entonces esos ciclos cierran limpio y no dejan sesión colgada, así que no hay takeover que provocar en el ciclo siguiente. (Salvedad honesta: son 2 B sobre 593, dentro del ruido — lo que lo prueba de verdad es el log del broker, ver los pendientes.)
- La sesión colgada aparece después de los ciclos **perdidos**, que son los que no mandan `DISCONNECT`. Pero los datos de alternancia dicen que tras una pérdida el ciclo siguiente **acierta el 72% de las veces** — o sea que el takeover, cuando ocurre, no es lo que rompe.
- El apoyo histórico (17% con keepalive 15 s vs 42% con 60 s) es débil: esta misma sección ya documenta que **el 17% estaba subestimado 2,5×**, así que probablemente siempre fue ~40% y el keepalive nunca movió la aguja.

### Cambios de firmware de esta sesión

**`1.6.0` — keepalive 30 s en el ciclo normal, 60 s sólo en service mode.** Se mantiene aunque la hipótesis se haya debilitado, porque es correcto por sí mismo: tras cada ciclo perdido queda una sesión viva 90 s y el wake siguiente arrastra un takeover por client-ID duplicado que no tiene por qué existir. Con 30 s el broker la expira a los 45 s, por debajo de los 57 s del peor caso del ciclo. En el ciclo normal el nodo vive 2,2 s, así que su propio PINGREQ nunca se dispara y bajarlo no cuesta nada. Service mode necesita lo contrario (sesiones de minutos, `ArduinoOTA.handle()` bloquea decenas de segundos sin mandar nada) y como el valor que gobierna al broker es el que viaja en el CONNECT, `serviceMode_run()` **reconecta** para renegociarlo — después de publicar el `service_mode_active` y de levantar OTA, para no arriesgar la verificación del flasheo, y con un solo intento porque el loop ya sabe reconectar.

**`1.7.0` — balizas de uplink (`UPLINK_BEACON` en `config.h`, se apagan poniéndolo en 0).** Dos publishes de ~42 B en `station/01/dbg`, con el `boot_count` adentro para poder cruzarlos contra la telemetría faltante: `pre_sensors` al terminar la espera del retenido (~1170 ms) y `pre_publish` inmediatamente antes del payload grande (~2280 ms). Parten el hueco de 1,9 s en tres tramos distinguibles:

| qué llega en un ciclo perdido | conclusión |
|---|---|
| ninguna baliza | murió durante la espera del retenido |
| sólo `pre_sensors` | murió durante la lectura de sensores |
| las dos | el enlace estaba vivo 10 ms antes → **el problema es el frame de 503 B, no el enlace** |
| llega hasta la telemetría | el tráfico extra lo arregló → el problema es el hueco sin tráfico |

**Lo medido (segunda captura, `1.3.1`, 68 ciclos, nivel 3):**

- **67 ciclos registraron `LOG_PUBLISH_OK` y sólo 39 llegaron. 28 perdidos = 42%.**
- Verificado cruzando **dos consumidores independientes**: el backend Go (MQTT directo) e InfluxDB (vía N8N). Coinciden exactamente en qué llegó y qué no. Dos caminos separados que pierden los mismos mensajes ⇒ nunca llegaron al broker.
- **`LOG_PUBLISH_OK` no prueba entrega.** `PubSubClient::publish()` devuelve `true` cuando la escritura al socket tuvo éxito; en QoS 0 no hay ack posible. El nodo cierra el socket en el mismo milisegundo (`mqtt.disconnect()`) y apaga la radio 200 ms después, así que si el segmento TCP necesita retransmisión —RTO del orden de 1-3 s— muere sin que nadie se entere.
- **No correlaciona con la señal.** Ciclos que llegaron vs. perdidos: RSSI idéntico, tiempo de `mqtt.connect()` idéntico, tamaño de payload idéntico, tiempo despierto idéntico.

**Confirmado y reforzado por una tercera captura (`1.5.0`, 119 ciclos, 2026-07-29):**

- **La pérdida se mantiene en 38%** — dentro del ruido respecto del 42%, como se esperaba: el `1.4.0` y el `1.5.0` se hicieron cuidando de no tocar el camino de red.
- **La hipótesis de radiofrecuencia queda muy debilitada.** Esa noche el RSSI barrió **10 dB** (-71 a -61) contra los 4 dB de la captura anterior, y la correlación sigue siendo exactamente **cero**: mediana -67 dBm tanto en los llegados como en los perdidos. La salvedad de la banda angosta queda contestada.
- **La pérdida NO es independiente — alterna.** Esto **corrige** la conclusión de la captura anterior ("pérdida independiente y sin memoria"), que salió de comparar rachas contra una geométrica sobre sólo 67 muestras. Con 112 pares consecutivos:

  ```
  P(perdido | el anterior se perdió) = 0.279
  P(perdido | el anterior llegó)     = 0.470
          si fuera independiente:      0.384
          chi² = 3.96 (1 gl) → p < 0.05
  ```

  Un ciclo tiene casi el doble de probabilidad de perderse si el anterior llegó bien. Se ve a ojo en la secuencia (`X.X.X.X.XXX`, con tramos limpios de hasta 12 seguidos entre medio). Hay además no-estacionariedad: ventanas móviles de 10 ciclos van de 0 a 7 pérdidas.

La alternancia sigue siendo un dato válido, pero **ya no apoya la cadena del takeover** — ver arriba por qué no cierra. Lo que hoy tiene que explicar cualquier mecanismo candidato es más específico: por qué el uplink muere en un punto variable del hueco de 1,9 s, y por qué eso pasa más seguido justo después de un ciclo exitoso.

### Lo que falta para cerrarlo

**1. El log del broker — es lo único que separa las dos sub-hipótesis que quedan.** Los bytes del PUBLISH pueden no haber llegado nunca (pérdida en el aire, y el nodo muere antes de que lwIP retransmita: el RTO es de 1-3 s y la radio se apaga 300 ms después del publish), **o** pueden haber llegado a la Pi con el socket ya cerrado por el broker, en cuyo caso el kernel los descarta con un RST y el contador `$SYS` tampoco se mueve. Los dos casos son indistinguibles desde afuera, pero el log del broker los separa:

```
docker exec mosquitto sh -c 'ls -la /mosquitto/log/; head -3 /mosquitto/log/mosquitto.log'
docker exec mosquitto grep -icE "already connected|closing old" /mosquitto/log/mosquitto.log
docker exec mosquitto grep -ic "exceeded timeout" /mosquitto/log/mosquitto.log
docker exec mosquitto grep -ic "Socket error on client weather-station-01" /mosquitto/log/mosquitto.log
docker exec mosquitto sh -c 'grep weather-station-01 /mosquitto/log/mosquitto.log | tail -30'
```

- Si el broker **cerró** el socket, hay una línea de cierre en el instante de la pérdida.
- Si los bytes **nunca llegaron**, el broker no ve el `DISCONNECT` y da de baja la sesión ~90 s después por keepalive → aparecen `exceeded timeout` en ~40% de los ciclos, y `already connected` en el ciclo siguiente.
- `log_type` ya tiene `error`, `warning` y `notice`, que alcanzan para las tres líneas. El primer comando da el tramo temporal que cubren los conteos (los timestamps de Mosquitto son epoch). Descomentar `log_type information` en `weather-station-station-iot/infra/mosquitto/config/mosquitto.conf` y reiniciar el contenedor agrega una línea por conexión con el **puerto de origen y el keepalive negociado**.

> El intento anterior no sirvió y conviene no repetirlo: `docker logs mosquitto` está vacío **por diseño**, porque `mosquitto.conf` tiene `log_dest file`. Hay que entrar con `docker exec`.

**2. Flashear `1.7.0` y leer las balizas** — parte el hueco de 1,9 s en tres tramos (tabla arriba). Con `brokerprobe` corriendo, el resultado se lee en 30 minutos.

**3. Modem sleep, que es el sospechoso natural del hueco.** El `WiFi.setSleep()` del ESP32 está en el default (`WIFI_PS_MIN_MODEM`), y hay evidencia directa: los pings al nodo vuelven en **53-63 ms** dentro de una LAN, que es el AP guardando el paquete hasta el DTIM. El hueco de 1,9 s sin tráfico es precisamente donde la radio entra en modem sleep. Un `WiFi.setSleep(false)` en el ciclo normal lo prueba en una línea, pero **no es gratis**: son ~+22 mAh/día sobre un presupuesto activo de ~47, así que sirve como experimento y habría que pensarlo dos veces como fix permanente.

### El fix que funciona sin saber la causa

**Confirmación de entrega en banda, aprovechando que TCP entrega en orden.** Hoy el nodo publica a ciegas: QoS 0 no da ack y `PubSubClient` no puede publicar en QoS 1. Pero si el nodo **se suscribe al propio topic de telemetría**, el broker le devuelve su propio payload, y recibir ese eco es prueba de que el PUBLISH entró. Con eso el nodo puede reconectar y republicar en el mismo ciclo, y de paso registrar `confirmado`/`sin confirmar` en el log — convirtiendo el 41% ciego en un dato observable.

Costo: ~40 ms de espera en el caso bueno (RTT de LAN) y ~480 B de RX por ciclo, contra recuperar el 41% de los datos. Vale la pena decidirlo con Mau antes de implementarlo, porque cambia el contrato del ciclo normal.

**Nota de método**: el `1.4.0` y el `1.5.0` se hicieron cuidando de **no perturbar el camino de red**, para que el baseline siguiera siendo comparable. El `1.6.0` y el `1.7.0` **sí lo tocan a propósito**, que es el punto — y el baseline contra el que se comparan ya no es una captura de logs de una noche sino los 32 ciclos medidos con `brokerprobe`, que se reproducen en 35 minutos cuando se quiera.

### Qué sí quedó establecido (primera captura, `1.3.0`)

177 eventos, 30 ciclos, nivel verboso, 0 pisados. **Análisis completo en [`weather-station-station-iot/aprendizajes_y_roadmap.md`](./weather-station-station-iot/aprendizajes_y_roadmap.md) → "Primera captura de logs en campo".** Sigue siendo válido, pero explica el 1,5% de fallos de conexión, no el 42% de pérdida:

- **No es WiFi.** Asoció en el primer intento las 30 veces, con señal buena y mala. Cero `WIFI_FAIL`, cero `WIFI_GIVEUP`.
- **Es TCP/MQTT, y correlaciona con el RSSI.** A **-73 dBm fallaron 3 de 5 ciclos (60%)**; a -63/-66 dBm, **0 de 21**. El handshake MQTT pasa de ~40 ms a 2400–3200 ms y a veces cruza el socket timeout de 5 s. `state -4` = `MQTT_CONNECTION_TIMEOUT`.
- **El enlace oscila ~9 dB solo por movimiento de personas o puertas**, sin ningún cambio de configuración. El router ya está al máximo de potencia, y eso fue un parche necesario: en "medium" el nodo no conectaba. La condición marginal es el régimen normal.
- **El tiempo despierto es 3,3 s, no ~10 s** — la cifra que circulaba por los documentos estaba mal por 3×. La red está lista a los 314 ms y el nodo se queda 3 s más con el WiFi asociado esperando el retenido y el warmup del DHT22. Eso reordena dos pendientes conocidos: **los 800 ms del retenido son el 24% del despierto, no el 8%**, y el **warmup del DHT22 es el 61%**.

**Corregido ya**: `LOG_PUBLISH_FAIL` decía "¿buffer corto?" con 505 B contra 741 disponibles — era una conexión caída. Ahora el firmware distingue las dos causas.

**Diferido a la sesión dedicada de MQTT**: reintento de `mqtt.connect()` en el ciclo normal. Hoy hay un único intento; si da timeout, `main.cpp` va directo a `goToDeepSleep()`. Con WiFi ya arriba —la parte cara, y que nunca falla— un segundo intento cuesta a lo sumo otro socket timeout. ~~Y **revisar el presupuesto de reintentos de WiFi**~~ — **resuelto el 2026-07-31 en `1.13.1`.** Decía que el peor caso de `WIFI_MAX_RETRIES` 3 × `WIFI_TIMEOUT_MS` 15 s = 45 s nunca había ocurrido, y pedía capturar una ventana con peor señal antes de recortar. Esa captura llegó (nivel 1, ~830 ciclos) y **el peor caso ocurrió dos veces** — boots 668 y 1074, con `WIFI_GIVEUP` a los 45,9 s despierto. `WIFI_TIMEOUT_MS` bajó a 5 s; los detalles y por qué no menos están en `src/config.h`.

**Ya hecho**: mover el rail-on del DHT22 al inicio de `setup()` — entró en el `1.5.0`, ver la sección de power management.

## Power management — dos fixes en campo (2026-07-29)

Retomado tras estar en pausa desde el 2026-07-26. La medición de campo reordenó las prioridades respecto de lo que se suponía.

**El dato que faltaba: `system_mA` = 51,2 mA de mediana** en la ventana despierta (59 muestras de InfluxDB). La cifra que se venía estimando era ~100 mA — **estaba 2× alta**. Presupuesto real:

| Consumidor | mAh/día | Origen |
|---|---|---|
| Ventana despierta (51,2 mA × 3,3 s × 1440) | ~68 | medido |
| INA219 en conversión continua 24/7 | 32–45 | datasheet, sin medir |

Con eso, los dos INA219 resultaron estar en el mismo orden de magnitud que **toda** la ventana activa, cosa que no estaba en ninguna lista de pendientes.

**`1.4.0` — los INA219 duermen en power-down entre ciclos.** Cuelgan del bus 3V3, que el regulador del ESP32 sigue alimentando durante el deep sleep, así que venían convirtiendo los ~57 s por ciclo en que nadie los lee: ~0,7-1 mA c/u contra ~6 µA en power-down. Ahorro estimado **32–45 mAh/día**. Detalles que no conviene re-derivar:

- `Adafruit_INA219::powerSave()` usa `i2c_dev` **sin chequear null**, y el camino de fallo de red entra a deep sleep sin pasar por `sensors_init()`. De ahí el guard por `_solar_ok`/`_system_ok` — sin él, el nodo crashearía justo en los ciclos que fallan la conexión.
- No hace falta despertarlos: `begin()` → `init()` → `setCalibration_32V_2A()` reescribe el registro de config completo, incluido `MODE_SANDBVOLT_CONTINUOUS`.
- `serviceMode_exit()` llama a `esp_deep_sleep()` directo, sin pasar por `goToDeepSleep()`, así que apaga los monitores por su cuenta. Las cinco salidas de service mode pasan todas por ahí.
- **El power-down no afecta la carga solar**: apaga el ADC del chip, pero el shunt de 0,1 Ω sigue físicamente en serie en el camino del panel.
- La llamada quedó **al final del teardown, con la radio ya apagada**, y no entre el publish y el `disconnect()`. Con el bus I2C trabado serían hasta 4 × 50 ms de timeout de `TwoWire` inyectados justo en el tramo bajo investigación por el 42% de pérdida — habría arruinado la comparabilidad del baseline.

**`1.5.0` — el warmup del DHT22 corre en paralelo con la red.** El rail-on salió de `sensors_init()` (que corre después de WiFi, MQTT y la espera del retenido) y pasó al arranque del ciclo normal. Los ~2 s de estabilización del DHT22 dejaron de pagarse en serie al final del ciclo.

**Medido en campo (2026-07-29, 116 ciclos sanos sobre `1.5.0`):**

| Tramo | `1.3.1` | `1.5.0` |
|---|---|---|
| boot → WiFi ok | 277 ms | 275 ms |
| red lista (absoluto) | 322 ms | 324 ms |
| `mqtt.connect()` | 42 ms | 46 ms |
| **red lista → publish** | **3047 ms** | **1968 ms** |
| **despierto (`LOG_SLEEP`, cuantizado a 100 ms)** | **3300 ms** | **2200 ms** |
| publish absoluto | 3365 ms | 2292 ms |

**−1073 ms, −33%, ≈ −22 mAh/día** con los 51,7 mA medidos. Los demás tramos quedaron dentro de milisegundos del baseline, que era el objetivo de método: el camino de red no se movió, así que la medición del 42%/38% de pérdida sigue siendo comparable.

**Balance de los dos fixes juntos**: el consumo conocido pasa de ~100–113 mAh/día a **~47 mAh/día** de ventana activa (más el deep sleep, que sigue sin medir). Aproximadamente la mitad.

- `sensors_railsOn()` es **idempotente** y `sensors_init()` la vuelve a llamar, así que el init sigue siendo correcto por si algún camino futuro llega ahí sin pasar por `setup()`.
- Va **después** del early-return de service mode a propósito: ese camino no toca los rails, y una sesión puede durar 60 min — encenderlos ahí dejaría al sensor de lluvia con tensión continua sobre los electrodos toda la sesión.
- **El tiempo total de rails energizados no cambia**: el ciclo se acorta en la misma medida en que el encendido se adelanta (~2540 ms antes, ~2545 ms después). La exposición del sensor de lluvia queda igual.
- El DHT22 sigue recibiendo `DHT_WARMUP_MS` completos desde la energización; lo único que cambia es cuánto de eso se superpone con trabajo útil.

**Efecto de composición que invalida un pendiente anotado.** Desde el `1.5.0` el despierto es `max(camino de red ≈ 1270 ms, DHT_WARMUP_MS = 2000 ms) + lecturas ≈ 240 ms`, o sea que **el warmup pasa a ser el término que manda**. Consecuencia: **acortar `MQTT_RETAINED_WAIT_MS` ya no ahorra nada** — lo que se recorte ahí lo absorbe el warmup y el total queda igual. El pendiente que figuraba como "los 800 ms del retenido son el 24% del despierto" dejó de aplicar. La palanca que queda viva es `DHT_WARMUP_MS`, hoy en 2× el mínimo del datasheet del AM2302, pero bajarlo requiere validación contra lecturas reales — un warmup corto ya fue sospechoso de lecturas erráticas en julio. Documentado en `src/config.h`.

**Verificado en hardware**: los módulos INA219 **no tienen LED de alimentación** (confirmado por Mau, 2026-07-29). Era la duda que quedaba, porque un LED a 1-3 mA por módulo habría superado a todo lo demás junto y `powerSave()` no lo apaga.

**Sigue pendiente de power management**: `src/battery.h` continúa vacío y el sistema de tiers sin implementar. Ojo con la premisa: los tiers **no ahorran en deep sleep** — GPIO7/GPIO8 no son RTC GPIOs en el ESP32-C3, así que al dormir quedan sin drive y el pull-down de 9,9 kΩ corta ambos rails solo. El ahorro real de los tiers está en T3/T4, que cambian el *intervalo* de sleep, no en los rails.

## Sistema de logs del nodo — completo en los tres repos y validado en campo (2026-07-28)

Diseño completo en [`weather-station-station-iot/logging_system_design.md`](./weather-station-station-iot/logging_system_design.md), que es el contrato para los tres repos. **Firmware, backend y frontend implementados; el flujo entero se probó end-to-end contra el nodo real** — armar captura, dejarla correr, entrar a service mode, transferir 177 eventos en 4 páginas y borrar con confirmación. **Desplegado y en producción** (ver arriba).

**El problema**: el nodo en campo no tiene observabilidad. `LOG_V`/`LOG_E` son `Serial.printf` y con `LOG_LEVEL=0` compilan a no-op, así que la única forma de ver algo es abrir la caja estanca y enchufar USB. El disparador concreto fue la pérdida de ciclos sin telemetría —que se creía del ~17% y resultó ser del 42%, ver arriba—, donde no se podía saber si fallaba WiFi o MQTT. La herramienta cumplió: descartó WiFi, cuantificó el fallo de MQTT y, cruzada contra InfluxDB, destapó que `LOG_PUBLISH_OK` no prueba entrega.

**El modelo**: como el logging de un router comercial —acumula hasta un límite, pisa lo viejo, se consulta— pero **activable a demanda**, porque el nodo cuida cada mA. El operador sabe cuándo lo necesita, igual que sabe cuándo conviene flashear según el SoC.

Decisiones que vale la pena no re-derivar:

- **Capturar es gratis.** Una entry son 8 bytes en RTC memory y escribirla es un `memcpy`. El único costo real es el dump, que es operador-iniciado. Esto invalidó la guarda de batería que se había propuesto en la conversación: partía de suponer que capturar costaba energía.
- **La captura se mide en horas, no en días.** El ESP32-C3 tiene 8176 B de RTC memory en total y el deep sleep borra todo lo demás. Con 768 entries: ~18 h en nivel 1, ~7,5 h en nivel 2, ~2,5 h en nivel 3. Alcanza de sobra para el caso de uso — a 17% de fallos son ~10 ciclos fallidos por hora. **Medido sobre el ELF**: las secciones RTC terminan en `0x50001850`, o sea 6224 B usados y 1952 B libres.
- **El nodo es la autoridad del diccionario** código → texto, y manda también las plantillas con `%a`/`%b`, así que define cómo interpretar los argumentos. Un X-macro genera enum, niveles y textos desde una sola definición. El backend cachea por versión de firmware, que ya viaja en todos los payloads. El export a disco tiene que llevar el diccionario adentro, si no un archivo viejo queda ilegible.
- **No hay timestamps en el nodo** — no tiene reloj y `millis()` se reinicia en cada ciclo. Cada entry lleva `boot_count` + `ms` y el backend reconstruye la hora de pared anclándose en los ciclos que sí publicaron e interpolando los huecos. Precisión honesta: el timer de deep sleep tiene ±5%, así que interpolar 7 ciclos perdidos acumula ~±21 s.
- **El dump es pull y paginado**, sobre topics propios sin retain (`log/req`, `log/data`), atendido en service mode. Pull porque reintentar una página es el mismo mensaje de siempre, y porque el ack cae solo: el backend tiene todas las páginas → recién ahí manda el clear. **Borrado en dos fases** para que una transferencia incompleta no cueste horas de captura; `keep:true` trae un snapshot sin desactivar.
- **`esp_reset_reason()` en el evento de boot** distingue brownout de panic de wake normal. Es gratis y hoy no hay forma de saberlo en campo.

### Revisión previa al flasheo (2026-07-28) — un hallazgo importante

**La captura no sobrevivía a un reinicio del nodo, y eso era silencioso.** Todo el estado del logging usaba `RTC_DATA_ATTR`, que según `esp_attr.h` conserva el valor *"during a deep sleep / wake cycle"* — no después de un restart. Un panic, un watchdog, una brownout o un comando `reboot` borraban la captura entera **y ponían el nivel en 0**, así que la captura se desarmaba sola y la UI mostraba "Captura detenida" sin explicación. Con una ironía: el `esp_reset_reason()` del evento de boot existe para distinguir brownout de panic, pero esa entry nunca se escribía porque cuando `setup()` la intentaba el nivel ya era 0.

Ahora el estado vive en **`.rtc_noinit`**, validado por `logging_begin()` contra una palabra mágica, la geometría del ring y los invariantes de `head`/`count`/capacidad — `NOINIT` arranca con basura en un power-on, y un `head` con basura escribiría fuera del array, que en RTC memory pisa las variables de al lado. Efecto secundario bienvenido: `.rtc_noinit` es `NOBITS`, así que los 6 KB del ring dejaron de ocupar lugar en la imagen de flash.

Eso creó una frontera nueva que el backend tuvo que aprender: el ring sobrevive pero `rtc_bootCount` no, así que una captura puede traer ciclos de **dos series distintas del contador**. El evento de boot ya lleva el motivo del reset, así que la frontera es detectable (cualquier valor ≠ 8 = `ESP_RST_DEEPSLEEP`); se ancla sólo desde ahí en adelante y lo anterior se entrega sin hora, con una nota. Sin esto darían horas inventadas, que es peor que no tener hora.

Menores corregidos: `LOG_CMD_RX` ahora documenta sus códigos en la plantilla como ya hacía `LOG_SERVICE_EXIT`, y se agregó `LOG_CAPTURE_START` como primera entry de toda captura — sin ella no había forma de saber a qué nivel se capturó mirando el archivo. Aceptado y documentado: **`ms` satura a los 65 s**, lo que afecta a una sola entry por sesión de service mode (la de salida); dar más rango costaría la resolución de milisegundos dentro del ciclo, que es lo que hace útil el diagnóstico de conexión.

**Backend implementado (2026-07-28)** — `go build`, `go vet` y `go test` limpios:

- `internal/mqttbridge/logs.go` — driver de descarga pull, single-flight, borrado en dos fases. Las respuestas tardías a un pedido ya reintentado se descartan en vez de mezclarse con la página en curso.
- `internal/logdict/` — cache persistente del diccionario por versión de firmware, escritura por temporal + rename. **Necesita el volumen del compose** (ver el pendiente de deploy arriba).
- `internal/logdecode/` — des-truncado del `boot_count` de 16 bits por diferencia con signo, y reconstrucción de hora de pared. **La interpolación usa el tiempo despierto real**, que está en el propio log, en vez de un período fijo: un ciclo que agota los reintentos de WiFi queda despierto 45 s contra ~9 s de uno sano, y asumir un período fijo erraría por mucho justo en las rachas de fallos que se investigan. Cada entry declara si su hora es anclada o interpolada. Con tests.
- Anclas temporales en el bridge, descartadas enteras si `boot_count` retrocede — un reflash reinicia el contador y mezclar dos vidas del mismo número daría horas sin sentido.
- Endpoints `POST /api/v1/logs/fetch`, `GET /api/v1/logs/capture` y `capture.ndjson`. La activación no tiene endpoint propio: va por `/service/command` con `cmd=log_on`, porque es un comando más sobre el topic retenido.

**Frontend implementado (2026-07-28)** — `npm run lint` y `npm run build` limpios. `components/service/LogPanel.jsx`, a todo el ancho de la grilla (clase `svc-span-2`, nueva).

**Plegable y cerrado por defecto**, porque debuggear el nodo es ocasional. Pero el chip de estado de la captura queda visible en el encabezado plegado: el firmware gasta bytes del payload publicando `log_active` justo para que una captura olvidada no pase desapercibida, y esconderla detrás de un click anularía eso.

Contenido: selector de nivel que **muestra la ventana estimada de cada uno** (~19.5 h / ~8 h / ~2.7 h) porque el tradeoff detalle-vs-horas es la decisión real al iniciar una captura, ocupación de la memoria del nodo, transferencia con checkbox de "mantener captura activa", filtros por código y por texto, exports JSON/NDJSON, aviso destacado cuando se perdieron los eventos más viejos, y marca `≈` en las horas interpoladas.

**Confirmación antes de las dos acciones destructivas.** Detener la captura vacía la memoria del nodo, así que un click por error se lleva eventos que quizás no se transfirieron. Se aplica también a *Comenzar captura* cuando ya hay una corriendo, porque `logging_configure()` limpia el ring en los dos casos — guardar sólo uno dejaría el otro camino abierto y, peor, haría creer que ese otro es inofensivo. El diálogo dice cuántos eventos están en juego y aclara que el número puede estar hasta un ciclo atrasado, así que es un piso. `ConfirmDialog` usa el `<dialog>` nativo y no `window.confirm()`: `confirm()` bloquea el event loop y congelaría el stream SSE que alimenta el resto de la vista mientras esté arriba.

**Vocabulario deliberado** (revisado con Mau, 2026-07-28): "memoria de captura" en vez de "ring", "Faltan los eventos más viejos" en vez de "captura truncada" —se descartó "incompleta" porque se lee como "la transferencia falló", que es otro problema con otra solución—, "Comenzar/Detener captura" y "Transferir logs desde el nodo". Las notas que devuelve el backend en el comando `log_on` se alinearon con estos términos, porque se muestran tal cual en un toast del dashboard.

Incluye un guard para cuando el backend todavía no expone el campo `logs` — frontend y backend son dos imágenes distintas y hay una ventana de deploy donde una está actualizada y la otra no.

**Dos cosas que aplican a toda la vista de service mode, no sólo a este panel**: el ícono de `.svc-alert` estaba desalineado (con `align-items: flex-start` el SVG se pega al tope de la caja mientras el texto arranca más abajo por su `line-height`; 3px de margen lo centran contra el primer renglón), y ahora los tooltips funcionan sobre `<button>` con la clase `svc-tip` + `data-tip` directo, sin necesitar el wrapper del componente `Tip`.

Verificado primero en el browser contra un backend mockeado, y después **end-to-end contra el nodo real**: armar captura, dejarla correr, entrar a service mode, transferir 177 eventos en 4 páginas y borrar con confirmación.

**Desplegado en producción** el 2026-07-28 junto con el firmware `1.3.1` — ver la sección de arriba.

## Vista de service mode en la UI (2026-07-26)

El flujo de OTA ya no requiere SSH a la Pi. Antes era: `mosquitto_pub` del comando `maintenance` por SSH → una ventana de `cmd` haciendo ping para adivinar cuándo despertaba el nodo → `pio run -t upload` → otro `mosquitto_pub` con payload vacío para desarmar. Ahora hay una vista dedicada en el dashboard.

**Hallazgo que simplificó el diseño**: el ping era innecesario desde siempre. El firmware ya publica en `station/01/status` un `service_mode_active` al entrar (con ArduinoOTA ya levantado) y un `service_mode_alive` cada 30 s con `remaining_sec`. Y como `_publishStatus` incluye `firmware`, el status que el nodo publica al re-entrar tras el reinicio del OTA trae la **versión nueva** — o sea la UI verifica el flash sola, sin esperar al próximo ciclo de telemetría.

**Arquitectura**: el backend Go es el único cliente MQTT (`internal/mqttbridge/`), mantiene el estado en memoria y lo empuja al browser por SSE. Se descartó conectar el browser directo a Mosquitto por WebSockets porque obligaría a poner las credenciales MQTT en el bundle del cliente. Endpoints nuevos bajo `/api/v1/service/`: `state`, `stream` (SSE), `command`, `battery-trend`.

**Qué tiene la vista**: wizard de OTA cuyo paso se *deriva* del estado real del nodo (no un stepper manual, así no puede desincronizarse), banner global de comando retenido — el chequeo "¿me olvidé el nodo armado?" —, visor de payloads en vivo con filtro por topic y export NDJSON, chips por sensor, medidor de bytes del payload contra el buffer, badge de alerta si corre un build `-dev`, detector de huecos en `boot_count`, consola de comandos y panel de batería.

**Batería**: el semáforo de riesgo de flasheo (🟢 ≥4.00 V · 🟡 3.85–4.00 V · 🔴 <3.85 V) es más estricto que los tiers de `componentes_y_conexiones.md` a propósito — service mode mantiene el nodo despierto sin deep sleep que permita recuperar tensión, y el boost tira más corriente de entrada a medida que baja Vin. El modo de falla que se evita es el brownout a mitad de escritura, no quedarse sin capacidad (15 min a ~100 mA son ~25 mAh de 1500). Incluye sparkline de 24 h/72 h/7 d, porque "varios días nublados" es un problema de tendencia invisible en el valor instantáneo.

**Cambios de firmware — versión `1.2.0` / `1.2.0-dev`.** Bump menor: agrega una feature compatible hacia atrás más un bug fix. El string mide lo mismo que `1.1.0`, así que no mueve el tamaño del payload.

> **Flasheado y corriendo (2026-07-27).** El OTA salió sin problemas y el nodo quedó en `1.2.0` — reportado por Mau, que hizo el flasheo por fuera de una sesión de trabajo. Fue además el estreno en serio de la vista de service mode. Todo lo de abajo está **en campo**, ya no pendiente.

Contenido del `1.2.0`:
- `sensors_initSystemMonitor()` / `sensors_readSystemVoltage()` en `sensors.{h,cpp}` — inicializan y leen solo el INA219 de sistema (0x40), sin encender Rail A ni Rail B. Verificado en la tabla de pines que los INA219 cuelgan del bus I2C siempre alimentado.
- `service_mode.cpp` publica `system_v` en cada heartbeat. Sin esto la UI quedaba ciega a la batería justo durante la sesión, que es cuando el nodo está drenando — `sensors_init()` no corre en service mode.
- **Bug corregido en `main.cpp`: el comando `reboot` dejaba el nodo en loop de reinicio.** Reiniciaba sin limpiar el topic retenido, así que al despertar leía el mismo `{"cmd":"reboot"}` y volvía a reiniciar, indefinidamente, hasta agotar la batería. `PING` sí limpiaba y `MAINTENANCE` limpia al salir de service mode; `REBOOT` no tenía salida. Ahora limpia antes de `ESP.restart()`. El backend además limpia el retenido apenas ve el `{"state":"rebooting"}`, como segunda línea de defensa. Nunca se disparó en campo porque el comando `reboot` no se usó nunca por fuera de pruebas.

### Bug grave encontrado probando: el timeout de service mode no acotaba nada

**Detectado 2026-07-26** en una prueba de Mau con `timeout_min: 1`, todavía sobre el firmware `1.1.0`. El log de status mostró tres `service_mode_active` sin ningún `service_mode_ended` entre medio: el nodo no completaba las sesiones, las reiniciaba.

La cadena, en `service_mode.cpp`:

1. Se cae MQTT en medio de la sesión (WiFi flojo — ver la sección de abajo).
2. El loop hacía `break` sin reintentar, pese a que el log decía "reintentando".
3. Caía en `serviceMode_exit(..., "mqtt_disconnected")`, que limpia el flag de RTC pero tiene el clear del retenido y el publish del `ended` detrás de un `if (mqtt.connected())` — con el broker caído no hace ninguna de las dos, **en silencio**.
4. Deep sleep 60 s → despierta → el flag de RTC está en false → flujo normal → lee el `maintenance` que **seguía retenido** → sesión nueva con el timeout entero.

O sea `timeout_min` no acotaba la sesión sino el tiempo entre caídas. Con un enlace que se cae cada 15-45 s el nodo puede quedar en ciclo indefinidamente, despierto a 50-140 mA. En la prueba pasó 3 veces en 4 minutos; con el default de 15 min cada sesión que sobreviva son 15 minutos despierto. Y era invisible: el `remaining_sec` es por sesión, así que la UI mostraba "en service mode" sin que nada se viera raro.

Arreglado en tres capas:

- **Firmware — reconectar en vez de abandonar** (`SERVICE_MODE_MQTT_RETRIES` 5 × 2 s). Al reconectar hay que re-suscribir a `TOPIC_CMD` y reinstalar el callback, si no `cmdCleared` deja de funcionar y el botón de desactivar queda mudo. El callback se sacó a nivel de archivo para poder reinstalarlo.
- **Firmware — timeout absoluto entre reinicios**. `rtc_serviceStartEpoch` estaba declarado pero nunca se usaba (`_remainingSeconds()` era código muerto, se eliminó); se reemplazó por `rtc_serviceElapsedSec`, que acumula lo consumido. Una re-entrada retoma el saldo en vez de estrenar presupuesto, y el acumulador se pone en cero solo cuando se logró limpiar el retenido, o sea cuando no puede haber re-entrada.
- **Backend — deadline absoluto de pared** (`runSessionWatchdog`). Limpia el retenido a los `timeout_min` + 2 de gracia contados desde el `issued_at`, sin importar cuántas veces reinicie el nodo. La gracia cubre que el nodo puede tardar hasta un ciclo de sleep en levantar el comando. Se deriva del payload retenido y no de memoria del proceso, así que **sobrevive a un reinicio del backend** — y funciona contra el firmware que hay hoy en campo, sin flashear.
- **UI** — cuenta los `service_mode_active` por sesión y avisa si son más de uno, más el horario del corte del backend.

Verificado con una instancia de backend apuntada a `station/99` para no tocar el nodo: un comando con `issued_at` viejo se limpió a los 10 s con el motivo logueado, y como control negativo una sesión vigente sobrevivió 50 s sin que el watchdog la cortara. El nodo real siguió publicando normal durante toda la prueba.

**Bugs de backend corregidos de paso**: `BatteryType` estaba hardcodeado en `"18650 Li-ion"` cuando la batería real es una LiPo 1500 mAh, y el SoC era lineal 3.2–4.2 V. La curva Li-ion es muy plana entre 3.7 y 4.0 V, así que el cálculo lineal sobreestimaba justo en la zona de decisión (a 3.70 V daba 50% contra un ~33% real). Ahora hay una curva por tramos en `internal/battery/`, compartida entre el dashboard y la vista de service mode.

### Dos pasadas de revisión antes de mandar el OTA

Repaso completo del firmware antes de flashear, en dos tandas (`968bb55` y `d84edf9`). Todo esto entró en el `1.2.0` que hoy corre en campo:

- **Keepalive de MQTT 15 s → 60 s.** El default de `PubSubClient` es 15 s: un solo PINGREQ/PINGRESP perdido tumba la conexión, y en el enlace marginal de campo eso pasa seguido. Es el gatillo más probable de las caídas que cortaban y reiniciaban el service mode. Se lo dio por gratis en el ciclo normal, donde el nodo está despierto 3,3 s y el keepalive nunca llega a dispararse.

  > ⚠️ **Revisar en la sesión de MQTT (2026-07-29): "gratis" puede ser falso.** El keepalive no sólo gobierna el PING del cliente — también define cuánto tarda el broker en dar por muerta una sesión (1,5 ×). A 60 s son 90 s, más que el ciclo de ~63 s del nodo, así que cada reconexión encuentra la sesión anterior viva y fuerza un takeover por client-ID duplicado. Es la hipótesis principal del 42% de pérdida. Ver la sección del principio.
- **Socket timeout 15 s → 5 s.** También se pagaba entero cada vez que la conexión fallaba: en el ~17% de ciclos que no publican eran 15 s extra despierto a 50-140 mA por nada. De paso acota `_reconnectMqtt`: peor caso de 5×(15+2)=85 s a 5×(5+2)=35 s.
- **`timeout_min` negativo rompía el presupuesto por overflow.** `parseCommand` aplicaba techo pero no piso, y el operador `|` de ArduinoJson solo usa el default si la clave falta o es de otro tipo — no si es ≤ 0. Con `{"timeout_min":-5}`, el `(uint32_t)timeoutMin * 60` de `serviceMode_run()` daba una sesión de ~136 años, exactamente lo contrario de lo que el timeout tiene que garantizar. Alcanzable desde la consola de JSON crudo de la UI. Ahora se clampea a `[1, SERVICE_MODE_MAX_TIMEOUT_MIN]`.
- **El acumulador de tiempo sobrevivía al flasheo.** El reinicio del OTA pasa dentro de `ArduinoOTA.handle()` y nunca pasa por `serviceMode_exit()`, así que `rtc_serviceElapsedSec` conservaba lo consumido antes del flash: si la sesión venía de arrastre, la post-flash nacía sin presupuesto y el nodo se dormía antes de publicar el `service_mode_active` con la versión nueva — que es de donde la UI saca la verificación del OTA. Ahora `onEnd` lo pone en cero.
- **`CONFIG`, `CALIBRATE` y el caso `default` no limpiaban el retenido** — la misma clase de bug que tenía `REBOOT`. Son stubs, pero alcanzables desde la consola de JSON crudo. Se extrajo `clearRetainedCommand()` y los tres caminos lo usan.
- **Se eliminó `esp_ota_mark_app_valid_cancel_rollback()` de `ArduinoOTA.onEnd()`** — no hacía lo que decía el comentario. Ver la sección de rollback más abajo.

### Flaggeado en la revisión de firmware, para otra sesión (no bloquea el flasheo)

- **`waitForRetainedCommand()` paga 800 ms fijos en casi todos los ciclos.** El loop espera hasta `MQTT_RETAINED_WAIT_MS` a que llegue un retenido, y sale antes solo si efectivamente hay uno — o sea que la mayoría de los ciclos, que no tienen comando, esperan los 800 ms completos despiertos a 50-140 mA. Sobre un tiempo despierto de ~10 s es ~8%, del orden de 30 mAh/día sobre un pack de 1500. **Corregido 2026-07-28: el despierto real son 3,3 s, así que eran el 24%.** **Y desde el `1.5.0` (2026-07-29) esto dejó de ser una palanca**: con el rail-on adelantado, el warmup del DHT22 pasó a ser el término que fija el piso del despierto, así que lo que se recorte acá lo absorbe el warmup y el total no baja — ver "Power management" arriba. **No tocado a propósito** también por otro motivo: acortarlo es un tradeoff, no una mejora gratis. El broker manda los retenidos apenas responde el SUBACK y `PubSubClient::subscribe()` no espera confirmación, así que un margen demasiado corto haría que el nodo se **pierda** comandos de mantenimiento — que es bastante peor que el costo energético. Medir el tiempo real hasta el primer retenido antes de bajarlo.
- **`system_mW` no es consumo real** y el `delay(2000)` de `LOG_LEVEL>0` — ya documentados más arriba y en `componentes_y_conexiones.md`.
- **Rollback de OTA — evaluado el 2026-07-27, decisión: no se implementa por ahora.** Análisis completo en `weather-station-station-iot/aprendizajes_y_roadmap.md`. Dos correcciones a lo que se había anotado antes: la palanca es `verifyRollbackLater()` y no `verifyOta()` (que corre antes de `setup()` y no puede juzgar si el firmware funciona), y diferir la validación **no** te deja sin poder re-flashear, porque el `Update` de Arduino esquiva el `esp_ota_begin()` que tiene ese guard. Se descarta por costo/beneficio: de los bugs reales que aparecieron en este firmware, el rollback no habría atrapado ninguno. Se reconsidera si el firmware se vuelve más riesgoso de flashear.

### Pendiente que destapó la herramienta: ~17% de ciclos sin telemetría

> **Superado el 2026-07-29** — el número real es 42% y la causa es otra. Ver la sección "Pérdida de telemetría" al principio del documento. Esto se conserva porque documenta cómo se detectó y descarta hipótesis que ya no hace falta volver a probar.

El detector de huecos de `boot_count` mostró, apenas se encendió, que el nodo **pierde alrededor del 17% de los payloads**. Verificado de forma independiente contra InfluxDB (que se alimenta por N8N, otro camino): en una ventana de 45 min, 7 de 42 boots no dejaron telemetría — mismos `boot_count`, mismos timestamps que los que detectó el bridge nuevo. No es un artefacto del código nuevo.

`boot_count` incrementa al principio de `setup()`, antes de la red, así que un hueco significa que el nodo despertó pero salió por `if (!connectWiFi())` o `if (!connectMQTT())` sin publicar. Descartado que sea overflow del buffer MQTT: los payloads miden 485–490 B contra 741 útiles. RSSI ronda -67/-68 dBm.

Importa por energía, no solo por datos: un ciclo que falla la conexión puede quemar hasta 45 s despierto (`WIFI_MAX_RETRIES` 3 × `WIFI_TIMEOUT_MS` 15 s) a 50-140 mA, contra los ~10 s de un ciclo exitoso. **Medido 2026-07-28: nada de esto ocurre así — los fallidos cuestan 5,7–6,2 s y fallan en MQTT, no en WiFi; los sanos duran 3,3 s.** Con `LOG_LEVEL=0` en campo no se puede distinguir si falla WiFi o MQTT.

**Hipótesis de Mau (2026-07-26): es señal WiFi marginal en la ubicación de campo.** Ya lo había notado antes de que la herramienta lo cuantificara. En banco no pasa — el router está cerca —, pero en el fondo la señal llega justa. Consistente con el RSSI de -65/-68 dBm medido. **Tema diferido a otra sesión**, no está en curso.

## Arquitectura

- **`weather-station-station-iot/`** — firmware ESP32 (PlatformIO) de la estación. Publica lecturas por MQTT a un broker Mosquitto corriendo en una Raspberry Pi (`infra/docker-compose.yml`). Incluye también **todo** el diseño de hardware: esquemáticos, PCB en Fritzing `.fzz`, y exports de fabricación (gerbers/etch/silk en PDF) en `PCB/`.
- **`weather-station-backend-service/`** — servicio en Go, expone API y persiste datos.
- **`weather-station-frontend-dashboard/`** — dashboard en React/Vite, consume la API del backend.
- **Deploy backend+frontend**: `docker-compose.yml` de este repo (main), imágenes publicadas en Docker Hub (`maulpdocker/weather-station:backend` / `:frontend`).

## Fase actual

Objetivo original según `Fase_2_ESP32_Solar_Migration.md`: migración NodeMCU ESP8266 → FireBeetle ESP32 + alimentación solar autónoma, deep sleep <50µA, 30+ días de autonomía. **Estado real (2026-07-11)**: prototipo v1 (dos perfboards, con cold solder joints) desplegado y funcionando al aire libre en la ubicación de campo — ver `weather-station-station-iot/componentes_y_conexiones.md` → "Estado actual en campo". El documento de Fase 2 quedó desactualizado como plan; se conserva como referencia de objetivos.

**Actualizado 2026-07-31 — la PCB v2 está en campo, barnizada y es lo que corre hoy.** FR4 casera (transferencia de tóner + cloruro férrico, main + aux), armada, **con doble capa de barniz aislante aplicada** sobre la cara de pistas/soldaduras, y desplegada. **El prototipo de dos perfboards con cold solder joints ya no está en servicio.** Ver `weather-station-station-iot/componentes_y_conexiones.md`.

Dos problemas de armado encontrados y resueltos en esta sesión:

- **Transistores BC337 (Q1 RAIL1, Q2 RAIL2) invertidos** — el footprint TO92 de Fritzing tiene la D de la serigrafía inconsistente con el orden C-B-E de los pads, así que un BC337 real insertado según la panza queda con colector y emisor cruzados. El cobre y el esquemático de Fritzing eran correctos (verificado por continuidad e inter-board contra la aux); el error era solo del silkscreen. Resuelto desoldando y rotando ambos transistores. Regla de armado y notas de diagnóstico en `componentes_y_conexiones.md` → "Orientación física — footprint de Fritzing con serigrafía inconsistente".
- **Conectores JST montados 180° invertidos** respecto del prototipo perfboard v1. Se dieron vuelta todos, quedó correcto.

## Herramienta de diseño de PCB — KiCad en evaluación (decisión diferida)

**2026-07-23** — Se evaluó migrar de Fritzing a KiCad, a raíz del bug de footprint del BC337. El disparador concreto: en Fritzing el swap colector/emisor está acoplado entre esquemático y PCB, así que cambiar el tipo del transistor a "NPN (EBC)" para corregir la serigrafía intenta invertir las pistas del PCB — no hay forma de corregir solo el silkscreen desde el dropdown.

**Decisión: por ahora no se migra.** La v2 ya está armada y funcionando; KiCad pagaría recién a partir de una v3. Queda documentado como candidato para la próxima placa.

Si se retoma, tener en cuenta:

- No hay import limpio de `.fzz` a KiCad — en la práctica es redibujar. Mitigante: el netlist ya está escrito en prosa en `componentes_y_conexiones.md` y en los mapas de pines de `pcb_placa_principal.html` / `pcb_placa_auxiliar.html`, así que es transcripción y no rediseño.
- Lo que resolvería: mapeo pin-de-símbolo ↔ pad-de-footprint explícito y verificable con cross-probe, visor 3D para confirmar orientación real del TO-92 sobre el pad, y export para toner transfer con control de espejado explícito por capa.
- Lo que **no** desaparece: el TO-92 tiene varios footprints en la librería de KiCad con distinto orden de pin 1 y distinta convención de panza. Hay que elegir el que corresponda al BC337 real (C-B-E con plano de frente) y verificar pad→net antes de rutear.

## Issue de fallas I2C intermitentes — CERRADO (2026-07-31)

**La causa real eran cold solder joints en las dos perfboards del prototipo** (no el AS5600, que nunca se conectó — ver `i2c-bus-lockup-investigation.md` para la corrección de la hipótesis original). Los dos intermitentes remanentes eran el **INA219 solar** y el **DS18B20** (temp_sistema).

Al reemplazar las perfboards por la PCB v2 el nodo arrancó a la primera y viene **totalmente estable**, incluidos esos dos sensores. **El barniz protector ya está aplicado (doble capa)** y la placa lleva desde entonces corriendo en campo, con los cuatro `*_ok` de la telemetría en `true` de forma sostenida. El prototipo con las juntas frías no está en servicio. Issue cerrado.

### Humedad dentro de la caja — anotado el 2026-07-31, sin acción de firmware

En el primer payload del `1.13.1` la caja apareció **mucho más húmeda que el exterior**, invirtiendo la línea base:

| | exterior (SHT31) | caja (DHT22) |
|---|---|---|
| 2026-07-25 (referencia) | 87-88% HR | **62,7%** — la caja más seca |
| 2026-07-31 | 28,6 °C / 40,9% HR → 11,5 g/m³ | 32,9 °C / 88,6% HR → **31,3 g/m³** |

La caja tiene **2,7× la humedad absoluta** del exterior, y no es efecto de temperatura: está más caliente, lo que debería bajarle la HR. El punto de rocío interior queda en 30,8 °C, apenas 2 °C por debajo de la temperatura de la caja.

**Explicación probable y tranquilizadora**: los días previos fueron muy húmedos, con llovizna y 96% de HR exterior. Es humedad que entró en ese período y que ahora, con la caja caliente al sol, se evapora y se lee alta. **No es una alarma de falla eléctrica**: la placa es la PCB v2 con doble capa de barniz, no la perfboard que daba problemas.

**Cómo distinguir transitorio de filtración, sin abrir nada**: si en 48-72 h la brecha vuelve a la referencia (caja más seca que el exterior), fue el arrastre del temporal. Si la caja se mantiene por encima del exterior con tiempo seco, entró agua y no se está yendo. El dato se registra en cada ciclo, así que la respuesta llega sola.

Mau va a mirar la condensación físicamente cuando pueda. Esto es exactamente para lo que quedó el DHT22 como monitor de sellado.

**Anterior (2026-07-11)**: resoldar varias juntas del prototipo mejoró mucho el problema pero no lo eliminó.

## Deuda conocida, revisada y aceptada por ahora (no es un olvido)

- **Credenciales hardcodeadas en `weather-station-station-iot` — resuelto para `main` el 2026-07-29, con dos residuos anotados.** Estaban en texto plano en `src/config.h` y `platformio.ini` (WiFi, MQTT y OTA), versionadas y pusheadas. Se levantó la deuda al cambiar de SSID, para que la credencial nueva no entrara nunca al repo. Ahora salen de **`secrets.ini`**, gitignoreado, que PlatformIO carga por `extra_configs` y del que salen tanto los `-D` del firmware como el `--auth` del upload por OTA — de paso la password de OTA dejó de estar duplicada en dos archivos. La plantilla versionada es `secrets.ini.example`. Falla ruidoso si falta: PlatformIO corta con `No section: 'secrets'` antes de compilar, y `config.h` tiene además un `#error` por si están algunas claves y otras no.

  Dos cosas que **no** resuelve, y conviene tenerlas presentes en vez de creer que el tema está cerrado: (1) el firmware compilado sigue llevando las credenciales en texto plano, así que protege contra la filtración del repo y **no** contra el acceso físico al nodo — para eso haría falta provisioning por NVS o flash encryption; y (2) **los valores viejos siguen en el historial de git**, así que sacarlos de circulación es rotarlos, no reescribir commits. La de WiFi se rota sola al mudar el nodo a la SSID nueva; las de MQTT y OTA siguen pendientes.

  Queda además `src_diagnostic/config_diagnostic.h` en la branch `pcb_test`, que repite la password de WiFi vieja y no se tocó.
- **Branch `pcb_test`** (con `claude/reverent-wright` mergeada adentro): agrega un ambiente de PlatformIO `env:diagnostic` aislado en `src_diagnostic/` (firmware de diagnóstico de hardware + calibración de rain sensor y DHT11, abril 2026). Mergea limpio contra `main` (probado, sin conflictos) pero se decidió (2026-07-11) dejarla afuera de `main` por ahora. Sigue disponible en GitHub (`origin/pcb_test`, `origin/claude/reverent-wright`) para cuando se quiera retomar.
- **Config del lado del NAS (InfluxDB v2 + Grafana, 192.168.18.251)** no está versionada en ningún repo de este proyecto todavía — vive solo en el NAS. Ver `weather-station-station-iot/Readme.md` → "Pipeline completo de datos".

## Sensores — pendientes conocidos (migrado del proyecto legacy, 2026-07-11)

- **DHT11 → DHT22 — reemplazo físico y firmware completados (2026-07-25).** El DHT11 murió (falla crónica, venía fallando ya en proyectos anteriores — no fue un problema del circuito/Rail B). Mau desoldó el DHT11 del módulo Sunfounder y soldó en su lugar el DHT22 pelado que había comprado, reutilizando el PCB del módulo: mismo pull-up y filtro ya incluidos ahí, mismo orden de pines VDD-DATA-NC-GND y mismo paso de 2.54mm que el DHT11 (confirmado por datasheet antes de tocarlo), mismo conector JST y pin GPIO0 de la placa principal — **sin cambios de cableado ni de PCB**. Documentado con fotos antes/después del desoldado.

  **Validado en banco (2026-07-25).** Flasheado con `1.0.5-dev` y verificado por MQTT: `dht11_ok:true`, humedad 58.8–60.2% contra **59% de una estación comercial de referencia** (dentro del ±2% RH de spec del DHT22), y temperatura 19.4–19.7 °C contra 19.5 °C del DS18B20 — dos sensores independientes coincidiendo en 0.2 °C. `boot_count` incrementando monótonamente (2→3→4→5): deep sleep sano, sin resets ni brownouts.

  **Validado en campo (2026-07-25), issue cerrado.** Varias horas corriendo con todo conectado y la caja cerrada. Telemetría completa y consistente: SHT31 10.4 °C / 88% (exterior), DHT22 9.8 °C / 62.7% (caja), DS18B20 9.5 °C, BMP085 9.0 °C y 923 hPa → 1013.7 QNH (coherente con los 780 m). 6/6 payloads JSON válido, `boot_count` consecutivo sin huecos. El DHT22 da 0.1 °C de resolución contra los 0.5 °C del DS18B20 configurado a 9 bits, así que pasa a ser la lectura de temperatura más fina de la caja.

  **Efecto secundario útil: el DHT22 quedó como monitor de integridad del sellado.** Con la caja cerrada, la humedad exterior subía (87.2 → 88.1%) mientras la interior se mantenía estable o bajaba (62.8 → 62.7%). Esa brecha de ~25 puntos sostenida es evidencia directa de que el sellado aguanta. Si en el futuro la humedad interior empieza a seguir a la exterior, hay filtración — y se detecta antes de que se manifieste como falla eléctrica.

  Firmware reactivado y adaptado en `weather-station-station-iot/` (compila limpio en `production` y `development`):
  - `src/sensors.cpp` — driver activo: `DHT _dht(PIN_DHT22, DHT22);`, `_dht.begin()`, warmup y bloque de lectura descomentados.
  - `src/config.h` — `PIN_DHT22` = GPIO0 (sin cambios de pin). Se **eliminaron** las constantes de calibración de humedad (`DHT_HUM_RAW_LO/HI`, `DHT_HUM_REAL_LO/HI`): corregían el sesgo del DHT11 defectuoso y volverían a sesgar al DHT22, que viene calibrado de fábrica (±2% RH, ±0.5 °C). Nueva `DHT_RETRY_INTERVAL_MS` = 2000 (período mínimo de muestreo del DHT22 por datasheet).
  - **Decisión: los campos MQTT siguen llamándose `dht11_temp_c`/`dht11_hum_pct`/`dht11_ok`** aunque el sensor sea un DHT22. Renombrarlos partiría la serie histórica en el InfluxDB del NAS (que no está versionado en ningún repo, así que no se puede verificar qué dashboards dependen del nombre). El backend Go no consume estos campos — verificado, no hay ninguna referencia a `dht` en `.go`/`.ts`/`.json`/`.yml`. Documentado en `src/sensors.h`.

  **Dos bugs latentes encontrados y corregidos en el camino** (preexistentes, no introducidos por el DHT22):
  - **El warmup del DHT nunca se ejecutaba.** Se medía con `millis()` desde el boot, pero Rail B recién se energiza dentro de `sensors_init()`, que corre *después* de WiFi+MQTT (`main.cpp`) — con `millis()` ya en 2-5s, el `delay` quedaba en cero y el sensor se leía apenas energizado. Ahora se ancla a `rail_on_ms`, tomado justo después de poner Rail B en HIGH. Puede haber contribuido a las lecturas erráticas que se le atribuían al DHT11.
  - **El payload de telemetría excedía el buffer MQTT.** `mqtt.setBufferSize(512)` daba 485 bytes útiles (buffer − header 5 − 2 − topic 20); el payload llega a ~546 bytes con los 3 campos del DHT22 y temperaturas bajo cero (más dígitos). `PubSubClient::publish()` descarta el mensaje **entero** y en silencio si no entra, y el retorno no se chequeaba. Sin los campos DHT ya estaba en ~488 bytes — es decir, el firmware en campo probablemente venía perdiendo telemetría en las madrugadas bajo cero. Buffer subido a 768 (deja margen para el subsistema de viento pendiente) y ahora se loguea el fallo. Medido en campo con el sistema completo: los payloads reales miden **479–481 B** contra los 485 B útiles del buffer viejo — entre 4 y 6 bytes de margen a 10 °C. Con cuatro campos de temperatura bajo cero (un `-` extra cada uno) se llega justo a 485, y cualquier dígito adicional de presión lo pasa. El fix entró justo antes de la temporada fría.
- **Deploy pendiente: el nodo está corriendo el build de debug (2026-07-25).** La telemetría reportaba `firmware: "1.0.5-dev"`, o sea `LOG_LEVEL=2`. Causa: el único `env:ota_upload` de `platformio.ini` extendía `env:development`, así que **todo deploy por OTA mandaba el build de debug** sin que se notara. Cuesta caro en energía: con `LOG_LEVEL=2` el `setup()` de `main.cpp` quema 2 s fijos en `delay(2000)` en cada wake, encima de los 2 s del warmup del DHT22 — en un ciclo de 60 s es una porción grande del tiempo despierto, a 50–140 mA, sin ningún beneficio en campo.
  **Ya corregido en `platformio.ini`**: ahora hay dos entornos explícitos, `env:ota_production` (extiende `production`, `LOG_LEVEL=0`) y `env:ota_development` (extiende `development`, `LOG_LEVEL=2`). Verificado que la herencia resuelve bien y que `ota_production` compila. También se bumpeó la versión a **1.1.0** / `1.1.0-dev` — quedarse en 1.0.0 habría hecho que el campo `firmware` no distinga si el DHT22 está desplegado.
  **Deploy hecho y confirmado (2026-07-25).** El nodo corre `firmware: "1.1.0"` (`LOG_LEVEL=0`), verificado por MQTT. 3/3 payloads JSON válido, todos los sensores en OK. `boot_count` reiniciado en 2 — firma esperada de un reflash (se borra la RTC memory), no una falla; un reset **espontáneo** a 1 sí sería watchdog o brownout. Los payloads de producción miden **470–475 B** (4–6 B menos que en dev, por el string de versión más corto) contra los 741 B útiles del buffer actual.
- **Dirección de viento (AS5600 vs. óptico)**: AS5600 vuelve a ser candidato fuerte — el módulo vino con un imán chico no notado antes, lo que corrige la conclusión previa de "imanes disponibles incompatibles". En validación de banco con un Arduino Mega (2026-07-25): primero rotando el imán a mano sin la veleta, después una prueba de concepto con la veleta montada. Todavía no se conectó nada en JST5 (eso es el nodo real; el banco es aparte). Detalle en `weather-station-station-iot/aprendizajes_y_roadmap.md`.
- **Anemómetro/veleta (Windicator V1)**: diseño y calibración listos en papel, armado mecánico y prueba en campo todavía no empezaron.

**Banco de pruebas veleta/anemómetro (2026-07-25)**: para no desarmar el nodo, las pruebas de electrónica (AS5600 y reed switch del anemómetro) se arman en una carpeta throwaway `bench-veleta-anemometro/` en la raíz de este repo (main), ignorada vía `.gitignore` — el target es un Arduino Mega 2560, hardware distinto al ESP32 del nodo, así que no ameritaba una branch de `station-iot` (ver precedente de `pcb_test`/`env:diagnostic`, que sí compartía target). Se descarta al terminar de validar; cualquier aprendizaje reusable (pines, resultado del imán, umbrales) queda en prosa en `aprendizajes_y_roadmap.md`, no como código versionado.

## Configuración de este repo (hecho en sesión 2026-07-10/11)

- Identidad de git personal (`Mauricio <maulp_gnt@hotmail.com>`) aplicada automáticamente a todo bajo `D:/trabajo/my_projects/` vía `includeIf` en `~/.gitconfig` — no requiere configuración manual por repo.
- Topología definida: este repo es **main** (docs transversales, deploy), `weather-station-backend-service/` `weather-station-frontend-dashboard/` `weather-station-station-iot/` son **secondary** independientes (ignorados por `.gitignore` acá, no son submodules).
- Política de auto-commit + auto-push activada (ver `CLAUDE.md`) — sin necesidad de confirmación manual, dado que es un proyecto personal de bajo riesgo.
- Los 4 repos están pusheados a GitHub (cuenta personal `MauArg`, privados): `weather-station`, `weather-station-backend-service`, `weather-station-frontend-dashboard`, `weather-station-station-iot`, conectados vía el alias SSH `github-personal`.
- Se commiteó el trabajo pendiente de `weather-station-station-iot` (PCB Aux v1.2.2 actualizado, nuevas iteraciones Main PCB v1.3/v1.4, `componentes_y_conexiones.md`).
- `PCB/` de la raíz se consolidó dentro de `weather-station-station-iot/PCB/` — ya no hay diseño de hardware duplicado entre repos; `weather-station-station-iot/` es ahora la única fuente para todo lo de hardware.
- Se arregló un `env_file` roto en el `docker-compose.yml` raíz (seguía apuntando a `./backend-service/.env` tras el renombrado de carpeta).
- Limpieza de branches ya mergeadas a la rama principal, local y remoto: `weather-station-frontend-dashboard` (`dockerization`, `integration`, `bugfix`), `weather-station-backend-service` (`dockerization`; falta `core-logic`, ver pendiente manual), `weather-station-station-iot` (`DHT11-fix`, `add-rssi-value`, `nuevos_sensores`, `rain-pulsed-signal`, `rain-value`, `claude/friendly-euler`). También se podó un worktree de git huérfano en `weather-station-station-iot` (metadata vieja de antes del renombre de carpeta, sin datos reales).
