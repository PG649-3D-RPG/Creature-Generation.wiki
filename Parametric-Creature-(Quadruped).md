![image](https://user-images.githubusercontent.com/31225163/177781190-80a28e96-b0ee-4a62-932e-a98e136af75a.png)

# Torso
* Parametrisch einstellbare zufällige Länge
* wird dann zufällig in drei abschnitte aufgeteilt
* hinteres Ende: für jedes Bein ein Hüftknochen(bzw. später nur noch ein Hüftknochen)
* vorderes Ende
* * Ein Schulterknochen pro Bein
* * Ansatzpunkt für Halsknochen(Momentan kategorisiert als Torso, ggf. später separate Kategorie)

# Beine
![image](https://user-images.githubusercontent.com/31225163/177782833-343e2378-1f17-4b30-a2e3-5873a9fec3bd.png)
* Beginnen am Ende des Hüft- bzw. Schultergelenks
* 4 Knochen pro Bein (orientiert an [allgemeinem Vierbeiner Modell](https://www.researchgate.net/publication/29603905_Morphable_model_of_quadrupeds_skeletons_for_animating_3D_animals), lässt sich aber auch noch anpassen)
* Momentan gerade nach unten generiert - fehlen noch geeignete default rotations, da nicht alle Teile komplett durchgestreckt sein sollten, siehe Bild. Auch der Torso muss teilweise noch rotiert werden, damit auch bei unterschiedlich langen Beinen alle den Boden berühren

# Parameter
![image](https://user-images.githubusercontent.com/31225163/177785026-3438d378-1855-40f1-8184-7ed849ac1422.png)

Die Längen und Dicken der einzelnen Teile lässt sich dann über Parameter einstellen, random seed lässt sich auch einstellen