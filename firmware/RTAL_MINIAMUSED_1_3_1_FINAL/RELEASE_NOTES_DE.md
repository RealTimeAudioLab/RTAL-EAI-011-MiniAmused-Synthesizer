# Release Notes – RTAL MiniAmused v1.3.1 (Hardware-Reset-Quellstand)

**Status: Hardware-spezifischer Releasekandidat; ein Compile und Hardwaretest dieses exakten Standes sind nicht durch die Repository-Dateien belegt.** Die Quelldateien tragen zwar die historische Versionskennung `v1.3.1 FINAL`, daraus folgt keine unabhängige Freigabe.

## Funktionsbasis: v1.3.0 FINAL

Der A/B-16-Step-Sequenzer, der Touch-Step-Editor, STEP/LIVE REC, SWING, MIDI Clock, die Markov-ARP-Funktionen und das Preset-V3-Format wurden **mit v1.3.0** eingeführt. MiniAmused bleibt beim bewährten 48-kHz-Synthesizer mit nichtlinearem Ladder-Filter und Stereo-Delay.

## Änderung in v1.3.1: NV3041A Hardware-Reset

- GPIO5 als **Open-Drain-Ausgang**: 50 ms LOW, anschließend 150 ms freigegeben, bevor `sGfx->begin()` aufgerufen wird.
- Erforderlicher Hardwareumbau: **GPIO5 → 220 Ω → RSTI (R10/C35)**, **R25 entfernen**.
- Diagnose am seriellen Port: Präfix `[LCD RESET]`.
- **GPIO5 ist damit nicht mehr frei für die ursprünglich geplante UART-Verbindung von MAIN zu ESP32 #3 in MiniAmused v2.0.** Vorher eine alternative RX-Leitung planen.
- Kein allgemeiner Plug-and-play-Build für unveränderte Platinen.

## SD-Kompatibilität

128 mögliche Slots 000–127; separat ausgelieferte Bibliothek: **127 V2-Factory-Presets**, Slots 000–126. Diese bleiben mit v1.3.x lesbar. Neue Speichervorgänge erzeugen V3 und sind für v1.2.7 nicht rückwärtslesbar. Vorher sichern.

## Prüfstatus

Die bisher belegte Hardware-Referenz ist **v1.3.0 FINAL**. Für den hier enthaltenen v1.3.1-Quellstand liegt im Repository kein eigenständiger Nachweis zu erfolgreicher Kompilierung, Flashen und Betrieb auf umgebauter MiniAmused-Hardware. Eine Release-Asset-URL ist nicht belegt.
