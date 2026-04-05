# HELP! :D

[Waveshare ESP32-C6 Board](https://www.waveshare.com/wiki/ESP32-C6-DEV-KIT-N8)

[DollaTek 1.3 inch TFT LCD Screen Display Module 240 x 240 IPS 65K Full Color 3.3V with SPI Interface ST7789 IC Driver for 51 STM32](https://www.amazon.co.uk/dp/B07QJY5H9G?ref=ppx_yo2ov_dt_b_fed_asin_title)

[Demo Project Source](https://www.waveshare.com/wiki/ESP32-C6-DEV-KIT-N8#SPI)

# Current Hardware Pin Mapping

| LCD | C6     |
|-----|--------|
| GND | GND    | 
| VCC | 3V3    |
| SCL | GPIO6  |
| SDA | GPOI7  |
| RES | GPOI4  |
! DC  | GPOI11 |
| BLK | GPOI5  |

# Main Code File

[Main Code File](https://github.com/jamsoft/esp32-idf-lcd/blob/main/main/spi_master_example_main.c)

Values that have been updated:

```
#define PIN_NUM_CLK  6
#define PIN_NUM_CS   10

#define PIN_NUM_DC   11
#define PIN_NUM_RST  4
#define PIN_NUM_BCKL 5

#define LCD_BK_LIGHT_ON_LEVEL   1
```

# Exception
```
ESP-ROM:esp32c6-20220919
Build:Sep 19 2022
rst:0x8 (TG1_WDT_HPSYS),boot:0xc (SPI_FAST_FLASH_BOOT)
Saved PC:0x40800180
--- 0x40800180: _panic_handler at C:/esp/v6.0/esp-idf/components/riscv/vectors.S:347
SPIWP:0xee
mode:DIO, clock div:2
load:0x40875730,len:0x16f0
load:0x4086b910,len:0xedc
load:0x4086e610,len:0x31f8
entry 0x4086b91a
I (24) boot: ESP-IDF v6.0 2nd stage bootloader
I (24) boot: compile time Apr  5 2026 16:05:52
I (25) boot: chip revision: v0.2
I (25) boot: efuse block revision: v0.3
I (28) boot.esp32c6: SPI Speed      : 80MHz
I (31) boot.esp32c6: SPI Mode       : DIO
I (35) boot.esp32c6: SPI Flash Size : 2MB
W (39) boot.esp32c6: PRO CPU has been reset by WDT.
I (44) boot: Enabling RNG early entropy source...
I (48) boot: Partition Table:
I (51) boot: ## Label            Usage          Type ST Offset   Length
I (57) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (63) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (70) boot:  2 factory          factory app      00 00 00010000 00100000
I (77) boot: End of partition table
I (80) esp_image: segment 0: paddr=00010020 vaddr=42018020 size=133a8h ( 78760) map
I (102) esp_image: segment 1: paddr=000233d0 vaddr=40800000 size=04c48h ( 19528) load
I (107) esp_image: segment 2: paddr=00028020 vaddr=42000020 size=15c20h ( 89120) map
I (124) esp_image: segment 3: paddr=0003dc48 vaddr=40804c48 size=063bch ( 25532) load
I (130) esp_image: segment 4: paddr=0004400c vaddr=4080b010 size=01c2ch (  7212) load
I (135) boot: Loaded app from partition at offset 0x10000
I (135) boot: Disabling RNG early entropy source...
I (149) cpu_start: Unicore app
I (158) cpu_start: GPIO 17 and 16 are used as console UART I/O pins
I (158) cpu_start: Pro cpu start user code
I (158) cpu_start: cpu freq: 160000000 Hz
I (160) app_init: Application information:
I (164) app_init: Project name:     lcd
I (167) app_init: App version:      1
I (171) app_init: Compile time:     Apr  5 2026 16:05:32
I (176) app_init: ELF file SHA256:  7b874b97c...
I (180) app_init: ESP-IDF:          v6.0
I (184) efuse_init: Min chip rev:     v0.0
I (187) efuse_init: Max chip rev:     v0.99
I (191) efuse_init: Chip rev:         v0.2
I (195) heap_init: Initializing. RAM available for dynamic allocation:
I (202) heap_init: At 4080E140 len 0006E4D0 (441 KiB): RAM
I (207) heap_init: At 4087C610 len 00002F54 (11 KiB): RAM
I (212) heap_init: At 50000000 len 00003FE8 (15 KiB): RTCRAM
I (218) spi_flash: detected chip: generic
I (221) spi_flash: flash io: dio
W (224) spi_flash: Detected size(8192k) larger than the size in the binary image header(2048k). Using the size in the binary image header.
I (236) sleep_gpio: Configure to isolate all GPIO pins in sleep state
I (242) sleep_gpio: Enable automatic switching of GPIO sleep configuration
I (249) main_task: Started on CPU0
I (249) main_task: Calling app_main()
W (249) spi_common: GPIO 25 is conflict with others and be overwritten
```
# Breadboard Images

![Image 1](20260405_180806.jpg)
![Image 2](20260405_181155.jpg)
![Image 3](20260405_181137.jpg)
![Image 4](20260405_180829.jpg)

----------------------------------------------------------------------------------------------------------------

| Supported Targets | ESP32 | ESP32-C2 | ESP32-C3 | ESP32-C5 | ESP32-C6 | ESP32-C61 | ESP32-H2 | ESP32-H21 | ESP32-H4 | ESP32-P4 | ESP32-S2 | ESP32-S3 |
| ----------------- | ----- | -------- | -------- | -------- | -------- | --------- | -------- | --------- | -------- | -------- | -------- | -------- |

# SPI Host Driver Example

(See the README.md file in the upper level 'examples' directory for more information about examples.)

This example aims to show how to use SPI Host driver API, like `spi_transaction_t` and spi_device_queue.

If you are looking for code to drive LCDs in general, rather than code that uses the SPI master, that may be a better example to look at as it uses ESP-IDFs built-in LCD support rather than doing all the low-level work itself, which can be found at `examples/peripherals/lcd/tjpgd/`

## How to Use Example

### Hardware Required

* An ESP development board, with SPI LCD

**Connection** :

Depends on boards. The GPIO number used by this example can be changed in `spi_master_example_main.c` No wiring is required on ESP-WROVER-KIT

Especially, please pay attention to the level used to turn on the LCD backlight, some LCD module needs a low level to turn it on, while others take a high level. You can change the backlight level macro LCD_BK_LIGHT_ON_LEVEL in `spi_master_example_main.c`.

### Build and Flash

Run `idf.py -p PORT flash monitor` to build, flash and monitor the project.

(To exit the serial monitor, type ``Ctrl-]``.)

See the [Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/index.html) for full steps to configure and use ESP-IDF to build projects.

## Example Output

On ESP-WROVER-KIT there will be:

```
LCD ID: 00000000
ILI9341 detected.
LCD ILI9341 initialization.
```

At the meantime `ESP32` will be displayed on the connected LCD screen.

## Troubleshooting

For any technical queries, please open an [issue] (https://github.com/espressif/esp-idf/issues) on GitHub. We will get back to you soon.
