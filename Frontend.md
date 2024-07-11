## Definition of Done

Die Definition of Done (DoD) beschreibt die Kriterien, die erfüllt sein müssen, damit eine Entwicklungsaufgabe als abgeschlossen betrachtet werden kann. Im Kontext des Restaurant Reservierungssystems umfasst die DoD die folgenden Punkte:

### **1. Code und Funktionale Anforderungen:**

* Alle Codeänderungen sind implementiert und getestet.
* Die Funktionen und Features entsprechen den Spezifikationen und Anforderungen, die in den User Stories definiert sind.
* Die Benutzeroberfläche ist intuitiv und erfüllt die Designrichtlinien des Systems.

### **2. Unit Testing und Testabdeckung:**

* Für neue Funktionen und Änderungen wurden Unit Tests geschrieben.
* Die Unit Tests sind erfolgreich durchgelaufen und decken alle kritischen Pfade und Randfälle ab.
* Die Testabdeckung liegt bei mindestens 80% für den Code.

### **3. Code Review:**

* Der Code wurde von mindestens einem anderen Entwickler durchgesehen und genehmigt.
* Feedback aus dem Code Review wurde berücksichtigt und erforderliche Änderungen wurden vorgenommen.

### **4. Integrationstests:**

* Die Integration der neuen Funktionen und Änderungen mit dem bestehenden System wurde erfolgreich getestet.
* Alle Schnittstellen und Interaktionen zwischen Frontend und Backend funktionieren wie erwartet.

### **5. Dokumentation:**

* Die Entwicklerdokumentation wurde aktualisiert, einschließlich der Code-Kommentare, Readme-Dateien und technischen Spezifikationen.
* Alle relevanten Änderungen und neuen Funktionen sind in der Dokumentation dokumentiert und erklärt.

### **6. Performance und Skalierbarkeit:**

* Die Leistung der Anwendung wurde überprüft und entspricht den definierten Leistungsstandards.
* Die Anwendung ist skalierbar und kann bei Bedarf zusätzliche Lasten bewältigen.

### **7. Security:**

* Sicherheitsüberprüfungen wurden durchgeführt und alle Sicherheitslücken oder potenziellen Risiken wurden behoben.
* Zugriffskontrollen und Datenschutzrichtlinien werden eingehalten.

## Doku

**1. Einleitung**
Diese Entwicklerdokumentation richtet sich speziell an Entwickler, die am Frontend des Restaurant Reservierungssystems arbeiten möchten. Das Frontend ist verantwortlich für die Benutzeroberfläche der Anwendung, einschließlich der visuellen Darstellung und Interaktion mit den Benutzern.

**2. Voraussetzungen**
Um am Frontend des Restaurant Reservierungssystems zu arbeiten, müssen folgende Voraussetzungen erfüllt sein:

