---
title: 3D-Möbelplaner
layout: default
permalink: /funktionen/
---

# 3D-Möbelplaner

Plane Möbel und erkunde den eingerichteten Raum direkt im Browser. Beim Start führt dich ein Assistent in das möblierte Beispiel-Arbeitszimmer (4,00 × 3,60 m) oder zu deinem eigenen Raum.

**[3D-Möbelplaner direkt starten](https://luro.github.io/3d-moebelplaner/planer.html)** · [Einstiegsseite auf GitHub Pages](https://luro.github.io/3d-moebelplaner/) · [Funktionsseite](https://luro.github.io/3d-moebelplaner/funktionen/)

## Erste Schritte

1. **Raum wählen oder einrichten:** Öffne den Beispielraum direkt oder gib im Startassistenten die Masse eines rechteckigen Raums ein. Ergänze Türen, Fenster und weitere Einbauten. Wähle anschliessend für deine Möbel die Wand und den Abstand zum Wandanfang. «Zum 3D-Planer» speichert den Raum und öffnet ihn. Gespeicherte Räume kannst du beim nächsten Start wieder öffnen.
2. **Möbel planen:** Öffne den Editor über «Möbel planen». Im Arbeitszimmer kannst du Schränke entlang der Wand verschieben und Masse, Materialien, Fronten und Fächer anpassen. Geräte, Beleuchtung und der Bodenbelag lassen sich ebenfalls konfigurieren.
3. **Raum erkunden:** Ziehe mit der Maus oder einem Finger, um dich umzusehen. Zoome mit dem Mausrad oder zwei Fingern. Mit `W`, `A`, `S` und `D` bewegst du dich im Raum. Im Beispielraum wechseln `1` bis `4` den Standort. `X` und `C` ändern die Blickhöhe. Für einen nicht rechteckigen Grundriss kannst du über «Räume» → «Neuer Raum» einzelne Wandlängen und Winkel definieren.
4. **Entwürfe vergleichen:** «Speichern» aktualisiert die gewählte Variante. Über den Pfeil neben der Schaltfläche speicherst du den Entwurf als neue Variante. Im Arbeitszimmer kannst du Varianten als JSON exportieren und wieder importieren. Über «Ausstattung JSON» kannst du die Möblierung auch per JSON definieren.
5. **Plan ausgeben:** «Drucken» öffnet die Druckansicht mit Grundriss und Möbelliste. Über den Druckdialog des Browsers kannst du sie auch als PDF sichern.

## Voraussetzungen und Speicherung

Für den vollen 3D-Funktionsumfang brauchst du einen aktuellen Browser mit WebGL 2, etwa Chrome oder Edge. Ohne WebGL 2 stehen für das Arbeitszimmer feste 360°-Standorte und eine bearbeitbare Schrägansicht zur Verfügung.

Räume, gespeicherte Varianten und Ansichtseinstellungen bleiben im lokalen Speicher des Browsers. Es gibt keine Anmeldung und keine Synchronisierung. Entwürfe aus der lokalen HTML-Datei erscheinen deshalb nicht automatisch auf GitHub Pages.

Der Planer benötigt keinen Build-Schritt: Lade `planer.html` herunter und öffne die Datei im Browser, um ihn lokal zu verwenden. Prüfe Masse und Öffnungswege vor einer Bestellung oder Fertigung am echten Raum und an den Geräten.
