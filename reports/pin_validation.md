# Validación de los pines de audio contra la imagen de fábrica

Fecha: 2026-11-28. Sólo análisis estático (desensamblado + netlist del esquemático).
No se ha tocado la radio ni `/dev/ttyUSB*`.

Material usado:

| Qué | Ruta |
|---|---|
| Imagen de fábrica M33 | `/home/n0p/src/c62/dumps/extract/app-cm33.bin` (base `0x18000000`, `TALKIE 1.1.0.1006@Oct 8 2024`) |
| Esquemático | `C62_Teardown/Schematics/C62__MCU.pdf` (revisión "C62") y `C2 Schematic.pdf` pág. 2 (revisión "C2") |
| HAL vendor | `build/c62-ws/modules/hal/listenai/csk6_cm33/include/{venus_ap.h,reg/gpio_reg_venus.h}` |
| Nuestro firmware | `work/OpenRTX-integ` @ `b076ae21` |

Desensamblado reproducido con:

```
arm-none-eabi-objdump -D -b binary -m arm --adjust-vma=0x18000000 \
    --disassembler-options=force-thumb app-cm33.bin
```

(sin `--disassembler-options=force-thumb` objdump decodifica ARM y el listado es
basura; casi todas las instrucciones salen `<UNDEFINED>`).

---

## 0. Resumen

| Pregunta | Veredicto |
|---|---|
| `speaker_enable` = ¿PA1 o PA7? | **PA1** (pin 48, red `SWDIO/SP_EN`), **activo alto**. PA7 es `BKSDA`, la línea de datos del BK4819 — en el esquemático y en el firmware de fábrica. La fila 61 del destripado es de **otra revisión de placa**. |
| ET3157 (PB0): ¿alto = códec? | **NO. Está invertido.** SEL=0 → B0 (pin 3, `RXA_IN` = `LIN_L_P` del códec). SEL=1 → B1 (pin 1, `DTMF`). El commit `b076ae21` deja el altavoz en el nodo DTMF. |
| APC / PA y reset del códec | APC = **PA3**, red `PWM_RF`, la fábrica la mueve con una API de PWM (nivel 0..10) y la pone a 0 en el camino de apagado. **No existe pin de reset de códec**: el códec es interno al CSK6011B. |

Corrección necesaria en nuestro código: una línea (`audio_select` debe ir a
**bajo**), y el comentario del DTS que afirma lo contrario.

---

## 1. Tabla señal → pin → registro → nivel

Direcciones de registro (verificadas en el HAL):

* `GPIOA` = `0x45900000`, `GPIOB` = `0x45A00000` — `include/venus_ap.h:134-135`.
* `REG_DATAOUT` = `+0x024` (escritura del nivel), `REG_CHANNELDIR` = `+0x028`
  (dirección) — `include/reg/gpio_reg_venus.h:23,26`.
* En la imagen, todas las escrituras de nivel pasan por `GPIO_PinWrite`
  (`0x1803ADDC`), que hace *read-modify-write* de `DATAOUT`:
  `0x1803AE16  str r2,[r3,#36]` (poner) y `0x1803AE2A  str r2,[r3,#36]` (quitar).
  No usa `DOUTSET`/`DOUTCLEAR`, luego no puede pisar otros bits del puerto.

