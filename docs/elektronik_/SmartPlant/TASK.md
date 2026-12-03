---
hide:   
  - navigation
  - toc
---

# Semesterprojekt Systemtechnik: Smart Plant Monitor mit ESP32

## Projektaufgabe
Im Rahmen dieses Semesterprojekts entwickelst Du ein intelligentes Pflanzenüberwachungssystem auf Basis des **ESP32**. Ziel ist die kontinuierliche Erfassung, Analyse und Verbesserung der Lichtversorgung einer Zimmerpflanze.

Das System erfasst Umweltdaten, wertet diese aus, visualisiert die Ergebnisse lokal und über eine Weboberfläche und kann automatisch Maßnahmen zur Verbesserung der Wachstumsbedingungen durchführen.

Das Projekt verbindet die Bereiche **Elektronik, Sensorik, Mikrocontrollertechnik, Systemintegration, Netzwerktechnik und Webentwicklung**.

Das System muss die aktuelle Beleuchtung erfassen, speichern und bewerten. Zusätzlich soll die Beleuchtung bei Bedarf durch eine steuerbare Pflanzenlampe verbessert werden.

Dabei soll das System aus mehreren Funktionsbereichen bestehen. Du kannst Umfang und Schwierigkeitsgrad durch die Auswahl zusätzlicher Anforderungen selbst bestimmen.

## Ziele

- Sensoren und Aktoren in ein Gesamtsystem zu integrieren
- Messwerte zu erfassen, auszuwerten und zu speichern
- Displays anzusteuern
- Webserver-Anwendungen auf dem ESP32 zu entwickeln
- Daten grafisch darzustellen
- Automatisierungen umzusetzen
- Hard- und Softwarekomponenten zu einem Gesamtsystem zu verbinden
- technische Dokumentationen und Schaltpläne zu erstellen

### Aufgabe Grundkompetenz

Diese Funktionen müssen von jeder Gruppe umgesetzt werden.

#### Teil 1 – Sensorik

- Erfasse die Umgebungshelligkeit mit einem Lux-Sensor (z. B. BH1750).
- Führe in einem frei wählbaren Zeitintervall Messungen durch.
- Speichere die Messwerte zur späteren Auswertung.

#### Teil 2 – Lokale Anzeige

Auf einem OLED- oder TFT-Display müssen mindestens folgende Informationen angezeigt werden:

- aktuelle Helligkeit in Lux
- Tagesdurchschnitt
- Tagesmaximum
- ausgewählte Pflanzenart
- aktueller Status

#### Teil 3 – Datenauswertung

Das System muss:

- Messwerte speichern
- Tagesdurchschnitt berechnen
- Tagesmaximum bestimmen
- die tägliche Beleuchtung aufsummieren
- die Beleuchtung mit den Anforderungen verschiedener Pflanzen vergleichen

Beispielsweise:

| Pflanzenart | Empfohlene Beleuchtung |
| ----------- | ---------------------- |
| Kaktus      | > 15.000 Lux           |
| Aloe Vera   | > 10.000 Lux           |
| Orchidee    | 5.000 – 10.000 Lux     |
| Efeutute    | 2.000 – 5.000 Lux      |
| Farn        | 1.000 – 3.000 Lux      |

#### Teil 4 – Standortbewertung

Das System soll den Pflanzenstandort bewerten:

| Status | Bedeutung         |
| ------ | ----------------- |
| Grün   | ausreichend Licht |
| Gelb   | Grenzbereich      |
| Rot    | zu wenig Licht    |

Die Bewertung muss über:

- Display
- LED-Anzeige
- Weboberfläche

sichtbar gemacht werden.

#### Teil 5 – Weboberfläche

Der ESP32 soll eine Weboberfläche bereitstellen.

Folgende Informationen müssen dargestellt werden:

- aktuelle Helligkeit
- Tagesdurchschnitt
- Tagesmaximum
- Pflanzenart
- Status der Beleuchtung
- Status der Pflanzenlampe

Zusätzlich muss ein Diagramm mit dem Helligkeitsverlauf dargestellt werden.

#### Teil 6 – Automatische Pflanzenbeleuchtung

Über ein Relais soll eine Pflanzenlampe (muss nicht angeschlossen werden) geschaltet werden.

Das System soll:

- die Pflanzenlampe automatisch einschalten
- die Pflanzenlampe automatisch ausschalten
- den Betriebszustand anzeigen

### Aufgabe Erweiterte Kompetenz

