# Windkanal 2D

Eine einzelne HTML-Datei (`index.html`) mit einer 2D-Windkanal-Simulation für Videos im
Format 9:16 (Instagram Reels, TikTok, YouTube Shorts). Läuft lokal in Chrome, ohne Server,
Installation oder Internetverbindung.

## Starten

1. `index.html` per Doppelklick in **Google Chrome** (oder Edge) öffnen.
2. Voraussetzung: Hardwarebeschleunigung ist aktiv (WebGL2 mit Float-Texturen).
   Erscheint eine Fehlermeldung, unter `chrome://settings/system` die Option
   „Grafikbeschleunigung verwenden, wenn verfügbar“ einschalten und Chrome neu starten.

Beim Start steht ein Beispielauto im Windkanal; der Wind weht von links nach rechts.

## Objekte

- **Hinzufügen:** PNG mit transparentem Hintergrund über „Datei wählen“, per Drag & Drop
  auf die Seite oder mit Strg+V aus der Zwischenablage. Mehrere Objekte gleichzeitig sind möglich.
  Dazu gibt es Beispielformen (Sportwagen, Zylinder, Quadrat, Tragflügel, Stromlinienkörper, Platte, Keil).
- **Transparente Pixel = Luft, alle anderen = festes Hindernis.** Als Grenze gilt 50 % Deckkraft,
  damit geglättete Kanten und weiche Schatten die Form nicht verfälschen. Vollständig
  eingeschlossene transparente Flächen (z. B. Fenster) werden als fest behandelt, denn dort
  käme ohnehin keine Luft hinein.
- **Bearbeiten in der Vorschau:** Objekt ziehen = verschieben · Eckgriffe = skalieren ·
  runder Griff = drehen (mit Shift in 15°-Schritten) · Mausrad = Größe (Shift + Mausrad = drehen).
- **Im Panel:** Position, Größe und Drehung als Regler, außerdem Spiegeln, Zentrieren, Duplizieren und
  Löschen. „Breite/Tiefe (m)“ legt die Tiefe für die Bezugsfläche fest (Standard: gleich der Stirnhöhe).
- **Boden:** Optional ein Boden mit mitlaufendem Rollband, z. B. für Autos.

## Darstellung

Umschaltbar: **Rauch** (Rauchlinien einfarbig, im Regenbogen oder nach Geschwindigkeit eingefärbt, optional gepulst), **Partikel** (Stromlinien-Spuren),
**Geschwindigkeit**, **Wirbelstärke** und **Druck**. Unter Rauch und Partikeln lässt sich ein
Feld (z. B. Wirbelstärke) halbtransparent einblenden. Die Objekte können als Originalbild oder als Silhouette erscheinen.

## Messwerte

Die Tabelle „Messwerte“ zeigt live für jedes Objekt den **cw-Wert**, den **Luftwiderstand** (N)
und den **Auftrieb** (N).

- cw = Widerstand / (½ · ρ · v² · A), Bezugsfläche A = Stirnhöhe × Breite/Tiefe.
  Der Maßstab ergibt sich aus „Bildbreite entspricht … m“ (Simulation erweitert, Standard 8 m).
- Nach dem Start, nach Änderungen an einem Objekt oder nach einem Neustart steht dort kurz „…“,
  bis sich die Strömung eingeschwungen hat.
- **Wichtig:** Es ist eine 2D-Simulation, also ein unendlich langer Querschnitt bei deutlich kleinerer
  Reynolds-Zahl als in echt. Die Werte sind physikalisch plausible **Schätzungen**: Reihenfolge und
  Größenordnung stimmen (Stromlinienkörper < Auto < Zylinder < Platte), echte 3D-cw-Werte liegen aber meist
  niedriger (ein Auto hat in 2D etwa 0,9–1,1 statt ungefähr 0,3 in echt).

## Steigerungsmodus

Einstellbar sind Startgeschwindigkeit, Schrittgröße, Intervall (s) und Höchstgeschwindigkeit, dazu der
Übergang je Stufe und wie lange der Höchstwert gehalten wird. Gestartet und gestoppt wird mit
„▶ Steigerung starten“.

