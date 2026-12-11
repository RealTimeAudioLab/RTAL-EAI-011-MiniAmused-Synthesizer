# MiniAmused v1.3.1 – NV3041A Display-Reset (GPIO5)

> **Wichtige Hardwareänderung.** Nicht mit unmodifizierter v1.3.0-Verdrahtung gleichsetzen.

## Änderung aus dem Firmwarequellcode

- `PINS_JC4827W543.h`: `RTAL_LCD_HW_RESET_ENABLE = 1`, `RTAL_LCD_RESET_GPIO = 5`, LOW = 50 ms, RELEASE = 150 ms.
- `Board.cpp`: vor `sGfx->begin()` GPIO5 über `OUTPUT_OPEN_DRAIN` nach LOW, dann Freigabe (kein aktives HIGH).
- Verdrahtung: **GPIO5 → 220 Ω Serienwiderstand → LCD RSTI (R10/C35-Knoten)**; **R25 wird entfernt**. Bestehende Reset-RC-Beschaltung bleibt ansonsten erhalten.

## Prüfung vor dem Flashen

1. Platinenrevision kontrollieren und Reset-Knoten anhand der realen Platine verifizieren; Bauteilbezeichnungen können zwischen Revisionen abweichen.
2. Strom abschalten und die Modifikation nur ausführen, wenn die Anschlussposition zweifelsfrei identifiziert wurde.
3. Aus dem seriellen Monitor `[LCD RESET]`-Meldungen prüfen, danach Display-, Touch- und Audio-Betrieb testen.
4. Keine pauschale Flashgröße aus einer anderen Projektplatine übernehmen; tatsächliche ESP32-S3-Modulbestückung und Partitionen kontrollieren.

## Konflikt mit MiniAmused v2.0

Die frühere UART-Planung MAIN GPIO2 TX / **GPIO5 RX** ↔ ESP32 #3 GPIO39 RX / GPIO40 TX kollidiert mit dem aktiven Display-Reset. **GPIO5 darf nicht gleichzeitig UART-RX sein.** Der UART-Pinplan für den dritten ESP32 muss neu freigegeben werden. MAIN GPIO41 TX/GPIO42 RX zum USB-Host ESP32 #2 bleiben hiervon unberührt.

## Status und Schaltpläne

Die vorhandene PDF unter `schematic/Schaltplan_MiniAmused_V1.0.1.pdf` ist ein **älterer Revisionsstand** und enthält diese Änderung nicht als vollständigen Schaltplan. Die Versionsbezeichnung `v1.3.1 FINAL` im Source ist kein Beleg für einen unabhängigen Hardwaretest. Als bestätigte Baseline gilt v1.3.0 FINAL, soweit dokumentiert.