Zusätzlich zur Grundaufgabe wählst Du weitere Funktionen aus dem folgenden Anforderungskatalog aus. Dadurch kannst Du den Umfang und die Schwierigkeit Deines Projekts selbst gestalten.

------

#### Kategorie 1: Erweiterte Sensorik

**W1: Temperaturmessung**

- Temperatur erfassen
- Anzeige auf Display und Weboberfläche

#### Kategorie 2 – Datenspeicherung

**W2: CSV-Export**

- Messwerte im CSV-Format bereitstellen
- Download über die Weboberfläche ermöglichen
- Speicherung von Datum, Uhrzeit und Messwerten

**W3: Upload auf einen Server**

- Messdaten regelmäßig an einen Server übertragen
- Daten mittels HTTP-Request oder REST-API senden
- Erfolgreiche Übertragung protokollieren

**W4: Langzeitstatistik**

- Tages-, Wochen- und Monatsdurchschnitte berechnen
- Historische Messwerte grafisch darstellen
- Trends der Beleuchtung erkennen

#### Kategorie 3 – Automatisierung

**W5: Zeitsteuerung für Pflanzenlampe**

- Tages- und Nachtbetrieb berücksichtigen

**W6: Intelligente Regelung**

- Anpassung der Schaltschwellen an Pflanzenart oder historische Werte

#### Kategorie 4 – Kommunikation

**W7: Home-Assistant-Anbindung**

- Integration in Home Assistant

**W8: Benachrichtigungen**

- Telegram, E-Mail oder Push-Nachrichten

#### Kategorie 5 – Benutzeroberfläche

**W13: Dashboard mit mehreren Diagrammen**

- Tages-, Wochen- und Monatsansicht

**W9: Verwaltung mehrerer Pflanzen**

- mehrere Pflanzenprofile anlegen

**W15: Benutzerverwaltung**

- Login für die Weboberfläche

#### Kategorie 6 – Energie und Analyse

**W10: Energieverbrauch erfassen**

- Lampenlaufzeit messen
- Stromverbrauch berechnen

**W11: Kostenberechnung**

- monatliche Stromkosten berechnen

#### Kategorie 7 – Einbindung von Fremddiensten

**W12: Wetterdaten mit OpenWeather einbinden**

- Registriere einen kostenlosen Account bei **OpenWeather**.
- Rufe aktuelle Wetterdaten über die OpenWeather-API ab.
- Verarbeite die empfangenen JSON-Daten auf dem ESP32.
- Nutze die kombinierten Daten für eine intelligentere Bewertung des Pflanzenstandorts und die Steuerung der Pflanzenlampe.

### Auswahlübersicht 

Wähle mindestens **3 Wahlaufgaben** aus.

| Nr.  | Kategorie           | Anforderung                                                 | Auswahl |
| ---- | ------------------- | ----------------------------------------------------------- | ------- |
| W1   | Erweiterte Sensorik | Temperaturmessung                                           | ☐       |
| W2   | Datenspeicherung    | CSV-Export der Messdaten                                    | ☐       |
| W3   | Datenspeicherung    | Upload der Messdaten auf einen Server (HTTP/REST)           | ☐       |
| W4   | Datenauswertung     | Langzeitstatistik und Trendanalyse                          | ☐       |
| W5   | Automatisierung     | Zeitsteuerung der Pflanzenlampe                             | ☐       |
| W6   | Automatisierung     | Intelligente Regelung anhand historischer Daten             | ☐       |
| W7   | Kommunikation       | Home-Assistant-Anbindung                                    | ☐       |
| W8   | Kommunikation       | Benachrichtigungen per E-Mail, Telegram oder Push-Nachricht | ☐       |
| W9   | Benutzeroberfläche  | Verwaltung mehrerer Pflanzenprofile                         | ☐       |
| W10  | Energie und Analyse | Energieverbrauch der Pflanzenlampe erfassen                 | ☐       |
| W11  | Energie und Analyse | Stromkosten berechnen                                       | ☐       |
| W12  | Fremddienste        | OpenWeather-Daten integrieren und mit Messdaten kombinieren | ☐       |

## Gruppenarbeit

**Gruppengrösse: 2 Personen**

Beide Gruppenmitglieder müssen aktiv an der Umsetzung des Projekts mitarbeiten. Die Aufgaben sind innerhalb der Gruppe sinnvoll aufzuteilen und in der Dokumentation festzuhalten.

> Gruppenmitlieder sind in der Dokumentation anzugeben.
>
> Eine Abgabe pro Gruppe ist ausreichend.

