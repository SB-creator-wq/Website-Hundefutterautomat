# Website-Hundefutterautomat

<div align="center">

  <!-- BANNER / BILD -->
  <img src="./Maschine.jpg" alt="Automatische Hundefuttermaschine" width="100%" style="border-radius: 12px;" />

  <br /><br />

  <h1>Automatische Hundefuttermaschine</h1>
  <p>
    <strong>Kompakter, 3D-gedruckter Futterspender mit Arduino UNO R4 WiFi &amp; MG966R Servo</strong>
  </p>

  <!-- BADGES IN SCHWARZ / GRAU / WEISS -->
  <p>
    <img src="https://img.shields.io/badge/Controller-Arduino_UNO_R4_WiFi-111111?style=for-the-badge" alt="Arduino UNO R4 WiFi" />
    <img src="https://img.shields.io/badge/Antrieb-MG966R_Servo-444444?style=for-the-badge" alt="MG966R Servo" />
    <img src="https://img.shields.io/badge/Geh%C3%A4use-3D--Druck_(STL)-eeeeee?style=for-the-badge" alt="3D-Druck STL" />
  </p>

  <br />

  <!-- DOWNLOAD-BUTTONS -->
  <p>
    <a href="./code/futtermaschine.ino">
      <img src="https://img.shields.io/badge/Code_herunterladen_(.ino)-111111?style=for-the-badge&logo=arduino&logoColor=white" alt="Code herunterladen" />
    </a>
    &nbsp;&nbsp;
    <a href="./models/hundefuttermaschine.stl">
      <img src="https://img.shields.io/badge/3D--Modell_herunterladen_(.stl)-e5e7eb?style=for-the-badge" alt="3D-Modell herunterladen" />
    </a>
  </p>

</div>

---

## Überblick

Die **Automatische Hundefuttermaschine** kombiniert ein passgenaues, zylindrisches 3D-Druck-Gehäuse mit einer zuverlässigen Mikrocontroller-Steuerung. Über den oberen Schraubdeckel lässt sich das Trockenfutter leicht nachfüllen, während der **MG966R-Servo** im unteren Bereich die Ausgabe über die vordere Öffnung steuert[cite: 2].

---

## Funktionen

* **Präzise Futterausgabe:** Kräftiger MG966R-Metallgetriebe-Servo bewegt die Ausgabemechanik zuverlässig ohne Blockieren.
* **Smarte Steuerung:** Der **Arduino UNO R4 WiFi** übernimmt Zeitpläne und ermöglicht WLAN- bzw. App-Steuerung (z. B. über Blynk)[cite: 2].
* **Praktisches 3D-Design:** Zylindrischer Vorratsbehälter mit Schraubgewinde oben und integriertem Sockel für Elektronik und Auswurf[cite: 2].

---

## Hardware & Aufbau

| Komponente | Details | Hinweis |
| :--- | :--- | :--- |
| **Mikrocontroller** | Arduino UNO R4 WiFi | Übernimmt Steuerung & WiFi-Verbindung |
| **Antrieb** | MG966R Servo | Hohes Drehmoment mit Metallgetriebe |
| **Stromversorgung** | Externes 5V–6V Netzteil | Servo **nicht** direkt über den 5V-Pin des Arduinos speisen; GND verbinden |
| **Gehäuse** | 3D-Druck (`.stl`) | Bestehend aus Schraubdeckel, Vorratszylinder & Auswurfsockel[cite: 2] |

---

## Downloads & Projektstruktur

Klicke oben auf die Buttons oder lade die Dateien direkt aus den Ordnern herunter:

* **Arduino-Code:** [`code/futtermaschine.ino`](./code/futtermaschine.ino)
* **3D-Modell:** ### Downloads

[![Alles herunterladen (ZIP)](https://shields.io)](https://github.com)

**Einzelne 3D-Druck-Dateien (.STL):**

[![Legs.STL](https://shields.io)](https://githubusercontent.com)
[![Tornillo.STL](https://shields.io)](https://githubusercontent.com)
[![dose-auf-base-v6-scale.stl](https://shields.io)](https://githubusercontent.com)
[![dose-mit-schraubdeckel.stl](https://shields.io)](https://githubusercontent.com)


---

<div align="center">
  <sub>Automatische Hundefuttermaschine · Arduino R4 WiFi &amp; MG966R</sub>
</div>
