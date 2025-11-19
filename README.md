# 🎮 Auszahlungs-Tracker

Ein moderner Web-Tracker zur Verwaltung von Auszahlungen und Belohnungen für verschiedene Gaming-Aktivitäten.

## ✨ Features

- **5 Kategorien** für verschiedene Aktivitäten:
  - Fort Zancudo (Giveaways)
  - Spray-Logs (Top-Platzierungen)
  - Cland (Drops & Kills)
  - Ammu (Anfahrten)
  - Invite-Auszahlungen

- **Automatische Datenspeicherung** im Browser (localStorage)
- **CSV-Export** für alle Kategorien
- **Echtzeit-Statistiken** für Auszahlungen
- **Responsive Design** für Desktop und Mobile
- **Intuitive Benutzeroberfläche** mit Farbverläufen

## 🚀 Deployment auf Netlify

### Option 1: Drag & Drop
1. Alle Dateien in einen Ordner packen
2. Auf [Netlify](https://app.netlify.com/drop) gehen
3. Ordner per Drag & Drop hochladen

### Option 2: Git Repository
1. Repository auf GitHub erstellen
2. Dateien hochladen
3. Bei Netlify einloggen
4. "New site from Git" wählen
5. Repository verbinden und deployen

### Option 3: Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

## 📋 Dateistruktur

```
.
├── index.html       # Haupt-Anwendung
├── netlify.toml     # Netlify-Konfiguration
└── README.md        # Diese Datei
```

## 💾 Datenspeicherung

Die Anwendung speichert alle Daten lokal im Browser (localStorage). Das bedeutet:
- ✅ Keine Server-Kosten
- ✅ Schnelle Performance
- ✅ Datenschutz (Daten bleiben auf dem Gerät)
- ⚠️ Daten sind gerätespezifisch
- ⚠️ Bei Browser-Cache-Löschung gehen Daten verloren

**Tipp:** Nutze die CSV-Export-Funktion regelmäßig als Backup!

## 🎨 Anpassungen

### Farben ändern
Die Farbverläufe können im `<style>`-Bereich der `index.html` angepasst werden:
```css
background: linear-gradient(135deg, #00f08c 0%, #764ba2 100%);
```

### Neue Kategorien hinzufügen
1. Neuen Tab in der HTML hinzufügen
2. Entsprechende Section mit Formular erstellen
3. JavaScript-Funktionen für die neue Kategorie anpassen

## 📱 Browser-Kompatibilität

- ✅ Chrome/Edge (empfohlen)
- ✅ Firefox
- ✅ Safari
- ✅ Mobile Browser

## 📄 Lizenz

Dieses Projekt steht unter der MIT-Lizenz zur freien Verwendung.

## 🤝 Support

Bei Fragen oder Problemen kannst du ein Issue erstellen oder den Code nach Bedarf anpassen.