Jedes Gruppenmitglied muss:

- die Gesamtfunktion des Systems erklären können,
- den eigenen Arbeitsbereich detailliert beschreiben können,
- Änderungen am Projekt dokumentieren,
- aktiv an Tests, Fehlersuche und Inbetriebnahme teilnehmen.

Bei der Projektpräsentation können beide Gruppenmitglieder zu allen Projektteilen befragt werden.

## Abgabe

Für die Bewertung ist eine vollständige Projektdokumentation abzugeben. Ziel der Dokumentation ist es, die Systemarchitektur, den Aufbau und die Funktionsweise des Projekts nachvollziehbar zu beschreiben. Ein fachkundiger Leser soll anhand der Dokumentation verstehen können, wie die einzelnen Komponenten zusammenarbeiten, welche Datenflüsse existieren und wie die technische Umsetzung erfolgt ist.

#### 1. Systemübersicht und Projektbeschreibung

Zu Beginn der Dokumentation ist das Gesamtsystem übersichtlich darzustellen.

Dabei sind insbesondere folgende Fragen zu beantworten:

- Welches Problem löst das Projekt?
- Welche Hauptfunktionen bietet das System?
- Aus welchen Komponenten besteht das System?
- Wie kommunizieren die Komponenten miteinander?

Eine grafische Darstellung der Systemarchitektur (Blockdiagramm, Architekturdiagramm oder ähnliches) ist verpflichtend. Diese Übersicht soll dem Leser einen schnellen Einstieg in das Projekt ermöglichen und als Orientierung für die weiteren Kapitel dienen.

#### 2. Hardwaredokumentation

- Liste aller verwendeten Komponenten
- Schaltplan bzw. Verdrahtungsplan
- Beschreibung des Hardwareaufbaus
- Auswahl und Begründung zentraler Komponenten
- Fotos des fertigen Systems

#### 3. Softwaredokumentation

- Beschreibung der Softwarearchitektur
- Erklärung der wichtigsten Programmteile und Funktionen
- Verwendete Bibliotheken und Frameworks
- Dokumentation relevanter Konfigurationen

Der vollständige Quellcode ist als Bestandteil der Abgabe beizulegen.

#### 4. Dienste- und Serverkonzept

- Netzwerkaufbau
- Kommunikationsprotokolle
- Verwendete Serverdienste
- Datenfluss zwischen den Komponenten
- Schnittstellen zwischen Hard- und Software
- Grafische Darstellung der Kommunikationsbeziehungen

Der Weg der Daten durch das System muss nachvollziehbar beschrieben werden.

#### 5. Funktionsnachweis

Die korrekte Funktion des Systems ist durch geeignete Nachweise zu belegen:

- Screenshots
- Messwerte
- Testprotokolle
- Fotos der Anwendung

> Bilder, Schaltpläne, Diagramme und Screenshots dienen nicht nur der Veranschaulichung, sondern sind ein wesentlicher Bestandteil einer technischen Dokumentation. Sie erhöhen die Nachvollziehbarkeit und helfen dabei, Aufbau, Konfiguration, Datenfluss und Funktionsweise des Systems verständlich darzustellen.
>
> Die Dokumentation soll ausreichend visuelle Elemente enthalten, sodass ein Leser die Umsetzung möglichst vollständig nachvollziehen kann, auch ohne das Projekt selbst vorgeführt zu bekommen. Rein textliche Beschreibungen sind insbesondere bei Aufbau, Vernetzung und Systemarchitektur häufig nicht ausreichend.

Alle Abbildungen sind zu nummerieren, aussagekräftig zu beschriften und im Text zu erläutern.

#### 6. Reflexion

Kurze persönliche Reflexion über:

- erreichte Projektziele
- aufgetretene Herausforderungen
- gefundene Lösungen
- mögliche Erweiterungen oder Verbesserungen

#### 7. Quellenangaben

Alle verwendeten Quellen sind vollständig anzugeben. Dazu zählen insbesondere:

- Webseiten
- Datenblätter
- Fachliteratur
- Videos und Tutorials
- KI-Prompts (z. B. Copilot, ChatGPT)

**Das Projekt vollständig technisch dokumentiert auf Github hochzuladen. Abzugeben hier ist nur der Github Link zum Projekt.**

Die Abgabe muss mindestens folgende Dateien enthalten:

