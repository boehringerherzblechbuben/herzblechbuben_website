# Herzblechbuben Website

Website der Band Böhringer Herzblechbuben. Statische Seite, gehostet über GitHub Pages
(öffentliches Repository, eigene Domain). Ziel: modern, professionell, responsiv,
und so schlank, dass jede Datei schnell zu lesen und zu bearbeiten ist.

## Technik
- Reines HTML, CSS und JavaScript. Kein Framework, kein Build-Prozess, kein npm.
- Ein gemeinsames `style.css` für alle Seiten, optional ein kleines `script.js`.
- Bilder in `images/`, Downloads (z. B. PDFs) in `downloads/`.

## Oberste Regel: schlank bleiben
- Nur Code schreiben, der gerade gebraucht wird. Keine Vorlagen, Themes oder
  Baukästen übernehmen, keine "für später" vorbereiteten Klassen.
- Keine externen Bibliotheken (kein jQuery, keine Slider-, Icon- oder
  Animations-Pakete). Was nötig ist, wird mit ein paar Zeilen eigenem Code gelöst.
- Unbenutztes CSS und JS sofort entfernen.
- Neue Datei, Abhängigkeit oder externer Dienst nur nach Rückfrage bei Pascal.
- Lieber eine einfache Lösung als eine clevere.

## Design
- Einspaltiges, gestapeltes Layout, Inhaltsbreite max. 1420px
- Farben: Beige, Taupe, Waldgrün, Dunkelbraun, Grau, als CSS-Variablen
  ganz oben in `style.css` definiert und nur dort geändert
- Eckige Buttons, keine abgerundeten Ecken
- Mobil zuerst denken, alles muss auf dem Handy gut funktionieren

## Recht und Datenschutz (deutsches Recht)
- Impressum nach § 5 DDG, Datenschutzerklärung nach Art. 13 DSGVO.
  Rechtstexte nicht erfinden, sondern von Pascal geprüft einsetzen.
- Schriften lokal hosten, nichts von Google-Servern laden.
- Keine eingebetteten Dienste ohne Rückfrage (z. B. YouTube, Google Maps, Kalender).
- Keine privaten Kontaktdaten außer den Pflichtangaben im Impressum.
- E-Mail-Adressen nie als Klartext-mailto einbauen.
- Kontaktformular über Formspree.

## Bilder
- Vor dem Hochladen auf max. 1600px Breite verkleinern.
- Immer sinnvolle alt-Texte vergeben.

## Arbeitsweise
- Schritt für Schritt vorgehen, Pascal bestätigt jeden Schritt, bevor der nächste kommt.
- Anfängerfreundlich erklären, keine Vorkenntnisse voraussetzen.
- Jeden abgeschlossenen Schritt als eigenen Git-Commit festhalten.
