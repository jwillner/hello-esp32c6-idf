hier ist das lauffähige ESP-IDF „Hello World“ für den ESP32-C6 (Ausgabe auf der Monitor-Konsole).
So erzeugst du das Hello-World direkt per Menü:

Board an die Windows-VM hängen

In VMware: VM → Removable Devices → (dein ESP/JTAG/Serial) → Connect (Disconnect from Host)

In Windows sollte ein COM-Port erscheinen (z. B. COM12).

ESP-IDF Extension vorbereiten (falls noch nicht)

VS Code öffnen → Erweiterungen → Espressif IDF installieren.

Strg+Umschalt+P → ESP-IDF: Configure ESP-IDF Extension ausführen und das Setup durchklicken.

Neues Projekt aus dem Assistenten

Strg+Umschalt+P → ESP-IDF: New Project (manchmal heißt es auch Create project from example).

Template: hello_world (unter examples/get-started/hello_world).

Project name: z. B. hello_esp32c6.

Project location: Ordner wählen.

Target: esp32c6 auswählen.

Port: deinen COM-Port wählen (optional, kann man später setzen).

Generate Project.

Build, Flash, Monitor

Strg+Umschalt+P → ESP-IDF: Build Project.

Strg+Umschalt+P → ESP-IDF: Flash (UART) → COM-Port wählen.

Strg+Umschalt+P → ESP-IDF: Monitor (Beenden mit Strg+]).
Du siehst Ausgaben wie „Hello world!“ plus Chip-Infos.

(optional) GitHub push

cd <dein Projektordner>
git init
git branch -M main
git add .
git commit -m "ESP32-C6 Hello World via ESP-IDF wizard"
git remote add origin https://github.com/DEIN_USERNAME/hello-esp32c6-idf.git
git push -u origin main

Ausgabe:


I (5) boot: ESP-IDF v5.5 2nd stage bootloader
I (6) boot: compile time Aug 28 2025 20:30:48
I (6) boot: chip revision: v0.0
I (7) boot: efuse block revision: v0.0
I (9) boot.esp32c6: SPI Speed      : 80MHz
I (12) boot.esp32c6: SPI Mode       : DIO
I (16) boot.esp32c6: SPI Flash Size : 2MB
I (20) boot: Enabling RNG early entropy source...
I (24) boot: Partition Table:
I (27) boot: ## Label            Usage          Type ST Offset   Length
I (33) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (40) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (46) boot:  2 factory          factory app      00 00 00010000 00100000
I (53) boot: End of partition table
I (56) esp_image: segment 0: paddr=00010020 vaddr=42010020 size=063b8h ( 25528) map
I (69) esp_image: segment 1: paddr=000163e0 vaddr=40800000 size=01c38h (  7224) load
I (73) esp_image: segment 2: paddr=00018020 vaddr=42000020 size=0c048h ( 49224) map
I (162) esp_image: segment 3: paddr=00024070 vaddr=40801c38 size=0871ch ( 34588) load
I (170) esp_image: segment 4: paddr=0002c794 vaddr=4080a360 size=0149ch (  5276) load
I (174) boot: Loaded app from partition at offset 0x10000
I (175) boot: Disabling RNG early entropy source...
I (388) cpu_start: Unicore app
I (396) cpu_start: Pro cpu start user code
I (396) cpu_start: cpu freq: 160000000 Hz
I (397) app_init: Application information:
I (397) app_init: Project name:     hello_esp32c6
I (401) app_init: App version:      1
I (404) app_init: Compile time:     Aug 28 2025 20:29:25
I (409) app_init: ELF file SHA256:  cf8a4a0ce...
I (414) app_init: ESP-IDF:          v5.5
I (417) efuse_init: Min chip rev:     v0.0
I (421) efuse_init: Max chip rev:     v0.99
I (425) efuse_init: Chip rev:         v0.0
I (429) heap_init: Initializing. RAM available for dynamic allocation:
I (435) heap_init: At 4080C6B0 len 0006FF60 (447 KiB): RAM
I (440) heap_init: At 4087C610 len 00002F54 (11 KiB): RAM
I (445) heap_init: At 50000000 len 00003FE8 (15 KiB): RTCRAM
I (451) spi_flash: detected chip: generic
I (455) spi_flash: flash io: dio
W (457) spi_flash: Detected size(4096k) larger than the size in the binary image header(2048k). Using the size in the binary image header.
I (470) sleep_gpio: Configure to isolate all GPIO pins in sleep state
I (476) sleep_gpio: Enable automatic switching of GPIO sleep configuration
I (483) main_task: Started on CPU0
I (483) main_task: Calling app_main()
Hello world!
This is esp32c6 chip with 1 CPU core(s), WiFi/BLE, 802.15.4 (Zigbee/Thread), silicon revision v0.0, 2MB external flash
Minimum free heap size: 474616 bytes
Running for 0 seconds...
Running for 1 seconds...
Running for 2 seconds...
Running for 3 seconds...
Running for 4 seconds...
Running for 5 seconds...
Running for 6 seconds...
Running for 7 seconds...
Running for 8 seconds...
Running for 9 seconds...
Running for 10 seconds...
Running for 11 seconds...
Running for 12 seconds...
Running for 13 seconds...
Running for 14 seconds...
Running for 15 seconds...
Running for 16 seconds...
Running for 17 seconds...
Running for 18 seconds...
Running for 19 seconds...
Running for 20 seconds...
Running for 21 seconds...
