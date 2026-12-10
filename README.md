# Armenisch lernen 🇦🇲

Eine Web-App (PWA) zum Lernen von **Ostarmenisch**, gedacht für 10–20 Minuten am Tag. Sie lässt sich auf iPhone und Android wie eine normale App installieren und funktioniert offline.

## Lernkonzept: Sprechen zuerst

Ziel ist, so schnell wie möglich an Alltagsgesprächen teilzunehmen. Die Schrift kommt erst später, wenn du sie brauchst.

- **Umschrift im Vordergrund:** Statt armenischer Schrift siehst du eine Umschrift wie „Barev“. Die Schrift lässt sich unter Mehr → Armenische Schrift auf „Anzeigen“ oder „Lernen“ stellen.
- **Aktives Sprechen:** Du siehst den deutschen Satz, sagst ihn laut auf Armenisch, deckst die Lösung auf und bewertest dich selbst.
- **Dialoge:** Du hörst, was jemand sagt, und wählst oder sprichst eine passende Antwort.
- **Umgangssprache:** Formen wie „ha/che“ oder „Inch' ka?“ sind enthalten und mit „ugs.“ gekennzeichnet.

## Inhalte

| Stufe | Lektionen | Themen |
|---|---|---|
| 1 – Sofort sprechen | 4 | Überlebenssätze, Begrüßung, Vorstellen, Small Talk |
| 2 – Alltag | 8 | Zu Besuch (Kaffee & Essen), Essen & Trinken, Familie & Kinder, Zahlen, Verabreden & Telefonieren, Zeit, Tagesablauf |
| 3 – Erzählen | 5 | Präsens, Vergangenheit, Zukunft, Meinung, Gesundheit |
| 4 – Vertiefen | 6 | Stadt, Reisen, Adjektive, Plural & Fälle, Nebensätze, Kultur |
| Schrift (optional) | 6 | alle 38 Buchstaben + և |
| Aussprache | 6 Module | Umschrift lesen, Betonung, p/t/k-Reihen, zwei R, kh/gh, versteckter Vokal ə |

Insgesamt sind es rund 460 Lernobjekte, davon 27 Dialoge.

## Funktionen

- **Tagestraining:** Tagesziel 10, 15 oder 20 Minuten. Fällige Wiederholungen werden mit neuen Inhalten gemischt, die Menge passt sich dem Tagesziel an. Dazu kommen Zeitmessung und eine Streak-Anzeige.
- **Wiederholung in Abständen:** Ein Leitner-System mit den Intervallen 1, 2, 4, 8, 16, 32 und 64 Tage.
- **Übungstypen:**
  - Einführungskarte
  - Armenisch → Deutsch und Deutsch → Armenisch
  - Hörverständnis
  - Wörter lesen (Umschrift wählen)
  - Buchstabe → Laut und Laut → Buchstabe
  - Satzbau mit Wortkacheln
  - Aussprache-Übung
- **Aussprache:**
  - Abspielen in normalem und langsamem Tempo 🐢
  - **Laut-für-Laut-Zerlegung:** Jeder Buchstabe wird mit seiner Umschrift angezeigt.
  - **Aufnehmen und vergleichen:** „⇄ Vergleich“ spielt Original und eigene Aufnahme direkt nacheinander ab.
  - Experimentelle Spracherkennung (hy-AM), nur wo der Browser sie anbietet.
- **Audio-Priorität:** ① Muttersprachler-Aufnahmen auf dem Gerät → ② Dateien in `audio/` → ③ armenische Stimme des Geräts.
- **Referenz-Modus:** Eine Muttersprachlerin oder ein Muttersprachler kann jedes Wort direkt in der App einsprechen (Mehr → Referenz-Modus). Die Aufnahmen lassen sich exportieren und auf anderen Geräten importieren.
- Fortschritt sichern und wiederherstellen (JSON), Dunkelmodus, offline nutzbar.

## Bekannte Grenzen

- **Armenische Geräte-Stimme:** Auf vielen Geräten gibt es keine, auf iPhones meistens nicht. Ohne Stimme und ohne Aufnahmen bleibt die App stumm, nur die Laut-für-Laut-Hilfe ist dann verfügbar. Deshalb empfehle ich, die Wörter im Referenz-Modus einsprechen zu lassen.
- **Automatische Bewertung der Aussprache:** Für Armenisch gibt es sie nicht zuverlässig. Die Erkennung ist als „experimentell“ markiert, die eigentliche Rückmeldung entsteht durch den Hörvergleich.
- **Inhalte von KI erstellt:** Sie müssen muttersprachlich geprüft werden, siehe unten.

## Auf dem Handy nutzen

1. Die App muss über **HTTPS** erreichbar sein, z. B. über GitHub Pages:
   - Repository → Settings → Pages → „Deploy from a branch“ wählen.
   - Branch und Ordner `/ (root)` auswählen.
   - Nach etwa einer Minute ist die App unter `https://<user>.github.io/<repo>/` erreichbar.
2. Seite auf dem Handy öffnen:
   - **iPhone (Safari):** Teilen → „Zum Home-Bildschirm“.
   - **Android (Chrome):** Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

Lokal testen: `python3 -m http.server` im Projektordner starten und `http://localhost:8000` öffnen.

## Für die muttersprachliche Prüfung

Alle Inhalte stehen in **`js/content.js`**:

- `am`: armenischer Text
- `de`: deutsche Bedeutung
- `tr`: Umschrift, optional
- `dialogs`: Frage (`q`) und passende Antwort (`a`)

Die Umschrift wird automatisch erzeugt (`translit()` in `js/app.js`). `tr` nur setzen, wenn die automatische Umschrift falsch ist.

Bitte vor allem prüfen:

1. Rechtschreibung und Natürlichkeit der Sätze, einschließlich Position des Fragezeichens ՞.
2. Grammatik-Erklärungen in den `intro`-Texten.
3. Die Wortpaare im Aussprachemodul (`PRONUNCIATION`).

Danach in `sw.js` die `VERSION` erhöhen, damit installierte Apps die Änderungen laden.

### Eigene Audiodateien (optional)

Dateien in `audio/` ablegen und in `audio/manifest.json` eintragen:

```json
{ "Բարև": "barev.mp3", "Շնորհակալություն": "shnorhakalutyun.mp3" }
```

Der Schlüssel muss exakt dem `am`-Text entsprechen.

## Technik

Das ist reines HTML, CSS und JavaScript ohne Build-Schritt und ohne Abhängigkeiten.

- Fortschritt: `localStorage`
- Aufnahmen: IndexedDB
- Offline-Betrieb: Service Worker
