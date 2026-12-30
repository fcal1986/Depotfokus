# Regeln für KIs an Depotfokus

Was die App kann und wie sie arbeitet, steht in `README.md` und `docs/`.

## Daten: jede Angabe nur einmal, verbunden über Schlüssel (Fabrizio, 30.12.2026)

Voraussetzung für jede Entwicklung, geprüft **vor** dem Bauen. Depotfokus hat keine Datenbank; die Regel gilt für die Dateien
in `data/` und für die Daten im Browser genauso. Kommt eine Datenbank dazu, wird sie relational aufgebaut: Fremdschlüssel,
Verknüpfungstabellen, eindeutige Werte und Prüfungen in der Datenbank.

- **Eine Angabe, ein Ort.** Alles andere verweist mit einem festen Schlüssel darauf, statt sie zu kopieren.
- **Vor einer neuen Datei, einem neuen Feld oder einer neuen Eingabe:** Gibt es die Angabe schon, oder lässt sie sich
  berechnen? Dann anzeigen, nicht noch einmal speichern oder abfragen.
- **Eine Kopie nur mit Absicht:** ein Stand, der sich später nicht ändern darf (z. B. ein Szenario-Stand der Woche), Rohdaten
  aus einem Abruf oder gemessene Geschwindigkeit. Grund und Quelle stehen dabei.
- **Im Zweifel Fabrizio fragen, bevor gebaut wird:** was doppelt wäre, zwei oder drei Wege mit Beispiel, eine Empfehlung.
