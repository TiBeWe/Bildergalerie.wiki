# Wochenbericht

## 06.09.2024

### Tätigkeiten
- **Landing Page erstellt**: Die Grundstruktur und das Layout der Landing Page gestaltet und implementiert. Erste Design-Elemente und eine konsistente Farbgebung ausgewählt.
- **Grundstruktur der Webseite aufgebaut**: Eine solide Basis für die gesamte Seite gelegt, inklusive Dateistruktur, Hauptkomponenten und Navigation.

### Probleme
- **Verlinkung des Headers**: Die Links im Header waren nicht korrekt mit dem Routing verbunden, wodurch es zu Navigationsfehlern kam. Das Problem lag an fehlerhaften Pfaden und Routing-Einstellungen im Projekt.

### Nächste Schritte
- Weitere Seiten erstellen und das grundlegende Layout fortsetzen, um eine einheitliche Benutzeroberfläche sicherzustellen.

---

## 13.09.2024

### Abwesenheit
- **Grund**: Teilnahme an einem OL-Trainingstag (Orientierungslauf).

---

## 20.09.2024

### Abwesenheit
- **Grund**: Orientierungstag für den Militärdienst.

---

## 27.09.2024

### Tätigkeiten
- **Landing-Page-Verlinkung hinzugefügt**: Korrektur der Verlinkungen und Verbindungen für die Landing Page vorgenommen, um eine reibungslose Navigation zu gewährleisten.
- **Grundstruktur der Galerie erstellt**: Erste Ansätze für die Galerie entwickelt, einschließlich Platzhaltern für Bilder und Layout-Tests.
- **Grundstruktur für Video-Seite erstellt**: Einfache Struktur für eine Seite zum Einbinden und Abspielen von Videos aufgebaut.

### Probleme
- **Fehlerhafte Paketverwaltung**: Zunächst wurde versehentlich `pnpm` verwendet, obwohl das Projekt ursprünglich mit `npm` erstellt wurde. Nach der Entfernung der bisherigen `node_modules` und dem Neuaufbau des Projekts mit `pnpm i` funktionierte das Projekt einwandfrei.

### Nächste Schritte
- Weitere Seiten der Website entwickeln.
- Das Design verfeinern und visuelle Konsistenz sicherstellen.
- Animationen hinzufügen, um die Benutzererfahrung zu verbessern.
- Weitere Videos zur Galerie hinzufügen.

---

## 04.10.2024

### Abwesenheit
- **Thema**: Teilnahme am überbetrieblichen Kurs (ÜK) im Bereich Cloud Computing.

---

## 11.10.2024 bis 18.10.2024

### Abwesenheit
- **Ferien**: Erholungsphase und freie Zeit.

---

## 25.10.2024

### Tätigkeiten
- **Deployment auf Vercel durchgeführt**: Die Website auf Vercel bereitgestellt, um zu überprüfen, ob die Bilddateien korrekt geladen werden. Überprüfung der Darstellung und Erreichbarkeit der Bilder auf der Online-Plattform.

### Probleme
- **GitHub-Merge-Konflikte**: Bei der Arbeit an verschiedenen Zweigen kam es zu Merge-Konflikten, die behoben werden mussten, bevor die Änderungen vollständig integriert werden konnten.

### Nächste Schritte
- Weitere Aufgaben gemäß Scrum-Plan abarbeiten.

---

## 01.11.2024

### Tätigkeiten
- **Python-Skript erstellt**: Ein Skript geschrieben, um alle Bilddateien automatisch in eine nummerierte Reihenfolge umzubenennen (von "1" bis zur maximalen Anzahl der Bilder), um eine einheitliche Struktur zu gewährleisten und das Handling zu erleichtern.

### Probleme
- **Software-Installationen und Fehlerbehebung**: Zur Ausführung des Skripts mussten mehrere Pakete installiert werden, was zu zahlreichen Fehlern führte. Nach umfangreicher Fehlersuche und Anpassungen konnten die Probleme schließlich gelöst werden.

### Nächste Schritte
- Ein ähnliches Skript für die automatische Umbenennung von Videos entwickeln.

---

## 08.11.2024

### Tätigkeiten
- **Videos hinzugefügt**: Neue Videos zur Website hinzugefügt und erfolgreich eingebunden.
- **Webseite responsive gemacht**: Die Benutzeroberfläche auf mobilen Geräten und verschiedenen Bildschirmgrößen optimiert, um eine bessere Benutzererfahrung zu gewährleisten.
- **Bilder anders angezeigt**: Die Darstellung der Bilder auf der Webseite angepasst, um eine ansprechendere und funktionale Galerieansicht zu erreichen.

### Probleme
- **Responsive Design Herausforderungen**: Einige Elemente der Seite waren an mobilen Geräten nicht korrekt ausgerichtet. Nach weiteren Anpassungen in den CSS-Stilen wurde das Design für alle Bildschirmgrößen optimiert.
  
### Nächste Schritte
- Weitere Tests auf verschiedenen Geräten durchführen, um die mobile Ansicht weiter zu optimieren.
- Weitere Inhalte und Videos auf die Seite einfügen.
- Performance der Seite auf mobilen Geräten überprüfen und ggf. optimieren.

---

## 15.11.2006

### Tätigkeiten
- **Anpassungen an `index.html` vorgenommen**:  
  - Den Titel der Webseite geändert, um die genaue Funktion der Seite widerzuspiegeln.
  - Das Favicon angepasst, jetzt ein Spanien-Flaggen-Emoji als Symbol oben in der Tab-Leiste angezeigt.
  - Die Meta-Beschreibung in `index.html` angepasst, um die Zielsetzung der Webseite klarer darzustellen.
