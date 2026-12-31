# Mach-Windkanal

Bilder in den Luftstrom ziehen, Wind einstellen, Video erstellen. Eine einzelne HTML-Datei ohne Installation.

1. `index.html` in Chrome oder Edge öffnen (Grafikbeschleunigung muss aktiv sein).
2. Bilder auf die Seite ziehen. Transparenz gilt als Luft; ein einfarbiger Hintergrund (z. B. bei JPG) wird automatisch entfernt.
3. Startwind, Endwind, Anstiegszeit und Videolänge einstellen (Mach oder km/h).
4. „Video erstellen“ klicken. Das fertige MP4 (9:16) wird heruntergeladen.

## Einstellungen

- **Windkanal (wie Reel):** geschlossener Kanal. Die Luft staut sich vor den Objekten und strömt dahinter mit Überschall weiter. Der Wind ist die angestrebte Machzahl hinter den Objekten.
- **Freie Luft:** Die Luft trifft mit genau der eingestellten Geschwindigkeit auf. Über Mach 1 entsteht eine Bugwelle.
- **Genauigkeit:** mehr Gitterzellen, schärfere Stoßwellen, längere Rechenzeit. Doppelte Gitterbreite dauert etwa achtmal so lange.
- **Tempo:** Zeit, in der die Luft das Bild durchquert. Kleinere Werte bedeuten mehr Bewegung und längere Rechenzeit.

Die Vorschau rechnet grob; das Video wird davon unabhängig Bild für Bild in voller Qualität berechnet.

## Technik

Kompressible 2D-Navier-Stokes-Gleichungen auf der GPU (WebGL2): Finite Volumen, MUSCL/van Leer, HLLC/HLL, Runge-Kutta 2,
Zeitschritt nach CFL-Bedingung. Prüfung: Staudruck hinter der Bugwelle bei Mach 2 = 5,63 · p∞ (exakt 5,64).
Es ist eine 2D-Rechnung (Querschnitt) mit vereinfachter Reibung, also anschaulich, aber kein Ersatz für eine 3D-Auslegung.
