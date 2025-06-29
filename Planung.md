# Projektübersicht: Duplikaterkennung mit C#

## Ziel des Projekts

Dieses Programm durchsucht ein vom Benutzer gewähltes Verzeichnis rekursiv, berechnet Hashwerte aller enthaltenen Dateien und erkennt Duplikate anhand ihres Inhalts.  
Ziel ist es, redundante Dateien zuverlässig zu identifizieren und dem Nutzer die Möglichkeit zu geben, diese zu löschen oder zu verschieben.

---

## Hauptfunktionen

- Auswahl eines Stammverzeichnisses
- Rekursive Durchsuchung aller Unterordner
- Dateivergleich über Hashwerte (SHA-256)
- Strukturierte Anzeige gefundener Duplikate
- Optionale Verwaltung (Löschen oder Verschieben) der Duplikate

---

## Team und Aufgabenverteilung

**Person A**

- Zugriff auf Dateisystem & Verzeichnisstruktur (`System.IO`)
- Hash-Logik zur Erkennung von Duplikaten (`SHA256`)
- Datenstrukturen für Vergleich und Speicherung

**Person B**

- Entwicklung der Benutzeroberfläche (Windows Forms)
- Dateiauswahl mit `FolderBrowserDialog`
- Anzeige der Duplikate in einer Listenansicht
- Optional: Lösch-/Verschiebefunktionen

---

## Verwendete Bibliotheken (voraussichtlich)

```csharp
using System;                          // Grundfunktionen
using System.IO;                       // Datei- und Verzeichnisoperationen
using System.Collections.Generic;      // Listen, Dictionary etc.
using System.Security.Cryptography;    // SHA-256 Hashing
using System.Text;                     // Textverarbeitung
using System.Diagnostics;              // Debugging / Zeitmessung
using System.Windows.Forms;            // GUI-Komponenten
using System.Drawing;                  // Farben, Icons, Fonts

---

# Verwendete Technologien

- **Programmiersprache:** C#
- **Framework:** .NET (Windows Desktop App)
- **Benutzeroberfläche:** Windows Forms
- **Hashverfahren:** SHA-256 (`System.Security.Cryptography`)
- **IDE:** Visual Studio 2022
