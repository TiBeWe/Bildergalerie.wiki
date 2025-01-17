# 📅 Wochenbericht

## 📂 06.09.2024

### 🔨 Tätigkeiten
- **Landing Page erstellt**: 🖥️ Die Grundstruktur und das Layout der Landing Page gestaltet und implementiert. Erste Design-Elemente und eine konsistente Farbgebung ausgewählt.
- **Grundstruktur der Webseite aufgebaut**: 🗰 Eine solide Basis für die gesamte Seite gelegt, inklusive Dateistruktur, Hauptkomponenten und Navigation.

### ⚠️ Probleme
- **Verlinkung des Headers**: 🔗 Die Links im Header waren nicht korrekt mit dem Routing verbunden, wodurch es zu Navigationsfehlern kam. Das Problem lag an fehlerhaften Pfaden und Routing-Einstellungen im Projekt.

### 🏆 Nächste Schritte
- 📃 Weitere Seiten erstellen und das grundlegende Layout fortsetzen, um eine einheitliche Benutzeroberfläche sicherzustellen.

---

## 📂 13.09.2024

### 👯‍♂️ Abwesenheit
- **Grund**: Teilnahme an einem OL-Trainingstag (Orientierungslauf).

---

## 📂 20.09.2024

### 👷 Abwesenheit
- **Grund**: Orientierungstag für den Militärdienst.

---

## 📂 27.09.2024

### 🔨 Tätigkeiten
- **Landing-Page-Verlinkung hinzugefügt**: 🔗 Korrektur der Verlinkungen und Verbindungen für die Landing Page vorgenommen, um eine reibungslose Navigation zu gewährleisten.
- **Grundstruktur der Galerie erstellt**: 🖼️ Erste Ansätze für die Galerie entwickelt, einschließlich Platzhaltern für Bilder und Layout-Tests.
- **Grundstruktur für Video-Seite erstellt**: 📹 Einfache Struktur für eine Seite zum Einbinden und Abspielen von Videos aufgebaut.

### ⚠️ Probleme
- **Fehlerhafte Paketverwaltung**: 📦 Zunächst wurde versehentlich `pnpm` verwendet, obwohl das Projekt ursprünglich mit `npm` erstellt wurde. Nach der Entfernung der bisherigen `node_modules` und dem Neuaufbau des Projekts mit `pnpm i` funktionierte das Projekt einwandfrei.

### 🏆 Nächste Schritte
- Weitere Seiten der Website entwickeln.
- Das Design verfeinern und visuelle Konsistenz sicherstellen.
- Animationen hinzufügen, um die Benutzererfahrung zu verbessern.
- Weitere Videos zur Galerie hinzufügen.

---

## 📂 04.10.2024

### 📚 Abwesenheit
- **Thema**: Teilnahme am überbetrieblichen Kurs (ÜK) im Bereich Cloud Computing.

---

## 📂 11.10.2024 bis 18.10.2024

### 🌴 Abwesenheit
- **Ferien**: Erholungsphase und freie Zeit.

---

## 📂 25.10.2024

### 🔨 Tätigkeiten
- **Deployment auf Vercel durchgeführt**: 🚧 Die Website auf Vercel bereitgestellt, um zu überprüfen, ob die Bilddateien korrekt geladen werden. Überprüfung der Darstellung und Erreichbarkeit der Bilder auf der Online-Plattform.

### ⚠️ Probleme
- **GitHub-Merge-Konflikte**: 🐛 Bei der Arbeit an verschiedenen Zweigen kam es zu Merge-Konflikten, die behoben werden mussten, bevor die Änderungen vollständig integriert werden konnten.

### 🏆 Nächste Schritte
- Weitere Aufgaben gemäß Scrum-Plan abarbeiten.

---

## 📂 01.11.2024

### 🔨 Tätigkeiten
- **Python-Skript erstellt**: 💻 Ein Skript geschrieben, um alle Bilddateien automatisch in eine nummerierte Reihenfolge umzubenennen (von "1" bis zur maximalen Anzahl der Bilder), um eine einheitliche Struktur zu gewährleisten und das Handling zu erleichtern.

