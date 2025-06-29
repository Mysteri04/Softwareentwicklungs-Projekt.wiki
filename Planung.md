Das Programm durchsucht ein gewähltes Verzeichnis rekursiv, berechnet Hashwerte der Dateien und erkennt Duplikate anhand ihres Inhalts.

## **Funktionen:<br>** 
-Auswahl eines Stammverzeichnisses<br>
-Rekursive Durchsuchung aller Unterordner<br>
-Dateivergleich über Hashwerte (SHA-256)<br>
-Strukturierte Anzeige doppelter Dateien<br>
-Möglichkeit zur Löschung oder zum Verschieben von Duplikaten<br>

## **Team & Aufgabenverteilung**<br>
**Person A:**<br>
-Zugriff auf Dateisystem & Verzeichnisstruktur (System.IO)<br>
-Hash-Logik zur Erkennung von Duplikaten (SHA256)<br>
-Datenstrukturen für Vergleich und Speicherung<br><br>

**Person B:**<br>
-Entwicklung der Benutzeroberfläche (mit Windows Forms)<br>
-Einbindung der Dateiauswahl (OpenFileDialog/FolderBrowserDialog)<br>
-Anzeige der Duplikate in einer Listenansicht<br>
(-Optionale Funktionen wie Löschen/Verschieben)<br>
<br>
## **Nötige Bibliotheken(Voraussichtlich):**<br>
-using System;                               // Grundfunktionen<br>
-using System.IO;                            // Datei- und Verzeichnisoperationen<br>
-using System.Collections.Generic;           // Listen, Dictionary, etc.<br>
-using System.Security.Cryptography;         // Für SHA-256 Hashing<br>
-using System.Text;                          // Für Textverarbeitung<br>
-using System.Diagnostics;                   // Für Debugging / Zeitmessung<br>
-using System.Windows.Forms;                 // Windows Forms GUI-Komponenten<br>
-using System.Drawing;                       // GUI-Gestaltung (Farben, Icons, Fonts)