| Señal | Pin MCU (QFN64) | Puerto.bit | Dirección de la prueba (fábrica) | Nivel de fábrica y **cuándo** | Lo que hace el nuestro | Veredicto |
|---|---|---|---|---|---|---|
| Amplificador LM4898 pin 1 (`CE`, vía R54 1K desde la red `SP_EN`, con R72 10K a GND) | 48 = `GPIO_A_01` | `GPIOA` bit 1 | `0x1801D144  movs r1,#1 / movs r0,#0x2f / bl pin_write` → PA1=1 al habilitar audio; `0x1801D252  movs r1,#0 / movs r0,#0x2f` → PA1=0 en el camino de apagado; `0x1801D178` PA1=1 al vencer el temporizador de arranque | **1 = amplificador encendido**, **0 = apagado**; en el arranque sólo se configura como salida (`0x1801D038`), sin nivel ⇒ queda a 0 por el pull-down de R72 | `&gpioa 1 GPIO_ACTIVE_HIGH`, `GPIO_OUTPUT_INACTIVE` en `audio_init()`, `gpio_pin_set_dt(..., speaker)` al abrir ruta | **Coincide** |
| Datos BK4819 (SDATA) | 61 = `GPIO_A_07` | `GPIOA` bit 7 | `0x180181C4  movs r0,#0x3c / bl pin_write` dentro del *bit-bang* de 8 bits (`0x180181A8`), con el reloj en `movs r0,#2` (PA13) y CS en `movs r0,#0x3d` (PA8) | PA7 es **SPI de datos**, no enable: se escribe bit a bit (MSB primero), y en lectura se lee con `0x18018210 bl 0x18025884` (`GPIO_PinRead`) | `mosi-gpios = <&gpioa 7 GPIO_ACTIVE_HIGH>` en `bk4819-spi` | **Coincide** |
| Conmutador ET3157 pin 6 (`SEL`, red `DT_EN`, con pull-up R77 10K a 3V3_MCU) | 25 = `GPIO_B_00` | `GPIOB` bit 0 | `0x1801D20C  movs r1,#1 / movs r0,#0x18` → PB0=1; `0x1801D224  movs r1,#0` → PB0=0. La fábrica usa **las dos** posiciones, elegidas por un ajuste (`0x1801CA90  ldrb r3,[r7,#0x320] / and #3 / cmp #1`), y las empareja con el encendido del amplificador (`0x1801CAE4`+`0x1801CAE8` = PB0=1 + amp on; `0x1801CB12`+`0x1801CB16` = PB0=0 + amp on) | **1 = B1 = `DTMF`**; **0 = B0 = `RXA_IN` = `LIN_L_P` del códec** (ver §2). En reposo, el pull-up deja 1 (DTMF) | `&gpiob 0 GPIO_ACTIVE_HIGH` y ahora `GPIO_OUTPUT_ACTIVE` ⇒ **alto = DTMF** | **NO coincide** (invertido) |
| APC del PA de RF | 50 = `GPIO_A_03` | `GPIOA` bit 3 (`PWM_RF`) | `0x18011618  movs r0,#0x31` → API PWM `0x180270F4/0x18027110` con periodo `0x186A0` y nivel 0..10; `0x18011454` lo pone a 0 en la secuencia de apagado | PWM (rampa de potencia); 0 en reposo/apagado | `pwm_rf_apc` en `gptchannel3`, `PWM_USEC(10)` | **Coincide en concepto** (la fábrica usa una API PWM por índice de pin; el canal no se ha identificado) |

Mapa índice→pin usado por la API de la fábrica (necesario para leer las
direcciones de arriba): la tabla de puerto está en `0x180A77F4` y la de bit en
`0x180A78F4`, indexadas por **(pin de encapsulado − 1)**:

```
idx 2  → pin  3 (PA13) port0 bit13   idx 24 → pin 25 (PB00) port1 bit 0
idx 19 → pin 20 (PB05) port1 bit 5   idx 47 → pin 48 (PA01) port0 bit 1
idx 20 → pin 21 (PB04) port1 bit 4   idx 49 → pin 50 (PA03) port0 bit 3
idx 22 → pin 23 (PB02) port1 bit 2   idx 60 → pin 61 (PA07) port0 bit 7
idx 51 → pin 52 (PA05) port0 bit 5   idx 61 → pin 62 (PA08) port0 bit 8
```