### ⚠️ Probleme
- **Software-Installationen und Fehlerbehebung**: 🛠️ Zur Ausführung des Skripts mussten mehrere Pakete installiert werden, was zu zahlreichen Fehlern führte. Nach umfangreicher Fehlersuche und Anpassungen konnten die Probleme schließlich gelöst werden.

### 🏆 Nächste Schritte
- Ein ähnliches Skript für die automatische Umbenennung von Videos entwickeln.

---

## 📂 08.11.2024

### 🔨 Tätigkeiten
- **Videos hinzugefügt**: 📹 Neue Videos zur Website hinzugefügt und erfolgreich eingebunden.
- **Webseite responsive gemacht**: 📲 Die Benutzeroberfläche auf mobilen Geräten und verschiedenen Bildschirmgrößen optimiert, um eine bessere Benutzererfahrung zu gewährleisten.
- **Bilder anders angezeigt**: 🖼️ Die Darstellung der Bilder auf der Webseite angepasst, um eine ansprechendere und funktionale Galerieansicht zu erreichen.

### ⚠️ Probleme
- **Responsive Design Herausforderungen**: 🌐 Einige Elemente der Seite waren an mobilen Geräten nicht korrekt ausgerichtet. Nach weiteren Anpassungen in den CSS-Stilen wurde das Design für alle Bildschirmgrößen optimiert.

### 🏆 Nächste Schritte
- Weitere Tests auf verschiedenen Geräten durchführen, um die mobile Ansicht weiter zu optimieren.
- Weitere Inhalte und Videos auf die Seite einfügen.
- Performance der Seite auf mobilen Geräten überprüfen und ggf. optimieren.

---

## 📂 15.11.2024

### 🔨 Tätigkeiten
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

### ⚠️ Probleme
- **Video-Komponente nicht korrekt geladen**:
  Bei jedem Wechsel des Videos erschien ein Fehler ("Kein unterstütztes Video-Format gefunden"), was auf fehlerhafte Referenzen und verzögerte Video-Initialisierungen hinwies. Nach der Anpassung der Video-Komponente und der Vermeidung von Zustand-Änderungen wurde dieses Problem behoben.
- **Fehlende Ladeanzeige**:
  Zu Beginn des Wechsels zwischen Videos wurde eine Ladeanzeige angezeigt, die den Benutzer irritiert hat. Diese Anzeige wurde entfernt und das Verhalten des Videos so optimiert, dass keine unnötigen Ladehinweise angezeigt werden.

### 🏆 Nächste Schritte
- **Testen der Änderungen**:
  Die neuen Funktionen, vor allem die Video-Komponente und das Favicon, auf verschiedenen Geräten testen, um sicherzustellen, dass alles wie erwartet funktioniert.
- **Fehlerfreie Implementierung der weiteren Videos**:
  Die Video-Komponente weiter verbessern und sicherstellen, dass beim Hinzufügen weiterer Videos keine Fehler auftreten.
- **Performance-Optimierung**:
  Weitere Optimierungen zur Ladegeschwindigkeit der Videos und der allgemeinen Seite vornehmen.

---

## 📂 22.11.2024

### 🔨 Tätigkeiten
- **Erstellung und Integration von Animationen**: 🎨  
  - **Grundlegende Animation-Komponente erstellt**: 🖥️ Eine neue Komponente für Animationen (`Animations.js`) wurde implementiert. Die Struktur beinhaltet Platzhalter für mehrere Animationen, die mit CSS, HTML5 oder Framer Motion realisiert werden können. Erste Elemente wie ein rotierender Kreis und ein Farbverlaufs-Hintergrund wurden integriert.  
  - **Gradienten-Hintergrundanimation hinzugefügt**: 🌈 Mithilfe von Tailwind CSS wurde eine Animation für einen sich bewegenden Farbverlauf (`gradientMove`) erstellt. Diese wurde erfolgreich getestet und in die Webseite eingebunden.  
  - **Framer Motion Animation integriert**: 💨 Eine einfache Animation, die die Spanien-Flagge thematisch aufgreift, wurde mit Framer Motion implementiert. Das Ergebnis ist eine sanfte Bewegung, bei der die Flagge leicht rotiert und skaliert, um eine lebendige Interaktivität zu schaffen.

