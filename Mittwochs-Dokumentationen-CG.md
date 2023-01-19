# Protokoll Creature Generation

## Treffen 11.05.2022
<details>
<summary> Protokoll </summary>

[Potokoll-CG-11.05.2022.txt](https://github.com/PG649-3D-RPG/Creature-Basics/files/8678794/Potokoll-CG-11.05.2022.txt)

</details>


## Treffen 18.05.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas
* - [x] Tom


### Besprechung von den letzten Themen
#### GitHub Issues
* Metaball pull request auf main
* möglichst auf main mergen
* (noch) kein dev branch
* l-system noch mit segment klasse rendern
#### Unity Joints
* Segmente einzelne Objekte in Hierarchie
* Tags - Objekte über tags finden/zugreifen


## Neue Fragen 
### Intern
* Skin -> Skelett oder Skelett -> Skin?
* Weitere Ansätze für beide Varianten
* Im Editor rendern?
### Extern - Besprechung mit anderer Gruppe
* Pull request branches löschen

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* Bis nächste Woche Skin Ansätze fertig implementieren
* Mathieus Ansatz, Skelett aus Graph/Mesh generieren (Thomas)
* Skeletal embedding soll auf Graph mit Knoten/Kanten und auf Modell mit nur Kanten funktionieren
* Metaball Funktionen
* Dynamische marching cubes Implementierung
* Wahrscheinlichkeitsverteilungen ausprobieren
* Transforms/Joints aus L-System

</details>

## Treffen 25.05.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [ ] Leonard
* - [ ] Markus
* - [ ] Mathieu
* - [x] Thomas
* - [x] Tom

### Besprechung von den letzten Themen
#### Timeline
* Vorläufige Timeline besprochen: Inhalte und Tutorial zum Benutzen

#### Issue-Fortschritt
* Aus L-System werden skeletons und joins erstellt, fällt aber noch auseinander; Noch kein Kontakt zur Creature Animation Gruppe
* Skeletal Embedding Methods: Inspiration aus Computer animation Vorlesung, 2 Methoden; Gedanken machen für eine voll-automatische Methode
* L-System wird visualisiert per Segment class; Ersetzungen funktionieren noch nicht
* (geringe Priorität) - Einzelne Kugeln sind im mesh sichtbar, versuchen zu lösen, aber nicht so wichtig

## Neue Fragen 
### Extern - Besprechung mit anderer Gruppe
* Creature Animation Gruppe Bescheid geben, dass skeleton noch nicht fertig ist

## Aufgaben bis nächste Woche
### Kurzfristig
#### Bis nächste Woche
* Skelett für Creature Animation
* Issues abarbeiten

</details>


## Treffen 01.06.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas
* - [x] Tom

### Besprechung von den letzten Themen

#### Issue-Fortschritt
* Mathiu's Experiment: Metaballs vllt ungeeignet weil zu groß
* L-Systems können Skeletons mit Segmenten generieren
* Segmente sind jetzt mit Joints verbunden 
* Visualisierung mit Capsules, Metaball-Mesh noch nicht eingebunden
* LSystem: Input String muss sinnvoll randomisiert werden
* Automatic Rigging: Skeleton Embedding und Skin Attachment vs. Bounded Biharmonic Weights
* Improve metaball placement along segments: mit Verteilung bauen
* Convert project into Unity Package: noch nicht bearbeitet
* Evaluation of Probability Function: wird nicht weiter verfolgt
* MeshGenerator dynamically change properties: fast fertig
* Trial Creation based on Symmetry: wird nicht weiter verfolgt

## Neue Fragen 
### Extern - Besprechung mit anderer Gruppe
* Wie sollen Segmente getagged werden? Arme/Beine identifizieren
* Wie sollen Joint Bewegungen begrenzt werden?
* Wer mit Aufgaben fertig ist: Welt generieren? Entscheidung über ungefähres Aussehen der Welt?
* Konzept wie "Shadow of the Colossus"? Nur ein Boss pro Level weniger Rechenaufwand um Level zu laden.

## Aufgaben bis nächste Woche
### Kurzfristig
#### Bis nächste Woche
* Issues abarbeiten
* Thomas & Leonard: hat Unity bereits System für Skin Attachment? Oder hat Lehrstuhl eins? (pmp-library) 

</details>

## Treffen 08.06.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas
* - [x] Tom

### Besprechung von den letzten Themen
#### Besprechung der Issues
* Skeleton L System Generation
	* Liste der Animation Gruppe wurde abgearbeitet
	* Ein fertiges Skeleton für die Animation Gruppe erstellt und als Package geschickt
	* API-Diskussion:
		* An jedem Knochen Kategorie und Indizes
		* Oberster Knochen enthält Dictionary von Kategorien auf Knochen
* Package aus dem Projekt erstellt
* L-System y-Rotation funktioniert (ist aber kein Spiegel)
* Metaballs along segment:
	* Variation Parameter hinzugefügt

## Neue Fragen 
### Extern - Besprechung mit anderer Gruppe
* Unity Skeleton benutzen oder nicht?
* Package aus dem gesamten Projekt erstellen?

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* L System Skeleton Generation
	* Obersten Knoten des Skeletons fixen
	* ? Unity Skeleton in generiertes Skeleton embedden
	* L-System Drehung global / Mirroring Abschnitt hinzufügen
	* Metaball Mesh auf das Skeleton
		* Root Knoten mit Metaball Mesh als Ganzes
* Alternativer Ansatz zum LSystem zur Skeleton Generation (parametrisch)
* Skeleton und Mesh verknüpfen
</details>


## Treffen 15.06.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas
* - [x] Tom


### Besprechung von den letzten Themen
* Skeleton und Mesh verknüpfen:
    * Erste naive Methode implementiert
* Alternativer Ansatz zum LSystem zur Skeleton Generation (parametrisch)
    * Jona: erster Ansatz mit Segmenten
* Unity Skeleton in generiertes Skeleton embedden?
    * -> Nein (nach gemeinsamer Donnerstags-Besprechung am 09.06.2022)


## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* L System Skeleton Generation
    * Obersten Knoten des Skeletons fixen
* Alternativer Ansatz zum LSystem zur Skeleton Generation (parametrisch)
    * Nächster Schritt: ausgehend von den Segmenten Joints und Bones erzeugen
    * Mesh/Metaball-Function fix
* Skeleton und Mesh verknüpfen:
    * Bone Heat Method implementieren
    * Momentane naive Methode ergänzen/verschönern
* Stochastic L-System 
</details>

## Treffen 22.06.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas
* - [x] Tom


### Besprechung von den letzten Themen
* oberster Knoten von Skeleton (fast) gefixt
* Metaball Placement funtioniert
* Boneheat Method - Noch nicht fertig implementiert (Nächste Woche)
* stochastic l-system - "alles broken"
* dual quaternion skinning - kann erst mit richtigen Weights getestet werden


## Neue Fragen 
### Intern
* Augen etc. anbringen (per ray-cast an Oberfläche setzen)
* Mesh collider(beschränkt?) oder Collider pro Bone
### Extern - Besprechung mit anderer Gruppe
* oberster Knoten von Skeleton - Probleme?

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* Boneheat Method
* Parametric Creature Skeleton
</details>

## Treffen 29.06.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [X] Jona
* - [X] Kay
* - [X] Leonard
* - [X] Markus
* - [ ] Mathieu
* - [X] Thomas
* - [X] Tom

### Organisatorisches
* shared google calendar => E-Mail Adressen der Google Accounts an Thomas

### Besprechung von den letzten Themen
* Root Bone entfernen => fertig
* Editor Konfigurator für Alternativen Ansatz => Issue erstellt
* Problem:  Zur Laufzeit generierte Meshes sind im Prefab nicht enthalten
* Bone Heat Method übersetzt => muss eingebunden und getestet werden
* Augen => fast fertig
* Merging der Pull Requests

#### Issues
* Parametric Creature Skeleton => Einschränkungen der Joints über Bone Kategorien + richtiges Gewicht
* Dual Quaternion Skinning => ohne richtige Weights nicht zu testen => Warten auf Bone Heat Method
* Stochastisches Lsystem fix => nicht ganz fertig
* Alternative Parametric generation Method => nach korrekter Skelett-Generierung mehr Customization hinzufügen
* Skeletal Embedding Methods (Weight Calculation) => Status unbekannt/warten

## Neue Fragen 
### Intern
* Status der Bone Heat Method

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* Neues Skelett ohne root Knoten an Creature Animation Gruppe schicken
### Langfristig
* Konsolidieren von temporären Szenen
* Allgemeine Testszene entwickeln
</details>



## Treffen 06.07.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [X] Jona
* - [X] Kay
* - [X] Leonard
* - [X] Markus
* - [X] Mathieu
* - [X] Thomas
* - [X] Tom

### Organisatorisches
* Google-Kalender: alle müssen noch Urlaubs-Zeiträume eintragen

### Besprechung von den letzten Themen
* Collider an das Mesh anpassen. CapsuleCollider werden noch nicht auf richtige Größe gesetzt.
* Bone Heat method: Probleme mit Raycast für Bone Visibility und Matrix-solver.
* Entscheidung für viele Random Creatures
* Editor Konfiguration: angepasst an Markus' Änderungen
* stochastic L-System ist auf dev-branch
* Skelet ohne Root Bone wurde an Aniumator Gruppe geschickt

#### Issues
* Gemeinsame Test-Scene erstellen wo alle System gemeinsam getestet werden.
* Wiki Artikel über Bone Koordinatensysteme.
* Fix capsule meshes in Assembler => wird noch gefixt
* Port L-System skeleton generaton => an neuen Code angepasst aber noch nicht fertig
* Fill in Limit-Tables for Biped and Quadrupeds
* Add DefaultRotation to AttachmentHint => erledigt
* Determine limb and bone indices in SkeletonAssembler => muss noch implementiert werden
* Import/Export LSystem Settings und Automate Prefab generation
* Bone Heat Method: teilweise fertig (siehe oben)

## Neue Fragen 
### Intern
* 

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* 
### Langfristig
* Konsolidieren von temporären Szenen
* Allgemeine Testszene entwickeln
</details>



## Treffen 13.07.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [ ] Leonard
* - [x] Markus
* - [ ] Mathieu
* - [x] Thomas
* - [x] Tom

### Organisatorisches


### Inhalt
* Besprechung/Meinungsabfrage zu gekuerztem Jour Fixe
* Durchgehen der Issues
    * Neue Issues
        * Schultern fuer Zweibeiner (#64)
        * Import / Export fuer Parametrische Einstellungen (#65)
        * Bone Subkategorien in BoneDefinition aufnehmen (#66)
* Code Review

### Besprechung von den letzten Themen
* Collider an Metaball-Mesh anpassen
    * Sieht gut aus
    * Noch Probleme mit ueberlappenden Collidern



## Aufgaben bis nächste Woche
### Kurzfristig
* Vierbeiner für Animationsgruppe
</details>


## Treffen 27.07.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [ ] Kay
* - [x] Leonard
* - [x] Markus
* - [ ] Mathieu
* - [x] Thomas
* - [ ] Tom

### Organisatorisches
* Status-Quo
    * Aktualisierung in 2 Wochen
* Google-Kalender Einträge
    * Alle eingetragen
* Frequenz der treffen in der VLfreienzeit
    * CG-Gruppe trifft sich nun auch alle 2 Wochen (dieselbe Woche wie auch das Donnerstags Jour-Fixe)
* Muster für unsere Abgabe
    * Falls jemand Zeit hat, schonmal anfangen

### Besprechung von den letzten Themen

#### <span style="color:blue"> 3.1 Human-Creature & Animation (Experimenting) </span>
* Creature mit 1 Segment für Hüfte und Schultern geschickt (Status Quo, auf Feedback wird gewartet)
* Bisheriges Feedback:
    * Bei Kopf fehlt Collider
    * Oberster Torso-Knochen am Kopf und nicht an den Schultern befestigt -> Ändern!
    * Doppelten Collider aus dem Mesh rausnehmen
    * Beine seitlich beweglich machen, momentan nur nach vorne hinten

#### <span style="color:blue"> 3.2 Terraingenerierung </span>
* Mit Obstacles (Wände) von der CA Gruppe, wenn jemand damit anfängt, Nils fragen

#### <span style="color:blue"> 3.3 Bone Heat Method </span>
* Mathieu: Matrix Solver fehlt noch
* Leonard: Bone Visibility Methode finden (Fertig)

#### <span style="color:blue"> 3.4 Vierbeiner </span>
* Notwendigkeit für Füße? Beides ausprobieren
    * ML-Agents Vierbeiner hat Kugeln als Füße
    * Trotzdem erstmal ohne Füße versuchen



### Kurzfristige Aufgaben
* Vierbeiner Creature an die CA Gruppe schicken
* Doppelten Collider aus dem Mesh rausnehmen
* Beine seitlich beweglich machen, momentan nur nach vorne hinten
</details>



## Treffen 10.08.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [ ] Mathieu
* - [x] Thomas
* - [x] Tom


Warten auf feedback von animator bzgl. Interface von Markus

### Organisatorisches
* Status Quo durchgegangen
    * World-Generation (Kay & Tom) mitaufgenommen
    * Neues Repository World Generator erstellt
* L-System Ansatz nicht weiterverfolgt
    * Alternativansatz von Jona (Stand jetzt) der GoTo
* Markus Mittwochs Termin mit den Animators durchgesprochen und diesbezüglich das neue Interface
* Markus: nun für Release unseres Codes an die Animator zuständig
* Changelog beim Mergen von Änderungen auf dev-Branch mitberücksichtigen

### Besprechung von den letzten Themen
#### <span style="color:blue"> 3.1 Human-Creature & Animation (Experimenting) </span>
* s. https://md.fachschaften.org/rxRyZxOTTS-_tbb1asH28A?view#
* Nach Interface-Ansatz von Markus nun warten auf Feedback der Animator

#### <span style="color:blue"> 3.2 World Generation (Kay & Tom) </span>
* Mit Obstacles (Wände) von der CA Gruppe, wenn jemand damit anfängt, Nils fragen
* Space Partition Method (Kay hat angefangen)

#### <span style="color:blue"> 3.3 Bone Heat Method </span>
* Mathieu: Matrix Solver fehlt noch
    * Übergangslösung von Leonard (Temporär)
* Leonard: Bone Visibility Methode finden (Fertig)

#### <span style="color:blue"> 3.4 Vierbeiner </span>
* Notwendigkeit für Füße? Beides ausprobieren
    * ML-Agents Vierbeiner hat Kugeln als Füße 
    * Trotzdem erstmal ohne Füße versuchen (momentaner/erster Versuch bis Feedback kommt)

#### <span style="color:blue"> 4: Issues besprochen </span>

#### <span style="color:blue"> 5: Pull-Requests durchgegangen </span>

## Aufgaben bis nächste Woche
### Kurzfristig
* Jona ToDo: Code für Quadruped Vierbeiner Creature für die CA Gruppe aktualisieren
</details>

## Treffen 24.08.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [ ] Mathieu
* - [x] Thomas


### Organisatorisches
* Reminder: Changelog mit pushen
* Abschlussbericht Struktur - wie im Repository vorgegeben
### Besprechung von den letzten Themen
#### Animator Interface
* Keine großen Änderungswünsche
* Probleme mit Creatures über Issues

#### Bone Heat Method
* Noch kein fertiger Matrix Solver
* Fortschrit bei Mathieu?
* Eigen3 einbinden (Leonard)

#### Vierbeiner
* Können generiert werden
* Warten auf Feedback

## Neue Fragen 
### Extern - Besprechung mit anderer Gruppe
* Vierbeiner Joint Limits

## Aufgaben bis nächste Woche
### Kurzfristig
* Issues weiter abarbeiten
</details>


## Treffen 7.09.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [ ] Markus
* - [ ] Mathieu
* - [x] Thomas


### Organisatorisches
* Reminder: Changelog mit pushen
* Abschlussbericht Struktur - wie im Repository vorgegeben
### Besprechung von den letzten Themen
#### Animator Interface
* Keine großen Änderungswünsche
* Probleme mit Creatures über Issues

#### Bone Heat Method
* Matrix Solver mit Eigen3 (cpp plugin)
* Probleme mit Matrix da doppelte vertices => index map dynamisch erstellen
* Viele Performance optimierungen nötig. ~10-15 min in single core aktuell.
* CMake Script muss auf jeder Platform separat kompiliert werden.

#### Vierbeiner
* Warten auf Feedback

#### Issues
* 144: fehlt noch für 2-beiner
* 

## Neue Fragen 
### Extern - Besprechung mit anderer Gruppe
* 138: sollte bereits funktionieren. Was genau war das Issue?

## Aufgaben bis nächste Woche
### Kurzfristig
* Issues weiter bearbeiten
</details>


## Treffen 21.09.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas

### Besprechung von den letzten Themen
#### Creature Generation
* Kein neues Feedback
#### Bone Heat
* Doppelte Mesh Indices gelöst
* Matrix nicht positiv definit
    * Vielleicht degenerierte Vertices, Löcher im Mesh
#### Mesh-Postprocessing
    * Edge-Map erledigt
#### Vierbeiner
    * Kein Fortschritt

### Neue Fragen 
### Extern - Besprechung mit anderer Gruppe
* 138: sollte bereits funktionieren. Was genau war das Issue?

## Aufgaben bis nächste Woche
### Kurzfristig
* Issues weiter bearbeiten
* In Aufgabenteilung für Zwischenbericht eintragen
</details>



## Treffen 05.10.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [ ] Jona
* - [ ] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas


### Besprechung von den letzten Themen
#### Creature Generation

#### Viele Issues geschlossen und geändert

#### Pull Request Leonard
* Absprachen mit Jona und Mathieu

## Neue Fragen 
### Intern
* Bone Heat
Fortschritt von Leonard

* Mesh Postprocessing
Fortschritt von Leonard

* Vierbeiner 
Fortschritt von Jona
</details>


## Treffen 12.10.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [ ] Jona
* - [ ] Leonard
* - [x] Markus
* - [ ] Mathieu
* - [x] Thomas



### Organisatorisches
* Offline oder Präsenz?
* Thomas: Doodle Umfrage einstellen

### Besprechung von den letzten Themen
* Kein neues Feedback
* Keine neues Issues
* Keine neuen Pull-Requests
</details>


## Treffen 20.10.2022
<details>
<summary> Protokoll </summary>

#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas


### Organisatorisches
#### Platzhalter
* Treffen: Donnerstag 14:00
* Neuer grober Zeitplan steht

### Besprechung von den letzten Themen
#### Platzhalter
* Default joint limits können im Editor überschrieben werden
* Anzahl Torso-/Beinknochen kann geändert werden

* Bone Heat Method
    * pmp läuft jetzt (submodule)
    * Triangulierung funktioniert nicht/ muss selbst gemacht werden


## Neue Fragen
* warum fliegt wieder manchmal was auseinander
</details>


## Treffen 3.11.2022
<details>
<summary> Protokoll </summary>

#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas


### Organisatorisches
* Demnächst Meetings zum Einpflegen der Packages

### Letzte Themen
* Vierbeiner
    * Anatomisch inspiriert
    * 3 Segmente pro Bein
    * 2 Segmentige Beine lernen bereist laufen, 3 Segmentige hoffentlich realistischer
    * Torso-Winkel vergrößern

* Bone Heat
    * Raycasting in Metaballs, statt im Mesh
    * Vielleicht auch Gewichte aus Metaballs holen

* Game
    * FPS Controller läuft
</details>


## Treffen 10.11.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas



### Organisatorisches
### Zusammenmergen
* Markus hat den Status Quo präsentiert;
    * Kreaturen sind im Verhältnis zum Character noch überdimensional groß
    * Termin mit den Animatorn/World-Generatorn vereinbaren

### Besprechung von den letzten Themen
* Vorschlag von Leonard:
* Guten 2- und 4-Beiner Parameter-Preset in den dev-Branch pushen
    * Für passende Parameter Animator fragen (?)
* Heat-Bone-Method stagniert;
    * Für die Arme und Beine einer Creature funktioniert es, allerdings nicht für den Torso


### Zu diesem Zeitpunkt offene Issues und Pull-Requests durchgegenangen
</details>


## Treffen 17.11.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas



### Organisatorisches
### Zusammenmergen
* Prefab von Creature Animatorn funktioniert, verfolgt Spieler
* World Generation noch nicht drin

### Besprechung von den letzten Themen
* Parameter von Animator Gruppe übernehmen?
* Zu große Werte in Parametern
* Schulter Joint Limits machen Probleme
* Physics Einstellungen gleich halten
* Schultern/Arme überlappen noch

* Bone Heat Method:
    * Ray-cast funktioniert
    * Immer noch Vertices die nicht funktionieren
    * Problem bei dickeren Stellen im Mesh
    * Passende (dünne) Kreatur zum Ausprobieren
</details>


## Treffen 24.11.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas



### Organisatorisches
### Zusammenmergen
* Prefab von Creature Animatorn funktioniert, verfolgt Spieler
* World Generation drin

### Besprechung von den letzten Themen
* Verschiedene Anpassungen der Creature besprochen
    * Körperteile können zu “Scheiben” werden
    * clamping ändern
    * sinnvolle Parameter finden
    * Hüfte/Schultern anpassen?
    * Torso Collider?
    * Vierbeiner Fix für zu unterschiedliche Beine
    * Paper nach Hinweisen für bessere Joints durchsuchen
* Bone-Heat Method
    * Performance-Optimierungen
    * Testen mit richtigen Animationen von CA
    * “Widerstands”-Parameter auf neue Defaults setzen
</details>


## Treffen 08.12.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas


## <span style="color:blue"> Organisatorisches </span>

### Unity-Multiple-Thread-Problem
* Telegram-Gruppe eintreten und dort fragen

### Status-Quo
* Aktualisierung Anfang nächsten Monats

### Reminder:
* Changelog mitmergen (ab unreleased)
* https://keepachangelog.com/en/1.0.0/

### Creature-Parameter
* Guten 4-Beiner Parameter-Preset in den dev-Branch pushen
    * Für passende Parameter Animator fragen (?)
    * Passende Größe bereits konfiguriert

### Creature-Spawn Korrektur (100m über dem Boden)

### Paper: "Sliding Joints" (-> Shock-Absorption) Erwähnung
* Beim Jour-Fixe mit Animatorn besprechen:
    * Federkraft setzen

## <span style="color:blue"> Aktuelle Themen revue passieren lassen </span>


#### <span style="color:blue"> 1 Human-Creature & Animation (Experimenting) </span>
* Bisherige Verbesserungsvorschläge: 
    * s. https://md.fachschaften.org/rxRyZxOTTS-_tbb1asH28A?view# DONE
    * s. https://md.fachschaften.org/ezaVSBjUQgmHB-VyYjJG-g# DONE
    * Hinweis vom Generator: Es gibt Überschneidungen zwischen Körperteile: z.B. "Found Penetration between leg_0_1 and hip_0_0" DONE
    * https://md.fachschaften.org/RYkN4NI5TI6BHSVFxO00zA# DONE
    * https://md.fachschaften.org/nvPg8j4TSU-wZ_Linmqd_g# DONE
* Momentan:
    * https://md.fachschaften.org/FrU7RqTgStOOTND_CDb11A# ToDo


#### <span style="color:blue"> 2 Bone Heat Method </span>
* Alter Stand: https://md.fachschaften.org/Gb_gESphSEWmGuPa6TH8Lw#
* Momentaner Stand: https://md.fachschaften.org/Xiux9QivTKmM8OyP1vSGDQ#



## <span style="color:blue"> 3: Issues </span>

## <span style="color:blue"> 4: Pull-Requests </span>
</details>


## Treffen 15.12.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas


### Zusammenmergen
* Warten auf Antwort wegen Multi-Threading
* Creatures spawnen immer noch zu hoch

### Besprechung von den letzten Themen
* Default Joint Limits bleiben gleich (Bis auf Hände)

### Creature Generation
* Shock absorber implementiert, kann ausprobiert werden
    * Idealer Spielraum?
    * 2% momentan
* Warten auf Rückmeldung zu neuen Collidern

* Bone Heat Method:
    * Aktueller Stand auf dev
    * Performance gut genug
</details>

## Treffen 12.01.2023
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Leonard
* - [x] Markus
* - [x] Thomas


### Zusammenmergen
* Weiter keine Antwort wegen Multi-Threading auf Telegram-Gruppe
* fixed: Creatures spawnen zu hoch
* Game jetzt mit "Horror-Feeling": dunkle Atmosphäre und Player hat Taschenlampe

### Besprechung von den letzten Themen
* 4-Beiner im dev-branch funktioniert (auch mit BoneHeat Rigging)
* Metaballs müssen noch auf die neuen Box-Collider angepasst werden
* Materials für Creatures funktionieren (keine Texture-Coords)
* DQ-Skinning geht noch nicht
* Wollen wir Skin mit richtigen Texturen oder z.B. separaten Farben für Gliedmaßen?
* Füße sind weiterhin zu klein
</details>


## Treffen 13.01.2023
<details>
<summary> Protokoll </summary>

### Anwesenheit

#### Creature Generator

- [x] Jona
- [x] Leonard
- [x] Markus
- [x] Thomas

#### Creature Animator

- [x] Carsten
- [x] Jan
- [x] Jannik
- [x] Niklas
- [x] Nils

#### World Generator

- [x] Kay
- [x] Tom

### Organisatorisches
* Telegramm Gruppe: Keine Antwort
* Durchgehen der Timestamps:
* Shock Absorption
    * Noch  unklar, weitere Tests erforderlich
    * Möglicherweise genial
* Neues Ziel: Eine Kreatur finden um Daten für Endbericht zu generieren

### Besprechung von den letzten Themen
#### Creature Generation
* Collider probleme sollten gefixt sein
* Momentan: Anpassen des Metaball Meshes
* Skinning:
    * (u, v)-Koordinaten finden ist zeitintensiv
    * Farbliche Unterscheidung der Kreaturen, eine Farbe pro Kreatur
    * Vertex-Colors pro Körperteil

#### World Generation
* Kein Konflikt mit Textur Plänen
* Upgrade auf 2022 scheint OK zu sein
* Navmeshes auf Bergen
    * Max-Slope auf 0 stellen
    * Negatives Mash-Nev Volumen als Maske
* Terrain-Package macht training kaputt
    * Feature-Freeze fuer Abschlussbericht
* Texturen
    * WFC
    * Vorgefertigte Texturen statt synthese
        * Texture.com
        * Tilable PBR Textures

#### Bone Heat
* Funktioniert bis auf Dual Quaternion Skinning
* Animators können jetzt testen
#### Spiel
* Weitere Ideen gesammelt
* Aufgaben verteilt
* Siehe https://md.fachschaften.org/J19LR2g6Sk2XxuNCeQUnEA#
</details>