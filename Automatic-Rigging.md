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
* Das Finden der Weights w erfolgt durch die **Bone Heat Method**:
  * Vorstellen der Knochen als Hitzekörper: am momentan betrachteten Knochen i ist Temperatur 1, an allen anderen 0 -> somit würde z.B. Vertex j in Bezug auf Knochen i das Weight w_j,i = 1 zugeordnet bekommen, für alle anderen Knochen w_j,i = 0
  * Es wird eine sog. Equilibrium-Temperature (Definition auf Seite 6) für alle Vertices auf dem Character-Mesh abhängig von Knochen i bestimmt.
  * Aus dem Code die umgestellte Formel von Seite 6: w = A^-1 (HI/D)


### Ergebnisse & Qualität
* Für 13 von 16 Testergebnissen war der Pinocchio-Algorithmus erfolgreich. 
* Bei 3 der Tests (7, 10, 13) musste jeweils ein zusätzlicher Hinweis dem Algorithmus entgegengekommen werden, sodass dann aber auch bei diesen 3 Tests richtige Ergebnisse gefolgt sind
![Automatic Rigging](https://user-images.githubusercontent.com/85756247/170882110-483ad43b-83d1-42ff-996e-b5948ab225a9.png)
   * "Problemmacher": zu dünne Gelenke des Meshes, sodass der Graph hier "disconnected" ist
   * Joints 2 Grades (Knie, Ellbögen, etc.) sind oftmals innerhalb des Meshes bzw. Gelenkes falsch platziert -> Das Paper gibt an keine bekannte Lösung dafür erkannt zu haben, da Gelenke in unterschiedlichen Szenarien unterschiedlich dick sein können
   * Weiterhin sind Probleme von Pinocchio anhand des Materials der Charaktere zu erkennen, wie z.B. bei Röcken oder Rüstungen: Nicht nur im Bezug auf das Skeleton-Embedding aber auch auf das Movement, welches hier den Materialen nicht gerecht wird

#### Performance
* Zu der Zeit des Papers hat die Ausführung von Pinocchio laut Quelle auf einen Character unter einer Minute gedauert
* Die meiste Performance wurde durch den Diskretisierungsschritt (Berechnung des Distanz-Feldes (?)) des Skeleton-Embeddings verloren.

![Automatic Rigging](https://user-images.githubusercontent.com/85756247/170883848-b076507c-1704-4119-9157-1ad9a87fae38.png)



## Bounded Biharmonic Weights for Real-Time Deformation | by Alec Jacobson & Ilya Baran & Jovan Popović & Olga Sorkine
* Annahmen:
   * Die Weights sollen Shape-Aware sein: 
     ![Automatic Rigging](https://user-images.githubusercontent.com/85756247/171360478-4ae72fec-6c49-40fc-a40d-143f24a3fc84.png)
   * Weights sollen nicht negativ sein
   * Weights sollen sich zu 1 aufzsummieren (partition of unity), usw... 
* libigl ist anscheinend eine Bibliothek welche sich auf (3D) Geometrie und Animation spezialisiert: https://libigl.github.io/
   * Tutorial: https://libigl.github.io/tutorial/#bounded-biharmonic-weights
   * Implementierung der Bounded biharmonic Weights in libigl: https://github.com/libigl/libigl/blob/main/tutorial/403_BoundedBiharmonicWeights/main.cpp