- **Verbesserungen an der Animations-Logik**: 🔧  
  - **Optimierung der Dateistruktur**: 📁 Die Animationen wurden in einer dedizierten Datei organisiert, um die Übersichtlichkeit des Projekts zu gewährleisten. Tailwind-Erweiterungen wurden direkt in der `tailwind.config.js` ergänzt, um Wiederverwendbarkeit zu ermöglichen.  
  - **Behebung von JSX-Syntax-Fehlern**: 🐛 Ein Problem mit einem fehlerhaften `xmlns:xlink` Attribut in der SVG-Datei führte zu einem Build-Fehler. Dieses wurde entfernt, da es in React nicht unterstützt wird. Nach der Anpassung konnte die Animation erfolgreich gerendert werden.  
  - **Fehlerbehebung bei rotierenden Animationen**: 🔄 Rotierende Animationen, die initial nicht funktionierten, wurden überprüft und durch Anpassungen in der CSS- und Tailwind-Konfiguration aktiviert.

### ⚠️ Probleme
- **JSX-Syntax und SVG-Attribute**: 🛑  
  - **Namespace-Fehler**: 🔗 Das `xmlns:xlink` Attribut in der SVG-Datei verursachte einen Build-Fehler, da JSX keine Namespace-Tags unterstützt. Der Fehler wurde behoben, indem das Attribut entfernt und die SVG angepasst wurde.

- **Animationslogik**: ⚙️  
  - **Rotierende Animationen funktionierten nicht**: 🔄 Trotz korrekt implementierter Keyframes wurde eine rotierende Animation nicht ausgeführt. Das Problem wurde durch die Überprüfung der Tailwind-Konfiguration und die Neudefinition der Keyframes gelöst.

- **Installation von Framer Motion**: ⚠️  
  - **Konflikte mit Abhängigkeiten**: 🔧 Während der Installation von Framer Motion traten Abhängigkeitsprobleme auf. Diese wurden durch Löschen der `node_modules` und eine erneute Installation mit `pnpm` gelöst.

### 🏆 Nächste Schritte
- **Erweiterung der Animationen**: 🎭 Weitere Framer Motion Animationen erstellen, z. B. eine Flamenco-tanzende Figur oder eine sich drehende Paella-Schale, um die spanische Thematik weiter zu betonen.  
- **Testen auf mobilen Geräten**: 📱 Die Performance der Animationen auf mobilen Geräten und in verschiedenen Browsern prüfen.  
- **Komplexere Animationen planen**: 🖼️ Integration von HTML5-Canvas oder SVG-Animationen für interaktivere Inhalte.

---

## 📂 29.11.2024

### 🔨 Tätigkeiten
- **Pre-Loader und Landing-Page-Anpassungen**: ⏳  
  - **Pre-Loader implementiert**: ⌛ Einen Pre-Loader zur Webseite hinzugefügt, um den Ladeprozess der Seite visuell darzustellen. Dies hilft, die Ladezeit zu überbrücken und die Benutzererfahrung zu verbessern. Die Animation des Pre-Loaders wurde mit CSS und Framer Motion realisiert, um eine sanfte Überblendung vom Pre-Loader zur Hauptseite zu gewährleisten.  
  - **Landing-Page Design-Feinabstimmungen**: 🎨 Weiter an der Landing-Page gearbeitet, speziell an der Darstellung der Begrüßungsworte. Die Worte wie "Hello", "Bonjour", "Ciao" wurden in einem dynamischen Halbkreis angeordnet. Die Animation wurde mit Framer Motion umgesetzt, um eine sanfte Bewegung der Texte zu erzielen. Die Wörter bewegen sich in einem sanften Bogen, der sich von unten nach oben erstreckt, um den Besuchern eine interaktive Begrüßung zu bieten.  
  - **Animationen und Benutzererfahrung**: 💻 Weitere Animationen wurden auf der Startseite eingeführt, darunter ein sanfter Fade-in-Effekt für die Begrüßung und ein leichtes Wackeln der Wörter, um die Benutzererfahrung zu verbessern. Der Effekt wurde mit der `motion.div` von Framer Motion realisiert, wodurch das Verhalten der Animationen nach dem Laden der Seite optimiert wurde.

