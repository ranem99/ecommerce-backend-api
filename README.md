 Backend E-Commerce API: Erkenntnisse

 Initialisierung des Projekts
- Ein neues Node.js-Projekt mit `npm init` erstellt.
- `src/app.js` als Hauptdatei festgelegt.
- Dev-Dependency: ESLint zur Code-Qualität hinzugefügt.
- Start- und Dev-Skripte definiert (`node src/app.js`, `nodemon src/app.js`).

 Projektstruktur
- `src/config/` → Umgebungs- und Konfigurationsdateien
- `src/controllers/` → Verarbeitet API-Anfragen
- `src/models/` → Datenmodelle
- `src/routes/` → API-Endpunkte
- `src/services/` → Geschäftslogik
- `src/middleware/` → Middleware wie Authentifizierung
- `src/utils/` → Hilfsfunktionen
- `examples/example-product.json` → Beispiel-Daten für Produkte

 Nutzung von JSON-Beispielen
- Produkte werden in separaten JSON-Dateien dokumentiert (`example-product.json`), nicht im `package.json`.
- POST- und GET-Requests können anhand dieser Beispiele gezeigt werden.
- Erleichtert Tests und Dokumentation der API.





 Erkenntnisse
- Separates JSON für Beispiele hilft, die Projektdateien sauber zu halten.
- Gut strukturierte Ordner erleichtern Wartung und spätere Erweiterungen.
- Selbst kleine Projekte profitieren von klaren Regeln für Dateien und Struktur.
