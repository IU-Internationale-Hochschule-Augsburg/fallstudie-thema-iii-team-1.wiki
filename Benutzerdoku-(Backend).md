# Backend

## Anforderungen

- Internetfähiges Gerät
- Gängiger Browser mit HTML/CSS-Support (Chrome, Edge, etc)
- Website-URL
- Login-Daten

&nbsp;
## Technologieentscheidungen

- Aufgrund geringer technologischer Erfahrung wurde eine Website-Umgebung gewählt
- Hier können Features schnell ausgetestet werden und es muss lokal nichts installiert werden
- PHP als serverseitige Programmiersprache wurde aufgrund des großen Verbreitungsgrads und der damit vorhandenen Dokumentation / Hilfe gewählt
- Für dynamische Seitenaktualisierung wurde zusätzlich JavaScript mit XML/AJAX genutzt

&nbsp;
## Beschreibung Programmaufbau

- Das Projekt ist in einem gehosteten Webserver umgesetzt und kann über die entsprechenden Unterordner/Dateilinks bedient werden
- Zusätzlich wird eine gehostete Datenbank genutzt, über die mittels PHP MySQL Anfragen zugegriffen wird
- Das Programm ist ein Restaurantreservierungssystem, das von Restaurantmitarbeitern genutzt werden soll, um Tischreservierungen zu verwalten

&nbsp;

### Entity-Relationship-Modell
&nbsp;
![Entity-Relationship-Modell](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-iii-team-1/blob/main/ERM.png)

&nbsp;

### Architekturbild

![Architekturbild](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-iii-team-1/blob/main/MVC.jpg)

&nbsp;

## Datei-Struktur

### View
1. Startseite.php -> Nimmt Buchungen entgegen und zeigt Buchungen zu den Tischen an
2. Reservations.php -> Zeigt alle Buchungen, man kann suchen und editieren
3. LoginScreen.php -> Login Seite
4. Calendar.php -> Zeigt Buchungen nach Tag an
5. Settings.php -> Lässt die Öffnungszeiten anpassen
6. mitarbeiterAnlegen.php -> Erstellen neuer Logins in der Datenbank

### Controller
1. Controller.php -> Nimmt XML HTTP Requests / HTML POST&GET Actions entgegen und führt entsprechende Methoden aus

### Model
1. DatenbankMethoden.php -> Datenbank-Abfragen (Buchungen / Tische)
2. loginMethode.php -> Login Methoden

### Zusätzliche Dateien
1. phpini.php -> Session-Konfiguration
2. config.php -> Auslagerungsdatei Server-Daten

&nbsp;

## Funktionen

* Anmeldung und Registrierung: Benutzer müssen sich authentifizieren, um auf die Funktionen des Systems zugreifen zu können. 

* Startseite: Bietet ein Reservierungsformular sowie eine Übersicht über die verfügbaren Tische und deren aktuelle Reservierungen. 

* Navigationsleiste: Man kann zu einem Kalender Navigieren zu einer Reservation Übersicht und zu den Einstellungen

* Kalender: in dem Kalender kann zum einen zwischen Jahr und Monaten gewechselt werden, wenn man auf ein Datum Drauf klickt öffnet sich ein Info Feld in welchem geordnet nach dem Tag und Tischen die Reservierungen für den ausgewählten Tisch auftauchen

* Reservierungsverwaltung: Erlaubt das Suchen, Anzeigen, Bearbeiten und Löschen von Reservierungen. 

* Einstellungen: Zeigt die Öffnungszeiten des Restaurants an und passt das Reservierungsformular entsprechend an.

&nbsp;

## Admin-Zugriff

### Website

_(gehostet bei https://www.infinityfree.com/)_

| Control Panel | Login E-Mail | Passwort | Websitelink |
| --- | --- | --- | --- |
| https://dash.infinityfree.com/login | florian.sefzik<span>@</span>iu-study.org | if0_36656054 | restaurantreservierung.42web.io |

__Dateien hinterlegen:__ account if0_36656054 -> control panel -> online file manager

Login für control panel, falls benötigt: 

username: if0_36656054
passwort: VnqZ61Gep0W8U

&nbsp;
### Datenbank

_(gehostet bei https://www.freesqldatabase.com/)_

| Link | Server | Database name | Database user | Database password | Port number |
| --- | --- | --- | --- | --- | --- |
| https://www.phpmyadmin.co/index.php | sql11.freesqldatabase.com | sql11700785 | sql11700785 | restaurantteam1backend | 3306 |

Verbindung ist stabiler mit Client-Zugriff über MySQL Workbench https://dev.mysql.com/downloads/workbench/




