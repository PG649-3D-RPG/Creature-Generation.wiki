Alle Joints benutzen bei der Generierung default Werte für die JointLimits, die einzeln überschrieben werden können.
Das geht mit Hilfe der JointLimitsOverridesKlasse

![image](https://user-images.githubusercontent.com/31225163/195920382-d0ac40f1-81e8-400f-8844-7443429eeefd.png)

Zum Testen kann man einfach das Scenes/Test Scene/JointLimitOverridesTest benutzen und es in den Generator packen

![image](https://user-images.githubusercontent.com/31225163/195920632-6c7b716a-b8a1-411f-9b73-47a701b5a7ba.png)


Als Beispiel lassen sich alle Joints zwischen Hip und Leg so verändern

![image](https://user-images.githubusercontent.com/31225163/195921228-ff2e8fea-370c-4cf6-94f4-6e5684d01fc9.png)

Man kann so viele Joints wie man will bearbeiten. Nur Element 0 lässt sich bei mir irgendwie nicht bearbeiten, deshalb würde ich das einfach mal nicht anfassen

Falls ein Bone eine Subcategory hat, muss diese benutzt werden, das heißt beim Vierbeiner müssen für die Joint Limits an den Beinen die folgenden Kategorien verwendet werden (Das hat nichts damit zu tun, welchen Namen das GameObject am Ende hat, das bleibt bei Leg und Foot):
Leg(für das erste Bein Segment), Lower Leg 1 (für das zweite Segment), Lower Leg 2(für das dritte Segment) und Paw(für den Fuß), wobei Paw immer das letzte Segment ist, d.h. für drei Bein-Segmente dann z.B. Hip->Leg->Lower Leg 1->Paw