- **Fehlerbehebung**: 🔍  
  - **Problem mit der Animation der Begrüßungsworte**: 📝 Zunächst gab es ein Problem, bei dem die Begrüßungsworte nicht richtig auf dem Bildschirm erschienen und teilweise abgeschnitten waren. Dieses Problem trat aufgrund eines falschen Skalierungsfaktors auf, der beim Rendern der Wörter durch die Animation verwendet wurde. Nachdem die Skalierung in der CSS-Datei angepasst wurde, funktionierte die Animation wie erwartet.  
  - **Pre-Loader-Anzeige**: ⚡ Der Pre-Loader wurde nicht richtig angezeigt, wenn die Seite sehr schnell geladen wurde. Das Problem trat auf, weil der Pre-Loader in einem Container lag, der direkt nach dem Laden der Seite entfernt wurde. Um dies zu beheben, wurde ein Zustand zur Steuerung der Sichtbarkeit des Pre-Loaders hinzugefügt, sodass dieser auch bei schnellen Ladezeiten angezeigt wird.

### ⚠️ Probleme
- **Performance-Probleme mit der Animation**: 🐢  
  Bei der Animation der Begrüßungsworte gab es Leistungsprobleme, wenn die Seite auf älteren Geräten oder bei schwächerer Internetverbindung geladen wurde. Die Worte flogen mit einer höheren Geschwindigkeit als erwartet und verschwanden teilweise außerhalb des sichtbaren Bereichs. Die Geschwindigkeit der Animationen wurde optimiert, indem eine Verzögerung und eine sanftere Übergangszeit eingestellt wurden, um diese Probleme zu beheben.

- **Pre-Loader visuelle Verzögerung**: ⏳  
  Der Pre-Loader hat auf bestimmten Geräten oder bei langsamen Ladegeschwindigkeiten einen sichtbaren Delay gezeigt, bevor er verschwand. Dieses Problem wurde durch Anpassungen in der CSS und das Hinzufügen eines kleinen Übergangs in der `motion.div`-Animation behoben.

### 🏆 Nächste Schritte
- **Optimierung der Ladegeschwindigkeit**: ⚡ Weitere Optimierungen an den Ladezeiten der Seite vornehmen, speziell den Übergang zwischen dem Pre-Loader und der Landing-Page, um sicherzustellen, dass der Pre-Loader auch bei langsameren Verbindungen korrekt und ohne Verzögerung angezeigt wird.  
- **Weitere Animationen hinzufügen**: 🖼️ Weitere interaktive Animationen zur Startseite hinzufügen, wie z.B. ein leichtes Zoomen der Begrüßungsworte beim Hover, um das visuelle Erlebnis zu verbessern.  
- **Testen auf verschiedenen Geräten**: 📱 Um sicherzustellen, dass die Animationen auf verschiedenen Geräten und Bildschirmgrößen gut funktionieren, wird die Seite auf unterschiedlichen mobilen Geräten und Desktops getestet. Insbesondere die Performance auf älteren Geräten muss weiter verbessert werden.  
- **Testen der Animationen in verschiedenen Browsern**: 🌐 Da es zu Inkompatibilitäten bei einigen Animationen in älteren Browsern kam, wird die Funktionalität in verschiedenen Browsern getestet, um sicherzustellen, dass alle Animationen plattformübergreifend gut laufen.

---

## 📂 06.12.2024

### 🔨 Tätigkeiten
- **Arbeiten mit Bildern und responsivem Design**: 🖼️  
  - Heute lag der Fokus auf der Implementierung von Bildern mit abgerundeten Ecken, um das Design der Galerie und der Landing-Page zu verbessern. Dabei wurden sowohl große Bilder als auch Thumbnails angepasst. Die Bilder wurden mithilfe von `object-contain` eingebunden, um ihre Größe zu bewahren und das Seitenverhältnis nicht zu verzerren. Zusätzlich wurde die `rounded-lg`-Klasse verwendet, um abgerundete Ecken zu erzielen, ohne die Bildgröße zu beeinflussen.  
  - Anpassen der Bildgrößen und Container im responsiven Layout, damit die Bilder auf unterschiedlichen Bildschirmgrößen und Auflösungen korrekt angezeigt werden. Hierbei wurde sichergestellt, dass die Bilder auf mobilen Geräten gut sichtbar sind und die Ladezeiten minimiert werden.

