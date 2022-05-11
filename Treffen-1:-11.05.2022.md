# Protokoll Computer Animation

## Treffen 11.05.2022

### Anwesenheit:
* Carsten
* Jan 
* Jannik
* Niklas 
* Nils

### Besprechung von den letzten Themen
#### Unity Walker
* Walker läuft
* 30 Mio durchläufe im Default
    * Könnten mehr sein
    * ![](https://media.discordapp.net/attachments/971782228524802118/973957213599186965/unknown.png?width=1574&height=905)
    * Default Walker Skript könnte mit anpassen auch schon in die Richtung gehen, wo die PG hin will (ist sehr Modular)
        * Wir müssen gucken, wie wir mit generieten Agent-Skripten umgehen wollen (Transforms von Armen, Beine nicht hardcoden )
    * versteckter Oriantation Cube in der Creature-Mitte stabiliziert Training laut Unity-ML-Framework

#### Unreal
* Wir werden Joints haben
* Es gibt ein ML Agents: https://github.com/krumiaa/MindMaker
* Gute Doku aber kein ML
* Unreal ist schneller
    * Aber die gesteigerte Komplexität und third-party Programme scheinen sich nicht zu lohnen

#### Godot 
* Nutzt auch Joints 
* Vor allem IK und keine direkte Verwendung von Joints
* 3D Engine nicht ausgreift
    * Keine guten Argumente -> Abgelehnt

#### Weiteres
* 

## Neue Fragen
* Wie sehr wollen wir generalisieren
* Wie verhindern wir lustige Bewegungen
* Vorwissen einbeziehen (Grundsätzliche Animationen) (vgl. https://www.researchgate.net/publication/355432108_Character_Animation_Using_Reinforcement_Learning_and_Imitation_Learning_Algorithms)

## Aufgaben bis nächste
* Nils und Niklas ML-Agents mit Walker einrichten/zum laufen bekommen
* Rest: Eigenes ML-Agents Project hochziehen