La correspondencia se comprueba con pines de función conocida y no ambigua:
índice 19/20 = pilas y LED verde (`0x1801D1A0`, `0x1801D1D8`), índice 51/52 =
I²C del BK1080, índice 2/60/61 = las tres líneas del BK4819. El envoltorio está
en `0x18025804` (calcula `mask = 1 << bit[idx]` y `res = res_table[port[idx]]`,
y salta a `GPIO_PinWrite` en `0x18025824`). La inicialización del tablero
`0x1801D030` configura como salida los índices 20, 47, 19, 22 y 24 — es decir,
**PA1 y PB0 se configuran como salidas en el arranque, sin escribir nivel**.

---

## 2. Evidencia de hardware: por qué las dos filas del destripado no pueden ser ciertas

`mcu_connections.md` mezcla **dos revisiones de placa**, y de ahí la
contradicción. Las dos hojas existen en el repo del destripado:

| Pin 48 (`IO_A01`) | Pin 61 (`IO_A07`) |
|---|---|
| **C62** (`C62__MCU.pdf`): red **`SWDIO/SP_EN`** — compartida con SWDIO | **C62**: red **`BKSDA`** (datos del BK4819) |
| **C2** (`C2 Schematic.pdf` pág. 2): red **`SWDIO`** — sólo depuración | **C2**: red **`SP_EN`** |

Coordenadas vectoriales del PDF (no OCR), que sitúan cada etiqueta en su fila:

```
C62__MCU.pdf : 'SWDIO/SP_EN' x=139.28 y=265.85 (vertical, fila del pin 48)
               'BKSDA'       x= 96.10 y=395.40 | pin 61 / 'IO_A07' x=124.0 y=397.2
C2 pág. 2    : 'SWDIO' x=127.10 y=270.16 (fila del pin 48)
               'SP_EN' x= 81.51 y=399.34 | pin '61' x=101.41 y=399.38 | 'IO_A07' x=110.52
```

**Nuestra unidad es la revisión C62**, y hay una prueba funcional además de la
topológica: el firmware de fábrica hace *bit-bang* al BK4819 por PA13 (reloj),
**PA7 (datos)** y PA8 (CS) en `0x180181A8`/`0x180181EC`/`0x18018240`, exactamente
la misma asignación que nuestro DTS. Si PA7 fuese el enable del amplificador, la
radio de fábrica no hablaría con el BK4819.

### Amplificador

`C62__MCU.pdf`, hoja única, símbolo LM4898 (U5):

* pin 1 `CE` — no va directo a un GPIO: entra por **R54 1K** desde la red
  `SP_EN`, con **R72 10K a GND** y dos condensadores (102P, 104P) a GND.
  Un pull-down en la entrada de control sólo tiene sentido si el nivel alto es
  el que **enciende**; si fuese un shutdown activo-bajo, la radio estaría
  transmitiendo audio desde el arranque.
* La red `SP_EN` del amplificador (`x=626.6 y=310.0`) es la misma que la del pin
  48 (`SWDIO/SP_EN`): es el truco conocido de reutilizar la línea SWDIO como
  enable del altavoz una vez arrancado. Nuestro código ya lo tiene en cuenta con
  el `#ifndef C62_ENABLE_SWD` de `audio_c62.c`, y por eso no se debe tocar.
* `LM4898` es "shutdown high or low select" según el fabricante (TI, hoja de
  datos LM4898 rev. E: el modo se fija con un pin de strap); aquí el strap es el
  pull-down ⇒ activo alto.

### Conmutador

`C62__MCU.pdf`, símbolo ET3157 (U2), con las coordenadas de cada etiqueta:

```
pin 3  B0 → R22 1K2 → red RXA_IN     (x=193.56 y=212.64)
pin 1  B1 → R44 1K2 → red DTMF       (x=183/193 y=227.75)
pin 4  A  → RX_VOICE → (TOAMP) → C153 → R76 4K7 → LM4898 IN+
pin 5  VCC = 3V3 ; pin 2 = GND
pin 6  SEL = DT_EN  (con R77 10K a 3V3_MCU)
```

