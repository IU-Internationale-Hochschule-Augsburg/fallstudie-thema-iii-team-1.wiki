# Backend

## Anforderungen

- Internetfähiges Gerät
- Gängiger Browser mit HTML/CSS-Support (Chrome, Edge, etc)
- Website-URL
- Login-Daten (aktuell nicht erforderlich)


## Technologieentscheidungen

- Aufgrund geringer technologischer Erfahrung wurde eine Website-Umgebung gewählt
- Hier können Features schnell ausgetestet werden und es muss lokal nichts installiert werden
- PHP als serverseitige Programmiersprache wurde aufgrund des großen Verbreitungsgrads und der damit vorhandenen Dokumentation / Hilfe gewählt
- Für dynamische Seitenaktualisierung wurde zusätzlich JavaScript mit XML/AJAX genutzt


## Beschreibung Programmaufbau

- Das Projekt ist in einem gehosteten Webserver umgesetzt und kann über die entsprechenden Unterordner/Dateilinks bedient werden
- Zusätzlich wird eine gehostete Datenbank genutzt, über die mittels PHP MySQL Anfragen zugegriffen wird
- Das Programm ist ein Restaurantreservierungssystem, das von Restaurantmitarbeitern genutzt werden soll, um Tischreservierungen zu verwalten


## Funktionen

- Login-Funktion
- Buchungen erstellen / suchen / bearbeiten / löschen
- Zeiten anzeigen, an denen die Tische belegt sind / Kalenderfunktion
- Alle Buchungen anzeigen


## Admin-Zugriff
!andere Datei einfügen


## Datei-Struktur

### View
1. Startseite.php -> Nimmt Buchungen entgegen und zeigt Buchungen zu den Tischen an
2. Reservations.php -> Zeigt alle Buchungen, man kann suchen und editieren
3. LoginScreen.php -> Login Seite
4. Calendar.php -> Zeigt Buchungen nach Tag an
5. Settings.php -> Lässt die Öffnungszeiten anpassen

### Controller
1. Controller.php -> Nimmt XML HTTP Requests / HTML POST Actions entgegen und führt entsprechende Methoden aus

### Model
1. DatenbankMethoden.php -> Datenbank-Abfragen (Buchungen / Tische)
2. loginMethode.php -> Login Methoden