Mit **„Aufnahme startet automatisch und endet beim Höchstwert“** läuft zuerst ein Vorlauf,
der nicht aufgenommen wird: Die Strömung stabilisiert sich bei der Startgeschwindigkeit, und der Vorlauf
verlängert sich, bis alle cw-Werte gültig sind (höchstens 10 s zusätzlich). Danach startet die Aufnahme und endet genau nach der
Haltezeit am Höchstwert. Das Video wird automatisch heruntergeladen. Die Länge steht vorher im Panel,
z. B. 13 Stufen ≙ 39 s ≙ 2340 Bilder.

## Aufnahme

- **Format:** 9:16 mit **1080 × 1920** oder **2160 × 3840 (4K)**, **60 fps**, Bitrate einstellbar
  (Standard 32 bzw. 100 Mbit/s).
- **Export:** Bei „Auto“ wird über WebCodecs als **MP4** gespeichert (H.264, sonst HEVC), sonst als **WebM** (VP9).
  Steht WebCodecs nicht zur Verfügung, nimmt MediaRecorder in Echtzeit auf.
- Bei WebCodecs wird **jedes Bild exakt berechnet und kodiert**. Das Video läuft also immer flüssig
  mit 60 fps, auch wenn die Vorschau ruckelt (die Aufnahme dauert dann länger als das Video).
- **Nicht aufgenommen werden** das Panel, Auswahlrahmen, Griffe und die Safe-Zone-Anzeige.
- **Overlay (optional):** Windgeschwindigkeit (km/h, m/s oder mph), cw-Werte, Luftwiderstand,
  Objektnamen, Stufen-Fortschritt, Titel, dunkle Karte hinter dem Text, Höhe im Bild und Schriftgröße.
  Die Messwerte stehen wahlweise am Objekt oder als Rangliste.
- **Safe-Zone** (oben in der Werkzeugleiste) zeigt die Bereiche, die in den Apps von Profilzeile,
  Beschreibung und Buttons verdeckt werden. Die Anzeige wird nicht aufgenommen.
- Die Datei heißt z. B. `windkanal_1080x1920_60fps_20261220-143000.mp4` und landet im Download-Ordner.
  Die letzten Aufnahmen bleiben im Panel als Link verfügbar.
- Den Tab während der Aufnahme sichtbar lassen: Chrome pausiert Hintergrund-Tabs.

## Tastenkürzel

| Taste | Funktion |
| --- | --- |
| Leertaste | Simulation anhalten / weiter |
| Entf / Rücktaste | ausgewähltes Objekt löschen |
| Strg + D | ausgewähltes Objekt duplizieren |
| Pfeiltasten | Objekt fein verschieben (mit Shift 10 ×) |
| Esc | Auswahl aufheben |

## Tipps

- **Vorschau ruckelt:** Unter „Simulation (erweitert)“ das Gitter verkleinern oder die Durchlaufzeit
  erhöhen (mehr Zeitlupe, weniger Rechenschritte pro Bild). Aufnahmen mit WebCodecs bleiben trotzdem flüssig.
- **Meldung „Simulation instabil“:** Reynolds-Zahl (Sim) verringern.
- **Feinere Wirbel:** Gitter „Hoch“ oder höher und eine höhere Reynolds-Zahl brauchen mehr GPU-Leistung.
- Die Einstellungen speichert der Browser automatisch. Hochgeladene Bilder werden nicht gespeichert und müssen nach dem
  Neuladen erneut hinzugefügt werden. „Alle Einstellungen zurücksetzen“ stellt die Standardwerte wieder her.

## Technik

- Lattice-Boltzmann-Verfahren D2Q9 auf der GPU (WebGL2, Float-Texturen): BGK-Stoßoperator mit
  Smagorinsky-Turbulenzmodell und Volumenviskosität, Halfway-Bounce-Back an Hindernissen, bewegte Wand
  für das Rollband. Absorbierende Randzonen außerhalb des sichtbaren Bildes verhindern Reflexionen.
- Die Gittergeschwindigkeit ist konstant (numerisch stabil). Höhere Windgeschwindigkeiten bedeuten mehr
  Rechenschritte pro Videobild.
- Kräfte per Impulsaustausch an der Objektoberfläche, auf der GPU aufsummiert und asynchron ausgelesen.
- Rauch per MacCormack-Advektion, Partikel mit Runge-Kutta 2. Ordnung.
- Eigener MP4-Muxer (faststart) und WebM-Muxer, damit keine externen Bibliotheken nötig sind.