Y `RXA_IN` es la salida del códec: en la fila de pines superiores del MCU, la
etiqueta `RXA_IN` (x=218.72) cae sobre el pin **37** (número a x=219.43, Δ=0.7 pt)
cuyo nombre es `LIN_L_P` (x=221.23). En la revisión C2 la misma etiqueta está en
x=210.31 con el pin 37 a x≈209.6: la misma asociación.

Hoja de datos del ET3157 (dos fabricantes, misma tabla):

* ETEK `ET3157_datasheet.pdf`: SC70-6 → 1 B1, 2 GND, 3 B0, 4 A, 5 VCC, 6 SEL;
  **SEL=L → B0–A; SEL=H → B1–A**.
* UMW/Guorui ET3157: idéntico (pin 3 se activa con S bajo, pin 1 con S alto).

Por tanto, en esta placa:

| PB0 (`DT_EN`) | ET3157 | Entrada al amplificador |
|---|---|---|
| **0** (bajo) | B0 = pin 3 | **`RXA_IN` = `LIN_L_P` = códec** |
| **1** (alto) | B1 = pin 1 | `DTMF` |

El pull-up R77 deja el conmutador **en DTMF en reposo**: el firmware tiene que
**bajar** la línea para oír el códec. El razonamiento del commit `b076ae21`
("la placa lo sube, luego arriba es el códec") es exactamente al revés.

---

## 3. Lo que hace la fábrica con el APC y con el "reset" del códec

* **APC / PA de RF**: `GPIO_A_03` (pin 50) = red `PWM_RF`. La fábrica la mueve
  con una API de PWM por índice de pin (`0x18011618  movs r0,#0x31` →
  `0x180270F4`/`0x18027110`, periodo `0x186A0`, nivel 0..10) y la deja a 0 en la
  secuencia de apagado (`0x18011454`). Es una rampa, no un GPIO estático; nuestro
  `pwm_rf_apc` sobre `gptchannel3` es coherente, aunque **el canal GPT de la
  fábrica no se ha identificado** (no concluyente en ese detalle).
* **Reset del códec**: no hay. El códec está dentro del CSK6011B; el esquemático
  no tiene ninguna red de reset de códec (las únicas `RESETN`/`TRST` son del
  propio MCU) y el firmware de fábrica no tiene ninguna llamada de reset a un
  pin del códec. Nuestro `csk6codec_init()` tampoco lo necesita: lo que haga
  falta es el mismo camino que ya usa el DSP/LSF.
* Ningún pin de audio se queda "sin dueño": PA1 y PB0 se configuran como salidas
  en `0x1801D030`; el nivel inicial es 0 en los dos (PA1 = amplificador apagado,
  PB0 = códec seleccionado por el pull-up... salvo que el pull-up de R77 lo deja
  a 1 hasta que el firmware escriba).

---

## 4. Verificado / deducido / desconocido

**Verificado** (instrucción o fichero:línea concretos):

1. `GPIOA`=0x45900000, `GPIOB`=0x45A00000, `DATAOUT`=+0x24 — `venus_ap.h:134-135`, `gpio_reg_venus.h:23`.
2. Toda escritura de nivel de la fábrica pasa por `0x1803ADDC` (RMW de `DATAOUT` en `0x1803AE16`/`0x1803AE2A`), vía el envoltorio `0x18025804`.
3. PA1 (idx 47) se pone a 1 al habilitar audio (`0x1801D144`) y a 0 al apagar (`0x1801D252`).
4. PB0 (idx 24) se pone a 1 (`0x1801D20C`) y a 0 (`0x1801D224`); la fábrica usa las dos posiciones, y las dos se han visto emparejadas con el amplificador encendido (`0x1801CAE4`/`0x1801CB12`).
5. PA7 (idx 60) es la línea de datos del *bit-bang* del BK4819 (`0x180181C4`, junto a PA13 en `0x180181B0` y PA8 en `0x18018256`).
6. Topología: pin 48 = `SWDIO/SP_EN` → R54 1K → CE del LM4898 con R72 10K a GND; pin 61 = `BKSDA`; ET3157 pin 3 = `RXA_IN` = `LIN_L_P` (pin 37), pin 1 = `DTMF`, pin 6 = `DT_EN` = PB0 con R77 10K de pull-up.
7. ET3157: SEL=L → B0, SEL=H → B1 (dos hojas de datos independientes).

