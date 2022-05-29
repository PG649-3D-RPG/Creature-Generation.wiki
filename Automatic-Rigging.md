# 2 Ansätze des Automatic Rigging

## Automatic Rigging and Animation of 3D Characters | by Ilya Baran & Jovan Popovi´c
* Gegeben ein Character-Mesh und ein Skelett, passt der Algorithmus das Skelett an das Mesh an und verbindet es mit dem Mesh.
* Annahmen: 
  * Das Character-Mesh bildet die Boundary und ist ein geschlossenes Volumen.
  * Zumindest annähernd muss das Character-Mesh dieselbe Orientierung und Pose wie das Skelett haben.
  * Das Character-Mesh muss etwa so proportioniert wie das Skelett sein.
* Die existierende Implementierung ist unter dem Namen "Pinnocchio" hier zu finden: https://github.com/pmolodo/Pinocchio
* Basierend auf Pinocchio eine etwas jüngere Version für Kinect: https://github.com/DomainFlag/automatic-rigging-animation

### 2 Main Steps:
#### Skeleton Embedding
* Formulierung als Optimierungsproblem: "Berechne die Joints-Positionen sodass das (reduzierte) Skelett so gut wie möglich in das Character-Mesh passt und so nah wir nur möglich am original Skelett dran bleibt"
* Um bei dem Skeletal Embedding zu helfen können/sollten den Joints Attribute zugeordnet werden, falls gewisse Joints z.B. symmetrisch sein sollten, oder falls es sich um Fuß-Joints handelt, sodass diese möglichst weit unten angeordnet werden.
* Diskretisierung: (um die DoF'S zu reduzieren und den Algorithmus effizient arbeiten zu lassen)
  * Distanz-Feld
  * Approximierung der Medial-Fläche
  * Sphere Packing
  * Graph-Construction
![Automatic Rigging](https://user-images.githubusercontent.com/85756247/170868331-ed2ebd68-39cb-44e0-b705-0eb0d0836bc2.png)
 * Nach diesem Schritt entsteht ein Graph G = (V, E) in welches das Skelett embedded werden muss
   * Das Skelett liegt hier als Baum mit s joints vor
* Nun Berechnung der Joint-Positionen des Skeletts innerhalb des Meshes mit Hilfe der Minimierung einer Penalty-Function.
  * Hier kommen folgende Ansätze zum Einsatz:
    * Maximum Margin
    * Laplace-Diffusion
    * Eine sog. A*-Heuristik/-Algorithmus 


#### Skin Attachmenet
* Zwar ist nun das Skelett innerhalb des Character-Meshes platziert, jedoch noch völlig disconnected von diesem -> Skin Attachment, welches nun die Deformation des Skeletts auf das Character-Mesh überträgt
* Dies wurde in dem Paper mit Linear-Blend-Skinning umgesetzt, die einfachste Variante des Skinnings, jedoch auch die naivste und somit Fehleranfälligste.
  * Alternative wäre zwar z.B. Inverse Kinematics, jedoch würde für uns definitv LBS als erster Ansatz ausreichen um eine Basisfunktionalität zu bieten -> später kann man es immer noch schön/er machen
* Das Finden der Weights w:
  * Vorstellen der Knochen als Hitzekörper: am momentan betrachteten Knochen i ist Temperatur 1, an allen anderen 0
  * Es wird die Gleichgewichts-Temperatur (Definition dessen auf Seite 6) für alle Vertices auf dem Character-Mesh abhängig von Knochen i bestimmt.


### Result
* Für 13 von 16 Testergebnissen war der Pinocchio-Algorithmus erfolgreich. 
* Bei 3 der Tests (7, 10, 13) musste jeweils ein zusätzlicher Hinweis dem Algorithmus entgegengekommen werden, sodass dann aber auch bei diesen 3 Tests richtige Ergebnisse gefolgt sind
![Automatic Rigging](https://user-images.githubusercontent.com/85756247/170882110-483ad43b-83d1-42ff-996e-b5948ab225a9.png)





## Bounded Biharmonic Weights for Real-Time Deformation | by Alec Jacobson & Ilya Baran & Jovan Popović & Olga Sorkine