- **Anpassung der Navigation und Bildwechsel**: 🔄  
  - Für das responsive Design wurden Buttons für die Navigation zwischen den Bildern hinzugefügt, sodass der Benutzer zwischen den Bildern vor- und zurückspringen kann. Dies wurde sowohl für Desktops als auch für mobile Geräte optimiert.  

### ⚠️ Probleme
- **Bildgrößen und Layout-Anpassung**: 🛠️  
  Beim Hinzufügen der abgerundeten Ecken stieß ich auf das Problem, dass die Bilder in manchen Fällen unsauber angezeigt wurden, da die Größe der Container und die Bildskalierung nicht optimal aufeinander abgestimmt waren. Einige Bilder waren auf kleinen Geräten zu groß, was zu Layout-Problemen führte.  
  - Die Verwendung von `object-contain` war hilfreich, da sie das Seitenverhältnis bewahrt, aber in Kombination mit abgerundeten Ecken und verschiedenen Bildschirmgrößen mussten zusätzliche CSS-Anpassungen vorgenommen werden, um sicherzustellen, dass die Bilder immer optimal in den Container passen.

- **Responsivität auf verschiedenen Geräten**: 📱  
  Es gab Probleme mit der Darstellung der Bilder und deren Anordnung auf kleineren Bildschirmen, besonders bei Thumbnails. Sie wurden nicht immer richtig nebeneinander angezeigt und überlappten teilweise. Dies lag an ungenauen Werten für die Grid-Konfiguration und an einer unzureichenden Anpassung der Bildgrößen für mobile Geräte. Eine detaillierte Anpassung der `max-width`-Werte und der Grid-Layouts hat dieses Problem jedoch behoben.  
  - Beim Testen auf mobilen Geräten war das Bild bei kleinerer Bildschirmgröße oft zu groß oder zu klein, was ebenfalls eine Anpassung der `max-height` und der `object-fit`-Eigenschaften erforderte.

### 🏆 Nächste Schritte
- **Optimierung der Bildgrößen**: 🔍 Weitere Tests durchführen, um sicherzustellen, dass die Bilder in allen Bildschirmgrößen und Auflösungen korrekt dargestellt werden. Insbesondere sollen `max-width` und `max-height` weiterhin flexibel angepasst werden, um die Bilder auf mobilen Geräten und Desktops gleichermaßen gut darzustellen.  
- **Fehlerbehebung bei der Thumbnails-Anordnung**: 🔄 Die Darstellung der Thumbnails auf mobilen Geräten weiter optimieren, um sicherzustellen, dass sie in einem ansprechenden Layout angezeigt werden, ohne dass sie sich überlappen oder unscharf wirken.  
- **Testen auf weiteren Geräten**: 📱 Weitere Tests auf verschiedenen Geräten und Browsern durchführen, um sicherzustellen, dass die responsiven Anpassungen auch auf älteren Geräten und in weniger gängigen Browsern gut funktionieren.  
- **Weitere Anpassungen an der Bildnavigation**: 🔄 Die Bildwechsel-Buttons weiter verfeinern, um eine bessere Benutzererfahrung zu gewährleisten, insbesondere auf mobilen Geräten. Es könnte hilfreich sein, auch die Animationen und Übergänge zu verbessern, um die Navigation zwischen den Bildern flüssiger zu gestalten.

---

## 📂 13.12.2024

### 🔨 Tätigkeiten
- **Footer hinzugefügt und angepasst**: 🦶 Den Footer der Webseite erstellt und mit den wichtigsten Links versehen (Impressum, Datenschutz, Kontakt, Social Media). Die Struktur wurde klar und einfach gehalten, um eine gute Benutzererfahrung zu gewährleisten.
- **Header optimiert**: 🔝 Der Header wurde aktualisiert, um die Navigation klarer und benutzerfreundlicher zu gestalten. Dies beinhaltete die Hinzufügung von Dropdown-Menüs für bestimmte Seiten und das Einfügen eines Logos.
- **GitHub-Integration überprüft**: 🐙 Das GitHub-Repository auf Fehler und nicht synchronisierte Änderungen überprüft. Die Codebasis wurde aktualisiert, und alle Änderungen wurden erfolgreich mit dem Remote-Repository abgeglichen.
- **CSS- und Design-Anpassungen**: 🎨 Kleinere Design-Feinabstimmungen vorgenommen, um das visuelle Erscheinungsbild zu verbessern, wie z.B. Anpassungen der Schriftarten und Button-Stile.