**Deducido** (no leído en una instrucción concreta):

* Que el nivel alto en `CE` **enciende**: se deduce del pull-down de 10K (un
  shutdown activo-bajo con pull-down dejaría el amplificador siempre encendido)
  y de que la fábrica enciende con 1 y apaga con 0. No hay ninguna instrucción
  que lea el efecto.
* Que la fábrica usa el nodo `DTMF` como camino de audio "normal" en algunos
  modos (el ajuste `[+0x320] & 3 == 1` selecciona B1). No se ha identificado qué
  señal lleva exactamente la red `DTMF` (sale de la hoja del MCU; en la hoja de
  RF aparece junto a C5 104P / R48 10K). No afecta al veredicto: nuestro audio
  va entero por el códec, luego necesitamos B0.

**Desconocido / haría falta banco**:

* Confirmar con polímetro la continuidad **pin 48 ↔ R54** y **pin 61 ↔ pin 27
  (SDATA) del BK4819**, y que el pin 1 del LM4898 no tiene otra fuente. Es la
  comprobación que cierra el asunto de la revisión de placa si alguien duda de
  la deducción por firmware.
* Medir el pin 1 del LM4898 en reposo (debe estar ~0 V) y con audio (3V3) para
  confirmar la polaridad sin depender de la hoja de datos.
* Qué señal lleva `DTMF` y qué modos la usan en la fábrica.

---

## 5. Qué hay que cambiar en nuestro código

1. **`platform/drivers/audio/audio_c62.c`** — el conmutador tiene que quedar en
   **bajo** para oír el códec:

   ```c
   - gpio_pin_configure_dt(&audio_select, GPIO_OUTPUT_ACTIVE);
   + gpio_pin_configure_dt(&audio_select, GPIO_OUTPUT_INACTIVE);
   ```

   (o, mejor, declarar el nodo como `GPIO_ACTIVE_LOW` y dejar `GPIO_OUTPUT_ACTIVE`
   significando "códec": así el nombre y el nivel no se pueden volver a invertir).

2. **`platform/targets/c62/c62.dts`** — el comentario de `audio_select` afirma
   lo contrario de lo que dice la hoja de datos y hay que corregirlo: bajo = B0 =
   `RXA_IN` = `LIN_L_P` (códec), alto = B1 = `DTMF`. El pull-up de 10K de la
   placa deja el conmutador en DTMF, no en el códec.

   Los puntos 1 y 2 (más el comentario de `hwconfig.h`) están aplicados en la
   rama **`audio/switch-polarity`**, commit `1c98f957`, sacada de `b076ae21` en
   un worktree aparte. No se ha compilado: el cambio es un token
   (`GPIO_OUTPUT_ACTIVE` → `GPIO_OUTPUT_INACTIVE`) en una llamada que ya se usa
   así en el mismo fichero.

3. **`speaker_enable` (PA1)**: no se toca. Ya es `GPIO_ACTIVE_HIGH` y se deja
   inactivo en `audio_init()`, que es lo que hace la fábrica (nivel 0 hasta que
   hay ruta abierta). La nota del commit sobre "el nivel que enciende es el
   experimento que queda para el banco" se puede cerrar: alto = encendido.

4. **PA7**: no se toca. Nuestro uso como línea de datos del BK4819 coincide con
   el de fábrica; el que sobra es el renglón del destripado.

5. Si tras el cambio (PB0 a bajo) el altavoz sigue mudo, el conmutador ya no es
   el sospechoso: habría que mirar (a) que `updateSpeaker()` llegue a poner PA1 a
   1 — sólo lo hace si hay ruta abierta o `extSource`, y (b) que la ruta del
   códec hacia el altavoz esté aplicada por `csk6codec_setRoute()`.