- Dokumentation als PDF oder md
- Vollständiger Quellcode (.ino)
- Schaltplan
- Komponentenliste
- Architektur- bzw. Netzwerkdiagramme
- Verwendete Konfigurationsdateien
- Fotos vom Projekt
- Ergänzende Bilder oder Testunterlagen

Die Dateien sind strukturiert in einem ZIP File auf Moodle abzugeben.

**Die Dokumentation soll präzise, technisch korrekt und so aufgebaut sein, dass die Systemarchitektur, der Datenfluss, die Umsetzung und die Funktionsweise des Projekts klar nachvollzogen werden können.**

## Bewertung
#### GKÜ (Grundkompetenz überwiegend erfüllt)

Das Projekt beinhaltet:

- [ ] Die wesentlichen Anforderungen der Grundkompetenz wurden umgesetzt.
- [ ] Die Messwerterfassung funktioniert.
- [ ] Sensordaten werden angezeigt und ausgewertet.
- [ ] Eine Weboberfläche ist vorhanden.
- [ ] Die grundlegende Pflanzenbewertung funktioniert.
- [ ] Die Dokumentation weist kleinere Mängel auf, ermöglicht aber die Nachvollziehbarkeit des Projekts.

Die Kernfunktionen des Systems sind vorhanden und größtenteils funktionsfähig. Einzelne Anforderungen können unvollständig umgesetzt oder nur teilweise dokumentiert sein. Das Gesamtsystem ist jedoch grundsätzlich einsatzbereit.

#### GKV (Grundkompetenz vollständig erfüllt)

Zusätzlich zu GKÜ:

- [ ] Sämtliche Pflichtanforderungen wurden vollständig umgesetzt.
- [ ] Alle Teilbereiche arbeiten zuverlässig zusammen.
- [ ] Die Weboberfläche stellt alle geforderten Informationen dar.
- [ ] Die Standortbewertung funktioniert nachvollziehbar.
- [ ] Die Dokumentation ist vollständig und verständlich.
- [ ] Schaltpläne, Testergebnisse und Softwarebeschreibung sind vorhanden.

Das Projekt erfüllt sämtliche Anforderungen der Grundkompetenz. Die verschiedenen Systemkomponenten wurden erfolgreich integriert und dokumentiert.

#### EKÜ (Erweiterte Kompetenz überwiegend erfüllt)

Zusätzlich zu GKV:

- [ ] Mindestens **3 Wahlaufgaben** wurden erfolgreich umgesetzt.
- [ ] Erweiterte Funktionen sind in das Gesamtsystem integriert.
- [ ] Die Software weist eine sinnvolle Struktur auf.
- [ ] Zusätzliche Sensoren, Kommunikationsschnittstellen oder Automatisierungsfunktionen werden genutzt.
- [ ] Die Dokumentation beschreibt die umgesetzten Erweiterungen nachvollziehbar.

Das Projekt geht deutlich über die Grundanforderungen hinaus. Erweiterte Funktionen sind überwiegend vollständig umgesetzt und sinnvoll in das Gesamtsystem eingebunden.

#### EKV (Erweiterte Kompetenz vollständig erfüllt)

Zusätzlich zu EKÜ:

- [ ] Mindestens **5 Wahlaufgaben** wurden erfolgreich umgesetzt.
- [ ] Erweiterte Funktionen arbeiten zuverlässig und fehlerfrei.
- [ ] Externe Dienste, Datenübertragung oder zusätzliche Automatisierungsfunktionen wurden sinnvoll integriert.
- [ ] Das System verarbeitet mehrere Datenquellen und verknüpft diese zu einer intelligenten Entscheidung.
- [ ] Die technische Dokumentation ist vollständig und professionell aufgebaut.
- [ ] Das Projekt zeigt einen hohen Grad an Systemintegration und Eigenständigkeit.

Das Projekt entspricht einem vollständigen IoT-System, bei dem Sensorik, Aktorik, Datenverarbeitung, Benutzeroberfläche und Kommunikationsschnittstellen erfolgreich zusammenarbeiten. Die technische Umsetzung geht deutlich über die Mindestanforderungen hinaus und zeigt ein umfassendes Verständnis der Systemtechnik.

## Quellen

- [fritzing](https://fritzing.org/)
- [tinkercad](https://www.tinkercad.com/)
- [wokwi](https://wokwi.com/)

## Pre-Read Material

{{ list_files_here(path="PreRead-Published") }}

## Attachments

{{ list_files_here(path="Attachments") }}

---

{{ git.short_commit}} {{ git.date.strftime("%b %d, %Y %H:%M:%S")}} by {{ git.author}}