- **Fehlerbehebung in der Video-Komponente**:  
  - Anpassungen an der Video-Komponente vorgenommen, um sicherzustellen, dass die Videos ohne Verzögerung und Fehlermeldungen korrekt geladen werden.
  - Beim Wechsel der Videos wurden temporäre Fehler mit dem "Video nicht unterstützt"-Problem behoben, indem die Video-Elemente korrekt referenziert und neu geladen werden.
  - Die Video-Komponente so optimiert, dass sie ohne Ladefehler direkt zum nächsten Video wechselt.
- **Ladezustände optimiert**:  
  - Einen Ladeindikator entfernt, der beim Wechseln der Videos kurz erschien. Stattdessen wird das Video direkt gewechselt, ohne dass eine Nachricht angezeigt wird, um die Benutzererfahrung zu verbessern.

### Probleme
- **Video-Komponente nicht korrekt geladen**:  
  Bei jedem Wechsel des Videos erschien ein Fehler ("Kein unterstütztes Video-Format gefunden"), was auf fehlerhafte Referenzen und verzögerte Video-Initialisierungen hinwies. Nach der Anpassung der Video-Komponente und der Vermeidung von Zustand-Änderungen wurde dieses Problem behoben.
- **Fehlende Ladeanzeige**:  
  Zu Beginn des Wechsels zwischen Videos wurde eine Ladeanzeige angezeigt, die den Benutzer irritiert hat. Diese Anzeige wurde entfernt und das Verhalten des Videos so optimiert, dass keine unnötigen Ladehinweise angezeigt werden.

### Nächste Schritte
- **Testen der Änderungen**:  
  Die neuen Funktionen, vor allem die Video-Komponente und das Favicon, auf verschiedenen Geräten testen, um sicherzustellen, dass alles wie erwartet funktioniert.
- **Fehlerfreie Implementierung der weiteren Videos**:  
  Die Video-Komponente weiter verbessern und sicherstellen, dass beim Hinzufügen weiterer Videos keine Fehler auftreten.
- **Performance-Optimierung**:  
  Weitere Optimierungen zur Ladegeschwindigkeit der Videos und der allgemeinen Seite vornehmen.

---

## 22.11.2006

### Tätigkeiten

#### Erstellung und Integration von Animationen
- **Grundlegende Animation-Komponente erstellt**:  
  Eine neue Komponente für Animationen (`Animations.js`) wurde implementiert. Die Struktur beinhaltet Platzhalter für mehrere Animationen, die mit CSS, HTML5 oder Framer Motion realisiert werden können. Erste Elemente wie ein rotierender Kreis und ein Farbverlaufs-Hintergrund wurden integriert.
- **Gradienten-Hintergrundanimation hinzugefügt**:  
  Mithilfe von Tailwind CSS wurde eine Animation für einen sich bewegenden Farbverlauf (`gradientMove`) erstellt. Diese wurde erfolgreich getestet und in die Webseite eingebunden.
- **Framer Motion Animation integriert**:  
  Eine einfache Animation, die die Spanien-Flagge thematisch aufgreift, wurde mit Framer Motion implementiert. Das Ergebnis ist eine sanfte Bewegung, bei der die Flagge leicht rotiert und skaliert, um eine lebendige Interaktivität zu schaffen.

#### Verbesserungen an der Animations-Logik
- **Optimierung der Dateistruktur**:  
  Die Animationen wurden in einer dedizierten Datei organisiert, um die Übersichtlichkeit des Projekts zu gewährleisten. Tailwind-Erweiterungen wurden direkt in der `tailwind.config.js` ergänzt, um Wiederverwendbarkeit zu ermöglichen.
- **Behebung von JSX-Syntax-Fehlern**:  
  Ein Problem mit einem fehlerhaften `xmlns:xlink` Attribut in der SVG-Datei führte zu einem Build-Fehler. Dieses wurde entfernt, da es in React nicht unterstützt wird. Nach der Anpassung konnte die Animation erfolgreich gerendert werden.
- **Fehlerbehebung bei rotierenden Animationen**:  
  Rotierende Animationen, die initial nicht funktionierten, wurden überprüft und durch Anpassungen in der CSS- und Tailwind-Konfiguration aktiviert.

### Probleme

#### JSX-Syntax und SVG-Attribute:
- **Namespace-Fehler**:  
  Das `xmlns:xlink` Attribut in der SVG-Datei verursachte einen Build-Fehler, da JSX keine Namespace-Tags unterstützt. Der Fehler wurde behoben, indem das Attribut entfernt und die SVG angepasst wurde.

#### Animationslogik:
- **Rotierende Animationen funktionierten nicht**:  
  Trotz korrekt implementierter Keyframes wurde eine rotierende Animation nicht ausgeführt. Das Problem wurde durch die Überprüfung der Tailwind-Konfiguration und die Neudefinition der Keyframes gelöst.

#### Installation von Framer Motion:
- **Konflikte mit Abhängigkeiten**:  
  Während der Installation von Framer Motion traten Abhängigkeitsprobleme auf. Diese wurden durch Löschen der `node_modules` und eine erneute Installation mit `pnpm` gelöst.

### Nächste Schritte

- **Erweiterung der Animationen**:  
  Weitere Framer Motion Animationen erstellen, z. B. eine Flamenco-tanzende Figur oder eine sich drehende Paella-Schale, um die spanische Thematik weiter zu betonen.
- **Testen auf mobilen Geräten**:  
  Die Performance der Animationen auf mobilen Geräten und in verschiedenen Browsern prüfen.
- **Komplexere Animationen planen**:  
  Integration von HTML5-Canvas oder SVG-Animationen für interaktivere Inhalte.
