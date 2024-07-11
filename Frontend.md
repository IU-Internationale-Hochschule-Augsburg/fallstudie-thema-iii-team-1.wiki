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

* _**Login und Registrierung:**_ Ermöglicht das Einloggen auf die Website sowie das Erstellen eines neuen Accounts, falls noch nicht vorhanden.
* _**Startseite:**_ 
1. Darstellung des Reservierungsformulars, in das Reservierungen eingetragen werden können.
2. Übersicht über die Tische 1-8, die beim Anklicken die aktuellen Reservierungen anzeigen und diese nach dem ausgewählten Datum anpassen.
* _**Kalender:**_ Implementierung eines interaktiven Kalenders zur Datumsauswahl und zur Anzeige der Reservierungen am ausgewählten Datum, geordnet nach Tischen für eine bessere Übersicht.
* _**Reservierungsverwaltung:**_
1. Anzeige aller eingetragenen Reservierungen.
2. Möglichkeit zur Suche nach bestimmten Reservierungen sowie deren Bearbeitung oder Löschung.
* _**Einstellungen:**_ Anpassung der Öffnungszeiten des Restaurants, die dann Einfluss auf die auswählbaren Uhrzeiten im Formular auf der Startseite haben.

**4. Verwendete Technologien im Frontend**
Für die Entwicklung des Frontends des Restaurant Reservierungssystems werden folgende Technologien verwendet:

* HTML/CSS: Grundlage für die Struktur und das Styling der Webseiten.
* JavaScript: Für die Implementierung von interaktiven Funktionen und der Logik im Frontend.

**5. Code-Dokumentation**
Der Frontend-Code ist an wichtigen Stellen ausführlich kommentiert, um die Lesbarkeit und Wartbarkeit zu verbessern. Die Kommentare erklären komplexe Funktionalitäten, Designentscheidungen und Interaktionen mit dem Backend.

**6. Testanleitung (fehlt noch)**
Eine detaillierte Anleitung zum Testen des Frontends wird bereitgestellt. Sie umfasst die Einrichtung einer Testumgebung, die Nutzung von Mock-Daten und die Durchführung von Tests zur Gewährleistung der Funktionalität und Benutzerfreundlichkeit.

**7. Wartung und Beitrag (fehlt noch)**
Informationen zur Wartung des Frontends, zur Versionskontrolle sowie zur Beitragserstellung und -verwaltung für Entwickler werden noch hinzugefügt.