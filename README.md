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
    <a href="https://github.com">
      <img src="https://shields.io" alt="Komplettes Projekt herunterladen" />
    </a>
    &nbsp;&nbsp;
    <a href="https://githubusercontent.com">
      <img src="https://img.shields.io/badge/Code_herunterladen_(.ino)-111111?style=for-the-badge&logo=arduino&logoColor=white" alt="Code herunterladen" />
    </a>
  </p>

  <p>
    <a href="https://githubusercontent.com">
      <img src="https://shields.io" alt="Legs.STL herunterladen" />
    </a>
    &nbsp;
    <a href="https://githubusercontent.com">
      <img src="https://shields.io" alt="Tornillo.STL herunterladen" />
    </a>
    &nbsp;
    <a href="https://githubusercontent.com">
      <img src="https://shields.io" alt="dose-auf-base-v6-scale.stl herunterladen" />
    </a>
    &nbsp;
    <a href="https://githubusercontent.com">
      <img src="https://shields.io" alt="dose-mit-schraubdeckel-druckfertig-v6-laengsfenster.stl herunterladen" />
    </a>
  </p>

</div>

---

## Überblick

Die **Automatische Hundefuttermaschine** kombiniert ein passgenaues, zylindrisches 3D-Druck-Gehäuse mit einer zuverlässigen Mikrocontroller-Steuerung. Über den oberen Schraubdeckel lässt sich das Trockenfutter leicht nachfüllen, während der **MG966R-Servo** im unteren Bereich die Ausgabe über die vordere Öffnung steuert.

---

## Funktionen

* **Präzise Futterausgabe:** Kräftiger MG966R-Metallgetriebe-Servo bewegt die Ausgabemechanik zuverlässig ohne Blockieren.
* **Smarte Steuerung:** Der **Arduino UNO R4 WiFi** übernimmt Zeitpläne und ermöglicht WLAN- bzw. App-Steuerung (z. B. über Blynk).
* **Praktisches 3D-Design:** Zylindrischer Vorratsbehälter mit Schraubgewinde oben und integriertem Sockel für Elektronik und Auswurf.

---

## Hardware & Aufbau

| Komponente | Details | Hinweis |
| :--- | :--- | :--- |
| **Mikrocontroller** | Arduino UNO R4 WiFi | Übernimmt Steuerung & WiFi-Verbindung |
| **Antrieb** | MG966R Servo | Hohes Drehmoment mit Metallgetriebe |
| **Stromversorgung** | Externes 5V–6V Netzteil | Servo **nicht** direkt über den 5V-Pin des Arduinos speisen; GND verbinden |
| **Gehäuse** | 3D-Druck (`.stl`) | Bestehend aus Schraubdeckel, Vorratszylinder & Auswurfsockel |

---

## Downloads & Projektstruktur

Klicke oben auf die Buttons oder lade die Dateien direkt hier herunter:

* **Arduino-Code:** [`code/futtermaschine.ino`](https://githubusercontent.com) *(Hinweis: Datei noch ins Repo hochladen)*
* **3D-Modelle (`.stl`):**
  * [`Legs.STL`](https://githubusercontent.com)
  * [`Tornillo.STL`](https://githubusercontent.com)
  * [`dose-auf-base-v6-scale.stl`](https://githubusercontent.com)
  * [`dose-mit-schraubdeckel-druckfertig-v6-laengsfenster.stl`](https://githubusercontent.com)

---

<div align="center">
  <sub>Automatische Hundefuttermaschine · Arduino R4 WiFi &amp; MG966R</sub>
</div>
