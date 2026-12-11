# RealTimeAudioLab MiniAmused — Hardware & Schematic

**Firmware: V1.3.1 FINAL · Platform schematic: V1.0.1 · Hardware modification: Rev. 1.0**

[English](#english) · [Deutsch](#deutsch)

> [!IMPORTANT]
> The shared platform schematic is a RTAL development reference, not a fully electrically qualified production or universal build schematic. Read the hardware modification note and the electrical review items below before wiring or powering the hardware.
>
> Der gemeinsame Plattformschaltplan ist eine RTAL-Entwicklungsreferenz, keine vollständig elektrisch qualifizierte Serien- oder allgemeingültige Nachbauschaltung. Vor Verdrahtung und Inbetriebnahme die Hardware-Modifikation und die offenen Prüfpunkte beachten.

## Documents / Dokumente

The following filenames and schematic revisions follow the supplied shared-platform README. Add the three original PDFs to this directory before publishing; the PDF contents have not been independently reviewed for this release.

Die folgenden Dateinamen und Schaltplanrevisionen entsprechen der bereitgestellten Plattform-README. Die drei Original-PDFs vor der Veröffentlichung in diesen Ordner kopieren; ihre Inhalte wurden für dieses Release nicht separat geprüft.

| File / Datei | Content / Inhalt |
| --- | --- |
| [RTAL Schematic V1.0.1 (PDF)](RTAL_Schematic_V1.0.1.pdf) | 2 pages: system wiring, PCM5102A, optional PCM1808, serial MIDI and USB; alternative MIDI input circuits and MIDI output. / 2 Seiten: Systemverdrahtung, Audio, MIDI und USB. |
| [JC4827W543 Hardware Modification — EN (PDF)](RTAL_JC4827W543_HARDWARE_MODIFICATION_EN.pdf) | 6 pages: motivation, reset circuit, board illustrations, GPIO expansion, firmware sequence and acceptance checks. |
| [JC4827W543 Hardware-Modifikation — DE (PDF)](RTAL_JC4827W543_HARDWARE_MODIFICATION_DE.pdf) | 6 Seiten: Fehlerbild, Reset-Schaltung, Platinenansichten, GPIO-Erweiterung, Firmwaresequenz und Abnahme. |

## English

### 1. Platform and schematic scope

MiniAmused uses the modified JC4827W543 ESP32-S3 board with a 480 × 272 NV3041A QSPI display, GT911 capacitive touch, microSD storage and an external PCM5102A I²S stereo DAC. The platform drawing on page 1 shows the module connections, a 220 Ω display-reset link, external MIDI circuitry and native USB MIDI. The optional PCM1808 ADC is a shared-platform extension only; MiniAmused V1.0.0 does not implement audio input. The reference drawing describes two alternative optocoupler-based MIDI input circuits (6N138 and PC900), and a 3.3 V MIDI output circuit. MiniAmused implements MIDI input only; the drawn output circuit is not required. Do not connect both receivers to the same RX pin simultaneously.

### 2. Firmware pin assignment

| Signal | ESP32-S3 GPIO | MiniAmused V1.0.0 |
| --- | --- | --- |
| PCM5102A BCLK | 16 | I²S bit clock |
| PCM5102A LRCK / WS | 15 | I²S word select |
| PCM5102A DIN | 7 | Audio data from ESP32-S3 |
| MIDI IN / UART RX | 17 | 31,250 baud, 8N1; isolated receiver required |
| UART TX (reserved) | 18 | Configured by UART initialization; no MIDI OUT or THRU implemented |
| LCD RSTI | 5 | Via 220 Ω, open-drain |
| LCD CS / CLK / D0–D3 | 45 / 47 / 21, 48, 40, 39 | On-board QSPI, 32 MHz |
| LCD backlight | 1 | On-board |
| GT911 SDA / SCL / INT / RESET | 8 / 4 / 3 / 38 | On-board |
| SD SCK / MISO / MOSI / CS | 12 / 13 / 11 / 10 | On-board SPI, boot attempts at 8 / 4 / 1 MHz |
| GPIO41 / GPIO42 | 41 / 42 | Reserved, not used by MiniAmused FINAL |
| PCM1808 data input / I²S MCLK | — | Not configured (`I2S_GPIO_UNUSED`) |

Firmware reference: [firmware documentation](../firmware/README_EN.md), [Final source tree](../firmware/RTAL_MiniAmused_V1_0_0_FINAL/RTAL_MiniAmused_V1_0_0_FINAL/) and [release ZIP](../release/RTAL_MiniAmused_V1_0_0_FINAL.zip). The relevant files are `PINS_JC4827W543.h`, `Board.cpp`, `RTAL_MiniAmused_V1_0_0_FINAL.ino`, `orbit_release_config.h` and `orbit_usb_brand.h`. Audio: 32 kHz, 256 stereo frames, 32-bit I²S (Philips format); block duration = 8 ms. Build reference: Arduino IDE 2.3.10, Arduino-ESP32 3.3.11, ESP32S3 Dev Module, 240 MHz, 4 MB flash, 8 MB OPI PSRAM, Huge APP.

Native USB MIDI Device IN uses USB-OTG (TinyUSB). The hardware-confirmed reference uses **USB CDC On Boot = Enabled**; the MIDI interface is named **RTAL MiniAmused**, while the underlying USB product/manufacturer may retain core defaults. Keep the working settings. The optional manual USB start path uses CDC On Boot = Disabled, MSC/DFU On Boot = Disabled and `ORB_MANUAL_USB_CDC=1`; it has not been independently confirmed on target hardware. USB MIDI OUT, USB MIDI Host and USB audio are not implemented. `ORB_SERIAL_DEBUG=0` is the release default; use `1` for serial diagnostics.

### 3. Why the JC board was modified

Several RTAL applications showed intermittent display startup failures: coloured stripes, turquoise/black areas or a square with a cross. Audio and MIDI could continue running. Software initialization changes and restarts alone did not reliably resolve the issue. The original passive R10/C35 reset network does not necessarily reset the display controller when the ESP32-S3 restarts. A firmware-controlled reset provides a defined starting condition. The precise internal NV3041A fault state was not measured, but the modification was confirmed working on the development module on 13 November 2026.

**Modification A — required for the MiniAmused reference hardware (enabled by default in firmware):** remove R25 to release GPIO5, connect GPIO5 through 220 Ω to the RSTI junction of R10/C35, and retain R10 (10 kΩ to 3.3 V) and C35 (1 µF to GND). Their nominal charging time constant is 10 ms. The firmware pulls GPIO5 LOW in open-drain mode for 50 ms, releases it for 150 ms, then initializes the display. The release is high impedance; R10 charges C35. Do not confuse this with the ESP32 or GT911 reset. These are RTAL reference timings, not guaranteed limits for every board.

**Modification B — optional expansion:** removal of R20–R23 is intended to free GPIO41/42 for future communication with additional controllers. This is separate from modification A and is not required for MiniAmused's display reset. MiniAmused does not currently use these GPIOs. The board illustrations show locations and intended nets, not proof of actual solder joints.

### 4. Electrical review before construction

The component values below follow the supplied shared-platform description, not new measurements or a fresh inspection of the drawings. Verify against the PDFs and actual components.

| Area | Review requirement |
| --- | --- |
| PCM5102A | Verify the specific breakout's power input, onboard regulator, mode straps and 3.3 V logic compatibility. The drawing shows a 5 V supply input; do not assume every PCM5102A module accepts 5 V. Use a suitable line-level destination. |
| PCM1808 | Optional drawing only; leave disconnected for MiniAmused. Its data input and MCLK are not configured, and the drawing still contains a TBD connection. |
| MIDI IN (6N138) | Page 2 shows pin 8 supplied at 3.3 V, a 470 Ω output pull-up and a 10 kΩ base resistor. Some 6N138 datasheets specify key characteristics at 4.5–5 V, so 3.3 V operation is not universally guaranteed. Check the exact manufacturer's data and verify receiver timing, current and logic levels on the bench. |
| MIDI IN (PC900) | Alternative receiver on page 2. Check exact PC900 variant, pinout against the device datasheet (the drawing's output labels must not be used as a pin-number reference), supply, 220 Ω pull-up, input polarity and signal timing. |
| DIN MIDI isolation | Verify connector pin numbering from the actual connector view, receiver isolation and shield treatment; do not tie the incoming MIDI signal return to local ground across the optocoupler barrier. |
| MIDI OUT (unused extension) | MiniAmused does not send MIDI; leave the output circuit unconnected for the reference build. Page 2 shows 33 Ω on the 3.3 V feed and 10 Ω on the GPIO18 path. These nominal values match the 3.3 V variant of CA-033; they do not prove the direct GPIO driver is compliant. Verify output driver, current, short-circuit tolerance, resistor power ratings and connector pinout. |
| Power | Verify the actual module's USB/external 5 V power path. Do not simultaneously connect power sources until backfeed and current limits are addressed. Never apply 5 V to an ESP32-S3 signal GPIO. |
| Board revisions | Confirm component markings and intended RSTI net on the actual board. Disconnect USB, power and battery before soldering; use ESD precautions. Check for bridges, shorts and damaged pads before power-up. |

### 5. Startup artwork and hardware validation

The embedded 480 × 272 RGB565 artwork resides in flash (`splash.h`) and needs no SD file. `Board::begin()` initializes the LCD, clears it and enables the backlight before the application displays the artwork. The application enforces a minimum splash interval of 1,600 ms; subsequent startup work may extend it. SD is initialized before LCD initialization, with retry frequencies of 8, 4 and 1 MHz. If all attempts fail, the application can start in factory-only mode.

Two V0.9B USB NAME FIX reference boots on 8 December 2026 recorded total startup times of 3,120/3,121 ms and splash intervals of 2,041/2,042 ms. USB Program Change was subsequently confirmed working with V0.9C FIX1 on 9 December 2026. V1.0.0 FINAL retains the board/audio/USB implementation and defaults to quiet diagnostics. Native regression tests passed; the separate hardware confirmation of the Final build with `ORB_SERIAL_DEBUG=0` remains outstanding. These results do not qualify the complete schematic electrically or prove interoperability with all MIDI equipment.

### 6. Acceptance checklist

- [ ] Board revision, module pinouts and power paths checked.
- [ ] R25 removed; reset link and resistor value checked; R10/C35 retained.
- [ ] R20–R23 removal only if needed for expansion.
- [ ] No unintended shorts; power-up with suitable current limitation.
- [ ] Repeated cold boots and warm ESP32 restarts produce a correct display; verify touch.
- [ ] Check I²S audio and DIN/USB MIDI separately; confirm receiver waveform at 31,250 baud and valid 3.3 V GPIO levels.
- [ ] Document component variants, measurements and actual firmware build before calling the full schematic electrically qualified.

## Deutsch

### 1. Plattform und Geltungsbereich

MiniAmused nutzt das modifizierte JC4827W543-Modul mit ESP32-S3, NV3041A-QSPI-Display (480 × 272 Pixel), GT911-Touch, microSD und externem PCM5102A-I²S-Stereo-DAC. Seite 1 des Schaltplans zeigt die Systemverdrahtung, die 220-Ω-Reset-Verbindung, die serielle MIDI-Anbindung und natives USB-MIDI. Der optionale PCM1808-ADC gehört zur gemeinsamen RTAL-Plattform; MiniAmused V1.0.0 unterstützt keinen Audioeingang. Seite 2 zeigt laut Plattformbeschreibung zwei alternative optisch getrennte MIDI-Eingänge (6N138 oder PC900) und einen 3,3-V-MIDI-Ausgang. MiniAmused implementiert ausschließlich MIDI-Empfang; der eingezeichnete Ausgang ist nicht erforderlich. Beide Eingangsvarianten nicht gleichzeitig an RX anschließen.

### 2. Anschlussbelegung der Firmware

| Signal | ESP32-S3 GPIO | MiniAmused V1.0.0 |
| --- | --- | --- |
| PCM5102A BCLK | 16 | I²S-Bittakt |
| PCM5102A LRCK / WS | 15 | I²S-Kanaltakt |
| PCM5102A DIN | 7 | Audiodaten vom ESP32-S3 |
| MIDI IN / UART RX | 17 | 31.250 Baud, 8N1; optisch getrennter Empfänger |
| UART TX (reserviert) | 18 | Durch UART-Initialisierung belegt; kein MIDI OUT oder THRU implementiert |
| LCD RSTI | 5 | Über 220 Ω, Open Drain |
| LCD CS / CLK / D0–D3 | 45 / 47 / 21, 48, 40, 39 | QSPI auf der Platine, 32 MHz |
| LCD-Hintergrundbeleuchtung | 1 | Auf der Platine |
| GT911 SDA / SCL / INT / RESET | 8 / 4 / 3 / 38 | Auf der Platine |
| SD SCK / MISO / MOSI / CS | 12 / 13 / 11 / 10 | SPI auf der Platine, Startversuche mit 8 / 4 / 1 MHz |
| GPIO41 / GPIO42 | 41 / 42 | Reserviert; von MiniAmused FINAL nicht verwendet |
| PCM1808-Dateneingang / I²S-MCLK | — | Nicht konfiguriert (`I2S_GPIO_UNUSED`) |

Quellreferenz: [Firmware-Dokumentation](../firmware/README.md), [Final-Quellcode](../firmware/RTAL_MiniAmused_V1_0_0_FINAL/RTAL_MiniAmused_V1_0_0_FINAL/) und [Release-ZIP](../release/RTAL_MiniAmused_V1_0_0_FINAL.zip). Maßgeblich sind `PINS_JC4827W543.h`, `Board.cpp`, `RTAL_MiniAmused_V1_0_0_FINAL.ino`, `orbit_release_config.h` und `orbit_usb_brand.h`. Audio: 32 kHz, 256 Stereo-Frames, 32-Bit-I²S (Philips-Format); Blockdauer = 8 ms. Referenz-Build: Arduino IDE 2.3.10, Arduino-ESP32 3.3.11, ESP32S3 Dev Module, 240 MHz, 4 MB Flash, 8 MB OPI-PSRAM, Huge APP.

Natives USB-MIDI Device IN nutzt USB-OTG (TinyUSB). Die hardwarebestätigte Referenz arbeitet mit **USB CDC On Boot = Enabled**; der MIDI-Interfacename lautet **RTAL MiniAmused**, während der zugrunde liegende USB-Produkt- und Herstellername generische Core-Bezeichnungen behalten kann. Funktionierende Einstellungen beibehalten. Der optionale manuelle USB-Startpfad verwendet CDC On Boot = Disabled, MSC/DFU On Boot = Disabled und `ORB_MANUAL_USB_CDC=1`; er wurde nicht separat auf Zielhardware bestätigt. Kein USB-MIDI OUT, USB-MIDI Host oder USB-Audio. Release-Standard ist `ORB_SERIAL_DEBUG=0`; für serielle Diagnose auf `1` setzen.

### 3. Warum das JC-Modul modifiziert wurde

Bei mehreren RTAL-Anwendungen traten sporadische Display-Startfehler auf: Farbstreifen, türkise oder schwarze Flächen und ein Quadrat mit einem Kreuz. MIDI und Audio konnten dabei weiter funktionieren. Neustarts und Änderungen der Softwareinitialisierung allein brachten keine zuverlässige Abhilfe. Das ursprüngliche passive RC-Netzwerk R10/C35 setzt den Displaycontroller bei einem Neustart des ESP32-S3 nicht zwingend erneut zurück. Ein von der Firmware kontrollierter Reset schafft einen definierten Ausgangszustand. Der genaue interne Fehlerzustand des NV3041A wurde nicht messtechnisch nachgewiesen; die Funktion des Umbaus am Entwicklungsmodul wurde am 13.11.2026 bestätigt.

**Umbau A — erforderlich für die MiniAmused-Referenzhardware (in der Firmware standardmäßig aktiviert):** R25 entfernen, GPIO5 über 220 Ω mit RSTI am gemeinsamen Knoten R10/C35 verbinden. R10 (10 kΩ nach 3,3 V) und C35 (1 µF nach GND) bleiben bestückt. Die nominelle Ladezeitkonstante beträgt 10 ms. Die Firmware zieht GPIO5 als Open-Drain-Ausgang 50 ms auf LOW, gibt die Leitung anschließend für 150 ms frei und initialisiert erst danach das Display. Bei Freigabe ist der GPIO hochohmig; R10 lädt C35. Dieser Reset ist vom ESP32- und GT911-Reset zu unterscheiden. Die Zeiten sind RTAL-Referenzwerte, keine allgemeine Garantie für alle Platinenrevisionen.

**Umbau B — optionale Erweiterung:** R20–R23 können entfernt werden, um GPIO41/42 für zukünftige Mehrprozessorsysteme freizugeben. Dies ist unabhängig vom Display-Reset; MiniAmused nutzt die beiden GPIOs derzeit nicht. Die annotierten Platinenbilder zeigen Positionen und vorgesehene Netze, keinen Nachweis tatsächlich verlöteter Anschlüsse.

### 4. Offene elektrische Prüfpunkte vor dem Nachbau

Die folgenden Bauteilwerte stammen aus der bereitgestellten Plattformbeschreibung, nicht aus neuen Messungen oder einer erneuten Prüfung der Zeichnungen. Mit den PDFs und den tatsächlichen Bauteilen abgleichen.

| Bereich | Was zu prüfen ist |
| --- | --- |
| PCM5102A | Versorgungseingang, Spannungsregler, Konfigurationsbrücken und 3,3-V-Logik des konkreten Breakout-Moduls prüfen. Der Plan zeigt 5 V am Versorgungseingang; nicht jedes Modul verträgt dort 5 V. Line-Ausgang an geeigneten Eingang anschließen. |
| PCM1808 | Optionale Plattformdarstellung; für MiniAmused nicht anschließen. Dateneingang und MCLK sind nicht konfiguriert, und der Plan enthält einen offenen TBD-Anschluss. |
| MIDI IN (6N138) | Seite 2 zeigt 3,3 V an Pin 8, 470 Ω Pull-up und 10 kΩ Basiswiderstand. Bei manchen Varianten sind wesentliche Daten bei 4,5–5 V spezifiziert. Ein Betrieb mit 3,3 V ist nicht pauschal abgesichert. Exaktes Herstellerdatenblatt, Strom, Pegel und Signalflanken prüfen. |
| MIDI IN (PC900) | Alternative auf Seite 2. Konkrete Variante, Pinbelegung anhand des Datenblatts (die Ausgangsbezeichnungen im Bild sind keine Pinnummernreferenz), Versorgung, 220-Ω-Pull-up, Polarität und Signalzeiten prüfen. |
| DIN-MIDI-Isolation | Steckeransicht, Pinnummerierung, galvanische Trennung und Schirmführung prüfen; eingehenden MIDI-Signalrückleiter nicht über die Optokoppler-Trennstrecke mit lokaler Masse verbinden. |
| MIDI OUT (ungenutzte Erweiterung) | MiniAmused sendet keine MIDI-Daten; die Ausgangsschaltung beim Referenzaufbau unbeschaltet lassen. 33 Ω an der 3,3-V-Zuführung und 10 Ω am GPIO18-Pfad entsprechen den nominellen Werten der 3,3-V-Variante von CA-033. Daraus folgt keine Freigabe des direkten GPIO-Treibers. Treiber, Strom, Kurzschlussfestigkeit, Widerstandsbelastbarkeit und DIN-Pinbelegung prüfen. |
| Versorgung | Strompfad USB/externe 5 V anhand der Platinenrevision klären. Keine gleichzeitige Einspeisung ohne geprüften Rückspeiseschutz und Stromgrenzen. Keine 5 V auf Signal-GPIOs des ESP32-S3. |
| Platinenrevision | Bauteilaufdruck und RSTI-Netz vor dem Umbau verifizieren. USB, externe Versorgung und Akku trennen; ESD-Schutz, Kontrolle auf Lötbrücken, Kurzschlüsse und Pad-Schäden. |

### 5. Startbild und Hardwarebestätigung

Das eingebettete RGB565-Startbild (480 × 272 Pixel) liegt im Flash (`splash.h`) und benötigt keine SD-Datei. `Board::begin()` initialisiert das Display, löscht es und schaltet die Hintergrundbeleuchtung ein, bevor die Anwendung das Startbild anzeigt. Die Anwendung erzwingt eine Mindestanzeigezeit von 1.600 ms; nachfolgende Startarbeiten können diese verlängern. Die SD-Karte wird vor dem Display initialisiert, mit Startversuchen bei 8, 4 und 1 MHz. Schlagen alle Versuche fehl, kann die Anwendung im FACTORY-only-Modus starten.

Zwei Referenzstarts der V0.9B USB NAME FIX am 08.12.2026 ergaben Gesamtstartzeiten von 3.120/3.121 ms und Startbildintervalle von 2.041/2.042 ms. USB Program Change wurde anschließend mit V0.9C FIX1 am 09.12.2026 als funktionierend bestätigt. V1.0.0 FINAL übernimmt die Board-, Audio- und USB-Implementierung und startet standardmäßig ohne eigene Diagnoseausgaben. Die nativen Regressionstests sind bestanden; eine separate Hardwarebestätigung des Final-Builds mit `ORB_SERIAL_DEBUG=0` steht noch aus. Daraus folgt keine elektrische Qualifikation des vollständigen Schaltplans oder Interoperabilität mit allen MIDI-Geräten.

### 6. Empfohlene Abnahme

- [ ] Platinenrevision, Modul-Pinbelegung und Versorgungswege überprüft.
- [ ] R25 entfernt, Reset-Verbindung und Widerstand geprüft, R10/C35 erhalten.
- [ ] R20–R23 nur bei benötigter Erweiterung entfernt.
- [ ] Keine unbeabsichtigten Kurzschlüsse; Inbetriebnahme mit geeigneter Strombegrenzung.
- [ ] Wiederholte Kalt- und Warmstarts mit korrektem Display; Touch prüfen.
- [ ] I²S-Audio, DIN- und USB-MIDI separat prüfen; MIDI-RX-Signal bei 31.250 Baud und gültige 3,3-V-Pegel kontrollieren.
- [ ] Bauteilvarianten, Messergebnisse und Firmware-Build dokumentieren, bevor der vollständige Schaltplan als elektrisch qualifiziert bezeichnet wird.

## Reference sources / Referenzen

- The three local PDFs listed above (filenames from the supplied platform README; PDFs to be added) / die drei oben aufgeführten lokalen PDFs (Dateinamen aus der Plattform-README; PDFs noch zu ergänzen).
- MiniAmused V1.0.0 FINAL source, pin definitions and board initialization / Firmware-Quellcode.
- [MIDI Association — 5 Pin DIN Electrical Specs (CA-033)](https://midi.org/5-pin-din-electrical-specs).
- [Toshiba 6N138/6N139 datasheet](https://toshiba.semicon-storage.com/info/6N138_datasheet_en_20190610.pdf?did=16805&prodName=6N138) — example only; check actual part manufacturer / Beispiel, konkreten Hersteller prüfen.

## Status, credits and rights / Status, Herkunft und Rechte

The three PDF files are to be supplied separately and should retain their original revision and contents. This README adds MiniAmused-specific scope and open electrical review items; it does not change the schematic, qualify new hardware or claim MIDI compliance. The firmware remains V1.0.0 FINAL and is released under GNU General Public License v3.0 (see [LICENSE](../LICENSE)). The shared JC hardware modification is documented independently of the synthesizer. Rights to board/module illustrations and any third-party schematic excerpts must be confirmed before public redistribution; attribution is not a substitute for permission. No new asset license is granted by this README.

Die drei PDFs werden separat bereitgestellt und sollen ihre ursprüngliche Revision und ihren Inhalt behalten. Diese README ergänzt den MiniAmused-spezifischen Geltungsbereich und offene elektrische Prüfpunkte. Sie ändert den Schaltplan nicht, ersetzt keine Messungen und behauptet keine MIDI-Konformitätsfreigabe. Die Firmware bleibt V1.0.0 FINAL und steht unter der GNU General Public License v3.0 (siehe [LICENSE](../LICENSE)). Die gemeinsame JC-Modifikation ist projektübergreifend dokumentiert. Weitergaberechte an Modulbildern und gegebenenfalls übernommenen Schaltungsausschnitten sind vor öffentlicher Verbreitung zu klären; Quellenangaben ersetzen keine Erlaubnis. Diese README vergibt keine neue Asset-Lizenz.

For build instructions and further information, see the [firmware documentation](../firmware/README_EN.md) and [German firmware documentation](../firmware/README.md). See also the [documentation index](../docs/README.md) and [project credits](../CREDITS.md).

Weitere Informationen und Build-Einstellungen: [Firmware-Dokumentation DE](../firmware/README.md) und [Firmware-Dokumentation EN](../firmware/README_EN.md). Siehe auch [Dokumentationsübersicht](../docs/README.md) und [Danksagung](../CREDITS.md).

**RealTimeAudioLab · 2026 · Embedded Audio Engineering**
