# Deutsch
Die Berechnung des ECar Ladebedarfes erfolgt nach dem folgenden Flussdiagramm:<br>
![](https://user-images.githubusercontent.com/80957185/113845548-ee5e2280-9795-11eb-86d2-fb9723b43da4.png)<br>
Hierbei können die über das Input- oder Varianten-Sheet eingegebenen Kilometerleistungen, E-Car Anteile oder Anteile der Fahrzeuge welche der Ladekurve folgen zusätzlich über die im Dashboard vorhandenen Switches variiert werden.<br>
Dabei spielt die Kilometerleistung direkt in den PE-Bedarf und die CO2-Bilanz der einzelnen Personen mit ein. Der E-Car Anteil wird über Konversionsfaktoren und Fahrprofile aus Österreich Unterwegs (2013/2014) und SMART-ELECTRIC-MOBILITY (2011) ebenfalls mit dem Energiebedarf der Fahrzeuge und dem CO2-Ausstoß gekoppelt. <br>
Weiters wird der Anteil der Fahrzeuge welche der Ladekurve folgen auf den stundenweisen Ladebedarf aufgerechnet und ebenfalls mit diesen Fahrprofilen gekoppelt. Anschließend werden die Fahrzeuge welche nicht der Ladekurve folgen sondern je nach Bedarf Laden hinzusummiert um eine gemeinsame Ladekurve zu erhalten und dadurch den gesamten Ladebedarf in der Simulation auszuwerten.<br><br>

# English
The ECar charging requirement is calculated using the following flowchart:<br>.
![](https://user-images.githubusercontent.com/80957185/113845548-ee5e2280-9795-11eb-86d2-fb9723b43da4.png)<br>
Here, the mileage, e-car shares or shares of vehicles which follow the charging curve entered via the input or variant sheet can additionally be varied via the switches available in the dashboard.<br>.
Thereby, the mileage plays directly into the PE demand and the CO2 balance of the individual persons. The e-car share is also coupled with the vehicles' energy demand and CO2 emissions via conversion factors and driving profiles from Austria On the Road (2013/2014) and SMART-ELECTRIC-MOBILITY (2011). <br>
Furthermore, the share of vehicles that follow the charging curve is added to the hourly charging demand and also coupled with these driving profiles. Subsequently, the vehicles that do not follow the charging curve but charge as needed are added to obtain a common charging curve and thus evaluate the total charging demand in the simulation.

## Mobility-Region
The mobility region refers to the UAP-Study of Mair am Tinkhof et al. (2020) and can be chosen according to the Image below. The regions are according to Austrian standars and can be chosen to similar regions in differing countries.

![](https://user-images.githubusercontent.com/80957185/139861188-4a957ff0-1a81-46e0-b0c7-33ae0af47a46.png)

