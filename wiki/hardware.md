# Hardware

### Arduino Uni R3 Board

* Kurzinfo: ATmega328P-Board. 16 MHz. 
* Betriebsspannung: 5 V
* Eingang (empf.): 7–12 V
* Digital I/O: 14 (0–13)
* PWM: 6 (3, 5, 6, 9–11)
* Analog In: 6 (A0–A5)
* DC pro I/O: 20 mA
* 3.3 V-Pin: 50 mA
* Flash: 32 KB (0.5 KB Bootloader)
* SRAM: 2 KB
* EEPROM: 1 KB
* LED\_BUILTIN: 13
* I²C: A4 (SDA), A5 (SCL)
* Größe: 68.6 × 53.4 mm

### Zeus Car Shield

* Kurzinfo: All-in-one Shield für Arduino. Laden, Motoren, Sensoren, RGB, ESP32-CAM.
* Reset: Programm neu starten
* Ladeport: USB-C 5 V/2 A. \~130 min
* Batterie: 6.6–8.4 V, PH2.0-5P. Versorgt Shield + Arduino
* Netzschalter: Ein/Aus
* IR-Empfänger: HS0038B auf Pin 2
* Grayscale: Port + VREF-Poti (Omni-Modul)
* LEDs: Lade-Rot, Power-Grün, Akku-Orange (Level/Charge)
* Ultraschall: Port, Trig/Echo auf Pin 10
* Kamera: Port für ESP32-CAM
* Hindernis: 2× IR-Module, Signale an 74HC165 Q0/Q1
* RGB-Strip: 2 Ports; Pins 12, 13, 11
* Run-Switch: Umschalten für ESP32-CAM-Kommunikation
* Motoren: 4 Gruppen

### ESP32-CAM

* Kurzinfo: ESP32-S mit OV2640, µSD, WLAN/BLE, sehr kompakt.
* Form: DIP-16; 27 × 40.5 × 4.5 mm
* Flash: 32 Mbit
* RAM: 520 KB intern + 8 MB PSRAM
* WLAN: 802.11 b/g/n/e/i
* Bluetooth: 4.2 BR/EDR, BLE
* Schnittstellen: UART, SPI, I²C, PWM
* TF-Karte: bis 4 GB
* I/O-Pins: 9
* UART-Baud: 115200
* Bildformate: JPEG (OV2640), BMP, Grayscale
* Frequenz: 2400–2483.5 MHz
* Verbrauch: 180 mA (ohne Blitz), 310 mA (Blitz max)
* Sleep: Deep 6 mA; Modem \~20 mA; Light \~6.7 mA
* Security: WPA/WPA2/WPA2-Ent./WPS
* Versorgung: 4.75–5.25 V

### Omni Grayscale Board

* Kurzinfo: 8× TCRT5000 im Kreis. Linien/Edge-Detection.
* Pins: VREF (Referenz), Q7 (Seriell out), PL (Parallel-Load, LOW aktiv), CP (Clock), 5 V, GND
* Hinweis: VREF am blauen Poti am Shield einstellen

### Ultrasonic Module (HC-SR04)

* Kurzinfo: Abstand 2–400 cm. Genauigkeit bis 3 mm.
* Pins: VCC 5 V, TRIG, ECHO, GND
* Daten: 16 mA; 40 kHz; Max 500 cm; Min 2 cm
* Trigger: ≥ 10 µs HIGH
* Messprinzip: 8 Zyklen senden, ECHO HIGH = Laufzeit
* Formeln:
  * µs / 58 = cm
  * µs / 148 = inch
  * Distanz = Zeit × 340 m/s / 2

### IR Obstacle Avoidance Module

* Kurzinfo: IR Senden/Empfangen. Low bei Hindernis.
* Pins: GND, + (3.3–5 V), OUT, EN
* EN: LOW aktiv; Jumper = dauerhaft aktiv
* Reichweite: 2–40 cm (weiß weiter, schwarz näher)
* Anti-Interferenz: gut

### 4-fach RGB-LED-Strip (5050)

* Kurzinfo: 4× RGB, gemeinsamer Anode (5 V).
* Pins: +5 V, R, G, B (Kathoden)
* Spannung: 5 V
* Strom: 150 mA je Segment
* Leistung: 1.5 W
* Typ: 5050 RGB, Vollfarbe
* Temp: −15…50 °C
* Maße: Dicke 2 mm; Breite 5.5 mm
* Kabel: ZH1.5-4P, 25 cm, 28 AWG

### 18650 Battery Pack (SunFounder)

* Kurzinfo: 2× 18650, PH2.0-5P, direkt ladbar am Shield.
* Pins: VCC, GND (doppelt), Middle (Balancing)
* Laden: 5 V/2 A (\~130 min)
* Ausgang: 5 V/5 A
* Kapazität: 2× 3.7 V 2000–2200 mAh
* Laufzeit: \~90 min
* Stecker: PH2.0-5P

### TT Motor (1:48)

* Kurzinfo: DC-Getriebemotor. Einfach, ohne Encoder.
* Spannung: 3–6 V
* Leerlaufstrom: 150 mA ±10 %
* Drehzahl: ≥ 90 RPM (3 V); ≥ 200 RPM (6 V)
* Stall-Drehmoment: 0.4 kg·cm (3 V); 0.8 kg·cm (6 V)
* Übersetzung: 1:48
* Maße: 70 × 22.3 × 36.9 mm
* Stecker: XH2.54-2P
* Gewicht: 30.6 g

### Mecanum Wheel

* Kurzinfo: Omni-Rad. Bewegung in alle Richtungen.
* Ausführung: Links/Rechts-Hand spiegelbildlich
* Roller: 9 Stück, 45°
* Durchmesser: 60 mm
* Dicke: 30.62 mm
* Material: Kunststoff + Gummi