### ⚠️ Probleme
- **Footer-Links nicht korrekt verlinkt**: 🔗 Die Links im Footer funktionierten zunächst nicht richtig, da falsche URLs gesetzt waren. Dies wurde schnell behoben, indem die richtigen Pfade überprüft und die Links neu gesetzt wurden.
- **Fehler beim Deploy auf GitHub Pages**: 🚧 Beim Versuch, die Änderungen auf GitHub Pages zu deployen, gab es Probleme mit der Datei-Struktur. Einige Dateien wurden nicht richtig erkannt. Nach der Bereinigung der Struktur und dem erneuten Commit war das Problem gelöst.
- **CSS-Fehler in der mobilen Ansicht**: 📱 Einige Layout-Fehler traten auf, als die Seite auf mobilen Geräten angezeigt wurde, insbesondere bei der Größe und Anordnung des Headers und Footers. Diese wurden durch weitere Anpassungen im CSS behoben.

### 🏆 Nächste Schritte
- **Responsive Design weiter testen**: 📱 Weitere Tests auf verschiedenen Geräten durchführen, um sicherzustellen, dass der Header und Footer auf allen Bildschirmgrößen korrekt dargestellt werden.
- **Weitere Links und Inhalte im Footer hinzufügen**: 📑 Zusätzliche nützliche Links oder Informationen, wie z.B. rechtliche Hinweise, im Footer ergänzen.
- **Weitere Design-Optimierungen**: 🎨 Weitere Designanpassungen vornehmen, um die Benutzererfahrung weiter zu verbessern, insbesondere hinsichtlich der Lesbarkeit und Benutzerführung.

---
## 📂 20.12.2024

### 🔨 Tätigkeiten
- **Bilder-Upload und -Verarbeitung optimiert**: 🖼️ Die Upload-Funktion für Bilder auf der Webseite wurde verbessert, um die Ladezeiten zu verkürzen und eine bessere Performance zu erzielen. Bilder werden nun automatisch in kleinere Formate konvertiert, um den Ressourcenverbrauch zu minimieren. Zudem wurde ein System zur automatischen Größenanpassung integriert, um die Qualität und das Seitenverhältnis der Bilder zu bewahren.
- **Videos zur Galerie hinzugefügt**: 📹 Neue Videos wurden in die Galerie integriert. Ein player-basierter Ansatz wurde verwendet, um eine benutzerfreundliche und anpassbare Video-Darstellung auf allen Geräten zu ermöglichen. Es wurden mehrere Videoformate implementiert, um die Kompatibilität zu gewährleisten.
- **Navigation optimiert**: 🔄 Die Navigation zwischen verschiedenen Sektionen der Webseite wurde durch das Hinzufügen von "Scroll-to-Top"-Buttons und einem verbesserten Menü für kleinere Bildschirme optimiert. Die Buttons erscheinen jetzt nur, wenn der Nutzer nach unten gescrollt hat, um die Benutzererfahrung zu verbessern.

### ⚠️ Probleme
- **Fehlerhafte Video-Darstellung auf mobilen Geräten**: 📱 Es gab Probleme mit der Darstellung der Videos auf mobilen Geräten, da das Format auf einigen älteren Smartphones nicht korrekt angezeigt wurde. Das Problem wurde durch die Implementierung von fallback-Formaten und einer besseren Autoplay-Logik behoben.
- **Bildgrößenprobleme auf kleineren Geräten**: 📱 Einige Bilder in der Galerie wurden auf kleineren Geräten zu groß angezeigt und überschritten die vorgesehenen Containergrößen. Durch die Anpassung der max-width und max-height Eigenschaften konnte das Problem behoben werden.

### 🏆 Nächste Schritte
- **Optimierung der Video-Performance**: 📹 Weitere Tests durchführen, um sicherzustellen, dass die Videos auf allen Geräten flüssig abspielen, ohne die Ladegeschwindigkeit zu beeinträchtigen.
- **Weitere Tests auf mobilen Geräten**: 📱 Die Darstellung von Bildern und Videos auf mobilen Geräten testen, insbesondere auf älteren Modellen, um sicherzustellen, dass die Seite auf allen Bildschirmgrößen korrekt dargestellt wird.
- **Verfeinerung der Navigation**: 🔄 Weitere Anpassungen vornehmen, um die Benutzererfahrung auf verschiedenen Bildschirmgrößen zu verbessern, insbesondere bei der mobilen Navigation.