* Ein funktionierender Computer mit einem beliebigen Betriebssystem.
* Zugang zum Webbrowser zur Anmeldung bei Infinity Free (https://www.infinityfree.com/) mit den bereitgestellten Login-Daten.

![image](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-iii-team-1/assets/166111909/fc0ad086-9b4f-4a61-b743-2848975fe8f4)

* Grundlegende Kenntnisse in HTML, CSS und JavaScript.

**3. Architektur und Aufgabenbereiche des Frontends**
Das Frontend des Restaurant Reservierungssystems umfasst folgende Aufgabenbereiche:

* Benutzeroberfläche: Entwurf und Implementierung der grafischen Benutzeroberfläche.
* Interaktive Elemente: Erstellung von Formularen, Navigationselementen und Tabellen zur Anzeige von Reservierungen und Tischen.
* Integration mit Backend: Kommunikation mit dem Backend, um Daten aus der Datenbank abzurufen und anzuzeigen. Implementierung der Logik.

**Funktionale Aspekte (Stand 11.07.2024):**

* _**Login und Registrierung:**_ http://restaurantreservierung.42web.io/Test/Testcode%20HTML/LoginScreen.php / http://restaurantreservierung.42web.io/Test/Testcode%20HTML/mitarbeiterAnlegen.php
1. Ermöglicht das Einloggen auf die Website sowie das Erstellen eines neuen Accounts, falls noch nicht vorhanden.
* _**Startseite:**_ http://restaurantreservierung.42web.io/Test/Testcode%20HTML/Startseite.php
1. Darstellung des Reservierungsformulars, in das Reservierungen eingetragen werden können.
2. Übersicht über die Tische 1-8, die beim Anklicken die aktuellen Reservierungen anzeigen und diese nach dem ausgewählten Datum anpassen.
* _**Kalender:**_ http://restaurantreservierung.42web.io/Test/Testcode%20HTML/Calendar.php
1. Implementierung eines interaktiven Kalenders zur Datumsauswahl und zur Anzeige der Reservierungen am ausgewählten Datum, geordnet nach Tischen für eine bessere Übersicht.
* _**Reservierungsverwaltung:**_ http://restaurantreservierung.42web.io/Test/Testcode%20HTML/Reservations.php
1. Anzeige aller eingetragenen Reservierungen.
2. Möglichkeit zur Suche nach bestimmten Reservierungen sowie deren Bearbeitung oder Löschung.
* _**Einstellungen:**_ http://restaurantreservierung.42web.io/Test/Testcode%20HTML/Settings.php
1. Anpassung der Öffnungszeiten des Restaurants, die dann Einfluss auf die auswählbaren Uhrzeiten im Formular auf der Startseite haben.

**4. Verwendete Programmiersprachen im Frontend**
Für die Entwicklung des Frontends des Restaurant Reservierungssystems werden folgende Programmiersprachen verwendet:

* HTML/CSS: Grundlage für die Struktur und das Styling der Webseiten.

* JavaScript: Für die Implementierung von interaktiven Funktionen und der "Logik" im Frontend.

**5. Code-Dokumentation**
Der Frontend-Code ist an wichtigen Stellen kommentiert, um die Lesbarkeit und Wartbarkeit zu verbessern.

### 6. Testanleitung

Für eine reibungslose Interaktion mit dem Restaurant Reservierungssystem sind die Qualität und die Stabilität der Software entscheidend. Deshalb wurde eine angemessene Teststrategie entwickelt. Im Folgenden beschreibt die Testanleitung die Methoden und Vorgehensweisen, für die Prüfung des Reservierungssystems.

#### 6.1 Erstellung von Testdaten

Für realistische Bedingungen werden folgende Testdaten erstellt:
* **Reservierungsdaten**: Verschiedene Reservierungsfälle, einschließlich normaler Reservierungen, Doppelbuchungen, Stornierungen und Änderungen.
* **Benutzerdaten**: Testprofile für alle Benutzer, um die Funktionalitäten entsprechend zu überprüfen.
* **Öffnungszeiten**: Testdaten für normale Öffnungszeiten.

#### 6.2 Durchführung der Tests

##### 6.2.1 Funktionale Tests

Um die grundlegenden Funktionen der Anwendung zu gewährleisten, werden folgende Tests durchgeführt:

**1. Anmeldung und Registrierung**
- **Testfall 1**: Anmeldung mit korrekten Benutzerdaten.
  - **Erwartetes Ergebnis**: Benutzer wird erfolgreich angemeldet und auf die Startseite weitergeleitet.
- **Testfall 2**: Anmeldung mit inkorrekten Benutzerdaten.
  - **Erwartetes Ergebnis**: Fehlermeldung wird angezeigt.
- **Testfall 3**: Registrierung eines neuen Benutzers mit validen Daten.
  - **Erwartetes Ergebnis**: Benutzer wird erfolgreich registriert und kann sich anmelden.
- **Testfall 4**: Registrierung eines neuen Benutzers mit invaliden Daten.
  - **Erwartetes Ergebnis**: Fehlermeldung wird angezeigt.

**2. Reservierungserstellung**
- **Testfall 1**: Erstellen einer Reservierung mit gültigen Daten.
  - **Erwartetes Ergebnis**: Reservierung wird erfolgreich erstellt und in der Übersicht angezeigt.
- **Testfall 2**: Erstellen einer Reservierung mit ungültigen oder fehlenden Daten.
  - **Erwartetes Ergebnis**: Fehlermeldung wird angezeigt.

**3. Reservierungsverwaltung**
- **Testfall 1**: Bearbeiten einer bestehenden Reservierung.
  - **Erwartetes Ergebnis**: Änderungen werden erfolgreich gespeichert und aktualisiert angezeigt.
- **Testfall 2**: Löschen einer Reservierung.
  - **Erwartetes Ergebnis**: Reservierung wird erfolgreich gelöscht und nicht mehr in der Übersicht angezeigt.

**4. Kalenderfunktion**
- **Testfall 1**: Navigieren zu verschiedenen Tagen und Anzeigen der entsprechenden Reservierungen.
  - **Erwartetes Ergebnis**: Reservierungen für die ausgewählten Tage werden korrekt angezeigt.

##### 6.2.2 Usability-Tests

Tests, um die Benutzerfreundlichkeit und Effizienz zu bewerten.

**1. Benutzeroberfläche**
- **Testfall 1**: Bewertung der Benutzeroberfläche hinsichtlich Übersichtlichkeit, intuitiver Bedienung und Designkonsistenz.
  - **Erwartetes Ergebnis**: Benutzeroberfläche ist übersichtlich, intuitiv bedienbar und konsistent gestaltet.

**2. Fehler- und Erfolgsmeldungen**
- **Testfall 1**: Auslösen von Fehlern (z.B. durch ungültige Eingaben) und Überprüfung der Fehlermeldungen.
  - **Erwartetes Ergebnis**: Fehlermeldungen sind verständlich und hilfreich.
- **Testfall 2**: Ausführen korrekter Aktionen und Überprüfung der Erfolgsmeldungen.
  - **Erwartetes Ergebnis**: Erfolgsmeldungen werden bei korrekten Aktionen angezeigt.

##### 6.2.3 Integrationstests

Diese Tests überprüfen das Zusammenspiel der verschiedenen Komponenten des Systems.

**1. Frontend-Backend-Kommunikation**
- **Testfall 1**: Senden einer Reservierungsanfrage vom Frontend an das Backend und Überprüfung der erfolgreichen Speicherung in der Datenbank.
  - **Erwartetes Ergebnis**: Reservierungsdaten werden korrekt in der Datenbank gespeichert.
- **Testfall 2**: Abrufen von Reservierungsdaten aus der Datenbank und korrekte Anzeige im Frontend.
  - **Erwartetes Ergebnis**: Reservierungsdaten werden korrekt im Frontend angezeigt.

**2. Benutzerberechtigungen**
- **Testfall 1**: Anmeldung mit verschiedenen Benutzerrollen.
  - **Erwartetes Ergebnis**: Alle Benutzer können sich anmelden und alle Funktionen uneingeschränkt nutzen.
- **Testfall 2**: Sicherstellen, dass unautorisierte Benutzer keinen Zugang haben.
  - **Erwartetes Ergebnis**: Unautorisierte Benutzer erhalten keinen Zugriff auf das System.

#### 6.3 Ergebnisdokumentation

Die Testergebnisse von jedem Testdurchlauf werden in einem detaillierten Bericht dokumentiert, der folgende Informationen enthält:
- **Beschreibung der Testfälle**: Detaillierte Beschreibung jedes Testfalls, einschließlich der Ergebnisse.
- **Fehlerberichte**: Beschreibung der gefundenen Fehler im Detail (ggf. beilegen von Screenshots).
- **Handlungsempfehlungen**: Vorschläge zur Behebung der gefundenen Fehler und zur Verbesserung der Anwendung.

#### 6.4 Korrekturmaßnahmen und Retests

Nach der Fehlerbehebung werden die jeweiligen Funktionen getestet, um sicherzustellen, dass die Korrekturen erfolgreich waren und keine neuen Fehler eingeführt wurden. Bei Behebung der Fehler werden die Ergebnisse dem Team mitgeteilt.