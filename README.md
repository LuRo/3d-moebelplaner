---
title: 3D-Möbelplaner
layout: default
permalink: /funktionen/
---

# 3D-Möbelplaner

Plane Möbel und erkunde den eingerichteten Raum direkt im Browser. Die Einstiegsseite öffnet wahlweise das möblierte Beispiel-Arbeitszimmer (4,00 × 3,60 m) oder den Assistenten für einen eigenen Raum. Über den normalen Planerstart kannst du auch einen gespeicherten Raum öffnen.

**[3D-Möbelplaner direkt starten](https://luro.github.io/3d-moebelplaner/planer.html)** · [Einstiegsseite auf GitHub Pages](https://luro.github.io/3d-moebelplaner/) · [Funktionsseite](https://luro.github.io/3d-moebelplaner/funktionen/)

## Warum gratis?

Ich habe den Planer für mein eigenes Arbeitszimmer gebaut. Weil es ihn sowieso gibt, teile ich ihn mit anderen. Alle Funktionen sind gratis: kein Konto, keine Testphase, kein Abo und keine Bezahlschranke.

## Erste Schritte

1. **Raum wählen oder einrichten:** Öffne den Beispielraum direkt oder gib im Startassistenten die Masse eines rechteckigen Raums und seine vorhandenen Türen und Fenster ein. Der Grundriss aktualisiert sich dabei live. Im nächsten Schritt kannst du Möbel platzieren oder den Raum leer lassen. «Zum 3D-Planer» speichert den Raum und öffnet ihn. Steckdosen, Heizkörper und weitere Details ergänzt du später über «Möbel planen» → «Raummasse und Einbauten bearbeiten» → «Weitere Einbauten und Abstände». Gespeicherte Räume kannst du beim nächsten Start wieder öffnen.
2. **Möbel planen:** Öffne den Editor über «Möbel planen». Im Arbeitszimmer kannst du Schränke entlang der Wand verschieben und Masse, Materialien, Fronten und Fächer anpassen. Geräte, Beleuchtung und der Bodenbelag lassen sich ebenfalls konfigurieren.
3. **Raum erkunden:** Ziehe mit der Maus oder einem Finger, um dich umzusehen. Zoome mit dem Mausrad oder zwei Fingern. Mit `W`, `A`, `S` und `D` bewegst du dich im Raum. Im Beispielraum wechseln `1` bis `4` den Standort. `X` und `C` ändern die Blickhöhe. Für einen nicht rechteckigen Grundriss kannst du über «Räume» → «Neuer Raum» einzelne Wandlängen und Winkel definieren.
4. **Entwürfe vergleichen:** «Speichern» aktualisiert die gewählte Variante. Über den Pfeil neben der Schaltfläche speicherst du den Entwurf als neue Variante. Im Arbeitszimmer kannst du Varianten als JSON exportieren und wieder importieren. Über «Ausstattung JSON» kannst du die Möblierung auch per JSON definieren.
5. **Plan ausgeben:** «Drucken» öffnet die Druckansicht mit Grundriss und Möbelliste. Über den Druckdialog des Browsers kannst du sie auch als PDF sichern.

Bei Türen kannst du unter «Masse und Annahmen» oder im Startassistenten wählen, ob sie in den Raum oder nach aussen öffnen und links oder rechts angeschlagen sind. Links und rechts gelten vom Raum aus gesehen, mit Blick auf die Tür. Der Grundriss zeigt den Schwenkbogen. Nur ein nach innen öffnendes Türblatt beansprucht Platz bei der Möbelplanung.

## Voraussetzungen und Speicherung

Für den vollen 3D-Funktionsumfang brauchst du einen aktuellen Browser mit WebGL 2, etwa Chrome oder Edge. Ohne WebGL 2 stehen für das Arbeitszimmer feste 360°-Standorte und eine bearbeitbare Schrägansicht zur Verfügung.

Deine Planungsdaten gehören dir. Der Planer überträgt keine Grundrisse, Möbel, gespeicherten Varianten oder Einstellungen an einen Server. Gespeichert wird ausschliesslich lokal im verwendeten Browser; es gibt keine Cloud-Sicherung oder Synchronisierung.

Wenn du die Website-Daten löschst, gehen auch die dort gespeicherten Entwürfe verloren. Die Varianten des Beispiel-Arbeitszimmers kannst du als JSON-Datei sichern. Entwürfe aus der lokalen HTML-Datei erscheinen nicht automatisch auf GitHub Pages.

Der Planer benötigt keinen Build-Schritt: Lade `planer.html` herunter und öffne die Datei im Browser, um ihn lokal zu verwenden. Prüfe Masse und Öffnungswege vor einer Bestellung oder Fertigung am echten Raum und an den Geräten.