---

## 📂 12.01.2025

### 🤒 Abwesenheit
- **Grund**: Krankheitsbedingt abwesend.

---

## 📂 17.01.2025

### 🔨 Tätigkeiten

#### Header-Design verfeinert: 🖌️
- **Anpassungen am Header vorgenommen**, um eine klare und moderne Optik zu gewährleisten:
  - **Logo optimiert**: Ein neues SVG-Logo eingebunden und mit `fill-current` angepasst, um die Farben je nach Design dynamisch steuern zu können.
  - **Navigationsmenü verbessert**: Das Menü wurde mit Dropdown-Animationen versehen, um die Benutzerfreundlichkeit zu steigern. Die Animationen wurden mit *Framer Motion* realisiert.
  - **Sticky-Funktion integriert**: Der Header bleibt nun beim Scrollen am oberen Rand haften und wurde mit einem Schatten versehen, um ihn besser vom restlichen Inhalt abzuheben.

#### Footer erweitert: 🦶
- **Social-Media-Links hinzugefügt**:  
  Icons für LinkedIn, GitHub und Instagram eingebunden, mit Hover-Effekten versehen und visuell harmonisch integriert.
- **Rechtliche Informationen ergänzt**:  
  Impressum und Datenschutz als separate Links eingebaut, die auf entsprechende Seiten verweisen.
- **Mobile Optimierung**:  
  Der Footer wurde für kleinere Geräte angepasst, indem die Icons und Texte neu positioniert wurden, um eine bessere Lesbarkeit zu gewährleisten.

#### GitHub Repository aufgeräumt: 📂
- Überflüssige Branches gelöscht und die Struktur der Hauptbranches überarbeitet.
- **README-Datei aktualisiert**:  
  Neue Anweisungen für das Setup und die Installation des Projekts hinzugefügt.
- **GitHub Actions eingerichtet**:  
  Eine Pipeline hinzugefügt, die automatisch Tests und Linter-Checks bei jedem Push durchführt.

#### Fehlerbehebung bei Bildern: 🖼️
- **Ladeprobleme behoben**:  
  Einige Bilder wurden aufgrund von CORS-Fehlern nicht geladen. Dies wurde durch eine Anpassung der Header-Parameter auf dem Server gelöst.
- **Bildgrößen optimiert**:  
  Alle Bilder wurden mit einem Optimierungstool komprimiert, um die Ladezeiten zu verkürzen.

### ⚠️ Probleme

- **Dropdown-Menü in Safari**: 🌐  
  Die Dropdown-Animationen im Header funktionierten in Safari nicht korrekt. Das Problem wurde behoben, indem ein Workaround für `position: sticky` in Kombination mit `overflow: hidden` implementiert wurde.
- **GitHub Actions Fehler**: 🛠️  
  Beim Einrichten der Pipeline traten Fehler im Linter auf, da ältere JavaScript-Syntax verwendet wurde. Nach der Umstellung auf ES6-kompatiblen Code funktionierte die Pipeline.
- **Bilder auf mobilen Geräten unscharf**: 📱  
  Einige Bilder wurden auf Geräten mit hoher Pixeldichte unscharf dargestellt. Dies wurde durch die Bereitstellung von Retina-optimierten Versionen der Bilder gelöst.

### 🏆 Nächste Schritte

- **SEO-Optimierungen durchführen**: 🕵️‍♀️  
  Meta-Tags und strukturierte Daten einfügen, um die Sichtbarkeit der Seite in Suchmaschinen zu verbessern.
- **Tests auf verschiedenen Geräten und Browsern**: 📱  
  Die Änderungen insbesondere auf Safari und älteren Android-Geräten testen.
- **Weitere Animationen planen**: 🎨  
  Interaktive Animationen für den Footer und die Landing-Page entwickeln.
- **Content erweitern**:  
  Neue Abschnitte auf der Webseite hinzufügen, wie z. B. eine "Über uns"-Seite und eine FAQ-Sektion.
