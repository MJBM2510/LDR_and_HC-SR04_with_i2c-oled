# 📡 LDR & HC-SR04 with I2C OLED — STM32F103C8T6

A bare-metal STM32 project that reads distance from an HC-SR04 ultrasonic sensor and light level from an LDR, then displays both values on an SSD1306 OLED over I2C.

---

## 🧰 Hardware

| Component | Interface | Pin |
|-----------|-----------|-----|
| HC-SR04 TRIG | GPIO Output | PB0 |
| HC-SR04 ECHO | TIM3 CH1 Input Capture | PA6 |
| LDR | ADC1 CH5 | PA5 |
| SSD1306 OLED | I2C1 SCL | PB6 |
| SSD1306 OLED | I2C1 SDA | PB7 |

**MCU:** STM32F103C8T6 (Blue Pill) — 64 MHz via HSE + PLL (8 MHz × 8)

---

## ⚙️ How It Works

### HC-SR04 — Input Capture

Distance is measured using TIM3 Channel 1 in Input Capture mode:

1. A 10µs pulse is sent on TRIG (PB0)
2. TIM3 captures the CNT value on the rising edge of ECHO → saves as `starting_counter`
3. Polarity flips to falling edge
4. TIM3 captures CNT again on the falling edge → computes pulse width
5. `distance_cm = pulse_us / 58.0`

Timer configuration:
- Prescaler: 63 → 1 tick = 1µs at 64 MHz
- Counter Period (ARR): 65535

A separate TIM1 (same prescaler, ARR = 65535) is used exclusively for `delay_us()` to avoid conflict with TIM3 Input Capture.

**Timeout handling:** after `trigger()`, the main loop waits up to 40ms for `is_measured` to be set by the callback. If no echo arrives, IC is stopped and `distance` is set to 0.

### LDR — ADC Polling

The LDR is wired as a voltage divider (LDR to 3.3V, resistor to GND, junction to PA5). ADC1 CH5 reads the analog voltage each loop iteration and maps it to a 0–100 percentage:

```c
light_percentage = (uint16_t)((light / 4095.0f) * 100);
```

### Display

Both values are shown on the SSD1306 OLED each loop cycle:

```
Light:  72
Distance:  25 cm
```

---

## 🔨 Build

This project uses CMake + `arm-none-eabi-gcc`. Generated with STM32CubeMX.

```bash
cmake -B build --preset Debug
cmake --build build
```

After building, `.hex` and `.bin` files are generated automatically via a CMake post-build command.

Flash with J-Link or ST-Link:

```bash
JLinkExe -device STM32F103C8 -if SWD -speed 4000 -autoconnect 1
loadfile build/LDR_and_HC-SR04_with_i2c-oled.hex
r
g
```

---

## 📦 Dependencies

- [stm32-ssd1306](https://github.com/afiskon/stm32-ssd1306) by **afiskon** — SSD1306 OLED driver for STM32 (I2C/SPI)
- STM32Cube FW_F1 HAL (included in `Drivers/`)

---

## 📁 Project Structure

```
├── Core/
│   ├── Inc/               # Header files
│   └── Src/               # main.c and generated HAL sources
├── Drivers/
│   ├── STM32F1xx_HAL_Driver/
│   └── ssd1306-spi-i2c/   # SSD1306 library
├── cmake/
├── CMakeLists.txt
├── CMakePresets.json
├── STM32F103XX_FLASH.ld
└── LDR_and_HC-SR04_with_i2c-oled.ioc
```
