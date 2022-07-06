Konventionen für die Koordinatensysteme einzelner Knochen.

# Begriffe
 * Proximal / Distal: Entlang eines Knochens, der Koerpermitte naeher (Proximal) oder ferner (Distal).
 * Ventral / Dorsal: Relativ zum Koerper nach vorne gerichtet (Ventral) bzw. nach hinten gerichtet (Vorsal).

Siehe [hier](https://en.wikipedia.org/wiki/Anatomical_terms_of_location) fuer Details.

# Ursprung und Achsen
## Ursprung
Ursprung der Koordinatensysteme ist der Proximal Point des Knochen, der der Körpermitte am nächsten gelegene Punkt.
In globalen Koordinaten ergibt sich der Ursprung aus dem AttachmentPoint den Elternknochens, plus gegebenenfalls einem Offset.

## Proximal Axis
Die Proximal Axis zeigt parallel zum Knochen in Richtung der Koerpermitte, d.h. in Richtung des Proximal Points des Knochens.
Im lokalen Koordinatensystem entspricht sie der Z-Achse und wird von Unitys Transform-Gizmo als blauer Pfeil gezeigt.

## Ventral Axis
Die Ventral Axis zeigt in Richtung der Vorderseite des Knochens. Was die Vorderseite eines Knochens ist, ist Definitionssache.
Im lokalen Koordinatensystem enstricht die Ventral-Axis der Y-Achse und wird von Unitys Transform-Gizmo als gruener Pfeil gezeigt.

## Lateral Axis
Die Lateral Axis steht senkrecht auf den beiden vorherigen Achsen und zeigt damit in links/rechts Richtung relativ zum Knochen.
Im lokalen Koordinatensystem entspricht sie der X-Achse und wird von Unitys Transform-Gizmo als gruener Pfeil gezeigt.

# Konventionen fuer Vorderseiten
## Humanoid
* Die Vorderseite fuer Arm-Knochen ist entsprechend der anatomischen Standardposition die dem Torso zugewandte Innenseite
* Alle anderen Knochen haben ihre Vorderseite in Blickrichtung des Skeletts
